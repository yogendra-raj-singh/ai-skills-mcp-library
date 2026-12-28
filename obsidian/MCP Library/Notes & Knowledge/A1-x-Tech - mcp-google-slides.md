---
type: mcp
category: Notes & Knowledge
name: A1-x-Tech/mcp-google-slides
repo: A1-x-Tech/mcp-google-slides
official: false
source: https://github.com/A1-x-Tech/mcp-google-slides
tags: [mcp, notes-knowledge]
---

# A1-x-Tech/mcp-google-slides

> [!info] Small context
> Google Slides API: create and edit presentations, slides, shapes, tables and images, speaker notes and exports.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [A1-x-Tech/mcp-google-slides](https://github.com/A1-x-Tech/mcp-google-slides)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Google Slides API: create and edit presentations, slides, shapes, tables and images, speaker notes and exports.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "a1-x-tech - mcp-google-slides": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
