---
type: mcp
category: Cloud & DevOps
name: openpouch/openpouch
repo: openpouch/openpouch
official: true
source: https://github.com/openpouch/openpouch
tags: [mcp, cloud-devops]
---

# openpouch/openpouch

> [!info] Small context
> App hosting for agents: deploy to a live URL, verify, view logs, inspect, roll back and delete, with human approval for production.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [openpouch/openpouch](https://github.com/openpouch/openpouch)
- **Official / reference server:** ✅ yes
- **Listed under:** Cloud Platforms

## What it does
App hosting for agents: deploy to a live URL, verify, view logs, inspect, roll back and delete, with human approval for production.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "openpouch - openpouch": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
