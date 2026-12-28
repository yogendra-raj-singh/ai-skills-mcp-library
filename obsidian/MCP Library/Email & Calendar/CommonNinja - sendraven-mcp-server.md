---
type: mcp
category: Email & Calendar
name: CommonNinja/sendraven-mcp-server
repo: CommonNinja/sendraven-mcp-server
official: true
source: https://github.com/CommonNinja/sendraven-mcp-server
tags: [mcp, email-calendar]
---

# CommonNinja/sendraven-mcp-server

> [!info] Small context
> Email for AI agents: send email, read replies as threads, and reply in context, with per-key send limits and approvals. Remote at `https://mcp.sendraven.ai/mcp` (OAuth) or `npx -y @sendraven/mcp` with `SENDRAVEN_API_KEY`. Requires a SendRaven account.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [CommonNinja/sendraven-mcp-server](https://github.com/CommonNinja/sendraven-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Communication

## What it does
Email for AI agents: send email, read replies as threads, and reply in context, with per-key send limits and approvals. Remote at `https://mcp.sendraven.ai/mcp` (OAuth) or `npx -y @sendraven/mcp` with `SENDRAVEN_API_KEY`. Requires a SendRaven account.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "commonninja - sendraven-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
