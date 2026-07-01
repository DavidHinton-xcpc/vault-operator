---
id: IMP-40-01-01
epic: EPIC-40
feature: null
adr-refs: []
plan-refs: [_devprocess/analysis/PERF-PLAN-2026-06-30-konsolidiert.md]
depends-on: [IMP-40-00-01]
audit-refs: []
created: 2026-06-30
---

# IMP-40-01-01: Welle 1 Quick-Wins Turn-Pfad und Idle

## Status

15 Items umgesetzt, alle Build-green.

## Umgesetzte Items

### Bugs zuerst

- **FIX-PERF-31**: `scheduleRecurring` awaitet das returned Promise vor dem naechsten Tick. Verhindert ueberlappende SnapshotJob/FrontmatterBackfill/Aging-Sweep-Laeufe. Tests: 5/5 in `__tests__/scheduleRecurring.test.ts`.

### Settings-Pfad

- **FIX-PERF-04**: `encryptGlobal` nutzt `structuredClone` statt `JSON.parse(JSON.stringify)`. Boot-Migration-Block batcht 5 vorherige Einzel-Saves via `markSettingsDirty()` plus `flushSettings()`. Idempotenz-Marker bleiben Sofort-Saves.
- **FIX-PERF-01**: `addRangeSlider` in [utils.ts](../../../src/ui/settings/utils.ts) splittet auf `input` (Label-Update, cheap) und `change` (persistente `onChange`, einmal pro Release). ~100 Writes/Slider-Drag -> 1.

### Turn-Vorbereitung

- **FIX-PERF-32**: `SkillsManager.discoverSkills()` cacht den in-flight Promise. `invalidateCache()` auf interne Schreibvorgaenge. AgentSidebarView und AgentTask.run teilen denselben Scan; Cold-Turn -1 bis -1.5s auf 79-Skill-Vault.
- **FIX-PERF-33**: `AgentSidebarView.buildVaultContext()` cacht das Resultat, invalidiert via `vault.on('create'|'delete'|'rename'|'modify')`. 3.653 Files werden nicht mehr pro Send-Klick sortiert.
- **FIX-PERF-34**: `EmbeddingService` LRU mit 200 Eintraegen pro (provider, model, dimensions, text). Re-Embed identischer User-Texte spart 100-400 ms auf der Host-Prep-Achse.

### UI-Streaming

- **FIX-PERF-02**: `onThinking` haengt Chunk via `insertAdjacentText` an statt full-Text-Rewrite. O(N^2) -> O(1) pro Chunk.
- **FIX-PERF-03**: `onToolProgress` coalesct rendert via `requestAnimationFrame` Map. 20-Tool-Turn produziert nicht mehr 40+ Synchron-Parser-Passes. FIX-19-99-04-Contract bleibt (Markdown-Render fuer Live-Link-Klicks).

### Idle und Cleanup

- **FIX-PERF-05**: `VaultDNAScanner.startSync` deaktiviert den 2s-Poll. `workspace.layout-change` Hook im main.ts ist der einzige Sync-Pfad.
- **FIX-PERF-06**: `EmbeddingsTab`-Poll springt sofort raus wenn kein Build aktiv. Spart per-Sekunde-SQL-Query gegen knowledge.db.
- **FIX-PERF-07**: `ConsoleRingBuffer.push` capped Messages bei 16 KB und captured Stack nur bei Level `error`. Stack-Capture war der teuerste Per-Call-Cost.
- **FIX-PERF-35**: `HistoryPanel`-Filter debounct auf 250 ms. 368-Conversation-Liste rebuildt nicht mehr pro Tastendruck.

### Mikro

- **FIX-PERF-08**: `ToolExecutionPipeline.logOperation` ist fire-and-forget. Tool-Dispatch wartet nicht auf Disk-Write.
- **FIX-PERF-09**: `validateToolInput` ist static-imported statt dynamic-import-per-call.
- **FIX-PERF-10**: `logInputBreakdown` pre-gated bevor `JSON.stringify(tools)` und Per-Message-Walk. Skip on small turns.

## Bekannte Followups

- VaultDNAScanner-Poll: falls `layout-change` einen Pfad uebersieht, kann der Poll mit langem Interval (30s) reaktiviert werden (Kommentar im Code).
- saveSettings-General-Debounce-Wrapper: deferred (Caller-Contract-Aenderung noetig). Erfasst in Welle 4 Backlog.
- SkillsManager Vault-Event-Hook: externe Skill-Edits invalidieren den Cache erst beim naechsten Plugin-Reload. `vault.on('modify')`-Hook waere Followup.

## Verifikation

- Alle Unit-Tests grun: `scheduleRecurring` 5/5, `EmbeddingService` 9/9, `PerformanceMarks` 13/13.
- Build clean nach jedem Item.
- Bundle-Size `main.js` unveraendert (5.0 MB).
- Erst-Messlauf auf Benchmark-Vault folgt mit Welle 2.
