---
type: mcp
category: Education & Reference
name: RohanMuppa/brightspace-mcp-server
repo: RohanMuppa/brightspace-mcp-server
official: false
source: https://github.com/RohanMuppa/brightspace-mcp-server
tags: [mcp, education-reference]
---

# RohanMuppa/brightspace-mcp-server

> [!info] Small context
> Check D2L Brightspace grades, due dates, assignments, announcements, syllabus, rosters, discussions and course content.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [RohanMuppa/brightspace-mcp-server](https://github.com/RohanMuppa/brightspace-mcp-server)
- **Official / reference server:** —
- **Listed under:** Education

## What it does
Check D2L Brightspace grades, due dates, assignments, announcements, syllabus, rosters, discussions and course content.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "rohanmuppa - brightspace-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
