---
type: mcp
category: Developer Tools & Git
name: reflagcom/mcp
repo: reflagcom/javascript
official: true
source: https://github.com/reflagcom/javascript/tree/main/packages/cli#model-context-protocol
tags: [mcp, developer-tools-git]
---

# reflagcom/mcp

> [!info] Small context
> Manage Reflag feature flags from chat in your IDE.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [reflagcom/mcp](https://github.com/reflagcom/javascript/tree/main/packages/cli#model-context-protocol)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
Manage Reflag feature flags from chat in your IDE.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "reflagcom - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
