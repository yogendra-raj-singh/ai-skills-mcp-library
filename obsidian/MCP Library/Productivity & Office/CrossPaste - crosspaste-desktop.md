---
type: mcp
category: Productivity & Office
name: CrossPaste/crosspaste-desktop
repo: CrossPaste/crosspaste-desktop
official: true
source: https://github.com/CrossPaste/crosspaste-desktop
tags: [mcp, productivity-office]
---

# CrossPaste/crosspaste-desktop

> [!info] Small context
> Cross-device clipboard manager: search synced clipboard history, read OCR text from copied images and add new clipboard items.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [CrossPaste/crosspaste-desktop](https://github.com/CrossPaste/crosspaste-desktop)
- **Official / reference server:** ✅ yes
- **Listed under:** Workplace & Productivity

## What it does
Cross-device clipboard manager: search synced clipboard history, read OCR text from copied images and add new clipboard items.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "crosspaste - crosspaste-desktop": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
