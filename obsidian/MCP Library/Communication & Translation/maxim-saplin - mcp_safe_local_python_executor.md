---
type: mcp
category: Communication & Translation
name: maxim-saplin/mcp_safe_local_python_executor
repo: maxim-saplin/mcp_safe_local_python_executor
official: false
source: https://github.com/maxim-saplin/mcp_safe_local_python_executor
tags: [mcp, communication-translation]
---

# maxim-saplin/mcp_safe_local_python_executor

> [!info] Small context
> Safe Python interpreter based on Hugging Face smolagents' LocalPythonExecutor.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [maxim-saplin/mcp_safe_local_python_executor](https://github.com/maxim-saplin/mcp_safe_local_python_executor)
- **Official / reference server:** —
- **Listed under:** Coding Agents

## What it does
Safe Python interpreter based on Hugging Face smolagents' LocalPythonExecutor.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "maxim-saplin - mcp_safe_local_python_executor": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
