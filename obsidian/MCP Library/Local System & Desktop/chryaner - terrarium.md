---
type: mcp
category: Local System & Desktop
name: chryaner/terrarium
repo: chryaner/terrarium
official: false
source: https://github.com/chryaner/terrarium
tags: [mcp, local-system-desktop]
---

# chryaner/terrarium

> [!info] Small context
> Fork, break and revert VirtualBox VMs with linked clones and RAM snapshots, and drive GUI-only guests via screenshots and input without SSH or a guest agent.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [chryaner/terrarium](https://github.com/chryaner/terrarium)
- **Official / reference server:** —
- **Listed under:** OS Automation

## What it does
Fork, break and revert VirtualBox VMs with linked clones and RAM snapshots, and drive GUI-only guests via screenshots and input without SSH or a guest agent.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "chryaner - terrarium": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
