# Vault Knowledge Map — Fusion Brain v2.0

**Last updated:** `=dateformat(date(today), "yyyy-MM-dd")`
**Purpose:** This is the single front door for all agents. Read this file first. Never load the entire vault.

---

## Core Domains

```dataviewjs
const folders = [
  { path: "raw",     desc: "Raw incoming sources (transcripts, articles, PDFs, clips). Never edit directly.", owner: "Human / agent ingest" },
  { path: "wiki",    desc: "Compiled, clean, interlinked knowledge base (Karpathy style). Concepts, entities, summaries, backlinks. This is what the Graph View shows.", owner: "Agent (LLM compiler)" },
  { path: "sources", desc: "Supporting reference material (citations, datasets, attachments).", owner: "Agent" },
  { path: "skills",  desc: "Agent skills and prompts. Every skill must consult the resolver.", owner: "Human / agent" },
  { path: "C",       desc: "Control & coordination files (this HOME.md, RESOLVER.md, logs).", owner: "System" },
];
for (const f of folders) {
  const count = dv.pages(`"${f.path}"`).length;
  dv.paragraph(`- **${f.path}/** (${count} files): ${f.desc} — *Owner: ${f.owner}*`);
}
```

*(If the block above shows as code instead of a list, install the Dataview plugin and enable JavaScript queries — see `HOW-TO-INSTALL.md`, Step 4.)*

---

## Quick Navigation Rules

- Start here for any task involving the vault.
- Navigate to specific domain folders only after reading the relevant one-line description above.
- For semantic or full-text search across many files → ask the resolver first. Do not run broad search unless `C/RESOLVER.md` explicitly approves it.
- Never load a folder wholesale. Load only the files the resolver routes you to.

---

## Agent Instruction

Always read this entire file first (≈50 lines). It is your shared knowledge map. Decide the route from here by consulting `C/RESOLVER.md`. Load additional files only when the resolver explicitly routes you. Keep this file under 60 lines of hand-written content forever — the Dataview blocks stay dynamic.

---

## Recent Activity

```dataview
TABLE WITHOUT ID
  file.link AS "File",
  dateformat(file.mtime, "yyyy-MM-dd HH:mm") AS "Modified"
FROM "raw" OR "wiki"
SORT file.mtime DESC
LIMIT 5
```

- Last ingest: *(updated by self-healing skill)*
- Last compile: *(updated by self-healing skill)*
- Last audit: *(updated by self-healing skill)*

---

## Registered Sub-Resolvers

*(Add sub-resolver paths here as the vault grows. Example:)*

- `research/RESOLVER.md` — routes inside the research domain.
- `wiki/people/RESOLVER.md` — routes inside the people sub-graph.

---

*Fusion Brain v2.0 — Karpathy LLM Wiki + Tan Resolvers + Valle Reyes Main MD.*
