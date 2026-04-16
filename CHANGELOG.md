# Changelog

All notable changes to Fusion Brain are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.0.0] — 2026-04-16

Initial public release. A drop-in Obsidian vault template fusing three ideas
into one coherent system, plus a nightly self-healing audit.

### Added

- `C/HOME.md` — the ~50-line vault front door with live Dataview folder counts,
  recent activity, and a registered sub-resolvers section.
- `C/RESOLVER.md` — mandatory routing decision tree with six route types, the
  `is-resolvable?` skill test, fractal sub-resolver support, and the standard
  `Resolver Decision` output block.
- `skills/SELF-HEALING.md` — nightly/weekly audit skill covering orphans,
  broken `[[wikilinks]]`, contradictions (flagged, never auto-resolved),
  misfilings, resolver traffic analysis, file-count drift, and graph health.
- `INSTALL.md` — nine-step install guide: folder setup, file placement, git
  initialization, Dataview, wiring existing skills through the resolver,
  optional Ollama local-first switch, first end-to-end test, and nightly
  audit scheduling.
- `README.md` — overview, quick start, credits, license.
- `LICENSE` — MIT.
- `.gitignore` — Obsidian-friendly (workspace files, cache, plugin data) plus
  standard OS / editor / env patterns.

### Design targets

- 70–100× token reduction vs. naive full-vault loading.
- Zero misfilings over any 30-day window.
- Graph View with meaningful clusters, no hairball.
- Base context per task: ~50 lines (`HOME.md`) plus the resolver when consulted.

### Credits

Composed from three public ideas:

- **Andrej Karpathy** — LLM Wiki model (raw → compiled).
- **Garry Tan** — resolver pattern (read the map first, no hardcoded paths).
- **Mario Valle Reyes** — Main MD / single-front-door convention.

[Unreleased]: https://github.com/RegardV/Fusion-Brain/compare/v2.0.0...HEAD
[2.0.0]: https://github.com/RegardV/Fusion-Brain/releases/tag/v2.0.0
