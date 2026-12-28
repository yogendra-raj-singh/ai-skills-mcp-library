---
type: mcp
category: Files & Cloud Storage
name: FacundoLucci/plsreadme
repo: FacundoLucci/plsreadme
official: false
source: https://github.com/FacundoLucci/plsreadme
tags: [mcp, files-cloud-storage]
---

# FacundoLucci/plsreadme

> [!info] Small context
> Share Markdown files and text as readable web links.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [FacundoLucci/plsreadme](https://github.com/FacundoLucci/plsreadme)
- **Official / reference server:** —
- **Listed under:** File Systems

## What it does
Share Markdown files and text as readable web links.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "facundolucci - plsreadme": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
