---
type: mcp
category: Email & Calendar
name: YS-projectcalc/agent-cold-email
repo: YS-projectcalc/agent-cold-email
official: true
source: https://github.com/YS-projectcalc/agent-cold-email
tags: [mcp, email-calendar]
---

# YS-projectcalc/agent-cold-email

> [!info] Small context
> Coldrig cold-email infrastructure run by your agent: buy domains, provision mailboxes, warm up, run sequences and handle replies.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [YS-projectcalc/agent-cold-email](https://github.com/YS-projectcalc/agent-cold-email)
- **Official / reference server:** ✅ yes
- **Listed under:** Communication

## What it does
Coldrig cold-email infrastructure run by your agent: buy domains, provision mailboxes, warm up, run sequences and handle replies.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ys-projectcalc - agent-cold-email": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
