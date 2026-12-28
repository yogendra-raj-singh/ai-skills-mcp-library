---
type: mcp
category: Health & Fitness
name: lewo-media/safe-mind-tools
repo: lewo-media/safe-mind-tools
official: true
source: https://github.com/lewo-media/safe-mind-tools
tags: [mcp, health-fitness]
---

# lewo-media/safe-mind-tools

> [!info] Small context
> Create and run the legally required psychological risk assessment (GBU Psyche) for German companies via Safe Mind: onboard accounts, set up departments, create survey drafts, and read anonymity-protected aggregated results.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [lewo-media/safe-mind-tools](https://github.com/lewo-media/safe-mind-tools)
- **Official / reference server:** ✅ yes
- **Listed under:** Health & Wellness

## What it does
Create and run the legally required psychological risk assessment (GBU Psyche) for German companies via Safe Mind: onboard accounts, set up departments, create survey drafts, and read anonymity-protected aggregated results.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "lewo-media - safe-mind-tools": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
