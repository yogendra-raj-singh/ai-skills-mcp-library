---
type: mcp
category: Developer Tools & Git
name: ARADIA-systems/aradia-mcp-server
repo: ARADIA-systems/aradia-mcp-server
official: true
source: https://github.com/ARADIA-systems/aradia-mcp-server
tags: [mcp, developer-tools-git]
---

# ARADIA-systems/aradia-mcp-server

> [!info] Small context
> On-premise private AI systems from ARADIA on NVIDIA DGX hardware: hardware sizing, ROI modeling, partner onboarding, procurement and order tracking.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [ARADIA-systems/aradia-mcp-server](https://github.com/ARADIA-systems/aradia-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
On-premise private AI systems from ARADIA on NVIDIA DGX hardware: hardware sizing, ROI modeling, partner onboarding, procurement and order tracking.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "aradia-systems - aradia-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
