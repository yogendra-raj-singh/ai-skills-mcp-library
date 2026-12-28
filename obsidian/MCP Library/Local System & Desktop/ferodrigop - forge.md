---
type: mcp
category: Local System & Desktop
name: ferodrigop/forge
repo: ferodrigop/forge
official: false
source: https://github.com/ferodrigop/forge
tags: [mcp, local-system-desktop]
---

# ferodrigop/forge

> [!info] Small context
> Terminal for AI coding agents: persistent PTY sessions, incremental reads, headless screen capture, multi-agent orchestration and a web dashboard.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [ferodrigop/forge](https://github.com/ferodrigop/forge)
- **Official / reference server:** —
- **Listed under:** Command Line

## What it does
Terminal for AI coding agents: persistent PTY sessions, incremental reads, headless screen capture, multi-agent orchestration and a web dashboard.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ferodrigop - forge": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
