# Epic: Performance Optimization

> **Epic ID**: EPIC-40
> **Phase**: B
> **Created**: 2026-06-30
> **Source**: [PERF-PLAN-2026-06-30-konsolidiert](../../analysis/PERF-PLAN-2026-06-30-konsolidiert.md)

## Beschreibung

Konsolidiertes Performance-Programm aus zwei unabhaengigen Audit-Berichten am 2026-06-30. Adressiert wahrnehmbare Verlangsamung (Sidebar-Mount, Streaming, Settings-Lag, Auto-Index-Stalls) und strukturelle Engpaesse (`main.js` 5,1 MB, 3 sql.js-Instanzen, 321 MB knowledge.db, ~120 Idle-Wakeups/min). Sieben Wellen, Welle 0 ist Mess-Infrastruktur, Wellen 1-6 sind die eigentlichen Optimierungen.

## Feature Scope

| Feature ID | Name | Priority |
|------------|------|----------|
| IMP-40-00-01 | Welle 0: Mess-Infrastruktur (MEAS-01..05) | P0 |
| IMP-40-01-01 | Welle 1: Quick-Wins Turn-Pfad + Idle | P0 |
| IMP-40-02-01 | Welle 2: Bundle-Diaet + sql.js-Sharing | P0 |
| IMP-40-03-01 | Welle 3: Boot-Entkopplung shellReady/servicesReady | P1 |
| IMP-40-04-01 | Welle 4: Loop-Refactor + Cache-Strategie | P1 |
| IMP-40-05-01 | Welle 5: Strukturelle Drift + Background-Koordinator | P2 |
| IMP-40-06-01 | Welle 6: SQL-Worker + Modul-Split | P2 |

## Ziele

| Metrik | Heute | Ziel Welle 1 | Ziel Welle 3 | Ziel Welle 6 |
|---|---|---|---|---|
| Sidebar warm | 3-6 s | <2 s | <500 ms | <500 ms |
| Cold-Boot | 3-6 s | -300 bis -800 ms | <1 s | <1 s |
| Turn-Vorbereitung p95 host | ungemessen | <500 ms | <300 ms | <150 ms |
| Settings-Writes pro Slider-Drag | ~100 | 1-4 | unveraendert | unveraendert |
| Bundle main.js | 5,1 MB | unveraendert | unveraendert | 3,5-4,1 MB / <3 MB |
| Idle-Wakeups | ~120/min | <20/min | unveraendert | <10/min |

Detail-Targets in [PERF-BASELINE-2026-06-30.md](../../analysis/PERF-BASELINE-2026-06-30.md).

## Status

- Welle 0: in Arbeit (alle 5 MEAS-Items implementiert, Erst-Messlauf folgt)
- Welle 1-6: geplant, Entscheidungen in [Plan Abschnitt 13](../../analysis/PERF-PLAN-2026-06-30-konsolidiert.md#13-entscheidungspunkte) gelockt
