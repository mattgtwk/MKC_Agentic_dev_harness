# Plan (feature): skills live in one place, plans carry real names (v1.6.0)

Status: done 2026-12-08. Departures: none.

Acceptance criteria: a repository that keeps a skill in a vendor folder, or lessons inside a skill folder, fails the default lint with a message that says what to do; the plan skill tells an agent to give a plan a descriptive name and to keep it in the repository even when the host has its own plan mode; an agent migrating an older repository finds the recipe in `BOOTSTRAP.md` and `UPGRADE.md`.

Surface: `harness/scripts/harness_lint.py`, `harness/scripts/prepush_check.py`, `harness/AGENTS.md`, `harness/.agents/skills/harness-plan/SKILL.md`, `harness/docs/memory/README.md`, `harness/docs/HARNESS.md`, `BOOTSTRAP.md`, `UPGRADE.md`, this plan, the session log.

Design: one new check, `skills-home`, inside `check_skills`: a `.claude/skills` or `.agent/skills` that exists and does not resolve to `.agents/skills` is an error (no git call needed: in CI the links do not exist, so a real directory there means a committed skill), and so is a `memory/` folder inside a skill that is not pinned in `skills-lock.json`. Two small fixes ride along because they were found in the same comparison: `memory-schema` checks `name:` against the file name, and `memory-index` compares the whole index text. No new dependency, no new file under `harness/`.

Test plan: unit: four new selftest cases (skill kept in a vendor folder, memory folder inside a skill, name differs from file, description changed without a rebuild). e2e: n/a, the kit's gate is its three selftests.

Architecture map delta: no. ADR: no (the rule extends section 2 and section 7; it does not reverse a decision).

Cross-repo impact: the gems_to_bundles project was migrated first (56 skills moved to `.agents/skills`, mirror script and hook deleted, 77 skill-memory pages mapped into `docs/memory`); the recipe in `BOOTSTRAP.md` step 8 is what was done there.

Open questions: none.

BACKLOG (feedback from comparing the kit with gems_to_bundles on 2026-12-08; written down, not fixed here):

- `save_transcript.py` copies raw transcripts into a tracked folder and `secrets-scan` knows six token shapes. A session cookie or a named secret has no shape. An earlier import of transcripts in gems_to_bundles needed a scrub of 755 files (40 known cookies, about 125,000 named-secret hits). Recommended: a scrub step before the copy is staged, or `docs/sessions/raw/` ignored until scrubbed.
- A flat `MEMORY.md` does not scale: at 164 pages the index in gems_to_bundles was 31.7 KB, over the 32 KB always-loaded budget by itself. The upgrade path built there: a `tree:` field (closed roots, checked branches), `MEMORY.md` as a trunk of roots and branches with counts (962 bytes), one generated `INDEX-<root>.md` per root, `GRAPH.md` unchanged. Recommended trigger: the index passes 8 KB.
- `skills-lock` passes when `skills-lock.json` merely exists; it does not check that each third-party skill is listed (B1 of the graphify research note, still open).
- `trailers` checks `Review:` and `Tests:` but not `Security:`, which Part A section 8 asks for.
- `memory-authority` resolves paths with a plain `exists()`, so case is not checked; edge targets use `exists_exact`.
- One script can serve both the vendor hook and the git hook: gems_to_bundles runs `close_routine.py` from Claude's Stop hook and `close_routine.py --precommit` from `.githooks/pre-commit`, with the session-only checks left out of the second.
