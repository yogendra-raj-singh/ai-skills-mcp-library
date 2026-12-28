---
type: mcp
category: Databases & Storage
name: datris/datris-platform-oss
repo: datris/datris-platform-oss
official: true
source: https://github.com/datris/datris-platform-oss
tags: [mcp, databases-storage]
---

# datris/datris-platform-oss

> [!info] Small context
> Official MCP server for [Datris](https://datris.ai), the open-source data control plane for AI agents. 78 tools to acquire data with AI-generated taps, validate it with plain-English rules, land it in PostgreSQL, MongoDB, Snowflake, Databricks, Kafka, S3/MinIO, or vector stores (Qdrant, Weaviate, Milvus, Chroma, pgvector), and query it back with provenance. Credentials stay in HashiCorp Vault; agents reference secrets by name. Install: `pip install datris-mcp-server`.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [datris/datris-platform-oss](https://github.com/datris/datris-platform-oss)
- **Official / reference server:** ✅ yes
- **Listed under:** Data Platforms

## What it does
Official MCP server for [Datris](https://datris.ai), the open-source data control plane for AI agents. 78 tools to acquire data with AI-generated taps, validate it with plain-English rules, land it in PostgreSQL, MongoDB, Snowflake, Databricks, Kafka, S3/MinIO, or vector stores (Qdrant, Weaviate, Milvus, Chroma, pgvector), and query it back with provenance. Credentials stay in HashiCorp Vault; agents reference secrets by name. Install: `pip install datris-mcp-server`.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "datris - datris-platform-oss": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
