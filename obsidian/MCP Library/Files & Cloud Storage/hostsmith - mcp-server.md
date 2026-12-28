---
type: mcp
category: Files & Cloud Storage
name: hostsmith/mcp-server
repo: hostsmith/mcp-server
official: true
source: https://github.com/hostsmith/mcp-server
tags: [mcp, files-cloud-storage]
---

# hostsmith/mcp-server

> [!info] Small context
> Agentic hosting service for static sites and files. Publish sites, PDFs, images, video, or ZIP archives to a public URL directly from Cursor, Claude, or any MCP client. Custom domains, password protection, free tier, EU data residency option.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [hostsmith/mcp-server](https://github.com/hostsmith/mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Cloud Platforms

## What it does
Agentic hosting service for static sites and files. Publish sites, PDFs, images, video, or ZIP archives to a public URL directly from Cursor, Claude, or any MCP client. Custom domains, password protection, free tier, EU data residency option.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "hostsmith - mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
