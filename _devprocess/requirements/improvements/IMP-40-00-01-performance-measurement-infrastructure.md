---
id: IMP-40-00-01
epic: EPIC-40
feature: null
adr-refs: []
plan-refs: [_devprocess/analysis/PERF-PLAN-2026-06-30-konsolidiert.md]
depends-on: []
audit-refs: []
created: 2026-06-30
---

# IMP-40-00-01: Welle 0 Performance-Mess-Infrastruktur

## Motivation

Vor jeder spaeteren Welle des Performance-Programms braucht es eine Baseline, sonst sind Optimierungen Bauchgefuehl. Welle 0 zieht die Mess-Infrastruktur ein, gegen die Welle 1-6 ihre Wirkung beweisen.

## Items

### MEAS-01: PerformanceMarks-Service plus Boot/Sidebar/Agent-Spans

Neuer Service [PerformanceMarks.ts](../../../src/core/observability/PerformanceMarks.ts):
- `start(label)` / `end(label, { log })` fuer Spans, gibt das Measure zurueck.
- `point(label, { log })` fuer One-Shot-Marks.
- `toJSON()` fuer Report-Export.
- `clear()` fuer Test-Setup.

13/13 Unit-Tests (`__tests__/PerformanceMarks.test.ts`).

Wire-Up:
- [main.ts onload](../../../src/main.ts): Span `plugin.boot` um die `doLoad()`-Kette via dem `finally`, das auch `readyPromise` resolved.
- [AgentSidebarView onOpen](../../../src/ui/AgentSidebarView.ts): Span `sidebar.onOpen` von View-Instantiation bis fertigem Render.
- [AgentTask run](../../../src/core/AgentTask.ts): Span `agent.run:<taskId>` pro Turn, taskId verhindert Sub-Agent-Kollisionen.

**Bekannte Einschraenkung:** Early-return-Pfade in `AgentTask.run` ueberspringen das `end`. Wird mit Welle 4 (`try/finally`-Wrapper um run()) geschlossen.

### MEAS-02: Host vs Provider TTFT-Split

Trennt die zwei Phasen des Turn-Starts:
- `send.click` Point in `handleSendMessage` (nach Steering-Early-Return).
- `send.firstTurn.host` Span von Click bis vor `api.createMessage()`.
- `send.firstTurn.provider` Span von Call bis erster Stream-Chunk.
- `send.firstToken` Point am selben First-Chunk-Moment.

Gate `isFirstTurnIteration` (iteration === 0) verhindert Pollution durch Tool-Result-Folgeiterationen.

### MEAS-03: Benchmark-Vault-Generator

[scripts/benchmark-vault.mjs](../../../scripts/benchmark-vault.mjs):
- 5.000 Notes (long-tail Zipf 70/25/5 short/medium/long) in 50 Subfolders.
- 1.000 Conversation-Fixtures.
- Mulberry32 PRNG mit Seed-Argument, byte-identische Reproduzierbarkeit.
- README erklaert Attach an Test-Vault und Index-Rebuild fuer die 300 MB DB.

### MEAS-04: Baseline-Dokument

[_devprocess/analysis/PERF-BASELINE-2026-06-30.md](../../../_devprocess/analysis/PERF-BASELINE-2026-06-30.md):
- Vault-Reality-Tabelle.
- Mess-Anleitung (Console + ConsoleRingBuffer).
- Ziele Welle 1 / 3 / 6 mit Heute-Schaetzungen.
- Erst-Messlauf-Procedure.

### MEAS-05: GitHub-Actions Bundle-Budget

[.github/workflows/perf-budget.yml](../../../.github/workflows/perf-budget.yml):
- Trigger: push und PR auf `dev` (private repo `vault-operator-dev`).
- Steps: `npm ci`, `npm test`, `npm run build`, Size-Measurement.
- Hard caps: `main.js` < 5.250 KB, office-bundle < 1.800 KB, pdfjs-bundle < 1.800 KB.
- Cold-Start-Bench bleibt manuell ueber Benchmark-Vault, GitHub-Runner hat keine Electron.

## Verifikation

- 13/13 Unit-Tests fuer PerformanceMarks.
- Build clean nach jedem Wire-Up.
- Smoke-Test des Benchmark-Generators mit 20 Notes / 5 Conversations OK.
- Workflow-Lauf wird mit erstem Push auf `dev` validiert.
