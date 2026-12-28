---
type: mcp
category: Social Media & News
name: KalpeshMahida0212/runsheet-mcp
repo: KalpeshMahida0212/runsheet-mcp
official: true
source: https://github.com/KalpeshMahida0212/runsheet-mcp
tags: [mcp, social-media-news]
---

# KalpeshMahida0212/runsheet-mcp

> [!info] Small context
> Upload videos from your own machine straight to YouTube, private with a publish time, and read, schedule and retitle your channel's videos through Runsheet.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [KalpeshMahida0212/runsheet-mcp](https://github.com/KalpeshMahida0212/runsheet-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Social Media

## What it does
Upload videos from your own machine straight to YouTube, private with a publish time, and read, schedule and retitle your channel's videos through Runsheet.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "kalpeshmahida0212 - runsheet-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
