---
type: mcp
category: Developer Tools & Git
name: jetbrains/mcpProxy
repo: JetBrains/mcpProxy
official: true
source: https://github.com/JetBrains/mcpProxy
tags: [mcp, developer-tools-git]
---

# jetbrains/mcpProxy

> [!info] Small context
> Work with JetBrains IDEs such as IntelliJ, PyCharm, WebStorm and Android Studio.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [jetbrains/mcpProxy](https://github.com/JetBrains/mcpProxy)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
Work with JetBrains IDEs such as IntelliJ, PyCharm, WebStorm and Android Studio.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "jetbrains - mcpproxy": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
