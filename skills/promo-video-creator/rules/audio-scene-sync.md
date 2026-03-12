---
name: audio-scene-sync
description: Synchronize voiceover audio durations with scene timing in Remotion
metadata:
  tags: audio, sync, duration, ffprobe, timing
---

## Audio-Scene Synchronization

### The problem

Voiceover audio duration is unpredictable — a 2-sentence script might produce 3s or 7s of audio. If scene durations don't match, audio gets cut off mid-sentence when the slide changes.

### Step 1: Measure audio durations with ffprobe

After generating voiceover files, measure their exact durations:

```bash
for f in public/voiceover/*.mp3; do
  duration=$(ffprobe -v error -show_entries format=duration -of csv=p=0 "$f")
  echo "$(basename $f): ${duration}s"
done
```

Example output:
```
01-intro.mp3: 3.4s
02-problems.mp3: 7.3s
03-features.mp3: 9.7s
04-demo.mp3: 6.0s
05-testimonial.mp3: 9.1s
06-closing.mp3: 7.5s
```

### Step 2: Set scene durations

Add a 1-2 second buffer to each audio duration for breathing room:

```ts
const FPS = 30;

// Audio durations (measured) + buffer
const SCENES = [
  6 * FPS,   // intro:       3.4s audio → 6s scene
  8 * FPS,   // problems:    7.3s audio → 8s scene
  11 * FPS,  // features:    9.7s audio → 11s scene
  7 * FPS,   // demo:        6.0s audio → 7s scene
  10 * FPS,  // testimonial: 9.1s audio → 10s scene
  9 * FPS,   // closing:     7.5s audio → 9s scene
];
```

### Step 3: Calculate total duration

Account for transition overlaps when calculating total video duration:

```ts
const T = 15; // transition duration in frames
const numTransitions = SCENES.length - 1;
const totalFrames = SCENES.reduce((a, b) => a + b, 0) - numTransitions * T;
```

Update `Root.tsx` with the calculated `totalFrames`.

### Step 4: Calculate scene start frames

TransitionSeries overlaps adjacent scenes by `T` frames. Calculate the actual start frame of each scene:

```ts
const sceneStarts = SCENES.reduce<number[]>((acc, dur, i) => {
  if (i === 0) return [0];
  acc.push(acc[i - 1] + SCENES[i - 1] - T);
  return acc;
}, []);
```

### Step 5: Place audio with delays

Each voiceover can have a small delay (e.g., 0.3-0.5s) to let the visual transition complete before narration starts:

```tsx
const voiceovers = [
  { file: "voiceover/01-intro.mp3", delay: 0.5 },
  { file: "voiceover/02-problems.mp3", delay: 0.3 },
  { file: "voiceover/03-features.mp3", delay: 0.3 },
  // ...
];

{voiceovers.map((vo, i) => (
  <Sequence key={i} from={sceneStarts[i] + Math.round(vo.delay * FPS)}>
    <Audio src={staticFile(vo.file)} volume={0.9} />
  </Sequence>
))}
```

### Key rules

1. **Scene duration must be ≥ audio duration + delay + 1s buffer**
2. **Animations (especially exit animations) must complete before `sceneDuration - T` frames** to avoid being cut off by transitions
3. **Audio is placed as a global `<Sequence>` overlay**, not inside `TransitionSeries`, because `TransitionSeries` would cut the audio at scene boundaries
4. **Always re-measure audio** after regenerating voiceover files — different text or voice settings will produce different durations

### Debugging sync issues

If audio is cut off:
1. Check `ffprobe` duration of the specific audio file
2. Verify the scene duration is long enough: `sceneDurationSeconds > audioDuration + delay + 0.5`
3. Check that `sceneStarts` calculation is correct (accounts for all transition overlaps)
4. Preview in Remotion Studio with the timeline visible
