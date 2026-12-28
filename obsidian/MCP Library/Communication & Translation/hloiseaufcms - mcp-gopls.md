---
type: mcp
category: Communication & Translation
name: hloiseaufcms/mcp-gopls
repo: hloiseaufcms/mcp-gopls
official: false
source: https://github.com/hloiseaufcms/mcp-gopls
tags: [mcp, communication-translation]
---

# hloiseaufcms/mcp-gopls

> [!info] Small context
> Go code analysis via gopls, the Go language server.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [hloiseaufcms/mcp-gopls](https://github.com/hloiseaufcms/mcp-gopls)
- **Official / reference server:** —
- **Listed under:** Developer Tools

## What it does
Go code analysis via gopls, the Go language server.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "hloiseaufcms - mcp-gopls": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
