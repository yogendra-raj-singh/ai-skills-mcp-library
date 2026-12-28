---
type: mcp
category: Education & Reference
name: JuhongPark/mcp-server-pronunciation
repo: JuhongPark/mcp-server-pronunciation
official: false
source: https://github.com/JuhongPark/mcp-server-pronunciation
tags: [mcp, education-reference]
---

# JuhongPark/mcp-server-pronunciation

> [!info] Small context
> Local English voice coach with pronunciation, grammar, fluency and phoneme-level feedback, practice drills and learner-profile hints.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [JuhongPark/mcp-server-pronunciation](https://github.com/JuhongPark/mcp-server-pronunciation)
- **Official / reference server:** —
- **Listed under:** Education

## What it does
Local English voice coach with pronunciation, grammar, fluency and phoneme-level feedback, practice drills and learner-profile hints.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "juhongpark - mcp-server-pronunciation": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
