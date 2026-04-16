# Fusion Brain v2.0 — How To Install

**A step-by-step install guide for the Karpathy LLM Wiki + Garry Tan Resolvers + Mario Valle Reyes Main MD fusion, wired into an Obsidian vault.**

This guide walks you through installing the other three files in this set (`HOME.md`, `RESOLVER.md`, `SELF-HEALING.md`), turning your vault into a Git repo, enabling Dataview for live file counts, and migrating your existing Claude Code skills to use the resolver.

Follow the steps in order. Each step is small and reversible.

---

## What you are building

A local-first, self-compounding knowledge vault with three coordinated layers:

1. **Knowledge layer (Karpathy)** — raw sources flow into `raw/`, the LLM compiles them into clean interlinked pages in `wiki/`.
2. **Routing layer (Tan)** — `C/RESOLVER.md` is the mandatory decision tree every skill consults before touching the vault.
3. **Front door (Valle Reyes)** — `C/HOME.md` is a ~50-line map every agent reads first.

Plus a nightly self-healing audit that detects orphans, broken links, contradictions, and misfilings.

---

## Prerequisites

- **Obsidian** installed with a vault you are willing to restructure (or a fresh vault).
- **Git** installed on your machine (`git --version` should return a version).
- **Claude Code** (or another agent runtime) configured against the vault.
- Optional: **Ollama** with a local model (e.g. `qwen2.5` or `llama3.1`) for local-first operation.

---

## Step 1 — Create the folder structure

Open a terminal at the root of your Obsidian vault and run:

```bash
cd /path/to/your/vault
mkdir -p C raw wiki sources skills
```

You should now have:

```
your-vault/
├── C/          # Control & coordination (HOME, RESOLVER, logs)
├── raw/        # Raw incoming sources — never edit by hand
├── wiki/       # Compiled interlinked knowledge (the Graph View layer)
├── sources/    # Supporting reference material
└── skills/     # Agent skills including self-healing
```

---

## Step 2 — Install the three core files

Copy the other three files from this set into the correct locations:

| File from this set | Goes to |
|---|---|
| `HOME.md` | `C/HOME.md` |
| `RESOLVER.md` | `C/RESOLVER.md` |
| `SELF-HEALING.md` | `skills/SELF-HEALING.md` |

On macOS / Linux:

```bash
cp HOME.md        /path/to/your/vault/C/HOME.md
cp RESOLVER.md    /path/to/your/vault/C/RESOLVER.md
cp SELF-HEALING.md /path/to/your/vault/skills/SELF-HEALING.md
```

On Windows PowerShell:

```powershell
Copy-Item HOME.md         "C:\path\to\your\vault\C\HOME.md"
Copy-Item RESOLVER.md     "C:\path\to\your\vault\C\RESOLVER.md"
Copy-Item SELF-HEALING.md "C:\path\to\your\vault\skills\SELF-HEALING.md"
```

Open Obsidian and confirm all three files are visible in the file explorer.

---

## Step 3 — Initialize Git for versioning and rollback

Git turns every compile into a checkpoint you can roll back to.

From the vault root:

```bash
cd /path/to/your/vault
git init
```

Create a `.gitignore` to keep Obsidian's workspace clutter out of version control:

```bash
cat > .gitignore <<'EOF'
# Obsidian workspace files
.obsidian/workspace*
.obsidian/cache
.obsidian/plugins/*/data.json

# OS
.DS_Store
Thumbs.db

# Temp
*.tmp
*.bak
EOF
```

Make your first commit:

```bash
git add .
git commit -m "Fusion Brain v2.0 — initial vault baseline"
```

Optional — push to a private remote for off-machine backup:

```bash
git remote add origin git@github.com:YOUR_USERNAME/your-vault.git
git branch -M main
git push -u origin main
```

### Recommended: the Obsidian Git plugin

Install from Community Plugins → search **"Obsidian Git"** → enable. Then in its settings:

- **Vault backup interval**: `30` minutes (auto-commits in the background).
- **Commit message**: `vault: {{date}} {{hostname}}`.
- **Pull on startup**: on (if you sync across machines).

Every successful compile from your agent now becomes a commit you can `git log` and `git revert`.

---

## Step 4 — Install Dataview for live file counts

`HOME.md` uses Dataview queries to keep file counts current automatically.

1. In Obsidian, open **Settings → Community plugins → Browse**.
2. Search **"Dataview"** → Install → Enable.
3. In **Settings → Dataview**, turn on **"Enable JavaScript Queries"** and **"Enable Inline JavaScript Queries"**.

Open `C/HOME.md`. The Dataview blocks inside it will now render live counts instead of the placeholder `~XXX` numbers.

### How the file-count query works

The block inside `HOME.md` looks like this:

````markdown
```dataviewjs
const folders = ["raw", "wiki", "sources", "skills", "C"];
for (const f of folders) {
  const count = dv.pages(`"${f}"`).length;
  dv.paragraph(`- **${f}/**: ${count} files`);
}
```
````

It walks each domain folder and prints a live count every time `HOME.md` is rendered. No manual updates needed.

---

## Step 5 — Wire your existing Claude Code skills into the resolver

Every skill in your `skills/` folder needs to consult the resolver before doing anything. For each existing skill file, add these two lines at the very top of the skill body (right after any YAML frontmatter):

```markdown
**First, read `C/HOME.md` (the vault map).**
**Then consult `C/RESOLVER.md` before any file operation. Do not use hardcoded paths.**
```

If you want a one-shot migration, run this from the vault root (requires `sed`, so macOS/Linux/WSL):

```bash
cd /path/to/your/vault/skills
for f in *.md; do
  if ! grep -q "C/RESOLVER.md" "$f"; then
    printf '**First, read `C/HOME.md` (the vault map).**\n**Then consult `C/RESOLVER.md` before any file operation. Do not use hardcoded paths.**\n\n%s' "$(cat "$f")" > "$f.new" && mv "$f.new" "$f"
    echo "Migrated: $f"
  else
    echo "Skipped (already migrated): $f"
  fi
done
```

Commit the migration:

```bash
cd /path/to/your/vault
git add skills/
git commit -m "skills: wire all skills into C/RESOLVER.md"
```

---

## Step 6 — Register the self-healing skill

Open `C/RESOLVER.md` and confirm the self-healing skill is listed in the **Registered Skills** section (it is, by default, in the file shipped in this set). If you renamed the skill file or moved it, update the path in the resolver to match.

Run it once manually to baseline the vault. In your Claude Code session:

```
Run the skill at skills/SELF-HEALING.md against the current vault. Produce the audit report only — do not apply changes yet.
```

Review the report. If it flags anything surprising, fix those issues first before enabling automated changes.

---

## Step 7 — (Optional) Switch to local-first with Ollama

If you want zero data leakage by default:

1. Install Ollama: https://ollama.com
2. Pull a capable model:
   ```bash
   ollama pull qwen2.5:14b
   ```
3. Point your Claude Code config at the local endpoint for routine compile/audit tasks, keeping the Anthropic API as an opt-in fallback for harder reasoning.

The resolver does not care which model runs it — it just enforces the routing discipline.

---

## Step 8 — First end-to-end test

Drop a test article into `raw/`:

```bash
echo "# Test article\n\nSome content about Bayesian inference and Kelly sizing." > /path/to/your/vault/raw/test-article.md
```

In Claude Code, ask:

> Ingest `raw/test-article.md` into the wiki.

A correctly wired agent should:

1. Read `C/HOME.md` first (~50 lines).
2. Consult `C/RESOLVER.md`.
3. Emit a **Resolver Decision** block naming the route.
4. Compile a new page into `wiki/` with backlinks, not touching unrelated folders.
5. Leave `raw/test-article.md` untouched.

If any of those steps is skipped, the skill is not properly wired — go back to Step 5.

Commit the result:

```bash
cd /path/to/your/vault
git add .
git commit -m "wiki: first test ingest"
```

---

## Step 9 — Schedule the nightly audit

Pick one of these, whichever fits your workflow:

- **Manual** — run the self-healing skill weekly with `/audit-vault`.
- **Obsidian Tasks / cron** — on macOS/Linux, a cron entry that triggers a headless Claude Code run at 2 AM:
  ```bash
  crontab -e
  ```
  Add:
  ```
  0 2 * * * cd /path/to/your/vault && claude-code run skills/SELF-HEALING.md >> C/audit-log.md 2>&1
  ```
- **Windows Task Scheduler** — equivalent daily task pointing at the same command.

The audit appends findings to `C/audit-log.md` and proposes resolver improvements. Review weekly.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Agent loads 10k+ tokens on a simple query | Skill is not consulting the resolver | Repeat Step 5 for that skill |
| Dataview counts show `~XXX` instead of numbers | Dataview plugin not enabled, or JS queries off | Step 4: enable Dataview + JS queries |
| Files land in the wrong folder | Resolver decision tree missing a route | Add a route to `C/RESOLVER.md`, commit |
| Graph View is a hairball | Wiki pages lack backlinks | Run self-healing skill — it flags orphans |
| Git history polluted with `workspace.json` churn | `.gitignore` missing | Step 3: recreate `.gitignore` |

---

## Maintenance rhythm

- **Daily**: drop raw material into `raw/`, let the agent compile into `wiki/`.
- **Weekly**: review `C/audit-log.md`, accept/reject proposed resolver updates.
- **Monthly**: open Obsidian Graph View, filter to `wiki/` only, scan for meaningful clusters vs. gaps.
- **Any time**: `git log` and `git revert` if a compile goes sideways.

---

## What "done" looks like

- `C/HOME.md` opens in under one screen and shows live file counts.
- Any agent task starts with reading `HOME.md` and emitting a Resolver Decision.
- The Graph View shows clean clusters, not a hairball.
- `git log` shows a steady stream of small commits, each a checkpoint.
- The weekly audit report gets shorter over time as the system stabilizes.

You now have a resilient, efficient, self-healing second brain. Drop knowledge in, let it compound.
