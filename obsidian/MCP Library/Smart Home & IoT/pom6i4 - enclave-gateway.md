---
type: mcp
category: Smart Home & IoT
name: pom6i4/enclave-gateway
repo: pom6i4/enclave-gateway
official: false
source: https://github.com/pom6i4/enclave-gateway
tags: [mcp, smart-home-iot]
---

# pom6i4/enclave-gateway

> [!info] Small context
> Run commands, transfer files and forward TCP connections to SSH targets through a Windows VPN appliance and RDP bastion, with optional MCP access policies.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [pom6i4/enclave-gateway](https://github.com/pom6i4/enclave-gateway)
- **Official / reference server:** —
- **Listed under:** Command Line

## What it does
Run commands, transfer files and forward TCP connections to SSH targets through a Windows VPN appliance and RDP bastion, with optional MCP access policies.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "pom6i4 - enclave-gateway": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
