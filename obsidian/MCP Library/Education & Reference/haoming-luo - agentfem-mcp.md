---
type: mcp
category: Education & Reference
name: haoming-luo/agentfem-mcp
repo: haoming-luo/agentfem-mcp
official: false
source: https://github.com/haoming-luo/agentfem-mcp
tags: [mcp, education-reference]
---

# haoming-luo/agentfem-mcp

> [!info] Small context
> Create, validate, run, inspect and verify AgentFEM finite-element simulations.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [haoming-luo/agentfem-mcp](https://github.com/haoming-luo/agentfem-mcp)
- **Official / reference server:** —
- **Listed under:** Research

## What it does
Create, validate, run, inspect and verify AgentFEM finite-element simulations.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "haoming-luo - agentfem-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
