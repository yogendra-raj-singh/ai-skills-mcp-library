---
type: mcp
category: Email & Calendar
name: getpoststack/mcp
repo: getpoststack/mcp
official: false
source: https://github.com/getpoststack/mcp
tags: [mcp, email-calendar]
---

# getpoststack/mcp

> [!info] Small context
> EU-hosted email API: send transactional and marketing email, manage contacts and segments, run broadcasts, render templates and read analytics.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [getpoststack/mcp](https://github.com/getpoststack/mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
EU-hosted email API: send transactional and marketing email, manage contacts and segments, run broadcasts, render templates and read analytics.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "getpoststack - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
