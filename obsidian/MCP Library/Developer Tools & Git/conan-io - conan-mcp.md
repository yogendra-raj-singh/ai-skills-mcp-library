---
type: mcp
category: Developer Tools & Git
name: conan-io/conan-mcp
repo: conan-io/conan-mcp
official: true
source: https://github.com/conan-io/conan-mcp
tags: [mcp, developer-tools-git]
---

# conan-io/conan-mcp

> [!info] Small context
> Conan C/C++ package manager: create projects, manage dependencies, check licenses and scan for security vulnerabilities.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [conan-io/conan-mcp](https://github.com/conan-io/conan-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
Conan C/C++ package manager: create projects, manage dependencies, check licenses and scan for security vulnerabilities.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "conan-io - conan-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
