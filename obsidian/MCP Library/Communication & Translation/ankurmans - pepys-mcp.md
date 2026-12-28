---
type: mcp
category: Communication & Translation
name: ankurmans/pepys-mcp
repo: ankurmans/pepys-mcp
official: false
source: https://github.com/ankurmans/pepys-mcp
tags: [mcp, communication-translation]
---

# ankurmans/pepys-mcp

> [!info] Small context
> Transcribe audio, video, YouTube links and podcast feeds via Pepys, with speaker diarization, SRT/VTT export and transcript search.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [ankurmans/pepys-mcp](https://github.com/ankurmans/pepys-mcp)
- **Official / reference server:** —
- **Listed under:** Speech-to-Text

## What it does
Transcribe audio, video, YouTube links and podcast feeds via Pepys, with speaker diarization, SRT/VTT export and transcript search.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ankurmans - pepys-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
