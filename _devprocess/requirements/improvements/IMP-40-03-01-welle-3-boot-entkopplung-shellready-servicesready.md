---
id: IMP-40-03-01
epic: EPIC-40
feature: null
adr-refs: []
plan-refs: [_devprocess/analysis/PERF-PLAN-2026-06-30-konsolidiert.md]
depends-on: [IMP-40-00-01]
audit-refs: []
created: 2026-06-30
---

# IMP-40-03-01: Welle 3 Boot-Entkopplung shellReady/servicesReady

## Status

3 von 4 Slices umgesetzt. Slice b (lazy starts) ist groesstenteils bereits in der bestehenden Architektur (VaultDNAScanner, VaultHealthService, SnapshotJob laufen schon nach `onLayoutReady`).

## Umgesetzt

- **FIX-PERF-28 Slice 1**: `shellReady` und `servicesReady` als Promises am Plugin. `shellReady` resolved nach `flushSettings()`. AgentSidebarView wartet auf `shellReady` statt `readyPromise`. BUG-026 Contract bleibt.
- **FIX-PERF-28c**: Send-Knopf zeigt "preparing services"-State (disabled + Hover-Title) bis `servicesReady` resolved. Re-enabled auch bei Reject.
- **FIX-PERF-28d**: Per-Subsystem-Promises (`knowledgeReady`, `semanticReady`, `memoryReady`, `skillsReady`, `mcpReady`) am Plugin. Resolved jeweils direkt nach Konstruktion/open des Subsystems. Backstop in `readyPromise.finally` schliesst alle nicht-resolverten.

## Bereits in bestehender Architektur

- **FIX-PERF-28b** lazy starts: VaultDNAScanner.initialize, VaultHealthService.runChecks, SnapshotJob.runDailySnapshot laufen alle hinter `app.workspace.onLayoutReady`. Memory/History/KnowledgeDB bleiben sync weil Sidebar sie fuer den ersten Turn braucht.

## Constraint

GlobalFS-Konstruktor braucht weiter `layoutHint` bei `_layoutMigrationStatus === 'complete'` (siehe `feedback_globalfs_boot_race` im persistenten Memory).

## Verifikation

- Build clean, vorhandene Tests grun.
- TTI-Messung kommt mit dem Erst-Messlauf via PerformanceMarks (MEAS-01 `sidebar.onOpen`).
