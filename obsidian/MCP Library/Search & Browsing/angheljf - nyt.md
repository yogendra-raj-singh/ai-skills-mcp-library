---
type: mcp
category: Search & Browsing
name: angheljf/nyt
repo: angheljf/nyt
official: false
source: https://github.com/angheljf/nyt
tags: [mcp, search-browsing]
---

# angheljf/nyt

> [!info] Small context
> Search articles using the NYTimes API.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [angheljf/nyt](https://github.com/angheljf/nyt)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Search articles using the NYTimes API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "angheljf - nyt": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
