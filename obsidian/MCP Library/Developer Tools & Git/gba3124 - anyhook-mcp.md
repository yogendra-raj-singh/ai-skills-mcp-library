---
type: mcp
category: Developer Tools & Git
name: gba3124/anyhook-mcp
repo: gba3124/anyhook-mcp
official: true
source: https://github.com/gba3124/anyhook-mcp
tags: [mcp, developer-tools-git]
---

# gba3124/anyhook-mcp

> [!info] Small context
> Create live webhook endpoints and read back the deliveries they receive; endpoints keep working after the session ends.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [gba3124/anyhook-mcp](https://github.com/gba3124/anyhook-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
Create live webhook endpoints and read back the deliveries they receive; endpoints keep working after the session ends.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "gba3124 - anyhook-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
