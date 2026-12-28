---
type: mcp
category: Communication & Translation
name: translated/lara-mcp
repo: translated/lara-mcp
official: true
source: https://github.com/translated/lara-mcp
tags: [mcp, communication-translation]
---

# translated/lara-mcp

> [!info] Small context
> Translate text with the Lara Translate API, including language detection and context-aware translations.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [translated/lara-mcp](https://github.com/translated/lara-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Translation Services

## What it does
Translate text with the Lara Translate API, including language detection and context-aware translations.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "translated - lara-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
