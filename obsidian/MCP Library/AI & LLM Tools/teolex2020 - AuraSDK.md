---
type: mcp
category: AI & LLM Tools
name: teolex2020/AuraSDK
repo: teolex2020/AuraSDK
official: false
source: https://github.com/teolex2020/AuraSDK
tags: [mcp, ai-llm-tools]
---

# teolex2020/AuraSDK

> [!info] Small context
> Persistent, encrypted cognitive memory that works offline.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [teolex2020/AuraSDK](https://github.com/teolex2020/AuraSDK)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Persistent, encrypted cognitive memory that works offline.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "teolex2020 - aurasdk": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
