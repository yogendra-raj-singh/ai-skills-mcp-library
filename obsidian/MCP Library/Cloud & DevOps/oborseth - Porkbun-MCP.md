---
type: mcp
category: Cloud & DevOps
name: oborseth/Porkbun-MCP
repo: oborseth/Porkbun-MCP
official: true
source: https://github.com/oborseth/Porkbun-MCP
tags: [mcp, cloud-devops]
---

# oborseth/Porkbun-MCP

> [!info] Small context
> Official Porkbun server: domain availability and pricing, registration and renewals, DNS records, nameservers, DNSSEC, URL forwarding, DNS restore points, static hosting deploys and Cloudflare-connected domains. Also hosted at https://mcp.porkbun.com/mcp with Porkbun sign-in.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [oborseth/Porkbun-MCP](https://github.com/oborseth/Porkbun-MCP)
- **Official / reference server:** ✅ yes
- **Listed under:** Cloud Platforms

## What it does
Official Porkbun server: domain availability and pricing, registration and renewals, DNS records, nameservers, DNSSEC, URL forwarding, DNS restore points, static hosting deploys and Cloudflare-connected domains. Also hosted at https://mcp.porkbun.com/mcp with Porkbun sign-in.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "oborseth - porkbun-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
