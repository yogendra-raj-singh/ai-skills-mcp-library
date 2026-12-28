---
type: mcp
category: Communication & Translation
name: loudreader/loudkit
repo: loudreader/loudkit
official: false
source: https://github.com/loudreader/loudkit
tags: [mcp, communication-translation]
---

# loudreader/loudkit

> [!info] Small context
> Local text-to-speech from an on-device model with multiple voices and languages, cloned voice profiles and WAV, FLAC, MP3 or Opus output.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [loudreader/loudkit](https://github.com/loudreader/loudkit)
- **Official / reference server:** —
- **Listed under:** Text-to-Speech

## What it does
Local text-to-speech from an on-device model with multiple voices and languages, cloned voice profiles and WAV, FLAC, MP3 or Opus output.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "loudreader - loudkit": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
