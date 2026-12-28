---
type: mcp
category: Communication & Translation
name: spokenmd/spoken
repo: spokenmd/spoken
official: false
source: https://github.com/spokenmd/spoken
tags: [mcp, communication-translation]
---

# spokenmd/spoken

> [!info] Small context
> Search podcast episodes and fetch published transcripts as Markdown with real speaker names via the Spoken API.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [spokenmd/spoken](https://github.com/spokenmd/spoken)
- **Official / reference server:** —
- **Listed under:** Speech-to-Text

## What it does
Search podcast episodes and fetch published transcripts as Markdown with real speaker names via the Spoken API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "spokenmd - spoken": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
