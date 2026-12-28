---
type: mcp
category: Databases & Storage
name: nhost/nhost
repo: nhost/nhost
official: true
source: https://github.com/nhost/nhost/tree/main/cli
tags: [mcp, databases-storage]
---

# nhost/nhost

> [!info] Small context
> Official Nhost MCP server, bundled with the Nhost CLI. Lets AI coding assistants read your GraphQL schema, run the queries and mutations you allow, manage permissions and migrations, update Nhost Cloud project config, and search the docs.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [nhost/nhost](https://github.com/nhost/nhost/tree/main/cli)
- **Official / reference server:** ✅ yes
- **Listed under:** Databases

## What it does
Official Nhost MCP server, bundled with the Nhost CLI. Lets AI coding assistants read your GraphQL schema, run the queries and mutations you allow, manage permissions and migrations, update Nhost Cloud project config, and search the docs.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "nhost - nhost": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
