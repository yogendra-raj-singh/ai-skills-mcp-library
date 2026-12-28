---
type: mcp
category: Developer Tools & Git
name: gitkraken/gk-cli
repo: gitkraken/gk-cli
official: true
source: https://github.com/gitkraken/gk-cli
tags: [mcp, developer-tools-git]
---

# gitkraken/gk-cli

> [!info] Small context
> GitKraken CLI with an MCP server wrapping GitKraken APIs as well as Jira, GitHub, GitLab and more.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [gitkraken/gk-cli](https://github.com/gitkraken/gk-cli)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
GitKraken CLI with an MCP server wrapping GitKraken APIs as well as Jira, GitHub, GitLab and more.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "gitkraken - gk-cli": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
