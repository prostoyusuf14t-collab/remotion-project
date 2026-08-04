---
name: fish-audio-tts
description: Generate voiceover audio for Remotion compositions using the Fish Audio text-to-speech API. Use whenever the user asks to add narration, voiceover, or spoken audio to a Remotion video, or mentions Fish Audio TTS.
---

# Fish Audio TTS for Remotion voiceovers

Generates speech audio via the Fish Audio API and wires it into a Remotion composition as a static asset.

## Prerequisites

- `FISH_API_KEY` environment variable (get one at https://fish.audio, free tier available).
- Optionally `FISH_REFERENCE_ID` for a specific cloned/library voice; omit to use a default model voice.

## Generating audio (Node.js script)

Fetch the API directly with `fetch` — no SDK dependency needed. Save output straight into the Remotion project's `public/` directory so it can be referenced with `staticFile()`.

```js
// scripts/generate-voiceover.mjs
import { writeFile } from "node:fs/promises";

const apiKey = process.env.FISH_API_KEY;
if (!apiKey) throw new Error("Set FISH_API_KEY before running this script");

async function generateVoiceover(text, outPath, { referenceId, model = "s1" } = {}) {
  const res = await fetch("https://api.fish.audio/v1/tts", {
    method: "POST",
    headers: {
      Authorization: `Bearer ${apiKey}`,
      "Content-Type": "application/json",
      model, // e.g. "s1", "speech-1.6", "s2.1-pro" — model header selects TTS model
    },
    body: JSON.stringify({
      text,
      reference_id: referenceId, // omit for default voice
      format: "mp3",
      latency: "normal",
    }),
  });

  if (!res.ok) {
    throw new Error(`Fish Audio TTS failed: ${res.status} ${await res.text()}`);
  }

  const buffer = Buffer.from(await res.arrayBuffer());
  await writeFile(outPath, buffer);
}

await generateVoiceover(
  "Your narration text here.",
  "public/voiceover.mp3",
  { referenceId: process.env.FISH_REFERENCE_ID }
);
```

Run with: `FISH_API_KEY=... node scripts/generate-voiceover.mjs`

## Using the generated audio in a composition

```tsx
import { Audio, staticFile } from "remotion";

export const MyVideo = () => {
  return (
    <>
      <Audio src={staticFile("voiceover.mp3")} />
      {/* rest of composition */}
    </>
  );
};
```

To sync captions/visuals to the voiceover's actual duration, either:
- Measure the generated MP3's duration with `getAudioDurationInSeconds()` from `@remotion/media-utils` and use it to size `<Sequence>` frames, or
- Request per-word/phoneme timing separately if precise lip-sync is needed (not returned by the basic `/v1/tts` call).

## Notes

- Never hardcode the API key in committed source — always read from `process.env.FISH_API_KEY`.
- `reference_id` selects a specific voice (from the Fish Audio voice library or a cloned voice); without it, the model's default voice is used.
- For streaming/low-latency playback during development, the MCP server's `fish_audio_tts` tool (see `.mcp.json`) can preview a line without writing a script.
