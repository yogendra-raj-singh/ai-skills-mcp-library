---
type: mcp
category: Communication & Translation
name: waxberry-dev/live-translate-mcp
repo: waxberry-dev/live-translate-mcp
official: false
source: https://github.com/waxberry-dev/live-translate-mcp
tags: [mcp, communication-translation]
---

# waxberry-dev/live-translate-mcp

> [!info] Small context
> Real-time English-Mandarin speech translation: local Whisper transcription, translation via the Claude API and local speech synthesis with Piper TTS.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [waxberry-dev/live-translate-mcp](https://github.com/waxberry-dev/live-translate-mcp)
- **Official / reference server:** —
- **Listed under:** Translation Services

## What it does
Real-time English-Mandarin speech translation: local Whisper transcription, translation via the Claude API and local speech synthesis with Piper TTS.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "waxberry-dev - live-translate-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
