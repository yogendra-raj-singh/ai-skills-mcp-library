---
type: mcp
category: Files & Cloud Storage
name: isaacphi/mcp-gdrive
repo: isaacphi/mcp-gdrive
official: false
source: https://github.com/isaacphi/mcp-gdrive
tags: [mcp, files-cloud-storage]
---

# isaacphi/mcp-gdrive

> [!info] Small context
> Read from Google Drive and edit Google Sheets.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [isaacphi/mcp-gdrive](https://github.com/isaacphi/mcp-gdrive)
- **Official / reference server:** —
- **Listed under:** File Systems

## What it does
Read from Google Drive and edit Google Sheets.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "isaacphi - mcp-gdrive": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
