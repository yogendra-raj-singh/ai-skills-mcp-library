---
type: mcp
category: Email & Calendar
name: EthanQC/feishu-user-plugin
repo: EthanQC/feishu-user-plugin
official: false
source: https://github.com/EthanQC/feishu-user-plugin
tags: [mcp, email-calendar]
---

# EthanQC/feishu-user-plugin

> [!info] Small context
> Feishu/Lark integration: send messages as the actual user rather than a bot, plus docs, Bitable, wiki, Drive, calendar, tasks and OKRs.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [EthanQC/feishu-user-plugin](https://github.com/EthanQC/feishu-user-plugin)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Feishu/Lark integration: send messages as the actual user rather than a bot, plus docs, Bitable, wiki, Drive, calendar, tasks and OKRs.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ethanqc - feishu-user-plugin": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
