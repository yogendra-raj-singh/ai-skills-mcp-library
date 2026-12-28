---
type: mcp
category: Smart Home & IoT
name: alexar76/aimarket-mcp
repo: alexar76/aimarket-mcp
official: true
source: https://github.com/alexar76/aimarket-mcp
tags: [mcp, smart-home-iot]
---

# alexar76/aimarket-mcp

> [!info] Small context
> SSRF-hardened web gateway with web fetch, web search and Metis verification, sharing an audited security core with Metis and ARGUS.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [alexar76/aimarket-mcp](https://github.com/alexar76/aimarket-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Security

## What it does
SSRF-hardened web gateway with web fetch, web search and Metis verification, sharing an audited security core with Metis and ARGUS.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "alexar76 - aimarket-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
