---
type: mcp
category: Communication & Translation
name: mberg/kokoro-tts-mcp
repo: mberg/kokoro-tts-mcp
official: false
source: https://github.com/mberg/kokoro-tts-mcp
tags: [mcp, communication-translation]
---

# mberg/kokoro-tts-mcp

> [!info] Small context
> Text-to-speech with the open-weight Kokoro TTS models, saving MP3s locally or uploading them to an S3 bucket.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [mberg/kokoro-tts-mcp](https://github.com/mberg/kokoro-tts-mcp)
- **Official / reference server:** —
- **Listed under:** Text-to-Speech

## What it does
Text-to-speech with the open-weight Kokoro TTS models, saving MP3s locally or uploading them to an S3 bucket.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "mberg - kokoro-tts-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
