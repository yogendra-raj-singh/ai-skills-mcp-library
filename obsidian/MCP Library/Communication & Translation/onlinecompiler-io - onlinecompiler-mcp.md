---
type: mcp
category: Communication & Translation
name: onlinecompiler-io/onlinecompiler-mcp
repo: onlinecompiler-io/onlinecompiler-mcp
official: true
source: https://github.com/onlinecompiler-io/onlinecompiler-mcp
tags: [mcp, communication-translation]
---

# onlinecompiler-io/onlinecompiler-mcp

> [!info] Small context
> Run and judge code in 46 languages, each run in a fresh sandbox with no network: run code with input, check it against test cases and judge stored problems.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [onlinecompiler-io/onlinecompiler-mcp](https://github.com/onlinecompiler-io/onlinecompiler-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Code Execution

## What it does
Run and judge code in 46 languages, each run in a fresh sandbox with no network: run code with input, check it against test cases and judge stored problems.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "onlinecompiler-io - onlinecompiler-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
