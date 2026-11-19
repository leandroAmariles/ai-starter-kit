---
name: learn-project
description: Learning-agent orchestrator. Use when the user wants to turn one or more repositories (one or several technologies) into learning/onboarding documentation, or to keep existing documentation fed as the project grows ("documenta este proyecto para que un dev nuevo lo entienda", "alimenta shoplab-learn con lo nuevo", "genera la guía de aprendizaje", "actualiza el manual con los últimos cambios"). Collects the source repos, the destination and the format, then drives learn-analyze → learn-research → learn-publish (first run) or learn-sync (later runs), always explaining what each thing is, why it is done that way, how it works and what it is for.
---

# learn-project — learning agent for onboarding documentation

One entry point. A developer who does not know a project should be able to **understand it by
reading the output**: what each piece is, **why** it was built that way, **how** it works, and
**what it is for**. This skill does not duplicate the rules of the four skills it drives; it
collects inputs, verifies prerequisites, runs them in order and stops at each gate. Reply in the
user's language; write the documentation in the language of the destination (default: the user's).

Sequence: **inputs → prerequisites → learn-analyze → gate A → learn-research → learn-publish → gate B → report**.
Later runs: **inputs → learn-sync → (analyze/research/publish only for what changed) → report**.

## The contract every topic must satisfy

Every topic that reaches the destination answers these four questions, and says where the answer
comes from. A topic missing one of them is not finished.

| Question | What it must contain | Typical evidence |
|---|---|---|
| **Qué es** | One plain-language definition, no jargon left unexplained | the code, the docs of the technology |
| **Por qué así** | The reason this was chosen, and what was discarded | ADRs, specs, PR/commit messages, comments, README. If there is no evidence, say *"no documented; inferred: …"* — never present a guess as the team's decision |
| **Cómo funciona** | The mechanism, with **real** code from the repo (`path:line`), inputs/outputs, the flow | the repo itself |
| **Para qué sirve** | What the reader can do or avoid thanks to it; where it hurts when it is missing | the repo + the technology docs |

Plus, when they exist: *cómo probarlo / ejercicio*, *errores típicos*, *alternativas descartadas*, *fuentes*.

Every statement carries one of three labels (see `learn-analyze`): **Hecho** (verified in the repo),
**Fuente externa** (cited URL/version) or **Inferencia** (reasoned, flagged).

## Step 1 — Collect inputs (ask only what is missing, in one message, with a default for each)

| Input | Required | Default / how to resolve |
|---|---|---|
| Source repo(s) — absolute paths | Yes | The current repo. If the user names several, take them all; **never scan outside the folders the user confirmed**. |
| Destination — where the knowledge goes | Yes | Ask. Either an existing doc/site (e.g. a `*-learn` repo, an `index.html`, a `docs/` folder) or "create a new one". |
| Format | Yes if the destination is new | If the destination exists, **detect and follow its format** (see `learn-publish`). If new: `html` (static, no build, interactive), `markdown`, or the format the user names. |
| Scope | No | Whole repo. Can be narrowed: a module, a technology, a story/PR, "only the data flow". |
| Depth | No | `standard`. `overview` (map + glossary), `standard`, `deep` (code walkthroughs, exercises, discarded alternatives). |
| Audience | No | A developer who knows the language but not this project. |
| Language of the docs | No | The destination's current language, else the user's. |
| May the web be used for external sources? | No | Yes, for official docs only (see `learn-research`). |
| Mode | Auto | **first run** if the destination has no sync manifest; **update** if it does (use `learn-sync`). |

Do not proceed until the source folders and the destination are confirmed. If the destination is a
different repo than the sources, say plainly that **this skill will write files in that other repo**
and get a go-ahead before the first write.

## Step 2 — Verify prerequisites

1. Every source path exists and is readable; note whether each is a git repo (`git rev-parse HEAD`)
   and the current branch/commit — the sync baseline depends on it.
2. The destination path exists (or the user approved creating it). Run `git status --short` there:
   if there are unrelated uncommitted changes, warn and get an explicit go-ahead — the diff of the
   documentation must stay reviewable.
3. Look for an existing sync manifest `learn.manifest.json` at the destination root. Present → update mode.
4. Note which tools exist for external research (web search/fetch). If none, say so: external
   claims will be labelled *no verificado* instead of invented.

## Step 3 — Analyze

Invoke **`learn-analyze`** for each source repo (in parallel when the work is independent and the
agent supports it), with the confirmed scope and depth. It returns a **knowledge map**: the
technologies, patterns, modules, flows, decisions and glossary, each with evidence.

**Gate A:** show the user the *table of contents* the map would produce (topics, one line each,
which repo/technology, depth) and the list of **open questions** (things the code cannot answer,
e.g. "why Kafka and not RabbitMQ?"). Continue only after they confirm or trim it. Questions the
user answers become *Hecho (confirmado por el equipo)*.

## Step 4 — Research

Invoke **`learn-research`** with the knowledge map. It enriches each technology/pattern with the
official explanation (version-pinned to what the repo really uses) and flags where the repo
deviates from the textbook usage. Skip with `depth=overview` or when the user disables the web.

## Step 5 — Publish

Invoke **`learn-publish`** with the map + research and the destination/format. It writes or updates
the documents, never deleting human-written content, and records the sync manifest.

**Gate B:** before reporting, `learn-publish` runs its verification (syntax, links, every topic has
the four answers, no secrets). If anything fails, list it and fix it or ask — do not report success.

## Step 6 — Update runs (the project grew)

If a manifest exists, invoke **`learn-sync`** first. It compares each repo's current commit against
the last documented one, maps the changed files to the topics they affect, and returns three lists:
*topics to refresh*, *new topics to add*, *topics now obsolete*. Run analyze/research/publish **only**
for those, then update the manifest. If nothing relevant changed, say so and stop — do not rewrite
documents for the sake of a new date.

## Step 7 — Final report

- Documents created/modified (paths) and what each now contains, in one line.
- Topics added / refreshed / marked obsolete, per source repo and technology.
- What stays **inferred** or **unverified**, and the open questions still unanswered.
- The baseline recorded (repo → commit) so the next run knows where to continue.
- Files in the destination that the user should commit; suggested next step: review, then `commit-and-push`.

## Guardrails

- Read-only on the source repos: never edit, format, build, or run migrations/tests there unless the user asks; reading `git log/diff/show` is fine.
- Write only inside the confirmed destination. Never touch generated files, lockfiles or `.git`.
- Never copy secrets, tokens, internal hostnames or credentials into documentation — redact (`<secret>`), even if they sit in the repo.
- Never present an inference as a decision of the team, nor an external claim without its source.
- Never delete or rewrite human-authored sections; propose the change and mark the old text instead.
- Do not claim the documentation is complete: state its coverage (what was and was not analyzed) in the report.
