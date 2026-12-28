---
type: mcp
category: Developer Tools & Git
name: homespunapps/homespun
repo: homespunapps/homespun
official: true
source: https://github.com/homespunapps/homespun
tags: [mcp, developer-tools-git]
---

# homespunapps/homespun

> [!info] Small context
> Deploy and operate multi-user web apps: magic-link sign-in, a shared realtime database, per-role permissions, email notifications and file uploads.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [homespunapps/homespun](https://github.com/homespunapps/homespun)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
Deploy and operate multi-user web apps: magic-link sign-in, a shared realtime database, per-role permissions, email notifications and file uploads.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "homespunapps - homespun": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
