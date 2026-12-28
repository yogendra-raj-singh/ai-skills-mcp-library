---
type: mcp
category: AI & LLM Tools
name: poll-the-people/customgpt-mcp
repo: Poll-The-People/customgpt-mcp
official: false
source: https://github.com/Poll-The-People/customgpt-mcp
tags: [mcp, ai-llm-tools]
---

# poll-the-people/customgpt-mcp

> [!info] Small context
> Access the CustomGPT.ai RAG-as-a-service API.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [poll-the-people/customgpt-mcp](https://github.com/Poll-The-People/customgpt-mcp)
- **Official / reference server:** —
- **Listed under:** end to end RAG platforms

## What it does
Access the CustomGPT.ai RAG-as-a-service API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "poll-the-people - customgpt-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
