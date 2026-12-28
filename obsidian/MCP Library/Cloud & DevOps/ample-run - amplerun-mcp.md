---
type: mcp
category: Cloud & DevOps
name: ample-run/amplerun-mcp
repo: ample-run/amplerun-mcp
official: true
source: https://github.com/ample-run/amplerun-mcp
tags: [mcp, cloud-devops]
---

# ample-run/amplerun-mcp

> [!info] Small context
> Find, quote, rent and stop GPUs on AmpleRun, paid from a USDC or USDT balance on Base. Read-only unless you allow spending; every rental has a hard budget cap.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [ample-run/amplerun-mcp](https://github.com/ample-run/amplerun-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Cloud Platforms

## What it does
Find, quote, rent and stop GPUs on AmpleRun, paid from a USDC or USDT balance on Base. Read-only unless you allow spending; every rental has a hard budget cap.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ample-run - amplerun-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
