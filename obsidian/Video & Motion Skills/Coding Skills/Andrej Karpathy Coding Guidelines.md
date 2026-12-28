---
type: skill
category: coding-rules
repo: multica-ai/andrej-karpathy-skills
source: https://github.com/multica-ai/andrej-karpathy-skills
tags: [skill, coding, guidelines]
---

# Andrej Karpathy Coding Guidelines

> [!info] Small context
> One `CLAUDE.md` of four principles derived from Andrej Karpathy's observations on LLM coding pitfalls: think before coding, simplicity first, surgical changes, goal-driven execution.

## The four principles
1. **Think Before Coding** — don't assume; state assumptions, surface tradeoffs, ask when ambiguous, push back if simpler exists.
2. **Simplicity First** — minimum code that solves the problem; no speculative features, single-use abstractions or unrequested configurability.
3. **Surgical Changes** — touch only what the task needs; don't refactor or delete adjacent code/comments; clean only your own orphans.
4. **Goal-Driven Execution** — turn tasks into verifiable goals (tests first); multi-step plans with a `verify:` check per step.

## Install
- Claude Code plugin: `/plugin marketplace add forrestchang/andrej-karpathy-skills` then `/plugin install andrej-karpathy-skills@karpathy-skills`
- Per project: `curl -o CLAUDE.md https://raw.githubusercontent.com/forrestchang/andrej-karpathy-skills/main/CLAUDE.md`

## Links
- [Repository](https://github.com/multica-ai/andrej-karpathy-skills)
- [Andrej's post](https://x.com/karpathy/status/2015883857489522876)
