---
type: mcp
category: Productivity & Office
name: A1-x-Tech/mcp-google-forms
repo: A1-x-Tech/mcp-google-forms
official: false
source: https://github.com/A1-x-Tech/mcp-google-forms
tags: [mcp, productivity-office]
---

# A1-x-Tech/mcp-google-forms

> [!info] Small context
> Google Forms: create and publish forms, manage questions and read responses.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [A1-x-Tech/mcp-google-forms](https://github.com/A1-x-Tech/mcp-google-forms)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Google Forms: create and publish forms, manage questions and read responses.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "a1-x-tech - mcp-google-forms": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
