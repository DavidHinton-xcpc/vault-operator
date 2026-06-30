---
id: IMP-40-04-01
epic: EPIC-40
feature: null
adr-refs: []
plan-refs: [_devprocess/analysis/PERF-PLAN-2026-06-30-konsolidiert.md]
depends-on: [IMP-40-00-01]
audit-refs: []
created: 2026-06-30
---

# IMP-40-04-01: Welle 4 Loop-Refactor und Cache-Strategie

## Status

5 von 10 Items umgesetzt, alle Build-green. Restliche Items sind Followup.

## Umgesetzt

- **FIX-PERF-16**: `ToolRegistry` cached `getDefinition()`-Liste plus byName-Map. Invalidiert auf register/unregister. Reduziert 3-4 Rebuilds pro Turn auf einen pro Tool-Set-Version.
- **FIX-PERF-17**: `expandToolGroups` ist memoisiert (pure Funktion, gebundene Input-Domain, kein Invalidierungsbedarf).
- **FIX-PERF-18**: `sanitizeHistoryForApi` Single-Pass mit `isClean`-Bail. Common-Case (keine Orphans) ueberspringt den Rebuild.
- **FIX-PERF-19**: `estimateMessageTokens(msg)` Helper. Hot-Path-Caller (Condense-Tail-Walk, Case-1-Boundary) rufen direkt ohne Array-of-One-Indirection.
- **FIX-PERF-21**: Anthropic `cache_control` Marker auf `attempt_completion` gepinnt (falls vorhanden), Fallback last-tool. Stabilisiert Cache-Prefix gegen Mode-Switches.

## Deferred

- **FIX-PERF-20**: Cache-aware Condensing-Gate. Per Decision 8 hinter Feature-Flag in 3.x default-off; eigener PR mit Telemetry.
- **FIX-PERF-22**: Todo-Anchor auf `safeHistory`. Erfordert tiefen Eingriff in `AgentTask.run` history-Mutation-Flow.
- **FIX-PERF-23**: `cacheKey` stable-stringify + pathIndex statt Substring-Scan + LRU-Cap. Eigener Pipeline-internal Refactor.
- **FIX-PERF-24**: Power-Steering-Reminder dedupen. Erfordert Reminder-Lifecycle-Analyse.
- **FIX-PERF-25**: SkillsManager.discoverSkills cache. Bereits in Welle 1 FIX-PERF-32 umgesetzt (Doppel-Aufruf-Path adressiert; mtime-Invalidation ist Followup).

## Verifikation

- sanitizeHistoryForApi 8/8 Tests grun.
- Build clean nach jedem Item.

## Folgerung

Die fuenf umgesetzten Items adressieren die heissesten Per-Iteration-Allokationen ohne Cascading-API-Aenderung. Die deferreden Items sind alle Refactor-Slices, die in eigenen PRs sauberer einzeln verifizierbar sind.
