---
type: mcp
category: Local System & Desktop
name: AICommander-dev/aicommander
repo: AICommander-dev/aicommander
official: false
source: https://github.com/AICommander-dev/aicommander
tags: [mcp, local-system-desktop]
---

# AICommander-dev/aicommander

> [!info] Small context
> Outbound-only remote shell, detached long-running jobs and temporary file transfer for AI agents, without exposing SSH, ports or a VPN.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [AICommander-dev/aicommander](https://github.com/AICommander-dev/aicommander)
- **Official / reference server:** —
- **Listed under:** Command Line

## What it does
Outbound-only remote shell, detached long-running jobs and temporary file transfer for AI agents, without exposing SSH, ports or a VPN.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "aicommander-dev - aicommander": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
