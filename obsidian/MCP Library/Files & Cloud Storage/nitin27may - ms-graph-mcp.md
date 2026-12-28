---
type: mcp
category: Files & Cloud Storage
name: nitin27may/ms-graph-mcp
repo: nitin27may/ms-graph-mcp
official: false
source: https://github.com/nitin27may/ms-graph-mcp
tags: [mcp, files-cloud-storage]
---

# nitin27may/ms-graph-mcp

> [!info] Small context
> Microsoft Graph access to Outlook mail and calendar, Teams, OneDrive, SharePoint, OneNote, Planner and Entra ID.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [nitin27may/ms-graph-mcp](https://github.com/nitin27may/ms-graph-mcp)
- **Official / reference server:** —
- **Listed under:** Cloud Platforms

## What it does
Microsoft Graph access to Outlook mail and calendar, Teams, OneDrive, SharePoint, OneNote, Planner and Entra ID.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "nitin27may - ms-graph-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
