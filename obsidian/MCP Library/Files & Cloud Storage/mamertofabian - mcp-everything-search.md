---
type: mcp
category: Files & Cloud Storage
name: mamertofabian/mcp-everything-search
repo: mamertofabian/mcp-everything-search
official: false
source: https://github.com/mamertofabian/mcp-everything-search
tags: [mcp, files-cloud-storage]
---

# mamertofabian/mcp-everything-search

> [!info] Small context
> Windows file search using the Everything SDK.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [mamertofabian/mcp-everything-search](https://github.com/mamertofabian/mcp-everything-search)
- **Official / reference server:** —
- **Listed under:** File Systems

## What it does
Windows file search using the Everything SDK.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "mamertofabian - mcp-everything-search": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
