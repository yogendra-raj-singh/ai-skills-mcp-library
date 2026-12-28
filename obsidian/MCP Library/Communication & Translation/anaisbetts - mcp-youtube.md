---
type: mcp
category: Communication & Translation
name: anaisbetts/mcp-youtube
repo: anaisbetts/mcp-youtube
official: false
source: https://github.com/anaisbetts/mcp-youtube
tags: [mcp, communication-translation]
---

# anaisbetts/mcp-youtube

> [!info] Small context
> Fetch YouTube subtitles.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [anaisbetts/mcp-youtube](https://github.com/anaisbetts/mcp-youtube)
- **Official / reference server:** —
- **Listed under:** Other Tools and Integrations

## What it does
Fetch YouTube subtitles.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "anaisbetts - mcp-youtube": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
