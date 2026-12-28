---
type: mcp
category: Local System & Desktop
name: soren-achebe/backscroll
repo: soren-achebe/backscroll
official: false
source: https://github.com/soren-achebe/backscroll
tags: [mcp, local-system-desktop]
---

# soren-achebe/backscroll

> [!info] Small context
> Search, retrieve and diff the output of past terminal commands, recorded locally with exit codes, cwd and duration, with secret redaction by default.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [soren-achebe/backscroll](https://github.com/soren-achebe/backscroll)
- **Official / reference server:** —
- **Listed under:** Command Line

## What it does
Search, retrieve and diff the output of past terminal commands, recorded locally with exit codes, cwd and duration, with secret redaction by default.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "soren-achebe - backscroll": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
