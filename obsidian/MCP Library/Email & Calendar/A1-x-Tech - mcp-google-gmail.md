---
type: mcp
category: Email & Calendar
name: A1-x-Tech/mcp-google-gmail
repo: A1-x-Tech/mcp-google-gmail
official: false
source: https://github.com/A1-x-Tech/mcp-google-gmail
tags: [mcp, email-calendar]
---

# A1-x-Tech/mcp-google-gmail

> [!info] Small context
> Gmail API: search, read and send email, and manage drafts, labels and the trash.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [A1-x-Tech/mcp-google-gmail](https://github.com/A1-x-Tech/mcp-google-gmail)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Gmail API: search, read and send email, and manage drafts, labels and the trash.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "a1-x-tech - mcp-google-gmail": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
