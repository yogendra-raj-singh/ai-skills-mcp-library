---
type: mcp
category: Weather & Environment
name: osinmv/funciton-lookup-mcp
repo: osinmv/function-lookup-mcp
official: false
source: https://github.com/osinmv/function-lookup-mcp
tags: [mcp, weather-environment]
---

# osinmv/funciton-lookup-mcp

> [!info] Small context
> Look up function signatures.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [osinmv/funciton-lookup-mcp](https://github.com/osinmv/function-lookup-mcp)
- **Official / reference server:** —
- **Listed under:** Other Tools and Integrations

## What it does
Look up function signatures.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "osinmv - funciton-lookup-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
