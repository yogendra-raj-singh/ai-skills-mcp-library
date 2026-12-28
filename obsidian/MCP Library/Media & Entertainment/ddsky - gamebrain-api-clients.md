---
type: mcp
category: Media & Entertainment
name: ddsky/gamebrain-api-clients
repo: ddsky/gamebrain-api-clients
official: false
source: https://github.com/ddsky/gamebrain-api-clients
tags: [mcp, media-entertainment]
---

# ddsky/gamebrain-api-clients

> [!info] Small context
> Search and discover video games on any platform via the GameBrain API.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [ddsky/gamebrain-api-clients](https://github.com/ddsky/gamebrain-api-clients)
- **Official / reference server:** —
- **Listed under:** Gaming

## What it does
Search and discover video games on any platform via the GameBrain API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ddsky - gamebrain-api-clients": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
