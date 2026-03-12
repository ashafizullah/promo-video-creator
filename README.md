# Promo Video Creator - Claude Code Skill

A Claude Code skill for creating professional promotional videos using **Remotion** (React-based video framework) with AI-generated voiceover via **ElevenLabs TTS**.

## What it does

This skill guides Claude to create complete promotional videos with:

- **Scene-based architecture** — Intro, Problems, Features, Demo, Testimonial, Closing
- **Smooth transitions** — Fade, slide, wipe between scenes using `@remotion/transitions`
- **AI voiceover** — Generate narration with ElevenLabs TTS API
- **Audio-scene sync** — Measure audio durations and sync with scene timing
- **Responsive design** — Both landscape (1920x1080) and portrait (1080x1920) outputs
- **Rich animations** — Spring physics, staggered reveals, particles, cross-out effects

## Installation

```bash
npx skills add ashafizullah/promo-video-creator
```

## Usage

Once installed, simply ask Claude Code:

- "Buatkan video promosi untuk produk saya"
- "Create a promotional video for my app"
- "Generate a promo video with voiceover narration"

Claude will use this skill to set up a Remotion project, design scenes, generate voiceover, and render the final video.

## Skill Rules

| Rule | Description |
|------|-------------|
| [project-setup](skills/promo-video-creator/rules/project-setup.md) | Initialize Remotion project from scratch |
| [scene-architecture](skills/promo-video-creator/rules/scene-architecture.md) | Structure scenes, transitions, and composition |
| [responsive-design](skills/promo-video-creator/rules/responsive-design.md) | Portrait & landscape responsive patterns |
| [animation-patterns](skills/promo-video-creator/rules/animation-patterns.md) | Common promo video animation patterns |
| [voiceover-generation](skills/promo-video-creator/rules/voiceover-generation.md) | ElevenLabs TTS API integration |
| [audio-scene-sync](skills/promo-video-creator/rules/audio-scene-sync.md) | Sync voiceover audio with scene timing |
| [scene-examples](skills/promo-video-creator/rules/scene-examples.md) | Reference scene implementations |
| [rendering](skills/promo-video-creator/rules/rendering.md) | Preview, render, and export videos |

## Prerequisites

- Node.js 18+
- [Remotion](https://www.remotion.dev/) dependencies
- [ElevenLabs](https://elevenlabs.io/) API key (for voiceover generation)
- ffprobe (for measuring audio durations)

## License

MIT
