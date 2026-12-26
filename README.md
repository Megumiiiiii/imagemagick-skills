# imagemagick-skills

An advanced, cross-platform **ImageMagick 7 (`magick`)** agent skill for Windows PowerShell 5.1/7+, Linux, and macOS.

Designed as the image-editing counterpart to FFmpeg skills — covering inspection, smart resize/crop, format optimization, alpha masks, drop shadows, blend modes, color grading, typography, contact sheets, and batch automation.

## What's Inside

- [`SKILL.md`](SKILL.md) — Core ImageMagick 7 agent instructions, PowerShell 5.1-safe executable resolver, safety rules, CLI patterns, and troubleshooting.
- [`references/recipes.md`](references/recipes.md) — Multi-step production recipes (YouTube thumbnail, circular avatar with ring, before/after comparison, batch watermark, responsive WebP set, neon glow text).

## Prerequisites

- **ImageMagick 7** (`magick` available on `PATH`, or installed under `C:\Program Files\ImageMagick-*` on Windows).

Install:
- **Windows:** `winget install ImageMagick.ImageMagick`
- **macOS:** `brew install imagemagick`
- **Ubuntu/Debian:** `sudo apt install imagemagick`

## Installation

Clone this repository into your agent's skills directory:

- **Antigravity:** `~/.gemini/config/skills/imagemagick-skills`
- **Claude Code:** `~/.claude/skills/imagemagick-skills`
- **GitHub Copilot / Codex:** `~/.codex/skills/imagemagick-skills` (or `.github/skills/imagemagick-skills`)

```bash
git clone https://github.com/Megumiiiiii/imagemagick-skills.git ~/.gemini/config/skills/imagemagick-skills
```

## License

[MIT](LICENSE)
