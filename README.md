# Hypnothera Personal Session — Claude Code, Codex, Cursor and Gemini CLI plugin

A plugin for Claude Code, Codex, Cursor and Gemini CLI (and portable skills for other AI agents): turn what
your assistant already knows about you into a personalized hypnosis session or
multi-day journey on [hypnothera.ai](https://hypnothera.ai).

Your conversations never leave your assistant. The skill distills a short,
anonymous brief, shows it to you for approval, and only the approved brief
travels to hypnothera.ai — in the link's URL fragment, which browsers don't
send to servers.

## Skills

| Skill | When to use it |
|---|---|
| [`personal-session`](skills/personal-session/SKILL.md) | A session or journey from what your assistant already knows. This is also the brief, approval gate, MCP tools, credits, and handoff link the other two follow. |
| [`level-up-journey`](skills/level-up-journey/SKILL.md) | A kind check-in on where your attention is these days, using a seven-stage reflection lens, then a journey aimed at the next stage. |
| [`rewire-loops-journey`](skills/rewire-loops-journey/SKILL.md) | Up to three repeating habit loops, then a 7-, 14-, or 30-day journey plus tiny daily exercises. |

The check-in and the loop analysis stay in the chat. They are not part of the brief.

## Install (Claude Code — recommended)

This repo is its own plugin marketplace. Inside Claude Code:

```
/plugin marketplace add La-Salida/hypnothera-skill
/plugin install hypnothera@hypnothera
```

Then ask: *"Make me a hypnosis session based on what you know about me."*
You can also ask where you are stuck in your growth, or which habit you keep repeating.

**Already have a Hypnothera account?** The plugin bundles a remote MCP server.
Run `/mcp`, select **hypnothera**, and choose **Authenticate** — a browser
opens to connect your account. Your assistant can then find ready-made library
sessions, create personalized ones, render their audio in the voice you pick,
and continue multi-day journeys, all without leaving the conversation.

## Install (Codex)

This repo is also a Codex plugin marketplace:

```
codex plugin marketplace add La-Salida/hypnothera-skill
```

```
codex plugin add hypnothera@hypnothera
```

The plugin bundles the skill and the Hypnothera MCP server; sign in when Codex
prompts you to connect it.

## Install (Cursor)

This repo is also a Cursor plugin (`.cursor-plugin/plugin.json`). Find
**Hypnothera** in the Cursor Marketplace, or install it locally:

```bash
git clone https://github.com/La-Salida/hypnothera-skill ~/.cursor/plugins/local/hypnothera
```

Then run **Developer: Reload Window**. The plugin bundles the skill and the
Hypnothera MCP server; Cursor asks you to sign in the first time a tool runs.

## Install (Gemini CLI)

This repo is also a Gemini CLI extension (`gemini-extension.json`):

```bash
gemini extensions install https://github.com/La-Salida/hypnothera-skill
```

Restart Gemini CLI. The extension bundles the skill and the Hypnothera MCP
server; Gemini CLI opens a browser to sign in the first time a tool runs
(or run `/mcp auth hypnothera`).

## Install (any MCP client)

Add `https://hypnothera.ai/api/mcp` as a remote MCP server (Streamable HTTP,
OAuth). It is listed in the official MCP Registry as `ai.hypnothera/hypnothera`.

## Tools

The remote MCP server (`https://hypnothera.ai/api/mcp`) exposes nine tools.
None of them delete anything, change billing, or reach the open web.

| Tool | What it does | Credits |
|---|---|---|
| `get_account` | Connected account's email, plan, and credit balance | Free, read-only |
| `list_topics` | Library topics such as sleep, calm, focus, and confidence | Free, read-only |
| `search_sessions` | Search the public library of ready-made sessions, which play free at their `listen_url` | Free, read-only |
| `get_session` | A library session or one of your own, with its status and, once rendered, a playable audio link | Free, read-only |
| `list_voices` | Narrator voices with previews and which ones your plan can use | Free, read-only |
| `list_journeys` | Your multi-day journeys, with each day's plan and status | Free, read-only |
| `create_session` | Writes a personalized session script, or Day 1 of a 2–30 day journey, from a brief you approve first | Spends credits |
| `continue_journey` | Creates the next day of a journey, one day per call | Spends credits |
| `render_audio` | Renders a finished script as audio in the voice you choose (about 1 credit per minute) | Spends credits |

Full reference: https://hypnothera.ai/help/api-and-agents

## Install (manual skill file)

For claude.ai (upload as a skill under Settings → Capabilities, or add to a
project), Codex, or any agent that reads skill files, use the skill files in
this repo:

- [`skills/personal-session/SKILL.md`](skills/personal-session/SKILL.md)
- [`skills/level-up-journey/SKILL.md`](skills/level-up-journey/SKILL.md)
- [`skills/rewire-loops-journey/SKILL.md`](skills/rewire-loops-journey/SKILL.md)

`personal-session` is also published as a single file:

```bash
mkdir -p ~/.claude/skills/hypnothera-personal-session && \
curl -fsSL https://hypnothera.ai/skills/hypnothera-session/SKILL.md \
  -o ~/.claude/skills/hypnothera-personal-session/SKILL.md
```

The two companion skills are in this repo only. They are not on that URL yet.

More: https://hypnothera.ai/tools/agent-skill

## Notes

- The canonical copies live under `skills/` in this repo. `personal-session`
  is mirrored at `https://hypnothera.ai/skills/hypnothera-session/SKILL.md`
  (landing repo `public/skills/hypnothera-session/SKILL.md`). Keep that
  mirror in sync when editing it. `level-up-journey` and
  `rewire-loops-journey` are not in `public/skills/` yet.
- Hypnothera is a wellness and self-improvement tool for relaxation, focus,
  sleep quality, and confidence — not a medical service.
