---
type: mcp
category: Databases & Storage
name: cr7258/elasticsearch-mcp-server
repo: cr7258/elasticsearch-mcp-server
official: false
source: https://github.com/cr7258/elasticsearch-mcp-server
tags: [mcp, databases-storage]
---

# cr7258/elasticsearch-mcp-server

> [!info] Small context
> Interact with Elasticsearch.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [cr7258/elasticsearch-mcp-server](https://github.com/cr7258/elasticsearch-mcp-server)
- **Official / reference server:** —
- **Listed under:** Databases

## What it does
Interact with Elasticsearch.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "cr7258 - elasticsearch-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
