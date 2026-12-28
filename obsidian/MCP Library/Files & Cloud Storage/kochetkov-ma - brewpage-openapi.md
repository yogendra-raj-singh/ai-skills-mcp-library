---
type: mcp
category: Files & Cloud Storage
name: kochetkov-ma/brewpage-openapi
repo: kochetkov-ma/brewpage-openapi
official: true
source: https://github.com/kochetkov-ma/brewpage-openapi
tags: [mcp, files-cloud-storage]
---

# kochetkov-ma/brewpage-openapi

> [!info] Small context
> Publish HTML, Markdown, files, multi-file static sites, JSON and key-value data on BrewPage and get a shareable URL; no sign-up, a manage link per publication. `npx -y brewpage-mcp` or remote `https://brewpage.app/mcp`.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [kochetkov-ma/brewpage-openapi](https://github.com/kochetkov-ma/brewpage-openapi)
- **Official / reference server:** ✅ yes
- **Listed under:** Cloud Platforms

## What it does
Publish HTML, Markdown, files, multi-file static sites, JSON and key-value data on BrewPage and get a shareable URL; no sign-up, a manage link per publication. `npx -y brewpage-mcp` or remote `https://brewpage.app/mcp`.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "kochetkov-ma - brewpage-openapi": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
