---
type: mcp
category: Local System & Desktop
name: lacs-project/sysknife
repo: lacs-project/sysknife
official: false
source: https://github.com/lacs-project/sysknife
tags: [mcp, local-system-desktop]
---

# lacs-project/sysknife

> [!info] Small context
> Linux system administration via typed actions instead of shell strings, with a signed audit log, one-time approval receipts and automatic rollback.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [lacs-project/sysknife](https://github.com/lacs-project/sysknife)
- **Official / reference server:** —
- **Listed under:** Command Line

## What it does
Linux system administration via typed actions instead of shell strings, with a signed audit log, one-time approval receipts and automatic rollback.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "lacs-project - sysknife": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
