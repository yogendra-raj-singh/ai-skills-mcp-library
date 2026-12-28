---
type: mcp
category: Developer Tools & Git
name: Webvizio/mcp
repo: Webvizio/mcp
official: true
source: https://github.com/Webvizio/mcp
tags: [mcp, developer-tools-git]
---

# Webvizio/mcp

> [!info] Small context
> Converts website and web app feedback and bug reports into context-enriched developer tasks for coding agents via Webvizio.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [Webvizio/mcp](https://github.com/Webvizio/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
Converts website and web app feedback and bug reports into context-enriched developer tasks for coding agents via Webvizio.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "webvizio - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
