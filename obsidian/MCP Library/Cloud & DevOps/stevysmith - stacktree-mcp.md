---
type: mcp
category: Cloud & DevOps
name: stevysmith/stacktree-mcp
repo: stevysmith/stacktree-mcp
official: true
source: https://github.com/stevysmith/stacktree-mcp
tags: [mcp, cloud-devops]
---

# stevysmith/stacktree-mcp

> [!info] Small context
> Publish agent-made HTML to private, unguessable URLs with passcode or email-domain gating, expiry, burn-after-read and in-place updates.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [stevysmith/stacktree-mcp](https://github.com/stevysmith/stacktree-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Cloud Platforms

## What it does
Publish agent-made HTML to private, unguessable URLs with passcode or email-domain gating, expiry, burn-after-read and in-place updates.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "stevysmith - stacktree-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
