---
type: mcp
category: Email & Calendar
name: softeria/ms-365-mcp-server
repo: softeria/ms-365-mcp-server
official: false
source: https://github.com/softeria/ms-365-mcp-server
tags: [mcp, email-calendar]
---

# softeria/ms-365-mcp-server

> [!info] Small context
> Connect to Microsoft Office and the Microsoft 365 suite via the Graph API, including Outlook mail, files, Excel and calendar.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [softeria/ms-365-mcp-server](https://github.com/softeria/ms-365-mcp-server)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Connect to Microsoft Office and the Microsoft 365 suite via the Graph API, including Outlook mail, files, Excel and calendar.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "softeria - ms-365-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
