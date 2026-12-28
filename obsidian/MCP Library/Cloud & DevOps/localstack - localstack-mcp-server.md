---
type: mcp
category: Cloud & DevOps
name: localstack/localstack-mcp-server
repo: localstack/localstack-mcp-server
official: true
source: https://github.com/localstack/localstack-mcp-server
tags: [mcp, cloud-devops]
---

# localstack/localstack-mcp-server

> [!info] Small context
> Manage LocalStack local AWS environments: lifecycle operations, infrastructure deployments, log analysis, fault injection and state management.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [localstack/localstack-mcp-server](https://github.com/localstack/localstack-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Cloud Platforms

## What it does
Manage LocalStack local AWS environments: lifecycle operations, infrastructure deployments, log analysis, fault injection and state management.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "localstack - localstack-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
