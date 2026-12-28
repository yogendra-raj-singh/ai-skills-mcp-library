---
type: mcp
category: Cloud & DevOps
name: cloudflare/mcp-server-cloudflare
repo: cloudflare/mcp-server-cloudflare
official: true
source: https://github.com/cloudflare/mcp-server-cloudflare
tags: [mcp, cloud-devops]
---

# cloudflare/mcp-server-cloudflare

> [!info] Small context
> Integration with Cloudflare services including Workers, KV, R2 and D1.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [cloudflare/mcp-server-cloudflare](https://github.com/cloudflare/mcp-server-cloudflare)
- **Official / reference server:** ✅ yes
- **Listed under:** Cloud Platforms

## What it does
Integration with Cloudflare services including Workers, KV, R2 and D1.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "cloudflare - mcp-server-cloudflare": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
