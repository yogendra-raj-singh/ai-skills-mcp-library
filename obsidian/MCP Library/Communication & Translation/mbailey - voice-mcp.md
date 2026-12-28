---
type: mcp
category: Communication & Translation
name: mbailey/voice-mcp
repo: mbailey/voice-mcp
official: false
source: https://github.com/mbailey/voice-mcp
tags: [mcp, communication-translation]
---

# mbailey/voice-mcp

> [!info] Small context
> Voice interaction: speech-to-text, text-to-speech and real-time voice conversations via local microphone, OpenAI-compatible APIs and LiveKit.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [mbailey/voice-mcp](https://github.com/mbailey/voice-mcp)
- **Official / reference server:** —
- **Listed under:** Text-to-Speech

## What it does
Voice interaction: speech-to-text, text-to-speech and real-time voice conversations via local microphone, OpenAI-compatible APIs and LiveKit.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "mbailey - voice-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
