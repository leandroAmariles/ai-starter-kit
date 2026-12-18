---
name: bac-pull-request
description: Open a pull request in a BAC repository using the team's Spanish PR template, learned from the repo's merged PRs (task link, verified checklist, compatibility and the rollback block). Use when the user asks to open or create a PR in a BAC repo ("abre el PR", "crea el pull request").
---

# bac-pull-request — Usage Instructions

## Purpose

BAC reviewers expect a specific PR body, and its rollback block is published as the rollback plan of
the production change request. The `.github/pull_request_template.md` found in a working copy is not
always that template (it may be the generic one installed by this kit, and untracked).

This skill replaces step 7 ("Fill the PR template") of `commit-and-push`. Its other guardrails apply.

## Steps

1. **Read what is already there.** `git fetch origin`, `git status -sb`,
   `git log origin/<default>..HEAD`, `gh pr list --head <branch> --state all`. The user may already
   have committed and pushed: do not create a second commit or a second PR. If the branch is behind
   the default branch, say so.
2. **Learn the current template from merged PRs.**
   ```bash
   gh pr list --state merged --limit 10 --json number,title,body,author
   ```
   Use the most complete recent body written by a person (the one with `rollback:start` markers),
   not an auto-generated summary. If it differs from the skeleton below, the repo wins. Take the
   work item URL pattern and the guide links from those bodies; never invent them.
3. **Review what goes in.** Only the files of the story. Leave out AI kit files (`.ai/`, `.claude/`,
   `.specify/`, `CLAUDE.md`, `ai-bootstrap.sh`), local properties and secrets.
4. **Verify before claiming it.** Run tests, coverage and linters for what changed (Maven:
   `mvn verify` and `mvn checkstyle:check`). If the story asks for a new major version, check whether
   the team means the API version, the `pom.xml` version or both; ask if it is not clear.
5. **Commit and push** if still pending, as in `commit-and-push` steps 3 to 5.
6. **Write the body** in Spanish, outside the repository, and create the PR.
   - Title: `<type>: <story number> <short description>`.
   - `gh pr create --base <default> --head <branch> --title "<title>" --body-file <body>`
7. **Confirm** with `gh pr view <n> --json url,mergeable,statusCheckRollup`. Report the URL, the
   checks still running, the boxes left unchecked and why, and anything still pending (QA, config
   variables per environment).

## Body skeleton

```markdown
# <type>: <story> <short description>

## Descripción:

    * <what changes and why, one line each; include new config variables and dependencies>

## Tarea asignada

* [AB#<story>](<work item URL, same pattern as earlier PRs>)

### Validaciones realizadas

<!-- Sección requerida -->

Mi solicitud satisface cada uno de los siguientes requerimientos:

- [ ] Agregué pruebas para los cambios aquí presentados (aplica para fixes / features)
- [ ] Revisé y actualicé la documentación relacionada (aplica para fixes / features)
- [ ] Compilé localmente antes de subir mis cambios
- [ ] Ejecuté los formateadores (linters) de código localmente éxitosamente

### Tipo de Solicitud de Cambios

<!-- Sección requerida -->

**Esta solicitud de cambios contiene**:

- [ ] :sparkles: [feat]: Nueva característica
- [ ] :bug: [fix]: Un parche para un error
- [ ] :lipstick: :art: [style]  Características o actualizaciones relacionadas con estilos
- [ ] :recycle: [refactor]:  Refactorizar una sección específica de la base de código
- [ ] :zap: [performance]:  Mejoras de Rendimiento
- [ ] :white_check_mark: [test]: Todo lo relacionado con pruebas
- [ ] :memo: [docs]:  Todo lo relacionado con documentación
- [ ] :rewind: [revert]:  Revertir un commit que fallo.
- [ ] :wrench: [other]:  Describir el tipo de cambio.

### ¿Esta solicitud es compatible con la versión actual?

- [ ] Si
- [ ] No

> _Describa la incompatibilidad aquí_

## Información Adicional

* <tests actually run with their results; what is still pending>

## Rollback
<!-- rollback:start -->
1. Revertir el commit de este PR en <default> mediante PR de revert.
2. Ejecutar el pipeline de despliegue para redeploy de la versión previa.
<!-- rollback:end -->

### Responsabilidad

<copy the author and reviewer declarations from the latest merged PR, unchanged>
```

## Guardrails

- Check a box only for something verified in this session. Exactly one change type, unless the change
  really is of two.
- Keep the `rollback:start` / `rollback:end` markers and write real steps between them, adding config
  or data steps when the change needs them. Never leave a TODO.
- Never put tokens, API keys, cookies, hosts or customer data in the body.
- Never merge the PR.
