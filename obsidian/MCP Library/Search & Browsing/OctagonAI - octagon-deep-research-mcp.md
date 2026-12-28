---
type: mcp
category: Search & Browsing
name: OctagonAI/octagon-deep-research-mcp
repo: OctagonAI/octagon-deep-research-mcp
official: true
source: https://github.com/OctagonAI/octagon-deep-research-mcp
tags: [mcp, search-browsing]
---

# OctagonAI/octagon-deep-research-mcp

> [!info] Small context
> Deep research agent from Octagon.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [OctagonAI/octagon-deep-research-mcp](https://github.com/OctagonAI/octagon-deep-research-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
Deep research agent from Octagon.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "octagonai - octagon-deep-research-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
