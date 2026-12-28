---
type: mcp
category: Files & Cloud Storage
name: plopino/plopino-mcp
repo: plopino/plopino-mcp
official: false
source: https://github.com/plopino/plopino-mcp
tags: [mcp, files-cloud-storage]
---

# plopino/plopino-mcp

> [!info] Small context
> Publish HTML written in chat or local files and folders to a public URL, preserving folder structure.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [plopino/plopino-mcp](https://github.com/plopino/plopino-mcp)
- **Official / reference server:** —
- **Listed under:** Cloud Platforms

## What it does
Publish HTML written in chat or local files and folders to a public URL, preserving folder structure.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "plopino - plopino-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
