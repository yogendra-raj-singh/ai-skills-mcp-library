---
type: mcp
category: Developer Tools & Git
name: extentos/mcp-server
repo: extentos/mcp-server
official: true
source: https://github.com/extentos/mcp-server
tags: [mcp, developer-tools-git]
---

# extentos/mcp-server

> [!info] Small context
> Build smart-glasses apps: scaffold, validate and simulate Meta smart glasses integrations (camera capture, voice, audio) in Android and iOS apps.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [extentos/mcp-server](https://github.com/extentos/mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
Build smart-glasses apps: scaffold, validate and simulate Meta smart glasses integrations (camera capture, voice, audio) in Android and iOS apps.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "extentos - mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
