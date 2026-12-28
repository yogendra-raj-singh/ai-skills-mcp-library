---
type: mcp
category: Social Media & News
name: timkulbaev/mcp-linkedin
repo: timkulbaev/mcp-linkedin
official: false
source: https://github.com/timkulbaev/mcp-linkedin
tags: [mcp, social-media-news]
---

# timkulbaev/mcp-linkedin

> [!info] Small context
> Publish, comment and react on LinkedIn via the Unipile API, with dry-run by default.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [timkulbaev/mcp-linkedin](https://github.com/timkulbaev/mcp-linkedin)
- **Official / reference server:** —
- **Listed under:** Social Media

## What it does
Publish, comment and react on LinkedIn via the Unipile API, with dry-run by default.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "timkulbaev - mcp-linkedin": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
