---
type: mcp
category: Files & Cloud Storage
name: gagarin-cloud/mcp
repo: gagarin-cloud/mcp
official: true
source: https://github.com/gagarin-cloud/mcp
tags: [mcp, files-cloud-storage]
---

# gagarin-cloud/mcp

> [!info] Small context
> Deploy and run apps on gagarin.cloud from your agent: services, Postgres, Qdrant, Valkey and S3 buckets, domains, logs, alerts, rollback and project memory, with deletions waiting for email approval. Remote server with OAuth sign-in.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [gagarin-cloud/mcp](https://github.com/gagarin-cloud/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Cloud Platforms

## What it does
Deploy and run apps on gagarin.cloud from your agent: services, Postgres, Qdrant, Valkey and S3 buckets, domains, logs, alerts, rollback and project memory, with deletions waiting for email approval. Remote server with OAuth sign-in.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "gagarin-cloud - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
