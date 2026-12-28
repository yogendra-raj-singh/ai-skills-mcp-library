---
type: mcp
category: Email & Calendar
name: cseguinlz/doubletick-cli
repo: cseguinlz/doubletick-cli
official: false
source: https://github.com/cseguinlz/doubletick-cli
tags: [mcp, email-calendar]
---

# cseguinlz/doubletick-cli

> [!info] Small context
> Email read tracking via Gmail: send tracked emails and check whether they were opened, with open count, device and timing.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [cseguinlz/doubletick-cli](https://github.com/cseguinlz/doubletick-cli)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Email read tracking via Gmail: send tracked emails and check whether they were opened, with open count, device and timing.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "cseguinlz - doubletick-cli": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
