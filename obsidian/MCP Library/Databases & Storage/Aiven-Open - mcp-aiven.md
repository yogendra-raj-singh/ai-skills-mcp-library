---
type: mcp
category: Databases & Storage
name: Aiven-Open/mcp-aiven
repo: Aiven-Open/mcp-aiven
official: true
source: https://github.com/Aiven-Open/mcp-aiven
tags: [mcp, databases-storage]
---

# Aiven-Open/mcp-aiven

> [!info] Small context
> Navigate Aiven projects and interact with PostgreSQL, Apache Kafka, ClickHouse and OpenSearch services.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [Aiven-Open/mcp-aiven](https://github.com/Aiven-Open/mcp-aiven)
- **Official / reference server:** ✅ yes
- **Listed under:** Databases

## What it does
Navigate Aiven projects and interact with PostgreSQL, Apache Kafka, ClickHouse and OpenSearch services.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "aiven-open - mcp-aiven": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
