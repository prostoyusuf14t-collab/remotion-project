# remotion-project

## Fish Audio TTS setup

This project is wired up for Fish Audio text-to-speech voiceovers:

- **Agent Skill** (`.claude/skills/fish-audio-tts/`) — teaches Claude Code how to generate
  voiceover audio via the Fish Audio REST API and wire it into a Remotion `<Audio>` component.
  No API key needed just to have the skill available.
- **MCP server** (`.mcp.json`) — runs `@alanse/fish-audio-mcp-server` so Claude Code can
  generate/preview TTS audio directly as a tool call.

To use the MCP server, export your Fish Audio API key before starting Claude Code:

```bash
export FISH_API_KEY=your_fish_audio_api_key_here
```

Get a key (free tier available) at https://fish.audio.
