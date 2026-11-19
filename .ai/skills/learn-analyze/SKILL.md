---
name: learn-analyze
description: Read-only analysis of a source repository (one or several technologies) that produces an evidence-backed knowledge map for onboarding docs - technologies and versions, architecture, patterns in use, modules, end-to-end flows, decisions and glossary, each explained as what / why / how / for what with path:line evidence. Use from learn-project, or whenever the user asks "qué patrones usa este repo", "cómo funciona este proyecto", "explícame esta arquitectura" for documentation purposes.
---

# learn-analyze — turn a repo into a knowledge map

Reads a repository and returns what a newcomer needs to understand it. It **never edits** the
repo. Its output feeds `learn-research` and `learn-publish`. Reply in the user's language.

## Inputs

Source path (required), scope (default: whole repo), depth (`overview` | `standard` | `deep`),
and the previous knowledge map / manifest if this is an update (so unchanged topics are reused).

## Evidence labels (mandatory on every statement)

| Label | Meaning | Allowed source |
|---|---|---|
| **Hecho** | Verified in this repo | file `path:line`, config, test, ADR, `git log` message |
| **Hecho (confirmado)** | The team answered it | the user's reply in this session |
| **Fuente externa** | Said by the technology's docs | filled later by `learn-research` (URL + version) |
| **Inferencia** | Reasoned from the evidence, not written anywhere | must be worded "parece que…" / "probablemente…" and listed in open questions |

Never upgrade an inference to a fact. A *why* with no written source is an inference, and the
honest sentence is "la razón no está documentada".

## Steps

1. **Orient (cheap first).** Read, in this order, whatever exists: `README*`, `CLAUDE.md`/`AGENTS.md`/`GEMINI.md`,
   `docs/`, ADRs (`docs/adr`, `adr/`, `decisions/`), `specs/` or `openspec/`, `CHANGELOG*`, architecture docs.
   Existing prose is the best source of *why*; record it with its path rather than rephrasing from memory.
2. **Detect technologies and exact versions** from manifests, not from imports alone: `pom.xml`/`build.gradle*`,
   `package.json` + lockfile, `pyproject.toml`/`requirements*.txt`, `go.mod`, `Dockerfile`/`docker-compose*`,
   `*.tf`, `k8s/`/Helm/Kustomize, CI (`.github/workflows`), DB migrations, `application*.yml`.
   Record `technology → version → where it is declared → role in the system`. Several technologies per repo is the normal case; one map section each.
3. **Map the structure.** Modules/packages and their boundaries, layers, entry points (controllers, handlers, `main`,
   consumers, jobs, routes), the persistence model, external integrations, configuration surface. Prefer
   the repo's own tooling when present (`neo4j-architecture-graph` if installed, generated module docs, `tree` of source roots).
   Do not read generated or vendored folders (`target/`, `node_modules/`, `dist/`, `.git/`).
4. **Identify patterns.** For each recurring structure (hexagonal ports/adapters, CQRS, event sourcing, reactive
   streams, repository, saga, outbox, feature flags, retries/circuit breakers, caching, RAG pipeline, GitOps…)
   find **2+ occurrences** or an explicit declaration (ADR, annotation, package naming) before naming it a pattern.
   Give the canonical example (`path:line`) and every deviation worth knowing.
5. **Trace flows.** Pick the 2-5 journeys that explain the system (e.g. "a user asks a question", "a document is
   ingested", "a deploy reaches production") and trace each step across files/services: who calls whom, with what
   input/output, where it can fail. Use the actual code; quote the minimum lines that carry the meaning.
6. **Recover the why.** For each significant choice search: ADRs → spec/plan/design files → `git log -S`/`git log --follow`/
   `git blame` on the line → PR/issue references in commits → code comments → README. Record the *alternatives that
   were discarded* when written. If nothing exists, add it to **open questions** instead of guessing.
7. **Build the glossary** — every domain or technical term a newcomer would stumble on, defined in one sentence with the place it appears.
8. **Find the "how to see it working"**: commands to run, tests that demonstrate the behavior, endpoints, dashboards — only ones you verified exist.
9. **Sizing.** `overview`: sections 1, 2, 7 only. `standard`: all sections, code excerpts ≤ 25 lines. `deep`: also
   walkthroughs per file, discarded alternatives, exercises, failure modes.
10. **Persist** the map (not in chat) at `<workspace>/.ai/learn-context/<repo-name>.md` (create the folder; add it to
    `.gitignore` if it is not ignored). It is scratch input for the next skill, not a deliverable.

## Output — knowledge map (structure of the file)

```
# Knowledge map — <repo> @ <commit sha> (<branch>, <date>)
Scope: … | Depth: … | Not analyzed: … (be explicit)

## 1. Overview            what the system is, who uses it, the one-paragraph story
## 2. Technologies        table: technology | version | declared in | role | why chosen (label)
## 3. Architecture        style, modules/boundaries, layers, diagram-ready edges (A → B: reason)
## 4. Patterns            per pattern: what / why here / how (path:line) / what for / deviations
## 5. Flows               per flow: ordered steps with path:line, data in/out, failure points
## 6. Decisions           per decision: choice, reason, alternatives discarded, source (label)
## 7. Glossary            term — definition — where it appears
## 8. Run & observe       verified commands/tests/endpoints
## 9. Topic list          proposed topics, each: id, title, one line, repo, technology, depth, evidence files
## 10. Open questions     what the repo cannot answer (one line each, with the question to ask the team)
```

Every item in sections 2-6 uses the four-question contract of `learn-project` (qué es / por qué / cómo / para qué)
and an evidence label. Section 9 is what the user approves at Gate A.

## Guardrails

- Read-only on the source. No builds, installs, migrations or network calls from here (research is `learn-research`).
- Stay inside the confirmed path; never follow symlinks outside it.
- Redact secrets: when a config holds a credential, record that the key exists and where, never its value.
- Excerpts are copied verbatim with their `path:line`; never paraphrase code as if it were quoted.
- State coverage honestly (files/modules skipped, truncated, unparsable). Do not claim a full understanding of a repo you sampled.
- Do not invent a pattern name to make the map look tidy; "no clear pattern, ad-hoc" is a valid finding.
