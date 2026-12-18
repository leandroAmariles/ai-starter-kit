---
name: cherry-pick-release
description: Cherry-pick a commit into one or more release branches, each on its own new branch with its own pull request toward that release. Use when the user asks to cherry-pick, backport or port a fix/commit to release branches ("cherry pick a release", "lleva este commit a las releases").
---

# cherry-pick-release — Usage Instructions

## Purpose

Takes one commit (often a merged PR on the default branch) to several release lines: one new branch
and one PR per release, built and tested before pushing.

## Input

- Commit SHA (one or more).
- Target release branches. Ask for whatever is missing; never guess a target.

## Steps

1. **Fetch and resolve the targets.** `git fetch origin --prune`, then check each name against
   `git branch -r`. A name can be a tag and not a branch (user says `release-1.4.0`, the repo has tag
   `1.4.0` and branch `release-1.4.x`): compare `git log -1` of both, and use the branch only if the
   match is unambiguous. Say so in the final report; otherwise ask.
2. **Inspect the commit.** `git show --stat --format='%H %P%n%B' <sha>`.
   - Two parents means a merge commit: cherry-pick with `-m 1`, after confirming that
     `git diff <sha>^1 <sha>` is exactly the intended change.
   - Skip, and report, any target that already has the change (`git branch -r --contains <sha>`, or
     the same patch under another SHA: `git log origin/<release> --grep <sha>`).
3. **One worktree and branch per target**, so the user's working copy is not touched. Keep the
   worktree path short (Windows path limit). Branch name `fix/cherry-pick-<slug>-<line>` (use the
   prefix that matches the change type), unless the repo has its own convention.
   ```bash
   git worktree add --no-track -b <branch> <tmp>/<line> origin/<release>
   git -C <tmp>/<line> cherry-pick -x [-m 1] <sha>
   ```
   Keep `-x` so the original SHA stays in the message. Add any commit trailer the agent's rules require.
4. **Conflicts:** stop on that target, show the conflicting files and hunks, and ask. Never resolve
   by taking one side wholesale. Continue with the targets that applied cleanly.
5. **Verify each branch** before pushing: tests and linters for the affected modules and their
   dependencies (Maven: `mvn test checkstyle:check -pl <modules> -am`). Run the branches in parallel,
   one log file each. A failing branch is not pushed; report the output.
6. **Push and open one PR per target.** `git push -u origin <branch>` (never `--force`). Check for an
   existing PR (`gh pr list --head <branch> --state all`), then
   `gh pr create --base <release> --head <branch> --body-file <body>`. Fill the body from
   `.github/pull_request_template.md` following `commit-and-push` step 7, and include the original
   SHA and PR, whether there were conflicts, and only the tests actually run.
7. **Confirm** base, commit count and mergeability with `gh pr view <n> --json baseRefName,commits,mergeable`.
8. **Clean up** the worktrees created here. If `git worktree remove` reports untracked files, look at
   them first; use `--force` only for build output or auto-generated files. For long paths on Windows
   use `git -c core.longpaths=true worktree remove <path>`. If a folder still cannot be deleted, tell
   the user its full path.
9. **Report** a table: release, branch, PR URL; plus skipped targets and anything assumed.

## Guardrails

- Invoking this skill covers pushing the new branches and opening the PRs, never merging them.
- Never commit or push directly to a release or default branch.
- Never remove a worktree or branch this run did not create.
