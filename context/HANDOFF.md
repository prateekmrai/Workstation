# Handoff

_Last updated: 2026-12-08 · Claude_

## Current goal
Share files and conversation context between Claude Code and Codex across the desktop and laptop.

## Done
- Created `AGENTS.md` (read by Codex) and `CLAUDE.md` (imports it for Claude Code).
- Created `context/HANDOFF.md` (current state) and `context/LOG.md` (history).
- Added automatic sync: `scripts/context-sync.sh`, called by hooks in `.claude/settings.json` and `.codex/hooks.json` (session start: pull + load context; end of turn: update handoff, commit, push).

## Next steps
- Clone this repo on both the desktop and the laptop, then open Claude Code and Codex from that folder.
- Try it: in one tool, say "handoff"; in the other, start a session and check that it picks up.

## In progress: RMA return photos (repo prateekmrai/a1-team)
- Branch `claude/rma-return-photos` is pushed. It adds photos of returned items to an RMA, printed from page 2 of the RMA paperwork.
- Migration `supabase/migrations/20261208120000_a1_rma_photos.sql` is NOT applied yet. Apply it to the test project, then live, before merging to main.
- Not yet run: browser test, GitHub Branch checks. Typecheck passes. The migration was tested on a local Postgres.
- Live and test storage access rules checked: identical, so the migration fits both. Waiting on the user to approve applying it (test, then live) and merging to main.

## Open questions
- Codex hook file format was written from search results, not the official docs (blocked from the cloud session). Verify with `/hooks` in Codex.

## Key decisions & preferences
- Git is the sync method between machines; each tool's own data (`~/.claude`, `~/.codex`) is not synced.
