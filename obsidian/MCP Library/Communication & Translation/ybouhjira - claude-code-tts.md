---
type: mcp
category: Communication & Translation
name: ybouhjira/claude-code-tts
repo: ybouhjira/claude-code-tts
official: false
source: https://github.com/ybouhjira/claude-code-tts
tags: [mcp, communication-translation]
---

# ybouhjira/claude-code-tts

> [!info] Small context
> Text-to-speech for Claude Code using OpenAI's TTS API, with multiple voices and cross-platform playback.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [ybouhjira/claude-code-tts](https://github.com/ybouhjira/claude-code-tts)
- **Official / reference server:** —
- **Listed under:** Text-to-Speech

## What it does
Text-to-speech for Claude Code using OpenAI's TTS API, with multiple voices and cross-platform playback.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ybouhjira - claude-code-tts": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
