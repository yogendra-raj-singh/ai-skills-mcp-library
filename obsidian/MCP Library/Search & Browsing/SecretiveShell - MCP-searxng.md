---
type: mcp
category: Search & Browsing
name: SecretiveShell/MCP-searxng
repo: SecretiveShell/MCP-searxng
official: false
source: https://github.com/SecretiveShell/MCP-searxng
tags: [mcp, search-browsing]
---

# SecretiveShell/MCP-searxng

> [!info] Small context
> Connect to SearXNG instances.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [SecretiveShell/MCP-searxng](https://github.com/SecretiveShell/MCP-searxng)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Connect to SearXNG instances.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "secretiveshell - mcp-searxng": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
