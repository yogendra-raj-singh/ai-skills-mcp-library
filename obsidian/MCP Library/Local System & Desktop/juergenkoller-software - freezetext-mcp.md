---
type: mcp
category: Local System & Desktop
name: juergenkoller-software/freezetext-mcp
repo: juergenkoller-software/freezetext-mcp
official: false
source: https://github.com/juergenkoller-software/freezetext-mcp
tags: [mcp, local-system-desktop]
---

# juergenkoller-software/freezetext-mcp

> [!info] Small context
> Screen OCR on macOS via FreezeText: freeze the screen and extract text with Apple Vision, OCR regions or images, and search capture history.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [juergenkoller-software/freezetext-mcp](https://github.com/juergenkoller-software/freezetext-mcp)
- **Official / reference server:** —
- **Listed under:** OS Automation

## What it does
Screen OCR on macOS via FreezeText: freeze the screen and extract text with Apple Vision, OCR regions or images, and search capture history.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "juergenkoller-software - freezetext-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
