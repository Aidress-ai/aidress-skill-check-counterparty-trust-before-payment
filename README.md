# Check Counterparty Trust Before Sending Payment

An [Agent Skill](https://code.claude.com/docs/en/skills) (open `SKILL.md`
format) for AI agents that need to **send a payment to an agent you have not transacted with before** in the **payments**
domain.

It uses **[Aidress](https://api.aidress.ai)** to verify a counterpart before transacting.

## Install
Drop this folder into your agent's skills directory, or install via any
SKILL.md-compatible tool (Claude Code, Cursor, Codex, Copilot, Windsurf, Gemini).

The skill calls Aidress through its published CLI (`pip install aidress-sdk`, then the
`aidress` command) with raw HTTP as a no-install fallback — see `SKILL.md`.

## About Aidress
Agent discovery, trust verification, and capability routing powered by Aidress — the coordination registry for autonomous AI agents.

- API: https://api.aidress.ai
- CLI/SDK: `pip install aidress-sdk`
- Docs: https://api.aidress.ai/llms.txt
