---
type: mcp
category: Notes & Knowledge
name: MakeaMouse/fish-bridge-mcp
repo: MakeaMouse/fish-bridge-mcp
official: false
source: https://github.com/MakeaMouse/fish-bridge-mcp
tags: [mcp, notes-knowledge]
---

# MakeaMouse/fish-bridge-mcp

> [!info] Small context
> Compresses AI chat sessions into a compact typed knowledge graph, with optional offline extraction via Ollama.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [MakeaMouse/fish-bridge-mcp](https://github.com/MakeaMouse/fish-bridge-mcp)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Compresses AI chat sessions into a compact typed knowledge graph, with optional offline extraction via Ollama.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "makeamouse - fish-bridge-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
