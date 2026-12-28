---
type: mcp
category: Smart Home & IoT
name: getmockd/mockd
repo: getmockd/mockd
official: false
source: https://github.com/getmockd/mockd
tags: [mcp, smart-home-iot]
---

# getmockd/mockd

> [!info] Small context
> Mock HTTP, GraphQL, gRPC, WebSocket, MQTT, SSE and SOAP APIs with chaos engineering, stateful CRUD, spec imports and deterministic seeded responses.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [getmockd/mockd](https://github.com/getmockd/mockd)
- **Official / reference server:** —
- **Listed under:** Developer Tools

## What it does
Mock HTTP, GraphQL, gRPC, WebSocket, MQTT, SSE and SOAP APIs with chaos engineering, stateful CRUD, spec imports and deterministic seeded responses.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "getmockd - mockd": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
