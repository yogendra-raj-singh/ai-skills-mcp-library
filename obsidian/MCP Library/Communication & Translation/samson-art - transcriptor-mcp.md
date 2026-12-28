---
type: mcp
category: Communication & Translation
name: samson-art/transcriptor-mcp
repo: samson-art/transcriptor-mcp
official: false
source: https://github.com/samson-art/transcriptor-mcp
tags: [mcp, communication-translation]
---

# samson-art/transcriptor-mcp

> [!info] Small context
> Get transcripts and metadata for summarization and content analysis.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [samson-art/transcriptor-mcp](https://github.com/samson-art/transcriptor-mcp)
- **Official / reference server:** —
- **Listed under:** Browser Automation

## What it does
Get transcripts and metadata for summarization and content analysis.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "samson-art - transcriptor-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
