---
type: mcp
category: Notes & Knowledge
name: pinecone-io/assistant-mcp
repo: pinecone-io/assistant-mcp
official: true
source: https://github.com/pinecone-io/assistant-mcp
tags: [mcp, notes-knowledge]
---

# pinecone-io/assistant-mcp

> [!info] Small context
> Connect to your Pinecone Assistant and retrieve context from its knowledge engine.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [pinecone-io/assistant-mcp](https://github.com/pinecone-io/assistant-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Knowledge & Memory

## What it does
Connect to your Pinecone Assistant and retrieve context from its knowledge engine.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "pinecone-io - assistant-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
