---
type: mcp
category: Developer Tools & Git
name: ReviewGate/reviewgate
repo: ReviewGate/reviewgate
official: true
source: https://github.com/ReviewGate/reviewgate
tags: [mcp, developer-tools-git]
---

# ReviewGate/reviewgate

> [!info] Small context
> Code review against your team's written rules: a generator finds issues and an independent judge filters them, with a pre-push gate and PR bot.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [ReviewGate/reviewgate](https://github.com/ReviewGate/reviewgate)
- **Official / reference server:** ✅ yes
- **Listed under:** Version Control

## What it does
Code review against your team's written rules: a generator finds issues and an independent judge filters them, with a pre-push gate and PR bot.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "reviewgate - reviewgate": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
