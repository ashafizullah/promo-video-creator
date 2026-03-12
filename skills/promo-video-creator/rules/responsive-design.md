---
name: responsive-design
description: Support both landscape (1920x1080) and portrait (1080x1920) video modes
metadata:
  tags: responsive, portrait, landscape, sizing, layout
---

## Responsive Design (Portrait & Landscape)

### The isPortrait pattern

Use `useVideoConfig()` to detect orientation and pass it to all scenes:

```tsx
const { width, height } = useVideoConfig();
const isPortrait = height > width;
```

### Common sizing mistakes

**The #1 issue with portrait mode is content being too small.** Portrait videos are typically viewed on phones where users expect large, readable text. When converting from landscape to portrait:

- **Increase font sizes by 40-80%** for portrait mode
- **Increase icon sizes by 50-100%**
- **Use single-column layouts** instead of multi-column
- **Make interactive elements (buttons, cards) much larger**

### Font size guidelines

| Element | Landscape | Portrait |
|---------|-----------|----------|
| Main title | 72-80px | 88-96px |
| Section title | 52-60px | 64-72px |
| Body text | 28-32px | 36-44px |
| Caption/label | 20-24px | 28-32px |
| Button text | 28-32px | 38-44px |

### Layout patterns

#### Grid layouts

```tsx
// Landscape: 4 columns
// Portrait: 2 columns with larger cards
const gridStyle = {
  display: "grid",
  gridTemplateColumns: isPortrait ? "1fr 1fr" : "repeat(4, 1fr)",
  gap: isPortrait ? 40 : 30,
};
```

#### Card sizing

```tsx
const cardSize = isPortrait ? 440 : 280; // Much larger in portrait
const iconSize = isPortrait ? 96 : 56;
```

#### Phone mockup sizing

When showing device mockups in portrait mode, make them significantly larger:

```tsx
const phoneWidth = isPortrait ? 750 : 420;
const phoneHeight = isPortrait ? 1200 : 680;
```

### Full-scene background

Always make scene backgrounds fill the entire viewport:

```tsx
<div style={{
  width: "100%",
  height: "100%",
  display: "flex",
  flexDirection: "column",
  alignItems: "center",
  justifyContent: "center",
  background: GRADIENTS.hero,
  padding: isPortrait ? 80 : 60,
}}>
```

### Testing tip

Always preview both compositions in Remotion Studio (`npm run studio`) and compare them side by side. Portrait content that looks "okay" in a small preview window will appear tiny on an actual phone screen.
