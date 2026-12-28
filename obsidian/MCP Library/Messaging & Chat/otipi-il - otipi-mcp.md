---
type: mcp
category: Messaging & Chat
name: otipi-il/otipi-mcp
repo: otipi-il/otipi-mcp
official: true
source: https://github.com/otipi-il/otipi-mcp
tags: [mcp, messaging-chat]
---

# otipi-il/otipi-mcp

> [!info] Small context
> Send and verify SMS, email and OTP login codes for Israeli apps (+972) via Otipi: free test mode with real delivery to your own phone, Next.js and Supabase snippets. Also hosted at https://otipi.co.il/mcp.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [otipi-il/otipi-mcp](https://github.com/otipi-il/otipi-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Communication

## What it does
Send and verify SMS, email and OTP login codes for Israeli apps (+972) via Otipi: free test mode with real delivery to your own phone, Next.js and Supabase snippets. Also hosted at https://otipi.co.il/mcp.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "otipi-il - otipi-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
