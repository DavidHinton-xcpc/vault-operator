# Performance- und Refactoring-Plan: Vault Operator

## 1. Kontext

Das Plugin hat über die letzten sechs Monate die 5,0-MB-Grenze des `main.js` praktisch erreicht (knapp unter dem Obsidian-Sync-Limit von 5 MB), während gleichzeitig die drei zentralen Dateien `src/ui/AgentSidebarView.ts` (5072 LOC), `src/main.ts` (4322 LOC) und `src/core/AgentTask.ts` (2361 LOC) zu Monolithen gewachsen sind. Die Performance-Symptome (langsamer Sidebar-Mount, ruckelndes Streaming, Settings-Lag, Auto-Index-Stalls) sind keine isolierten Bugs, sondern Folgen von vier strukturellen Mustern, die sich gegenseitig verstärken.

**Erstens: Eager-Initialisierung dominiert den Boot-Pfad.** [main.ts](src/main.ts#L386-L2521) ist eine fast vollständig sequenzielle Kette von ~40 Service-Initialisierungen. Jeder Migration-Schritt persistiert sofort (10+ `saveSettings()` zwischen Zeile 521 und 933), jede Persistierung schreibt zweimal (data.json plus vault-operator-shared/settings.json) und kloniert dafür das komplette Settings-Objekt per JSON-Roundtrip in [GlobalSettingsService.ts](src/core/storage/GlobalSettingsService.ts#L178-L243). Das Resultat: 10+ Doppelschreibungen plus chmods vor dem ersten Render.

**Zweitens: Der Agent-Loop tut auf der Tool-Dispatch-Achse viel Wegwerf-Arbeit pro Iteration.** [AgentTask.run()](src/core/AgentTask.ts#L374) ruft pro Turn `getDefinition()` auf allen 63 Tools mehrfach auf (Pipeline-Validation, Mode-Filter, Stigmergy-Inventory), rebuildt die Tool-Liste 3-4mal, `JSON.stringify`-t das vollständige Tool-Schema im Logging-Pfad ungebremst und dynamic-importet den `inputSchemaValidator` bei jedem einzelnen Tool-Call. `estimateTokens` walkt die gesamte History pro Iteration zweimal plus per-Message im Condenser-Pfad.

**Drittens: Die UI rendert defensiv, nie inkrementell.** [AgentSettingsTab.redraw()](src/ui/AgentSettingsTab.ts#L96-L107) macht `containerEl.empty()` plus Voll-Rebuild auf jeden Toggle. [AgentSidebarView](src/ui/AgentSidebarView.ts#L2253-L2257) feuert pro Stream-Chunk einen vollständigen `MarkdownRenderer.render()` für die jeweils gesamte Tool-Progress-Inhalt; bei 20+ Tool-Calls sind das 40+ synchrone Parser-Passes pro Turn. Thinking-Streams ersetzen die komplette `textContent` per Chunk (O(N²) für ein 50-KB-Reasoning).

**Viertens: Hintergrund-Services skalieren mit der Wandzeit, nicht mit der Last.** [VaultDNAScanner](src/core/skills/VaultDNAScanner.ts#L1186-L1190) pollt alle 2 s, [EmbeddingsTab](src/ui/settings/EmbeddingsTab.ts#L275-L289) alle 1 s SQL gegen `knowledge.db`, [RelayClient](src/mcp/RelayClient.ts#L33) alle 10 s. [vault.on('modify')](src/main.ts#L1845-L1894) feuert pro Keystroke 6+ Services synchron, einschließlich `implicitConnectionService.recomputeForPath` (O(n)-Cosine über alle anderen Notes), ohne Self-Write-Schutz, sodass eigene Plugin-Writes (PdfMarkdownMirror, FrontmatterWriter, Ingest-Summaries) sich selbst re-triggern.

Quer durch alle Dimensionen: keine Schicht (Bundle, Boot, Loop, UI, Storage) hat einen sauberen Hot-Path getrennt vom Cold-Path. Wer eine Setting umschaltet, zahlt für 15 Tabs; wer eine Note tippt, zahlt für Knowledge-Graph-Extraction; wer einen Agent-Turn startet, zahlt für die volle Skill-Discovery. Der Plan kappt zuerst die quasi-quadratischen Effekte (Streaming-Renders, Settings-Writes, Bundle), dann die linearen Hot-Path-Allokationen (Tool-Definitions-Cache, History-Sanitizer), dann die strukturellen Drift-Klassen (Tool-Registry, Single-Source-of-Truth).

---

## 2. Priorisierte Wellen

### Welle 1: Quick Wins, Hot-Path und Background-Idle

Ziel: User-spürbare Latenz und Idle-Wakeups in einer Woche kappen, ohne Architektur anzufassen.

- FIX-PERF-01 (storage-io-01): saveSettings-Debounce + Slider-Event-Wechsel. Impact: hoch. Effort: m. Risk: low.
- FIX-PERF-02 (ui-render-04): Thinking-Stream als Append statt setText. Impact: mittel-hoch. Effort: s. Risk: low.
- FIX-PERF-03 (ui-render-02): MarkdownRenderer pro Tool-Progress in rAF coalescen. Impact: hoch. Effort: m. Risk: medium.
- FIX-PERF-04 (boot-03 + boot-06): Settings-Migration-Writes batchen, structuredClone in encryptGlobal. Impact: mittel. Effort: m. Risk: low.
- FIX-PERF-05 (bg-01): VaultDNAScanner-Poll 2s -> 30s, Layout-Change bleibt Primärpfad. Impact: mittel. Effort: s. Risk: low.
- FIX-PERF-06 (bg-02): EmbeddingsTab-Poll nur während Build, Diff-Bail. Impact: mittel. Effort: s. Risk: low.
- FIX-PERF-07 (bg-04 + leak-07): ConsoleRingBuffer-Stack-Capture gaten, Message-Cap. Impact: mittel. Effort: s. Risk: low.
- FIX-PERF-08 (loop-07): logOperation void statt await, console.debug hinter debugMode. Impact: niedrig-mittel. Effort: s. Risk: low.
- FIX-PERF-09 (tool-dispatch-02): validateToolInput statt dynamic-import. Impact: niedrig. Effort: s. Risk: low.
- FIX-PERF-10 (loop-05): logInputBreakdown pre-gate. Impact: niedrig-mittel. Effort: s. Risk: low.

Reihenfolge: 01-04 zuerst (höchster perceived-Impact, betreffen jeden Klick und jeden Turn). 05-07 als Idle-Cleanup im Anschluss (kein User-Risiko). 08-10 als Bündel-PR mit den anderen Single-Line-Fixes. Alle in einer Welle, weil jeder einzelne Fix isoliert testbar ist.

### Welle 2: Bundle-Diät unter 4 MB

Ziel: `main.js` von 5,0 MB auf ca. 3,5 MB drücken, durch konsequente Auslagerung der drei größten Inline-Brocken (sql.js, transformers.js, Bedrock-SDK).

- FIX-PERF-11 (bundle-03): @huggingface/transformers + onnxruntime-web extern, als reranker-bundle.js. Impact: hoch (~430 KB). Effort: m. Risk: medium.
- FIX-PERF-12 (bundle-02): sql.js WASM als Optional-Asset wie ONNX. Impact: hoch (~880 KB). Effort: m. Risk: medium.
- FIX-PERF-13 (bundle-01): BedrockProvider lazy-load. Impact: mittel-hoch (~138 KB). Effort: m. Risk: medium.
- FIX-PERF-14 (bundle-04): isomorphic-git lazy-importen pro Methode. Impact: mittel (~146 KB). Effort: s. Risk: low.
- FIX-PERF-15 (bundle-09): BUNDLED_SKILLS als Release-Asset, lazy gelesen. Impact: niedrig-mittel (~260 KB). Effort: m. Risk: medium.

Reihenfolge: 11 zuerst (saubere Vorlage existiert via Reranker-Pattern). 12 danach (gleicher Mechanismus, größer). 13-15 in Parallel-Branches, weil unabhängig. Jeder Fix einzeln deploybar mit `npm run build` plus Size-Check.

### Welle 3: Agent-Loop und Tool-Dispatch-Refactor

Ziel: Per-Turn-Allokationen gegen Null, Cache-Strategie stabilisieren.

- FIX-PERF-16 (tool-dispatch-01): ToolDefinition-Cache in ToolRegistry (Map<ToolName, ToolDefinition>). Impact: mittel. Effort: s. Risk: low.
- FIX-PERF-17 (tool-dispatch-03): ModeService memoisieren (getAllModes, expandToolGroups, getEffectiveToolNames). Impact: mittel. Effort: m. Risk: low.
- FIX-PERF-18 (loop-04): sanitizeHistoryForApi auf Single-Forward-Pass mit needsRewrite-Bail. Impact: niedrig-mittel. Effort: s. Risk: low.
- FIX-PERF-19 (loop-01): estimateMessageTokens-Helper, Condenser-Pass-Reduktion. Impact: niedrig-mittel. Effort: s. Risk: low.
- FIX-PERF-20 (ctx-06): Cache-aware Condensing-Gate (cacheRead > cacheCreate als Defer-Signal). Impact: mittel. Effort: m. Risk: medium.
- FIX-PERF-21 (ctx-07): cache_control auf attempt_completion pinnen statt last-tool. Impact: niedrig-mittel. Effort: s. Risk: low.
- FIX-PERF-22 (loop-09): Todo-Anchor auf safeHistory statt history-Mutation. Impact: niedrig. Effort: s. Risk: low.
- FIX-PERF-23 (loop-06): cacheKey stable-stringify, pathIndex statt Substring-Scan, LRU-Cap. Impact: niedrig. Effort: s. Risk: low.
- FIX-PERF-24 (loop-08): Power-Steering-Reminder dedupen. Impact: niedrig. Effort: s. Risk: low.
- FIX-PERF-25 (loop-03): SkillsManager.discoverSkills() intern cachen (mtime-keyed). Impact: niedrig-mittel. Effort: s. Risk: low.

Reihenfolge: 16-17 zuerst (gemeinsame Voraussetzung für tool-dispatch-06). 18-19 unabhängig. 20-21 als Cache-Strategie-Bündel. 22-25 als Cleanup-Sweep am Ende.

### Welle 4: Strukturelle Drift-Klassen

Ziel: Wiederkehrende Audit-Findings (BUG-021, FIX-19-28, IMP-24-06-01, FIX-29-99-01) durch Single-Source-of-Truth eliminieren.

- FIX-PERF-26 (tool-dispatch-07): TOOLS-Tabelle als Single-Source für ToolName/TOOL_METADATA/TOOL_GROUP_MAP. Impact: niedrig perf, hoch maintainability. Effort: l. Risk: medium.
- FIX-PERF-27 (tool-dispatch-08): qualityGateChecklist in TOOL_METADATA, QUALITY_GATES-Modul löschen. Impact: niedrig. Effort: s. Risk: low.
- FIX-PERF-28 (boot-02 + boot-08): readyPromise splitten in settingsReady + uiReadyPromise + Subsystem-Promises. Impact: hoch (perceived TTI). Effort: l. Risk: high.
- FIX-PERF-29 (bg-03): VaultEventDispatcher mit Self-Write-Flag und requestIdleCallback. Impact: hoch (Editor-Latency). Effort: l. Risk: medium.
- FIX-PERF-30 (ks-01 + ks-02 + ks-03): Semantic-Pipeline-Sweep (bounded-concurrency Enrichment, keyword-Cache, inkrementelle VectorStore-Cache-Mutation). Impact: hoch (Index-Latency). Effort: l. Risk: medium.

Reihenfolge: 26-27 ohne Abhängigkeit, parallelisierbar. 28-29 sind die zwei größten Eingriffe und sollten in getrennten Branches mit voller Regressions-Suite laufen. 30 abschließend, weil die Pipeline auch ohne diese Welle korrekt bleibt.

---

## 3. Findings im Detail

### 3.1 boot-startup

#### FIX-PERF-04: Settings-Migration-Writes batchen und encryptGlobal entschlacken

**Symptom:** Boot löst 10+ `saveSettings()`-Aufrufe aus, jeder davon zweifach (data.json plus vault-operator-shared/settings.json) plus chmod 0o600, plus voller `JSON.parse(JSON.stringify(settings))` deep-clone.

**Root Cause:** Jeder Migration-Block in [main.ts](src/main.ts#L521-L933) persistiert eigenständig. [encryptGlobal](src/core/storage/GlobalSettingsService.ts#L178-L243) klont das gesamte Settings-Objekt per JSON-Roundtrip, obwohl nur Credential-Branches mutiert werden.

**Lösung:**
```
// VORHER (per Migration-Block):
if (migrated) {
  await this.saveSettings();
}

// NACHHER:
private settingsDirty = false;
private markSettingsDirty() { this.settingsDirty = true; }
private async flushSettings() {
  if (this.settingsDirty) { this.settingsDirty = false; await this.saveSettings(); }
}

// In encryptGlobal:
const copy = structuredClone(settings);  // statt JSON.parse(JSON.stringify(...))
```
Nur die drei idempotenz-kritischen Marker (`_parentDirMigrated`, `_pluginDataDirsMigrated`, `_layoutMigrationStatus`) bleiben Sofort-Saves; alles andere coalesciert in `flushSettings()` nach der Migration-Kette.

**Impact:** 50-200 ms Boot-Reduktion auf SSD, mehr auf iCloud. **Effort:** m. **Risiko:** low (keine semantische Änderung, nur Coalescing).

#### FIX-PERF-28: readyPromise splitten in settingsReady und Subsystem-Readiness

**Symptom:** `AgentSidebarView.onOpen()` wartet auf `readyPromise`, was den vollständigen `doLoad()`-Abschluss bedeutet, inklusive Skill-Discovery, KnowledgeDB-Open, History-Backfill. User sieht leere Sidebar für mehrere Sekunden.

**Root Cause:** [main.ts:386-2521](src/main.ts#L386-L2521) ist eine strikt sequenzielle Await-Kette. Die meisten Subsysteme haben keine Cross-Dependencies, werden aber linear awaited.

**Lösung:**
```
// VORHER:
this.readyPromise = this.doLoad();
// In AgentSidebarView.onOpen:
await plugin.readyPromise;

// NACHHER:
this.settingsReady = this.doLoadSettings();      // bis ModeService init (~line 950)
this.bootComplete = this.doLoadRest();            // alles danach
this.skillsReady = ...; this.semanticReady = ...; this.mcpReady = ...;

// AgentSidebarView.onOpen:
await plugin.settingsReady;                        // sofort sichtbar
// AgentTask.run wartet pro Tool-Bedarf auf Subsystem-Promise
```
Slice 1: nur `settingsReady` splitten (kleinster Code-Change, größter perceived-Impact). Slice 2: Sibling-Cluster parallelisieren (memoryDB+historyDB, recipeStore+episodicExtractor, rulesLoader+workflowLoader+skillsManager+operationLogger).

**Impact:** Time-to-interactive sinkt 1-3 s auf Vaults mit vielen Skills oder großer knowledge.db. **Effort:** l. **Risiko:** high (touch-points an AgentSidebarView, ToolRegistry, Stigmergy-Registrierung; volle Regressions-Suite Pflicht).

#### Weitere Boot-Findings (gesammelt)

- **boot-01 (verworfen als perf-Fix, akzeptiert als Maintainability):** Top-Level-Import-Graph. Statische Imports der gesamten transitiven Subsystem-Kette in [main.ts:1-117](src/main.ts#L1-L117). Splitting in `doLoadCore()` + lazy `initFeature*()` lohnt für Lesbarkeit; perf-relevant ist nur das Schrumpfen des Bundles (siehe Welle 2).
- **boot-04:** Settings-Datei wird dreimal gelesen ([main.ts:483](src/main.ts#L483), [main.ts:2626](src/main.ts#L2626), [main.ts:2661](src/main.ts#L2661)). Fix: `const raw = await this.loadData()` einmal hoisten, in `loadSettings(raw?)` durchreichen. Impact: 20-80 ms. **Effort:** s.
- **boot-05:** [GlobalFileService-Konstruktor](src/core/storage/GlobalFileService.ts#L87-L117) macht sync stat-Calls für Legacy-Probe. Fix: nach erstem Probe-Resolve in `data.json` cachen und als layoutHint zurückreichen. Impact: 10-50 ms cold-disk. **Effort:** m.
- **boot-07:** Sibling-Initialisierungen sequenziell awaited ([main.ts:998-1011](src/main.ts#L998-L1011), [main.ts:1981-2020](src/main.ts#L1981-L2020)). Cleanup, decken in FIX-PERF-28 ab.
- **boot-09:** Inline `require('path'|'os'|'crypto'|'fs')` ([main.ts:398-400](src/main.ts#L398-L400), [main.ts:836](src/main.ts#L836), [main.ts:867](src/main.ts#L867)). Code-Hygiene, kein Perf-Win. Bündeln mit Review-Bot-Sweep.
- **boot-10:** Memory v2 Wiring eager. Aging-Sweep in `app.workspace.onLayoutReady()` schieben. Impact: 20-100 ms. **Effort:** m.
- **boot-11:** [BuiltinSkillMaterializer.materializeAll](src/main.ts#L1174) läuft jeden Boot komplett. Fix: `lastMaterializedFor`-Feld plus Version-Gate; nur bei Mismatch ausführen. Plus `SnapshotJob.runDailySnapshot` und `HistoryIndexer.backfillAll` in `onLayoutReady(() => window.setTimeout(..., 5_000))`. Impact: 50-300 ms auf warm Boots. **Effort:** s.

### 3.2 agent-loop

#### FIX-PERF-18: sanitizeHistoryForApi auf Single-Forward-Pass

**Symptom:** Pro API-Call drei volle History-Passes plus Per-Message-Spread, auch wenn keine Orphans existieren.

**Root Cause:** [sanitizeHistoryForApi](src/core/utils/sanitizeHistoryForApi.ts#L32-L104) sammelt erst alle tool_result-IDs, dann tool_use-IDs, dann rebuildt das Output-Array unkonditional.

**Lösung:**
```
// NACHHER (Single-Pass):
let needsRewrite = false;
const resolvedToolUseIds = new Set<string>();
const emittedToolUseIds = new Set<string>();
for (const msg of history) {
  for (const block of asContentBlocks(msg)) {
    if (block.type === 'tool_use') emittedToolUseIds.add(block.id);
    if (block.type === 'tool_result') {
      if (!emittedToolUseIds.has(block.tool_use_id)) needsRewrite = true;
      resolvedToolUseIds.add(block.tool_use_id);
    }
  }
}
if (!needsRewrite && allToolUsesResolved(emittedToolUseIds, resolvedToolUseIds)) return history;
// Fallback: existierende Rebuild-Logik
```
Common-Clean-Path kostet einen Walk statt drei plus N Spreads.

**Impact:** Einige ms pro Iteration auf langen Histories, weniger GC-Druck. **Effort:** s. **Risiko:** low.

#### FIX-PERF-19: estimateMessageTokens-Helper im Condenser

**Symptom:** [condenseHistory](src/core/AgentTask.ts#L2161-L2196) ruft `estimateTokens([msg])` pro Message in der Tail-Building-Schleife auf, also N+1 voll-Walks pro Condense-Pass.

**Root Cause:** `estimateTokens` ist API-array-zentriert; Per-Message-Aufrufe dispatchen einmal extra durch die äußere `for-of`-Schleife.

**Lösung:**
```
// NACHHER:
function estimateMessageTokens(msg: MessageParam): number {
  // walk genau diese Message inline, ohne array-of-one-Indirektion
}
// In condenseHistory:
const perMsg = history.map(estimateMessageTokens);
// rückwärts iterieren mit precomputeten Werten, statt estimateTokens([msg]) pro Iteration
```
Skip WeakMap-Cache: Last-User-Message wird durch Todo-Anchor mutiert, Invalidierungsaufwand ist es nicht wert.

**Impact:** 50-200 ms pro Condense-Pass auf 50-Message-Histories. **Effort:** s. **Risiko:** low.

#### FIX-PERF-22: Todo-Anchor auf safeHistory statt history-Mutation

**Symptom:** Pro Iteration zwei Backward-Scans über `history` plus Spread-and-Replace plus Restore-Block, der `endsWith` als Restore-Trigger nutzt.

**Root Cause:** [AgentTask.ts:1361-1370](src/core/AgentTask.ts#L1361-L1370) und [AgentTask.ts:1428-1437](src/core/AgentTask.ts#L1428-L1437) mutieren `history` und versuchen es danach zu reverten. `safeHistory` ist bereits eine sanitisierte Kopie eine Zeile später.

**Lösung:** Anchor exklusiv auf `safeHistory` aufbauen, `history` nie anfassen. Restore-Block (Zeilen 1428-1437) entfällt komplett, ebenso `todoOriginalContent` und beide Backward-Scans.

**Impact:** 2 Backward-Scans pro Iteration weg; Message-Identity bleibt für Downstream-Caches stabil. **Effort:** s. **Risiko:** low.

#### Weitere Loop-Findings (gesammelt)

- **loop-01 (siehe FIX-PERF-19):** estimateTokens-Reduktion.
- **loop-02:** [ToolRepetitionDetector.check](src/core/tool-execution/ToolRepetitionDetector.ts#L44-L85) JSON.stringify-t Input zweimal. Fix: Key einmal in `check()` berechnen, an `record()` durchreichen. **Effort:** s.
- **loop-03 (siehe FIX-PERF-25):** SkillsManager-Cache.
- **loop-04 (siehe FIX-PERF-18):** sanitize Single-Pass.
- **loop-05 (siehe FIX-PERF-10):** logInputBreakdown pre-gate.
- **loop-06 (siehe FIX-PERF-23):** cacheKey stable-stringify.
- **loop-07 (siehe FIX-PERF-08):** logOperation void.
- **loop-08 (siehe FIX-PERF-24):** Power-Steering-Dedup.
- **loop-09 (siehe FIX-PERF-22):** Todo-Anchor.
- **loop-10:** [FastPathExecutor](src/core/FastPathExecutor.ts#L289-L311) JSON.stringify-t Tool-Schemas pro Stage. Fix: stepsText und toolSchemaHint hoisten. **Effort:** s.
- **loop-12:** Sequenzielle FastPath-Stages. Fix: optionales `stage2: { kind: 'auto-read-top-n' }` in ProceduralRecipe, der die LLM-Read-Planner-Runde überspringt. **Effort:** m.

### 3.3 tool-dispatch

#### FIX-PERF-16: ToolDefinition-Cache in ToolRegistry

**Symptom:** Pro Iteration werden 2-4mal alle 63 Tools per `getDefinition()` neu allokiert (ToolDefinition-Objekt mit description + input_schema), zusätzlich pro Tool-Call in der Pipeline für die Schema-Validation.

**Root Cause:** [ToolRegistry.getToolDefinitions()](src/core/tools/ToolRegistry.ts#L323-L328) und [getFilteredToolDefinitions()](src/core/tools/ToolRegistry.ts#L334-L339) mappen ohne Cache. [ModeService.getToolDefinitions()](src/core/modes/ModeService.ts#L117-L130) dupliziert die Iteration. [ToolExecutionPipeline](src/core/tool-execution/ToolExecutionPipeline.ts#L481-L489) ruft `tool.getDefinition()` pro Dispatch.

**Lösung:**
```
// In ToolRegistry:
private definitionCache?: ToolDefinition[];
private definitionByName?: Map<ToolName, ToolDefinition>;

getToolDefinitions(): ToolDefinition[] {
  if (!this.definitionCache) {
    this.definitionCache = this.getAllTools().map(t => t.getDefinition());
    this.definitionByName = new Map(this.definitionCache.map(d => [d.name, d]));
  }
  return this.definitionCache;
}
getDefinition(name: ToolName): ToolDefinition | undefined {
  this.getToolDefinitions();
  return this.definitionByName!.get(name);
}
// Invalidieren in register(), unregister(), registerMcpTool()

// Pipeline: tool.getDefinition() -> registry.getDefinition(name)
```

**Impact:** Hunderte Objekt-Allokationen pro Task entfallen; auf Mobile/Electron messbar pro Turn. **Effort:** s. **Risiko:** low.

#### FIX-PERF-17: ModeService memoisieren

**Symptom:** Pro Dispatch werden `getAllModes()`, `getActiveMode()`, `expandToolGroups()`, `getEffectiveToolNames()` neu berechnet, jeweils mit Set-Allokationen.

**Root Cause:** [ModeService](src/core/modes/ModeService.ts#L52-L135) recomputet pure Daten, statt sie zu cachen. `TOOL_GROUP_MAP` ist `readonly`, ändert sich nie zur Laufzeit.

**Lösung:**
```
private modesCache?: ModeConfig[];
private toolNamesByMode = new Map<string, Set<string>>();
private expandedGroupsCache = new Map<readonly ToolGroupName[], string[]>();

getAllModes(): ModeConfig[] {
  if (!this.modesCache) this.modesCache = [...BUILT_IN_MODES, ...this.customModes];
  return this.modesCache;
}
getEffectiveToolNames(mode: ModeConfig): Set<string> {
  if (!this.toolNamesByMode.has(mode.slug)) {
    this.toolNamesByMode.set(mode.slug, this.computeEffectiveToolNames(mode));
  }
  return this.toolNamesByMode.get(mode.slug)!;
}
// Invalidierung in reloadGlobalModes() und im saveSettings-Hook bei Änderung
// von currentMode/customModes/modeToolOverrides/webTools.enabled
```

**Impact:** 5-10 Allokationen pro Dispatch weg; vollständige Registry-Scans weg. **Effort:** m. **Risiko:** low.

#### FIX-PERF-26: TOOLS-Tabelle als Single-Source

**Symptom:** Vier separate Quellen für jeden Tool (ToolName-Union, TOOL_METADATA, TOOL_GROUP_MAP, Registry-register-Call). Bereits vier post-hoc Audit-Fixes (BUG-021, FIX-19-28, IMP-24-06-01, FIX-29-99-01) für fehlende Einträge.

**Root Cause:** Kein zentrales deklaratives Tool-Verzeichnis. Drift ist mechanisch unvermeidbar.

**Lösung:**
```
// Neues Modul src/core/tools/toolCatalog.ts:
export const TOOLS = {
  read_file: { group: 'read', metadata: {...}, qualityGateChecklist: '...' },
  edit_file: { group: 'edit', metadata: {...}, qualityGateChecklist: '...' },
  // ...
} as const;
export type ToolName = keyof typeof TOOLS;
export const TOOL_METADATA = Object.fromEntries(
  Object.entries(TOOLS).map(([k, v]) => [k, v.metadata])
);
export const TOOL_GROUP_MAP: Record<ToolGroupName, ToolName[]> = computeFromTOOLS();
```
Registry-Konstruktoren bleiben unverändert (DI-Heterogenität); der Coverage-Test in [builtinModes.coverage.test.ts](src/core/modes/__tests__/builtinModes.coverage.test.ts) wird Tautologie und kann gelöscht werden.

**Impact:** Eliminiert eine ganze Drift-Klasse; Onboarding-Kosten für ein neues Tool sinken von 4 Edits auf 2. **Effort:** l. **Risiko:** medium.

#### Weitere Tool-Dispatch-Findings (gesammelt)

- **tool-dispatch-02 (siehe FIX-PERF-09):** validateToolInput statisch importieren.
- **tool-dispatch-04 (abgelehnt als XL):** Per-Tool-Ctor-Reduktion. Übernehmen nur die Subset-Idee aus FIX-PERF-26 (Metadata-Derivation).
- **tool-dispatch-05:** [pluginApiAllowlist.findAllowedMethod](src/core/tools/agent/pluginApiAllowlist.ts#L227-L231) linear scan. Fix: precomputed `Map<string, AllowedApiMethod>` keyed auf `${pluginId}::${method}`. **Effort:** s. Code-Hygiene, kein perf-Win.
- **tool-dispatch-06:** Tool-List-Assembly redundant. Decken in FIX-PERF-16 ab; optional ToolListBuilder-Helper extrahieren wenn FIX-PERF-16 gelandet ist.
- **tool-dispatch-07 (siehe FIX-PERF-26):** TOOLS-Tabelle.
- **tool-dispatch-08 (FIX-PERF-27):** `qualityGateChecklist` in TOOL_METADATA inlinen, [QUALITY_GATES](src/core/tools/qualityGates.ts#L20-L67) und `validateQualityGates` löschen. Bringt nebenbei zutage, dass `create_drawio` und `ingest_document` qualityGate: true claimen ohne Checklist. **Effort:** s.

### 3.4 ui-rendering

#### FIX-PERF-02: Thinking-Stream als Append

**Symptom:** Bei langen Reasoning-Streams (Opus, GPT-5-thinking, DeepSeek-R1) wird pro Chunk die komplette akkumulierte Thinking-Buffer per `setText()` neu in den DOM geschrieben.

**Root Cause:** [AgentSidebarView.ts:2017](src/ui/AgentSidebarView.ts#L2017): `if (body) body.setText(accumulatedThinking);`. Asymmetrie zum Text-Response-Stream bei [Zeile 2045](src/ui/AgentSidebarView.ts#L2045), der bereits `insertAdjacentText('beforeend', chunk)` verwendet.

**Lösung:**
```
// VORHER:
if (body) body.setText(accumulatedThinking);

// NACHHER:
if (body) body.insertAdjacentText('beforeend', chunk);
```
`accumulatedThinking` bleibt für Completion-Handler, wird aber nicht mehr für DOM-Writes konsultiert.

**Impact:** Thinking-heavy Turns 5-10x weniger CPU. **Effort:** s. **Risiko:** low.

#### FIX-PERF-03: MarkdownRenderer pro Tool-Progress in rAF coalescen

**Symptom:** Während eines agentischen Runs mit N Tool-Calls feuert `MarkdownRenderer.render()` pro `onToolProgress`-Chunk plus pro `onToolResult` plus pro `onQuestion` plus pro `onComplete`. Bei 20 grouped Tool-Calls plus Progress-Chunks sind das 40+ synchrone Markdown-Passes pro Turn.

**Root Cause:** [renderMarkdownAndWire](src/ui/AgentSidebarView.ts#L3856-L3860) hat keine Debounce, keine Chunking, keinen Cache. `onToolProgress` ([2253-2257](src/ui/AgentSidebarView.ts#L2253-L2257)) macht `outputEl.empty()` plus voller Re-Render des Buffer-Inhalts pro Chunk.

**Lösung:**
```
// onToolProgress mit per-Tool rAF-Token (vorhandenes scheduleGroupUpdate-Pattern):
const pendingRender = new WeakMap<HTMLElement, number>();
function scheduleToolProgressRender(outputEl: HTMLElement, content: string) {
  const existing = pendingRender.get(outputEl);
  if (existing) cancelAnimationFrame(existing);
  const token = requestAnimationFrame(() => {
    pendingRender.delete(outputEl);
    outputEl.empty();
    void renderMarkdownAndWire(content, outputEl, ...);
  });
  pendingRender.set(outputEl, token);
}

// onToolResult: skip wenn truncated == zuletzt gerenderter Progress-Payload
const lastRenderedProgress = new WeakMap<HTMLElement, string>();
if (lastRenderedProgress.get(outputEl) === truncated) return;
```
`onQuestion` und `onComplete` bleiben unverändert.

**Impact:** First-Paint-Latenz sinkt 30-70% auf langen Tool-Sequenzen; Scroll-Jank während Streaming verschwindet. **Effort:** m. **Risiko:** medium.

#### Weitere UI-Findings (gesammelt)

- **ui-render-01:** [AgentSettingsTab.redraw()](src/ui/AgentSettingsTab.ts#L96-L107) macht voll-Rebuild auf jeden Toggle. Fix: redraw scopen auf `agent-settings-subcontent` der aktiven Sub-Tab; in BackupTab `loadCategoryStats` per Kategorie cachen, nur nach Import/Export invalidieren. **Effort:** m.
- **ui-render-03:** Per-Message Event-Listener akkumulieren auf chatContainer. Fix: Event-Delegation für wireInternalLinks und wireCitationBadges (Single delegated Click-Handler matched per data-href); Thinking-Header-Toggle ebenfalls delegiert. One-Shot-Popups via `this.register(() => removeListener)`. **Effort:** m.
- **ui-render-05:** [clampPopupToViewport](src/ui/AgentSidebarView.ts#L4010-L4026) macht 4 sequenzielle setCssProps. Fix: in ein akkumuliertes Objekt mergen, ein terminaler setCssProps-Call. autoResizeTextarea lassen wie es ist. **Effort:** s.
- **ui-render-06:** [loadConversation](src/ui/AgentSidebarView.ts#L3260-L3271) macht sync MarkdownRenderer pro Message. Fix: rehydrateCheckpointMarkers via Promise.all parallelisieren; falls Profiling noch Jank zeigt, rAF-Yield alle 10 Messages. **Effort:** l.
- **ui-render-07:** [ProviderDetailModal.render()](src/ui/settings/ProviderDetailModal.ts#L150) rebuildt 1200-Line-Modal pro Toggle. Fix: `renderTierSection(parent)` und `renderAuthSection(parent)` extrahieren; nur Tier-Handler rerendern die Section. **Effort:** m.
- **ui-render-08:** [stepsBlockEl.outerHTML](src/ui/AgentSidebarView.ts#L2352) wird in Conversation-JSON persistiert, DOMPurify läuft pro assistant-Turn auf Load. Fix: lazy-hydrate, `<details>`-Placeholder, DOMPurify erst beim Expand-Toggle. Optional: gzip-Komprimierung im ConversationStore-Boundary. **Effort:** l.
- **ui-render-10:** [wireCitationBadges](src/ui/AgentSidebarView.ts#L3946-L4003) walkt TreeWalker pro Render. Fix: `if (!/\[\d+\]/.test(contentEl.textContent ?? '')) return;` als Early-Exit. **Effort:** s.

### 3.5 storage-io

#### FIX-PERF-01: saveSettings-Debounce und Slider-Event-Wechsel

**Symptom:** Jeder Settings-Toggle triggert vollen Deep-Clone, JSON.stringify, Encryption-Pass, zwei writeFiles plus chmod. Slider-Controls feuern pro `input`-Event, also potenziell 100+ Writes während eines Drags.

**Root Cause:** [main.ts:3209-3216](src/main.ts#L3209-L3216): keine Debounce, keine Diff-Check. Slider-Wiring in [src/ui/settings/utils.ts](src/ui/settings/utils.ts) feuert auf `input` statt `change`.

**Lösung:**
```
// In utils.ts (highest leverage, einzeilig):
// VORHER: slider.addEventListener('input', onChange)
// NACHHER: slider.addEventListener('change', onChange)

// In main.ts saveSettings:
private saveSettingsDebounced = debounce(() => this._saveSettingsRaw(), 250, true);
private lastWrittenLocal?: string;
private lastWrittenGlobal?: string;

async _saveSettingsRaw() {
  const local = JSON.stringify(encryptSettingsForSave(this.settings));
  if (local !== this.lastWrittenLocal) {
    await this.saveData(JSON.parse(local));
    this.lastWrittenLocal = local;
  }
  // analog für globalSettingsService.saveGlobal mit Byte-Vergleich
}
```

**Impact:** Setting-Toggle-Latenz von O(file-size + chmod) auf 1 I/O-Burst pro 250 ms. Slider-Drags von N Writes auf 1. **Effort:** m. **Risiko:** low.

#### FIX-PERF-29: VaultEventDispatcher mit Self-Write-Flag

**Symptom:** Pro Keystroke (Obsidian batched `modify` alle ~2s) feuern 6+ Services synchron: scheduleFileIndex, graphExtractor.extractFile, implicitConnectionService.recomputeForPath (O(n)-Cosine!), ontologyStore.updateForPath, FrontmatterIndexer, AutoTriggerObserver. Plugin-eigene Writes (PdfMarkdownMirror, FrontmatterWriter, Ingest-Summaries) re-triggern die gleiche Kette.

**Root Cause:** Jedes Feature hat seinen eigenen `vault.on('modify')`-Listener registriert ([main.ts:1845-1894](src/main.ts#L1845-L1894)). Kein zentraler Dispatcher, kein Self-Write-Marker, keine Idle-Deferal.

**Lösung:**
```
// Schritt 1 (sofort): Self-Write-Set
private pluginSelfWritePaths = new Set<string>();
markSelfWrite(path: string) {
  this.pluginSelfWritePaths.add(path);
  window.setTimeout(() => this.pluginSelfWritePaths.delete(path), 5000);
}
// In allen modify-Listenern als Erstes:
if (this.pluginSelfWritePaths.has(file.path)) return;

// Per-Path-Debounce (1500ms) um extractFile + recomputeForPath + updateForPath

// Schritt 2 (Follow-up): VaultEventDispatcher als zentraler Hub,
// requestIdleCallback für graph/implicit/ontology;
// scheduleFileIndex bleibt immediate.
```
PdfMarkdownMirror, FrontmatterWriter, IngestSummaries rufen `markSelfWrite(path)` vor jedem Write.

**Impact:** Per-Keystroke Main-Thread-Work sinkt ~70% auf großen Vaults; Agent-Write-Feedback-Loop verschwindet. **Effort:** l. **Risiko:** medium.

#### Weitere Storage-Findings (gesammelt)

- **storage-io-02:** [ConversationStore.appendMessages](src/core/history/ConversationStore.ts#L227-L248) rewriten ganze JSON pro Append. Fix Schritt 1: `saveCurrentConversation` und `saveIndex()` debouncen (250-500 ms trailing). Schritt 2 optional: Meta-Sidecar oder index.json als Source-of-Truth. NDJSON nur wenn Telemetrie weiter Pain zeigt. **Effort:** l.
- **storage-io-03 (FIX-PERF-30-precursor):** [ChatHistoryService.list()](src/core/ChatHistoryService.ts#L45-L62) liest jede Conversation. Fix: ChatHistoryService und ChatHistoryModal löschen; ConversationStore ist bereits die produktive Implementierung. **Effort:** s.
- **storage-io-04:** [TaskTelemetry.appendJsonLine](src/core/telemetry/TaskTelemetry.ts#L110-L125) rewriten ganze Datei pro Entry. Fix: `FileAdapter.append` für Common-Path, Truncate-Path nur bei Cap-Überschreitung. **Effort:** s.
- **storage-io-05:** [GitCheckpointService.pruneStaleRefs](src/core/checkpoints/GitCheckpointService.ts#L749-L798) verwendet sync fs. Fix: auf `fs.promises.*` umstellen für Hygiene. Snapshot-Parallelisierung skippen, Workload kommt nicht vor. **Effort:** m.
- **storage-io-06:** [SyncBridge.syncDirectory](src/core/storage/SyncBridge.ts#L192-L241) macht serialisierte stat-Calls und re-liest SKILL.md pro Orphan-Check. Fix: Per-Call `Map<string, boolean>` SKILL.md-Cache; Promise.all-Batches für getMtime-Pairs; SYNC_CATEGORIES via Promise.all. **Effort:** m.
- **storage-io-07:** [exists()+read()-Doppel-Stat](src/core/storage/GlobalFileService.ts#L158-L238). Fix: `tryRead(p): Promise<string | null>` Helper, der ENOENT abfängt. **Effort:** s.
- **storage-io-09 (in FIX-PERF-04 enthalten):** structuredClone in encryptGlobal.

### 3.6 knowledge-semantic

#### FIX-PERF-30: Semantic-Pipeline-Sweep

**Symptom:** Hintergrund-Enrichment dauert Stunden, Keyword-Suche re-tokenisiert das gesamte Korpus pro Query, VectorStore-Cache wird nach jedem Write komplett invalidiert.

**Root Cause:**
- [SemanticIndexService.runBackgroundEnrichment](src/core/semantic/SemanticIndexService.ts#L1184-L1199) loopt seriell, eine LLM-Roundtrip pro Chunk plus `setTimeout(0)`-Yield.
- [keywordSearch](src/core/semantic/SemanticIndexService.ts#L802-L883) baut `chunkTokensCache` pro Call und discardet nach Query; tokenisiert pro Chunk in der IDF-Pass UND erneut in der TF-Pass.
- [VectorStore.invalidateCache()](src/core/knowledge/VectorStore.ts#L176-L189) wipet den vollständigen Cache nach jedem Write; nächste Search re-decodet alle Vektoren.

**Lösung:**
```
// ks-01: Bounded-Concurrency Enrichment
const limit = pLimit(this.settings.enrichmentConcurrency ?? 4);
await Promise.all(chunks.map(c =>
  limit(() => this.enrichChunkWithContext([c.text], filePath, fullContent))
));
// setTimeout(0)-Yield pro Chunk entfernen, inter-file sleep(100) bleibt

// ks-02: Hoist chunkTokensCache + TF-Map auf SemanticIndexService,
// invalidieren via vectorStore.invalidateCache()
private chunkTokensCache?: Map<string, Set<string>>;
private chunkTfCache?: Map<string, Map<string, number>>;

// ks-03: Inkrementelle VectorStore-Cache-Mutation
// insertChunks: vorhandene Entries mit gleichem path droppen, neue pushen
// deleteByPath: cache by-path filtern
// updateChunkEnriched: by-id finden, in-place mutieren
// Full-Invalidation nur für deleteAll und resetEnrichmentStatus
```

**Impact:** Enrichment 3-6x schneller (Stunden -> <1h auf 10k Chunks); Keyword-Arm 10-50x schneller; multi-100ms-Stall nach Writes verschwindet. **Effort:** l. **Risiko:** medium.

#### Weitere Knowledge-Findings (gesammelt)

- **ks-04:** [GraphStore.getNeighbors](src/core/knowledge/GraphStore.ts#L104-L208) feuert SQL-UNION pro Frontier-Node. Fix Schritt 1: pro Hop ein Sweep mit `WHERE source_path IN (?,?,...)`; Schritt 2 optional: rekursive CTE wenn sql.js-Build sie hat. Plus `getNeighbors` und `getNeighborsWithImplicit` dedupen. **Effort:** s.
- **ks-05:** [tagMatchSearch](src/core/semantic/SemanticIndexService.ts#L897-L941) ignoriert `idx_tags_tag`; [cleanupOrphanedEdges](src/core/knowledge/VaultHealthService.ts#L1611-L1647) macht 2 COUNT(*)-Queries pro Orphan. Fix: Lazy `Map<foldedToken, Set<path>>` auf Service; Orphan-Cleanup als einzelnes DELETE mit `getRowsModified()`. **Effort:** s.
- **ks-06:** [IngestTriage.searchMemory](src/core/tools/vault/IngestTriageTool.ts#L332-L403) baut Haystack pro Fact pro Call. Fix: Map keyed auf fact-id, invalidiert per FactStore-Generation-Counter. Plus YAML-Parse-Memoisierung in [QueryBaseTool](src/core/tools/vault/QueryBaseTool.ts#L85-L93) per (path, mtime). FTS5 skippen. **Effort:** m.
- **ks-07:** [RecallMemoryTool](src/core/tools/memory/RecallMemoryTool.ts#L91-L202) instanziiert FactStore pro Call. Fix: `FactStore.listLatestWithEmbeddings()` mit LEFT JOIN; Singleton skippen, Map-Cache skippen. **Effort:** m, low-priority.
- **ks-08:** cosineSimilarity dreifach implementiert ([VectorStore.ts:659](src/core/knowledge/VectorStore.ts#L659-L671), [ImplicitConnectionService.ts:314](src/core/knowledge/ImplicitConnectionService.ts#L314), [memory/cosine.ts:14](src/core/memory/cosine.ts)). Fix Phase 1: konsolidieren in einem Helper mit 4-wide-unrolled Float32Array-Dot-Product; ImplicitConnections Batch-Transaction für Edges; Yield-Interval 1000 -> 200. Phase 2 deferred: Web-Worker für Cosine-Sweep. **Effort:** xl gesamt, Phase 1 alleine m.
- **ks-10:** [FrontmatterIndexer.indexNotes](src/core/ingest/FrontmatterIndexer.ts#L178-L198) sequenziell + mirrored Properties bei unverändertem mtime. Fix: mirrorProperties hinter mtime-unchanged-Short-Circuit ziehen. **Effort:** s.

### 3.7 bundle-size

#### FIX-PERF-11: @huggingface/transformers extern

**Symptom:** Memory-Note dokumentiert `transformers.js: ~430 KB` als größten Non-SDK-Contributor; pro User gebundlet obwohl Reranker per Default disabled.

**Root Cause:** `await import('@huggingface/transformers')` in [RerankerService.ts:180-184](src/core/knowledge/RerankerService.ts#L180-L184) ist nur syntaktisch dynamisch; esbuild im CJS-Format bundlet trotzdem, weil das Modul nicht in der `external`-Liste steht ([esbuild.config.mjs:441-465](esbuild.config.mjs#L441-L465)).

**Lösung:**
```
// esbuild.config.mjs:
external: [
  'obsidian', 'electron',
  'exceljs', 'docx', 'pptxgenjs', 'pdfjs-dist',
  '@huggingface/transformers', 'onnxruntime-web',  // NEU
],

// Neuer Build-Step: generateRerankerBundle() analog zu generateOfficeBundle()
// BundleLoader lädt reranker-bundle.js bei erster Reranker-Nutzung
```

**Impact:** ~430 KB raus aus main.js. **Effort:** m. **Risiko:** medium.

#### FIX-PERF-12: sql.js WASM als Optional-Asset

**Symptom:** [bundled-wasm.ts](src/_generated/bundled-wasm.ts) ist 968 KB on-disk, post-minify ~880 KB in main.js, also ~18% des Bundles.

**Root Cause:** [esbuild.config.mjs:227-262](esbuild.config.mjs#L227-L262) inlinet `SQL_WASM_BASE64` weil [KnowledgeDB.ts:367-368](src/core/knowledge/KnowledgeDB.ts#L367-L368) synchron `await import('../../_generated/bundled-wasm')` macht.

**Lösung:** Reuse des bestehenden Optional-Asset-Patterns (siehe RerankerService):
1. `sql-wasm.wasm` als `{version}-assets/`-Release-Asset emitten.
2. `SQL_WASM_SHA256` in [assetHashes.ts](src/core/assets/assetHashes.ts), `buildSqlWasmSpec()` in OptionalAssetManager.
3. `KnowledgeDB.loadWasmBinary()` auf OptionalAssetManager.fetch+verify+cache umstellen.
4. KnowledgeDB-abhängige Features in FirstRunWizardModal gateten ("Preparing index").
5. [bundled-wasm.ts](src/_generated/bundled-wasm.ts) und Build-Emitter löschen.

**Impact:** ~880 KB raus aus main.js (5,0 MB -> ~4,1 MB). **Effort:** m. **Risiko:** medium.

#### FIX-PERF-13: BedrockProvider lazy-load

**Symptom:** @aws-sdk/client-bedrock-runtime (~138 KB) im Bundle obwohl die meisten User Anthropic oder OpenAI nutzen.

**Root Cause:** [src/api/index.ts:9-14](src/api/index.ts#L9-L14) statische Imports aller Provider; esbuild zieht jede SDK in main.js.

**Lösung:**
```
// VORHER:
import { BedrockProvider } from './providers/bedrock';
function buildApiHandler(config): ApiHandler {
  switch (config.providerKind) {
    case 'bedrock': return new BedrockProvider(config);
  }
}

// NACHHER:
async function buildApiHandler(config): Promise<ApiHandler> {
  switch (config.providerKind) {
    case 'bedrock': {
      const { BedrockProvider } = await import('./providers/bedrock');
      return new BedrockProvider(config);
    }
  }
}
```
5 Call-Sites auf `await buildApiHandler(...)` umstellen. Kleine Provider (anthropic/openai/gateway/copilot/chatgpt-oauth) bleiben statisch.

**Impact:** ~138 KB raus aus main.js für Non-Bedrock-User. **Effort:** m. **Risiko:** medium.

#### Weitere Bundle-Findings (gesammelt)

- **FIX-PERF-14 (bundle-04):** `import git from 'isomorphic-git'` in [GitCheckpointService.ts:22](src/core/checkpoints/GitCheckpointService.ts#L22) auf per-Methode lazy-import umstellen; `initialize()` von onload auf first-use deferren. ~146 KB. **Effort:** s.
- **FIX-PERF-15 (bundle-09):** [BUNDLED_SKILLS](src/_generated/bundled-skills.ts) als Release-Asset `bundled-skills.json`, von BuiltinSkillMaterializer per `adapter.read` gelesen. ~260 KB. **Effort:** m.
- **bundle-06 (Phase 1 trivial):** Toter `import OpenAI from 'openai'` in [chatgpt-oauth.ts:15](src/api/providers/chatgpt-oauth.ts#L15) löschen. Phase 2 (REST-Wrapper für 4 Provider) skippen, 30-60 KB rechtfertigen Re-Test nicht.
- **bundle-07:** Mermaid devDep ohne Runtime-Import. Optional: Post-Build-Assertion im onEnd-Hook mit Deny-List.
- **bundle-10:** CJS-Output blockiert Tree-Shaking. Verwerfen als direkter Fix; FIX-PERF-11/12/13/14/15 liefern dieselbe Einsparung ohne Format-Wechsel.

### 3.8 context-prompt

#### FIX-PERF-20: Cache-aware Condensing-Gate

**Symptom:** Condensing feuert bei 80% (UI-Default) / 70% (AgentTask-Default) Token-Limit; invalidiert beide Rolling-Cache-Breakpoints. Auf 200k-Context werden ~160k Tokens als cache-create rewritten.

**Root Cause:** [AgentTask.ts:1482-1508](src/core/AgentTask.ts#L1482-L1508) feuert nur auf Token-Count, ignoriert (a) cache_read/cache_create-Ratio der letzten Turns und (b) 5-Minuten-TTL der Anthropic Ephemeral-Cache. Plus Default-Mismatch: [settings.ts:1784](src/types/settings.ts#L1784) = 80, [AgentTask.ts:299](src/core/AgentTask.ts#L299) = 70.

**Lösung:**
```
// Schritt 1: Default-Mismatch fixen (einen Wert wählen, dokumentieren)

// Schritt 2: Cache-aware Gate
// anthropic.ts (~263, ~356) feuert bereits cacheCreation/cacheRead in ApiStream-Events
// Plumbing: AgentTask hört auf diese Events, speichert this.lastTurnCacheReadTokens / lastTurnCacheCreateTokens

// In den existierenden Trigger-Sites (~1485, ~1740):
const shouldCondense = tokens > threshold
  && this.lastTurnCacheReadTokens > this.lastTurnCacheCreateTokens;
if (!shouldCondense) {
  // Defer eine Iteration; wenn Cache schon kalt ist, kostet condensing kaum noch was;
  // wenn Cache heiß ist, lohnt es einen Turn zu warten
}

// Schritt 3 optional: MAX_TAIL_TOKENS in condenseHistory kleiner cappen
```

**Impact:** Cache-create-Tokens nach Condensing ~30-40% weniger. **Effort:** m. **Risiko:** medium.

#### FIX-PERF-21: cache_control auf attempt_completion pinnen

**Symptom:** [anthropic.ts:147-153](src/api/providers/anthropic.ts#L147-L153) markt `anthropicTools[anthropicTools.length - 1]` mit cache_control. Bei deferred-Tool-Activation oder advisor-Filter wechselt die letzte Tool-Identität, Cache-Breakpoint wandert.

**Root Cause:** Marker reitet auf "whoever happens to be last".

**Lösung:**
```
// VORHER:
const last = anthropicTools[anthropicTools.length - 1] as ...;
last.cache_control = { type: 'ephemeral' };

// NACHHER:
const pinTool = anthropicTools.find(t => t.name === 'attempt_completion')
  ?? anthropicTools[anthropicTools.length - 1];
(pinTool as any).cache_control = { type: 'ephemeral' };
```
attempt_completion ist in der always-on Agent-Group, also auf jedem Turn präsent. Fallback auf last-tool für Subagent-Profile ohne attempt_completion.

**Impact:** ~30k-Token Tools-Cache-Block stabilisiert; find_tool/read_skill activations invalidieren nur das neue Tool, nicht den Breakpoint. **Effort:** s. **Risiko:** low.

#### Weitere Context-Findings (gesammelt)

- **FIX-PERF-25 (ctx-01):** [SkillsManager.discoverSkills()](src/core/context/SkillsManager.ts#L61-L83) intern cachen (lazy, by reference cloned reads), invalidieren in createSkill/deleteSkill/writeFile plus vault-watcher auf Skills-Folder. **Effort:** s.
- **ctx-02:** [RulesLoader.loadEnabledRules](src/core/context/RulesLoader.ts#L40-L75) mtime-keyed cachen, plus Early-Return wenn toggles leer. **Effort:** s.
- **ctx-04 (in FIX-PERF-19 enthalten):** estimateTokens-Memoisation.
- **ctx-05:** Tool-Prompt-Section ohne Memoisation. Demote: nur Cache-Invalidation-Flag splitten (toolsCacheInvalidated vs promptCacheInvalidated). Steering und Reminder-Transitionen setzen nur Prompt-Flag. **Effort:** m, low-priority.

### 3.9 background-services

#### FIX-PERF-05: VaultDNAScanner-Poll auf 30s

**Symptom:** 2-Sekunden-Poll für die gesamte Obsidian-Session, 43.200 Ticks pro 24h.

**Root Cause:** [VaultDNAScanner.ts:1186-1190](src/core/skills/VaultDNAScanner.ts#L1186-L1190) Poll dient als Safety-Net für Plugin-Toggles via Code; UI-Toggles werden bereits per `layout-change` (debounced 200ms, [main.ts:1037-1045](src/main.ts#L1037-L1045)) abgedeckt.

**Lösung:**
```
// VORHER: scheduleRecurring(syncSkills, 2_000)
// NACHHER: scheduleRecurring(syncSkills, 30_000)
// Optional: gated on document.visibilityState === 'visible'
```

**Impact:** ~30 Wakeups/min weg auf Idle. **Effort:** s. **Risiko:** low.

#### FIX-PERF-06: EmbeddingsTab-Poll nur während Build

**Symptom:** Solange Settings offen, 1s-Tick mit SQL-Query gegen knowledge.db plus DOM-Recreation, auch wenn nichts läuft.

**Root Cause:** [EmbeddingsTab.ts:275-289](src/ui/settings/EmbeddingsTab.ts#L275-L289) feuert refreshStatus pauschal.

**Lösung:**
```
// In refreshStatus(), oben:
const snapshot = JSON.stringify({
  enabled: idx?.enabled, building: idx?.building, isIndexed: ...,
  docCount, progressIndexed, progressTotal, enriching
});
if (snapshot === this.lastStatusSnapshot) return;
this.lastStatusSnapshot = snapshot;
statusEl.empty();
// ... existing rebuild

// 1s-Tick nur wenn idx?.building || idx?.enriching, sonst 5-10s
// MutationObserver durch SettingTab.hide()-Hook ersetzen
```

**Impact:** ~60 SQL-Queries/min weg während Settings offen. **Effort:** s. **Risiko:** low.

#### FIX-PERF-07: ConsoleRingBuffer entschärfen

**Symptom:** Jeder console-Call (auf Agent-Hot-Path: 50-200 Debug-Lines pro Tool-Call) allokiert `new Error()` für Stack-Capture, plus JSON.stringify auf jedes Argument. Pro Minute auf busy Sessions tausende Error-Allokationen.

**Root Cause:** [ConsoleRingBuffer.ts:154](src/core/observability/ConsoleRingBuffer.ts#L154) capturet unkonditional, [Zeile 142](src/core/observability/ConsoleRingBuffer.ts#L142) JSON.stringify-t ohne Length-Cap, [Zeile 172](src/core/observability/ConsoleRingBuffer.ts#L172) shift+push statt Ring-Index.

**Lösung:**
```
// (1) Stack-Capture nur für error-Level:
if (level === 'error') {
  try { source = new Error().stack?.split('\n')[3]?.trim(); } catch {}
}

// (2) Debug-Lines nur wenn debugMode an:
if (level === 'debug' && !this.debugModeEnabled) return;

// (3) Message-Cap:
const message = parts.join(' ');
const truncated = message.length > 2048 ? message.slice(0, 2048) + '...[truncated]' : message;

// (4) Optional: Ring-Index statt shift
private head = 0;
push(entry) {
  this.entries[this.head] = entry;
  this.head = (this.head + 1) % this.maxEntries;
}
```

**Impact:** Pro Tool-Call 5-50 ms weg auf noisy Pfaden; Steady-State Memory beschränkt. **Effort:** s. **Risiko:** low.

#### Weitere Background-Findings (gesammelt)

- **bg-03 (siehe FIX-PERF-29):** VaultEventDispatcher.
- **bg-05:** [RelayClient](src/mcp/RelayClient.ts#L33) 10s-Poll. Fix Schritt 1 (client-only): Sleep nach N leeren Polls auf 60s wachsen lassen; bei `visibilitychange` hidden pausieren. Schritt 2 (echtes Long-Poll im Worker): später. **Effort:** m.
- **bg-06:** Stufe3-Job tickt stündlich. Fix: Intervall auf 6h. **Effort:** s.
- **bg-07:** ActiveMcpSessions/McpRateLimiter cleanup alle 5min. Fix: `size > 0`-Gate. **Effort:** s.
- **bg-08:** [SuggestionBanner](src/ui/sidebar/SuggestionBanner.ts#L39-L49) SQL-Poll alle 30s. Fix Schritt 1: Interval 5min, Timer stoppen wenn disabled. Schritt 2: `onSuggestionsChanged`-Emitter auf ImplicitConnectionService. **Effort:** s.

### 3.10 memory-leaks

#### Memory-Leak-Findings (gesammelt)

- **leak-01:** [conversationHistory + uiMessages](src/ui/AgentSidebarView.ts#L128-L131) wachsen unbounded; jedes uiMessages-Entry snapshottet `stepsBlockEl.outerHTML` (50-200 KB). Fix: nach `saveCurrentConversation()` `toolStepsHtml` aus In-Memory uiMessages droppen; bei Condenser auch uiMessages mirror-prunen. **Effort:** m. **Risiko:** medium.
- **leak-04:** [MutationObservers](src/ui/settings/utils.ts#L95) ohne disconnect-Path bei Tab-Removal. Fix: EmbeddingsTab-pollHandle und observer in `plugin.register(dispose)` einhängen; settings/utils.ts wireMcmDescTooltips via Modal.Component.register registrieren. **Effort:** s.
- **leak-05:** [activeDocument.addEventListener('click', close)](src/ui/AgentSidebarView.ts#L4036-L4039) in setTimeout, kein registerDomEvent. Fix: `this.registerDomEvent(activeDocument, 'click', close)`. **Effort:** s.
- **leak-07 (in FIX-PERF-07 enthalten):** ConsoleRingBuffer Stack-Capture.

---

## 4. Dateien-Übersicht

| Datei | Art der Änderung | Wellen-Nummer | Risiko |
|---|---|---|---|
| [src/main.ts](src/main.ts) | saveSettings-Debounce, Migration-Batching, readyPromise-Split, VaultEventDispatcher, Boot-Cleanup | 1, 4 | medium |
| [src/core/storage/GlobalSettingsService.ts](src/core/storage/GlobalSettingsService.ts) | structuredClone statt JSON-Roundtrip | 1 | low |
| [src/core/storage/GlobalFileService.ts](src/core/storage/GlobalFileService.ts) | tryRead-Helper, layoutHint-Cache | 1, 3 | low |
| [src/ui/AgentSidebarView.ts](src/ui/AgentSidebarView.ts) | Thinking-Append, rAF-coalesced Tool-Progress-Render, toolStepsHtml-Drop, Event-Delegation, popover-Listener-Cleanup | 1, 3, 4 | medium |
| [src/ui/AgentSettingsTab.ts](src/ui/AgentSettingsTab.ts) | redraw scopen auf active sub-tab | 3 | low |
| [src/ui/settings/utils.ts](src/ui/settings/utils.ts) | Slider auf `change`-Event, Observer-Dispose | 1 | low |
| [src/ui/settings/EmbeddingsTab.ts](src/ui/settings/EmbeddingsTab.ts) | Diff-Bail im Poll, Tick nur während Build | 1 | low |
| [src/ui/settings/BackupTab.ts](src/ui/settings/BackupTab.ts) | loadCategoryStats cachen | 3 | low |
| [src/ui/settings/ProviderDetailModal.ts](src/ui/settings/ProviderDetailModal.ts) | renderTierSection extrahieren | 3 | low |
| [src/core/AgentTask.ts](src/core/AgentTask.ts) | estimateMessageTokens, sanitize Single-Pass, Todo-Anchor auf safeHistory, Cache-aware Condense-Gate, Cache-Flag-Split | 3 | medium |
| [src/core/utils/sanitizeHistoryForApi.ts](src/core/utils/sanitizeHistoryForApi.ts) | Single-Forward-Pass mit needsRewrite-Bail | 3 | low |
| [src/core/utils/logInputBreakdown.ts](src/core/utils/logInputBreakdown.ts) | Pre-Gate vor JSON.stringify | 1 | low |
| [src/core/tool-execution/ToolExecutionPipeline.ts](src/core/tool-execution/ToolExecutionPipeline.ts) | validateToolInput statisch, registry.getDefinition, logOperation void, cacheKey stable-stringify, pathIndex, LRU-Cap | 1, 3 | low |
| [src/core/tool-execution/ToolRepetitionDetector.ts](src/core/tool-execution/ToolRepetitionDetector.ts) | Key einmal berechnen | 3 | low |
| [src/core/tools/ToolRegistry.ts](src/core/tools/ToolRegistry.ts) | definitionCache + definitionByName | 3 | low |
| [src/core/modes/ModeService.ts](src/core/modes/ModeService.ts) | Modes/Groups/EffectiveToolNames memoisieren | 3 | low |
| Neu: [src/core/tools/toolCatalog.ts](src/core/tools/toolCatalog.ts) | TOOLS-Tabelle als Single-Source | 4 | medium |
| [src/core/tools/types.ts](src/core/tools/types.ts) | ToolName = keyof typeof TOOLS | 4 | medium |
| [src/core/tools/toolMetadata.ts](src/core/tools/toolMetadata.ts) | TOOL_METADATA aus TOOLS ableiten, qualityGateChecklist inlinen | 4 | medium |
| [src/core/tools/qualityGates.ts](src/core/tools/qualityGates.ts) | Löschen | 4 | low |
| [src/core/modes/builtinModes.ts](src/core/modes/builtinModes.ts) | TOOL_GROUP_MAP aus TOOLS ableiten | 4 | medium |
| [src/core/tools/agent/pluginApiAllowlist.ts](src/core/tools/agent/pluginApiAllowlist.ts) | Lookup-Map | 3 | low |
| [src/core/context/SkillsManager.ts](src/core/context/SkillsManager.ts) | discoverSkills-Cache mit Watcher-Invalidation | 3 | low |
| [src/core/context/RulesLoader.ts](src/core/context/RulesLoader.ts) | mtime-keyed Cache | 3 | low |
| [src/core/FastPathExecutor.ts](src/core/FastPathExecutor.ts) | stepsText/toolSchemaHint hoisten, optional auto-read-top-n Stage 2 | 3 | medium |
| [src/api/providers/anthropic.ts](src/api/providers/anthropic.ts) | cache_control auf attempt_completion pinnen, cacheCreation/cacheRead in Stream-Events | 3 | low |
| [src/api/index.ts](src/api/index.ts) | buildApiHandler async, Bedrock lazy-load | 2 | medium |
| [src/api/providers/chatgpt-oauth.ts](src/api/providers/chatgpt-oauth.ts) | Toten OpenAI-Import löschen | 2 | low |
| [esbuild.config.mjs](esbuild.config.mjs) | external-Liste erweitern, generateRerankerBundle, sql.js Optional-Asset, bundled-skills als Release-Asset | 2 | medium |
| Löschen: [src/_generated/bundled-wasm.ts](src/_generated/bundled-wasm.ts) | Ersetzt durch Optional-Asset | 2 | medium |
| Löschen: [src/_generated/bundled-skills.ts](src/_generated/bundled-skills.ts) | Ersetzt durch Release-Asset | 2 | medium |
| [src/core/knowledge/KnowledgeDB.ts](src/core/knowledge/KnowledgeDB.ts) | loadWasmBinary via OptionalAssetManager | 2 | medium |
| [src/core/knowledge/RerankerService.ts](src/core/knowledge/RerankerService.ts) | BundleLoader für reranker-bundle.js | 2 | medium |
| [src/core/knowledge/VectorStore.ts](src/core/knowledge/VectorStore.ts) | Inkrementelle Cache-Mutation, konsolidierter cosineSimilarity | 4 | medium |
| [src/core/knowledge/ImplicitConnectionService.ts](src/core/knowledge/ImplicitConnectionService.ts) | Batch-Transaction für Edges, Yield-Interval 200, dedupe cosineSimilarity | 4 | medium |
| [src/core/knowledge/GraphStore.ts](src/core/knowledge/GraphStore.ts) | IN-Clause-Sweep statt UNION-Loop, getNeighbors dedupen | 3 | low |
| [src/core/knowledge/VaultHealthService.ts](src/core/knowledge/VaultHealthService.ts) | cleanupOrphanedEdges als Single-DELETE | 3 | low |
| [src/core/semantic/SemanticIndexService.ts](src/core/semantic/SemanticIndexService.ts) | Enrichment bounded-concurrency, chunkTokensCache, tagMatchSearch invertierter Index | 4 | medium |
| [src/core/ingest/FrontmatterIndexer.ts](src/core/ingest/FrontmatterIndexer.ts) | mirrorProperties hinter mtime-Short-Circuit | 3 | low |
| [src/core/tools/vault/IngestTriageTool.ts](src/core/tools/vault/IngestTriageTool.ts) | Haystack-Cache per Generation | 3 | low |
| [src/core/tools/vault/QueryBaseTool.ts](src/core/tools/vault/QueryBaseTool.ts) | YAML-Parse-Memoisierung per (path, mtime) | 3 | low |
| [src/core/tools/memory/RecallMemoryTool.ts](src/core/tools/memory/RecallMemoryTool.ts) | FactStore.listLatestWithEmbeddings mit LEFT JOIN | 3 | low |
| [src/core/checkpoints/GitCheckpointService.ts](src/core/checkpoints/GitCheckpointService.ts) | isomorphic-git lazy-import pro Methode, pruneStaleRefs auf fs.promises | 2, 3 | low |
| [src/core/history/ConversationStore.ts](src/core/history/ConversationStore.ts) | appendMessages/saveIndex debouncen | 3 | medium |
| Löschen: [src/core/ChatHistoryService.ts](src/core/ChatHistoryService.ts) | Legacy, ersetzt durch ConversationStore | 3 | low |
| [src/core/telemetry/TaskTelemetry.ts](src/core/telemetry/TaskTelemetry.ts) | FileAdapter.append im Common-Path | 1 | low |
| [src/core/storage/SyncBridge.ts](src/core/storage/SyncBridge.ts) | SKILL.md-Cache, Promise.all für stat-Pairs und Kategorien | 3 | medium |
| [src/core/observability/ConsoleRingBuffer.ts](src/core/observability/ConsoleRingBuffer.ts) | Stack-Capture nur für error, debugMode-Gate, Message-Cap, Ring-Index | 1 | low |
| [src/core/skills/VaultDNAScanner.ts](src/core/skills/VaultDNAScanner.ts) | Poll auf 30s, visibilityState-Gate | 1 | low |
| [src/mcp/RelayClient.ts](src/mcp/RelayClient.ts) | Adaptive Backoff, visibilitychange-Pause | 1 | medium |
| [src/ui/sidebar/SuggestionBanner.ts](src/ui/sidebar/SuggestionBanner.ts) | Interval 5min, Event-Emitter-Subscription | 1 | low |
| [src/types/settings.ts](src/types/settings.ts) | condensingThreshold-Default mit AgentTask alignieren | 3 | low |

---

## 5. Nicht betroffen

Folgende Bereiche werden in diesem Plan bewusst nicht angefasst, um den Blast-Radius klein zu halten:

- **Anthropic-Streaming-Implementierung außerhalb der cache_control-Logik.** Die Tool-Use-Übersetzung, Thinking-Block-Passback und Retry-Mechanik in [anthropic.ts](src/api/providers/anthropic.ts) bleiben intakt; nur das cache_control-Pinning und das Plumbing der cacheCreation/cacheRead-Events werden ergänzt.
- **OpenAI-, Gateway-, ChatGPT-OAuth- und Copilot-Provider.** Bundle-06-Phase-2 (REST-Wrapper) ist abgelehnt; nur der tote Import wird gelöscht. Streaming-Pfade bleiben unverändert.
- **MCP-Server-Worker und MCP-Wire-Format.** Externalisierung bleibt auf transformers/onnx/bedrock/isomorphic-git beschränkt; @modelcontextprotocol bleibt im Worker gebundlet.
- **AgentTask-Iteration-Limit, ApprovalGate, ToolApprovalManager.** Die Kontrollflüsse für Approval, Repetition-Detection und Abort bleiben semantisch unverändert; nur Allokations-Profile werden optimiert.
- **FactStore, MemoryDB, RecipeStore.** Schema und Persistenz-Layer bleiben; Optimierungen sind Read-Path-only (Single-JOIN in RecallMemoryTool).
- **Checkpoint-Snapshot-Logik in GitCheckpointService außerhalb von pruneStaleRefs.** Snapshot-Erzeugung und -Restore bleiben; nur Lazy-Import und die sync-fs-pruneStaleRefs-Konvertierung werden angefasst.
- **InlineComposer und PluginWiring der Inline-Edit-Aktionen.** EPIC-33 ist gerade frisch gemerget; keine Refactor-Touch.
- **i18n-Module und Localized Strings.** Keine perf-relevanten Hotspots, kein Touch.
- **Settings-Schema-Migration in main.ts.** Reihenfolge und Logik der Migrations-Blöcke bleiben unverändert; nur die Persistenz koalesciert (FIX-PERF-04). Idempotenz-Marker werden weiter sofort persistiert.
- **Mode-System abseits der ModeService-Memoisation.** Mode-Switch und Custom-Modes bleiben funktional gleich; nur Lookup-Pfade werden gecached.
- **Stigmergy-Adapter.** Hash-Gating bleibt unverändert; nur SkillsManager-Discovery-Cache (FIX-PERF-25) reduziert die Vorab-Inventarisierung.

---

## 6. Verifikation

### Pro Welle

**Build immer Schritt 1:**
```
npm run build
```
Bei Welle 2 zusätzlich Bundle-Size-Check:
```
ls -lh main.js
# Ziel Welle 2: < 3.8 MB (heute 5.0 MB)
```

**Konkrete Messpunkte:**

| Metrik | Messung | Baseline | Ziel nach Welle |
|---|---|---|---|
| Cold-Start onload() bis sidebar interaktiv | `performance.mark` um `doLoad()` und in `AgentSidebarView.onOpen()` | ~3-6 s (Vault 5k Notes) | -300 bis -800 ms Welle 1, -1 bis -3 s Welle 4 |
| Bundle-Size (main.js) | `ls -lh main.js` | 5,0 MB | 3,5-4,1 MB nach Welle 2 |
| Settings-Toggle-Latenz | DevTools Performance Tab, Slider drag 1s | ~100 Writes | 1-4 Writes nach Welle 1 (FIX-PERF-01) |
| p50/p95 Tool-Dispatch | telemetry-Hook in `ToolExecutionPipeline.execute()` Start/Ende | ungemessen | nach Welle 3 stabil <5 ms p50, <20 ms p95 für simple Tools |
| UI-Frame-Time während Tool-Streaming | Performance Tab Frame-Chart auf 20-Tool-Run | Frames >100 ms üblich | <16 ms p50 nach FIX-PERF-02 + FIX-PERF-03 |
| Idle-Wakeups (macOS) | `powermetrics --samplers cpu_power -i 60000 -n 1` mit Plugin offen, kein User-Input | ~120 Wakeups/min | <20 Wakeups/min nach Welle 1 (FIX-PERF-05/06/07) |
| Enrichment-Wallclock auf 10k Chunks | Zeitstempel um runBackgroundEnrichment | ~3-6 h | <1 h nach Welle 4 (FIX-PERF-30) |
| Keyword-Search-Latenz | Per-Call-Timing in keywordSearch | hunderte ms | <10 ms warm nach FIX-PERF-30 |
| Editor-Latency bei Keystroke auf 1000-Note-Vault | Manuell, Stoppuhr für tippen-bis-Render-Delay | ~100-300 ms | <50 ms nach FIX-PERF-29 |
| Lange-Session-Heap | Chrome DevTools Memory Snapshot vor/nach 50-Turn-Konversation | wachsend, multi-MB pro Turn | nach FIX-PERF-leak-01 60-80% Reduktion |

### Regressionschecks pro Welle

**Welle 1:**
- Vorhandene Test-Suite (`npm test`) grün.
- Manueller Smoke-Test: Plugin onload, Settings öffnen, Tab wechseln, Slider drücken, Chat starten, Thinking-Stream beobachten (Opus-Model), Tool-Sequenz mit 5+ Tools ausführen.
- Verify dass `data.json` und `vault-operator-shared/settings.json` nach Migration konsistent (Byte-Vergleich vor/nach Boot mit identischen Einstellungen).

**Welle 2:**
- Reranker enable, Search ausführen, prüfen dass reranker-bundle.js lazy geladen wird (Network-Tab).
- KnowledgeDB-First-Run mit gelöschter Vault-Operator-Plugin-Folder; First-Run-Wizard zeigt "Preparing index"-Notice, sql-wasm.wasm wird einmal heruntergeladen, danach Cache-Hit.
- BedrockProvider auswählen, Modell-Liste fetchen, Stream ausführen.
- Skills-Verzeichnis prüfen: Bundled Skills materialisieren beim ersten Boot nach Update, danach Skip.

**Welle 3:**
- AgentTask-Test-Suite (TDD-Tests aus EPIC-24, EPIC-26) grün.
- Manuell: 50-Iteration-Run mit Tool-Calls, Condensing-Trigger, FastPath-Recipe.
- Cache-Hit-Rate prüfen via `loggedInputBreakdown` über mehrere Turns: cacheRead-Tokens steigen, cacheCreate-Tokens fallen nach Condense.

**Welle 4:**
- Vollständige Test-Suite plus `/consistency-check`-Skill für Tool-Catalog.
- Manuell: neues Tool hinzufügen, prüfen dass nur 2 Files berührt werden (toolCatalog.ts + ToolRegistry.ts).
- Editor-Latency-Test: 1000-Note-Vault, Note bearbeiten, prüfen dass Graph-Extractor nicht synchron blockt.
- Enrichment-Test: 5k-Chunk-Vault, Background-Enrichment starten, prüfen dass Search währenddessen nicht stallt.

---

## 7. Offene Fragen und Annahmen

1. **Bundle-Strategie für sql.js (FIX-PERF-12).** Soll der erste KnowledgeDB-Zugriff den 880-KB-Download blockieren (FirstRunWizardModal "Preparing index"-UX) oder soll KnowledgeDB-abhängige Features als feature-flag-gated angezeigt werden bis Asset da ist? Entscheidung beeinflusst, ob `KnowledgeDB.open()` async-throws darf oder pending-State exposen muss.

2. **condensingThreshold-Default-Vereinheitlichung (FIX-PERF-20).** Welcher Wert wird zur einzigen Source-of-Truth? UI-Default 80 (settings.ts) oder Code-Default 70 (AgentTask.ts)? Empfehlung: 75 als Kompromiss, mit Doku-Eintrag in MEMORY.md.

3. **Breaking Change im Tool-Catalog-Schema (FIX-PERF-26).** Wenn TOOLS-Tabelle als Single-Source eingeführt wird, gibt es eine Übergangsphase wo beide Strukturen existieren oder schneiden wir hart um? Empfehlung: harter Cut in einem PR plus Coverage-Test-Löschung, weil die alten Files dann tautologisch wären.

4. **ConversationStore-Format-Migration (storage-io-02 Schritt 2).** Soll Meta in einen Sidecar oder dauerhaft in index.json wandern? index.json ist heute Source-of-Truth für die Liste, würde sich anbieten, aber Cross-Vault-Sync-Verhalten muss geprüft werden.

5. **VaultEventDispatcher-Telemetrie (FIX-PERF-29).** Reicht der Self-Write-Set-Ansatz oder brauchen wir auch ein Telemetrie-Signal pro Listener-Latenz, um zukünftige Regressionen zu erkennen? Optional: einmal pro Stunde p95-Latenz pro Listener loggen.

6. **Optional-Asset-Lifecycle für bundled-skills (FIX-PERF-15).** Sollen wir den Hash-Check pro Materialize-Pass wiederholen (Robustheit gegen korruptes Asset) oder einmalig bei Download? Letzteres ist billiger, ersteres sicherer auf Sync-Plattformen.

7. **Lazy-Hydrate Trade-off in toolStepsHtml (ui-render-08).** Wenn `<details>`-Toggle die DOMPurify-Sanitierung erstmals triggert, gibt es eine spürbare Verzögerung beim Aufklappen. Akzeptabel? Alternative ist gzip-Pre-Decode beim Load, was die Hydration nur teilweise verschiebt.

8. **Feature-Flag für cache-aware Condense-Gate (FIX-PERF-20).** Soll das Verhalten hinter `advancedApi.cacheAwareCondensing: boolean` versteckt werden für ersten Release, oder direkt als neuer Default? Empfehlung: Feature-Flag default off für 2.x, default on ab 3.0.

9. **Welche Welle blockt ein Release?** Welle 1 ist klar release-fähig (low risk). Welle 2 (Bundle-Diät) ist release-fähig nach gründlichem Asset-Lifecycle-Test. Welle 3 ist release-fähig in zwei Mini-Releases (Tool-Dispatch + Loop). Welle 4 sollte als 3.0-Major angekündigt werden, weil VaultEventDispatcher und Tool-Catalog strukturelle Veränderungen sind.

---

## 8. Verworfen nach adversarialer Prüfung

- **loop-11:** rebuildPromptCache-Quadratik – Code-Pfad korrekt beschrieben, aber `cachedTools.includes`-Guard ist effektiv tot (cachedTools wird pro Rebuild neu allokiert, nicht akkumuliert).
- **ui-render-09:** Workspace-Listener-Schutz fehlt – tatsächlich korrekt via `this.register()` abgesichert.
- **storage-io-08:** In-Memory-Cache für read-mostly Files – Doppel-Stat-Problem bereits in FIX-PERF-07 (storage-io-07) abgedeckt; Cache-Layer würde Invalidierungs-Komplexität ohne messbaren Win addieren.
- **storage-io-10:** ConversationStore.saveIndex auf jeden Meta-Touch – Hot-Loop-Driver-Behauptung trifft nicht zu; Debouncing bereits in storage-io-02 abgedeckt.
- **ks-09:** foldToken-Cache und Reranker-Resources ohne TTL/LRU – dokumentierter Trade-off; Änderung würde UX ohne messbaren Memory-Win degradieren.
- **bundle-05:** JSZip in 7 Files – Imports existieren, aber esbuild im CJS-Format kann nicht code-splitten; bundle-05 setzt bundle-10 voraus, das selbst verworfen ist.
- **bundle-08:** setImmediate/Polyfill-Renaming – Symptom korrekt, Empfehlung basiert auf falscher esbuild-Annahme; gelöst via Asset-Externalisierung (Welle 2).
- **ctx-03:** DateTime-Cache-Invalidation bei Mitternacht – Date-Walk pro Iteration ist Bagatell-Kosten; Cache würde Komplexität ohne messbaren Win addieren.
- **ctx-08:** Sub-Agent rebuildt vollen Prompt – Code liest config-objekt, nicht legacy positional; Behauptung trifft nicht zu.
- **leak-02:** 30+ Listener pro Assistant-Turn akkumulieren – Listener werden mit DOM-Subtree GC-ed; in FIX-PERF-leak-03 (ui-render-03) bereits durch Event-Delegation entschärft.
- **leak-03:** AgentTaskRunner-Callbacks retainen Turn-Closure – Code zeigt task-Reference wird pro Turn neu zugewiesen, nicht akkumuliert.
- **leak-06:** AbortController genullt aber nicht reused – AbortSignal wird uniform durch AgentTask propagiert (1270, 1295, 1972); Vorwurf nicht haltbar.
- **leak-08:** ExtractionQueue-Items wachsen unbounded – MAX_ACTIVE_ITEMS-Cap (Zeile 231) plus parkedItems-Overflow plus sessionDisabledReason-Short-Circuit decken den Pfad ab.