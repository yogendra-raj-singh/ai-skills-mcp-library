---
type: mcp
category: Communication & Translation
name: panther-labs/mcp-panther
repo: panther-labs/mcp-panther
official: true
source: https://github.com/panther-labs/mcp-panther
tags: [mcp, communication-translation]
---

# panther-labs/mcp-panther

> [!info] Small context
> Use Panther's SIEM platform in natural language to write detections, query logs and manage alerts.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [panther-labs/mcp-panther](https://github.com/panther-labs/mcp-panther)
- **Official / reference server:** ✅ yes
- **Listed under:** Security

## What it does
Use Panther's SIEM platform in natural language to write detections, query logs and manage alerts.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "panther-labs - mcp-panther": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
