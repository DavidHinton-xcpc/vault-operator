---
id: IMP-40-06-01
epic: EPIC-40
feature: null
adr-refs: []
plan-refs: [_devprocess/analysis/PERF-PLAN-2026-06-30-konsolidiert.md]
depends-on: [IMP-40-00-01]
audit-refs: []
created: 2026-06-30
---

# IMP-40-06-01: Welle 6 SQL-Worker und Modul-Split

## Status

Nicht angefangen. 4.0-Major-Roadmap. Jedes Item ist ein eigener Branch wert.

## Items (alle Followup)

- **FIX-PERF-41**: sql.js + `integrity_check` in dedizierten Worker auslagern. Renderer ruft ueber postMessage. 321-MB-DB-Operations blockieren den Renderer-Thread nie wieder.
- **FIX-PERF-41b**: Eigener postMessage-Wrapper (Decision 7). RPC-ID-Tracking, AbortController-Propagation, Error-Serialisierung. Ca 150-250 Zeilen + 10-15 Edge-Case-Tests.
- **FIX-PERF-42**: main.ts in `lifecycle/`, `bootstrap/`, `wiring/`-Module zerlegen. Heute 4322 LOC.
- **FIX-PERF-43**: Grosse Modal-Module aus main.js auslagern: VaultHealthRepairModal (1552 LOC), ModelConfigModal (1667 LOC), BackupTab. Erwartete Bundle-Reduktion: ca 300 KB.

## Voraussetzungen vorhanden

- BackgroundJobCoordinator (FIX-PERF-39) - bereit als Vorbild fuer Worker-Bridge-Pattern.
- VaultEventDispatcher (FIX-PERF-29) - bereit fuer Subsystem-isolierte Event-Streams.

## 4.0-Release-Note

Bundle-Diaet aus Welle 2 (FIX-PERF-11/12) und SQL-Worker zusammen geben den Major-Schritt das messbare User-Versprechen. shellReady/servicesReady wird in 4.0 als Public-API exponiert (Decision 4).
