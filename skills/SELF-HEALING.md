---
name: self-healing-audit
description: Nightly or on-demand audit of the Fusion Brain vault. Detects orphans, broken links, contradictions, misfilings, and proposes resolver improvements.
trigger: "/audit-vault"
---

**First, read `C/HOME.md` (the vault map).**
**Then consult `C/RESOLVER.md` before any file operation. Do not use hardcoded paths.**

---

# Self-Healing Audit Skill — Fusion Brain v2.0

**Trigger:** run nightly (cron / Obsidian Tasks), weekly, or on demand with `/audit-vault`.

**Goal:** keep the vault coherent, prevent orphans and context rot, suggest resolver improvements, and maintain clean Graph View clusters.

**Declared folder access** (for the `is-resolvable?` test):

- **Reads from:** `C/`, `wiki/`, `raw/` (metadata only), `skills/` (metadata only), `sources/` (metadata only).
- **Writes to:** `C/audit-log.md` (append-only), proposals block in `C/HOME.md` (only with human approval flag), `C/resolver-usage.md` (append-only, one line).

---

## Step 1 — Read core files first

1. Read `C/HOME.md` in full.
2. Read `C/RESOLVER.md` in full.
3. Read the last 50 lines of `C/resolver-usage.md` (if it exists).
4. Read the last 50 lines of `C/audit-log.md` (if it exists), to avoid repeating already-proposed fixes.
5. Read `wiki/index.md` if it exists.

Do **not** load the full content of every `wiki/` page. Operate on metadata (titles, link graph, modification times) and only open a page when a specific check requires it.

---

## Step 2 — Health checks (run in order)

Run each check and collect findings. Do not fix anything yet.

### 2.1 Orphans

Find pages in `wiki/` with **zero incoming and zero outgoing links**.

- For each orphan: record path, title, and 1-line summary (first heading or first sentence).
- Propose either: (a) a backlink from the most topically related existing page, or (b) merging into an existing page, or (c) deletion if the page is empty/stale.

### 2.2 Broken links

Scan `wiki/` for `[[wikilinks]]` pointing at non-existent pages.

- For each broken link: record source page, broken target, and surrounding sentence.
- Propose either: (a) create the target page as a stub, (b) rewrite the link to an existing page, or (c) remove the link.

### 2.3 Contradictions

For each cluster of related `wiki/` pages (identified by shared backlinks), look for conflicting factual statements — date mismatches, conflicting definitions, incompatible claims.

- For each contradiction: record the two page paths, the conflicting sentences, and a proposed resolution.
- **Never auto-resolve contradictions.** Flag for human review.

### 2.4 Misfilings

Cross-reference recent files (last 7 days) against the resolver decision tree in `C/RESOLVER.md`.

- A misfiling = a file in a folder the resolver would not have chosen for that content type.
- For each: record current path, proposed path, and one-sentence rationale.
- Propose a `git mv` command for each proposed move.

### 2.5 Resolver traffic analysis

Read `C/resolver-usage.md`. Count routes by frequency.

- Identify the top 5 most common routes.
- Identify any routes hit >50 times in the last week — these may warrant a dedicated sub-resolver.
- Identify any tasks that triggered "semantic search: yes" more than 5 times — these may warrant a more specific route in the decision tree.
- Propose concrete resolver edits (new routes, new sub-resolvers, tightened rules).

### 2.6 File-count drift

Compare the live Dataview counts rendered in `C/HOME.md` against the count values last recorded in `C/audit-log.md`.

- Significant jumps (>20% growth in a week, or any shrinkage) get noted.
- Shrinkage is suspicious — check if files were moved or accidentally deleted.

### 2.7 Graph health (qualitative)

Using the link graph metadata, identify:

- **Emerging clusters** — groups of ≥5 pages with dense mutual linking that do not yet have an index page.
- **Gap clusters** — domains mentioned frequently in `raw/` but with few `wiki/` pages.
- Propose either a new index page or a targeted compile task.

---

## Step 3 — Output deliverables

Produce a single audit report with these sections, in this order:

```markdown
# Vault Audit — YYYY-MM-DD

## Summary
<3–5 bullet points — the headline findings>

## Findings
### Orphans (N)
<list>

### Broken links (N)
<list>

### Contradictions (N) — HUMAN REVIEW REQUIRED
<list>

### Misfilings (N)
<list with proposed `git mv` commands>

### Resolver improvements (N)
<list with exact proposed edits to C/RESOLVER.md>

### File-count drift
<table: folder | last | now | delta>

### Graph health
<emerging clusters, gap clusters>

## Proposed updates to C/HOME.md "Recent Activity"
<exact text to paste>

## Git commit message (if changes applied)
<one line>
```

Append the full report to `C/audit-log.md` with a `## YYYY-MM-DD` heading.

---

## Step 4 — Action rules

- **Safe fixes** (auto-apply if confidence is high):
  - Adding a missing backlink where the target page clearly exists and is topically obvious.
  - Updating `C/HOME.md` "Recent Activity" counts and timestamps.
  - Creating a stub page for a broken link *if* the link appears in ≥3 source pages (clear demand).

- **Human-approval fixes** (propose only, do not apply):
  - Any contradiction resolution.
  - Any file move (`git mv`).
  - Any edit to `C/RESOLVER.md` decision tree.
  - Any deletion.
  - Any merging of pages.

- **Never do:**
  - Rewrite page bodies in bulk.
  - Delete anything without explicit human confirmation.
  - Modify `raw/` files (they are immutable by contract).

---

## Step 5 — Log your run

Append one line to `C/resolver-usage.md`:

```
YYYY-MM-DD HH:MM | self-healing audit | route: skills/SELF-HEALING.md | files loaded: <count> | semantic: no
```

---

## Efficiency notes

- Default to the local Ollama model for this skill. Fall back to cloud only if the contradiction check needs it.
- Keep total context under ~15k tokens per run by operating on metadata first and opening page bodies only when a specific check needs them.
- Run time target: under 5 minutes on a 10k-file vault.

---

## Registration

This skill is pre-registered in `C/RESOLVER.md` under **Registered Skills**. It has passed the `is-resolvable?` test:

1. ✅ First action reads `C/HOME.md`.
2. ✅ Second action consults `C/RESOLVER.md`.
3. ✅ Declares read/write folders explicitly above.
4. ✅ Zero hardcoded paths outside those declared folders.
5. ✅ Logs to `C/resolver-usage.md` on completion.

Run this skill regularly and watch your Karpathy-style graph stay clean and insightful.
