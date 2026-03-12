---
name: scene-examples
description: Reference implementations for common promo video scene types
metadata:
  tags: scenes, intro, features, demo, testimonial, closing, problems
---

## Scene Examples

These are reference patterns for common promo video scenes. Adapt the content, colors, and sizing to your specific product.

### Scene 1: Intro (Logo + Tagline)

**Purpose**: Hook the viewer, establish brand identity.

Key elements:
- Animated logo (scale spring from 0 → 1)
- Product name with fade-in
- Tagline with delayed fade-in
- Decorative elements (rings, particles, shimmer)
- Background gradient

```tsx
export const SceneIntro: React.FC<{ isPortrait: boolean }> = ({ isPortrait }) => {
  const frame = useCurrentFrame();
  const { fps } = useVideoConfig();

  // Logo spring animation
  const logoScale = spring({ frame, fps, config: { damping: 12, stiffness: 100 } });

  // Title fade in after logo
  const titleOpacity = interpolate(frame, [20, 40], [0, 1], { extrapolateRight: "clamp" });
  const titleY = interpolate(frame, [20, 40], [30, 0], { extrapolateRight: "clamp" });

  // Tagline with more delay
  const tagOpacity = interpolate(frame, [40, 60], [0, 1], { extrapolateRight: "clamp" });

  const logoSize = isPortrait ? 240 : 160;
  const titleSize = isPortrait ? 96 : 72;
  const tagSize = isPortrait ? 38 : 28;

  return (
    <div style={{ /* full-screen gradient background */ }}>
      <img src={staticFile("logo.png")}
        style={{ width: logoSize, transform: `scale(${logoScale})` }} />
      <h1 style={{ fontSize: titleSize, opacity: titleOpacity,
        transform: `translateY(${titleY}px)` }}>
        Product Name
      </h1>
      <p style={{ fontSize: tagSize, opacity: tagOpacity }}>
        Your Tagline Here
      </p>
    </div>
  );
};
```

### Scene 2: Problems (Pain Points)

**Purpose**: Identify the problems your product solves.

Key elements:
- Section title
- 3-4 problem cards with icons
- Staggered entrance animation
- Per-card cross-out animation (problems getting "solved")

Pattern: Cards appear with stagger → pause → each card gets crossed out one by one.

**Timing tip**: If using cross-out animation, ensure the scene is long enough for all cross-outs to complete before the transition starts.

### Scene 3: Features (Product Benefits)

**Purpose**: Showcase key features.

Key elements:
- 2x2 grid (portrait) or 4-column (landscape)
- Icon + title + short description per feature
- Staggered entrance from bottom

**Sizing**: Cards should be large enough to read at a glance. In portrait mode, use 440px+ card width.

### Scene 4: Demo (Product UI)

**Purpose**: Show the product in action.

Key elements:
- Device mockup (phone frame with rounded corners, status bar)
- Simulated UI inside the mockup (guest list, dashboard, etc.)
- Animated elements inside the UI (pulsing dots, counting numbers)
- Title text above or below the mockup

```tsx
// Phone mockup pattern
const phoneWidth = isPortrait ? 750 : 420;
const phoneHeight = isPortrait ? 1200 : 680;

<div style={{
  width: phoneWidth,
  height: phoneHeight,
  borderRadius: 40,
  border: "4px solid rgba(255,255,255,0.3)",
  background: "#1a1a2e",
  overflow: "hidden",
  position: "relative",
}}>
  {/* Status bar */}
  <div style={{ height: 44, background: "rgba(0,0,0,0.3)", display: "flex", /* ... */ }}>
    <span>9:41</span>
  </div>
  {/* App content inside */}
  <div style={{ padding: 20 }}>
    {/* Simulated UI elements */}
  </div>
</div>
```

### Scene 5: Testimonial / Social Proof

**Purpose**: Build trust.

Two approaches:
1. **Quote from a person** — with name, role, avatar
2. **Benefit statement** — general statement about the product (no attribution)

For benefit statements (less personal, more versatile):
```tsx
<p style={{ fontSize: isPortrait ? 58 : 40, textAlign: "center", lineHeight: 1.6 }}>
  Tamu Undangan akan membuat acara pernikahanmu jauh lebih terorganisir.
  Semua tamu tercatat rapi, amplop terekap otomatis.
</p>
```

**Note**: Don't use quotation marks or italic for non-personal statements.

### Scene 6: Closing (CTA)

**Purpose**: Drive action.

Key elements:
- Logo (smaller than intro)
- "Start Now" or CTA headline
- Button-style element ("Try Free", "Sign Up", etc.)
- Website URL
- Celebration particles or confetti

```tsx
// Animated CTA button
const buttonScale = spring({
  frame: frame - 40, // delay
  fps,
  config: { damping: 8, stiffness: 120 },
});

<div style={{
  padding: "20px 60px",
  borderRadius: 50,
  background: "linear-gradient(135deg, #D4A574, #C9A96E)",
  fontSize: isPortrait ? 42 : 28,
  fontWeight: 700,
  transform: `scale(${Math.max(0, buttonScale)})`,
}}>
  Coba Gratis
</div>
```

### General scene tips

1. **Always use `useCurrentFrame()`** — it resets to 0 at the start of each `TransitionSeries.Sequence`
2. **Center content vertically and horizontally** with flexbox
3. **Use generous padding** — content too close to edges looks cramped on mobile
4. **Keep text concise** — viewers scan, not read
5. **Match animation energy to scene purpose** — calm for testimonials, energetic for features
