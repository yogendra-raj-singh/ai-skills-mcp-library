---
type: mcp
category: Productivity & Office
name: 6figr-com/jobgpt-mcp-server
repo: 6figr-com/jobgpt-mcp-server
official: false
source: https://github.com/6figr-com/jobgpt-mcp-server
tags: [mcp, productivity-office]
---

# 6figr-com/jobgpt-mcp-server

> [!info] Small context
> JobGPT: search jobs, auto-apply, generate tailored resumes, track applications and find recruiters.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [6figr-com/jobgpt-mcp-server](https://github.com/6figr-com/jobgpt-mcp-server)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
JobGPT: search jobs, auto-apply, generate tailored resumes, track applications and find recruiters.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "6figr-com - jobgpt-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
