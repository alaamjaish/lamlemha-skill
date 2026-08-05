# لملمها · lamlemha

A Claude Code skill that **packs an unfinished conversation into a single handoff file**, so you can close the session and pick the work back up tomorrow — in a brand-new conversation — without replaying any context.

Not a summary. Not a log. A handoff written for a future agent that has zero memory and holds only this one file.

---

## The problem it solves

You work with an agent for three hours. The context is full of decisions, dead ends, half-finished files, and things you figured out the hard way. Then the session ends.

Tomorrow you open a fresh conversation and spend twenty minutes re-explaining — or worse, the new agent re-opens a question you already settled and re-walks a dead end you already ruled out.

`لملمها` writes the file that makes that unnecessary.

---

## Install

Copy the `lamlemha/` folder into your skills directory.

**Personal (available in every project):**

```bash
git clone https://github.com/alaamjaish/lamlemha-skill.git
cp -r lamlemha-skill/lamlemha ~/.claude/skills/
```

**Project-only (checked into one repo, shared with your team):**

```bash
git clone https://github.com/alaamjaish/lamlemha-skill.git
cp -r lamlemha-skill/lamlemha /path/to/your-project/.claude/skills/
```

The final layout must be:

```
~/.claude/skills/lamlemha/SKILL.md          # personal
<project>/.claude/skills/lamlemha/SKILL.md  # project
```

Restart Claude Code (or start a new session) and it will pick the skill up.

---

## Use

At the end of a long session that is **not** finished:

```
/lamlemha
```

Or just say it — the skill also fires on `لملمها`, `لملم المحادثة`, "pack this up", "wrap this conversation", "write the handoff", "save the context so I can continue later".

Optionally pass a slug for the filename:

```
/lamlemha offer-pricing-rewrite
```

It writes one file:

```
<project-root>/lamlemha-files/YYYY-MM-DD-<slug>.md
```

Nothing else in your project is touched.

### Resuming

Next day, in a **fresh** conversation, point at the file:

```
continue from lamlemha-files/2026-08-05-offer-pricing-rewrite.md
```

or just `كمل من وين وقفنا`. The agent reads the handoff, reads the files it lists, and starts from the **Next step** section. Settled decisions don't get re-litigated.

If you run `/lamlemha` again on the same thread the same day, it updates the existing file in place and appends to its session log instead of creating a near-duplicate.

---

## What's in the handoff file

| Section | What it carries |
|---|---|
| **The one-paragraph catch-up** | What the work is and why, written for someone who knows nothing |
| **Where we got to** | Concrete end state — what's done and verified vs. written but untested |
| **Decisions made (and why)** | Real commitments only, each with its reason, so they don't get reopened |
| **Still open** | Unfinished or waiting on you, each concrete enough to pick up cold |
| **Next step** | The single thing to do first when work resumes |
| **Files & places touched** | Paths + one line each, including read-only context files |
| **Context the next agent needs** | Dead ends already ruled out, external state, tool quirks, your stated preferences |
| **Session log** | Dated entry per session on the thread |

Empty sections get dropped rather than padded.

---

## Design rules baked in

- **Never fabricates.** Anything not pointable-to in the actual conversation doesn't go in the file.
- **Writes exactly one file**, only inside `lamlemha-files/`. No side edits to your `CLAUDE.md`, your logs, or anything else.
- **No approval gate.** You ran the command to end the session — it shows you the content and writes it, it doesn't stall you with a confirmation question.
- **No storytelling.** Failures only appear when they're a dead end the next agent must not repeat.

---

## License

MIT — see [LICENSE](LICENSE).
