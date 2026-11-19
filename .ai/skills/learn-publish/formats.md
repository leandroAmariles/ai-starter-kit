# Formats — what `learn-publish` scaffolds when the destination is new

Only used when the destination does not exist yet or has no convention to follow. If it does,
follow the destination (see SKILL.md step 1). Reference implementation of the `html` format:
the `shoplab-learn` repository (static HTML + CSS + JS, no build).

## `html` — static interactive site (no build, no dependencies)

```
<dest>/
├── index.html              ← shell: sidebar, search box, theme toggle, <main id="view">
├── README.md               ← how to open it, how to extend it, last sync line
├── learn.manifest.json     ← sync manifest (see SKILL.md)
├── css/styles.css          ← light/dark via CSS variables; readable at 80 chars; print-friendly
└── js/
    ├── app.js              ← hash router, sidebar, search (Ctrl+K), "learned" progress in localStorage
    ├── highlight.js        ← tiny syntax highlighter (or none; plain <pre><code> is fine)
    ├── progress.js         ← one file holding what is built / pending (read by home + roadmap)
    └── content/
        ├── sections.js     ← SECTIONS = [{ id, title, blurb }]
        └── sN-<name>.js    ← TOPICS.push({ id, section, num, title, tagline, theory, keypoints, code, quiz })
```

Topic data model (one object per topic; **data, not markup**, so sync can update it surgically):

```js
TOPICS.push({
  id: 'stable-kebab-id',            // never changes; the manifest and links use it
  section: '3', num: '3.1',
  title: '…', tagline: 'one line: what you will understand',
  evidence: 'Hecho | Fuente externa | Inferencia',
  theory: String.raw`<p><b>Qué es:</b> …</p><p><b>Por qué así:</b> …</p>…`,
  keypoints: ['…'],
  code: [{ title, file: 'repo/path:line', lang, code: String.raw`…verbatim…`, notes: [] }],
  sources: [{ title, url, version, accessed }],
  quiz: [{ q, options: [], answer: 0, why: '…' }]
});
```

Rules: escape `${` inside template literals (use `${'$'}{`); no `eval`, no inline event handlers,
render user/source text with `textContent` unless it is the trusted topic HTML; the page must work
opened from `file://`. Add an `aria-label` to every control, keep contrast ≥ 4.5:1, respect
`prefers-color-scheme`. Multi-repo sites: one section per source repo or technology, and a
"Mapa del sistema" topic that shows how the repos connect.

## `markdown` — docs folder (renders on GitHub/GitLab/IDE)

```
<dest>/
├── README.md               ← index: what this is, reading order, last sync line
├── learn.manifest.json
├── 00-overview.md          ← the system in one page + diagram
├── 01-architecture.md
├── 02-technologies.md      ← table: tech | version | role | why
├── 10-flows/<flow>.md      ← one file per end-to-end journey
├── 20-patterns/<pattern>.md
├── 30-modules/<module>.md
├── 90-decisions.md         ← decisions + discarded alternatives
├── 95-open-questions.md
└── 99-glossary.md
```

One topic per file, the same four-heading contract in every file, relative links only, diagrams in
` ```mermaid ` blocks when the host renders them (else ASCII). Wrap generated regions in
`<!-- learn:begin id -->`/`<!-- learn:end id -->`.

## Existing single document (`ARCHITECTURE.md`, a wiki page, a Confluence/Docs file)

Add or refresh a section per topic under the document's own headings; keep its numbering and
voice; touch nothing outside generated regions. If the target is a connector the host provides
(Confluence, Google Docs…), use that connector's own tooling and keep the same section contract.

## Anything else the user names (slides, PDF, wiki)

Produce the Markdown form first (it is the source of truth), then convert with the host's tooling.
