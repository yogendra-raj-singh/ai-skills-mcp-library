---
type: mcp
category: Files & Cloud Storage
name: exoticknight/mcp-file-merger
repo: exoticknight/mcp-file-merger
official: false
source: https://github.com/exoticknight/mcp-file-merger
tags: [mcp, files-cloud-storage]
---

# exoticknight/mcp-file-merger

> [!info] Small context
> Merge files to work within AI chat length limits.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [exoticknight/mcp-file-merger](https://github.com/exoticknight/mcp-file-merger)
- **Official / reference server:** —
- **Listed under:** File Systems

## What it does
Merge files to work within AI chat length limits.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "exoticknight - mcp-file-merger": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
