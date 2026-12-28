---
type: mcp
category: Files & Cloud Storage
name: willianpinho/large-file-mcp
repo: willianpinho/large-file-mcp
official: false
source: https://github.com/willianpinho/large-file-mcp
tags: [mcp, files-cloud-storage]
---

# willianpinho/large-file-mcp

> [!info] Small context
> Large-file handling with chunking, navigation, streaming, regex search and LRU caching.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [willianpinho/large-file-mcp](https://github.com/willianpinho/large-file-mcp)
- **Official / reference server:** —
- **Listed under:** File Systems

## What it does
Large-file handling with chunking, navigation, streaming, regex search and LRU caching.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "willianpinho - large-file-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
