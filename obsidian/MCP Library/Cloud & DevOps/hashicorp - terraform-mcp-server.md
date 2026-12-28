---
type: mcp
category: Cloud & DevOps
name: hashicorp/terraform-mcp-server
repo: hashicorp/terraform-mcp-server
official: true
source: https://github.com/hashicorp/terraform-mcp-server
tags: [mcp, cloud-devops]
---

# hashicorp/terraform-mcp-server

> [!info] Small context
> Terraform ecosystem integration: provider discovery, module analysis and Terraform Registry API access for infrastructure-as-code workflows.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [hashicorp/terraform-mcp-server](https://github.com/hashicorp/terraform-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Cloud Platforms

## What it does
Terraform ecosystem integration: provider discovery, module analysis and Terraform Registry API access for infrastructure-as-code workflows.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "hashicorp - terraform-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
