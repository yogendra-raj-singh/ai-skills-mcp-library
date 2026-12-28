---
type: mcp
category: Local System & Desktop
name: ostapondo/Plonk
repo: ostapondo/Plonk
official: false
source: https://github.com/ostapondo/Plonk
tags: [mcp, local-system-desktop]
---

# ostapondo/Plonk

> [!info] Small context
> Mac window manager and menu bar utilities: arrange windows across displays, snap to custom zones, save workspaces, window screenshots and on-device OCR.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [ostapondo/Plonk](https://github.com/ostapondo/Plonk)
- **Official / reference server:** —
- **Listed under:** OS Automation

## What it does
Mac window manager and menu bar utilities: arrange windows across displays, snap to custom zones, save workspaces, window screenshots and on-device OCR.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ostapondo - plonk": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
