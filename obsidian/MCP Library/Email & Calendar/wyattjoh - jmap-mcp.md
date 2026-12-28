---
type: mcp
category: Email & Calendar
name: wyattjoh/jmap-mcp
repo: wyattjoh/jmap-mcp
official: false
source: https://github.com/wyattjoh/jmap-mcp
tags: [mcp, email-calendar]
---

# wyattjoh/jmap-mcp

> [!info] Small context
> Interact with JMAP (JSON Meta Application Protocol) email servers.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [wyattjoh/jmap-mcp](https://github.com/wyattjoh/jmap-mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Interact with JMAP (JSON Meta Application Protocol) email servers.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "wyattjoh - jmap-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
