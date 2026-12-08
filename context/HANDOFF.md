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
- Branch `claude/rma-return-photos` (commit 3cd4cec) adds photos of returned items to an RMA, printed from page 2 of the RMA paperwork.
- Migration `20261208120000_a1_rma_photos.sql` is APPLIED to test (ledger 20261208123707) and live (ledger 20261208123808). Record this in the shared Jarvis context on the desktop.
- GitHub Branch checks passed on 3cd4cec (run 48062264137).
- NOT published yet: the cloud session was blocked from pushing to main. Next step: from the desktop, `git fetch github`, then `git push github 3cd4cec:main` (or merge the branch), and watch Deploy production.

## Open questions
- RMA photos: user asked for a delete option. "Remove" already exists (it hides the photo and keeps the file). Waiting to hear whether deletion should be permanent and whether to rename the button "Delete" with a confirm step.
- Codex hook file format was written from search results, not the official docs (blocked from the cloud session). Verify with `/hooks` in Codex.

## Key decisions & preferences
- Git is the sync method between machines; each tool's own data (`~/.claude`, `~/.codex`) is not synced.
