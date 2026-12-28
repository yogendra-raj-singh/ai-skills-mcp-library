---
type: mcp
category: Local System & Desktop
name: WhenLabs-org/when
repo: WhenLabs-org/when
official: false
source: https://github.com/WhenLabs-org/when
tags: [mcp, local-system-desktop]
---

# WhenLabs-org/when

> [!info] Small context
> Developer toolkit: stack detection for AI context files, port conflicts, .env schema validation, docs drift, dependency license audits and task timing.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [WhenLabs-org/when](https://github.com/WhenLabs-org/when)
- **Official / reference server:** —
- **Listed under:** Command Line

## What it does
Developer toolkit: stack detection for AI context files, port conflicts, .env schema validation, docs drift, dependency license audits and task timing.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "whenlabs-org - when": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
