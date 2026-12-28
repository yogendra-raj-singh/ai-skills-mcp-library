---
type: mcp
category: Files & Cloud Storage
name: A1-x-Tech/mcp-google-drive
repo: A1-x-Tech/mcp-google-drive
official: false
source: https://github.com/A1-x-Tech/mcp-google-drive
tags: [mcp, files-cloud-storage]
---

# A1-x-Tech/mcp-google-drive

> [!info] Small context
> Google Drive API: search, organize, upload, download, export, share and comment on Drive files.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [A1-x-Tech/mcp-google-drive](https://github.com/A1-x-Tech/mcp-google-drive)
- **Official / reference server:** —
- **Listed under:** File Systems

## What it does
Google Drive API: search, organize, upload, download, export, share and comment on Drive files.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "a1-x-tech - mcp-google-drive": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
