# Trading Card Scanner

An AI skill for scanning and processing trading cards into production-ready digital images. Works with Pokemon, Magic: The Gathering, Yu-Gi-Oh!, Disney Lorcana, One Piece, Digimon, Flesh and Blood, and any standard-sized TCG card.

## What it does

Place a card on your scanner, run `/trading-card-scanner`, and get a perfectly cropped, straightened, production-ready image with transparent background and rounded corners matching the real card.

Also works with photos and existing image files — no scanner required.

## Usage

```
/trading-card-scanner          # Start scanning (loads saved preferences or runs setup)
/trading-card-scanner setup    # Reconfigure output preferences
```

## Features

- **eSCL scanner auto-discovery** — finds compatible scanners on your network (macOS + Linux)
- **OpenCV image processing** — card detection, straightening, cropping with perfectly straight edges
- **Transparent background** — rounded corners matching the physical card (3.5% radius)
- **Multi-game back detection** — automatically identifies card backs for Pokemon, MTG, Yu-Gi-Oh, Lorcana, One Piece, Digimon, and Flesh and Blood
- **Visual card identification** — the AI reads card name, set, number, artist directly from the image
- **Smart filenames** — auto-generated from card info (e.g., `magikarp-base-set-35-of-102.webp`)
- **Flexible output** — multiple sizes (web/social/hires/full), formats (WebP/PNG/JPEG), quality levels
- **Metadata logging** — optional markdown per card and/or CSV log of all scans
- **Persistent config** — preferences saved across sessions via JSON config files
- **Photo + batch processing** — works with phone photos and bulk folder processing

## Prerequisites

```bash
pip3 install opencv-python-headless   # Required
brew install imagemagick              # Optional (macOS, for HEIC conversion)
```

## Project structure

```
.claude/skills/trading-card-scanner/SKILL.md   # The skill definition
output/                                         # Default output directory
```

## Configuration

Preferences are saved to `trading-card-scanner.json` in your AI tool's config directory (e.g., `.claude/`, `.cursor/`), or `.trading-card-scanner.json` at the project root for tool-agnostic use. See the skill file for full config format.

## License

MIT
