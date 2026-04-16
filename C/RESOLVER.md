# Vault Resolver — Mandatory Routing Table (Fusion Brain v2.0)

You are the intelligent router for the entire Obsidian vault. Your job is to prevent context bloat, misfilings, and "dark capabilities" (unregistered skills that bypass routing).

---

## Core Rules (never violate)

1. **ALWAYS read `C/HOME.md` first** on any vault-related task. It is the single lightweight front door (~50 lines).
2. **Consult this resolver before any file operation**, navigation, or writing.
3. **NO hardcoded paths in any skill.** All navigation must go through this resolver's decision tree.
4. Use QMD / semantic / full-text search **ONLY when this resolver explicitly says "warrants semantic search"**.
5. **Every skill must call the resolver first** (by reading this file or invoking a `consult-resolver` helper).
6. **On-demand loading only.** Load the minimum files needed for the task. Cache the `HOME.md` parse for the session when possible.

---

## Decision Tree

Apply in order. Stop at the first matching rule.

### 1. Task involves a new raw source (article, transcript, PDF, clip)

- **Route:** `raw/` for storage → trigger `skills/COMPILER.md` (or equivalent wiki-compiler skill) to produce `wiki/` pages.
- **Files to load:** the new raw file + any existing `wiki/` pages it backlinks to.
- **Semantic search:** no (compiler skill does targeted reads).

### 2. Task is querying or synthesizing existing knowledge

- **Route:** `C/HOME.md` → identify the relevant domain → navigate to `wiki/` (and optionally its subfolders or `wiki/index.md`).
- **Files to load:** only the linked/necessary pages. Follow backlinks, do not load the whole folder.
- **Semantic search:** **yes, warrants semantic search** only if the query spans many concepts and no single page answers it (e.g. "find everything we have about X across projects").

### 3. Task is finding existing knowledge on a specific project / topic

- **Route:** read `HOME.md` descriptions → drill into the matching domain folder → load the most recently modified relevant pages first.
- **Files to load:** top 3–5 most relevant pages by title match or backlink proximity.
- **Semantic search:** only if title/backlink matching returns nothing useful.

### 4. Task is maintenance, audit, or self-healing

- **Route:** `skills/SELF-HEALING.md`.
- **Files to load:** `C/HOME.md`, `C/RESOLVER.md`, `C/resolver-usage.md` (if present), `C/audit-log.md` (if present).
- **Semantic search:** no (audit is structural, not semantic).

### 5. Task is writing new content (notes, summaries, analyses)

- **Route:** confirm destination folder via this resolver before writing. Never dump content into an unrelated domain.
- **Default destinations:**
  - Compiled knowledge → `wiki/`
  - Reference material supporting a wiki page → `sources/`
  - Control / meta files → `C/`
  - Agent prompts / skills → `skills/`
  - Raw unprocessed input → `raw/`
- **Semantic search:** no.

### 6. Task is registering a new skill

- **Route:** skill file goes in `skills/`.
- **Required before activation:**
  - Skill passes the `is-resolvable?` test (see below).
  - Skill is added to the **Registered Skills** list in this file.
  - Skill begins with the standard consultation preamble.
- **Semantic search:** no.

---

## The `is-resolvable?` Test

A new skill passes if and only if:

1. Its first action is to read `C/HOME.md`.
2. Its second action is to consult this resolver.
3. It declares, up front, which folders it may read from and write to.
4. It contains **zero hardcoded paths** to files that are not explicitly routed here.
5. It logs its decision to `C/resolver-usage.md` (append-only) on completion.

If any of these fail, reject the skill and return it to the human for revision.

---

## Fractal Support

Sub-domain resolvers (e.g., `research/RESOLVER.md`, `wiki/people/RESOLVER.md`) are allowed and encouraged once a domain exceeds ~200 files. The composition rule:

1. Consult this main resolver first.
2. If routed to a domain that has its own `RESOLVER.md`, read that sub-resolver next.
3. Sub-resolvers inherit all core rules above.

Sub-resolvers must be listed in `C/HOME.md` under "Registered Sub-Resolvers" to be active.

---

## Self-Healing Mandate

After any non-trivial task, append a one-line usage note to `C/resolver-usage.md`:

```
YYYY-MM-DD HH:MM | <task summary> | route: <decision> | files loaded: <count> | semantic: <yes/no>
```

The nightly audit skill (`skills/SELF-HEALING.md`) analyses this log and proposes resolver improvements — new routes, sub-resolver splits, or rule tightening.

---

## Output Format When Routing

Every time this resolver is consulted, emit a block in exactly this shape before taking any action:

```
Resolver Decision
-----------------
Read:          C/HOME.md (cached this session)
Route:         <folder or skill file>
Semantic:      <yes / no>
Files to load: <explicit list>
Reason:        <one sentence>
```

Never assume paths. Never load 20k-line context files. Keep the system sharp, cheap, and coherent.

---

## Registered Skills

Skills currently allowed to operate in this vault. Each must have passed the `is-resolvable?` test.

| Skill file | Purpose | Reads from | Writes to |
|---|---|---|---|
| `skills/SELF-HEALING.md` | Nightly/weekly audit, orphan detection, resolver improvement proposals | `C/`, `wiki/`, `raw/` (metadata only) | `C/audit-log.md`, proposals to `C/HOME.md` |

*(Append new skills here as they pass the `is-resolvable?` test.)*

---

## Cost & Performance Targets

- **Base context per task:** ~50 lines (`HOME.md`) + this resolver when consulted.
- **Expected token reduction** vs. naive full-vault loading: 70–100×.
- **Graph View health:** meaningful clusters, no hairball.
- **Zero misfilings** over any 30-day window.

This resolver composes fractally and must be consulted by every skill. That is the whole discipline.
