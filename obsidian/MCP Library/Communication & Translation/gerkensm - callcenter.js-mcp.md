---
type: mcp
category: Communication & Translation
name: gerkensm/callcenter.js-mcp
repo: gerkensm/callcenter.js-mcp
official: false
source: https://github.com/gerkensm/callcenter.js-mcp
tags: [mcp, communication-translation]
---

# gerkensm/callcenter.js-mcp

> [!info] Small context
> Make phone calls using VoIP/SIP and OpenAI's Realtime API, and observe the transcript.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [gerkensm/callcenter.js-mcp](https://github.com/gerkensm/callcenter.js-mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Make phone calls using VoIP/SIP and OpenAI's Realtime API, and observe the transcript.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "gerkensm - callcenter.js-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
