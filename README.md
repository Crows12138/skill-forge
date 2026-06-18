# skill-forge

[English](./README.md) · [简体中文](./README.zh-CN.md)

> A meta-skill: turn "I want a skill that does XX" into a real skill that actually passes its verification.

## What it is

`skill-forge` is a skill for [Claude Code](https://claude.com/claude-code). It runs a **verification-driven** loop:

1. Receive a one-line need from the user
2. Draft a requirement doc (with an *agent-decidable* verification method)
3. User reviews → locks
4. Autonomously search prior work + read official docs + write code; only stops when verification passes
5. Distill the working operations into a new skill
6. Run independent subagents N times back-to-back to verify; only ships if all pass

skill-forge itself is just a [`SKILL.md`](./SKILL.md) plus a [`templates/requirement.md`](./templates/requirement.md). Claude Code reads these two files and runs the flow.

## Install

```bash
git clone https://github.com/Crows12138/skill-forge.git ~/.claude/skills/skill-forge
```

skill-forge will show up in your skill list starting from the next session.

## Use

Open Claude Code and tell it:

> I want to build a conventional commits linting skill

Or invoke the slash command:

> /skill-forge build me a PDF-to-markdown skill

Claude Code then walks through the 7-step flow in SKILL.md: applicability check, requirement drafting, your review, autonomous implementation, then N rounds of subagent verification. **It only asks you at two explicit points** (step 3 — requirement review; step 5 — install location); everything else runs unattended.

## Core hard constraints

skill-forge is designed to make these things impossible:

1. **The verification method must be agent-decidable** — script exit codes, file diffs, output containing a specific string, or subagent scoring against a rubric all qualify; pure subjective vibe checks do not
2. **Passing verification is the only loop-exit condition** — no "tried many times, close enough" wrap-ups allowed
3. **No user questions during the implementation loop** — the only escape hatch is to step back and propose revising the requirement doc
4. **Any skill modification must be preceded by a "root-cause hypothesis" paragraph** — no patch-style if-else additions or defensive prompt padding to scrape past verification
5. **Every output must trace back to a specific line of the requirement doc** — no "while I'm at it" optimizations beyond the locked scope

Violating any of these counts as skill-forge failing itself.

## Flow overview

| Step | What happens |
| --- | --- |
| 0 | Applicability screening (not every request belongs in a skill) |
| 1 | Receive request |
| 2 | Draft requirement doc (using [`templates/requirement.md`](./templates/requirement.md)) |
| 3 | User reviews → locks |
| 4 | Implementation loop (search prior work + read official docs + write + verify, no user questions) |
| 5 | Write the new skill's SKILL.md |
| 6 | Subagent verification, N rounds in a row (any failure requires root-cause analysis before any change) |
| 7 | Deliver |

Full flow, per-step detail, and subagent conventions are in [`SKILL.md`](./SKILL.md).

## License

[MIT](./LICENSE)
