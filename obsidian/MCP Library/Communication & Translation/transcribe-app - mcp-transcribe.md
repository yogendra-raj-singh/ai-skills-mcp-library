---
type: mcp
category: Communication & Translation
name: transcribe-app/mcp-transcribe
repo: transcribe-app/mcp-transcribe
official: false
source: https://github.com/transcribe-app/mcp-transcribe
tags: [mcp, communication-translation]
---

# transcribe-app/mcp-transcribe

> [!info] Small context
> Transcribe audio and video files and voice memos and work with their text content.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [transcribe-app/mcp-transcribe](https://github.com/transcribe-app/mcp-transcribe)
- **Official / reference server:** —
- **Listed under:** Text-to-Speech

## What it does
Transcribe audio and video files and voice memos and work with their text content.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "transcribe-app - mcp-transcribe": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
