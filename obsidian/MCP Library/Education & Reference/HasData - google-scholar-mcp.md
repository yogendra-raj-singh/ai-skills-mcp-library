---
type: mcp
category: Education & Reference
name: HasData/google-scholar-mcp
repo: HasData/google-scholar-mcp
official: false
source: https://github.com/HasData/google-scholar-mcp
tags: [mcp, education-reference]
---

# HasData/google-scholar-mcp

> [!info] Small context
> Google Scholar search as JSON with author and year filters, cited-by and all-versions lookups, and formatted citations with BibTeX export.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [HasData/google-scholar-mcp](https://github.com/HasData/google-scholar-mcp)
- **Official / reference server:** —
- **Listed under:** Research

## What it does
Google Scholar search as JSON with author and year filters, cited-by and all-versions lookups, and formatted citations with BibTeX export.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "hasdata - google-scholar-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
