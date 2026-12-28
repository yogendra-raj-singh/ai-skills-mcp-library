---
type: mcp
category: Communication & Translation
name: eviscerations/whisper-windows-mcp
repo: eviscerations/whisper-windows-mcp
official: false
source: https://github.com/eviscerations/whisper-windows-mcp
tags: [mcp, communication-translation]
---

# eviscerations/whisper-windows-mcp

> [!info] Small context
> Local audio and video transcription on Windows using whisper.cpp with Vulkan GPU acceleration: batch processing, multilingual support and background jobs.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [eviscerations/whisper-windows-mcp](https://github.com/eviscerations/whisper-windows-mcp)
- **Official / reference server:** —
- **Listed under:** Speech-to-Text

## What it does
Local audio and video transcription on Windows using whisper.cpp with Vulkan GPU acceleration: batch processing, multilingual support and background jobs.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "eviscerations - whisper-windows-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
