---
name: interscribe
description: Deprecated compatibility shim redirecting to interwatch:aleph-docs (audit/refactor/consolidate mode) — CLAUDE.md/AGENTS.md boundary enforcement and progressive disclosure.
argument-hint: "[audit|refactor|consolidate] [path]"
---

# interscribe (Compatibility Shim)

> **Deprecated:** `interscribe:interscribe` has been consolidated into **`interwatch:aleph-docs`** (`audit`, `refactor`, and `consolidate` modes). Load and follow `interwatch:aleph-docs` instead. `scripts/audit-docs.sh` and `scripts/find-duplicates.sh` remain active in this plugin.

## Canonical Target

- **Primary skill:** `interwatch:aleph-docs` (`audit` / `refactor` / `consolidate` modes)

## Minimal Inline Fallback (Only If `interwatch` Is Unavailable)

1. **`CLAUDE.md` (30–60 lines, cap 80):** Claude Code config only (plugins, hooks, tool prefs, permissions). Move any project knowledge to `AGENTS.md` with a 1-line pointer.
2. **`AGENTS.md` (section cap 100 lines):** Extract oversized sections to `docs/<topic>.md` with a brief summary + link.
3. **Deduplicate & verify:** Keep shared rules at the highest applicable hierarchy level and fix stale links/versions.
