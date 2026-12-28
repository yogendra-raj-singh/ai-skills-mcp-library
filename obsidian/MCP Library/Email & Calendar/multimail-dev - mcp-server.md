---
type: mcp
category: Email & Calendar
name: multimail-dev/mcp-server
repo: multimail-dev/mcp-server
official: false
source: https://github.com/multimail-dev/mcp-server
tags: [mcp, email-calendar]
---

# multimail-dev/mcp-server

> [!info] Small context
> Email for AI agents: send and receive as Markdown with configurable human oversight (monitor, gate or fully autonomous).

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [multimail-dev/mcp-server](https://github.com/multimail-dev/mcp-server)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Email for AI agents: send and receive as Markdown with configurable human oversight (monitor, gate or fully autonomous).

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "multimail-dev - mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
