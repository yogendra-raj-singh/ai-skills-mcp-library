---
type: mcp
category: Communication & Translation
name: dialgoodian/clawdcall-mcp
repo: dialgoodian/clawdcall-mcp
official: true
source: https://github.com/dialgoodian/clawdcall-mcp
tags: [mcp, communication-translation]
---

# dialgoodian/clawdcall-mcp

> [!info] Small context
> Place consent-based outbound phone calls and retrieve transcripts, summaries and outcomes.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [dialgoodian/clawdcall-mcp](https://github.com/dialgoodian/clawdcall-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Communication

## What it does
Place consent-based outbound phone calls and retrieve transcripts, summaries and outcomes.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "dialgoodian - clawdcall-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
