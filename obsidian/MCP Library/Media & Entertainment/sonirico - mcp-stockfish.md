---
type: mcp
category: Media & Entertainment
name: sonirico/mcp-stockfish
repo: sonirico/mcp-stockfish
official: false
source: https://github.com/sonirico/mcp-stockfish
tags: [mcp, media-entertainment]
---

# sonirico/mcp-stockfish

> [!info] Small context
> Access the Stockfish chess engine.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [sonirico/mcp-stockfish](https://github.com/sonirico/mcp-stockfish)
- **Official / reference server:** —
- **Listed under:** Gaming

## What it does
Access the Stockfish chess engine.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "sonirico - mcp-stockfish": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
