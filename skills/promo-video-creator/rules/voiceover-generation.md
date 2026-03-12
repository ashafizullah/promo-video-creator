---
name: voiceover-generation
description: Generate AI voiceover narration using ElevenLabs TTS API
metadata:
  tags: voiceover, elevenlabs, tts, audio, narration
---

## Voiceover Generation with ElevenLabs

### Prerequisites

- ElevenLabs API key (set as `ELEVENLABS_API_KEY` environment variable)
- The script uses Node.js `fetch` (Node 18+)

### Voice selection

**Important**: Free-tier ElevenLabs accounts cannot use library voices via API (402 error). Use **premade voices** instead.

To list available premade voices:
```bash
curl -s "https://api.elevenlabs.io/v1/voices" \
  -H "xi-api-key: $ELEVENLABS_API_KEY" | jq '.voices[] | {name, voice_id, labels}'
```

To search shared voices (e.g., Indonesian female):
```bash
curl -s "https://api.elevenlabs.io/v2/voices?language=id&gender=female&sort=trending&page_size=5" \
  -H "xi-api-key: $ELEVENLABS_API_KEY" | jq '.voices[] | {name, voice_id}'
```

### Model selection

Use the latest model for best multilingual support:
- `eleven_v3` — Latest model, best for non-English languages
- `eleven_multilingual_v2` — Good multilingual support
- `eleven_monolingual_v1` — English only

### Generation script (`generate-voiceover.ts`)

```ts
import { writeFileSync, mkdirSync, existsSync } from "fs";

const API_KEY = process.env.ELEVENLABS_API_KEY || "your-key-here";
const VOICE_ID = "cgSgspJ2msm6clMCkdW9"; // Jessica - premade female voice
const MODEL_ID = "eleven_v3";

const scenes = [
  { id: "01-intro", text: "Your intro narration text here." },
  { id: "02-problems", text: "Describe the problems your product solves." },
  { id: "03-features", text: "Highlight the key features." },
  { id: "04-demo", text: "Walk through the product demo." },
  { id: "05-testimonial", text: "Share a benefit statement or testimonial." },
  { id: "06-closing", text: "Call to action and closing message." },
];

const outputDir = "public/voiceover";

async function generateVoiceover() {
  if (!existsSync(outputDir)) {
    mkdirSync(outputDir, { recursive: true });
  }

  for (const scene of scenes) {
    console.log(`Generating: ${scene.id}`);

    const response = await fetch(
      `https://api.elevenlabs.io/v1/text-to-speech/${VOICE_ID}`,
      {
        method: "POST",
        headers: {
          "xi-api-key": API_KEY,
          "Content-Type": "application/json",
          Accept: "audio/mpeg",
        },
        body: JSON.stringify({
          text: scene.text,
          model_id: MODEL_ID,
          voice_settings: {
            stability: 0.6,        // Lower = more expressive
            similarity_boost: 0.8,  // Higher = more consistent
            style: 0.3,            // 0 = neutral, 1 = very expressive
          },
        }),
      }
    );

    if (!response.ok) {
      const err = await response.text();
      console.error(`Error for ${scene.id}: ${response.status} - ${err}`);
      continue;
    }

    const audioBuffer = Buffer.from(await response.arrayBuffer());
    const filePath = `${outputDir}/${scene.id}.mp3`;
    writeFileSync(filePath, audioBuffer);
    console.log(`Saved: ${filePath} (${(audioBuffer.length / 1024).toFixed(1)} KB)`);
  }

  console.log("\nDone! All voiceover files generated.");
}

generateVoiceover().catch(console.error);
```

### Running the script

```bash
npx tsx generate-voiceover.ts
```

### Voice settings tuning

| Parameter | Range | Effect |
|-----------|-------|--------|
| `stability` | 0.0 - 1.0 | Lower = more expressive/varied, Higher = more consistent |
| `similarity_boost` | 0.0 - 1.0 | Higher = closer to original voice |
| `style` | 0.0 - 1.0 | Higher = more dramatic delivery |

For promo videos, recommended settings:
- **stability**: 0.5-0.7 (slightly expressive)
- **similarity_boost**: 0.7-0.9 (consistent voice)
- **style**: 0.2-0.4 (slightly energetic)

### Common issues

1. **402 Payment Required**: Free accounts can't use library voices. Switch to a premade voice.
2. **Language quality**: Use `eleven_v3` model for non-English languages.
3. **Audio too fast/slow**: Adjust the text (add punctuation for pauses, simplify for faster delivery).

### Voiceover text tips

- Keep sentences short and punchy for promo videos
- Add periods or commas where you want natural pauses
- Test with short text first before generating all scenes
- Each scene's narration should be 3-10 seconds when spoken
