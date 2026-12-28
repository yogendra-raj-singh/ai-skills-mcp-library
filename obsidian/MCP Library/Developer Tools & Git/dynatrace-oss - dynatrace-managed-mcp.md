---
type: mcp
category: Developer Tools & Git
name: dynatrace-oss/dynatrace-managed-mcp
repo: dynatrace-oss/dynatrace-managed-mcp
official: true
source: https://github.com/dynatrace-oss/dynatrace-managed-mcp
tags: [mcp, developer-tools-git]
---

# dynatrace-oss/dynatrace-managed-mcp

> [!info] Small context
> Query problems, logs, events, SLOs, security insights and performance metrics from self-hosted Dynatrace Managed environments.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [dynatrace-oss/dynatrace-managed-mcp](https://github.com/dynatrace-oss/dynatrace-managed-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
Query problems, logs, events, SLOs, security insights and performance metrics from self-hosted Dynatrace Managed environments.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "dynatrace-oss - dynatrace-managed-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
