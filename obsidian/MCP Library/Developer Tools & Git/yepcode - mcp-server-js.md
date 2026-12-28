---
type: mcp
category: Developer Tools & Git
name: yepcode/mcp-server-js
repo: yepcode/mcp-server-js
official: true
source: https://github.com/yepcode/mcp-server-js
tags: [mcp, developer-tools-git]
---

# yepcode/mcp-server-js

> [!info] Small context
> Run LLM-generated code in a YepCode sandbox and create custom MCP tools in JavaScript or Python with npm and PyPI packages.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [yepcode/mcp-server-js](https://github.com/yepcode/mcp-server-js)
- **Official / reference server:** ✅ yes
- **Listed under:** Code Execution

## What it does
Run LLM-generated code in a YepCode sandbox and create custom MCP tools in JavaScript or Python with npm and PyPI packages.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "yepcode - mcp-server-js": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
