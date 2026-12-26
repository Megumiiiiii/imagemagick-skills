# ImageMagick 7 Production Recipes

Ready-to-use multi-step commands for Windows PowerShell 5.1/7+ and Bash.

Assume `$magick` is resolved as shown in `SKILL.md` (or `magick` on Bash).

---

## 1. YouTube Thumbnail (1280×720, Scrim + Outlined Title)

**PowerShell:**
```powershell
& $magick "frame.png" -auto-orient `
    -resize "1280x720^" -gravity center -extent 1280x720 `
    -modulate 106,114,100 -sigmoidal-contrast "2.5,50%" `
    "(" -size 1280x320 "gradient:none-#000000cc" ")" -gravity south -composite `
    -gravity southwest -font "Arial-Bold" -pointsize 74 `
    -stroke "#000000dd" -strokewidth 12 -fill none -annotate +48+44 "SONG TITLE" `
    -stroke none -fill "#ffffff" -annotate +48+44 "SONG TITLE" `
    -clamp -quality 92 "thumbnail.jpg"
```

**Bash:**
```bash
magick "frame.png" -auto-orient \
    -resize '1280x720^' -gravity center -extent 1280x720 \
    -modulate 106,114,100 -sigmoidal-contrast '2.5,50%' \
    \( -size 1280x320 'gradient:none-#000000cc' \) -gravity south -composite \
    -gravity southwest -font "Arial-Bold" -pointsize 74 \
    -stroke '#000000dd' -strokewidth 12 -fill none -annotate +48+44 "SONG TITLE" \
    -stroke none -fill '#ffffff' -annotate +48+44 "SONG TITLE" \
    -clamp -quality 92 "thumbnail.jpg"
```

---

## 2. Circular Avatar with Colored Ring (512×512 PNG)

**PowerShell:**
```powershell
& $magick "avatar.jpg" -auto-orient -resize "512x512^" -gravity center -extent 512x512 `
    "(" -size 512x512 xc:none -fill white -draw "circle 256,256 256,12" ")" `
    -alpha set -compose DstIn -composite `
    "(" -size 512x512 xc:none -fill none -stroke "#ff5ca8" -strokewidth 10 -draw "circle 256,256 256,8" ")" `
    -compose Over -composite "avatar_circle.png"
```

**Bash:**
```bash
magick "avatar.jpg" -auto-orient -resize '512x512^' -gravity center -extent 512x512 \
    \( -size 512x512 xc:none -fill white -draw 'circle 256,256 256,12' \) \
    -alpha set -compose DstIn -composite \
    \( -size 512x512 xc:none -fill none -stroke '#ff5ca8' -strokewidth 10 -draw 'circle 256,256 256,8' \) \
    -compose Over -composite "avatar_circle.png"
```

---

## 3. Side-by-Side Before / After Comparison

**PowerShell:**
```powershell
& $magick `
    "(" "before.png" -resize x720 -gravity north -background "#11131b" -fill white -pointsize 24 -annotate +0+12 "BEFORE" ")" `
    "(" "after.png"  -resize x720 -gravity north -background "#11131b" -fill "#7ce8ff" -pointsize 24 -annotate +0+12 "AFTER" ")" `
    +append -quality 92 "comparison.jpg"
```

---

## 4. Batch Watermark (Corner Logo, 65% Opacity)

**PowerShell:**
```powershell
New-Item -ItemType Directory -Force "watermarked" | Out-Null
Get-ChildItem "in\*" -Include *.png,*.jpg,*.jpeg | ForEach-Object {
    $out = Join-Path "watermarked" $_.Name
    & $magick $_.FullName -auto-orient `
        "(" "logo.png" -resize "180x" -alpha set -channel A -evaluate multiply 0.65 +channel ")" `
        -gravity southeast -geometry +24+24 -composite $out
}
```

---

## 5. Responsive Web Image Set (480w / 960w / 1920w WebP)

**PowerShell:**
```powershell
$src = "hero.png"
$stem = [System.IO.Path]::GetFileNameWithoutExtension($src)
foreach ($w in 480, 960, 1920) {
    & $magick $src -auto-orient -filter Lanczos -resize "${w}x>" -strip -quality 82 -define webp:method=6 "${stem}-${w}w.webp"
}
```

---

## 6. Neon / Glow Text Overlay

**PowerShell:**
```powershell
& $magick -size 1280x360 xc:"#0d0e16" `
    "(" -size 1280x360 xc:none -gravity center -font "Arial-Bold" -pointsize 96 -fill "#ff4fb8" -annotate +0+0 "KIRAME" -blur 0x18 ")" -compose Screen -composite `
    "(" -size 1280x360 xc:none -gravity center -font "Arial-Bold" -pointsize 96 -fill "#ff88d4" -annotate +0+0 "KIRAME" -blur 0x6 ")"  -compose Screen -composite `
    -gravity center -font "Arial-Bold" -pointsize 96 -fill "#ffffff" -annotate +0+0 "KIRAME" `
    -clamp "neon_title.png"
```
