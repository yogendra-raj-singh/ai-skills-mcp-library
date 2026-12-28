---
type: mcp
category: Social Media & News
name: conorbronsdon/substack-mcp
repo: conorbronsdon/substack-mcp
official: false
source: https://github.com/conorbronsdon/substack-mcp
tags: [mcp, social-media-news]
---

# conorbronsdon/substack-mcp

> [!info] Small context
> Read Substack posts, manage drafts, publish Notes, get comments and upload images; it cannot publish or delete posts.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [conorbronsdon/substack-mcp](https://github.com/conorbronsdon/substack-mcp)
- **Official / reference server:** —
- **Listed under:** Social Media

## What it does
Read Substack posts, manage drafts, publish Notes, get comments and upload images; it cannot publish or delete posts.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "conorbronsdon - substack-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
