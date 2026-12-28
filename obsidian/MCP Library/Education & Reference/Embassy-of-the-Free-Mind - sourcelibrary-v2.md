---
type: mcp
category: Education & Reference
name: Embassy-of-the-Free-Mind/sourcelibrary-v2
repo: Embassy-of-the-Free-Mind/sourcelibrary-v2
official: false
source: https://github.com/Embassy-of-the-Free-Mind/sourcelibrary-v2/tree/main/mcp-server
tags: [mcp, education-reference]
---

# Embassy-of-the-Free-Mind/sourcelibrary-v2

> [!info] Small context
> Search and cite rare historical texts (alchemy, Hermeticism, Renaissance philosophy) from Source Library with DOI-backed citations.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [Embassy-of-the-Free-Mind/sourcelibrary-v2](https://github.com/Embassy-of-the-Free-Mind/sourcelibrary-v2/tree/main/mcp-server)
- **Official / reference server:** —
- **Listed under:** Research

## What it does
Search and cite rare historical texts (alchemy, Hermeticism, Renaissance philosophy) from Source Library with DOI-backed citations.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "embassy-of-the-free-mind - sourcelibrary-v2": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
