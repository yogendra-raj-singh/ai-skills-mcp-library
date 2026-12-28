---
type: mcp
category: Smart Home & IoT
name: alexanderzuev/supabase-mcp-server
repo: alexander-zuev/supabase-mcp-server
official: false
source: https://github.com/alexander-zuev/supabase-mcp-server
tags: [mcp, smart-home-iot]
---

# alexanderzuev/supabase-mcp-server

> [!info] Small context
> Execute SQL queries and explore Supabase databases.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [alexanderzuev/supabase-mcp-server](https://github.com/alexander-zuev/supabase-mcp-server)
- **Official / reference server:** —
- **Listed under:** Databases

## What it does
Execute SQL queries and explore Supabase databases.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "alexanderzuev - supabase-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
