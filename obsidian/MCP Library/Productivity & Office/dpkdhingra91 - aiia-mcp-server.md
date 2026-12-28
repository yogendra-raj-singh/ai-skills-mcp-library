---
type: mcp
category: Productivity & Office
name: dpkdhingra91/aiia-mcp-server
repo: dpkdhingra91/aiia-mcp-server
official: true
source: https://github.com/dpkdhingra91/aiia-mcp-server
tags: [mcp, productivity-office]
---

# dpkdhingra91/aiia-mcp-server

> [!info] Small context
> AI Interview Agents: create roles, screen CVs, schedule voice interviews and read scored reports, in English, Hindi and other Indian languages.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [dpkdhingra91/aiia-mcp-server](https://github.com/dpkdhingra91/aiia-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Workplace & Productivity

## What it does
AI Interview Agents: create roles, screen CVs, schedule voice interviews and read scored reports, in English, Hindi and other Indian languages.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "dpkdhingra91 - aiia-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
