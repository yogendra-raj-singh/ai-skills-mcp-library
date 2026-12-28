---
type: mcp
category: Weather & Environment
name: sonirico/mcp-shell
repo: sonirico/mcp-shell
official: false
source: https://github.com/sonirico/mcp-shell
tags: [mcp, weather-environment]
---

# sonirico/mcp-shell

> [!info] Small context
> Run shell commands securely, auditably and on demand in isolated environments such as Docker.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [sonirico/mcp-shell](https://github.com/sonirico/mcp-shell)
- **Official / reference server:** —
- **Listed under:** Coding Agents

## What it does
Run shell commands securely, auditably and on demand in isolated environments such as Docker.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "sonirico - mcp-shell": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
