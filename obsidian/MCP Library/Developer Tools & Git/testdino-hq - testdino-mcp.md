---
type: mcp
category: Developer Tools & Git
name: testdino-hq/testdino-mcp
repo: testdino-hq/testdino-mcp
official: true
source: https://github.com/testdino-hq/testdino-mcp
tags: [mcp, developer-tools-git]
---

# testdino-hq/testdino-mcp

> [!info] Small context
> Review TestDino test runs, debug failures and manage manual test cases using natural language.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [testdino-hq/testdino-mcp](https://github.com/testdino-hq/testdino-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
Review TestDino test runs, debug failures and manage manual test cases using natural language.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "testdino-hq - testdino-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
