---
type: mcp
category: Local System & Desktop
name: emazaheri/ios-agent
repo: emazaheri/ios-agent
official: false
source: https://github.com/emazaheri/ios-agent
tags: [mcp, local-system-desktop]
---

# emazaheri/ios-agent

> [!info] Small context
> Drive an iPhone or iOS Simulator via XCUIAutomation and WebDriverAgent, with compact screen digests and confirmation before destructive actions.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [emazaheri/ios-agent](https://github.com/emazaheri/ios-agent)
- **Official / reference server:** —
- **Listed under:** OS Automation

## What it does
Drive an iPhone or iOS Simulator via XCUIAutomation and WebDriverAgent, with compact screen digests and confirmation before destructive actions.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "emazaheri - ios-agent": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
