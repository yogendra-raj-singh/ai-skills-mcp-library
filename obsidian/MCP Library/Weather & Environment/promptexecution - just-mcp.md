---
type: mcp
category: Weather & Environment
name: promptexecution/just-mcp
repo: promptexecution/just-mcp
official: false
source: https://github.com/promptexecution/just-mcp
tags: [mcp, weather-environment]
---

# promptexecution/just-mcp

> [!info] Small context
> Justfile integration: run CLI or script commands with parameters and environment variable support.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [promptexecution/just-mcp](https://github.com/promptexecution/just-mcp)
- **Official / reference server:** —
- **Listed under:** Developer Tools

## What it does
Justfile integration: run CLI or script commands with parameters and environment variable support.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "promptexecution - just-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
