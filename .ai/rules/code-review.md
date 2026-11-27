# Code review from implementation comments

Applies whenever review comments, feedback annotations, or tasks (`// REVIEW:`, `// TODO:`, `// FIXME:`,
or inline reviewer notes) are placed in the code implemented or modified for a specification
(`/speckit-implement`, `/opsx-apply`, or during code review).

## When

Triggered automatically whenever:
1. Comments are added or detected in code files touched by the current specification/change.
2. The user requests a review of implemented code (e.g. `/code-review`, "revisa los comentarios").

## What to generate

A single file `code-review.md` located inside the **spec folder being worked on**:

- **OpenSpec**: `openspec/changes/<change-name>/code-review.md`
- **spec-kit**: `specs/<slug>/code-review.md` (the directory in `.specify/feature.json` or active branch)
- **Fallback**: `./code-review.md` at the repository root if no spec framework is active.

Never place `code-review.md` in `src/`. If the file exists, update it in place: preserve human comments
and resolutions while updating the extracted code blocks.

## Content requirements

For every comment detected in the implemented code:

1. **Exact comment**: Quote the verbatim comment text and author/type if present.
2. **File and location**: Relative file path and line number range.
3. **Código Antes (Before)**: The code block prior to the change, or the original code snippet
   containing/motivating the comment.
4. **Código Después (After)**: The code block after the change is resolved, or the proposed/recommended
   code snippet addressing the comment.
5. **Status**: Clearly indicate whether the item is `Pendiente` (Pending) or `Resuelto` (Resolved).

See `<AI_ROOT>/skills/code-review/SKILL.md` for the detailed workflow and markdown template.
