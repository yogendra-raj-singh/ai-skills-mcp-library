---
type: mcp
category: Files & Cloud Storage
name: filesystem@quarkiverse/quarkus-mcp-servers
repo: quarkiverse/quarkus-mcp-servers
official: false
source: https://github.com/quarkiverse/quarkus-mcp-servers/tree/main/filesystem
tags: [mcp, files-cloud-storage]
---

# filesystem@quarkiverse/quarkus-mcp-servers

> [!info] Small context
> Filesystem access for browsing and editing files.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [filesystem@quarkiverse/quarkus-mcp-servers](https://github.com/quarkiverse/quarkus-mcp-servers/tree/main/filesystem)
- **Official / reference server:** —
- **Listed under:** File Systems

## What it does
Filesystem access for browsing and editing files.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "filesystem@quarkiverse - quarkus-mcp-servers": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
