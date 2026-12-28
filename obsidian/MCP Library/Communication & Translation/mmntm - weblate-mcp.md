---
type: mcp
category: Communication & Translation
name: mmntm/weblate-mcp
repo: mmntm/weblate-mcp
official: false
source: https://github.com/mmntm/weblate-mcp
tags: [mcp, communication-translation]
---

# mmntm/weblate-mcp

> [!info] Small context
> Weblate translation management: translation tasks, project management and content discovery with format transformations.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [mmntm/weblate-mcp](https://github.com/mmntm/weblate-mcp)
- **Official / reference server:** —
- **Listed under:** Translation Services

## What it does
Weblate translation management: translation tasks, project management and content discovery with format transformations.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "mmntm - weblate-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
