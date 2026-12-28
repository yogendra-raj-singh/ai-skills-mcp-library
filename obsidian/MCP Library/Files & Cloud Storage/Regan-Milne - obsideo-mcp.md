---
type: mcp
category: Files & Cloud Storage
name: Regan-Milne/obsideo-mcp
repo: Regan-Milne/obsideo-mcp
official: true
source: https://github.com/Regan-Milne/obsideo-mcp
tags: [mcp, files-cloud-storage]
---

# Regan-Milne/obsideo-mcp

> [!info] Small context
> Encrypted S3-compatible object storage with cryptographic possession proofs: put, get, list and delete objects, with optional client-side encryption.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [Regan-Milne/obsideo-mcp](https://github.com/Regan-Milne/obsideo-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** File Systems

## What it does
Encrypted S3-compatible object storage with cryptographic possession proofs: put, get, list and delete objects, with optional client-side encryption.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "regan-milne - obsideo-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
