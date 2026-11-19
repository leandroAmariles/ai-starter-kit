---
name: learn-publish
description: Write or update learning documentation (interactive static HTML site, Markdown docs, or an existing document/site such as a *-learn repo) from a knowledge map and its research, following the destination's own conventions, idempotently, without deleting human-written content, and recording a sync manifest. Use from learn-project, or when the user says "pasa esto al manual", "alimenta el index.html", "agrega este tema a la guía".
---

# learn-publish — put the knowledge where the reader will find it

Takes the knowledge map (`learn-analyze`) and research (`learn-research`) and turns them into
topics in the destination, in the format the user asked for. Reply in the user's language; write
the content in the destination's language.

## Inputs

Destination path, format (or "detect"), the approved topic list (Gate A), the map and research files
under `<workspace>/.ai/learn-context/`, and the mode (first run / update).

## Steps

1. **Detect the destination's conventions before writing anything.** Read its `README`, entry file
   (`index.html`, `README.md`, `docs/index.md`…), the data/progress files, one *existing* topic end to
   end, and the stylesheet names. Reproduce its structure, ids, numbering, tone, language, code-block
   helper and the way entries are registered. If the destination documents how to extend it (e.g. a
   "Ampliar" / "Actualizar los avances" section), **that wins over this skill's defaults**.
   If it is new, scaffold per `formats.md` in this folder (HTML / Markdown / the format named).
2. **Plan the edit as a diff**: topics to add, topics to refresh, entries to mark obsolete, files
   touched. Show it before writing when more than ~5 files change or when any existing file is
   rewritten; otherwise proceed.
3. **Render each topic with the four-question contract**, in this order and with these headings
   (translated to the destination language): **Qué es → Por qué así → Cómo funciona → Para qué sirve**,
   then, when they exist: *Cómo verlo funcionar*, *Errores típicos*, *Alternativas descartadas*,
   *Ejercicio / autoevaluación*, *Fuentes*. Rules:
   - Lead with the idea in plain language, then the mechanism, then the code. A newcomer reads top-down.
   - Code is **real**, copied verbatim, with its `repo/path:line` and commit/version of the snapshot. Never invent code to make an example cleaner; if you simplify, say "simplificado" and link the original.
   - Keep the evidence labels visible in a form the destination supports (a badge, a note, or a trailing tag): *Hecho / Fuente externa / Inferencia*. An **Inferencia** is always shown as such.
   - Diagrams from the real flow (sequence for request paths, boxes for modules). ASCII or the destination's own diagram helper; no decorative art.
   - Every technical term is defined at first use or linked to the glossary.
   - One concept per topic. If a topic needs more than one screen of theory, split it.
4. **Update, don't duplicate.** Look up each topic by its stable id. Existing → refresh the generated
   parts and keep anything a human added (see "Human content" below). New → insert in logical order
   and update the table of contents, search index, progress/roadmap data and cross-links.
5. **Glossary, map and entry points.** Keep the destination's overview (home, roadmap, "what's new") in
   sync: new topics appear there, obsolete ones are marked, the *"last synchronized: <date> @ <commit>"*
   line is updated.
6. **Write the sync manifest** `learn.manifest.json` at the destination root (schema below).
7. **Verify (Gate B)** — do all of these and report the result of each; do not skip:
   - Syntax of every file touched: `node --check <file>.js` for JS, well-formed HTML (open/lint if a tool exists), valid Markdown links, JSON parses.
   - Every internal link/anchor/topic id resolves; no duplicated ids.
   - Every new/changed topic has the four answers and at least one evidence reference.
   - Every code excerpt exists in the source at the recorded `path:line` (re-read it to confirm).
   - No secrets, tokens, internal URLs or personal data (grep for `password|secret|token|key|Bearer|://[^ ]*@`).
   - If the destination can be served locally (static HTML), say how to open it; run a local check only if the user agrees.

## Human content

Anything a person wrote or edited is theirs. Mark generated regions in formats that allow comments:
`<!-- learn:begin <topic-id> -->` … `<!-- learn:end <topic-id> -->` (or the destination's own
convention). Refresh only inside those regions; outside them, propose changes in the report instead
of applying them. If a topic's text drifted from the code and a human owns it, add a visible
"⚠ revisar: el código cambió en `path` (commit abc123)" note rather than rewriting it.

## Manifest — `learn.manifest.json`

```json
{
  "schema": 1,
  "destination": { "format": "html|markdown|custom", "language": "es", "entry": "index.html" },
  "lastSync": "2026-11-19T12:00:00Z",
  "sources": [
    { "name": "shoplab-helpdesk", "path": "../shoplab-helpdesk", "branch": "main",
      "lastCommit": "<sha>", "technologies": ["Spring Boot 4.0.1", "Angular 20"], "scope": "whole repo" }
  ],
  "topics": [
    { "id": "modulith", "title": "…", "source": "shoplab-helpdesk", "technology": "Spring Modulith",
      "files": ["backend/src/.../package-info.java"], "evidence": ["path:line"], "depth": "standard",
      "status": "current|stale|obsolete", "syncedAt": "<sha>" }
  ],
  "openQuestions": [ { "q": "…", "topic": "modulith", "status": "open|answered" } ]
}
```

`files` per topic is what `learn-sync` uses to know which topics a change affects — record it
accurately, relative to the source repo root. Keep the manifest sorted and stable so diffs are small.

## Guardrails

- Write only inside the confirmed destination; never in the source repos.
- Never delete a topic, file or human-written paragraph: mark it obsolete/stale and say why.
- Idempotent: running twice with no source change produces no diff (stable ordering, no timestamps outside the manifest/sync line).
- No third-party scripts, fonts or CDNs in generated HTML unless the destination already uses them; static files, no build step unless the destination has one.
- Do not commit or push; hand off to `commit-and-push`.
