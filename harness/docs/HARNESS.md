# How this harness works

One page. The rules are in `AGENTS.md` Part A; this explains the shape so a newcomer can hold it in their head.

## The loop

`harness-open` reads the memory index, the architecture map and `NEXT-STEPS.md`, runs the lint, and prints where you are. `harness-plan` produces a plan in a fixed shape (acceptance criteria, Surface, design, test plan, map and ADR decisions) through three stances in order: the BMAD product-manager persona asks why before what, `ponytail` asks whether each piece needs to exist, `grill-me` interrogates anything irreversible. You implement. `harness-close` proves it (self-review gate, tests, verify and stop), records it (session log, transcript, ADRs, map, NEXT-STEPS) and promotes every lesson to its owner file. Work bigger than a story goes through the BMAD skills first (brief, PRD, architecture, tickets).

## Where things live

| Kind | Home | Kept honest by |
|---|---|---|
| Rule | `AGENTS.md` Part A | `rule-enforcement` |
| Repo fact | `AGENTS.md` Part B | `claims` |
| Invariant | `docs/ARCHITECTURE.md` | `architecture-map`, `claims` |
| Procedure | `.agents/skills/<name>/SKILL.md` | `skills-frontmatter` |
| Decision | `docs/adr/` + register | `adr-register` |
| Pointer (a node in the memory graph) | `docs/memory/` | `memory-*`, including `memory-graph` |
| Session record | `docs/sessions/` | `session-log` |
| Approved plan | `docs/plans/` | `harness-close` |

## Enforcement, in layers

1. **Git hooks** (`.githooks/`, armed by `git config core.hooksPath .githooks`): pre-commit runs the lint in under a second; pre-push adds the commit-range checks (declared Surface, one kind, `Tests:` and `Review:` trailers, a session log with its `## Lessons promoted` list whose owner files are in the change) and the declared-surface guard. Both are shell plus stdlib Python, so every agent and every human gets the same gate.
2. **CI** (`.github/workflows/harness-gates.yml`): the same lint, the test suite, and the coverage ratchet (line and branch floors that only rise, plus a minimum on the executable lines a change adds), on every push and pull request. Branch protection on `main` makes it binding; that is the one manual step in bootstrap.
3. **Skills**: the open/plan/close procedures. They make the loop fast and legible; they are not the guarantee.
4. **Vendor hooks**: none shipped. If you add a Claude Stop hook that runs the lint, it is a convenience over the same script. An in-loop hook catches a problem at the turn and git or CI catch it at the commit; the kit keeps the lever every agent shares.

A check that could not run reports WARN, never PASS.

## The three libraries

| Library | Job | How it is bound to the harness |
|---|---|---|
| BMAD | what the work is: personas, brief, PRD, architecture, stories, build, review, retro | overrides in `_bmad/custom/*.toml` make the PM, architect and dev personas read `AGENTS.md`, the map and the memory index at activation, and make the build (both routes), review and retro workflows ask for `harness-close` on completion and the architect write an ADR and update the map for each structural decision; `--doctor` verifies every override key against the installed `customize.toml`; `bmad-project-context` writes repo facts into Part B between fences |
| ponytail | what gets built: the laziest solution that works | the second planning stance; a rule in Part A section 4 |
| caveman | how it is said and how much is read | voice on by default (rule in Part A section 5); `caveman-compress` for prose files; the proxy is optional per machine |

None is forked. Each is installed by `npx skills add` into `.agents/skills/` and pinned in `skills-lock.json`. Two opt-in skills come from the kit itself and install the same way (step 4 of the kit's `BOOTSTRAP.md`): `interfaces-design-bible` for a project with a user interface, `open-executive` for one that ships client deliverables. A third, `adversarial-security`, is offered by `harness-close` step 1 and runs when the person asks.

## Token budget

The always-loaded set (`AGENTS.md`, the two adapters, `docs/memory/MEMORY.md`) is capped at 32 KB by `context-budget`; `AGENTS.md` alone at 24 KB (Codex's project document cap is 32 KiB). Skills load on demand and are capped at 15 KB each; memory pages at 800 bytes. That budget is the primary token control.

Caveman's own `docs/HONEST-NUMBERS.md` reports: the plain caveman voice saves about 3% of output tokens at the median against an "answer concisely" control and ultracave about 35%; the skill saves 0% of input tokens; `caveman-compress` cut memory files by about 46% in its fixtures; the local proxy plus skill cut input tokens by 33.2% over 54 runs. Treat the voice as a cheap extra, the compress as optional for prose, and the proxy as a per-machine choice.

## Memory is a graph

`docs/memory/` is an ontology, not a pile of notes. Every page is a node with a type from a closed set (decision, law, component, experiment, procedure, feedback, user, project, reference) and a `**Relations:**` line of typed edges from a closed set of eight predicates (`supersedes`, `derived_from`, `constrains`, `implements`, `depends_on`, `part_of`, `verified_by`, `related`) to other pages, skills, repository paths and ADRs. `memory-graph` refuses an unknown predicate, a target that does not resolve and a page with no edge; `--rebuild-index` writes `docs/memory/GRAPH.md`, each node with its edges and computed backlinks, so an agent follows relations instead of grepping. The vocabulary is small and closed on purpose: free-form relation names fragment, and at this size plain files with checked links do as well as a graph database. Stored inverse edges, validity dates, embeddings and automatic linking are deliberately not built.

## Skills are standard Agent Skills

A skill is a directory with a `SKILL.md` that follows the open specification at agentskills.io: frontmatter limited to `name`, `description`, `license`, `compatibility`, `metadata` and `allowed-tools`, with detail in `references/`, code in `scripts/` and templates in `assets/`. `skills-frontmatter` refuses any other field in the repository's own skills and warns for pinned third-party ones, so a skill written with one agent loads in all of them. `skills-home` refuses a skill kept in a vendor folder (`.claude/skills`, `.agent/skills` as real directories) and a `memory/` folder inside a skill: lessons are pages in the memory graph.

## The conversation record

Every session starts and ends with a run of `python scripts/save_transcript.py` (`harness-open` step 1, `harness-close` step 9) and ends with `docs/sessions/session_<YYMMDDhhmm>.md`. The script copies this project's raw transcripts out of the vendor folders (Claude, Codex, Gemini CLI, Antigravity) into `docs/sessions/raw/<host>/`: one file per Claude or Codex session, refreshed when the session resumes, and a stamped copy per change for hosts whose file names do not identify a session; the run at open sweeps in any session that ended without closing. Cursor has no file export. Nothing of record lives only in a vendor's home folder. `secrets-scan` runs over the copies.

## Agent compatibility, honestly

| Agent | Reads `AGENTS.md` | Sees `.agents/skills/` | Note |
|---|---|---|---|
| Codex | natively | natively | plain text, no imports; 32 KiB cap |
| Claude Code | natively (recent) or via `CLAUDE.md` import | via the `.claude/skills` junction | does not read `.agents/skills/` itself |
| Gemini CLI | via `GEMINI.md` import | natively | |
| Cursor | natively | natively (and `.claude/skills`, so a skill may list twice on one machine) | |
| Copilot | natively | natively | |
| Antigravity | natively (IDE 1.20.3 and later) | IDE via the `.agent/skills` junction; CLI natively | its conversation store is not configurable; `save_transcript.py` copies from it |

Proven by run in bootstrap where the tool is installed; by citation otherwise.

## Deliberately not built (upgrade paths)

Constitution vendoring with a hash header across repos; TestDoc metadata and a test catalog; test-run receipts; an evidence ledger linking regression tests to historical bugs; a cross-repo impact tool; telemetry; reviewer and mutation-prover subagents (security has the opt-in `adversarial-security` skill); a persona review panel for documents; an append-only action log for outward writes; two-layer dated memory; BMAD Builder custom agents; the caveman proxy and cavecrew presets; Claude hook adapters; a pattern-card catalog (`docs/PATTERNS.md`, create it at the first card). Each has a known source in the MKC repositories. One more has an outside source: a code knowledge graph (graphify, or a code-graph MCP), for an inherited or large codebase, recurring multi-hop impact questions, or a corpus of papers or media; step 10 of the kit's `BOOTSTRAP.md` has the safe recipe, and below that size grep wins. Add one when a measured need appears, not before.

## Upgrading a bootstrapped project

Give your agent the kit's `BOOTSTRAP.md` URL, as for a new project (the kit is named on line 3 of `AGENTS.md`). It sees the version line and follows the kit's `UPGRADE.md`, which applies only the entries newer than your version line, oldest first, shows you every local change to Part A before replacing it, and touches Part B and your records only where an entry says so. The fallback is the whole re-copy: copy `harness/` from the kit over the repo, keep your Part B and your records, bump the version line, run `python scripts/harness_lint.py --doctor --relink` and the lint. `npx skills experimental_install` restores the pinned skills on a fresh clone; `npx skills update` upgrades them and rewrites `skills-lock.json`, after which `--doctor` re-checks every override key.
