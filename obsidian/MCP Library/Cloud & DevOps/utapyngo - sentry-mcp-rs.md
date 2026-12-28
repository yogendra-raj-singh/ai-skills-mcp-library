---
type: mcp
category: Cloud & DevOps
name: utapyngo/sentry-mcp-rs
repo: utapyngo/sentry-mcp-rs
official: false
source: https://github.com/utapyngo/sentry-mcp-rs
tags: [mcp, cloud-devops]
---

# utapyngo/sentry-mcp-rs

> [!info] Small context
> Minimal Sentry integration.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [utapyngo/sentry-mcp-rs](https://github.com/utapyngo/sentry-mcp-rs)
- **Official / reference server:** —
- **Listed under:** Monitoring

## What it does
Minimal Sentry integration.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "utapyngo - sentry-mcp-rs": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
