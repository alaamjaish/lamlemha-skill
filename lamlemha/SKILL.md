---
name: lamlemha
description: "لملمها — pack the current conversation into a handoff file in lamlemha-files/ so a fresh conversation can resume the work tomorrow with zero context replay. Use at the END of a long working session that is NOT finished. Triggers: '/lamlemha', 'لملمها', 'لملم المحادثة', 'pack this up', 'wrap this conversation', 'write the handoff', 'save the context so I can continue later'."
argument-hint: "[short-slug]"
allowed-tools: Read, Write, Edit, Glob, Grep, Bash
---

# لملمها — Conversation Handoff

Write ONE file that lets a brand-new agent, in a brand-new conversation, pick up exactly where this one stopped — without re-reading the transcript and without the user re-explaining anything.

This is a **handoff**, not a summary and not a log. The reader is a future agent with zero memory, holding only this file.

## Argument

`$ARGUMENTS[0]` — optional short slug for the filename (lowercase, hyphenated: `hyperframes-zoom-bug`, `offer-pricing-rewrite`).
If missing, derive one from what the session was actually about. Do not ask.

## Where it goes

`{project-root}/lamlemha-files/YYYY-MM-DD-{slug}.md`

- Project root = the root of the current working project (the git repository root, or the folder the session was opened in if it isn't a repo).
- Create `lamlemha-files/` if it doesn't exist.
- If a file with that exact name already exists, this is a **continuation of the same thread** → update it in place (rewrite the state sections, append a new entry under `## Session log`) rather than creating a near-duplicate. Only create a new file when the work is genuinely a different thread.

## What to write

Reconstruct from the actual conversation only. Never invent a decision, a number, a filename, or a next step that wasn't really there. If something is unknown, write `UNKNOWN` and say what would resolve it.

```markdown
# {Human-readable title of the work}

*Handoff written: {YYYY-MM-DD}*
*Status: in progress*

## The one-paragraph catch-up
{5-8 lines. What this work IS, why it's being done, and the state it's in right now.
Written for someone who knows nothing. This section alone should make the next
agent able to hold a conversation about it.}

## Where we got to
{Bullets. The concrete end-state of this session — what is actually done and
verified, and what is half-done. Be specific about "done" vs "written but untested".}

## Decisions made (and why)
{Numbered. Only real commitments the user made, not options discussed.
Each one carries its reason, so the next agent doesn't reopen a settled question.}

## Still open
{Bullets. What remains unfinished, unresolved, or waiting on the user.
Each item concrete enough to be picked up cold.}

## Next step
{The single thing to do first when work resumes. One or two lines. If it depends
on an answer from the user, say exactly what needs asking.}

## Files & places touched
{Paths, with one line each on what changed or what's in them. Include files that
were only READ if they're needed context. Use repo-relative paths.}

## Context the next agent needs
{Anything a fresh agent would otherwise have to rediscover the hard way:
constraints, dead ends already ruled out (and why), external state
(a deploy, a pending API key, a running branch), tool quirks hit during the session,
the user's stated preferences for this specific work.}

## Session log
### [{YYYY-MM-DD}] — session 1
{3-5 lines: what this session covered and what changed by the end of it.}
```

Drop sections that would be genuinely empty rather than filling them with filler. Keep `The one-paragraph catch-up`, `Where we got to`, `Still open`, and `Next step` always.

## How to resume from one of these

When the user opens a new conversation and points at a file in `lamlemha-files/` (or says "كمل من وين وقفنا" / "continue from the handoff"): read that file first, then read the files it lists under **Files & places touched**, then start from **Next step**. Do not re-derive what's under **Decisions made** — those are settled.

## Rules

- Show the user the file content in the response, then write it. No approval gate — they ran the command to end the session, so don't stall them with a question.
- Write it **only** into `lamlemha-files/`. This skill touches nothing else — not `CLAUDE.md`, not `README.md`, not any log, not any other file in the project.
- Date-stamp the top line `[YYYY-MM-DD]`.
- No emotional processing, no narration of the conversation's twists, no "we then tried X and it failed" storytelling — unless the failure is a dead end the next agent must not repeat, in which case it belongs under **Context the next agent needs**.
- Never fabricate. Anything you can't point to in this conversation does not go in the file.
