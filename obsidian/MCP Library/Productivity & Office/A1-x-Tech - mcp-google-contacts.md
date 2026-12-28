---
type: mcp
category: Productivity & Office
name: A1-x-Tech/mcp-google-contacts
repo: A1-x-Tech/mcp-google-contacts
official: false
source: https://github.com/A1-x-Tech/mcp-google-contacts
tags: [mcp, productivity-office]
---

# A1-x-Tech/mcp-google-contacts

> [!info] Small context
> Google Contacts (People API): search, create, update and delete contacts, and manage contact groups.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [A1-x-Tech/mcp-google-contacts](https://github.com/A1-x-Tech/mcp-google-contacts)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Google Contacts (People API): search, create, update and delete contacts, and manage contact groups.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "a1-x-tech - mcp-google-contacts": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
