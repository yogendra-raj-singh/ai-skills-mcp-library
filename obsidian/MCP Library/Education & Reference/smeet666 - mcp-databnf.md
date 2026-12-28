---
type: mcp
category: Education & Reference
name: smeet666/mcp-databnf
repo: smeet666/mcp-databnf
official: false
source: https://github.com/smeet666/mcp-databnf
tags: [mcp, education-reference]
---

# smeet666/mcp-databnf

> [!info] Small context
> Search the open catalogue of the Bibliothèque nationale de France for authors, their works and the editions held.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [smeet666/mcp-databnf](https://github.com/smeet666/mcp-databnf)
- **Official / reference server:** —
- **Listed under:** Research

## What it does
Search the open catalogue of the Bibliothèque nationale de France for authors, their works and the editions held.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "smeet666 - mcp-databnf": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
