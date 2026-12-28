---
type: mcp
category: Notes & Knowledge
name: UnMarkdown/mcp-server
repo: UnMarkdown/mcp-server
official: false
source: https://github.com/UnMarkdown/mcp-server
tags: [mcp, notes-knowledge]
---

# UnMarkdown/mcp-server

> [!info] Small context
> Convert Markdown into formatted documents for Google Docs, Word, Slack, OneNote, email and plain text using templates.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [UnMarkdown/mcp-server](https://github.com/UnMarkdown/mcp-server)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Convert Markdown into formatted documents for Google Docs, Word, Slack, OneNote, email and plain text using templates.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "unmarkdown - mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
