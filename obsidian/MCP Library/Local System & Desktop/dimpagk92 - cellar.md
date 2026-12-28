---
type: mcp
category: Local System & Desktop
name: dimpagk92/cellar
repo: dimpagk92/cellar
official: false
source: https://github.com/dimpagk92/cellar
tags: [mcp, local-system-desktop]
---

# dimpagk92/cellar

> [!info] Small context
> Hybrid computer-use runtime combining the accessibility tree, Chrome DevTools Protocol and vision into structured context, with offline support via Ollama.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [dimpagk92/cellar](https://github.com/dimpagk92/cellar)
- **Official / reference server:** —
- **Listed under:** OS Automation

## What it does
Hybrid computer-use runtime combining the accessibility tree, Chrome DevTools Protocol and vision into structured context, with offline support via Ollama.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "dimpagk92 - cellar": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
