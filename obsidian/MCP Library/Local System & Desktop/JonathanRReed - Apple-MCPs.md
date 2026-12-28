---
type: mcp
category: Local System & Desktop
name: JonathanRReed/Apple-MCPs
repo: JonathanRReed/Apple-MCPs
official: false
source: https://github.com/JonathanRReed/Apple-MCPs
tags: [mcp, local-system-desktop]
---

# JonathanRReed/Apple-MCPs

> [!info] Small context
> Local macOS servers for Mail, Calendar, Reminders, Messages, Contacts, Notes, Shortcuts, Files, Maps and system tools, unified or standalone.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [JonathanRReed/Apple-MCPs](https://github.com/JonathanRReed/Apple-MCPs)
- **Official / reference server:** —
- **Listed under:** OS Automation

## What it does
Local macOS servers for Mail, Calendar, Reminders, Messages, Contacts, Notes, Shortcuts, Files, Maps and system tools, unified or standalone.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "jonathanrreed - apple-mcps": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
