---
id: IMP-40-02-01
epic: EPIC-40
feature: null
adr-refs: []
plan-refs: [_devprocess/analysis/PERF-PLAN-2026-06-30-konsolidiert.md]
depends-on: [IMP-40-00-01]
audit-refs: []
created: 2026-06-30
---

# IMP-40-02-01: Welle 2 Bundle-Diaet und sql.js-Sharing

## Status

Teilweise umgesetzt. Ein Item (FIX-PERF-37 partial) ist auf dem Branch. Die uebrigen Items sind als Followup-PRs geplant weil jedes ein eigener strukturell groesserer Eingriff ist als die Welle-1-Items.

## Umgesetzte Items

- **FIX-PERF-37 (partial)**: `KnowledgeDB.tryLoadWithIntegrityCheck` switcht von `PRAGMA integrity_check` (multi-Sekunden auf 300 MB) auf `PRAGMA quick_check(1)` (millisekunden). Stage-1-B-tree-Touches bleiben.

## Deferred Items mit Grund

- **FIX-PERF-11 (transformers + onnx extern als reranker-bundle.js)**: braucht Asset-Externalisierungs-Pipeline in `esbuild.config.mjs`, parallel zum existierenden ONNX-Pattern. ~430 KB Bundle-Gewinn, aber Asset-Lifecycle-Tests sind eigener PR.
- **FIX-PERF-12 (sql.js Optional-Asset)**: braucht First-Run-Modal-UX (Entscheidung 2 aus Plan), Asset-Download mit Progress, Fallback-Pfad. Eigene PR weil UX-Aenderung.
- **FIX-PERF-13 (BedrockProvider lazy-load)**: `buildApiHandler` ist heute sync; lazy braucht async-Cascade durch alle Caller. Eigene PR mit Caller-Migration.
- **FIX-PERF-14 (isomorphic-git lazy-import)**: 15+ Call-Sites in `GitCheckpointService.ts` muessen auf `await getGit()`-Pattern migriert werden. Eigene PR.
- **FIX-PERF-15 (BUNDLED_SKILLS als Release-Asset)**: braucht Hash-Skip-Logic, Asset-Lifecycle wie FIX-PERF-12. Eigene PR.
- **FIX-PERF-36 (sql.js-Runtime sharing)**: obsolet. Code-Analyse zeigt nur EIN `initSqlJs()`-Call in `KnowledgeDB.ts`. VectorStore und GraphStore borrowen die SQL-Instance via Konstruktor (`SqlJsDatabase` reference). Kein Sharing-Refactor noetig.
- **FIX-PERF-37 (post-crash trigger fuer full integrity_check)**: braucht `runtime-state.json` Marker (Entscheidung 3 aus Plan). Eigene PR weil neues Lifecycle.

## Folgerung

Welle 2 ist ein Bundle-Welle mit grossen, klar geschnittenen, einzeln deploybaren PRs. Jedes Item ist seine eigene Branch wert. Aktueller Stand verdraengt den Welle-2-Effekt nicht; er reduziert sich nur darauf was auf diesem Branch passt.

## Verifikation

- KnowledgeDB-Migration-v10 6/6 Tests grun.
- Build clean, main.js unveraendert (5,0 MB - keine Bundle-Reduktion ohne Asset-Externalisierung).
