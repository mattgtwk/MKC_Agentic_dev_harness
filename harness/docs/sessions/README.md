# Sessions

The conversation record of this repository (`AGENTS.md` Part A, section 8). Nothing of record lives only in a vendor's home folder.

## Session log: `docs/sessions/session_<YYMMDDhhmm>.md`

Written by `harness-close` step 8, in full sentences, from this shape:

```
# Session <YYYY-MM-DD HH:MM> - <headline>

**Type:** <feature|bugfix|refactor|hotfix|maintenance>. **Branch:** <name>. **Work item:** <id or none>.

## Summary of actions
## Decisions, and where each was recorded
## Commands and tests run (command -> summary line)
## Gates (lint, prepush, ratchet: outcome)
## Lessons promoted
- <kind> -> <owner path>        kind: rule | repo fact | invariant | procedure | decision | pointer
  evidence: <the test that went red then green, the incident, or the session-log line>
- none: <reason>                when nothing outlives the session
- none: confounded: <lesson>    when the cause was not isolated
## Next steps
```

When a push changes source or tooling, the push gate (`promotions`) requires the `## Lessons promoted` section in every session log it pushes, and refuses a named owner path that the push does not change or text after the owner path on the bullet line. It does not read the evidence line; that is convention.

## Raw transcripts: `docs/sessions/raw/<host>/<YYMMDDhhmm>-<file>`

Copied by `python scripts/save_transcript.py` from the Claude Code, Codex, Gemini CLI and Antigravity folders at `harness-open` step 1 (which sweeps in a session that ended without closing) and `harness-close` step 9. A Claude or Codex transcript has one copy per session: when the session resumes, its newest copy is refreshed under the name it already has. Other hosts reuse file names across conversations, so each change is a new stamped copy. Cursor has no file export; note it in the session log. Transcripts are committed as they are. `secrets-scan` runs over them; a hit blocks the commit until the secret is removed at its source and rotated.
