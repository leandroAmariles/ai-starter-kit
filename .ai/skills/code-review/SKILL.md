---
name: code-review
description: Review code comments placed in a specification's implemented code, extracting each comment alongside its code block before and after into a code-review.md file inside the specification directory. Use when code comments/feedback are placed during or after specification implementation, or when explicitly requested via /code-review.
---

# code-review — Usage Instructions

## Purpose

When review comments, feedback annotations, or tasks (such as `// REVIEW:`, `// TODO:`, `// FIXME:`,
or inline reviewer notes) are placed in the code implemented for a specification, this skill captures
each comment along with the relevant code block **before** and **after**, compiling them into a
structured `code-review.md` file located directly in the active specification directory.

This provides an auditable, transparent record of all code review observations and ensures that
feedback is tracked and resolved without losing the context of the code that motivated the review.

## When to use it

- **Automatic invocation**: As defined in `<AI_ROOT>/rules/code-review.md`, whenever comments are
  added or detected in the code implemented or modified as part of an active specification
  (`/opsx-apply`, `/speckit-implement`, or manual code review).
- **Explicit invocation**: When the user requests a code review of the changes implemented for a spec
  (e.g., `/code-review`, "revisa los comentarios en el código", "genera el code review").
- **Review reconciliation**: When inspecting implemented changes against PR or peer feedback before
  archiving or committing.

Do **not** use it to:
- Generate a generic static code analysis report unrelated to an active specification or code comments.
- Modify application code without explicit user direction to apply the review recommendations.

## Specification Directory Resolution

The `code-review.md` file must **always** be created inside the directory of the active specification:

1. **OpenSpec workflow**:
   - Resolve the active change name (e.g. `openspec/changes/<change-name>/`).
   - Destination file: `openspec/changes/<change-name>/code-review.md`.
2. **spec-kit workflow**:
   - Resolve the active feature folder under `specs/<slug>/` (matching `.specify/feature.json` or current branch).
   - Destination file: `specs/<slug>/code-review.md`.
3. **Fallback (no spec-driven workflow configured)**:
   - Destination file: `code-review.md` at the repository root.

Never place `code-review.md` in `src/` or arbitrary package folders.

## Steps

1. **Identify the active specification and changed files**:
   - Check which change or feature is currently active (e.g. `openspec list --json`, `.specify/feature.json`,
     or `git branch --show-current`).
   - Identify the set of files touched by the implementation using `git diff <base>...HEAD` and uncommitted
     changes (`git status`, `git diff`), where `<base>` is the target branch (e.g. `main`/`master`).
   - Only scan files touched by this implementation; do not scan third-party dependencies or unrelated modules.

2. **Scan for code comments**:
   - Inspect the modified lines and surrounding context for comments, including:
     - Inline review markers: `// REVIEW:`, `// TODO:`, `// FIXME:`, `// NOTE:`, `// HACK:`.
     - Block comments with feedback: `/* REVIEW ... */`, `/* TODO ... */`.
     - Direct comments placed by the user/reviewer in recently committed or uncommitted code changes.

3. **Extract Context for each comment**:
   For every comment found, determine:
   - **Ubicación (Location)**: Relative file path and line number/range.
   - **Comentario (Comment)**: Exact text of the comment.
   - **Bloque Antes (Before)**:
     - If the comment points out an issue or suggestion on existing code: extract the code block as it
       stood when the comment was added (or the existing implementation requiring adjustment).
     - If the comment has already been resolved: retrieve the original code block prior to the fix
       (from git diff/history).
   - **Bloque Después (After)**:
     - If the comment has already been addressed: extract the resulting code block after the fix.
     - If the comment is pending action: provide the proposed/recommended code block that resolves the
       observation, or mark the expected change.
   - Include 2-5 lines of context before and after the critical block so the code snippet is readable
     and self-contained.

4. **Generate or Update `code-review.md`**:
   - If `code-review.md` already exists, preserve any human-written notes or resolutions, and update or
     append new findings idempotently.
   - Use the structured format defined below.

5. **Report to the user**:
   - Summarize the total number of comments detected, their status (pending vs. resolved), and the
     path to `code-review.md`.

## Structure of `code-review.md`

```markdown
# Code Review — <spec-or-change-name>

> Resumen de observaciones y comentarios en el código implementado para la especificación.

## Resumen

- **Especificación / Cambio**: `<spec-or-change-name>`
- **Fecha**: YYYY-MM-DD
- **Total comentarios**: <count>
- **Pendientes**: <count>
- **Resueltos**: <count>

| # | Archivo | Línea | Comentario | Estado |
|---|---|---|---|---|
| 1 | `src/main/java/.../PaymentService.java` | 42 | Validar límite de crédito antes de debitar | Pendiente |

---

## Hallazgos detallados

### 1. `src/main/java/.../PaymentService.java` (Línea 42)

**Comentario:**
> // REVIEW: Validar límite de crédito antes de debitar en cuentas corporativas

**Código Antes (Before):**
```java
public Mono<PaymentResponse> processPayment(PaymentRequest request) {
    return accountRepository.findById(request.getAccountId())
        .flatMap(account -> debit(account, request.getAmount()));
}
```

**Código Después (After):**
```java
public Mono<PaymentResponse> processPayment(PaymentRequest request) {
    return accountRepository.findById(request.getAccountId())
        .filter(account -> account.hasSufficientLimit(request.getAmount()))
        .switchIfEmpty(Mono.error(new BusinessException(ErrorCode.CREDIT_LIMIT_EXCEEDED)))
        .flatMap(account -> debit(account, request.getAmount()));
}
```

**Estado**: Pendiente | Resuelto
**Acción / Notas**: Aplicar validación con filtro reactivo y código de error correspondiente.
```

## Guardrails

- **Read-only on source code by default**: Do not modify application source files unless the user
  explicitly requests applying the fixes in `code-review.md`.
- **Accurate verbatim comments**: Do not paraphrase or invent comments that do not exist in the code.
- **Scoped to the specification**: Only process comments in files touched by the current change/feature.
- **Preserve file integrity**: Keep `code-review.md` within the specification folder; never commit
  temporary files.
