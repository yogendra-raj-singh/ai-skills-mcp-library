---
type: mcp
category: Social Media & News
name: mambalabsdev/mcp-linkedin-post-engager-capture
repo: mambalabsdev/mcp-linkedin-post-engager-capture
official: false
source: https://github.com/mambalabsdev/mcp-linkedin-post-engager-capture
tags: [mcp, social-media-news]
---

# mambalabsdev/mcp-linkedin-post-engager-capture

> [!info] Small context
> Get recent posts from LinkedIn profiles and company pages with engagement counts and publicly visible commenters.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [mambalabsdev/mcp-linkedin-post-engager-capture](https://github.com/mambalabsdev/mcp-linkedin-post-engager-capture)
- **Official / reference server:** —
- **Listed under:** Social Media

## What it does
Get recent posts from LinkedIn profiles and company pages with engagement counts and publicly visible commenters.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "mambalabsdev - mcp-linkedin-post-engager-capture": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
