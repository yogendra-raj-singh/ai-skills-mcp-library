---
type: mcp
category: Cloud & DevOps
name: agentmetal/mcp
repo: agentmetal/mcp
official: true
source: https://github.com/agentmetal/mcp
tags: [mcp, cloud-devops]
---

# agentmetal/mcp

> [!info] Small context
> Provision, SSH into, run commands on and manage Linux VPSes, paying with USDC over x402 or by card.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [agentmetal/mcp](https://github.com/agentmetal/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Cloud Platforms

## What it does
Provision, SSH into, run commands on and manage Linux VPSes, paying with USDC over x402 or by card.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "agentmetal - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
