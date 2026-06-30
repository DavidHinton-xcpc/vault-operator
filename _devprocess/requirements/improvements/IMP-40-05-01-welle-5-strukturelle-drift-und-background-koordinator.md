---
id: IMP-40-05-01
epic: EPIC-40
feature: null
adr-refs: []
plan-refs: [_devprocess/analysis/PERF-PLAN-2026-06-30-konsolidiert.md]
depends-on: [IMP-40-00-01]
audit-refs: []
created: 2026-06-30
---

# IMP-40-05-01: Welle 5 Strukturelle Drift und Background-Koordinator

## Status

3 von 7 Items umgesetzt (Infrastruktur), 4 als Followup-PRs.

## Umgesetzt

- **FIX-PERF-27**: `qualityGateChecklist` in TOOL_METADATA inline. `qualityGates.ts` geloescht. AgentTask konsumiert `TOOL_METADATA[name]?.qualityGateChecklist`.
- **FIX-PERF-29 (Infrastruktur)**: `VaultEventDispatcher` mit Self-Write-Suppression und Idle-Callback-Batching live ([VaultEventDispatcher.ts](../../../src/core/vault-events/VaultEventDispatcher.ts)). Migration der Konsumenten (PdfMarkdownMirror, GraphExtractor, AutoTriggerObserver) ist Followup.
- **FIX-PERF-39 (Infrastruktur)**: `BackgroundJobCoordinator` mit Mutex-pro-Resource und requestIdleCallback live ([BackgroundJobCoordinator.ts](../../../src/core/background/BackgroundJobCoordinator.ts)). 8/8 Tests grun. Migration der Jobs (SnapshotJob -> ... -> FrontmatterBackfill) ist Followup pro Decision 5.

## Deferred (jeweils eigene PRs)

- **FIX-PERF-26 (TOOLS-Single-Source)**: 20+ Files (ToolName-Type, TOOL_METADATA, TOOL_GROUP_MAP). Loest BUG-021, FIX-19-28, IMP-24-06-01, FIX-29-99-01 zugleich. Eigener Branch mit Coverage-Test-Streichung.
- **FIX-PERF-30 (Semantic-Pipeline-Sweep)**: bounded-concurrency Enrichment, keyword-Cache, inkrementelle VectorStore-Cache-Mutation. Eigener Branch mit Performance-Bench.
- **FIX-PERF-38 (HistoryPanel virtualisieren)**: IntersectionObserver-basierte Window-Render. Eigener UI-Branch mit Keyboard-Navigation und Multi-Select-Edge-Cases.
- **FIX-PERF-40 (AgentRuntimeContext-Dedup)**: Sidebar konsumiert `buildAgentRuntimeContext` statt eigene Build-Logik. Touch-Points in AgentSidebarView, eigener Refactor-Branch.

## Naechste Schritte

1. **SnapshotJob** als erstes Job migrieren auf `BackgroundJobCoordinator` (kleinster Aufwand, beweist Pattern).
2. **PdfMarkdownMirror** als erstes Beispiel fuer `VaultEventDispatcher.suppressSelfWrite()`.
3. Pro Migration ein eigener Commit.

## Verifikation

- BackgroundJobCoordinator 8/8 Tests.
- Build clean.
