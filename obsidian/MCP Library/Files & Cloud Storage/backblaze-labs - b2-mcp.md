---
type: mcp
category: Files & Cloud Storage
name: backblaze-labs/b2-mcp
repo: backblaze-labs/b2-mcp
official: true
source: https://github.com/backblaze-labs/b2-mcp
tags: [mcp, files-cloud-storage]
---

# backblaze-labs/b2-mcp

> [!info] Small context
> Manage Backblaze B2 buckets, files, keys, Object Lock and S3-compatible storage.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [backblaze-labs/b2-mcp](https://github.com/backblaze-labs/b2-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Cloud Platforms

## What it does
Manage Backblaze B2 buckets, files, keys, Object Lock and S3-compatible storage.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "backblaze-labs - b2-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
