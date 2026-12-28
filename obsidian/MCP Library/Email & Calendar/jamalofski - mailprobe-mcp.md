---
type: mcp
category: Email & Calendar
name: jamalofski/mailprobe-mcp
repo: jamalofski/mailprobe-mcp
official: true
source: https://github.com/jamalofski/mailprobe-mcp
tags: [mcp, email-calendar]
---

# jamalofski/mailprobe-mcp

> [!info] Small context
> Email verification in real time, without sending anything: a valid, risky, invalid or unknown status with a score, disposable, role-based and catch-all detection, and typo suggestions. Remote server or local stdio package, hosted in France.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [jamalofski/mailprobe-mcp](https://github.com/jamalofski/mailprobe-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Communication

## What it does
Email verification in real time, without sending anything: a valid, risky, invalid or unknown status with a score, disposable, role-based and catch-all detection, and typo suggestions. Remote server or local stdio package, hosted in France.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "jamalofski - mailprobe-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
