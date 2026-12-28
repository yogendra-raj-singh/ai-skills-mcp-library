---
type: mcp
category: Files & Cloud Storage
name: ofershap/mcp-server-s3
repo: ofershap/mcp-server-s3
official: false
source: https://github.com/ofershap/mcp-server-s3
tags: [mcp, files-cloud-storage]
---

# ofershap/mcp-server-s3

> [!info] Small context
> AWS S3 operations: list buckets, browse objects, upload and download files, and generate presigned URLs.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [ofershap/mcp-server-s3](https://github.com/ofershap/mcp-server-s3)
- **Official / reference server:** —
- **Listed under:** Cloud Platforms

## What it does
AWS S3 operations: list buckets, browse objects, upload and download files, and generate presigned URLs.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ofershap - mcp-server-s3": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
