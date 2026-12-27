# LIT for your agent

Talk to your agents from your phone. They run on your own machines.

This repository is one plugin, packaged for three agents. It carries one skill,
`connect-phone`: the agent installs LIT on the computer it is running on, shows a
one-time code, and you scan it with the LIT app. After that, say "I want to talk to
you from my phone" and it does the rest.

| Agent | Install |
|---|---|
| Claude Code | `/plugin marketplace add Positronic-AI/lit-plugin` then `/plugin install lit@lit` |
| Codex | `codex plugin marketplace add Positronic-AI/lit-plugin` then install LIT from `/plugins` |
| Gemini CLI | `gemini extensions install https://github.com/Positronic-AI/lit-plugin` |

The phone app (Android today): https://lit.ai/phone/

LIT: https://lit.ai/
