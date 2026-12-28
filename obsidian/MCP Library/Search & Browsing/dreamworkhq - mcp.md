---
type: mcp
category: Search & Browsing
name: dreamworkhq/mcp
repo: dreamworkhq/mcp
official: true
source: https://github.com/dreamworkhq/mcp
tags: [mcp, search-browsing]
---

# dreamworkhq/mcp

> [!info] Small context
> Dreamwork job search: browse live listings without a key, rank matches against your resume, generate tailored resumes and cover letters, apply and track applications.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [dreamworkhq/mcp](https://github.com/dreamworkhq/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
Dreamwork job search: browse live listings without a key, rank matches against your resume, generate tailored resumes and cover letters, apply and track applications.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "dreamworkhq - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
