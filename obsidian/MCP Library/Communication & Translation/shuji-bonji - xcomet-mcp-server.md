---
type: mcp
category: Communication & Translation
name: shuji-bonji/xcomet-mcp-server
repo: shuji-bonji/xcomet-mcp-server
official: false
source: https://github.com/shuji-bonji/xcomet-mcp-server
tags: [mcp, communication-translation]
---

# shuji-bonji/xcomet-mcp-server

> [!info] Small context
> Translation quality evaluation with xCOMET models: quality scoring, error detection with severity levels and batch processing.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [shuji-bonji/xcomet-mcp-server](https://github.com/shuji-bonji/xcomet-mcp-server)
- **Official / reference server:** —
- **Listed under:** Translation Services

## What it does
Translation quality evaluation with xCOMET models: quality scoring, error detection with severity levels and batch processing.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "shuji-bonji - xcomet-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
