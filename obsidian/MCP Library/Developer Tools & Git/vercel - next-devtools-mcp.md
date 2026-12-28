---
type: mcp
category: Developer Tools & Git
name: vercel/next-devtools-mcp
repo: vercel/next-devtools-mcp
official: true
source: https://github.com/vercel/next-devtools-mcp
tags: [mcp, developer-tools-git]
---

# vercel/next-devtools-mcp

> [!info] Small context
> Next.js runtime diagnostics, route inspection, dev server logs, docs search and upgrade guides for coding agents.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [vercel/next-devtools-mcp](https://github.com/vercel/next-devtools-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
Next.js runtime diagnostics, route inspection, dev server logs, docs search and upgrade guides for coding agents.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "vercel - next-devtools-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
