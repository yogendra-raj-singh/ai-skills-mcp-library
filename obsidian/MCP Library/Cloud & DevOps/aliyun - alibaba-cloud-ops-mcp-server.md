---
type: mcp
category: Cloud & DevOps
name: aliyun/alibaba-cloud-ops-mcp-server
repo: aliyun/alibaba-cloud-ops-mcp-server
official: true
source: https://github.com/aliyun/alibaba-cloud-ops-mcp-server
tags: [mcp, cloud-devops]
---

# aliyun/alibaba-cloud-ops-mcp-server

> [!info] Small context
> Operate Alibaba Cloud resources, including ECS, Cloud Monitor, OOS and other widely used cloud products.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [aliyun/alibaba-cloud-ops-mcp-server](https://github.com/aliyun/alibaba-cloud-ops-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Cloud Platforms

## What it does
Operate Alibaba Cloud resources, including ECS, Cloud Monitor, OOS and other widely used cloud products.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "aliyun - alibaba-cloud-ops-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
