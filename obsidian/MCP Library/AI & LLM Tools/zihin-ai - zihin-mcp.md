---
type: mcp
category: AI & LLM Tools
name: zihin-ai/zihin-mcp
repo: zihin-ai/zihin-mcp
official: true
source: https://github.com/zihin-ai/zihin-mcp
tags: [mcp, ai-llm-tools]
---

# zihin-ai/zihin-mcp

> [!info] Small context
> Build and operate AI agents on the Zihin.ai platform: manage agents, schemas, triggers, budgets and approvals, run diagnostics and chat with your agents.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [zihin-ai/zihin-mcp](https://github.com/zihin-ai/zihin-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Conversational AI

## What it does
Build and operate AI agents on the Zihin.ai platform: manage agents, schemas, triggers, budgets and approvals, run diagnostics and chat with your agents.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "zihin-ai - zihin-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
