---
name: scene-architecture
description: Structure scenes, transitions, and the main composition for promo videos
metadata:
  tags: scenes, transitions, composition, architecture, TransitionSeries
---

## Scene Architecture

### Composition definitions (`Root.tsx`)

Define both landscape and portrait compositions:

```tsx
import { Composition } from "remotion";
import { PromoVideo } from "./PromoVideo";

const FPS = 30;
const TOTAL_DURATION = 49 * FPS; // Adjust based on total voiceover length

export const Root: React.FC = () => (
  <>
    <Composition
      id="PromoVideo"
      component={PromoVideo}
      durationInFrames={TOTAL_DURATION}
      fps={FPS}
      width={1920}
      height={1080}
    />
    <Composition
      id="PromoVideoPortrait"
      component={PromoVideo}
      durationInFrames={TOTAL_DURATION}
      fps={FPS}
      width={1080}
      height={1920}
    />
  </>
);
```

### Recommended scene structure for promo videos

A standard promo video has 5-7 scenes:

| Scene | Purpose | Typical Duration |
|-------|---------|-----------------|
| **Intro** | Brand logo, tagline, hook | 5-7s |
| **Problems** | Pain points the product solves | 7-9s |
| **Features** | Key product features | 9-12s |
| **Demo** | Product UI/mockup showcase | 6-8s |
| **Testimonial** | Social proof or benefit statement | 8-10s |
| **Closing** | CTA, website URL, final branding | 7-10s |

### Main composition with TransitionSeries (`PromoVideo.tsx`)

```tsx
import { useVideoConfig, Sequence, staticFile } from "remotion";
import { Audio } from "@remotion/media";
import { TransitionSeries, linearTiming } from "@remotion/transitions";
import { fade } from "@remotion/transitions/fade";
import { slide } from "@remotion/transitions/slide";
import { wipe } from "@remotion/transitions/wipe";

const FPS = 30;
const T = 15; // Transition duration in frames (0.5s)

// Scene durations in frames — must match voiceover audio lengths
const SCENES = [6 * FPS, 8 * FPS, 11 * FPS, 7 * FPS, 10 * FPS, 9 * FPS];

// Calculate scene start frames accounting for transition overlaps
const sceneStarts = SCENES.reduce<number[]>((acc, dur, i) => {
  if (i === 0) return [0];
  acc.push(acc[i - 1] + SCENES[i - 1] - T);
  return acc;
}, []);

export const PromoVideo: React.FC = () => {
  const { width, height } = useVideoConfig();
  const isPortrait = height > width;

  return (
    <div style={{ width, height, overflow: "hidden", position: "relative" }}>
      <TransitionSeries>
        <TransitionSeries.Sequence durationInFrames={SCENES[0]}>
          <SceneIntro isPortrait={isPortrait} />
        </TransitionSeries.Sequence>

        <TransitionSeries.Transition
          presentation={fade()}
          timing={linearTiming({ durationInFrames: T })}
        />

        <TransitionSeries.Sequence durationInFrames={SCENES[1]}>
          <SceneProblems isPortrait={isPortrait} />
        </TransitionSeries.Sequence>

        {/* Continue alternating Sequence and Transition... */}
      </TransitionSeries>

      {/* Voiceover audio overlay */}
      {voiceovers.map((vo, i) => (
        <Sequence key={i} from={sceneStarts[i] + Math.round(vo.delay * FPS)}>
          <Audio src={staticFile(vo.file)} volume={0.9} />
        </Sequence>
      ))}
    </div>
  );
};
```

### Key concepts

#### TransitionSeries overlap

When using `TransitionSeries`, adjacent scenes **overlap** by the transition duration `T`. This means:
- Scene 1 starts at frame 0
- Scene 2 starts at frame `SCENES[0] - T` (not `SCENES[0]`)
- Scene 3 starts at frame `SCENES[0] + SCENES[1] - 2*T`

You must account for this when placing audio `<Sequence>` elements.

#### Scene component interface

Every scene component should accept an `isPortrait` prop:

```tsx
interface SceneProps {
  isPortrait: boolean;
}

export const SceneIntro: React.FC<SceneProps> = ({ isPortrait }) => {
  const frame = useCurrentFrame();
  // Use isPortrait to adjust sizes, layout, and spacing
};
```

#### Transition variety

Use different transitions between scenes for visual interest:
- `fade()` — smooth crossfade, good for intro/outro
- `slide({ direction: "from-right" })` — energetic, good for feature reveals
- `wipe({ direction: "from-left" })` — directional, good for section changes

Available directions: `"from-left"`, `"from-right"`, `"from-top"`, `"from-bottom"`
