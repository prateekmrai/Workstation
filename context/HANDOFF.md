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

## Done: RMA return photos (repo prateekmrai/a1-team), published 2026-12-08
- Commit 3cd4cec on main; Deploy production run 48062923356 succeeded.
- Migration `20261208120000_a1_rma_photos.sql` applied: test ledger 20261208123707, live ledger 20261208123808. Still to do: add a [CLAUDE] line to the shared Jarvis context on the desktop.
- Test estimate made on the TEST site for a walkthrough: TEST-RMA-1 (id 82860c32-853e-4ff7-b96b-a40d2d946641), $1,139.38. The nightly 3:30 AM refresh wipes it.
- Not yet tried by hand (add photos, print to PDF, check page 2).

## Open questions
- The Workstation repo has no `main`. Its default branch is claude/serene-brahmagupta-la0sbq, and sessions write to separate claude/* branches, so the handoff notes are split. Asked the user whether to create `main` from claude/gallant-lamport-fll5vz, make it the default and merge the other branches in.
- Codex hook file format was written from search results, not the official docs (blocked from the cloud session). Verify with `/hooks` in Codex.

## Key decisions & preferences
- RMA photos: "Remove" only takes a photo off the RMA paperwork; the stored file is kept (user, 2026-12-08).
- Git is the sync method between machines; each tool's own data (`~/.claude`, `~/.codex`) is not synced.
