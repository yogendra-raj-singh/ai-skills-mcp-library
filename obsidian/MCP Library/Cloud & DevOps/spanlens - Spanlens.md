---
type: mcp
category: Cloud & DevOps
name: spanlens/Spanlens
repo: spanlens/Spanlens
official: true
source: https://github.com/spanlens/Spanlens/tree/main/packages/mcp-server
tags: [mcp, cloud-devops]
---

# spanlens/Spanlens

> [!info] Small context
> Read-only access to Spanlens LLM observability: request logs, costs, agent traces, anomalies, model savings and per-user analytics.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [spanlens/Spanlens](https://github.com/spanlens/Spanlens/tree/main/packages/mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Monitoring

## What it does
Read-only access to Spanlens LLM observability: request logs, costs, agent traces, anomalies, model savings and per-user analytics.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "spanlens - spanlens": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
