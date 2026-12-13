---
name: rewire-loops-journey
description: Spot up to three repeating habit loops (trigger, routine, reward, cost) from what this agent already knows about the user, then turn them into a 7-, 14-, or 30-day Hypnothera journey that practices a replacement loop, paired with tiny daily exercises. Use when the user asks about bad habits, patterns they keep repeating, "rewiring" their brain or habits, a 30-day reset, or a neuroplasticity-style plan. A wellness and habit-change frame, not treatment or a diagnosis. Never sends chat logs, and never sends the loop analysis itself — only a short anonymous brief the user approves first.
---

# Hypnothera Rewire-Loops Journey

Companion to the `personal-session` skill. This one adds a habit-loop
check-in and a daily-practice plan in front of it. For the brief JSON,
approval gate, MCP tools, credit costs, failure handling, and handoff
link, follow `personal-session` (Steps 3–5 and "Continuing a journey").
Full tool reference: https://hypnothera.ai/help/api-and-agents.md

## Where the ideas come from

The plan paraphrases the practical advice in the X article
"Neuroplasticity: How Repetition Quietly Decides Who You Become" by
@alexeixbt (Aug 2026), which popularizes research such as Hebb's "cells
that fire together wire together", plus public talks by Huberman and Boyd.
Write the plan in your own words, don't quote the article at length, and
present the ideas as a motivating frame, not settled clinical science.
Some of the popular claims (for example about a specific brain region
growing from doing hard things) are simplified; don't repeat them as
facts, and make no brain-change claims for Hypnothera sessions.

The ideas we use:

- Repeated behavior becomes easier and more automatic, for helpful and
  unhelpful habits alike.
- Short, frequent practice beats rare marathons.
- Doing the slightly uncomfortable thing on purpose is how a new habit
  gets built.
- Moving first and practicing right after, and protecting sleep, support
  learning.
- Catching a loop and redirecting it, even imperfectly, weakens it over
  time.
- Old patterns take proportionally longer to change; expect weeks, not a
  single motivated day.

## When to use

- The user wants to break a repeating pattern, "rewire" a habit, or
  follow a structured 7-, 14-, or 30-day reset.
- The user asks what loops they keep repeating without noticing.

## When NOT to use

- The user is seeking help for a medical or mental-health condition,
  addiction, an eating disorder, or self-harm, is in crisis, or asks for
  treatment of any kind. Do not run the check-in or build a brief.
  Suggest they speak with a qualified professional. Hypnothera is a
  wellness and self-improvement tool, not a medical service.
- The pattern the user wants help with is mainly a clinical issue (for
  example compulsions, severe anxiety, or substance use). Offer
  professional support instead of a loop plan.

## Step 1 — Reflect (using only what you already know)

Look for behaviors that repeat across time, not one-off events. For each
candidate loop, try to fill in:

- **Trigger**: what usually sets it off (a feeling, a time, a situation).
- **Routine**: what they do.
- **Reward**: what it gives them in the moment.
- **Cost**: what it takes from them over time.

Only keep a loop if you can point to at least two separate observations.
Rank by how much it costs them. Choose at most three. If you do not know
enough, say so and ask 4–6 short questions rather than guessing. Use only
context the user would expect you to use. Never invent evidence.

Common loops to test, not to assume: restarting something new when the
current thing gets hard or boring; preparing and planning instead of
putting something out; scrolling or switching tasks when friction shows
up; rehearsing worst cases at night; saying yes then avoiding; working
late then skipping recovery. Name each loop in the user's own situation,
in neutral words.

## Step 2 — Share the check-in (this stays in the conversation)

For each loop:

1. A plain name (for example "Restart when it stalls").
2. Trigger, routine, reward, cost.
3. Evidence: 2–3 specific observations, each with roughly when. Shown only
   in this chat. It is not part of the brief, and it is not sent to
   hypnothera.ai.
4. Replacement loop: the same trigger, a different routine that is small,
   specific, and still gives a reward (for example "when I feel the urge to
   start something new, write it on a later list and spend 15 minutes on
   the stalled thing").
5. Confidence: low, medium, or high, and why.

Tone: kind and direct, no diagnosing, no labels for who they are. Say "this
loop seems to run in these situations", not "you are someone who...".
Acknowledge the reward; the loop exists because it works in the short run.

Then ask: **"Do these three feel true? What would you change or swap?"**
Adjust until they agree. If they disagree, believe them. Let them pick
which loop(s) to focus on; one loop is fine.

## Step 3 — The daily practice (kept in chat, not in the brief)

Pair each day's session with one tiny exercise, 10–20 minutes at most,
that fits their life. Ask how many days they want. Offer 7, 14, or 30.
Any integer from 2 to 30 is valid. Scale the phases below to that length.
On a 7-day journey a phase may be one or two days, as in the worked
example.

- **Notice (first quarter)**: tally each time the loop starts, name it,
  and do one 10-minute step on the thing they actually want.
- **Replace (second quarter)**: run the replacement loop at the trigger.
  Do the slightly uncomfortable thing first, before any planning or
  setup.
- **Stress-test (third quarter)**: practice during travel, busy days, or
  tired days with a "minimum version" (one tally plus one small action).
- **Make it automatic (last quarter)**: same routine, plus a 5-minute
  evening review of which loop showed up and whether they redirected it.

Add: an optional few minutes of brisk movement before practice, and a
protected sleep window. One weekly checkpoint (count the loop tallies and
the replacement actions) and one simple metric per loop, kept in a note
the user owns. Ask about upcoming trips or busy weeks first and plan a
lighter version for those days. Never shame a missed day: the rule is
"never miss twice".

The exercise plan stays in the chat. A one-line reminder may appear in
that day's outline description. The tally log, project names, and the
evidence do not go in the brief.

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

Each day's session targets the loop work for that phase of the plan:
body-first calm and noticing in the first days, rehearsing the replacement
response at the trigger in the middle, rehearsing it on hard days later,
anchoring a daily cue at the end. Put a one-line version of that day's
exercise in the outline description when it helps.

Suggested defaults: `script_type` `visualization` for rehearsing the
replacement response, `morning` for setting the day's first step, `sleep`
for wind-down days; `style` `mindfulness`, `somatic`, or
`conversational`.

**Hard privacy rules (never break these):**

- The brief must not contain the evidence, the confidence notes, the
  words "bad loop" about the user, quotes, names, employers, projects,
  places, health conditions, diagnoses, or any identifying detail.
- Chat logs are never sent. The loop analysis itself is never sent. Only
  the approved brief is.
- Describe the loops generically, in second-person wellness language, for
  example: "When a task gets hard or dull, the pull to start something
  fresh shows up. You want to pause, take one small step on what's in front
  of you, and notice the urge pass."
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
`notes` are at most 600 characters, in wellness language, about how the
last day went. Never put identifying details, evidence, or the loop
analysis in `notes`. Never call `create_session`, `continue_journey`, or
`render_audio` again after a timeout or an uncertain result. Check
`get_session` or `list_journeys` first. On failure, `ok` is false and
`message` says why.

## After each day

Ask how the exercise went and whether the loop showed up. If a day was
missed, resume rather than restart. At the weekly checkpoint, compare the
tallies in the chat and offer to adjust the next days through `notes`,
still in general wellness language. When the journey ends, offer a
re-check and let the user decide whether to continue with another loop.

## Worked example (illustrative only)

Loop the user agreed to work on: starting something new whenever the
current thing gets hard or dull. Replacement: write the idea on a "later"
list, then spend 15 minutes on the stalled thing. Journey: 7 days. That
analysis stays in the chat. The brief below does not repeat the evidence.

`source` here is `claude-code` only because that is one possible host.
Set it to the host you are actually running in.

```json
{
  "v": 1,
  "source": "claude-code",
  "brief": {
    "specific_needs": "When something gets hard or dull, the pull to start something fresh shows up. You want to notice that pull, set the new idea aside for later, and give a few minutes to the thing in front of you. This journey settles your body, helps you catch the urge earlier, and rehearses a calm, small first step.",
    "script_type": "visualization",
    "style": "mindfulness",
    "title": "Stay With It",
    "summary": "A 7-day journey to notice the urge to start over and take one small step instead",
    "language": "english"
  },
  "journey": {
    "days": 7,
    "outline": [
      { "day": 1, "title": "Settle in", "description": "Body-first calm. Today's practice: notice the urge once and just name it." },
      { "day": 2, "title": "Catch the pull", "description": "Rehearse noticing the moment the urge begins. Tally it in a note." },
      { "day": 3, "title": "Set it aside", "description": "Practice writing the new idea on a later list and breathing out." },
      { "day": 4, "title": "Ten minutes", "description": "Rehearse giving ten calm minutes to the thing in front of you." },
      { "day": 5, "title": "Slightly uncomfortable", "description": "Practice starting the less comfortable step first, before any planning." },
      { "day": 6, "title": "A tired day", "description": "Rehearse a minimum version for low-energy days: one tally, one small action." },
      { "day": 7, "title": "Checkpoint", "description": "Review the week kindly and choose what to adjust." }
    ]
  }
}
```

Show that to the user in plain language, get approval, then create it.
The matching `create_session` arguments are the brief fields plus
`"journey_days": 7` and a `journey_outline` of the same titles and
descriptions, without `day`.
