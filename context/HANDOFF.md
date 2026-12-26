# Handoff

_Last updated: 2026-12-26 · Claude_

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

## Waiting on user: unsend BOL B2026120148-3 (LIVE, a1-team), 2026-12-26
- Asked: unsend, remove signature, assign to Javier. NOTHING CHANGED YET.
- The app has no unsend. Signatures are locked by trigger `a1_delivery_signatures_no_update`; load is completed + finalized, so `assign_delivery_ticket` refuses it.
- Needs a one-off live DB fix: archive then remove signature and its proof photo record, clear finalized fields, remove unsent load -4 (2 items go back to -3), assign Javier. Asked user to confirm lifting the lock and removing -4.
- No invoice or BOL email exists for -3.

## Open questions
- Remote Control (2026-11-22): DESKTOP-6HDQ0BB shares `Documents`, but cloud sessions aren't offered it (probably needs a Claude app update). Fallback: run the session on the desktop and control it from phone or web.
- Codex hook file format was written from search results, not the official docs (blocked from the cloud session). Verify with `/hooks` in Codex.

## Key decisions & preferences
- Workstation `main` is the one shared branch for handoff notes (2026-12-08). Older session branches were merged into it.
- Test estimate TEST-RMA-1 is also on LIVE (id 1bafd141-a0cf-422c-b73e-bfd539951002), at the user's request. Void any test RMAs and trash the estimate when done.
- RMA photos: "Remove" only takes a photo off the RMA paperwork; the stored file is kept (user, 2026-12-08).
- Git is the sync method between machines; each tool's own data (`~/.claude`, `~/.codex`) is not synced.
