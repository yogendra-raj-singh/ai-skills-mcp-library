---
type: mcp
category: Education & Reference
name: rnwkr7rscy-lang/fittin-mcp
repo: rnwkr7rscy-lang/fittin-mcp
official: false
source: https://github.com/rnwkr7rscy-lang/fittin-mcp
tags: [mcp, education-reference]
---

# rnwkr7rscy-lang/fittin-mcp

> [!info] Small context
> Patent prior art search and startup IP analysis: clone risk scores, defensibility maps, patentable features and competitor patent landscapes.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [rnwkr7rscy-lang/fittin-mcp](https://github.com/rnwkr7rscy-lang/fittin-mcp)
- **Official / reference server:** —
- **Listed under:** Research

## What it does
Patent prior art search and startup IP analysis: clone risk scores, defensibility maps, patentable features and competitor patent landscapes.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "rnwkr7rscy-lang - fittin-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
