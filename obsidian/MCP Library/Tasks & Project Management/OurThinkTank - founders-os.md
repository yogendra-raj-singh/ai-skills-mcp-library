---
type: mcp
category: Tasks & Project Management
name: OurThinkTank/founders-os
repo: OurThinkTank/founders-os
official: false
source: https://github.com/OurThinkTank/founders-os
tags: [mcp, tasks-project-management]
---

# OurThinkTank/founders-os

> [!info] Small context
> Self-hosted business context: CRM, checkpoints, automation triggers, financial ledger, tasks, playbooks, news feeds, projects and semantic memory.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [OurThinkTank/founders-os](https://github.com/OurThinkTank/founders-os)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Self-hosted business context: CRM, checkpoints, automation triggers, financial ledger, tasks, playbooks, news feeds, projects and semantic memory.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ourthinktank - founders-os": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
