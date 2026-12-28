---
type: mcp
category: Files & Cloud Storage
name: 4everland/4everland-hosting-mcp
repo: 4everland/4everland-hosting-mcp
official: true
source: https://github.com/4everland/4everland-hosting-mcp
tags: [mcp, files-cloud-storage]
---

# 4everland/4everland-hosting-mcp

> [!info] Small context
> Deploy AI-generated code to decentralized storage networks such as Greenfield, IPFS and Arweave via 4EVERLAND Hosting.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [4everland/4everland-hosting-mcp](https://github.com/4everland/4everland-hosting-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Cloud Platforms

## What it does
Deploy AI-generated code to decentralized storage networks such as Greenfield, IPFS and Arweave via 4EVERLAND Hosting.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "4everland - 4everland-hosting-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
