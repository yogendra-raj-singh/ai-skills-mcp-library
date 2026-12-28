---
type: mcp
category: Email & Calendar
name: yjcho9317/nworks
repo: yjcho9317/nworks
official: false
source: https://github.com/yjcho9317/nworks
tags: [mcp, email-calendar]
---

# yjcho9317/nworks

> [!info] Small context
> Manage NAVER WORKS messages, calendar, drive, mail, tasks and boards, also available as a CLI.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [yjcho9317/nworks](https://github.com/yjcho9317/nworks)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Manage NAVER WORKS messages, calendar, drive, mail, tasks and boards, also available as a CLI.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "yjcho9317 - nworks": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
