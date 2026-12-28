---
type: mcp
category: Files & Cloud Storage
name: mickaelkerjean/filestash
repo: mickael-kerjean/filestash
official: false
source: https://github.com/mickael-kerjean/filestash/tree/master/server/plugin/plg_handler_mcp
tags: [mcp, files-cloud-storage]
---

# mickaelkerjean/filestash

> [!info] Small context
> Remote storage access: SFTP, S3, FTP, SMB, NFS, WebDAV, Git, FTPS, Google Cloud, Azure Blob, SharePoint and more.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [mickaelkerjean/filestash](https://github.com/mickael-kerjean/filestash/tree/master/server/plugin/plg_handler_mcp)
- **Official / reference server:** —
- **Listed under:** File Systems

## What it does
Remote storage access: SFTP, S3, FTP, SMB, NFS, WebDAV, Git, FTPS, Google Cloud, Azure Blob, SharePoint and more.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "mickaelkerjean - filestash": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
