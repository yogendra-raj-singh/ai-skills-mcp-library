---
type: mcp
category: Files & Cloud Storage
name: publee-dev/mcp
repo: publee-dev/mcp
official: true
source: https://github.com/publee-dev/mcp
tags: [mcp, files-cloud-storage]
---

# publee-dev/mcp

> [!info] Small context
> Publish AI-generated HTML or static files to a shareable URL, with optional permanent hosting, in-place updates and password or members-only access.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [publee-dev/mcp](https://github.com/publee-dev/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Cloud Platforms

## What it does
Publish AI-generated HTML or static files to a shareable URL, with optional permanent hosting, in-place updates and password or members-only access.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "publee-dev - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
