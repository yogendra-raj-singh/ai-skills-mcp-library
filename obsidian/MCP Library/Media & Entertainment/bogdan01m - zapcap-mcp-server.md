---
type: mcp
category: Media & Entertainment
name: bogdan01m/zapcap-mcp-server
repo: bogdan01m/zapcap-mcp-server
official: false
source: https://github.com/bogdan01m/zapcap-mcp-server
tags: [mcp, media-entertainment]
---

# bogdan01m/zapcap-mcp-server

> [!info] Small context
> Video caption and B-roll generation via the ZapCap API.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [bogdan01m/zapcap-mcp-server](https://github.com/bogdan01m/zapcap-mcp-server)
- **Official / reference server:** —
- **Listed under:** Multimedia Process

## What it does
Video caption and B-roll generation via the ZapCap API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "bogdan01m - zapcap-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
