---
type: mcp
category: Communication & Translation
name: forgemeshlabs/voice-mcp
repo: forgemeshlabs/voice-mcp
official: false
source: https://github.com/forgemeshlabs/voice-mcp
tags: [mcp, communication-translation]
---

# forgemeshlabs/voice-mcp

> [!info] Small context
> Pay-per-call x402 speech generation on Base: multiple voices, personas and languages, speed and quality controls, OpenAI-style requests and batch audio.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [forgemeshlabs/voice-mcp](https://github.com/forgemeshlabs/voice-mcp)
- **Official / reference server:** —
- **Listed under:** Text-to-Speech

## What it does
Pay-per-call x402 speech generation on Base: multiple voices, personas and languages, speed and quality controls, OpenAI-style requests and batch audio.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "forgemeshlabs - voice-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
