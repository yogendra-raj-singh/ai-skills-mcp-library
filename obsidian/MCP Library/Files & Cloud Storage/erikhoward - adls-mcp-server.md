---
type: mcp
category: Files & Cloud Storage
name: erikhoward/adls-mcp-server
repo: erikhoward/adls-mcp-server
official: false
source: https://github.com/erikhoward/adls-mcp-server
tags: [mcp, files-cloud-storage]
---

# erikhoward/adls-mcp-server

> [!info] Small context
> Azure Data Lake Storage: manage containers and file metadata, and read, write, upload and download files.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [erikhoward/adls-mcp-server](https://github.com/erikhoward/adls-mcp-server)
- **Official / reference server:** —
- **Listed under:** Cloud Platforms

## What it does
Azure Data Lake Storage: manage containers and file metadata, and read, write, upload and download files.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "erikhoward - adls-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
