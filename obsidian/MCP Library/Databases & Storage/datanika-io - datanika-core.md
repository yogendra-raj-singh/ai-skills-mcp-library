---
type: mcp
category: Databases & Storage
name: datanika-io/datanika-core
repo: datanika-io/datanika-core
official: true
source: https://github.com/datanika-io/datanika-core/tree/master/datanika-mcp
tags: [mcp, databases-storage]
---

# datanika-io/datanika-core

> [!info] Small context
> Datanika, the open-source ELT and dbt platform: browse connections, preview data, run dbt transforms, monitor runs and manage pipelines. Read-only by default.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [datanika-io/datanika-core](https://github.com/datanika-io/datanika-core/tree/master/datanika-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Data Platforms

## What it does
Datanika, the open-source ELT and dbt platform: browse connections, preview data, run dbt transforms, monitor runs and manage pipelines. Read-only by default.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "datanika-io - datanika-core": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
