---
type: mcp
category: Education & Reference
name: Battam1111/omniseek
repo: Battam1111/omniseek
official: false
source: https://github.com/Battam1111/omniseek
tags: [mcp, education-reference]
---

# Battam1111/omniseek

> [!info] Small context
> Self-hosted perception server: local bilingual ASR, vision, cross-lingual search, credentialed login-walled sources and a persistent relation graph.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [Battam1111/omniseek](https://github.com/Battam1111/omniseek)
- **Official / reference server:** —
- **Listed under:** Research

## What it does
Self-hosted perception server: local bilingual ASR, vision, cross-lingual search, credentialed login-walled sources and a persistent relation graph.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "battam1111 - omniseek": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
