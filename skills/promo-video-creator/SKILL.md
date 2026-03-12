---
name: promo-video-creator
description: Create professional promotional videos using Remotion (React) with AI-generated voiceover via ElevenLabs. Use this skill when the user asks to create a promo video, marketing video, product demo video, or any programmatic video with voiceover narration. Covers project setup, scene architecture, animations, responsive portrait/landscape modes, TTS voiceover generation, and audio-scene synchronization.
metadata:
  tags: remotion, video, promo, marketing, voiceover, elevenlabs, animation, react
---

## Promo Video Creator

This skill guides creation of professional promotional videos using Remotion (React-based video framework) with AI-generated voiceover narration via ElevenLabs TTS.

## When to use

Use this skill when:
- The user wants to create a promotional or marketing video programmatically
- The user needs a product demo video with narration
- The user wants to generate videos with AI voiceover
- The user needs both landscape (1920x1080) and portrait (1080x1920) video outputs

## Prerequisites

This skill depends on two other skills:
- **remotion-best-practices** — for Remotion-specific animation and composition patterns
- **frontend-design** — for high-quality visual design in video scenes

## Workflow Overview

Creating a promo video follows this pipeline:

1. **Project Setup** → Initialize Remotion project with dependencies
2. **Scene Planning** → Define scene structure, content, and durations
3. **Visual Design** → Build each scene component with animations
4. **Voiceover Generation** → Generate TTS audio with ElevenLabs API
5. **Audio Sync** → Measure audio durations and sync with scenes
6. **Rendering** → Render final video in landscape and portrait

## How to use

Read individual rule files for detailed explanations and code examples:

- [rules/project-setup.md](rules/project-setup.md) - Initialize a Remotion promo video project from scratch
- [rules/scene-architecture.md](rules/scene-architecture.md) - Structure scenes, transitions, and the main composition
- [rules/responsive-design.md](rules/responsive-design.md) - Support both landscape (1920x1080) and portrait (1080x1920) modes
- [rules/animation-patterns.md](rules/animation-patterns.md) - Common animation patterns for promo videos (stagger, reveal, particle effects)
- [rules/voiceover-generation.md](rules/voiceover-generation.md) - Generate AI voiceover with ElevenLabs TTS API
- [rules/audio-scene-sync.md](rules/audio-scene-sync.md) - Synchronize voiceover audio durations with scene timing
- [rules/scene-examples.md](rules/scene-examples.md) - Reference scene implementations (intro, problems, features, demo, testimonial, closing)
- [rules/rendering.md](rules/rendering.md) - Render and export final videos
