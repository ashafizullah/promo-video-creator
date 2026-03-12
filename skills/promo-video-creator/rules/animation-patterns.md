---
name: animation-patterns
description: Common animation patterns for promotional videos
metadata:
  tags: animation, spring, interpolate, stagger, particles, reveal
---

## Animation Patterns for Promo Videos

### Core Remotion animation tools

```tsx
import { useCurrentFrame, interpolate, spring, useVideoConfig } from "remotion";
```

### Fade-in with slide up (most common)

```tsx
const frame = useCurrentFrame();
const { fps } = useVideoConfig();

const opacity = interpolate(frame, [0, 20], [0, 1], { extrapolateRight: "clamp" });
const translateY = interpolate(frame, [0, 20], [40, 0], { extrapolateRight: "clamp" });

<div style={{ opacity, transform: `translateY(${translateY}px)` }}>
```

### Spring animation (natural feel)

```tsx
const scale = spring({
  frame,
  fps,
  config: { damping: 12, stiffness: 100 },
});
```

### Staggered reveals (for lists/grids)

Delay each item's animation start by an offset:

```tsx
const items = ["Item 1", "Item 2", "Item 3", "Item 4"];
const STAGGER_DELAY = 12; // frames between each item

{items.map((item, index) => {
  const delay = index * STAGGER_DELAY;
  const itemOpacity = interpolate(frame, [delay, delay + 20], [0, 1], {
    extrapolateLeft: "clamp",
    extrapolateRight: "clamp",
  });
  const itemY = interpolate(frame, [delay, delay + 20], [30, 0], {
    extrapolateLeft: "clamp",
    extrapolateRight: "clamp",
  });

  return (
    <div key={index} style={{ opacity: itemOpacity, transform: `translateY(${itemY}px)` }}>
      {item}
    </div>
  );
})}
```

### Per-item cross-out animation

Useful for "problems" scenes where you cross out pain points:

```tsx
const CROSS_START = 80; // frame when crossing starts
const CROSS_STAGGER = 15; // frames between each cross-out

{items.map((item, index) => {
  const crossStart = CROSS_START + index * CROSS_STAGGER;
  const lineWidth = interpolate(frame, [crossStart, crossStart + 20], [0, 100], {
    extrapolateLeft: "clamp",
    extrapolateRight: "clamp",
  });

  return (
    <div key={index} style={{ position: "relative" }}>
      {item}
      {/* Cross-out line */}
      <div style={{
        position: "absolute",
        top: "50%",
        left: "5%",
        width: `${lineWidth}%`,
        height: 4,
        background: "#E74C3C",
        transform: "rotate(-3deg)",
        transformOrigin: "left center",
      }} />
    </div>
  );
})}
```

### Floating particles

Add ambient particles for visual richness:

```tsx
const PARTICLE_COUNT = 20;

{Array.from({ length: PARTICLE_COUNT }).map((_, i) => {
  const seed = i * 137.5; // golden angle for distribution
  const x = (seed * 7.3) % 100;
  const y = (seed * 13.7) % 100;
  const size = 3 + (i % 5) * 2;
  const speed = 0.3 + (i % 3) * 0.2;
  const floatY = Math.sin((frame * speed + seed) * 0.05) * 20;
  const floatX = Math.cos((frame * speed + seed) * 0.03) * 10;
  const particleOpacity = 0.1 + (i % 4) * 0.1;

  return (
    <div
      key={i}
      style={{
        position: "absolute",
        left: `${x}%`,
        top: `${y}%`,
        width: size,
        height: size,
        borderRadius: "50%",
        background: COLORS.gold,
        opacity: particleOpacity,
        transform: `translate(${floatX}px, ${floatY}px)`,
      }}
    />
  );
})}
```

### Shimmer / glow pulse

```tsx
const shimmer = interpolate(
  Math.sin(frame * 0.08),
  [-1, 1],
  [0.3, 0.7]
);

<div style={{
  boxShadow: `0 0 ${shimmer * 60}px ${shimmer * 30}px rgba(201, 169, 110, ${shimmer * 0.4})`,
}} />
```

### Scene-level timing

**Important**: Animations within a scene use `useCurrentFrame()` which resets to 0 at the start of each `TransitionSeries.Sequence`. You don't need to calculate global frame offsets inside scene components.

### Duration considerations

Make sure your animation timing fits within the scene duration:
- Entry animations: frames 0-30 (first second)
- Main content visible: frames 30 to (duration - 30)
- Cross-out or exit animations: should complete **before** the transition starts

If a scene is N seconds and transitions are T frames, animations should complete by frame `(N * FPS) - T` to avoid being cut off mid-animation.
