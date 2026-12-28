---
type: mcp
category: Weather & Environment
name: esignaturescom/mcp-server-esignatures
repo: esignaturescom/mcp-server-esignatures
official: false
source: https://github.com/esignaturescom/mcp-server-esignatures
tags: [mcp, weather-environment]
---

# esignaturescom/mcp-server-esignatures

> [!info] Small context
> Contract and template management for drafting, reviewing and sending binding contracts via the eSignatures API.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [esignaturescom/mcp-server-esignatures](https://github.com/esignaturescom/mcp-server-esignatures)
- **Official / reference server:** —
- **Listed under:** Other Tools and Integrations

## What it does
Contract and template management for drafting, reviewing and sending binding contracts via the eSignatures API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "esignaturescom - mcp-server-esignatures": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
