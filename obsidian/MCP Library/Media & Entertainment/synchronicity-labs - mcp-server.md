---
type: mcp
category: Media & Entertainment
name: synchronicity-labs/mcp-server
repo: synchronicity-labs/mcp-server
official: true
source: https://github.com/synchronicity-labs/mcp-server
tags: [mcp, media-entertainment]
---

# synchronicity-labs/mcp-server

> [!info] Small context
> Official sync. labs server: lipsync videos to new audio or a typed script, translate and dub videos with matching lips, generate speech, clone voices and manage assets. Hosted at `https://mcp.sync.so/mcp` with OAuth sign-in, or run locally with an API key.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [synchronicity-labs/mcp-server](https://github.com/synchronicity-labs/mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Multimedia Process

## What it does
Official sync. labs server: lipsync videos to new audio or a typed script, translate and dub videos with matching lips, generate speech, clone voices and manage assets. Hosted at `https://mcp.sync.so/mcp` with OAuth sign-in, or run locally with an API key.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "synchronicity-labs - mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
