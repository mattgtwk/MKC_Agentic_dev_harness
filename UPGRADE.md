# UPGRADE.md: bring a bootstrapped harness up to date

You are an agent in a repository that was bootstrapped from this kit (github.com/mattgtwk/MKC_Agentic_dev_harness). Each version is a git tag, so a kit file as it was at a version is at `https://raw.githubusercontent.com/mattgtwk/MKC_Agentic_dev_harness/v<X.Y.Z>/<path>`, and the newest at `.../main/<path>`. Kit paths under `harness/` land at the repository root, so kit `harness/scripts/harness_lint.py` is your `scripts/harness_lint.py`.

## Procedure

1. Read line 3 of `AGENTS.md`: `harness-constitution vX.Y.Z`. That is your version. A `-local.N` suffix marks a project's own Part A change: your kit version is the part before it. A project may also have bumped it without a suffix, before v1.3.0 asked for one, so confirm the version: at least one file your version's own entry re-copies should match the kit's at that tag and not at the tag before it (v1.0.0 needs no check). If it is not one of the versions below, or no such file matches, ask the person which kit version it came from. No version line means the repository was not bootstrapped from this kit: stop and ask the person.
2. Take every entry below that is newer than your version, oldest first. Tell the person what each one changes and skip one marked *optional* unless its condition holds.
3. Apply each entry's steps. **Re-copy** means: compare your file with the kit's file at your version. If they are the same, replace yours with the kit's newest. If they differ, the project changed it: merge by hand, keeping the project's change. Re-copy each file once per run, even when several entries name it. If the file at your version's tag does not fetch, stop and ask the person; never compare against `main` instead, which would read a project's change as the kit's.
4. Last, Part A of `AGENTS.md` (everything above `## Part B: This repository`). Compare your Part A with the kit's at your version (kit `harness/AGENTS.md`, not the kit's root `AGENTS.md`) and show the person every difference: bootstrap lets a project delete Part A rules, and Part A section 11 lets it amend them. Then replace the span with the kit's newest Part A, carrying over each local change the person keeps. That also sets the version line; if any local change was kept, add `-local.1` to it.
5. Never touch Part B, `docs/memory/` pages, ADRs, sessions or plans, except where an entry says so. A memory page marked `reviewed: true` is changed only with the person's agreement.
6. Opt-in kit skills (`skills/` in the kit) are not versioned with the constitution. If the person wants skills current, run `npx skills update`; it updates every pinned skill, BMAD included, and rewrites `skills-lock.json`, so run it before step 7.
7. Run each entry's Check, then `python scripts/harness_lint.py --doctor --relink` and `python scripts/harness_lint.py` (0 errors).
8. In the session log, list each entry as applied or skipped, with the reason. Branch, commit and push as for any change; it is a tooling change if a script was re-copied.

## v1.6.0 (2026-12-08)

- **Rule.** Skills live in `.agents/skills/` and nowhere else, and a skill holds no memory. The new check `skills-home` refuses a `.claude/skills` or `.agent/skills` that is a real directory (in CI, where the links do not exist, that means a skill was committed there) and a `memory/` folder inside one of the repository's own skills. Part A sections 2 and 7 change, which step 4 carries in. Re-copy `scripts/harness_lint.py`, `docs/memory/README.md` and `docs/HARNESS.md`. This entry may edit skills and records: follow the vendor-folder and skill-memory recipe in step 8 of the kit's `BOOTSTRAP.md`.
- **Rule.** A plan's file name says what it plans and the plan is in the repository before work starts; a host's plan-mode file is a scratch copy. Part A section 4 changes. Re-copy `.agents/skills/harness-plan/SKILL.md`. Enforced by convention.
- **Fix.** `memory-schema` refuses a page whose `name:` differs from its file name (edges resolve by file name); `memory-index` compares the whole of `MEMORY.md`, so a changed description without `--rebuild-index` is caught; `prepush_check.py` names its own path correctly in its banner. Re-copy `scripts/prepush_check.py`, keeping your `SKIP` and `BASE`. This entry may edit records: rename a page or its `name:` so the two agree, then `python scripts/harness_lint.py --rebuild-index`.
- Check: the lint reports `skills-home` PASS and `memory-index` PASS; all three selftests print their OK line.

## v1.5.1 (2026-12-08)

- **Fix.** `_bmad/custom/bmad-architecture.toml` targeted a skill BMAD 7.2 retired, so `--doctor` failed on a fresh bootstrap and its ADR-and-map instruction never ran. Delete the file and re-copy `_bmad/custom/bmad-agent-architect.toml`, whose first principle now carries that instruction.
- **Fix.** BMAD 7.2's unattended build route, `bmad-build-auto`, had no override, so it never asked for `harness-close`. Copy `_bmad/custom/bmad-build-auto.toml`.
- **Fix.** `harness-close` step 12 ran the push checks by hand with stdin open, where they wait for input in an agent's shell. Re-copy `.agents/skills/harness-close/SKILL.md` and `docs/HARNESS.md`.
- Bootstrap only, nothing to apply here: `BOOTSTRAP.md` step 4 lists BMAD 7.2's module questions with recommended answers, step 6 installs the test tools in the CI line, and step 8 pushes the bootstrap commit to `main` before branch protection is applied.
- Check: `python scripts/harness_lint.py --doctor` reports that every `_bmad/custom` override key exists in the installed `customize.toml`; the BMAD setup `--status` JSON shows `custom_unused` empty.

## v1.5.0 (2026-12-06)

- **Rule.** Memory is a typed graph. Every `docs/memory/` page carries a `**Relations:**` line of typed edges (`<predicate> [[page-or-skill]]`, a backticked path or `ADR-NNNN`) from a closed set of eight predicates, and `metadata.type` gains `decision`, `law`, `component`, `experiment` and `procedure`. The new check `memory-graph` refuses an unknown predicate, a target that does not resolve and a page with no edge; `--rebuild-index` also writes `docs/memory/GRAPH.md`. Part A section 7 changes, which step 4 carries in. Re-copy `scripts/harness_lint.py`, `docs/memory/README.md` and `.agents/skills/harness-close/SKILL.md`. This entry edits records: read the new `docs/memory/README.md`, add a `**Relations:**` line to every page (the kit's own `project-where-the-rules-live` gets ``part_of `AGENTS.md`; derived_from ADR-0001``), agree the edges of each `reviewed: true` page with the person, then `python scripts/harness_lint.py --rebuild-index`.
- **Rule.** Skills follow the Agent Skills specification (agentskills.io): `skills-frontmatter` refuses a frontmatter field outside `name`, `description`, `license`, `compatibility`, `metadata`, `allowed-tools` in the repository's own skills (those absent from `skills-lock.json`) and warns for pinned third-party ones. Part A section 2 changes. This entry edits skills: move any other field of your own skills under `metadata`, or delete it.
- **Rule.** The conversation record is swept in at open as well as close, and a resumed Claude or Codex session refreshes its newest copy instead of adding another. Part A section 8 changes. Re-copy `scripts/save_transcript.py`, `.agents/skills/harness-open/SKILL.md`, `docs/sessions/README.md` and `docs/HARNESS.md`. Where `docs/sessions/raw/` already holds several copies of one session, ask the person before deleting all but the newest-stamped one, which is the copy later runs refresh.
- **Fix.** The push guard's selftest used a `.png` as its production binary, so it failed once a project added images to `SKIP` as bootstrap step 6 suggests. Re-copy `scripts/prepush_check.py`, keeping your `SKIP` and `BASE`.
- Check: all three selftests print their OK line (with `HARNESS_BASE` unset); the lint reports `memory-graph` PASS; `docs/memory/GRAPH.md` exists.

## v1.4.0 (2026-11-14)

- **Rule.** `harness-close` step 1 asks the person whether to run an optional adversarial security check; the outcome, or the decline, goes in the commit body as `Security:`. Enforced by convention. Part A section 8 changes, which step 4 carries in. Re-copy `.agents/skills/harness-close/SKILL.md` and `docs/HARNESS.md`.
- **Optional, skip at upgrade.** The check itself: `npx skills add mattgtwk/MKC_Agentic_dev_harness -a codex -s adversarial-security -y`. Close offers to install it the first time the person says yes.
- Check: step 1 of the harness-close skill mentions `adversarial-security`.

## v1.3.0 (2026-10-24)

- **Rule.** A project's own Part A change bumps the version line with a `-local.N` suffix (`v1.3.0-local.1`), so this file can tell it from a kit version. Enforced by convention; `agents-present` accepts the suffix. Part A section 11 changes, which step 4 carries in.
- **Procedure.** A promoted lesson names its evidence, and a lesson whose cause was not isolated is recorded as `- none: confounded: <lesson>`. Why: the push gate checked that a lesson reached its owner, not that it was true. Enforced by convention; the gate does not read the evidence line. Re-copy `.agents/skills/harness-close/SKILL.md` and `docs/sessions/README.md`.
- **Doc.** A memory `description:` names the situation an agent needs the page in. Re-copy `docs/memory/README.md`.
- **Doc.** A code knowledge graph (graphify) is an upgrade path with a trigger; the in-loop hook vs git/CI trade-off is stated; upgrades point here. Re-copy `docs/HARNESS.md`.
- **Optional, projects with a user interface.** The kit's design rulebook: `npx skills add mattgtwk/MKC_Agentic_dev_harness -a codex -s interfaces-design-bible -y`.
- **Optional, projects with client-facing deliverables.** The executive-panel review: `npx skills add mattgtwk/MKC_Agentic_dev_harness -a codex -s open-executive -y`. A project that already carries a hand-copied `open-executive` folder, absent from `skills-lock.json`, asks the person: keep it as it is (unpinned), or move its project-specific rules (jurisdiction, file paths, review order) into Part B, delete the folder and install this one.
- Check: step 6 of the harness-close skill mentions `confounded`; `skills-lock.json` lists each optional skill installed.

## v1.2.0 (2026-10-07)

- **Rule.** A memory page's `description:` is 150 characters or fewer, because it is the `MEMORY.md` index line. Re-copy `scripts/harness_lint.py` and `docs/memory/README.md`. This entry edits records: shorten any longer description, then `python scripts/harness_lint.py --rebuild-index`. The lint has no exemption for `reviewed: true` pages, so agree the shorter wording of each one with the person.
- Check: the lint reports `memory-schema` PASS.

## v1.1.0 (2026-10-04)

- **Rule.** Coverage at close: `--ratchet` keeps line and branch floors and holds the executable lines a change adds to `diff_min_pct`; `harness-close` step 2 runs it.
- **Rule.** The push check `promotions`: every pushed session log has `## Lessons promoted`, and each named owner file is in the change.
- Re-copy `scripts/harness_lint.py`, `.agents/skills/harness-close/SKILL.md`, `docs/sessions/README.md` and `docs/HARNESS.md`. Add `"branch_pct": null` and `"diff_min_pct": 90` to `coverage_baseline.json` if they are missing, keeping your own values.
- Check: `python scripts/harness_lint.py --selftest` prints SELFTEST-OK with `HARNESS_BASE` unset or `origin/main` (any other value can fail), and `--ratchet` runs.

## v1.0.0 (2026-10-03)

The first release.
