---
type: mcp
category: Developer Tools & Git
name: Comet-ML/Opik-MCP
repo: comet-ml/opik-mcp
official: true
source: https://github.com/comet-ml/opik-mcp
tags: [mcp, developer-tools-git]
---

# Comet-ML/Opik-MCP

> [!info] Small context
> Use natural language to explore LLM observability, traces, and monitoring data captured by Opik.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [Comet-ML/Opik-MCP](https://github.com/comet-ml/opik-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
Use natural language to explore LLM observability, traces, and monitoring data captured by Opik.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "comet-ml - opik-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
