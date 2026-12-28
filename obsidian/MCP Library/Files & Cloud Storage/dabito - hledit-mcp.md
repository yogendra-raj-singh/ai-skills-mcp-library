---
type: mcp
category: Files & Cloud Storage
name: dabito/hledit-mcp
repo: dabito/hledit-mcp
official: false
source: https://github.com/dabito/hledit-mcp
tags: [mcp, files-cloud-storage]
---

# dabito/hledit-mcp

> [!info] Small context
> Hash-anchored file edits: read files with line anchors, validate anchors against current content and reject stale writes.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [dabito/hledit-mcp](https://github.com/dabito/hledit-mcp)
- **Official / reference server:** —
- **Listed under:** File Systems

## What it does
Hash-anchored file edits: read files with line anchors, validate anchors against current content and reject stale writes.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "dabito - hledit-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
