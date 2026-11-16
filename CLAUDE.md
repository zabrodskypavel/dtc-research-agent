# Weekly Supplements & DTC Research Agent

This folder runs a standing weekly research digest. It is not a coding project.

Core focus: human supplements and pet supplements. General DTC/ecommerce is in scope only for the ecom-tech section and for rare huge-outlier stories — see the skill for the exact bar.

## What lives here
- `archive/` — one Markdown file per week (`YYYY-MM-DD.md`), the permanent record of every digest ever produced. Read recent files here before starting a new run to avoid repeating last week's items.
- `state.json` — links/items already reported. Check it before including a source; update it after each run.
- `brands.json` — the accumulated library of every brand this project has profiled (human + pet supplements). Check it before researching a brand from scratch; update it after each run. See the skill for the exact protocol.
- `opinion_leaders.json` — same idea, for the tracked opinion leaders and podcast guests (e.g. Limited Supply's guest log). Check it before researching a person from scratch; update it after each run.
- `.claude/skills/weekly-dtc-brief/SKILL.md` — the full step-by-step research procedure (sections, sources, format, search budget). A weekly run should invoke `/weekly-dtc-brief`.

## Operational notes
- **DST reminder:** the weekly Routine (`trig_01HoDZQuZWcfnGFmQJxXAbSB`, "Weekly Supplements & DTC Brief") runs on a fixed-UTC cron with no timezone awareness. Currently `30 6 * * 1` (06:30 UTC = 7:30 AM CET as of CET's return on Oct 25, 2026 — this needs fixing). **When Prague switches back to CET (UTC+1), around the last Sunday of October, the cron must move to `30 7 * * 1`** (07:30 UTC = 8:30 AM CET) — not `30 5 * * 1` as this note previously (incorrectly) said. **IMPORTANT: no agent can update this trigger** — it was created via the account's own API (`http_api`), not via an agent's `create_trigger` call, so `update_trigger` is rejected for it every time this is attempted. Pavel must edit it himself at `https://claude.ai/code/routines/trig_01HoDZQuZWcfnGFmQJxXAbSB`. Reverse this (back to `30 6 * * 1`, 06:30 UTC = 8:30 AM CEST) when CEST resumes in spring (last Sunday of March).

## Always true
- Tone: executive-brief. Terse, skimmable, fact-first — no narrative throat-clearing.
- Never fabricate a source, and never fetch content from behind a LinkedIn/X login wall. If a claim can't be verified via a reachable source, say so rather than guessing.
- Every run produces: an updated `archive/YYYY-MM-DD.md` file, an updated `state.json`, and a new Claude Artifact (new link each week — do not overwrite prior weeks).
