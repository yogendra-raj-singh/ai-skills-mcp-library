---
type: mcp
category: Files & Cloud Storage
name: alexbakers/mcp-ipfs
repo: alexbakers/mcp-ipfs
official: false
source: https://github.com/alexbakers/mcp-ipfs
tags: [mcp, files-cloud-storage]
---

# alexbakers/mcp-ipfs

> [!info] Small context
> Upload to and manipulate IPFS storage.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [alexbakers/mcp-ipfs](https://github.com/alexbakers/mcp-ipfs)
- **Official / reference server:** —
- **Listed under:** Cloud Platforms

## What it does
Upload to and manipulate IPFS storage.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "alexbakers - mcp-ipfs": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
