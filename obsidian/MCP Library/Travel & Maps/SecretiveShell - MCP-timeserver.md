---
type: mcp
category: Travel & Maps
name: SecretiveShell/MCP-timeserver
repo: SecretiveShell/MCP-timeserver
official: false
source: https://github.com/SecretiveShell/MCP-timeserver
tags: [mcp, travel-maps]
---

# SecretiveShell/MCP-timeserver

> [!info] Small context
> Get the time in any timezone and the current local time.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [SecretiveShell/MCP-timeserver](https://github.com/SecretiveShell/MCP-timeserver)
- **Official / reference server:** —
- **Listed under:** Location Services

## What it does
Get the time in any timezone and the current local time.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "secretiveshell - mcp-timeserver": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
