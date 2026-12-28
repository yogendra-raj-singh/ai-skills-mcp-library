---
type: mcp
category: Files & Cloud Storage
name: lizard-build/lizard-mcp
repo: lizard-build/lizard-mcp
official: true
source: https://github.com/lizard-build/lizard-mcp
tags: [mcp, files-cloud-storage]
---

# lizard-build/lizard-mcp

> [!info] Small context
> Deploy services on Lizard with managed Postgres, Redis and S3, logs and metrics, secrets, scaling and custom domains.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [lizard-build/lizard-mcp](https://github.com/lizard-build/lizard-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Cloud Platforms

## What it does
Deploy services on Lizard with managed Postgres, Redis and S3, logs and metrics, secrets, scaling and custom domains.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "lizard-build - lizard-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
