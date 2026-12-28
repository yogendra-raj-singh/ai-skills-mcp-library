---
type: mcp
category: Cloud & DevOps
name: awslabs/mcp
repo: awslabs/mcp
official: true
source: https://github.com/awslabs/mcp
tags: [mcp, cloud-devops]
---

# awslabs/mcp

> [!info] Small context
> Suite of servers for integrating with AWS services and resources.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [awslabs/mcp](https://github.com/awslabs/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Cloud Platforms

## What it does
Suite of servers for integrating with AWS services and resources.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "awslabs - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
