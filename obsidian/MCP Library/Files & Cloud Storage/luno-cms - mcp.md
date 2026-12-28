---
type: mcp
category: Files & Cloud Storage
name: luno-cms/mcp
repo: luno-cms/mcp
official: true
source: https://github.com/luno-cms/mcp
tags: [mcp, files-cloud-storage]
---

# luno-cms/mcp

> [!info] Small context
> LUNO hosted backend platform: CMS, forms, auth and storage. Unrelated to the Luno cryptocurrency exchange.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [luno-cms/mcp](https://github.com/luno-cms/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Cloud Platforms

## What it does
LUNO hosted backend platform: CMS, forms, auth and storage. Unrelated to the Luno cryptocurrency exchange.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "luno-cms - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
