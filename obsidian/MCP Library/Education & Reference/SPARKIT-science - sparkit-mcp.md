---
type: mcp
category: Education & Reference
name: SPARKIT-science/sparkit-mcp
repo: SPARKIT-science/sparkit-mcp
official: false
source: https://github.com/SPARKIT-science/sparkit-mcp
tags: [mcp, education-reference]
---

# SPARKIT-science/sparkit-mcp

> [!info] Small context
> Ask SPARKIT, a scientific research agent, questions and get cited Markdown reports based on literature search and paper reading.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [SPARKIT-science/sparkit-mcp](https://github.com/SPARKIT-science/sparkit-mcp)
- **Official / reference server:** —
- **Listed under:** Research

## What it does
Ask SPARKIT, a scientific research agent, questions and get cited Markdown reports based on literature search and paper reading.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "sparkit-science - sparkit-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
