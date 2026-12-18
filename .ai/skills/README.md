# skills/

This directory stores the **callable skills** — structured flows that the agent or the
user can activate explicitly with a command like `/skill-name`.

## Difference with context-skills

| Type | Location | Activation | Purpose |
|---|---|---|---|
| **Context-skills** | `<AI_ROOT>/context/skills/` | Automatic (always read) | Technical patterns/context |
| **Callable skills** | `<AI_ROOT>/skills/` | Explicit (`/skill-name`) | Structured workflows |

## Structure of each skill

```
skills/
└── skill-name/
    └── SKILL.md    ← self-contained flow instructions
```

Each `SKILL.md` defines:
- **When to use it**: situations that trigger the invocation
- **Steps**: sequence of actions the agent follows
- **Input/Output**: what it needs and what it produces
- **Guardrails**: limits and pause conditions

## Available skills

| Skill | When to use |
|---|---|
| `openspec-propose` | Design a new change (proposal + spec + design + tasks) |
| `openspec-apply-change` | Implement the tasks of a planned change |
| `openspec-update-change` | Review and update planning artifacts |
| `openspec-explore` | Explore ideas or problems before proposing |
| `openspec-sync-specs` | Sync delta specs to the main spec |
| `openspec-archive-change` | Archive a completely implemented change |
| `neo4j-architecture-graph` | Discover classes, implementations, dependencies, and cross-service relationships via the local Neo4j graph — only useful if `graph-rag/` (optional Step 2, `install-ai-package.sh --graph`) is installed |
| `commit-and-push` | Stage, commit (Conventional Commits), push, and open a PR filled from `.github/pull_request_template.md`; also refreshes the Neo4j architecture graph's Phase 1 scan if `graph-rag/` is installed |
| `cherry-pick-release` | Cherry-pick a commit into one or more release branches: one new branch and one PR per release, tested before pushing; never merges |
| `bac-pull-request` | Open a PR in a BAC repository with the team's Spanish template, learned from the repo's merged PRs: verified checklist, task link and rollback block; never merges |
| `us-context-builder` | Given an Azure DevOps work item URL, fetch title/description/acceptance criteria/comments/images via the REST API (needs `AZURE_DEVOPS_PAT`, Work Items: Read) and write `.ai/us-context/US<id>/context.md`, including the suggested `<type>/US<id>-<slug>` branch, to feed `/speckit-specify` or `/opsx-propose` |
| `loop-spec` | Revise a spec-kit feature's spec.md scoped to just the requirement/scenario that broke or changed, cascade that delta into plan.md/tasks.md, and hand off to `/speckit-implement` — the spec-kit equivalent of `openspec-update-change`; only useful if you chose the spec-kit workflow (`install-ai-package.sh --workflow speckit`) |
| `new-properties` | After an implementation, print the config properties it added (from the diff) with values as a YAML block to paste into the environment's config yml; prints nothing if none were added |
| `code-review` | Review comments in code implemented for a specification and generate `code-review.md` with the comment and before/after code blocks |
| `learn-project` | Learning agent: given one or more repos (one or several technologies) and a destination (HTML site, Markdown docs, an existing `*-learn` repo or document), it analyzes them, researches the technologies' official docs and writes/updates the documentation so a developer new to the project understands **what** each thing is, **why** it was done that way, **how** it works and **what for**. Orchestrates the four skills below; writes in the destination, read-only on the sources |
| `learn-analyze` | Read-only analysis of a repo → evidence-backed knowledge map (technologies + versions, architecture, patterns, flows, decisions, glossary, open questions); every statement labelled Hecho / Fuente externa / Inferencia |
| `learn-research` | Enrich the map with the technology's official explanation, pinned to the version the repo uses, cited, and flag where the repo deviates from the recommended use |
| `learn-publish` | Write or update the destination in its own format (scaffolds `html`/`markdown` when new), idempotently, without touching human-written content; verifies and records `learn.manifest.json` |
| `learn-sync` | As the project grows: diff each repo against the last synchronized commit, map changes to topics and return what to refresh, add or mark obsolete |
| `migracion` | Single entry point for a Spring Boot 4 migration: asks for the missing inputs, checks/installs the tooling, then runs `code-context-builder` → `spring-boot-4-migration` with a gate between them |
| `code-context-builder` | Generate schema-v2 XML context (Maven model, AST summaries, findings, hashes) for a Java Maven repo with `migration-tools/code-context-builder` — requires `install-ai-package.sh --migration` |
| `spring-boot-4-migration` | Migrate a Maven reactor to the BAC parent, Spring Boot 4, Spring 7 and Jackson 3 from that context — requires `--migration` and the parent POM at `.ai/migration-context/pom.xml` |
| `jmeter-load-test` | Design and execute a JMeter load test against an endpoint: asks for the endpoint, builds the `.jmx`, runs in CLI mode, and reports results; compares against SLOs and draws conclusions only when the user provides an objective |
| `insomnia-api-test` | Test an endpoint in a DEV/QA environment the way Insomnia does: logs in through the Ping journey using the user's Insomnia export, builds the request from environment + service path + parameters, sends it and reports the response (with a redacted curl for Insomnia). Needs Node 18+; the user supplies a test user/password |

The `openspec-*` skills are one of two **alternative** spec-driven workflows this kit supports —
see the root `README.md`'s "Choosing a spec-driven workflow" section. They ship here as a static,
frozen snapshot; run `install-ai-package.sh --openspec <agents> <repo>` to run the real `openspec`
CLI, which creates `openspec/config.yaml` + `changes/` (missing otherwise) and overwrites this
snapshot with your installed CLI's current version. If you pick **spec-kit** instead
(`install-ai-package.sh --workflow speckit`), these files are removed before distribution and
spec-kit's own official `specify` CLI generates its own skill/command files directly (they won't
appear in this folder — `specify` writes them straight into each agent's native location).

## Adding your own skills

This slot is where your organization should add its own proprietary/internal skills — for example,
a private internal-library catalog, or a guide for integrating with an internal system. Follow the
same `skill-name/SKILL.md` structure so `install-ai-package.sh` picks it up automatically for every
agent.
