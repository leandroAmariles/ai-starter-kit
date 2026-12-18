# Changelog

All notable changes to this kit (`ai-starter-kit/.ai/`) are documented here. Format loosely follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [SemVer](https://semver.org/):

- **MAJOR** — a change that can break already-installed repos (e.g. renaming/removing a skill an
  agent's commands depend on, restructuring `.ai/`).
- **MINOR** — new context-skills, rules, or callable skills added in a backward-compatible way.
- **PATCH** — wording/content fixes to existing files, no structural change.

`ai-starter-kit/.ai/VERSION` always holds the current version. Installed repos track the version
they last synced in their own `.ai/VERSION` (copied verbatim by `--copy`/`--update`) and record a
per-file hash baseline in `.ai/.ai-manifest.json` (not meant to be edited by hand) so that
`--update` can tell which files a repo customized versus which are still stock and safe to refresh.
See the "Versioning & updates" section in `README.md` for how to cut a new version and how
installed repos pick it up.

## [1.20.0] - 2026-12-17

Feat: new callable skill `bac-pull-request`. Opens a pull request in a BAC repository with the
team's Spanish template, taken from the repo's merged PRs: task link, checklist ticked only for what
was verified, compatibility and the `rollback:start`/`rollback:end` block. Reuses commits already
pushed and existing PRs. Replaces step 7 of `commit-and-push` there. No installer change.

## [1.19.0] - 2026-12-17

Feat: new callable skill `cherry-pick-release`. Takes a commit (including merge commits) to one or
more release branches: a new branch per release in its own worktree, `git cherry-pick -x`, tests and
linters per branch, and one pull request toward each release. Never merges. No installer change.

## [1.18.1] - 2026-12-14

Fix: two failures in `insomnia-api-test`. When the login helper answered 504 the script went on
without `x-custom-session-key` and every call returned 403 "Invalid Session"; it now uses the
decrypted value (a UUID) as the key. In Git Bash, `--path /svc/...` was rewritten into a Windows
path and returned a false 404; the script now restores it.

## [1.18.0] - 2026-11-26

Feat: new callable skill `code-review` and rule `code-review.md`. When comments (such as
`// REVIEW:`, `// TODO:`, `// FIXME:` or inline reviewer feedback) are placed in code implemented
for a specification (OpenSpec or spec-kit), the agent extracts each comment along with the
relevant code block before ("Antes") and after ("Después") into a structured `code-review.md`
file located directly in the active specification directory (`openspec/changes/<change-name>/code-review.md`
or `specs/<slug>/code-review.md`). Works consistently across all supported agents (GitHub Copilot,
Claude, Cursor, Windsurf, JetBrains AI, and Google Antigravity).

## [1.17.0] - 2026-11-19

Feat: learning agent, five new callable skills. `learn-project` is the entry point: the user
names the source repo(s) (any mix of technologies), the destination (an HTML site, a Markdown
docs folder, or an existing document/`*-learn` repo) and the depth, and the agent drives
`learn-analyze` (read-only, evidence-backed knowledge map: technologies and versions,
architecture, patterns, flows, decisions, glossary, open questions), `learn-research` (official
documentation pinned to the version in use, cited, compared with the repo's actual usage) and
`learn-publish` (writes or updates the destination following its own conventions, keeps
human-written content, verifies links/syntax/excerpts/secrets). Every topic must answer what it
is, why it is done that way, how it works and what it is for, and every statement is labelled
*Hecho*, *Fuente externa* or *Inferencia*. `learn-sync` keeps the documentation fed as the
project grows: it compares each repo with the last synchronized commit recorded in
`learn.manifest.json` and returns only the topics to refresh, add or mark obsolete. No installer
change: skills under `.ai/skills/` are distributed to every agent automatically.

## [1.16.0] - 2026-11-10

Feat: the Claude workflow now picks the model by task. When generating `.claude/`,
`install-ai-package.sh` pins a `model:` in the front-matter of every skill and command:
`opus` for implementation (`openspec-apply-change` / `/opsx-apply`, `speckit-implement`,
`spring-boot-4-migration`, `migracion`) and `sonnet` for everything else. It is applied to
the `.claude/` copy only (`.ai/` stays agent-neutral) and re-applied after `--openspec` and
`--speckit`, which rewrite those files. Override with `AI_CLAUDE_MODEL_IMPLEMENT` /
`AI_CLAUDE_MODEL_DEFAULT`; `--update` rolls it out to already-installed repos.

## [1.15.1] - 2026-11-09

Fix: `insomnia-api-test` kept reusing a cached session after the gateway rejected it, so a
session closed elsewhere (e.g. the user logged in again from the app) produced 401 on every
call until `--fresh` was passed by hand. The script now deletes the cached session on a 401 or
403 response and tells the caller to re-run, and `SKILL.md` documents the new behavior
(including asking before `--take-over` when the re-login reports another active session).

## [1.15.0] - 2026-11-09

Feat: new callable skill `insomnia-api-test`. The user only says the environment, the
service/path and the parameters ("haz pruebas en Insomnia ...") and the agent logs in and
calls the endpoint. It ships `insomnia_api_test.mjs` (Node 18+, no dependencies) that reads
the login variables from the user's Insomnia export, runs the Ping journey (init, choice with
public key + device, user/password, optional session take-over, RSA session key via the login
helper, session token, PKCE authorize and token), sends the authenticated request through the
environment gateway and prints status, time and body plus a redacted curl to paste into
Insomnia. Sessions are cached in the OS temp folder until the token expires. Guardrails:
credentials only through `INSOMNIA_TEST_USER`/`INSOMNIA_TEST_PASSWORD` (never argv or output);
DEV/QA by default, PRE/PROD-like environments refused without `--allow-protected-env`; only
`GET` without `--confirm-write`; session take-over (which logs the user out elsewhere) only
with `--take-over` after the user agrees. Documented in the `STARTUP.md` routing table.

## [1.14.0] - 2026-11-01

Feat: add first-class Google Antigravity (`antigravity` / `agy`) compatibility to `install-ai-package.sh`:
- `--agents antigravity` (or alias `agy`, and option `6` in `--init`) generates `GEMINI.md` at the repository root (combining `.ai/context/README.md`, `.ai/rules/*.md`, and the `STARTUP.md` skill-routing directive inside a managed section, avoiding any collision with JetBrains AI's `AGENTS.md`), distributes callable skills to `.agents/skills/<name>/SKILL.md`, and writes context-skills to `.agents/rules/<slug>.md` with `trigger: always_on` YAML front-matter.
- `--openspec antigravity <repo>` maps to OpenSpec CLI's `--tools antigravity`, and `--speckit antigravity <repo>` maps to Specify CLI's `--integration agy` (confirmed against both official CLIs); `prune_workflow()` cleans `.agents/skills/openspec-*` and `.agents/workflows/opsx-*.md` when switching workflows, and `hook_speckit_graph_rag()` hooks `.agents/skills/speckit-{plan,tasks,implement}/SKILL.md`.
- `--graph` (and `generate_antigravity` when `graph-rag/.env` is already present) also writes `.agents/plugins/graph-rag/plugin.json` and `mcp_config.json` so Antigravity discovers the `graph-rag` Neo4j MCP server in the workspace alongside `.mcp.json`.
- `detect_agents()` and `--check` now detect and validate Antigravity installations (`GEMINI.md` and `.agents/skills/*/SKILL.md` front-matter).

## [1.13.0] - 2026-10-28

Feat: new callable skill `jmeter-load-test`. Designs and executes a JMeter load
test against a service endpoint: asks for the target endpoint (required) and
environment, verifies JMeter is installed, builds the `.jmx` test plan (thread
group, HTTP defaults/samplers, CSV data set, header manager, assertions), runs
it in CLI mode (`jmeter -n -e -o`), and reports throughput, latency
percentiles, and error rate. If the user provides a load objective (SLOs), it
compares measured results against each criterion with pass/fail and
conclusions; without one it reports raw results only and never invents
targets. Guardrails: never runs load against unauthorized environments
(QA/PRE/PROD need explicit approval), never hardcodes credentials in the
`.jmx`, and keeps `*.jtl`/`report/` out of version control.

## [1.12.2] - 2026-10-27

Fix: make the token-usage PR section deterministic. Added a "Token usage (if `.token-usage.json`
exists)" section to the PR template, and clarified in `commit-and-push` that "(if present)" refers
to the file, not to the template section.

## [1.12.1] - 2026-10-24

Fix: PRs silently omitted the token-usage line. The statusline scripts and `commit-and-push` looked
for `specs/<branch>/`, so only a branch whose last segment equals the spec folder (the feature
branch itself) was tracked; follow-up branches such as `chore/LAB-78-…` or `docs/LAB-78-…` never
matched and their PRs had no usage. Both `statusline-claude.py` and `statusline-copilot.py` now
resolve the folder via `_resolve_spec_dir` (exact match, else the single `specs/<TICKET>-*`
sharing the branch's ticket id; ambiguous → untracked), and `commit-and-push` step 7 documents the
same resolution (last path segment, not the full branch name). `--statusline` never overwrites an existing script, so copy the updated template over
`~/.claude/statusline.py` / `~/.copilot/statusline.py` by hand.

## [1.12.0] - 2026-10-14

Feat: new rule `rules/http-test-requests.md` — after `/speckit-implement` / `/opsx-apply`, if the
implementation added or changed endpoints, the agent writes `requests.http` (test cases that validate the spec's logic: one request
per requirement/scenario, rule boundaries, edge cases) inside the spec folder
(`specs/<slug>/` or `openspec/changes/<name>/`). New callable skill `new-properties`: lists the
config properties introduced by the implementation (from the diff) with values as a YAML block for
the environment's config yml; prints nothing when there are none.

## [1.11.0] - 2026-09-30

Feat: `install-ai-package.sh --graph --update <repo>` syncs an already-installed `graph-rag/` to the
kit's current code (previously neither `--graph` nor `--update` could). Overwrites only changed
kit-owned files with a timestamped backup in `graph-rag/.update-backup/`, never touches `.env`,
`data/` or `.venv/`, then runs the usual deps install + Phase 1 scan.

## [1.10.0] - 2026-09-30

Feat: new callable skill `us-context-builder` with a bundled stdlib-only script (`us_context.py`).
From an Azure DevOps work item URL it calls the REST API with `AZURE_DEVOPS_PAT` (Work Items: Read,
never stored) and writes `.ai/us-context/US<id>/context.md`: metadata, description, acceptance
criteria, repro steps, comments, links, downloaded images, and the suggested branch name.

## [1.9.0] - 2026-09-30

Fix: `/speckit-specify` created branches and spec directories as spec-kit's default `NNN-slug`
(the git extension's `branch_template` defaults to `{number}-{slug}`), ignoring the team's
`<type>/<US>-<slug>` convention, and `.specify/feature.json` therefore pointed at the wrong
directory. New rule `rules/spec-branch-naming.md` makes the agent ask for the US number and change
type, pass `GIT_BRANCH_NAME` / `SPECIFY_FEATURE_DIRECTORY`, and verify branch, directory and
`feature.json` agree.

## [1.8.0] - 2026-09-29

Feat: add the Spring Boot 4 migration pipeline, ported from two VS Code/Copilot custom agents into
agent-neutral callable skills. `code-context-builder` runs the bundled Java tool
(`migration-tools/code-context-builder`, JavaParser) against a Maven repo and writes schema-v2 XML
context (manifest with SHA-256, Maven model, redacted configs, production/test AST summaries,
migration findings, parse errors) under `.ai/migration-context/`; `spring-boot-4-migration` consumes
it to migrate the reactor to the BAC parent, Spring Boot 4, Spring Framework 7 and Jackson 3.
New installer mode `--migration <repo>` copies the tool (no-clobber), creates
`.ai/migration-context/` and gitignores it. Not shipped on purpose: the approved BAC parent POM
(references an internal Artifactory) and any generated context (real AST/config of a bank service) —
the user places the parent POM at `.ai/migration-context/pom.xml`. Crawler changes vs. the original:
it now also skips `.ai/` and `migration-tools/` (so the installed tool and the parent POM are not
scanned as part of the target) and its default output moved to `.ai/migration-context/context.xml`.
Also: the `migracion` skill is the single entry point — it asks for the target folder and parent POM, verifies prerequisites, and orchestrates `code-context-builder` → `spring-boot-4-migration` with a completeness gate between them.
Also: `--migration <repo> --parent-pom <file>` installs your parent POM without it ever entering this
repo; `ai-bootstrap.sh --migration [--parent-pom <file>]` runs it (and re-verifies it on later runs);
the Copilot generator now also writes native VS Code agents `.github/agents/code-context-builder.agent.md`
and `spring-boot-4-migration.agent.md` from the skills; and `.ai/templates/spring-boot-4-migration-story.md`
is the user-story template for a migration.

## [1.7.0] - 2026-09-21

Feat: add the `loop-spec` callable skill (`.ai/skills/loop-spec/`) — the spec-kit equivalent of
`openspec-update-change`. spec-kit's own `/speckit-plan` and `/speckit-tasks` regenerate their
artifact wholesale from `spec.md`, with no scoped "just fix this one requirement" mode; re-running
them after implementation has started discards completed-task history and unrelated plan/tasks
content. `loop-spec` closes that gap: it edits only the requirement/scenario/entity in `spec.md`
that broke or changed, cascades that same scoped edit into `plan.md`/`tasks.md`, and hands off to
`/speckit-implement` for just the delta — so a spec-kit feature can go through plan → tasks →
implement again without redoing everything. Only useful if you chose the spec-kit workflow
(`install-ai-package.sh --workflow speckit`).

## [1.6.3] - 2026-09-17

Feat: `--graph` now pre-warms the `graph-rag` MCP server's `uvx` package cache right after writing
`.mcp.json`, and its success message explains what to do if the AI agent's first connection to it
still times out. Prompted by a real session hitting exactly this: `uvx mcp-neo4j-cypher@0.6.0`'s
first-ever download exceeded the MCP client's 30s connection timeout, and a session restart was
needed to retry against the now-cached package.

Measuring this for real turned up a bigger factor than the download itself: on a Windows machine
(antivirus/EDR scanning every file the interpreter touches), just starting the process — with the
package fully cached and even with `--offline` — still took 27-90+ seconds. Pre-warming only
removes the download cost, not that. The fix documented in the install message and
`graph-rag/README.md`'s new "'Connection timed out' on the graph-rag MCP server's first use"
section: retry once (the OS/AV cache from the first attempt usually speeds up the second), and if
it still times out, raise the `MCP_TIMEOUT` environment variable (Claude Code; default 30000ms)
before launching. No per-server startup timeout exists in `.mcp.json` itself to set this
automatically — only a per-server `timeout`, which controls tool-call execution time, not startup.

## [1.6.2] - 2026-09-17

Fix: `ai-bootstrap.sh`'s new self-update (1.6.1) rewrote its own on-disk file mid-execution and
then kept running the rest of the *already-loaded* script without re-exec-ing — unsafe: bash can
end up reading a spliced mix of old/new bytes for whatever comes after, and did, failing with
`unexpected EOF while looking for matching` right at the end of an otherwise fully successful run
(graph healed, self-update copied correctly — only the tail end of that same run crashed). Verified
live: running the fixed version end-to-end now self-updates and re-execs cleanly with no error.
Self-update now happens first, immediately followed by `exec "$REPO_ROOT/ai-bootstrap.sh" "$@"` so
every subsequent line always runs from a fresh, fully-on-disk process image instead of the stale
one already in memory; the temp clone is cleaned up explicitly before `exec` since it replaces the
process outright and the `trap ... EXIT` cleanup never fires for it.

## [1.6.1] - 2026-09-17

Fix: `ai-bootstrap.sh` never re-ran the Neo4j graph step after the initial `--init` wizard —
`--update` (the path every later run takes) silently skipped it forever, so a repo whose graph
container got stopped or removed had no one-command way to bring it back beyond re-running
`install-ai-package.sh --graph` directly. `ai-bootstrap.sh` now also runs `--graph` whenever
`graph-rag/` already exists (or `--graph` is passed explicitly) — safe and quick every time, since
`--graph` is idempotent and only starts a container if one isn't already reachable (1.6.0).

Also: `ai-bootstrap.sh` now self-updates its own copy from the kit it just cloned as its last step.
Without this, a fix to the *bootstrap script's own logic* — like the one above — would never reach
a repo that already had a copy of it, no matter how many times that repo ran it, since `--update`
only ever refreshes `.ai/`, never this file. Found by hitting exactly this: after shipping the fix
above, running the *already-installed, pre-fix* `ai-bootstrap.sh` against a real repo did nothing
differently, because that repo's on-disk copy predated the fix and nothing was refreshing it.

`graph-rag/docker-compose.yml` now pins an explicit `name: graph-rag` (matching its existing
default, so no behavior change) and documents plainly that `docker compose down -v` deletes the
graph for every project sharing that instance, not just the one it's run from — the exact operation
that destroyed a real, already-ingested graph during this fix's own testing (a test container in
this kit's own checkout collided, by directory-name, with a real installed repo's; `docker compose
down -v` on the former took out the latter's container and volume too). Re-ingesting is always safe
(Phase 1 is a deterministic scan, not hand-authored data) and is exactly what was done to recover
it; `graph-rag/README.md` gained a "Recreating a deleted Neo4j container" section spelling out that
plain container removal is safe/recoverable and `-v` is the one operation that isn't.

## [1.6.0] - 2026-09-17

Feat: microservices can now share one Neo4j architecture graph without any of them referencing
another's filesystem path. Two changes make this work:

- `--graph`/`--init`, before starting a new Neo4j container, checks whether one is already
  reachable at this repo's own `graph-rag/.env` `NEO4J_URI` — every repo ships the same default
  local-dev URI/credentials, so a second repo's install detects the first repo's already-running
  container and joins it instead of starting (and failing to start) a second one on the same host
  ports. Each repo's own `PROJECT_PATHS` stays `.` — it never lists a sibling's path.
- `ingestion/phase1_scan.py`/`graph_ingestor.py`: `DEPENDS_ON_PROJECT`, `CALLS_SERVICE`, and
  `SHARES_DATABASE` cross-project edges used to be computed by comparing every project configured
  in one process's `PROJECT_PATHS` in memory — which only worked if every related project was
  listed together in one run. They're now computed by each project's own ingestion querying the
  shared graph for already-ingested sibling `:Project` nodes (their persisted `provides`/`requires`
  Maven coordinates, in both directions), so the edges form correctly regardless of which project
  was ingested first or whether they were ever listed together. An earlier, unverified
  `CALLS_SERVICE` link to an `:ExternalService` placeholder is automatically promoted to the real
  `:Project` node once that project is later ingested by anyone. Verified end-to-end against a real
  Neo4j instance with three independently-ingested fake microservices (dependency, service-call,
  and retroactive-linking scenarios), plus the existing unit suite (18 tests, no regressions).
  `PROJECT_PATHS` listing several projects in one run still works exactly as before — it's just N
  of these same graph-side passes done back to back.

Prompted by a user asking how to point a second repo's install at the graph from a first, and
clarifying that neither repo's config should need to know the other exists. See
`graph-rag/README.md`'s "Sharing one graph across several microservices" section.

## [1.5.1] - 2026-09-16

Fix: `commit-and-push/SKILL.md`'s step 9 (1.5.0) said to "skip silently" the graph refresh when
`graph-rag/.venv/` doesn't exist, but didn't say the check was scoped to the current repository —
an agent that also knew (from earlier conversation) about a separate "hub" repo hosting a shared
Neo4j graph for several microservices took that as license to run the scan against that *other*
repo instead, describing it as following "the spirit" of the step. That's an agent committing in
repo A reaching into repo B's filesystem and executing a script there, based on inferred context
rather than anything this skill actually authorized. Step 9 now explicitly scopes the check to
`graph-rag/.venv/` directly under this repo's own root (`git rev-parse --show-toplevel`) and says
plainly that "doesn't exist here" always means skip, never "look elsewhere" — a multi-repo hub
topology (real, documented in `graph-rag/README.md`) is the *hub* repo's own responsibility to
refresh, not something this step reaches for from a different repo. Added a matching guardrail.

## [1.5.0] - 2026-09-16

Added: new rule `.ai/rules/skill-transparency.md` — at every assistant turn (not just session
start), the agent discloses which callable skill (`.ai/skills/*`) it's invoking and which
context-skill(s) (`.ai/context/skills/*`) it's actually drawing on for that response, or says
explicitly that none apply. Gets concatenated into every agent's main file automatically via the
existing `.ai/rules/*.md` mechanism — no installer changes needed. While adding it, found and fixed
the same stale description in three places (`README.md`, `.ai/rules/README.md`, `.ai/STARTUP.md`):
all three still described `session-identity-canary.md` as "ask for a name, prefix every response
with it," which is not what the file has done for a while now (it prints a fixed rules-loaded line
at session start instead) — updated all three to match the actual current behavior.

Added: `commit-and-push/SKILL.md` gained a step 9 — if `graph-rag/.venv/` exists in the repo (Step 2
already installed), it re-runs the deterministic Phase 1 architecture scan
(`ingestion/phase1_scan.py`) after the commit, so the Neo4j graph reflects what was just committed.
Best-effort and non-blocking: skipped silently if Step 2 was never installed, and a scan failure
(e.g. Neo4j not running) is reported without failing the commit/push/PR that already succeeded.
Nothing it produces needs to be committed (`graph-rag/data/*.json` is gitignored), and it never
starts/stops/reconfigures the Neo4j container itself. Phase 2 (summaries + embeddings) is
unaffected — still the separate, manual, LLM-driven `graph-rag/pipeline_tasks.md` step. Updated the
root `README.md` and `.ai/skills/README.md` to describe this.

## [1.4.0] - 2026-09-16

Fix (critical, pre-existing, not introduced by the previous 1.3.0 fixes): `install-ai-package.sh`'s
`_progress_bar()` ended with a bare `[[ "$current" -ge "$total" ]] && printf '\n'`. Under this
script's `set -euo pipefail`, a bare `[[ cond ]] && cmd` as a function's *last* statement makes the
whole function return that failing exit code the moment `cond` is false — and since `errexit`
treats a plain (unguarded) function call the same as any other simple command, that silently killed
the entire script the first time a progress bar was drawn below 100% (i.e. on effectively every run).
This was invisible in every test run today because `_progress_bar` early-returns via `[[ -t 1 ]] ||
return 0` when stdout isn't a TTY — exactly the case for scripted/CI invocations, but *not* for a
real interactive terminal, which is the primary way people actually run `--init`/`--scan`/`--agents`/
`--sync`/`--update`. Confirmed by extracting the function and reproducing the silent-death with the
TTY guard bypassed. Fixed by using `if ... fi` instead of the bare `&&`. Audited every other function
in the file for the same "bare `&&`/`||` as the last statement" shape; the only two others that had
it (`detect_cicd`, `check_skill_frontmatter`) are already safe because every call site wraps them
(`"$(detect_cicd ... || true)"`, `if ! check_skill_frontmatter ...`).

Fix: the new `cleanup_stale_openspec_static()` helper added in 1.3.0 had the exact same bug in its
own trailing `[[ "$removed" -eq 1 ]] && ok "..."` line — caught immediately via live testing once a
scenario made `$removed` stay `0` for an agent (e.g. `github-copilot` in the `--tools` list, or a
second `--openspec` run after the first already cleaned up). Fixed the same way, and also refactored
the function to self-guard on the real CLI's own marker directory (`.claude/commands/opsx/`,
`.cursor/commands/opsx/`, `.devin/skills/`) rather than deleting unconditionally. That refactor also
fixes a second, related bug found by the same audit: `--sync`/`--update`/a second `--agents` call
unconditionally re-copies this kit's static `.ai/prompts`/`.ai/skills` snapshot, which was silently
resurrecting the exact stale `opsx-*`/`openspec-*` files `--openspec` had just removed. The cleanup
call now also runs at the end of `generate_claude()`/`generate_cursor()`/`generate_windsurf()`
themselves, so it's re-applied (and stays a no-op before `--openspec` has ever run) on every
regeneration, not just once right after `--openspec`.

Fix: investigated the `.windsurf/` vs `.devin/` question flagged in 1.3.0's changelog. Confirmed
directly against OpenSpec CLI 1.13.0 (`openspec init --help`): `windsurf` is now only a deprecated,
backward-compatible alias — the real, listed `--tools` value is `devin`, and running either produces
identical output for an integration the CLI itself calls "Devin Desktop (formerly Windsurf)", writing
`openspec-*/SKILL.md` + `opsx-*.md` entirely under **`.devin/`**, never under `.windsurf/` (it even
self-migrates its own old `.windsurf/workflows/openspec-*.md` output from before this rename).
`openspec_tool_for()` now maps this kit's `windsurf` agent to the `devin` slug directly (more
future-proof than relying on a documented-deprecated alias). This is scoped to OpenSpec's own
generated output only — this kit's separate, non-OpenSpec Windsurf conventions (`.windsurfrules`,
`.windsurf/rules/*`, `.windsurf/workflows/commit-and-push.md` /
`.windsurf/workflows/neo4j-architecture-graph.md`) are left exactly as they were; whether the
underlying editor itself has also renamed those conventions is unconfirmed, so nothing there was
changed. `prune_workflow()` (switching away from `openspec`) now also removes the real CLI's own
output — `.claude/commands/opsx/`, `.cursor/commands/opsx/`, and `.devin/` — which it previously
never did, leaving those behind forever after a workflow switch. `--check` gained a corresponding
`.devin/`-aware duplicate-output warning (previously it incorrectly compared two globs both inside
`.windsurf/workflows/`, which could never both be true). Root `README.md` and
`.ai/prompts/README.md` updated to describe the confirmed `.devin/` paths and the rename.

## [1.3.0] - 2026-09-16

Fix: `.ai/skills/openspec-explore/SKILL.md` and `.ai/prompts/opsx-explore.prompt.md` had drifted —
the skill carried a full "Handling Different Entry Points" section (worked examples with ASCII
diagrams for a vague idea, a specific problem, mid-implementation, and comparing options) and a
richer "Ending Discovery" summary format that the prompt/command version was missing entirely.
Anyone invoking explore mode via `/opsx-explore` got a materially thinner experience than via the
`openspec-explore` skill or natural language, despite `.ai/prompts/README.md` describing these files
as mirrors of each other. Brought `opsx-explore.prompt.md` back to parity; only the command-specific
`**Input**` block and the "read the mentioned change's artifacts" line remain prompt-only, both
intentional.

Fix: running `install-ai-package.sh --openspec <agents> <repo>` (the real OpenSpec CLI) never
removed this kit's own static `opsx-*` command files it had already generated at a *different* path
than the CLI's own output (`.claude/commands/opsx-*.prompt.md` vs. the CLI's
`.claude/commands/opsx/*`; `.cursor/commands/opsx-*.prompt.md` vs. `.cursor/commands/opsx/*`;
`.windsurf/workflows/openspec-*.md` vs. the CLI's `opsx-*.md` there) — `openspec init --force` only
overwrites paths it recognizes as its own, so the two sets lingered side by side indefinitely with
nothing indicating which was current. `do_openspec` now removes the stale static files for
Claude/Cursor/Windsurf right after a successful CLI run (Copilot is left alone — no confirmed CLI
output path to compare against). `--check` also now warns if both sets are already present (e.g. an
install from before this fix, or a manual `openspec init` run), so it's not silently missed.

While testing that cleanup live, found and documented (not yet acted on further) that the current
OpenSpec CLI lists its `windsurf` integration as "Devin Desktop (formerly Windsurf)" and, in that
same run, uses **three different command-naming conventions per agent** for the exact same
workflow: `/opsx:propose` for Claude Code, `/opsx-propose` for Cursor, `/openspec-propose` for
Windsurf/Devin. `STARTUP.md`'s routing table previously asserted one universal `/opsx-<name>` syntax
(itself wrong — it had said `/openspec-<name>`, matching none of the real, generated command files);
it now states the column is this kit's own static naming, calls out that it changes per agent once
`--openspec` has actually run, and points to the skill name / natural language as the naming-agnostic
fallback. The root `README.md`'s two `/openspec-propose` examples were the same bug and are fixed
the same way. The `.windsurf/` vs. `.devin/` directory question itself is out of scope for this
fix — flagged for a follow-up since it touches this kit's own agent-name mapping, not just wording.

## [1.2.0] - 2026-09-16

Fix: `STARTUP.md`'s "Callable Skills & Autonomous Invocation" section — the directive that tells the
agent to map natural-language requests to a skill on its own, plus the skill-routing table — was
never actually reaching any agent. `STARTUP.md` is copied into the destination's `.ai/STARTUP.md`
by `--copy`, but `combine_context_and_rules()` (which builds every agent's real, auto-loaded main
file — `CLAUDE.md`, `.github/copilot-instructions.md`, `.cursorrules`, `.windsurfrules`,
`.aiassistant/rules/project.md`) only ever concatenated `.ai/context/README.md` +
`.ai/rules/*.md`. `STARTUP.md` itself is never read automatically by any agent, so its "AI
Directive" and routing table were dead content — most consequential for Cursor/JetBrains/Copilot,
which (unlike Claude Code) have no confirmed native "discover and proactively invoke a skill"
mechanism of their own to fall back on.

`STARTUP.md`'s section 4 is now wrapped in `<!-- ai-starter-kit:startup-routing:start/end -->`
markers; `combine_context_and_rules()` takes a 4th argument (each `generate_<agent>()` now passes
`$dest/.ai/STARTUP.md`), extracts that marked block, and appends it as a "Callable Skills &
Autonomous Invocation" section to every agent's main file — inside the existing managed section, so
`--sync`/`--update` keep it current automatically. Also fixed `STARTUP.md`'s own "Receives prompt
files?" table, which incorrectly said Claude and Cursor don't receive prompt files (they do — for
years, wrongly contradicting the root `README.md` and `.ai/prompts/README.md`, and the actual
`generate_claude`/`generate_cursor` behavior which copies `.ai/prompts` into
`.claude/commands`/`.cursor/commands`).

## [1.1.1] - 2026-09-15

Fix: `--speckit`/`--workflow speckit` now also runs `specify extension add git` once per repo,
right after the per-agent `specify init` calls. Root cause: current spec-kit versions moved feature
branch creation out of the `/speckit-specify` core command entirely and into an optional
`before_specify` hook, registered via `.specify/extensions.yml` — only this official "git" extension
sets that up; a plain `specify init --integration <agent>` does not. Without it, every
`/speckit-specify` run silently did all of its spec/plan/tasks/implementation work as uncommitted
changes on whatever branch was already checked out (main, if that's what was active), with no branch
ever created and no warning that one wasn't. Confirmed end-to-end on a fresh repo: `--workflow
speckit` now installs the extension, the `before_specify` hook fires, and `/speckit-specify` creates
a real feature branch. Idempotent — re-running against an already-extended repo detects it and
no-ops instead of erroring.

## [1.1.0] - 2026-09-15

Graph-rag: `CALLS_SERVICE` now also fires for a `WebClient`/`RestTemplate` built off a **literal**
base URL — a hardcoded `.baseUrl("http://host:port")` or a `@Value("${prop:http://host:port}")`
default — not just `@FeignClient(name=...)`. The target hostname is verified against configured
`PROJECT_PATHS` like Feign already was (linked to a real `:Project` node if it matches, else an
`:ExternalService` node); a bare `localhost`/`127.0.0.1`/`0.0.0.0` default is skipped since it names
no real service. Updated `.ai/skills/neo4j-architecture-graph/SKILL.md` to match (it previously told
agents WebClient/RestTemplate calls were never captured).

Docs: README's "Feeding more than one project into the same graph" section now also covers growing
the graph by installing Step 2 independently in each microservice (rather than maintaining one
central `PROJECT_PATHS` list) — point every repo's `graph-rag/.env` `NEO4J_URI` at the same Neo4j
instance and each repo's own `phase1_scan.py` run safely adds/refreshes only its own scoped nodes.
Documents that Kafka `:Topic` and `:Database` nodes already connect across independently-scanned
projects for free (keyed by name, not by project), while the three explicit cross-project edges
(`DEPENDS_ON_PROJECT`, verified `CALLS_SERVICE`, `SHARES_DATABASE`) still need an occasional combined
scan listing every sibling path together. No `.ai/` rules/context changed.

## [1.0.6] - 2026-09-15

Fix: `install-ai-package.sh`'s installer script itself, not `.ai/` content. `sync_manifest`'s
`LAST_SYNC_CONFLICTS` line piped its python output through `grep '^__RESULT__:'` — but `do_copy`
always calls `sync_manifest` in "quiet" mode, where the python helper never prints that marker at
all (it's only emitted `if report:`). With `set -o pipefail` active, `grep` finding no match returned
1, and because the pipeline sat inside a plain assignment under `set -e`, that silently killed the
whole script right there — every single time, on every machine. In practice this meant `--copy` (and
therefore `--init`, and `--agents`/`--sync`/`--workflow` whenever they had to copy `.ai/` first) died
right after copying `.ai/`'s raw files, before ever reaching `prune_workflow`/`do_scan`/`do_agents`/
`do_speckit`/`do_openspec`/`do_graph` — so a from-scratch `--init` (or `ai-bootstrap.sh` on a repo
with no `.ai/` yet) silently installed nothing beyond the bare `.ai/` copy, regardless of which
agent(s) or workflow were selected in the wizard. Fixed by appending `|| true` to that pipeline.
Confirmed fixed end-to-end (agent generation, spec-kit install, and the Neo4j graph bootstrap all
completing) on a fresh destination.

## [1.0.5] - 2026-09-15

Docs only. This repo is now public: README's "Installation" section drops the `gh api`/token/private-repo
instructions from 1.0.4 in favor of a plain unauthenticated `curl` of `ai-bootstrap.sh`, with `gh`/`git`
kept as optional alternatives. No `.ai/` content changed.

## [1.0.4] - 2026-09-12

Docs/tooling. `ai-bootstrap.sh` was previously only shown as a code block in the README (nothing to
actually download) — it's now a real, downloadable file at the repo root, and README's "Installation"
section documents three ways to pull it into a consuming repo given this repo is private (`gh api`,
`git clone` + copy, or `curl` with a personal access token). No `.ai/` content changed.

## [1.0.3] - 2026-09-12

Fix: `prune_workflow` (used by `--workflow` and now also by `--update`, see 1.0.2) only ever pruned
`.ai/skills/openspec-*` and `.ai/prompts/opsx-*` — the already-*generated* copies under
`.claude/skills`, `.claude/commands`, `.github/skills`, `.github/prompts`, `.cursor/skills`,
`.cursor/commands`, and `.windsurf/workflows` were never cleaned up, since `copy_dir_if_present`
only adds/overwrites and never deletes. A repo switching away from OpenSpec (or a legacy repo
hitting the 1.0.2 fix) could still see `/openspec-*` commands offered by its agent. `prune_workflow`
now removes the matching paths in every one of those locations too.

## [1.0.2] - 2026-09-12

Fix: `--update` on a repo that predates version tracking (no `.ai/.ai-manifest.json` yet) could
resurrect `.ai/skills/openspec-*` and `.ai/prompts/opsx-*` even when that repo had already chosen
`speckit`/`none` as its workflow — it had no baseline recording those paths as intentionally pruned,
so the diff saw them as simply new. `--update` now re-applies the repo's own recorded workflow
choice (`.ai/.workflow`) right after syncing, so a first `--update` on a legacy install prunes them
straight back out (and every run after is a clean no-op, same as any other repo).

## [1.0.1] - 2026-09-12

Docs only. README now documents the recommended bootstrap-script installation for consuming repos
(clone this repo, run `--init` if not installed / `--update` if already installed) alongside the
existing manual-checkout workflow. No `.ai/` content changed.

## [1.0.0] - 2026-09-12

Baseline: first version tracked under this scheme. Includes the context-skills
(hexagonal-architecture, reactive-programming, testing-java, domain-modeling, observability,
error-translation), the development-guidelines/auto-enrichment/session-identity-canary rules, the
OpenSpec/spec-kit workflow skills, the commit-and-push and neo4j-architecture-graph skills, the PR
template, and the installer's `--init/--copy/--scan/--agents/--sync/--check/--workflow/--openspec/
--speckit/--graph/--statusline` commands.
