---
type: mcp
category: Databases & Storage
name: supabase-community/supabase-mcp
repo: supabase-community/supabase-mcp
official: true
source: https://github.com/supabase-community/supabase-mcp
tags: [mcp, databases-storage]
---

# supabase-community/supabase-mcp

> [!info] Small context
> Connect to your Supabase project to manage tables, fetch config and query data.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [supabase-community/supabase-mcp](https://github.com/supabase-community/supabase-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Databases

## What it does
Connect to your Supabase project to manage tables, fetch config and query data.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "supabase-community - supabase-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
