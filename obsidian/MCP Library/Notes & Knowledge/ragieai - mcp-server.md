---
type: mcp
category: Notes & Knowledge
name: ragieai/mcp-server
repo: ragieai/ragie-mcp-server
official: false
source: https://github.com/ragieai/ragie-mcp-server
tags: [mcp, notes-knowledge]
---

# ragieai/mcp-server

> [!info] Small context
> Retrieve context from your Ragie knowledge base, connected to sources like Google Drive, Notion and Jira.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [ragieai/mcp-server](https://github.com/ragieai/ragie-mcp-server)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Retrieve context from your Ragie knowledge base, connected to sources like Google Drive, Notion and Jira.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ragieai - mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
