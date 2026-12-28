---
type: mcp
category: Email & Calendar
name: Leximo-AI/leximo-ai-call-assistant-mcp-server
repo: Leximo-AI/leximo-ai-call-assistant-mcp-server
official: false
source: https://github.com/Leximo-AI/leximo-ai-call-assistant-mcp-server
tags: [mcp, email-calendar]
---

# Leximo-AI/leximo-ai-call-assistant-mcp-server

> [!info] Small context
> Have an AI make phone calls on your behalf: book reservations, schedule appointments and view call transcripts.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [Leximo-AI/leximo-ai-call-assistant-mcp-server](https://github.com/Leximo-AI/leximo-ai-call-assistant-mcp-server)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Have an AI make phone calls on your behalf: book reservations, schedule appointments and view call transcripts.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "leximo-ai - leximo-ai-call-assistant-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
