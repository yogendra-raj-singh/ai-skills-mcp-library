---
type: mcp
category: Developer Tools & Git
name: Rootly-AI-Labs/Rootly-MCP-server
repo: Rootly-AI-Labs/Rootly-MCP-server
official: true
source: https://github.com/Rootly-AI-Labs/Rootly-MCP-server
tags: [mcp, developer-tools-git]
---

# Rootly-AI-Labs/Rootly-MCP-server

> [!info] Small context
> Access Rootly, the incident management platform.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [Rootly-AI-Labs/Rootly-MCP-server](https://github.com/Rootly-AI-Labs/Rootly-MCP-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
Access Rootly, the incident management platform.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "rootly-ai-labs - rootly-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
