---
type: mcp
category: Email & Calendar
name: zerodrop-dev/zerodrop-mcp
repo: zerodrop-dev/zerodrop-mcp
official: false
source: https://github.com/zerodrop-dev/zerodrop-mcp
tags: [mcp, email-calendar]
---

# zerodrop-dev/zerodrop-mcp

> [!info] Small context
> Disposable email inboxes for AI agents with automatic OTP and magic-link extraction, for testing signups and auth flows.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [zerodrop-dev/zerodrop-mcp](https://github.com/zerodrop-dev/zerodrop-mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Disposable email inboxes for AI agents with automatic OTP and magic-link extraction, for testing signups and auth flows.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "zerodrop-dev - zerodrop-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
