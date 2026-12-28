---
type: mcp
category: Education & Reference
name: tushariitr-19/immigration-mcp
repo: tushariitr-19/immigration-mcp
official: false
source: https://github.com/tushariitr-19/immigration-mcp
tags: [mcp, education-reference]
---

# tushariitr-19/immigration-mcp

> [!info] Small context
> US immigration guidance: live Visa Bulletin, priority date checks and explanations of immigration terms.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [tushariitr-19/immigration-mcp](https://github.com/tushariitr-19/immigration-mcp)
- **Official / reference server:** —
- **Listed under:** Research

## What it does
US immigration guidance: live Visa Bulletin, priority date checks and explanations of immigration terms.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "tushariitr-19 - immigration-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
