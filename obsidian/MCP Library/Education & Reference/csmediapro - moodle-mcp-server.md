---
type: mcp
category: Education & Reference
name: csmediapro/moodle-mcp-server
repo: csmediapro/moodle-mcp-server
official: false
source: https://github.com/csmediapro/moodle-mcp-server
tags: [mcp, education-reference]
---

# csmediapro/moodle-mcp-server

> [!info] Small context
> Query Moodle LMS data via Moodle Web Services: courses, users, assignments, categories and site info. Extensible with plugins.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [csmediapro/moodle-mcp-server](https://github.com/csmediapro/moodle-mcp-server)
- **Official / reference server:** —
- **Listed under:** Education

## What it does
Query Moodle LMS data via Moodle Web Services: courses, users, assignments, categories and site info. Extensible with plugins.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "csmediapro - moodle-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
