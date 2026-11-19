---
name: learn-sync
description: Incremental update of learning documentation as the source project grows. Compares each documented repo's current commit with the last synchronized one in learn.manifest.json, maps changed files to the topics they affect, and reports which topics to refresh, which new ones to add and which are obsolete - so only that part is re-analyzed and re-published. Use from learn-project in update mode, or when the user says "actualiza el manual", "qué cambió desde la última vez", "sincroniza la guía con el repo".
---

# learn-sync — keep the documentation fed as the project grows

Documentation rots the moment the code moves. This skill finds *exactly* what moved since the last
sync, so the agent refreshes that and nothing else. It never rewrites a document itself; it hands
a precise work list to `learn-analyze` / `learn-research` / `learn-publish`. Reply in the user's language.

## Inputs

Destination path (must contain `learn.manifest.json`; if not, this is a first run → use `learn-project` Step 3 instead).

## Steps

1. **Load the manifest** and, for every source: confirm the path exists, read the current `HEAD`, branch and
   the manifest's `lastCommit`. If the source moved branch, say so and ask which one to follow.
   If `lastCommit` is not an ancestor of `HEAD` (rebase/force-push), fall back to comparing file content hashes
   of each topic's `files`, and say the history was rewritten.
2. **Collect the change set** per source, read-only, from the oldest `syncedAt` among its topics (normally `lastCommit`):
   `git diff --name-status <base>..HEAD`, `git log --oneline <base>..HEAD`, and uncommitted work only if the user asks.
   Ignore noise: lockfile-only churn, formatting-only changes (`git diff -w --stat`), generated folders, `.idea/`, build output.
   Keep renames (`R`) — they relocate topics' evidence rather than invalidate it.
3. **Map changes to topics.**
   - Changed file ∈ a topic's `files` → that topic is **stale** (note whether the cited `path:line` still exists and still matches).
   - Dependency/version bump in a manifest (`pom.xml`, `package.json`, `go.mod`…) → every topic of that technology is stale; if the major changed, `learn-research` must re-check the docs for the new version.
   - New module/package/service/endpoint/migration/workflow with no topic → **new topic** candidate (by the criteria of `learn-analyze` §3-5).
   - Topic whose every file was deleted, or whose technology is gone → **obsolete** (never delete; mark it).
   - New ADR/spec/decision documents or commit messages that explain a *why* previously listed as open → resolve that **open question**.
4. **Classify impact** so the user can choose how much to refresh: *high* (behavior, flow or public contract changed), *medium*
   (internal change under an existing explanation), *low* (rename/move, comment/test-only). Low-impact items only refresh evidence refs.
5. **Return the work list** (also saved to `<workspace>/.ai/learn-context/sync-plan.md`):

   ```
   # Sync plan — <date>
   <repo>: <lastCommit> → <HEAD>  (N commits, M files relevant, K ignored)
   ## Refresh   topic-id | impact | files changed | commits (sha subject) | what to re-check
   ## Add       proposed topic | why it matters | evidence files
   ## Obsolete  topic-id | reason | evidence
   ## Resolved open questions   question | answered by (path / commit)
   ## Unchanged  count (listed only on request)
   ```

6. **Gate**: show the plan and wait for the user's go-ahead (or their trimming) before any document is touched.
   If nothing relevant changed, state it plainly with the compared commits and stop — no rewrite, no new date.
7. After `learn-publish` finishes, **advance the baseline** only for what was truly synchronized: each refreshed/added topic gets
   `syncedAt` = the `HEAD` that was analyzed (not a later one). The source's `lastCommit` advances to that `HEAD` **only if the whole
   plan was executed**; if the user trimmed it, `lastCommit` stays and the untouched topics keep their old `syncedAt` and stay `stale`,
   so a partial run is never recorded as a full one. Update `lastSync`.

## Guardrails

- Read-only on the source repos; writes only the sync plan (scratch) here — the manifest is written by `learn-publish`.
- Never mark a topic current because its files did not change if its *technology version* did.
- Never advance a baseline past commits that were not analyzed.
- Be explicit about what was ignored as noise, so the user can overrule it.
