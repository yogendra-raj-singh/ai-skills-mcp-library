---
type: mcp
category: Education & Reference
name: HasData/google-trends-mcp
repo: HasData/google-trends-mcp
official: false
source: https://github.com/HasData/google-trends-mcp
tags: [mcp, education-reference]
---

# HasData/google-trends-mcp

> [!info] Small context
> Google Trends data as JSON: interest over time and by region, plus rising and top related queries and topics for any keyword.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [HasData/google-trends-mcp](https://github.com/HasData/google-trends-mcp)
- **Official / reference server:** —
- **Listed under:** Research

## What it does
Google Trends data as JSON: interest over time and by region, plus rising and top related queries and topics for any keyword.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "hasdata - google-trends-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
