---
name: rendering
description: Render and export final promo videos in landscape and portrait formats
metadata:
  tags: render, export, output, mp4, quality
---

## Rendering

### Preview in Remotion Studio

```bash
npm run studio
# or
npx remotion studio src/index.ts
```

This opens a browser preview where you can:
- Scrub through the timeline
- Switch between compositions (landscape/portrait)
- Test animations frame by frame

### Render landscape video

```bash
npx remotion render src/index.ts PromoVideo out/promo.mp4
```

### Render portrait video

```bash
npx remotion render src/index.ts PromoVideoPortrait out/promo-portrait.mp4
```

### Render options

```bash
npx remotion render src/index.ts PromoVideo out/promo.mp4 \
  --codec h264 \
  --quality 80 \
  --concurrency 4
```

| Option | Default | Description |
|--------|---------|-------------|
| `--codec` | `h264` | Video codec (`h264`, `h265`, `vp8`, `vp9`) |
| `--quality` | `80` | CRF quality (0-100, higher = better quality, larger file) |
| `--concurrency` | CPU cores | Parallel render threads |
| `--frames` | all | Render specific frame range (e.g., `0-90`) |

### Output formats

For social media distribution:
- **YouTube/Website**: Landscape 1920x1080, H.264, quality 80+
- **Instagram Reels/TikTok/Stories**: Portrait 1080x1920, H.264, quality 80+
- **Twitter/X**: Both formats work, landscape preferred for feed

### Rendering checklist

Before final render:
1. Preview both compositions in Studio
2. Verify all voiceover audio plays completely within scenes
3. Check that animations complete before transitions
4. Ensure portrait text is large enough to read
5. Verify all static files (images, audio) are in `public/`

### File size optimization

For smaller files:
- Lower quality to 60-70 (still acceptable for web)
- Use `--codec vp9` for better compression (slower render)
- Trim unnecessary buffer time from scenes
