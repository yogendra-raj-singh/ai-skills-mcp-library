---
type: mcp
category: Search & Browsing
name: ConechoAI/openai-websearch-mcp
repo: ConechoAI/openai-websearch-mcp
official: false
source: https://github.com/ConechoAI/openai-websearch-mcp/
tags: [mcp, search-browsing]
---

# ConechoAI/openai-websearch-mcp

> [!info] Small context
> Expose OpenAI's built-in web search tool.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [ConechoAI/openai-websearch-mcp](https://github.com/ConechoAI/openai-websearch-mcp/)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Expose OpenAI's built-in web search tool.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "conechoai - openai-websearch-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
