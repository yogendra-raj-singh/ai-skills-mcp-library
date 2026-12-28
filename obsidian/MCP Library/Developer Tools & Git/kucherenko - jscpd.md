---
type: mcp
category: Developer Tools & Git
name: kucherenko/jscpd
repo: kucherenko/jscpd
official: true
source: https://github.com/kucherenko/jscpd
tags: [mcp, developer-tools-git]
---

# kucherenko/jscpd

> [!info] Small context
> Duplicate code detection with jscpd: check snippets and files for copy/paste duplication against a scanned project before committing.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [kucherenko/jscpd](https://github.com/kucherenko/jscpd)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
Duplicate code detection with jscpd: check snippets and files for copy/paste duplication against a scanned project before committing.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "kucherenko - jscpd": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
