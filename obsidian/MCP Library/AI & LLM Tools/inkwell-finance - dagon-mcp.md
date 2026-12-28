---
type: mcp
category: AI & LLM Tools
name: inkwell-finance/dagon-mcp
repo: inkwell-finance/dagon-mcp
official: true
source: https://github.com/inkwell-finance/dagon-mcp
tags: [mcp, ai-llm-tools]
---

# inkwell-finance/dagon-mcp

> [!info] Small context
> Dagon Inference: chat with abliterated (uncensored) open-weight LLMs, list models and prices, check balance, create API keys and buy credits with USDC on Solana under configurable spending caps.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [inkwell-finance/dagon-mcp](https://github.com/inkwell-finance/dagon-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Conversational AI

## What it does
Dagon Inference: chat with abliterated (uncensored) open-weight LLMs, list models and prices, check balance, create API keys and buy credits with USDC on Solana under configurable spending caps.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "inkwell-finance - dagon-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
