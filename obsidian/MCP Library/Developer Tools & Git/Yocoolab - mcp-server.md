---
type: mcp
category: Developer Tools & Git
name: Yocoolab/mcp-server
repo: Yocoolab/mcp-server
official: true
source: https://github.com/Yocoolab/mcp-server
tags: [mcp, developer-tools-git]
---

# Yocoolab/mcp-server

> [!info] Small context
> Pin visual feedback on live web pages with the Yocoolab extension and hand it to coding agents with the element, selector and screenshot attached.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [Yocoolab/mcp-server](https://github.com/Yocoolab/mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
Pin visual feedback on live web pages with the Yocoolab extension and hand it to coding agents with the element, selector and screenshot attached.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "yocoolab - mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
