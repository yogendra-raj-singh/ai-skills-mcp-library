---
type: mcp
category: AI & LLM Tools
name: MyAgentHubs/aimemo
repo: MyAgentHubs/aimemo
official: false
source: https://github.com/MyAgentHubs/aimemo
tags: [mcp, ai-llm-tools]
---

# MyAgentHubs/aimemo

> [!info] Small context
> Local, dependency-free memory server shipped as a single binary.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [MyAgentHubs/aimemo](https://github.com/MyAgentHubs/aimemo)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Local, dependency-free memory server shipped as a single binary.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "myagenthubs - aimemo": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
