---
type: mcp
category: Communication & Translation
name: fasuizu-br/brainiall-mcp-server
repo: fasuizu-br/brainiall-mcp-server
official: false
source: https://github.com/fasuizu-br/brainiall-mcp-server
tags: [mcp, communication-translation]
---

# fasuizu-br/brainiall-mcp-server

> [!info] Small context
> Speech tools: pronunciation assessment with phoneme-level feedback, speech-to-text with language detection and text-to-speech with multiple voices.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [fasuizu-br/brainiall-mcp-server](https://github.com/fasuizu-br/brainiall-mcp-server)
- **Official / reference server:** —
- **Listed under:** Text-to-Speech

## What it does
Speech tools: pronunciation assessment with phoneme-level feedback, speech-to-text with language detection and text-to-speech with multiple voices.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "fasuizu-br - brainiall-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
