---
type: mcp
category: Developer Tools & Git
name: bitrise-io/bitrise-mcp
repo: bitrise-io/bitrise-mcp
official: true
source: https://github.com/bitrise-io/bitrise-mcp
tags: [mcp, developer-tools-git]
---

# bitrise-io/bitrise-mcp

> [!info] Small context
> Bitrise API: app management, build operations, artifact management and more.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [bitrise-io/bitrise-mcp](https://github.com/bitrise-io/bitrise-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
Bitrise API: app management, build operations, artifact management and more.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "bitrise-io - bitrise-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
