---
type: mcp
category: Productivity & Office
name: smartdatabrokers/slideforge-mcp
repo: smartdatabrokers/slideforge-mcp
official: true
source: https://github.com/smartdatabrokers/slideforge-mcp
tags: [mcp, productivity-office]
---

# smartdatabrokers/slideforge-mcp

> [!info] Small context
> Editable PowerPoint decks from typed slide intents: deterministic rendering, verbatim data binding, fidelity reports, brand templates and translation.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [smartdatabrokers/slideforge-mcp](https://github.com/smartdatabrokers/slideforge-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Workplace & Productivity

## What it does
Editable PowerPoint decks from typed slide intents: deterministic rendering, verbatim data binding, fidelity reports, brand templates and translation.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "smartdatabrokers - slideforge-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
