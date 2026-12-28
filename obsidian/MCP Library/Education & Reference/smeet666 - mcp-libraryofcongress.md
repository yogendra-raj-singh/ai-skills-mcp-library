---
type: mcp
category: Education & Reference
name: smeet666/mcp-libraryofcongress
repo: smeet666/mcp-libraryofcongress
official: false
source: https://github.com/smeet666/mcp-libraryofcongress
tags: [mcp, education-reference]
---

# smeet666/mcp-libraryofcongress

> [!info] Small context
> Full-text search of the Library of Congress's digitised American newspapers, plus catalogue search by media type and curated collections.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [smeet666/mcp-libraryofcongress](https://github.com/smeet666/mcp-libraryofcongress)
- **Official / reference server:** —
- **Listed under:** Research

## What it does
Full-text search of the Library of Congress's digitised American newspapers, plus catalogue search by media type and curated collections.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "smeet666 - mcp-libraryofcongress": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
