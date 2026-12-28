---
type: mcp
category: Communication & Translation
name: InditexTech/mcp-server-simulator-ios-idb
repo: InditexTech/mcp-server-simulator-ios-idb
official: false
source: https://github.com/InditexTech/mcp-server-simulator-ios-idb
tags: [mcp, communication-translation]
---

# InditexTech/mcp-server-simulator-ios-idb

> [!info] Small context
> Interact with iOS simulators (iPhone, iPad and more) through natural language commands.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [InditexTech/mcp-server-simulator-ios-idb](https://github.com/InditexTech/mcp-server-simulator-ios-idb)
- **Official / reference server:** —
- **Listed under:** Developer Tools

## What it does
Interact with iOS simulators (iPhone, iPad and more) through natural language commands.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "inditextech - mcp-server-simulator-ios-idb": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
