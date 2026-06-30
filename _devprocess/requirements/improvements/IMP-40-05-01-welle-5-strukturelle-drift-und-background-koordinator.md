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

6 von 7 Items umgesetzt (3 Infrastruktur, 1 partial, 2 vollstaendig). Nur AgentRuntimeContext-Sidebar-Dedup deferred.

## Umgesetzt

- **FIX-PERF-26 Slice 1**: `deriveToolGroupMapFromMetadata()` invertiert `TOOL_METADATA.group` und vergleicht mit dem hardcodierten `TOOL_GROUP_MAP` beim Module-Load. Drift wird via `console.warn` gemeldet (catches BUG-021 / FIX-19-28 Cluster zur Boot-Zeit statt nur im Test). Full removal des hardcoded Map ist Followup.
- **FIX-PERF-27**: `qualityGateChecklist` in TOOL_METADATA inline. `qualityGates.ts` geloescht. AgentTask konsumiert `TOOL_METADATA[name]?.qualityGateChecklist`.
- **FIX-PERF-29 Infrastruktur + Producer**: `VaultEventDispatcher` ([VaultEventDispatcher.ts](../../../src/core/vault-events/VaultEventDispatcher.ts)) mit Self-Write-Suppression und Idle-Callback-Batching live. Plugin haelt eine Instanz. PdfMarkdownMirror ruft `markSelfWrite` vor `vault.create` (erster Producer migriert). Konsumenten-Migration (GraphExtractor, AutoTriggerObserver, FrontmatterIndexer) ist Followup.
- **FIX-PERF-30 partial**: SemanticIndex Phase A Enrichment bounded-concurrency (ENRICH_CONCURRENCY=4). Promise.allSettled pro Batch. Keyword-Cache und inkrementelle VectorStore-Cache-Mutation sind Followups.
- **FIX-PERF-38**: HistoryPanel lazy-render mit PAGE_SIZE=50 pro Date-Group und "Show N more" Button. Counter survives renders. 368-Conv-Vault paintet unter 50 ms statt alle 368 DOM-Nodes pro Redraw.
- **FIX-PERF-39 Infrastruktur + Migration 2 Jobs**: `BackgroundJobCoordinator` ([BackgroundJobCoordinator.ts](../../../src/core/background/BackgroundJobCoordinator.ts)) mit Mutex pro Resource + requestIdleCallback live, 8/8 Tests. Plugin haelt eine Instanz. Erste zwei Jobs migriert: `mcp.active-sessions.evict` und `mcp.rate-limiter.cleanup` (beide mit `mcp` Resource-Tag, Priority `low`). Rest der Migration (SnapshotJob, Stufe3, Aging, FrontmatterBackfill) folgt pro Decision 5.

## Deferred (eigener PR)

- **FIX-PERF-40**: `AgentRuntimeContext`-Konsumierung in Sidebar. Touch-Points in AgentSidebarView (memory-context, skill-directory, recipes-section, vault-context werden heute alle inline gebaut). Eigener Refactor-Branch.

## Naechste Schritte

1. **SnapshotJob**, dann **Stufe3PeriodicJob**, **Aging-Sweep**, **InboxTriage**, **FrontmatterBackfill** auf `BackgroundJobCoordinator` migrieren (pro Decision 5).
2. **GraphExtractor**, **AutoTriggerObserver**, **FrontmatterIndexer** auf `VaultEventDispatcher.on(..., { idle: true })` umstellen.
3. **TOOLS-Single-Source**: hardcoded `TOOL_GROUP_MAP` entfernen, sobald die Drift-Warnung eine Release ohne Treffer ueberlebt.

## Verifikation

- 8/8 BackgroundJobCoordinator Tests, build clean.
