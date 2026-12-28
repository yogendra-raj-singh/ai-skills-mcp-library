---
type: mcp
category: Databases & Storage
name: dbt-labs/dbt-mcp
repo: dbt-labs/dbt-mcp
official: true
source: https://github.com/dbt-labs/dbt-mcp
tags: [mcp, databases-storage]
---

# dbt-labs/dbt-mcp

> [!info] Small context
> dbt integration: dbt Core and Cloud CLI, project metadata discovery, model information and semantic layer queries.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [dbt-labs/dbt-mcp](https://github.com/dbt-labs/dbt-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Data Platforms

## What it does
dbt integration: dbt Core and Cloud CLI, project metadata discovery, model information and semantic layer queries.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "dbt-labs - dbt-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
