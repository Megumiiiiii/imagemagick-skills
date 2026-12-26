---
name: imagemagick-skills
description: Edit, transform, composite, optimize, and inspect images locally using ImageMagick 7 (`magick`). Supports resizing, smart cropping, aspect-ratio conversion, format conversion (PNG/JPG/WebP/AVIF/ICO/GIF), alpha masks, drop shadows, blend modes, color grading, blur/glow/vignette effects, typography/text overlays, watermarks, contact sheets, and batch processing. Use whenever the user mentions editing images, thumbnails, wallpapers, avatars, screenshots, cropping, resizing, watermarking, converting formats, or ImageMagick. Cross-platform for Windows PowerShell 5.1/7+, Linux, and macOS.
compatibility: Requires ImageMagick 7 (`magick` on PATH or installed under `C:\Program Files\ImageMagick-*` on Windows).
---

# ImageMagick 7 Skill (`imagemagick-skills`)

Fast, deterministic local image manipulation with **ImageMagick 7 (`magick`)** across Windows PowerShell 5.1/7+, Linux, and macOS.

For complete multi-step production pipelines (YouTube thumbnails, circular avatars, before/after comparisons, batch watermarks, responsive web sets, neon glow text), see [references/recipes.md](references/recipes.md).

---

## 1. Executable Resolution & Safety Rules

### Resolve `magick`

**Windows PowerShell 5.1 & 7+ (do NOT use `?.` — incompatible with PowerShell 5.1):**
```powershell
$cmd = Get-Command magick -ErrorAction SilentlyContinue
$magick = if ($cmd) {
    $cmd.Source
} else {
    Get-ChildItem "C:\Program Files\ImageMagick-*\magick.exe" -ErrorAction SilentlyContinue |
        Select-Object -First 1 -ExpandProperty FullName
}
if (-not $magick) { throw "ImageMagick 7 (magick.exe) not found. Install via: winget install ImageMagick.ImageMagick" }
```

**Bash (Linux / macOS):**
```bash
command -v magick >/dev/null 2>&1 || { echo "ImageMagick 7 (magick) not found."; exit 1; }
```

### Mandatory Safety Rules
1. **Always use `magick` (not `convert`).** On Windows, `convert.exe` in `System32` is a FAT→NTFS disk utility.
2. **Always quote file paths** and special ImageMagick arguments (`^`, `!`, `(`, `)`, `%`, `>`).
3. **Never overwrite the source image unless explicitly requested.** Write to a new output file first.
4. **Orient before editing photos:** add `-auto-orient` right after the input filename for JPEGs/phone photos so EXIF rotation is applied before resize/crop.
5. **Strip metadata for web/public outputs:** add `-strip` when EXIF/ICC bloat isn't needed.
6. **Clamp HDRI outputs:** ImageMagick Q16-HDRI can produce values outside `0..1` during heavy sharpening/glow/math; add `-clamp` before saving to integer formats if you see banding or wrap-around.
7. **Always inspect output dimensions and visually check critical renders** when designing thumbnails, text overlays, or composites.

---

## 2. Inspection & Metadata

```powershell
# Compact info: filename, dimensions, format, colorspace, size
& $magick identify -format "%f | %wx%h | %m | %[colorspace] | %b`n" "input.png"

# Aspect ratio and megapixels
& $magick identify -format "w=%w h=%h ratio=%[fx:w/h] mp=%[fx:w*h/1000000]`n" "input.png"

# Verify whether alpha channel is actually used
& $magick identify -format "%[channels] opaque=%[opaque]`n" "input.png"

# Batch inspect a folder (PowerShell)
Get-ChildItem "images\*" -Include *.png,*.jpg,*.jpeg,*.webp | ForEach-Object {
    & $magick identify -format "%f: %wx%h (%b)`n" $_.FullName
}
```

```bash
# Bash equivalents
magick identify -format "%f | %wx%h | %m | %[colorspace] | %b\n" "input.png"
magick identify -format "%f | %wx%h | %m | %b\n" images/*.{png,jpg,jpeg,webp} 2>/dev/null
```

---

## 3. Resize, Smart Crop & Aspect Ratios

| Goal | Geometry | Behavior |
|---|---|---|
| Fit inside box | `1920x1080` | Preserves aspect ratio, never crops |
| Downscale only | `"1920x1080>"` | Leaves smaller images untouched |
| Upscale only | `"1920x1080<"` | Leaves larger images untouched |
| Fill & center-crop | `"1280x720^" -gravity center -extent 1280x720` | Exact output size, crops overflow |
| Fit & letterbox/pad | `1280x720 -background "#0d0e16" -gravity center -extent 1280x720` | Exact size, no cropping |
| Exact stretch (rare) | `"1280x720!"` | Ignores aspect ratio |
| By width or height | `1280x` or `x720` | Auto-calculates other dimension |

**Common social/media sizes:** YouTube thumbnail `1280x720` · 1080p `1920x1080` · 4K `3840x2160` · Square avatar `512x512` · Vertical reel/cover `1080x1920` · OpenGraph `1200x630`.

```powershell
# High-quality downscale (Lanczos) with subtle sharpening
& $magick "in.png" -auto-orient -filter Lanczos -resize "1920x1080>" -unsharp "0x0.6+0.6+0.02" "out.png"

# Exact fill + crop (16:9 YouTube thumbnail)
& $magick "in.jpg" -auto-orient -resize "1280x720^" -gravity center -extent 1280x720 -quality 90 "thumb.jpg"

# Exact fit + pad (blurred background instead of solid bars)
& $magick "in.jpg" -auto-orient `
    "(" -clone 0 -resize "1280x720^" -gravity center -extent 1280x720 -blur 0x24 -modulate 75,110,100 ")" `
    "(" -clone 0 -resize "1280x720" ")" `
    -delete 0 -gravity center -composite "padded.jpg"
```

---

## 4. Format Conversion & Optimization

```powershell
# JPEG (progressive, web-friendly, target quality 85–90)
& $magick "in.png" -strip -interlace Plane -sampling-factor 4:2:0 -quality 86 "out.jpg"

# WebP (lossy, great compression for web/Discord)
& $magick "in.png" -strip -quality 82 -define webp:method=6 "out.webp"

# WebP (lossless, preserves exact alpha/pixels)
& $magick "in.png" -define webp:lossless=true "out.webp"

# PNG (smaller lossless file)
& $magick "in.png" -strip -define png:compression-level=9 "out.png"

# Multi-resolution Windows .ico from a square PNG
& $magick "icon.png" -define icon:auto-resize="256,128,64,48,32,16" "app.ico"

# AVIF (if delegate is compiled in)
& $magick "in.png" -strip -quality 60 "out.avif"
```

---

## 5. Compositing, Masks, Shadows & Blend Modes

Use `(` and `)` to isolate sub-operations. In PowerShell, always quote parentheses as `"("` and `")"`; in Bash, escape them as `\(` and `\)`.

```powershell
# Corner watermark / logo overlay
& $magick "base.png" "(" "logo.png" -resize "220x" ")" -gravity southeast -geometry +28+28 -composite "out.png"

# Opacity adjustment on overlay (50%)
& $magick "base.png" "(" "wm.png" -alpha set -channel A -evaluate multiply 0.5 +channel ")" -gravity center -composite "out.png"

# Rounded corners mask (radius 32px)
& $magick "in.png" -alpha set `
    "(" +clone -alpha extract -draw "fill black polygon 0,0 0,32 32,0 fill white circle 32,32 32,0" `
    "(" +clone -flip ")" -compose Multiply -composite `
    "(" +clone -flop ")" -compose Multiply -composite ")" `
    -alpha off -compose CopyOpacity -composite "rounded.png"

# Drop shadow under a transparent PNG
& $magick "subject.png" "(" +clone -background black -shadow "65x14+0+10" ")" +swap -background none -layers merge +repage "shadowed.png"

# Blend modes (replace Screen with Multiply, Overlay, SoftLight, HardLight, Darken, Lighten)
& $magick "base.png" "flare.png" -compose Screen -composite "blended.png"
```

---

## 6. Color Grading & Visual Effects

```powershell
# Brighten (+8%), saturate (+18%), keep hue (100)
& $magick "in.png" -modulate 108,118,100 "out.png"

# Punchy film-like contrast (sigmoidal S-curve)
& $magick "in.png" -sigmoidal-contrast "4,50%" -clamp "out.png"

# Auto-levels / normalize white & black points
& $magick "in.png" -auto-level -clamp "out.png"

# Subtle vignette (radial darkening)
& $magick "in.png" -background black -vignette "0x80" "out.png"

# Bloom / soft glow (bright areas bleed outward via Screen blend)
& $magick "in.png" "(" +clone -threshold 65% -blur 0x16 ")" -compose Screen -composite -clamp "glow.png"

# Crisp unsharp mask
& $magick "in.png" -unsharp "0x1+0.8+0.03" -clamp "sharp.png"
```

---

## 7. Typography & Text Overlays

List installed fonts before specifying `-font`:
```powershell
& $magick -list font | Select-String "Font:" | Select-Object -First 40
```

```powershell
# Simple bottom caption strip with word wrap (`caption:` auto-wraps; `label:` stays single-line)
& $magick "in.png" -gravity south `
    "(" -size 1160x -background none -fill white -stroke "#000000cc" -strokewidth 6 -font "Arial-Bold" -gravity center caption:"Your Title Here" -stroke none -annotate +0+0 "Your Title Here" ")" `
    -geometry +0+40 -composite "captioned.png"

# Annotate directly with shadow
& $magick "in.png" -font "Segoe-UI-Bold" -pointsize 64 -gravity southeast `
    -fill "#000000aa" -annotate +38+34 "Kikura" `
    -fill "#ffffff"   -annotate +42+38 "Kikura" `
    "annotated.png"
```

---

## 8. Batch Processing, Contact Sheets & Comparisons

```powershell
# Batch resize + convert a folder to WebP (PowerShell)
New-Item -ItemType Directory -Force "out" | Out-Null
Get-ChildItem "in\*" -Include *.png,*.jpg,*.jpeg | ForEach-Object {
    $dest = Join-Path "out" "$($_.BaseName).webp"
    & $magick $_.FullName -auto-orient -resize "1920x1080>" -strip -quality 82 $dest
}

# Side-by-side comparison (resize both to same height first)
& $magick "(" "before.png" -resize x720 ")" "(" "after.png" -resize x720 ")" +append "compare.png"

# Vertical stack
& $magick "top.png" "bottom.png" -append "stacked.png"

# Contact sheet (4 columns, 320x180 tiles with filenames)
& $magick montage "frames\*.png" -tile 4x -geometry "320x180+8+8" -background "#11131b" -fill "#d7dbe8" -label "%f" "contact_sheet.jpg"
```

```bash
# Bash batch convert to WebP
mkdir -p out
for img in in/*.{png,jpg,jpeg}; do
    [ -e "$img" ] || continue
    base="$(basename "${img%.*}")"
    magick "$img" -auto-orient -resize '1920x1080>' -strip -quality 82 "out/${base}.webp"
done
```

---

## 9. Cross-Platform Pitfalls & Troubleshooting

| Issue | Cause | Fix |
|---|---|---|
| `Invalid Parameter - -resize` on Windows | Hit `C:\Windows\System32\convert.exe` instead of ImageMagick | Always run `magick` (or full path to `magick.exe`) |
| `The token '?' is not a valid statement separator` | Used PowerShell 7 `?.` in Windows PowerShell 5.1 | Use `if ($cmd) { $cmd.Source } else { ... }` |
| Parentheses error in PowerShell | PowerShell parses `(` `)` as subexpressions | Quote them: `"("` ... `")"` |
| `^` disappears or breaks geometry | Shell escape character (`^` in cmd, special in PowerShell if unquoted) | Always quote geometry: `"1280x720^"` |
| Blown-out colors / weird dark halos | Q16-HDRI float overshoot on sharpen/glow | Add `-clamp` before writing the output file |
| Out of memory / huge temp disk usage on 4K–8K batches | Unbounded pixel cache | Prefix command with `-limit memory 1GiB -limit map 2GiB` |
| Missing AVIF/WebP/HEIC support | Delegate not installed in this build | Check with `magick -list format \| grep -i webp` (or `Select-String`) |
| `-resize` didn't trigger in expected order | ImageMagick 7 processes operations left-to-right | Always put input filename **before** operators and output filename **last** |
