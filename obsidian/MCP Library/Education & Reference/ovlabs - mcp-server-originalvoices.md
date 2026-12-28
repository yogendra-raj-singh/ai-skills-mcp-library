---
type: mcp
category: Education & Reference
name: ovlabs/mcp-server-originalvoices
repo: ovlabs/mcp-server-originalvoices
official: false
source: https://github.com/ovlabs/mcp-server-originalvoices
tags: [mcp, education-reference]
---

# ovlabs/mcp-server-originalvoices

> [!info] Small context
> Query Original Voices digital twins, each representing a real person, to understand what users think and why.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [ovlabs/mcp-server-originalvoices](https://github.com/ovlabs/mcp-server-originalvoices)
- **Official / reference server:** —
- **Listed under:** Research

## What it does
Query Original Voices digital twins, each representing a real person, to understand what users think and why.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ovlabs - mcp-server-originalvoices": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
