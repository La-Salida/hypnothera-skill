---
name: level-up-journey
description: Run a kind, evidence-based "where am I on the road to a more awake, self-directed life?" check-in from what this agent already knows about the user, then turn it into a multi-day Hypnothera journey aimed at the next stage. Use when the user asks "what level am I at", "how do I level up", "where am I stuck in life or growth", or wants a personal-growth journey built around awareness, self-honesty, and taking ownership. Uses a seven-stage reflection model (credited below), not a test or a diagnosis. Never sends chat logs, and never sends the assessment itself — only a short anonymous brief the user approves first.
---

# Hypnothera Level-Up Journey

Companion to the `personal-session` skill. This one adds a reflective
check-in in front of it. For the brief JSON, approval gate, MCP tools,
credit costs, failure handling, and handoff link, follow `personal-session`
(Steps 3–5 and "Continuing a journey"). Full tool reference:
https://hypnothera.ai/help/api-and-agents.md

## Where the model comes from

The seven stages below are a plain-language summary of an idea from the X
article "Os 7 Níveis da Realidade" by @Thefishermanm (Dec 2026), which
itself nods to older sources: Plato's cave, Gurdjieff's seven categories of
people as relayed by Ouspensky, Jung, Epictetus and Nietzsche. The stage
descriptions, signs, and journey ideas here are written in our own words.
When you present the model, say it's a reflection lens from that article,
not science, and not a ranking of people. Don't quote the article at length.

## When to use

- The user asks what "level" they are at, how to level up, or where they
  are stuck in their growth.
- The user wants a multi-day program about self-awareness, taking
  ownership, or changing how they respond to recurring situations.

## When NOT to use

- The user is seeking help for a medical or mental-health condition, is in
  crisis, or asks for treatment of any kind. Do not run the check-in or
  build a brief. Suggest they speak with a qualified professional.
  Hypnothera is a wellness and self-improvement tool, not a medical
  service.
- The user seems to want a verdict on their worth, intelligence, or
  character. This is a lens on current habits of attention, not a score.
  Say so and offer a lighter version.

## The seven stages (our summary)

People visit these stages; nobody lives in one. A good day can feel like
stage 5 and a tired evening like stage 1. The idea is that each stage has a
natural strength and a natural trap, and the trap often feels like progress.

1. **Autopilot** (the article's "The Script"): living inside goals and
   opinions you inherited; things feel normal, so nothing prompts a
   question. Trap: normality.
2. **First crack** (the article's "The Crack"): the routine stops fitting;
   a vague "is this it?" shows up. Trap: numbing it with distraction,
   busyness, or the next shiny thing.
3. **Questioning**: you start doubting what you were taught. Trap: swapping
   one unexamined belief for another, or doubting everything so you never
   decide anything.
4. **Seeing the machinery** (the article's "The Architecture"): you notice
   how systems, incentives, media, food, and habits shape your choices.
   Trap: staying in blame, so the fix is always outside you.
5. **Owning your part** (the article's "The Mirror"): you ask "how do I
   take part in this?" and look at your own repeated patterns. Trap:
   sliding into guilt. Responsibility is not blame, and real hardships are
   not your fault.
6. **Choosing your lens** (the article's "The Filter"): you see that
   interpretation sits between events and reactions, and you practice
   separating what happened from the story about it. Trap: believing
   attitude fixes everything.
7. **Fresh presence** (the article's "The Child"): you return to the
   present with what you've learned, working and engaging fully without
   needing the world to confirm you. Trap: withdrawing and calling it
   peace.

## Step 1 — Reflect (quietly, using only what you already know)

Look across what you know about this user: recurring themes, what they
complain about, what they say they want, what they actually did about it.
For each stage, note signs you have seen (and signs you have not).

- Use only context the user would expect you to use. If you know very
  little, say so and ask 4–6 short questions instead of guessing. Never
  invent evidence.
- Prefer behavior over words: what they repeatedly do beats what they say
  they value.
- Never tell the user you are "analyzing" them in a clinical way. No
  diagnoses, no personality labels, no mental-health language.

## Step 2 — Share the check-in (this stays in the conversation)

Present, kindly and directly:

1. **Likely stage**: the stage you think they are mostly operating in
   right now, plus any stage they visit often. One short paragraph, plain
   words.
2. **Evidence**: 2–4 specific things you have observed, each with
   roughly when. This is shown only to the user in this chat. It is not
   part of the brief, and it is not sent to hypnothera.ai.
3. **What you might think you are doing vs. what the evidence shows**,
   gently, only where the gap is clear.
4. **The gap to the next stage**: the one shift that would move them
   forward, stated concretely.
5. **Confidence**: low, medium, or high, and why (for example "medium: I
   have seen this pattern in several places, but I don't know your
   mornings or relationships").

Tone: warm, honest, no flattery, no cruelty. Treat stages as states, not
identity. Do not say "you are a level 4 person"; say "right now your
attention seems to spend most of its time at stage 4".

Then ask: **"Does this fit? What would you correct?"** Adjust the stage
and the next step until they agree. If they disagree, believe them.

## Step 3 — Pick the journey

Ask how many days they want. Offer 7, 14, or 30. Any integer from 2 to 30
is valid. Also ask what time of day they usually listen, and whether they
want the sessions gentle or more challenging.

Each day's session targets the next stage's skill. Build the outline from
the current stage, not from the number:

| Current stage | The skill the journey practices | Session ideas |
|---|---|---|
| 1 Autopilot | Notice what you chose vs. inherited; tolerate a small pause | body-first calm, curiosity about one routine, one small deliberate change |
| 2 First crack | Stay with the unease instead of numbing it | quiet attention, naming the feeling, one screen-free pocket |
| 3 Questioning | Question with method, not just doubt | weighing evidence calmly, tolerating "I don't know yet" |
| 4 Machinery | Move from "who did this to me" to "what is mine to do" | seeing what is in your control, one first small step |
| 5 Owning your part | Own your part without guilt; interrupt a repeated pattern | noticing the moment before the pattern, rehearsing a different response |
| 6 Lens | Separate fact from story; try a second story | calm re-reading of a stressful moment, rehearsal of a steadier reply |
| 7 Presence | Stay present while doing the work | grounded focus, gratitude that is specific, steady mornings |

Shape every journey like this: first days settle the body and build safety;
middle days practice the stage's skill in small, concrete moments; last
days rehearse the new response in real situations and anchor a simple
daily cue. Mention an optional 5–10 minute offline practice per day (a
pause, a note, a walk) in the outline description when it helps. Keep
sessions on relaxation, focus, composure, and a chosen goal. No claims
about outcomes.

Avoid in every journey: content that encourages distrust of everyone,
blaming others, "you attracted this", forced positivity, or anything that
implies the user is broken.

## Step 4 — Build the brief (anonymous, general second person)

Use the handoff JSON from `personal-session` Step 3. Set `source` to the
host you are running in (`claude-code`, `claude-ai`, `codex`, `cursor`,
`gemini-cli`, or similar). The worked example below uses `claude-code`
only as an illustration.

Limits from the API guide (https://hypnothera.ai/help/api-and-agents.md):

- `brief.specific_needs`: required, 2–6 sentences, 20–2000 characters.
- `brief.script_type`: `standard`, `sleep`, `morning`, `nsdr`,
  `lucid_dreaming`, or `visualization`. Omitted means `standard`.
- `brief.style`: `mindfulness`, `classic`, `conversational`,
  `storytelling`, `direct`, `experimental`, `nlp`, `energetic`, `rapid`,
  or `somatic`. Omitted means `mindfulness`.
- `brief.title`: optional, up to 120 characters. It labels the handoff
  preview and names a journey playlist. It does not set the generated
  session title. Do not promise that it will.
- `brief.summary`: optional, up to 500 characters.
- `brief.language`: optional, up to 40 characters, default `english`.
  Unsupported languages return an error. For Arabic, the user creates the
  session on hypnothera.ai so they can choose a dialect.
- `journey.days`: integer 2–30. `journey.outline`: optional, at most 30
  entries, one per day in order. Each entry has `day` (starting at 1),
  `title` (up to 120 characters), `description` (up to 400), and optional
  `directives` (up to 400). Include one entry per day for this skill.

Suggested defaults: `script_type` `visualization` for rehearsal-heavy
journeys, `morning` or `sleep` when the user's listening time suggests it;
`style` `mindfulness` or `somatic` for stages 1–2, `conversational` for
stages 3–6, `mindfulness` for stage 7.

**Hard privacy rules (never break these):**

- The brief must not contain the stage numbers, stage names, the evidence,
  the confidence note, quotes, names, employers, places, health conditions,
  diagnoses, or any identifying detail.
- Chat logs are never sent. The check-in itself is never sent. Only the
  approved brief is.
- Write the goal in general second-person wellness language, for
  example: "You want to catch yourself earlier in familiar situations and
  respond on purpose instead of on autopilot."
- The brief will be sent to hypnothera.ai when the user confirms. Every
  word of it must be safe to share with a third party.

## Step 5 — Approval gate (mandatory), then create

Show the brief in plain language: goal, session type, style, and the day by
day outline. Explain that a script costs 1 credit and audio rendering costs
about 1 additional credit per minute, that a journey creates Day 1 first,
and that later days are created only when the user asks. Ask them to check
their balance. Do not promise that signup credits cover a particular
session. Ask for changes, apply them, show it again, and proceed only on
explicit approval. If the user declines, stop.

Then follow `personal-session` Step 5. In Claude Code the tools are
`mcp__hypnothera__get_account`, `mcp__hypnothera__create_session`,
`mcp__hypnothera__get_session`, `mcp__hypnothera__list_voices`,
`mcp__hypnothera__render_audio`, `mcp__hypnothera__list_journeys`, and
`mcp__hypnothera__continue_journey`. The API guide names those same tools
without the `mcp__hypnothera__` prefix (`get_account`, `create_session`,
and so on). Use whichever name this host exposes.

`create_session` does not take the handoff envelope. Pass the approved
brief fields flat: `specific_needs`, `script_type`, `style`, `summary`,
`language`, and `title` (journey playlist name only), plus `journey_days`
and `journey_outline`. Each outline entry is `title`, `description`, and
optional `directives` only. Drop `day`, `v`, `source`, and the nested
`brief` / `journey` objects. Keep the returned `script_id` and, for a
journey, `collection_id` (that is the `journey_id`).

If the tools exist but need sign-in, follow `personal-session`: run
`/mcp`, select **hypnothera**, and choose **Authenticate**, then retry.
Use the handoff link only when the MCP tools are not available:

`https://hypnothera.ai/from-skill#<base64url-payload>`

The payload is the compact UTF-8 JSON from Step 4, base64url-encoded
(`+`→`-`, `/`→`_`, strip `=`), and it rides in the `#` fragment, never a
query string. A fragment is not encryption. Anyone with the full link can
read the brief; keep it anonymous and do not post the link publicly.

Continue later days with `list_journeys` and `continue_journey`: one day
per request, Premium plan, previous day's script finished. Optional
`notes` are at most 600 characters, in wellness language, with no stage
numbers, evidence, quotes, or identifying details. Never call
`create_session`, `continue_journey`, or `render_audio` again after a
timeout or an uncertain result. Check `get_session` or `list_journeys`
first. On failure, `ok` is false and `message` says why.

## After each day

When the user returns for the next day, ask how the last one went, and
whether their stage read still feels right. If their answers suggest a
different stage, say so in the chat and adjust the next day through
`notes`, still in general wellness language. Offer a re-check after the
journey ends.

## Worked example (illustrative only)

Check-in conclusion the user agreed with: attention mostly at "Seeing the
machinery", with a tendency to explain repeated stalls by outside
constraints. Gap to the next stage: asking what is theirs to do inside
those constraints. Journey: 7 days. That conclusion stays in the chat.
The brief below does not repeat it.

`source` here is `claude-code` only because that is one possible host.
Set it to the host you are actually running in.

```json
{
  "v": 1,
  "source": "claude-code",
  "brief": {
    "specific_needs": "You see clearly what is working against you, and you want to turn that clarity into small actions that are yours. This journey helps you settle your body, notice the moment you reach for an explanation instead of a step, and rehearse taking one small action in familiar situations.",
    "script_type": "visualization",
    "style": "conversational",
    "title": "Mine to Do",
    "summary": "A 7-day journey from seeing the obstacles to owning the next small step",
    "language": "english"
  },
  "journey": {
    "days": 7,
    "outline": [
      { "day": 1, "title": "Settle", "description": "Body-first calm, then notice what feels outside your control and what does not." },
      { "day": 2, "title": "The pause", "description": "Practice catching the moment before a familiar reaction." },
      { "day": 3, "title": "Mine to do", "description": "Sort a stressful situation into what is yours and what is not." },
      { "day": 4, "title": "Without guilt", "description": "Take ownership of your part with kindness, not blame." },
      { "day": 5, "title": "One small step", "description": "Rehearse a single concrete action you can take this week." },
      { "day": 6, "title": "A second story", "description": "Try a steadier reading of a tense moment and rehearse your reply." },
      { "day": 7, "title": "Carry it forward", "description": "Anchor a simple daily cue and look ahead to the week." }
    ]
  }
}
```

Show that to the user in plain language, get approval, then create it.
The matching `create_session` arguments are the brief fields plus
`"journey_days": 7` and a `journey_outline` of the same titles and
descriptions, without `day`.
