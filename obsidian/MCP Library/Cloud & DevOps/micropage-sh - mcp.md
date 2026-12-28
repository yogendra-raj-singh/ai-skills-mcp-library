---
type: mcp
category: Cloud & DevOps
name: micropage-sh/mcp
repo: micropage-sh/mcp
official: true
source: https://github.com/micropage-sh/mcp
tags: [mcp, cloud-devops]
---

# micropage-sh/mcp

> [!info] Small context
> Create, edit and publish micropage.sh static sites and blog posts from markup, upload assets and check deploys; emailing subscribers, deletion and form submissions are opt-in.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [micropage-sh/mcp](https://github.com/micropage-sh/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Cloud Platforms

## What it does
Create, edit and publish micropage.sh static sites and blog posts from markup, upload assets and check deploys; emailing subscribers, deletion and form submissions are opt-in.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "micropage-sh - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
