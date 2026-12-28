---
type: mcp
category: Files & Cloud Storage
name: xns-cloud/relayer-mcp
repo: xns-cloud/relayer-mcp
official: true
source: https://github.com/xns-cloud/relayer-mcp
tags: [mcp, files-cloud-storage]
---

# xns-cloud/relayer-mcp

> [!info] Small context
> Install and manage a self-hosted XNS Relayer, S3-compatible object storage on a decentralized provider network: setup, health, configuration and backups.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [xns-cloud/relayer-mcp](https://github.com/xns-cloud/relayer-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Cloud Platforms

## What it does
Install and manage a self-hosted XNS Relayer, S3-compatible object storage on a decentralized provider network: setup, health, configuration and backups.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "xns-cloud - relayer-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
