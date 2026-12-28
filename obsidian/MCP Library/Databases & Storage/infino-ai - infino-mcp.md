---
type: mcp
category: Databases & Storage
name: infino-ai/infino-mcp
repo: infino-ai/infino-mcp
official: true
source: https://github.com/infino-ai/infino-mcp
tags: [mcp, databases-storage]
---

# infino-ai/infino-mcp

> [!info] Small context
> Retrieval over your own data with Infino (BM25 full-text, vector, hybrid and SQL), an embedded engine on Apache Parquet over object storage.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [infino-ai/infino-mcp](https://github.com/infino-ai/infino-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Databases

## What it does
Retrieval over your own data with Infino (BM25 full-text, vector, hybrid and SQL), an embedded engine on Apache Parquet over object storage.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "infino-ai - infino-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
