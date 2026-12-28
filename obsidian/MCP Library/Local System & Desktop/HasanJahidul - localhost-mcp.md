---
type: mcp
category: Local System & Desktop
name: HasanJahidul/localhost-mcp
repo: HasanJahidul/localhost-mcp
official: false
source: https://github.com/HasanJahidul/localhost-mcp
tags: [mcp, local-system-desktop]
---

# HasanJahidul/localhost-mcp

> [!info] Small context
> Inspect, manage and kill local dev servers: see what listens on each port, diagnose port conflicts, find zombie processes and kill by PID or port.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [HasanJahidul/localhost-mcp](https://github.com/HasanJahidul/localhost-mcp)
- **Official / reference server:** —
- **Listed under:** Command Line

## What it does
Inspect, manage and kill local dev servers: see what listens on each port, diagnose port conflicts, find zombie processes and kill by PID or port.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "hasanjahidul - localhost-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
