---
type: mcp
category: Email & Calendar
name: andrewchmr/mxprobe
repo: andrewchmr/mxprobe
official: false
source: https://github.com/andrewchmr/mxprobe
tags: [mcp, email-calendar]
---

# andrewchmr/mxprobe

> [!info] Small context
> Email verification for AI agents: returns send, hold or kill for an address with a reason, using local DNS checks or a hosted SMTP probe.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [andrewchmr/mxprobe](https://github.com/andrewchmr/mxprobe)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Email verification for AI agents: returns send, hold or kill for an address with a reason, using local DNS checks or a hosted SMTP probe.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "andrewchmr - mxprobe": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
