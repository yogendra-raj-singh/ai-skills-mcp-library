---
type: mcp
category: Developer Tools & Git
name: canopy-labs/featureflip-mcp
repo: canopy-labs/featureflip-mcp
official: true
source: https://github.com/canopy-labs/featureflip-mcp
tags: [mcp, developer-tools-git]
---

# canopy-labs/featureflip-mcp

> [!info] Small context
> Manage Featureflip feature flags: create and toggle flags, edit targeting rules and find stale flags.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [canopy-labs/featureflip-mcp](https://github.com/canopy-labs/featureflip-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
Manage Featureflip feature flags: create and toggle flags, edit targeting rules and find stale flags.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "canopy-labs - featureflip-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
