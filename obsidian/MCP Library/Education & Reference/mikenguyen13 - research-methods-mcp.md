---
type: mcp
category: Education & Reference
name: mikenguyen13/research-methods-mcp
repo: mikenguyen13/research-methods-mcp
official: false
source: https://github.com/mikenguyen13/research-methods-mcp
tags: [mcp, education-reference]
---

# mikenguyen13/research-methods-mcp

> [!info] Small context
> Research methods library: recommends causal inference and econometric designs, returns runnable R and Python code, and cites the sources.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [mikenguyen13/research-methods-mcp](https://github.com/mikenguyen13/research-methods-mcp)
- **Official / reference server:** —
- **Listed under:** Research

## What it does
Research methods library: recommends causal inference and econometric designs, returns runnable R and Python code, and cites the sources.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "mikenguyen13 - research-methods-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
