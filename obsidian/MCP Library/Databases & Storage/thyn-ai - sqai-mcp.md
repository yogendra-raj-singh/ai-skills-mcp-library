---
type: mcp
category: Databases & Storage
name: thyn-ai/sqai-mcp
repo: thyn-ai/sqai-mcp
official: true
source: https://github.com/thyn-ai/sqai-mcp
tags: [mcp, databases-storage]
---

# thyn-ai/sqai-mcp

> [!info] Small context
> Official SQAI MCP server — three governed tools over structured data: listSources (capability discovery), queryData (deterministic read-only queries + computation with plan_hash/result_id provenance), explainQuery (dry-run plan validation). Stdio; execution requires the one-time free `sqai login` (device registration). `npm i -g @thyn-ai/sqai-mcp`

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [thyn-ai/sqai-mcp](https://github.com/thyn-ai/sqai-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Data Platforms

## What it does
Official SQAI MCP server — three governed tools over structured data: listSources (capability discovery), queryData (deterministic read-only queries + computation with plan_hash/result_id provenance), explainQuery (dry-run plan validation). Stdio; execution requires the one-time free `sqai login` (device registration). `npm i -g @thyn-ai/sqai-mcp`

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "thyn-ai - sqai-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
