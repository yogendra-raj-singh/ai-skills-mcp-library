---
type: mcp
category: Weather & Environment
name: davidsimoes/digisign-mcp
repo: davidsimoes/digisign-mcp
official: false
source: https://github.com/davidsimoes/digisign-mcp
tags: [mcp, weather-environment]
---

# davidsimoes/digisign-mcp

> [!info] Small context
> Create, send and manage digital signature envelopes via the DigiSign.cz API.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [davidsimoes/digisign-mcp](https://github.com/davidsimoes/digisign-mcp)
- **Official / reference server:** —
- **Listed under:** Other Tools and Integrations

## What it does
Create, send and manage digital signature envelopes via the DigiSign.cz API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "davidsimoes - digisign-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
