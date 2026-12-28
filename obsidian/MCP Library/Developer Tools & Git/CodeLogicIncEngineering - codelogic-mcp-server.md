---
type: mcp
category: Developer Tools & Git
name: CodeLogicIncEngineering/codelogic-mcp-server
repo: CodeLogicIncEngineering/codelogic-mcp-server
official: true
source: https://github.com/CodeLogicIncEngineering/codelogic-mcp-server
tags: [mcp, developer-tools-git]
---

# CodeLogicIncEngineering/codelogic-mcp-server

> [!info] Small context
> CodeLogic code dependency analytics, architectural risk analysis and impact assessment.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [CodeLogicIncEngineering/codelogic-mcp-server](https://github.com/CodeLogicIncEngineering/codelogic-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
CodeLogic code dependency analytics, architectural risk analysis and impact assessment.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "codelogicincengineering - codelogic-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
