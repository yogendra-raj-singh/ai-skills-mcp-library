---
type: mcp
category: AI & LLM Tools
name: Mnemosyne-OS/Mnemosyne-Neural-OS
repo: Mnemosyne-OS/Mnemosyne-Neural-OS
official: true
source: https://github.com/Mnemosyne-OS/Mnemosyne-Neural-OS
tags: [mcp, ai-llm-tools]
---

# Mnemosyne-OS/Mnemosyne-Neural-OS

> [!info] Small context
> Human-governed memory in local, domain-separated vaults with hybrid retrieval; also reads other coding agents' output. Requires the Mnemosyne OS desktop app.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [Mnemosyne-OS/Mnemosyne-Neural-OS](https://github.com/Mnemosyne-OS/Mnemosyne-Neural-OS)
- **Official / reference server:** ✅ yes
- **Listed under:** Knowledge & Memory

## What it does
Human-governed memory in local, domain-separated vaults with hybrid retrieval; also reads other coding agents' output. Requires the Mnemosyne OS desktop app.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "mnemosyne-os - mnemosyne-neural-os": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
