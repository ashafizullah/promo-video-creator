---
name: project-setup
description: Initialize a Remotion promo video project with all required dependencies
metadata:
  tags: setup, remotion, project, initialization
---

## Project Setup

### Initialize the project

Create a new directory for the promo video and set up the project manually (avoid `npx create-video` as it requires interactive prompts):

```bash
mkdir promo && cd promo
npm init -y
npm install remotion @remotion/cli @remotion/transitions @remotion/google-fonts @remotion/media react react-dom typescript @types/react
```

### Required packages

| Package | Purpose |
|---------|---------|
| `remotion` | Core framework — `useCurrentFrame`, `interpolate`, `spring`, `Sequence` |
| `@remotion/cli` | CLI for studio preview and rendering |
| `@remotion/transitions` | Scene transitions — `TransitionSeries`, `fade`, `slide`, `wipe` |
| `@remotion/google-fonts` | Load Google Fonts with `loadFont()` |
| `@remotion/media` | `Audio` component for voiceover playback |
| `react`, `react-dom` | React 18+ |
| `typescript`, `@types/react` | TypeScript support |

### Project structure

```
promo/
├── package.json
├── tsconfig.json
├── src/
│   ├── index.ts          # Entry point with registerRoot
│   ├── Root.tsx           # Composition definitions
│   ├── PromoVideo.tsx     # Main composition (TransitionSeries + audio)
│   ├── fonts.ts           # Centralized font loading
│   ├── styles.ts          # Color palette and gradient definitions
│   └── scenes/
│       ├── SceneIntro.tsx
│       ├── SceneProblems.tsx
│       ├── SceneFeatures.tsx
│       ├── SceneDemo.tsx
│       ├── SceneTestimonial.tsx
│       └── SceneClosing.tsx
├── public/
│   └── voiceover/         # Generated MP3 files
│       ├── 01-intro.mp3
│       └── ...
└── generate-voiceover.ts  # ElevenLabs TTS script
```

### Entry point (`src/index.ts`)

```ts
import { registerRoot } from "remotion";
import { Root } from "./Root";
registerRoot(Root);
```

### package.json scripts

```json
{
  "scripts": {
    "studio": "remotion studio src/index.ts",
    "render": "remotion render src/index.ts PromoVideo out/promo.mp4",
    "render-portrait": "remotion render src/index.ts PromoVideoPortrait out/promo-portrait.mp4"
  }
}
```

### tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ES2022",
    "moduleResolution": "bundler",
    "jsx": "react-jsx",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

### Centralized fonts (`src/fonts.ts`)

Always centralize font loading to avoid duplication and ensure consistency:

```ts
import { loadFont as loadPlayfair } from "@remotion/google-fonts/PlayfairDisplay";
import { loadFont as loadLora } from "@remotion/google-fonts/Lora";

export const { fontFamily: displayFont } = loadPlayfair("normal", {
  weights: ["400", "500", "700"],
  subsets: ["latin"],
  ignoreTooManyRequestsWarning: true,
});

export const { fontFamily: bodyFont } = loadLora("normal", {
  weights: ["400", "500", "600", "700"],
  subsets: ["latin"],
  ignoreTooManyRequestsWarning: true,
});
```

**Important**: `loadFont()` takes the style string as the first argument (`"normal"` or `"italic"`), then the options object as the second argument.

### Centralized styles (`src/styles.ts`)

Define a consistent color palette and reusable gradients:

```ts
export const COLORS = {
  primary: "#B76E79",
  primaryDark: "#8B4A52",
  accent: "#D4A574",
  gold: "#C9A96E",
  cream: "#FFF8F0",
  dark: "#2D1F2F",
  white: "#FFFFFF",
  textDark: "#3D2B2F",
  textLight: "#6B5A5E",
};

export const GRADIENTS = {
  hero: "linear-gradient(135deg, #2D1F2F 0%, #4A2C3D 40%, #6B3A4A 70%, #8B4A52 100%)",
  card: "linear-gradient(135deg, rgba(255,255,255,0.15) 0%, rgba(255,255,255,0.05) 100%)",
  overlay: "linear-gradient(180deg, transparent 0%, rgba(0,0,0,0.3) 100%)",
};
```
