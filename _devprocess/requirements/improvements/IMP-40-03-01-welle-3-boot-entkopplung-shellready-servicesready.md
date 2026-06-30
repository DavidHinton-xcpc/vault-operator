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

Erste Stufe (shellReady) auf dem Branch. Subsystem-Promises sind Followup.

## Umgesetzt

- **FIX-PERF-28 (Slice 1)**: `shellReady` und `servicesReady` als oeffentliche Promises am Plugin. `shellReady` resolved direkt nach `flushSettings()` (Migration-Chain fertig, ModeService konstruierbar). `servicesReady` aliasiert `readyPromise` bis Subsystem-Splits da sind.
- `AgentSidebarView.onOpen` wartet auf `shellReady` statt `readyPromise`. Fallback auf `readyPromise` fuer aeltere Plugin-Builds. BUG-026 Contract bleibt.

## Deferred

- **FIX-PERF-28b**: Memory, History, VaultDNA, Health lazy nach `app.workspace.onLayoutReady()`. Erfordert pro-Subsystem-Promise-Wiring im doLoad.
- **FIX-PERF-28c**: Disabled-State "preparing services" am Send-Knopf wenn `servicesReady` noch nicht resolved.
- **FIX-PERF-28d**: `AgentTask.run` wartet pro Tool-Bedarf auf passendes Subsystem-Promise (semanticReady fuer Vector-Tools, skillsReady fuer Skill-Discovery).

## Risiko

GlobalFS-Konstruktor-Constraint bleibt: braucht `layoutHint` wenn `_layoutMigrationStatus === 'complete'`, sonst Settings-Loss-Risiko. Welle 1 FIX-PERF-04 hat das nicht angefasst.

## Verifikation

- Build clean, vorhandene Tests grun.
- Sidebar-onOpen-Latenz wird mit dem Erst-Messlauf via PerformanceMarks `sidebar.onOpen` ausgewertet.
