---
type: mcp
category: Databases & Storage
name: greencalculus/greencalculus-mcp
repo: greencalculus/greencalculus-mcp
official: true
source: https://github.com/greencalculus/greencalculus-mcp
tags: [mcp, databases-storage]
---

# greencalculus/greencalculus-mcp

> [!info] Small context
> Greenhouse-gas emission factors and carbon calculations (activity, embodied EN 15978, PCAF financed emissions) with source references and data versions.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [greencalculus/greencalculus-mcp](https://github.com/greencalculus/greencalculus-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Data Platforms

## What it does
Greenhouse-gas emission factors and carbon calculations (activity, embodied EN 15978, PCAF financed emissions) with source references and data versions.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "greencalculus - greencalculus-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
