---
name: trading-card-scanner
version: 0.1.0
description: "Scan or photograph trading cards (Pokemon, Magic, Yu-Gi-Oh, Lorcana, etc.), auto-crop and straighten with OpenCV, visually identify card info, and save production-ready images with smart filenames. Use when the user mentions scanning a card, processing a card photo, uploading a card image, or wants to digitize their card collection. Works with network scanners (eSCL) and existing photos/image files."
user_invocable: true
---

# Trading Card Scanner

Scan trading cards using any eSCL-compatible network scanner. Automatically detects, crops, straightens, and processes cards into production-ready images with transparent backgrounds, rounded corners matching the physical card, and smart filenames derived from card info.

## Supported card games

The processing pipeline works with any standard-sized trading card (2.5" × 3.5", 63mm × 88mm). Tested with:

- **Pokemon TCG** — all eras (Base Set through Scarlet & Violet and beyond)
- **Magic: The Gathering** — standard and extended art frames
- **Yu-Gi-Oh!** — slightly smaller (59mm × 86mm) but the pipeline handles this fine
- **Disney Lorcana** — standard TCG size
- **One Piece Card Game** — standard TCG size
- **Flesh and Blood** — standard TCG size
- **Digimon Card Game** — standard TCG size

Japanese-size cards (59mm × 86mm, used by Yu-Gi-Oh and some Japanese exclusives) work without adjustment — the corner radius and aspect ratio are close enough that the same pipeline handles both sizes.

## Prerequisites

**Required:**
- Python 3 with `opencv-python-headless` (`pip3 install opencv-python-headless`)
- Network scanner with eSCL support (most modern HP, Canon, Epson, Brother scanners)

**Optional:**
- `ImageMagick` (`brew install imagemagick` on macOS) — needed for HEIC conversion in photo/file mode
- `pytesseract` + Tesseract OCR — only for fully automated batch processing without human review. For normal use, the AI reads card images visually, which is more reliable than OCR on stylized card fonts.

Check prerequisites before first scan:

```bash
python3 -c "import cv2; print('OpenCV:', cv2.__version__)"
```

## Configuration

Preferences are loaded from a config file so you don't have to set them up every session. The skill checks for config files in this order (first found wins):

1. **Tool-specific config** — for the AI tool currently running:
   - Claude Code: `.claude/trading-card-scanner.json`
   - Cursor: `.cursor/trading-card-scanner.json`
   - Windsurf: `.windsurf/trading-card-scanner.json`
   - Other tools: `.{tool-name}/trading-card-scanner.json`
2. **Generic config** — `.trading-card-scanner.json` in the project root
3. **Home directory** — `~/.trading-card-scanner.json` (user-wide defaults)

If no config file exists, the skill runs setup (Step 1b) and saves preferences to the tool-specific location.

### Config file format

```json
{
  "outputSizes": ["web", "hires"],
  "format": "webp",
  "scanDpi": 600,
  "metadata": "csv",
  "defaultOutputDir": "~/Downloads",
  "quality": {
    "web": 75,
    "social": 80,
    "hires": 80,
    "full": 90
  },
  "transparentBackground": true
}
```

All fields are optional — missing fields use defaults. To reconfigure, run `/trading-card-scanner setup` or delete the config file.

## Workflow

### Step 0: Input method

Ask the user how they want to input the card:

1. **Scan** — use a network scanner (requires eSCL-compatible scanner on the network)
2. **Photo/file** — provide a single image file (HEIC, JPG, PNG, WebP, etc.)
3. **Batch folder** — point to a folder of card images to process them all

If the user provides a file path, skip to **Photo/file mode**. If they provide a folder path, skip to **Batch mode**.

**Photo/file mode:**
1. Convert to a standard format if needed: `magick input.heic /tmp/card_scan.jpg`
2. Skip Steps 1a and 3 (scanner discovery and scanning)
3. Jump directly to Step 1b (output preferences) then Step 4 (OpenCV processing)
4. For photos with busy backgrounds, the threshold may need lowering (200–220)
5. For photos taken at an angle, the card detection still works — `minAreaRect` handles rotation

**Batch folder mode:**
1. List all image files in the folder: `*.jpg`, `*.jpeg`, `*.png`, `*.heic`, `*.webp`
2. Show the user how many images were found and ask to confirm
3. Run Steps 1b (output preferences — once for all cards) then Steps 4–8 for each image
4. For each image, show the result and detected info — let the user confirm or correct
5. The AI visually identifies each card; for headless batch, pytesseract can auto-name if installed
6. Generate a single CSV log covering all cards in the batch
7. At the end, show a summary: total cards processed, total file size, output directory

### Step 1: Setup (first run or when user wants to reconfigure)

#### 1a. Discover scanner (scan mode only)

Auto-discover eSCL scanners on the local network.

**macOS:**
```bash
dns-sd -B _uscan._tcp local. &
DNSSD_PID=$!
sleep 3
kill $DNSSD_PID 2>/dev/null
```

**Linux:**
```bash
avahi-browse -t _uscan._tcp 2>/dev/null || echo "Install avahi-utils: sudo apt install avahi-utils"
```

This lists available scanners. For each discovered scanner, resolve its address:

**macOS:**
```bash
dns-sd -L "<scanner-name>" _uscan._tcp local. &
DNSSD_PID=$!
sleep 3
kill $DNSSD_PID 2>/dev/null
```

**Linux:**
```bash
avahi-resolve-host-name "<scanner-hostname>.local"
```

Then resolve the hostname to an IP or use the `.local` address directly. Verify connectivity:

```bash
curl -s "http://<scanner-address>/eSCL/ScannerCapabilities" | head -50
```

If auto-discovery fails, ask the user for the scanner's IP address or hostname manually.

**Store the scanner address for the session** — don't re-discover on every scan.

#### 1b. Output preferences

**Check for saved preferences first.** Look for a config file (see Configuration section above). If config exists, use it and tell the user what settings are being used — skip the setup questions entirely. Only ask if no config exists, or if the user explicitly asks to change settings (`/trading-card-scanner setup`).

When preferences change (user picks different options or asks to update), save the updated config file.

**Use the `AskUserQuestion` tool** for all setup questions — present options as selectable choices, not text the user has to type. This is faster and more user-friendly.

If the user already specified an output directory (e.g., "save to ~/Downloads"), skip that question and use it directly. Only ask about settings not already provided.

Use up to 4 questions per `AskUserQuestion` call. Group related questions together:

**Question 1 — Output sizes** (multiSelect: true):
- **Web (Recommended)** — 600×838px, ~150KB — optimized for websites
- **Social** — 1080×1510px, ~400KB — sized for Instagram/social media
- **High-res** — 1468×2048px, ~900KB — suitable for zoom/download
- **Full quality** — original scan resolution, lossless — best for archival

**Question 2 — Format** (multiSelect: false):
- **WebP (Recommended)** — best compression with transparent background
- **PNG** — lossless with transparency, larger files
- **JPEG** — smallest files, no transparency (white background)

**Question 3 — Scan DPI** (multiSelect: false, scan mode only — skip for photo/batch):
- **600 DPI (Recommended)** — best quality, ~22 second scan time
- **300 DPI** — faster scan (~12 seconds), good for web use

**Question 4 — Metadata output** (multiSelect: false):
- **CSV (Recommended)** — log card info to a CSV file
- **Markdown** — one .md file per card with detected info
- **Both** — markdown per card + CSV log
- **None** — just the image files

**If user selects CSV or Both — CSV follow-up:**

Before scanning, check for any existing `*.csv` files in the output directory. Use this to decide what to ask:

- **If a CSV file exists in the output directory:** Ask (via `AskUserQuestion`) whether to append to the existing file (show the filename) or create a new `cards.csv`. If multiple CSVs exist, list them as options.
- **If no CSV exists in the output directory:** Ask whether to create a new `cards.csv` in the output directory, or append to an existing CSV elsewhere (user provides the path via "Other"). If the user provides a path, validate it exists before proceeding.

This way the user can maintain a single running log across multiple scan sessions.

**Derived defaults (don't ask):**
- Quality: 75 for web, 80 for high-res/social, 90 for full quality (PNG is always lossless)
- Transparent background: yes for WebP/PNG, white fill for JPEG
- Output directory: `./output/` unless user specified one. Expand `~` to home. Create if needed.

**Remember these preferences for the session.** Don't ask again unless the user says `/trading-card-scanner setup` or asks to change settings.

### Step 2: Card placement

Cards are always face-down on a flatbed scanner — don't ask about this. If context implies the user is ready (they asked to scan), proceed directly to scanning. If you need a readiness check (e.g., the user hasn't explicitly said to scan yet), include a simple "Ready to scan?" option in the `AskUserQuestion` setup questions from Step 1b rather than asking separately.

### Step 3: Scan via eSCL

Submit a scan job. Adjust `XResolution`/`YResolution` based on the DPI preference from Step 1.

```bash
curl -s -X POST "http://<scanner-address>/eSCL/ScanJobs" \
  -H "Content-Type: text/xml" \
  -d '<?xml version="1.0" encoding="UTF-8"?>
<scan:ScanSettings xmlns:scan="http://schemas.hp.com/imaging/escl/2011/05/03" xmlns:pwg="http://www.pwg.org/schemas/2010/12/sm">
  <pwg:Version>2.5</pwg:Version>
  <scan:Intent>Photo</scan:Intent>
  <pwg:ScanRegions>
    <pwg:ScanRegion>
      <pwg:ContentRegionUnits>escl:ThreeHundredthsOfInches</pwg:ContentRegionUnits>
      <pwg:XOffset>0</pwg:XOffset>
      <pwg:YOffset>0</pwg:YOffset>
      <pwg:Width>2550</pwg:Width>
      <pwg:Height>3508</pwg:Height>
    </pwg:ScanRegion>
  </pwg:ScanRegions>
  <pwg:DocumentFormat>image/jpeg</pwg:DocumentFormat>
  <scan:ColorMode>RGB24</scan:ColorMode>
  <scan:XResolution>DPI_VALUE</scan:XResolution>
  <scan:YResolution>DPI_VALUE</scan:YResolution>
  <pwg:InputSource>Platen</pwg:InputSource>
</scan:ScanSettings>' -D - -o /dev/null
```

Replace `DPI_VALUE` with the user's chosen DPI (300 or 600). The scan region covers the full scanner bed (8.5" × 11.7") — the OpenCV pipeline handles card detection and cropping.

Extract the scan job URL from the `Location:` header, then wait and download:

- **300 DPI:** wait ~12 seconds
- **600 DPI:** wait ~22 seconds

```bash
sleep <wait-time> && curl -s -o /tmp/card_scan.jpg "<location-url>/NextDocument"
```

Verify the download succeeded (HTTP 200, file size > 500KB).

### Step 4: Process with OpenCV

This is the core image processing pipeline. It detects the card on the white scanner bed, straightens it, crops with clean edges, applies rounded corners, and detects front/back.

```python
import cv2
import numpy as np
import sys

img = cv2.imread("/tmp/card_scan.jpg")
if img is None:
    print("ERROR: Could not read scan file")
    sys.exit(1)

h, w = img.shape[:2]

# Rotate to portrait if needed
if w > h:
    img = cv2.rotate(img, cv2.ROTATE_90_COUNTERCLOCKWISE)
    h, w = img.shape[:2]

# Find the card via thresholding (card is darker than white scanner bed)
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
_, thresh = cv2.threshold(gray, 230, 255, cv2.THRESH_BINARY_INV)
contours, _ = cv2.findContours(thresh, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)

if not contours:
    print("ERROR: No card detected. Try lowering threshold or check card placement.")
    sys.exit(1)

largest = max(contours, key=cv2.contourArea)

# Validate contour is card-sized (at least 10% of image area)
if cv2.contourArea(largest) < (h * w * 0.10):
    print("WARNING: Detected contour is very small — may not be a card")

# Get the minimum area rotated rectangle (perfectly straight edges)
rect = cv2.minAreaRect(largest)
center, (rw, rh), angle = rect

# Ensure portrait orientation
if rw > rh:
    rw, rh = rh, rw
    angle += 90

# If angle is large (card placed sideways on scanner), pre-rotate the
# entire image by 90° so the residual angle is small. This prevents
# clipping — warpAffine only outputs to the original canvas size, so
# if the card center is near an edge, a large rotation pushes it out.
if abs(angle) > 45:
    img = cv2.rotate(img, cv2.ROTATE_90_CLOCKWISE)
    h, w = img.shape[:2]
    # Re-detect after rotation
    gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
    _, thresh = cv2.threshold(gray, 230, 255, cv2.THRESH_BINARY_INV)
    contours, _ = cv2.findContours(thresh, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
    largest = max(contours, key=cv2.contourArea)
    rect = cv2.minAreaRect(largest)
    center, (rw, rh), angle = rect
    if rw > rh:
        rw, rh = rh, rw
        angle += 90

# Straighten by rotating around card center
M = cv2.getRotationMatrix2D(center, angle, 1.0)
rotated = cv2.warpAffine(img, M, (w, h), flags=cv2.INTER_CUBIC,
                          borderMode=cv2.BORDER_REPLICATE)

# Crop to the axis-aligned card rectangle
cx, cy = int(center[0]), int(center[1])
half_w, half_h = int(rw / 2), int(rh / 2)
card_crop = rotated[max(0, cy - half_h):cy + half_h,
                     max(0, cx - half_w):cx + half_w]
crop_h, crop_w = card_crop.shape[:2]

# Inset by 2% to remove scanner-edge artifacts
inset_x = int(crop_w * 0.02)
inset_y = int(crop_h * 0.02)
card_crop = card_crop[inset_y:crop_h - inset_y, inset_x:crop_w - inset_x]
crop_h, crop_w = card_crop.shape[:2]

# --- Front/back detection ---
# Each TCG has a distinctive card back. Detect by HSV color analysis
# of the center 40% of the card image.
center_region = card_crop[int(crop_h*0.3):int(crop_h*0.7), int(crop_w*0.3):int(crop_w*0.7)]
hsv = cv2.cvtColor(center_region, cv2.COLOR_BGR2HSV)
total_pixels = center_region.shape[0] * center_region.shape[1]

def pct(mask):
    return np.count_nonzero(mask) / total_pixels

# Color masks
red = pct(cv2.inRange(hsv, (0,80,80), (10,255,255)) | cv2.inRange(hsv, (170,80,80), (180,255,255)))
brown = pct(cv2.inRange(hsv, (10,150,80), (25,255,180)))
blue_dark = pct(cv2.inRange(hsv, (100,150,30), (120,255,80)))
blue_mid = pct(cv2.inRange(hsv, (100,80,80), (130,255,255)))
indigo = pct(cv2.inRange(hsv, (105,180,40), (125,255,120)))
gold = pct(cv2.inRange(hsv, (20,150,150), (35,255,240)))
teal = pct(cv2.inRange(hsv, (85,150,30), (115,255,160)))
dark_red = pct(cv2.inRange(hsv, (0,180,60), (8,255,160)))
gray_low_sat = pct(cv2.inRange(hsv, (0,0,20), (180,50,70)))
dark_maroon = pct(cv2.inRange(hsv, (0,100,40), (15,220,120)))

# Game-specific back detection profiles
detected_back = None
if red > 0.15 and blue_mid > 0.10:
    detected_back = "Pokemon"        # Red border + blue center
elif brown > 0.10 and blue_dark > 0.08:
    detected_back = "Magic"          # Brown/amber + dark blue oval
elif dark_maroon > 0.20:
    detected_back = "Yu-Gi-Oh"       # Dark maroon/brown spiral
elif indigo > 0.15 and gold > 0.05:
    detected_back = "Lorcana"        # Deep indigo + gold crest
elif dark_red > 0.20 and blue_mid < 0.05:
    detected_back = "One Piece"      # Crimson (red without blue)
elif teal > 0.20:
    detected_back = "Digimon"        # Navy-teal digital pattern
elif gray_low_sat > 0.30 and gold > 0.03:
    detected_back = "Flesh and Blood" # Dark gray + gold accents

is_back = detected_back is not None
print(f"SIDE: {'back (' + detected_back + ')' if is_back else 'front'}")

# Create rounded corner mask — standard TCG card radius ≈ 3.5% of width
corner_radius = int(crop_w * 0.035)
mask = np.zeros((crop_h, crop_w), dtype=np.uint8)
cv2.rectangle(mask, (corner_radius, 0), (crop_w - corner_radius, crop_h), 255, -1)
cv2.rectangle(mask, (0, corner_radius), (crop_w, crop_h - corner_radius), 255, -1)
cv2.circle(mask, (corner_radius, corner_radius), corner_radius, 255, -1)
cv2.circle(mask, (crop_w - corner_radius, corner_radius), corner_radius, 255, -1)
cv2.circle(mask, (corner_radius, crop_h - corner_radius), corner_radius, 255, -1)
cv2.circle(mask, (crop_w - corner_radius, crop_h - corner_radius), corner_radius, 255, -1)

# Apply alpha channel for transparency
bgra = cv2.cvtColor(card_crop, cv2.COLOR_BGR2BGRA)
bgra[:, :, 3] = mask

# Save the full-resolution BGRA for generating output sizes
cv2.imwrite("/tmp/card_processed.png", bgra)

print(f"Processed: {crop_w}x{crop_h}")
```

**Key design decisions:**
- **`minAreaRect`** — gives perfectly straight edges (not the wobbly contour of the physical card)
- **Pre-rotation for sideways cards** — prevents clipping when card angle exceeds ±45°
- **2% inset** — cleanly removes scanner-edge bleed without losing card content
- **3.5% corner radius** — matches the standard TCG card corner radius
- **Front/back detection inline** — avoids reading the image twice; uses HSV color analysis of the center region

**Use the front/back result to:**
- **Front:** proceed to card identification (Step 5), use card info for filename
- **Back:** skip card identification, append `-back` to the filename

If a back is detected, ask the user if they'd also like to scan the front. Do not prompt the other way around (front detected → ask about back).

When both front and back exist for the same card, they should share the same base filename with `-front` and `-back` suffixes. If only the front exists, no `-front` suffix is needed — it's only added when a back is also present.

### Step 5: Verify and identify

Show the processed image to the user using the Read tool (`/tmp/card_processed.png` or the generated web-size output). In a single step:

1. **Verify image quality:**
   - Perfectly straight edges (no wobble)
   - Clean rounded corners with transparent background
   - Full card content preserved (nothing cut off by the 2% inset)
   - Card is right-side up
   - Good quality, no artifacts

2. **Identify card info** (front side only) — as a multimodal AI, you can read card details directly from the image. This is more reliable than OCR on stylized card fonts. Identify:
   - **Card name** (e.g., "Magikarp", "Black Lotus", "Elsa, Spirit of Winter")
   - **Set name** (e.g., "Base Set", "Alpha", "The First Chapter")
   - **Card number** (e.g., "35/102", "123/165")
   - **HP / stats** (if applicable)
   - **Illustrator / artist** (if visible)

3. **Present findings to the user for confirmation** before using them for filenames and metadata. If anything is unclear or unreadable, ask the user.

**Fallback for batch/headless processing:** If pytesseract is installed, it can be used for fully automated batch processing without the AI in the loop. Results are less reliable and should be reviewed after processing.

### Step 6: Generate output files

Using the verified card info, generate filenames and output files in all requested sizes/formats.

#### Filename format

```
{card-name}-{set-name}-{card-number}[-{side}][-{size-label}].{ext}
```

Rules:
- Lowercase, hyphens for spaces, strip special characters (apostrophes, periods, commas)
- Card number: replace `/` with `-of-` (e.g., `35/102` → `35-of-102`)
- Side: `-back` for card backs. No suffix for fronts unless a back also exists, then `-front`
- Size label appended only when generating multiple sizes (e.g., `-web`, `-hires`, `-social`, `-full`)
- If only one size, no size label
- Examples:
  - `magikarp-base-set-35-of-102.webp` (single size, front only)
  - `magikarp-base-set-35-of-102-web.webp` (multi-size, front only)
  - `magikarp-base-set-35-of-102-back.webp` (card back, single size)
  - `magikarp-base-set-35-of-102-front-web.webp` (front when back also exists, multi-size)
  - `black-lotus-alpha-232-of-295-hires.webp`
  - `elsa-spirit-of-winter-the-first-chapter-41-of-204.webp`

#### Generate each requested size

For each size the user selected in Step 1b, generate the output using this Python template:

```python
import cv2
import numpy as np
import os

bgra = cv2.imread("/tmp/card_processed.png", cv2.IMREAD_UNCHANGED)

# --- Configuration (set per output) ---
OUTPUT_PATH = "<output-dir>/<filename>.<ext>"
WIDTH = <width>
HEIGHT = <height>
FORMAT = "<webp|png|jpg>"
QUALITY = <quality>
TRANSPARENT = <True|False>
BG_COLOR = (255, 255, 255)  # Used when TRANSPARENT=False (BGR)

# Resize
resized = cv2.resize(bgra, (WIDTH, HEIGHT), interpolation=cv2.INTER_LANCZOS4)

# Clean up alpha (remove anti-aliasing fuzz from resize)
resized[:, :, 3] = np.where(resized[:, :, 3] > 127, 255, 0).astype(np.uint8)

if FORMAT == "jpg" or not TRANSPARENT:
    # Flatten alpha onto solid background
    alpha = resized[:, :, 3:4] / 255.0
    bgr = resized[:, :, :3]
    bg = np.full_like(bgr, BG_COLOR)
    composited = (bgr * alpha + bg * (1 - alpha)).astype(np.uint8)
    if FORMAT == "jpg":
        cv2.imwrite(OUTPUT_PATH, composited, [cv2.IMWRITE_JPEG_QUALITY, QUALITY])
    elif FORMAT == "webp":
        cv2.imwrite(OUTPUT_PATH, composited, [cv2.IMWRITE_WEBP_QUALITY, QUALITY])
    else:
        cv2.imwrite(OUTPUT_PATH, composited)
elif FORMAT == "webp":
    cv2.imwrite(OUTPUT_PATH, resized, [cv2.IMWRITE_WEBP_QUALITY, QUALITY])
elif FORMAT == "png":
    cv2.imwrite(OUTPUT_PATH, resized)

size_kb = os.path.getsize(OUTPUT_PATH) // 1024
print(f"Saved: {OUTPUT_PATH} ({size_kb}KB)")
```

#### Size presets reference

| Preset | Dimensions | Default format | Default quality | Typical size |
|--------|-----------|---------------|-----------------|-------------|
| Web | 600×838 | WebP | 75 | ~150KB |
| Social | 1080×1510 | WebP | 80 | ~400KB |
| High-res | 1468×2048 | WebP | 80 | ~900KB |
| Full quality | Original scan size | PNG | lossless | ~3–8MB |
| Custom | User-defined | User-defined | User-defined | Varies |

All dimensions maintain the standard trading card **5:7 aspect ratio** (63mm × 88mm).

### Step 7: Generate metadata (if configured)

#### Markdown file (one per card)

Save as `{filename}.md` alongside the image:

```markdown
# {Card Name}

| Field | Value |
|-------|-------|
| **Game** | {Pokemon / Magic / Yu-Gi-Oh / Lorcana / etc.} |
| **Set** | {Set Name} |
| **Card Number** | {Card Number} |
| **HP** | {HP} |
| **Illustrator** | {Illustrator} |
| **Side** | {front/back} |
| **Source** | {scan/photo/batch} |
| **Date** | {YYYY-MM-DD} |
| **DPI** | {DPI or "N/A" for photos} |
| **Files** | {list of generated filenames} |
```

#### CSV log

If the file doesn't exist, create it with a header row:

```csv
date,game,card_name,set_name,card_number,hp,illustrator,side,source,dpi,files
```

Append one row per scan:

```csv
2026-03-11,Pokemon,Magikarp,Base Set,35/102,30,Mitsuhiro Arita,front,scan,600,magikarp-base-set-35-of-102-web.webp;magikarp-base-set-35-of-102-hires.webp
2026-03-11,Pokemon,Magikarp,Base Set,35/102,,,back,scan,600,magikarp-base-set-35-of-102-back-web.webp
```

- `game`: Pokemon, Magic, Yu-Gi-Oh, Lorcana, etc.
- `side`: `front` or `back`
- `source`: `scan`, `photo`, or `batch` (how the image was input)
- For backs, HP/illustrator are left empty

Multiple filenames are separated by semicolons.

### Step 8: Confirm

Tell the user:
- Which files were saved and their sizes
- The output directory path
- If CSV was updated, how many total cards are logged

Then use `AskUserQuestion` to ask what to do next:

- **Scan another card** — go to Step 3 (reuse session settings)
- **Change settings** — go to Step 1b
- **Done** — end the session

## Tuning notes

| Parameter | Default | When to adjust |
|-----------|---------|----------------|
| `threshold` | 230 | Lower to 200–220 for cards with white borders or non-white scanner beds |
| `inset` | 0.02 (2%) | Increase to 0.03 if scanner artifacts persist at edges |
| `corner_radius` | 0.035 (3.5%) | Standard TCG card radius — rarely needs changing |
| Contour area check | 10% of image | Lower if scanning a mini card or using a very large scanner bed |

## Troubleshooting

- **No scanners found:** On macOS, run `dns-sd -B _uscan._tcp local.` and wait 5 seconds. On Linux, run `avahi-browse -t _uscan._tcp`. Scanner must be on the same network and powered on. Most modern wireless printers support eSCL.
- **Scanner not responding to scan jobs:** Verify with `curl -s "http://<address>/eSCL/ScannerStatus"` — check it's idle, not in error state.
- **Scan returns blank/tiny file:** Card wasn't on the glass yet — ask user to place it and re-scan.
- **OpenCV can't find contour:** Lower threshold or ensure card isn't at the very edge of the scanner glass.
- **Card is upside-down:** The 90° CW pre-rotation may flip depending on card placement. Fix by changing `ROTATE_90_CLOCKWISE` to `ROTATE_90_COUNTERCLOCKWISE`, or add `card_crop = cv2.rotate(card_crop, cv2.ROTATE_180)` after cropping.
- **Top/bottom clipped off:** Card was placed sideways and the pre-rotation didn't trigger. Check the `abs(angle) > 45` condition.
- **Edges not straight:** Ensure the pipeline uses `minAreaRect` (not raw contour) for the mask.
- **White fringe at edges:** Increase inset from 0.02 to 0.03.
- **Card info wrong:** Visual identification is usually accurate but can miss small text. Always confirm with the user before using for filenames.
- **pytesseract not found:** Only needed for headless batch processing. Install with `pip3 install pytesseract` and `brew install tesseract` if needed. For normal use, the AI reads card images visually.
- **Back detected as front (or vice versa):** HSV color profiles exist for Pokemon, MTG, Yu-Gi-Oh, Lorcana, One Piece, Digimon, and Flesh and Blood. Custom sleeves, foil backs, or less common TCGs may not be detected — the user can manually override.
- **Batch: too many images to verify one-by-one:** For large batches, offer a "trust mode" where processing continues without per-card verification, and the user reviews the output folder afterwards.

## Roadmap

Features planned for future versions:

- **Multi-card scanning** — detect and crop multiple cards from a single scan (e.g., 4-up layout on scanner bed). Would use contour detection to find all card-sized rectangles, process each independently, and save as separate files. Major time saver for large collections.
- **Toploader/sleeve detection** — detect when a card is inside a toploader or penny sleeve and adjust the threshold/inset to crop through the plastic to the card edge.
- **Set symbol recognition** — use template matching or a trained classifier to identify the set from the set symbol icon, removing the need for manual set name entry.

