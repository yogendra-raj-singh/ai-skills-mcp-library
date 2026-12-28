---
type: mcp
category: Health & Fitness
name: khaoss85/arvo-mcp
repo: khaoss85/arvo-mcp
official: false
source: https://github.com/khaoss85/arvo-mcp
tags: [mcp, health-fitness]
---

# khaoss85/arvo-mcp

> [!info] Small context
> Arvo AI workout coach: access training data, workout history, personal records and body progress.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [khaoss85/arvo-mcp](https://github.com/khaoss85/arvo-mcp)
- **Official / reference server:** —
- **Listed under:** Sports

## What it does
Arvo AI workout coach: access training data, workout history, personal records and body progress.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "khaoss85 - arvo-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
