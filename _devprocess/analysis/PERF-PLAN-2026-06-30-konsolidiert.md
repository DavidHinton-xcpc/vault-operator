# Performance-Gesamtpaket: Vault Operator (konsolidiert)

> Datum: 2026-06-30
> Vorgaenger: [PERF-AUDIT-2026-06-30.md](PERF-AUDIT-2026-06-30.md) (Detail-Findings, 82 verifizierte Items)
> Zusatzeingabe: zweiter Audit-Bericht (Vault-Reality-Check plus 10 neue Findings)
> Status: zur Freigabe pro Welle

Dieses Dokument konsolidiert beide Audit-Berichte zu einem priorisierten Umsetzungspaket. Der bestehende [PERF-AUDIT](PERF-AUDIT-2026-06-30.md) bleibt die Findings-Datenbank mit allen file:line-Belegen und VORHER/NACHHER-Beispielen. Dieses Dokument bestimmt die Reihenfolge, fuegt die neuen Items als FIX-PERF-31..43 ein und definiert harte Messziele.

---

## 1. Vault-Reality-Check

Die Performance-Diskussion war bisher abstrakt. Mit den Zahlen aus dem zweiten Bericht wird die Dringlichkeit jeder Welle quantifizierbar:

| Groesse | Wert | Konsequenz |
|---|---|---|
| `knowledge.db` Groesse | 321 MB | PRAGMA integrity_check beim Boot blockiert Renderer linear in DB-Groesse |
| Markdown-Dateien im Vault | 3.653 | [AgentSidebarView.ts:1237](src/ui/AgentSidebarView.ts#L1237) sortiert sie pro Nachricht |
| Conversations im History-Panel | 368 | rendert alle vollstaendig, kein Debounce auf Filter |
| Skill-Verzeichnisse | 79 | jeder Boot scannt rekursiv |
| Skill-Dateien (inkl. Versionen) | 2.584 | BuiltinSkillMaterializer rewrited unveraendert |
| `console.debug`-Aufrufstellen | 365 | jeder Aufruf serialisiert, baut Stack, shiftet Array |
| sql.js-Instanzen | 3 (knowledge, vector, graph) | jede dekodiert WASM separat |
| `main.js` Bundle | 5,1 MB | ~880 KB inline WASM, ~260 KB Skills, Bedrock-SDK eager |

---

## 2. Sieben Wellen im Ueberblick

| Welle | Titel | Ziel | Effort | Release-fertig? |
|---|---|---|---|---|
| 0 | Messen | Baselines fixieren, CI-Budget einfuehren | 2-3 Tage | nein (Pflicht-Vorstufe) |
| 1 | Quick Wins (Turn-Pfad + Idle) | Sidebar <500 ms warm, Turn-Vorbereitung p95 <150 ms | 1 Woche | ja, 2.x-Minor |
| 2 | Bundle-Diaet + DB-Sharing | `main.js` <4 MB, sql.js-Boot -200 bis -500 ms | 1 Woche | ja, 2.x-Minor |
| 3 | Boot-Entkopplung (shellReady / servicesReady) | TTI -1 bis -3 s auf grossem Vault | 1 Woche | ja, 2.x-Minor |
| 4 | Loop-Refactor + Cache-Strategie | Per-Turn-Allokationen gegen Null, Cache-Hit-Rate sichtbar | 1 Woche | ja, 2.x-Minor |
| 5 | Strukturelle Drift + Background-Koordinator | Drift-Bug-Klasse killen, History skalierbar | 2-3 Wochen | 3.0-Major |
| 6 | SQL-Worker + Modul-Split | 321-MB-DB blockiert Renderer nie wieder | 3+ Wochen | 3.x-Major |

---

## 3. Welle 0: Messen

Ohne Welle 0 ist jede spaetere Welle nur Bauchgefuehl. Hier wird die Mess-Infrastruktur eingezogen, die Welle 1 bis 6 als Wirkungs-Beweis brauchen.

### MEAS-01: performance.mark um alle Hot-Path-Phasen

`performance.mark` um `doLoad()` Start/Ende, `AgentSidebarView.onOpen()` Start/erst-Render-fertig, `AgentTask.run()` Start/erster Tool-Dispatch, `api.createMessage()` Start/erster Token. Output via Telemetry-Hook in `ConsoleRingBuffer`.

**Effort:** s. **Risiko:** low.

### MEAS-02: Hostseitige TTFT separat von Provider-Latenz

Im Stream-Handler messen: `t_send_click -> t_provider_call_dispatched` (host-prep) vs. `t_provider_call_dispatched -> t_first_token` (provider). Heute werden beide vermischt; ohne Trennung weiss man nicht, ob Welle 1 oder Welle 4 wirkt.

**Effort:** s. **Risiko:** low.

### MEAS-03: Benchmark-Vault skripten

Script unter `scripts/benchmark-vault.mjs`: erzeugt 5.000 Notizen (variable Groesse), 1.000 Conversations als History-Fixtures, 300-MB-DB-Snapshot als Tar-Asset. Reproduzierbar fuer alle Wellen.

**Effort:** m. **Risiko:** low.

### MEAS-04: Ziele festschreiben

Harte Targets, gegen die jede Welle validiert:

| Metrik | Heute (geschaetzt) | Ziel nach Welle 1 | Ziel nach Welle 3 |
|---|---|---|---|
| Sidebar warm (TTI) | 3-6 s | <2 s | <500 ms |
| Turn-Vorbereitung p95 (host) | ungemessen | <500 ms | <150 ms |
| Send-Click bis erstes Token (host-Anteil) | ungemessen | <300 ms | <100 ms |
| Settings-Toggle-Latenz | 100 Writes/Slider | 1-4 Writes | unveraendert |
| Bundle `main.js` | 5,1 MB | unveraendert | unveraendert (Welle 2: <4 MB) |
| Idle-Wakeups (powermetrics) | ~120/min | <20/min | <10/min |

**Effort:** s (Dokumentation). **Risiko:** low.

### MEAS-05: CI-Performance-Budget

GitHub-Actions-Job, der bei jedem PR die `main.js`-Groesse misst und die Baseline aus Welle 0 als Schwelle setzt. Spaeter erweiterbar um cold-start-bench.

**Effort:** m. **Risiko:** low.

---

## 4. Welle 1: Quick Wins (Turn-Pfad und Idle)

13 Items, alle isoliert testbar, alle low-medium Risk. Die 10 Items aus dem urspruenglichen [PERF-AUDIT Welle 1](PERF-AUDIT-2026-06-30.md) bleiben. Vier Items aus dem zweiten Bericht kommen dazu (FIX-PERF-31..34 + FIX-PERF-35-Quick).

### Aus PERF-AUDIT uebernommen

| ID | Titel | Effort |
|---|---|---|
| FIX-PERF-01 | saveSettings-Debounce + Slider auf `change` | m |
| FIX-PERF-02 | Thinking-Stream als Append statt `setText` | s |
| FIX-PERF-03 | rAF-coalesced Tool-Progress-Render | m |
| FIX-PERF-04 | Settings-Migration-Writes batchen, `structuredClone` | m |
| FIX-PERF-05 | VaultDNAScanner-Poll raus (statt 2s->30s nun komplett event-driven) | s |
| FIX-PERF-06 | EmbeddingsTab-Poll nur waehrend Build | s |
| FIX-PERF-07 | ConsoleRingBuffer Stack-Capture gaten, Message-Cap | s |
| FIX-PERF-08 | `logOperation` void statt await | s |
| FIX-PERF-09 | `validateToolInput` statisch importieren | s |
| FIX-PERF-10 | `logInputBreakdown` pre-gate vor JSON.stringify | s |

Detail-Specs siehe [PERF-AUDIT-2026-06-30.md Abschnitt 3](PERF-AUDIT-2026-06-30.md#3-findings-im-detail).

### Neu hinzugefuegt aus zweitem Bericht

#### FIX-PERF-31: scheduleRecurring promise korrekt awaiten

**Symptom:** Lang laufende Hintergrund-Jobs (FrontmatterBackfill, SnapshotJob, Aging-Sweep) koennen sich ueberlappen und parallel mehrfach aktiv sein.

**Root Cause:** [scheduleRecurring.ts:29](src/util/scheduleRecurring.ts#L29) startet das Promise, wartet aber nicht, bevor das naechste Interval feuert. Der Kommentar verspricht das Gegenteil.

**Loesung:**
```
// VORHER:
const handle = setInterval(() => { void job(); }, intervalMs);

// NACHHER:
let running = false;
const tick = async () => {
  if (running) return;
  running = true;
  try { await job(); } finally { running = false; }
};
const handle = setInterval(tick, intervalMs);
```
Plus expliziter Run-on-Cancel mit `clearInterval(handle)` und `await runningPromise` im Cleanup.

**Impact:** Verhindert ueberlappende DB-Writes, schliesst Bug-Klasse. **Effort:** s. **Risiko:** low.

#### FIX-PERF-32: discoverSkills-Doppelaufruf eliminieren

**Symptom:** Vor jedem Tool-Call wird die Skill-Struktur zweimal vom Dateisystem gelesen: einmal aus [AgentSidebarView.ts:1284](src/ui/AgentSidebarView.ts#L1284) (UI-Pfad), einmal aus [AgentTask.ts:447](src/core/AgentTask.ts#L447) mit 1,5 s Timeout (Agent-Pfad).

**Root Cause:** Beide Pfade rufen unabhaengig `SkillsManager.discoverSkills()` auf. Kein gemeinsamer Cache.

**Loesung:** `SkillsManager` haelt internen `Promise<Skill[]>`-Cache mit mtime-keyed Invalidation (kombiniert mit FIX-PERF-25 aus PERF-AUDIT). Beide Pfade konsumieren denselben Promise. Bei Skill-Event (file create/modify/delete in skills/) invalidieren.

**Impact:** Cold-Turn -1 bis -1,5 s auf Vault mit 79 Skill-Verzeichnissen. **Effort:** m. **Risiko:** low.

#### FIX-PERF-33: Vault-Kontext ereignisbasiert cachen

**Symptom:** [AgentSidebarView.ts:1237](src/ui/AgentSidebarView.ts#L1237) sortiert alle 3.653 Markdown-Dateien des Vaults pro Send-Klick, um den Vault-Kontext-Block zu bauen.

**Root Cause:** Build erfolgt eager aus `app.vault.getMarkdownFiles()` plus `.sort()` ohne Cache.

**Loesung:** `VaultContextCache`-Service haelt sortierte Liste. Invalidation per `vault.on('create'|'delete'|'rename')`. Kein Rebuild bei `modify` (Inhalt aendert sich, Sortierung nicht). Initial-Build einmal im Sidebar-onOpen, danach inkrementell.

**Impact:** Send-Klick-Latenz -100 bis -300 ms auf grossem Vault. **Effort:** m. **Risiko:** low.

#### FIX-PERF-34: Memory-Embedding parallel oder gecached vor Send

**Symptom:** [AgentSidebarView.ts:2673](src/ui/AgentSidebarView.ts#L2673) erzeugt vor dem Hauptrequest synchron ein zusaetzliches Embedding (fuer Memory-Recall).

**Root Cause:** Embedding wird sequenziell vor `api.createMessage()` ausgefuehrt; Provider-Call wartet darauf.

**Loesung:** Zwei Stufen:
1. Embedding parallel zum Provider-Call starten, Ergebnis nur in System-Prompt-Erweiterung verwenden wenn rechtzeitig da. Fallback: ohne Memory-Augmentation senden.
2. Embedding-Cache (LRU 100) keyed auf den genauen User-Text, weil identische Re-Sends sonst neu embedden.

**Verifikation Kritisch:** Verhalten muss erhalten bleiben. Tests gegen [EpisodicExtractor](src/core/memory) plus Snapshot-Test der finalen System-Prompts.

**Impact:** Send-Klick bis erstes Token -100 bis -400 ms. **Effort:** m. **Risiko:** medium.

#### FIX-PERF-35 (Quick): HistoryPanel-Filter debouncen

**Symptom:** [HistoryPanel.ts:133](src/ui/sidebar/HistoryPanel.ts#L133) baut bei jedem Tastendruck im Filter die volle Liste der 368 Conversations neu auf.

**Root Cause:** Kein Debounce, kein Visible-Window.

**Loesung Welle 1 (Quick):** Debounce 300 ms auf Filter-Input. Volle Virtualisierung folgt in Welle 5 als FIX-PERF-38.

**Impact:** Filter-Typing fluessig. **Effort:** s. **Risiko:** low.

### Reihenfolge in Welle 1

1. **Tag 1-2:** FIX-PERF-31 (Bug zuerst, sonst koennen ueberlappende Jobs Welle-1-Messungen verfaelschen).
2. **Tag 2-3:** FIX-PERF-04, FIX-PERF-01 (Settings-Pfad, hoechster perceived Impact).
3. **Tag 3-4:** FIX-PERF-32, FIX-PERF-33, FIX-PERF-34 (Turn-Vorbereitung, profitieren maximal von MEAS-02).
4. **Tag 4-5:** FIX-PERF-02, FIX-PERF-03 (UI-Streaming).
5. **Tag 5:** FIX-PERF-05, FIX-PERF-06, FIX-PERF-07, FIX-PERF-35 (Idle-Cleanup, kleine UI-Quick-Wins).
6. **Tag 6-7:** FIX-PERF-08, FIX-PERF-09, FIX-PERF-10 (Single-PR Cleanup-Bundle).

---

## 5. Welle 2: Bundle-Diaet plus DB-Sharing

Sieben Items. Fuenf aus PERF-AUDIT, zwei neu.

### Aus PERF-AUDIT uebernommen

| ID | Titel | Effort | Bundle-Gewinn |
|---|---|---|---|
| FIX-PERF-11 | transformers + onnxruntime-web extern als `reranker-bundle.js` | m | -430 KB |
| FIX-PERF-12 | sql.js WASM als Optional-Asset (Pattern wie ONNX) | m | -880 KB |
| FIX-PERF-13 | BedrockProvider lazy-load | m | -138 KB |
| FIX-PERF-14 | isomorphic-git lazy-import pro Methode | s | -146 KB |
| FIX-PERF-15 | BUNDLED_SKILLS als Release-Asset, lazy gelesen + Hash-Skip | m | -260 KB |

Detail-Specs siehe [PERF-AUDIT-2026-06-30.md Abschnitt 3.7](PERF-AUDIT-2026-06-30.md#37-bundle-size).

### Neu hinzugefuegt

#### FIX-PERF-36: sql.js-Runtime zwischen den drei DBs teilen

**Symptom:** Vault Operator oeffnet drei sql.js-DBs (knowledge.db, vectors.db, graph.db) und jede dekodiert WASM separat und initialisiert die Runtime.

**Root Cause:** [KnowledgeDB.ts:304](src/core/knowledge/KnowledgeDB.ts#L304) (und Aequivalente in VectorStore, GraphStore) laden sql.js jeweils selbststaendig. Kein Shared-Module-Pattern.

**Loesung:** `SqlJsRuntime`-Singleton mit einmaligem `initSqlJs()`-Promise. Alle drei DB-Wrapper konsumieren dasselbe Module-Objekt. WASM-Bytes werden nur einmal dekodiert.

```
// NACHHER:
let runtimePromise: Promise<SqlJsStatic> | null = null;
export function getSqlJsRuntime() {
  if (!runtimePromise) {
    runtimePromise = initSqlJs({ locateFile: () => OptionalAssetManager.getSqlWasmUrl() });
  }
  return runtimePromise;
}
```

**Impact:** Boot -150 bis -400 ms (WASM-Decode dreifach -> einfach). **Effort:** m. **Risiko:** low.

#### FIX-PERF-37: PRAGMA integrity_check aus Boot raus

**Symptom:** Beim Start fuehrt jede der drei DBs `PRAGMA integrity_check` aus. Auf knowledge.db (321 MB) dauert das mehrere Sekunden und blockiert den Renderer.

**Root Cause:** [main.ts:1897](src/main.ts#L1897) ruft Integritaetspruefung als Teil von KnowledgeDB-Open. Defensive Massnahme aus AUDIT-003, aber zu teuer fuer Hot-Boot.

**Loesung:**
1. Beim Start nur Quick-Check (`PRAGMA quick_check(1)` mit max-1-Row-Output), dauert Millisekunden.
2. Volles `integrity_check` nur in drei Faellen:
   - nach Crash (Marker-File `last-shutdown-clean` fehlt -> Recovery-Pfad)
   - nach Schema-Migration (Migration-Code triggert explizit)
   - Idle-Job einmal pro Woche im `requestIdleCallback`-Pfad
3. Bei integrity-Fehler im Idle-Check: Notice + Auto-Repair-Vorschlag (analog VaultHealthRepairModal).

**Impact:** Cold-Boot -500 ms bis -3 s auf 321-MB-DB. **Effort:** s. **Risiko:** medium (Recovery-Pfad muss bullet-proof sein, sonst stille DB-Korruption; siehe KnowledgeDB-Corruption-Lehre in [bug_history](../../.claude/projects/-Users-sebastianhanke-projects-obsidian-agent/memory/project_bug_history.md)).

### Reihenfolge in Welle 2

1. **Tag 1-2:** FIX-PERF-36 (Voraussetzung fuer FIX-PERF-37 und FIX-PERF-12).
2. **Tag 2-3:** FIX-PERF-37 (groesster sichtbarer Boot-Win bei realer Vault-Groesse).
3. **Tag 3-4:** FIX-PERF-11 (Vorlage existiert via Reranker-Pattern).
4. **Tag 4-5:** FIX-PERF-12 (gleiche Mechanik, groesserer Brocken; haengt an FIX-PERF-36).
5. **Tag 6-7:** FIX-PERF-13, FIX-PERF-14, FIX-PERF-15 (parallel-faehige Branches).

---

## 6. Welle 3: Boot-Entkopplung

Architektur-Uebernahme aus zweitem Bericht: zwei explizite Readiness-Stufen statt eines Monolith-`readyPromise`.

### Konzept

```
shellReady    Settings geladen + Sidebar interaktiv (Input, Send, Modellwahl)
servicesReady KnowledgeDB, Memory, VaultDNA, Health, Skills, Stigmergy
```

`shellReady` muss in <500 ms auf warmem Boot erfuellt sein. `servicesReady` darf 1-3 s brauchen.

### Items

| ID | Titel | Effort |
|---|---|---|
| FIX-PERF-28 (erweitert) | `readyPromise` splitten in `shellReady` + `servicesReady` plus Subsystem-Promises (memoryReady, semanticReady, mcpReady, skillsReady) | l |
| FIX-PERF-28b | Memory, History, VaultDNA, Health lazy nach `app.workspace.onLayoutReady()` starten | m |
| FIX-PERF-28c | `AgentSidebarView.onOpen()` wartet nur auf `shellReady`; Send-Knopf zeigt "preparing services" Disabled-State falls noch nicht ready | s |
| FIX-PERF-28d | `AgentTask.run` wartet pro Tool-Bedarf auf passendes Subsystem-Promise (`semanticReady` fuer Vector-Tools, `skillsReady` fuer Skill-Discovery) | m |
| Constraint | GlobalFS-Konstruktor weiter mit `layoutHint` aufrufen, sonst Settings-Loss-Risiko (siehe [feedback_globalfs_boot_race](../../.claude/projects/-Users-sebastianhanke-projects-obsidian-agent/memory/feedback_globalfs_boot_race.md)) | dokumentieren |

**Impact:** TTI -1 bis -3 s. **Effort:** l. **Risiko:** high (touch-points an Sidebar, ToolRegistry, Stigmergy-Registrierung; volle Regressions-Suite Pflicht).

### Reihenfolge in Welle 3

1. **Tag 1-2:** `shellReady` einfuehren, alle bisherigen `await plugin.readyPromise` mappen auf `await plugin.shellReady`. Service-Initialisierungen bleiben sequentiell, aber im Hintergrund.
2. **Tag 3:** Subsystem-Promises hinzufuegen (`memoryReady`, `semanticReady`, `mcpReady`, `skillsReady`).
3. **Tag 4-5:** Lazy-Start fuer Memory, History, VaultDNA, Health nach `onLayoutReady()`.
4. **Tag 6-7:** Regressions-Suite, manueller Smoke-Test auf 5-Conversation-Vault und 1000-Conversation-Vault.

---

## 7. Welle 4: Loop-Refactor und Cache-Strategie

Uebernommen aus [PERF-AUDIT Welle 3](PERF-AUDIT-2026-06-30.md) ohne Aenderung. Items FIX-PERF-16 bis FIX-PERF-25.

Kernpunkte:
- FIX-PERF-16: ToolDefinition-Cache (`Map<ToolName, ToolDefinition>`) in `ToolRegistry`
- FIX-PERF-17: ModeService memoisieren (`getAllModes`, `expandToolGroups`, `getEffectiveToolNames`)
- FIX-PERF-18: `sanitizeHistoryForApi` Single-Forward-Pass mit `needsRewrite`-Bail
- FIX-PERF-19: `estimateMessageTokens`-Helper, Condenser-Pass-Reduktion
- FIX-PERF-20: Cache-aware Condensing-Gate (cacheRead-Tokens > cacheCreate-Tokens als Defer-Signal)
- FIX-PERF-21: `cache_control` auf `attempt_completion` pinnen statt last-tool
- FIX-PERF-22 bis FIX-PERF-25: weitere Mikro-Optimierungen (siehe Detail-AUDIT)

**Welle 4 profitiert maximal von Welle 0**, weil MEAS-02 (host-TTFT) den Cache-Hit-Effekt sichtbar macht.

---

## 8. Welle 5: Strukturelle Drift plus Background-Koordinator

Items FIX-PERF-26 bis FIX-PERF-30 aus PERF-AUDIT plus drei neue (FIX-PERF-38..40).

### Aus PERF-AUDIT uebernommen

| ID | Titel | Effort |
|---|---|---|
| FIX-PERF-26 | TOOLS-Tabelle als Single-Source (loest BUG-021, FIX-19-28, IMP-24-06-01, FIX-29-99-01) | l |
| FIX-PERF-27 | `qualityGateChecklist` in TOOL_METADATA inlinen, `qualityGates.ts` loeschen | s |
| FIX-PERF-29 | VaultEventDispatcher mit Self-Write-Flag und `requestIdleCallback` | l |
| FIX-PERF-30 | Semantic-Pipeline-Sweep (bounded-concurrency, keyword-Cache, inkrementelle VectorStore-Cache-Mutation) | l |

### Neu hinzugefuegt

#### FIX-PERF-38: HistoryPanel virtualisieren

**Symptom:** [HistoryPanel.ts:133](src/ui/sidebar/HistoryPanel.ts#L133) rendert alle 368 Conversations als DOM-Knoten. Scroll-Performance leidet, Filter rebuildt komplett.

**Root Cause:** Kein Visible-Window-Pattern. Voll-Render bei jedem State-Wechsel.

**Loesung:** Virtualisierung mit ~30 sichtbaren Items plus 5-Item-Overscan. Standard-Pattern via `IntersectionObserver` auf Top/Bottom-Sentinels. Filter-Logik bleibt in-memory (368 Items sind klein), aber Render projeziert nur sichtbares Fenster.

**Impact:** Scroll fluessig auch bei 5000+ Conversations. Initial-Render <50 ms. **Effort:** m. **Risiko:** medium (Edge-Cases bei Tastatur-Navigation, Selection, Multi-Select).

#### FIX-PERF-39: Background-Job-Koordinator

**Symptom:** SnapshotJob, Aging-Sweep, FrontmatterBackfill, InboxTriage, Stufe3PeriodicJob laufen ohne Koordination. Wenn zwei lange Jobs zusammenfallen, blockieren sie sich gegenseitig oder die DB.

**Root Cause:** Jeder Job hat eigenen `scheduleRecurring`-Aufruf, kein zentraler Scheduler.

**Loesung:** `BackgroundJobCoordinator`-Service mit:
- Job-Registrierung mit Prioritaet (low/normal/high)
- Mutex pro DB-Connection (knowledge, vector, graph)
- Idle-Scheduling: low-priority Jobs nur in `requestIdleCallback`
- Cancellation auf `onunload` (kein dangling Promise)
- Telemetrie pro Job (Laufzeit p50/p95, Conflict-Count)

Verhindert systemisch die Bug-Klasse, fuer die FIX-PERF-31 nur den Einzelfall fixt.

**Impact:** Editor-Latenz stabil unter Last, keine ueberlappenden DB-Writes. **Effort:** l. **Risiko:** medium.

#### FIX-PERF-40: AgentRuntimeContext-Duplizierung aufloesen

**Symptom:** Dieselbe Kontextlogik existiert doppelt: einmal in `AgentSidebarView` (UI-Pfad), einmal in `AgentTask` (Agent-Pfad).

**Root Cause:** `AgentRuntimeContext` wurde eingefuehrt, aber die Sidebar wurde nie darauf umgestellt.

**Loesung:** Sidebar konsumiert `AgentRuntimeContext` statt eigene Build-Logik. Eliminiert Drift-Risiko bei zukuenftigen Aenderungen am Kontext-Schema.

**Impact:** keine Perf, hohe Maintainability. **Effort:** m. **Risiko:** medium (Touch-Points in Sidebar).

### Reihenfolge in Welle 5

1. **Woche 1:** FIX-PERF-39 (zentraler Koordinator als Voraussetzung fuer Welle-6-Migration).
2. **Woche 2:** FIX-PERF-26 + FIX-PERF-27 (Single-Source als Bundle).
3. **Woche 2:** FIX-PERF-29 (VaultEventDispatcher; profitiert von FIX-PERF-39).
4. **Woche 3:** FIX-PERF-30 (Semantic-Pipeline).
5. **Woche 3:** FIX-PERF-38, FIX-PERF-40 (parallel-faehig).

---

## 9. Welle 6: SQL-Worker und Modul-Split

| ID | Titel | Effort |
|---|---|---|
| FIX-PERF-41 | sql.js plus `integrity_check` in dedizierten Worker auslagern | xl |
| FIX-PERF-41b | Comlink/postMessage-Bridge fuer KnowledgeDB/VectorStore/GraphStore-API | xl |
| FIX-PERF-42 | `main.ts` in `lifecycle/`, `bootstrap/`, `wiring/`-Module zerlegen | xl |
| FIX-PERF-43 | Grosse Modal-Module aus `main.js` auslagern (VaultHealthRepairModal 1552 LOC, ModelConfigModal 1667 LOC, BackupTab) | l |

**Begruendung Welle 6 separat:**
- SQL-Worker ist groesster strukturelle Eingriff. Eigener Branch, eigenes Release-Risiko.
- 4.0-Major-Release angebracht (Welle 5 bleibt 3.2.x silent, siehe Abschnitt 13).
- Profitiert von Welle 5 (Background-Koordinator als Worker-Bridge-Vorlage).

---

## 10. Dateien-Uebersicht (Delta zum Audit)

Die [PERF-AUDIT Tabelle](PERF-AUDIT-2026-06-30.md#4-dateien-uebersicht) bleibt vollstaendig. Hier nur die neuen Files aus FIX-PERF-31..43:

| Datei | Aenderung | Welle | Risiko |
|---|---|---|---|
| [src/util/scheduleRecurring.ts](src/util/scheduleRecurring.ts) | Promise-await im Tick-Loop | 1 | low |
| [src/core/context/SkillsManager.ts](src/core/context/SkillsManager.ts) | Promise-Cache mit mtime-Invalidation (kombiniert mit FIX-PERF-25) | 1 | low |
| Neu: src/core/context/VaultContextCache.ts | Sortierte File-Liste, event-invalidiert | 1 | low |
| [src/ui/AgentSidebarView.ts](src/ui/AgentSidebarView.ts) | VaultContextCache konsumieren statt sortieren; Memory-Embedding parallel; AgentRuntimeContext konsumieren | 1, 5 | medium |
| [src/ui/sidebar/HistoryPanel.ts](src/ui/sidebar/HistoryPanel.ts) | Filter-Debounce (1), Virtualisierung (5) | 1, 5 | medium |
| Neu: src/core/knowledge/SqlJsRuntime.ts | Singleton-Loader fuer sql.js | 2 | low |
| [src/core/knowledge/KnowledgeDB.ts](src/core/knowledge/KnowledgeDB.ts) | SqlJsRuntime konsumieren; quick_check statt integrity_check | 2 | medium |
| [src/core/knowledge/VectorStore.ts](src/core/knowledge/VectorStore.ts) | SqlJsRuntime konsumieren | 2 | low |
| [src/core/knowledge/GraphStore.ts](src/core/knowledge/GraphStore.ts) | SqlJsRuntime konsumieren | 2 | low |
| [src/main.ts](src/main.ts) | shellReady/servicesReady-Split; integrity_check-Pfad in Idle-Job; modularisieren (Welle 6) | 3, 6 | high |
| Neu: src/core/background/BackgroundJobCoordinator.ts | Zentraler Scheduler mit Mutex und Idle-Pfad | 5 | medium |
| Neu: src/core/knowledge/SqlWorker.ts + sql-worker.bundle.js | Worker-Bridge | 6 | high |
| Geteilt: lifecycle/, bootstrap/, wiring/ Module aus main.ts | Modul-Split | 6 | high |

---

## 11. Nicht betroffen

Zusaetzlich zur [PERF-AUDIT Liste](PERF-AUDIT-2026-06-30.md#5-nicht-betroffen):

- **DB-Schema und Migrationspfad.** Welle 6 verschiebt sql.js in Worker, aber Schema bleibt unveraendert.
- **Memory-Recall-Semantik.** FIX-PERF-34 darf das Verhalten nicht aendern; nur Timing parallelisieren. Snapshot-Tests gegen System-Prompts vor und nach.
- **History-Conversation-Format.** FIX-PERF-38 virtualisiert das Rendering, nicht die Speicherung.
- **Stigmergy-RPC-Protokoll.** Welle 1 fixt nur den Sync-Wait, nicht die Wire-Format-Ebene.

---

## 12. Verifikation

### Welle 0

Akzeptanz: alle vier `performance.mark`-Sets erscheinen im `ConsoleRingBuffer`. Benchmark-Vault-Script laeuft. Baseline-Tabelle in `_devprocess/analysis/PERF-BASELINE-2026-07-XX.md` checked-in.

### Welle 1

```
npm run build
npm test
```
Plus manueller Smoke-Test auf Benchmark-Vault:
- Cold-Boot mit Stoppuhr
- Settings-Toggle-Spam (Slider 1 s draggen, Writes via DevTools-Network zaehlen)
- Send-Klick auf neue Conversation, host-TTFT messen
- 50-Iteration-Run mit Tool-Sequenz

**Ziel-Check:** Sidebar warm <2 s, Turn-Vorbereitung p95 <500 ms, Idle-Wakeups <20/min.

### Welle 2

Zusaetzlich:
```
ls -lh main.js              # Ziel: <4,0 MB
```
- Reranker enable, Search ausfuehren, pruefen dass reranker-bundle.js lazy geladen wird (Network-Tab).
- Drei DBs oeffnen, pruefen dass nur ein WASM-Decode passiert (DevTools-Heap-Snapshot).
- Cold-Boot auf 321-MB-DB messen, vergleichen mit Welle-1-Baseline.

### Welle 3

```
npm run build && npm test
```
Plus Manual:
- Sidebar oeffnet sofort mit "preparing services"-Indikator falls KnowledgeDB noch nicht ready.
- Settings-Tab oeffnen klappt vor `servicesReady`.
- Send-Klick wartet auf `semanticReady` falls Vector-Tool aktiv ist.

**Ziel-Check:** TTI <500 ms (warm), <1 s (cold).

### Welle 4

Tests aus EPIC-24 plus EPIC-26 gruen. Cache-Hit-Rate via `logInputBreakdown` ueber 10 Turns: cacheRead steigt monoton, cacheCreate sinkt nach Condense-Trigger.

### Welle 5

`/consistency-check` fuer Tool-Catalog. Editor-Latency-Test auf 1000-Note-Vault. Lange-Session-Heap-Snapshot vor/nach 50-Turn-Konversation.

### Welle 6

Worker-Bridge-Tests, KnowledgeDB-Operations zeitgleich mit UI-Interaktion (Frame-Time-Chart darf nicht ueber 16 ms gehen).

### CI-Regression (MEAS-05)

Pro PR:
- `main.js` Groesse darf Baseline +5 % nicht ueberschreiten.
- Cold-Boot-Bench (skripted) darf Baseline +10 % nicht ueberschreiten.

---

## 13. Entscheidungspunkte

Alle sieben Punkte sind am **2026-06-30** entschieden. Die getroffene Wahl steht jeweils unter dem Punkt.

### Vor Welle 1-Start

**1. CI-Provider fuer MEAS-05.** GitHub Actions ist Default, aber das Plugin hat ein Public-Repo-Sync via dev->main->public. Benchmark gegen public-Repo oder gegen privaten dev-Branch?

**Entscheidung:** GitHub Actions Workflow im privaten Repo `pssah4/vault-operator-dev`. Trigger auf push und PR gegen `dev`. Begruendung: voller Zugriff auf `_devprocess/`-Baselines, schnelles Feedback waehrend Wellen 1-6, keine Public-Repo-Diff-Probleme.

### Vor Welle 2-Start

**2. First-Run-UX fuer sql.js-Asset (FIX-PERF-12).** "Preparing index"-Modal blockiert beim ersten Boot fuer ~5 s Asset-Download. Alternative: Feature-Flag bis Asset da.

**Entscheidung:** Modal "Preparing index" mit Progress-Bar (Pattern existiert via FirstRunWizardModal). KnowledgeDB-abhaengige Features sind solange disabled. Einmalige Boot-Verzoegerung wird akzeptiert.

**3. integrity_check-Trigger (FIX-PERF-37).** Marker-File `last-shutdown-clean` muss bei jedem Cleanup geschrieben werden. Wo?

**Entscheidung:** Separates File unter `.vault-operator/data/runtime-state.json`. Robust gegen `data.json`-Korruption, eigenes Lifecycle, kann auch andere runtime-state-Marker aufnehmen (z.B. last-migration-version). Default fuer unset/fehlend = "crashed" -> full integrity_check.

### Vor Welle 3-Start

**4. shellReady-API Public oder Internal?**

**Entscheidung:** Gestuft. Internal in 3.x (alle Aufrufer im eigenen Code, Lern-Phase). Public-API ab 4.0, gemeinsam mit dem SQL-Worker-Release (Welle 6). Self-Authored-Skills muessen 3.x noch eigene Sync-Heuristiken nutzen.

### Vor Welle 5-Start

**5. Background-Job-Koordinator-Migration (FIX-PERF-39).** Big-Bang oder pro Job?

**Entscheidung:** Pro Job, acht kleine PRs. Reihenfolge: SnapshotJob, ConsoleRingBuffer-Cleanup (risikoarm), Aging-Sweep, InboxTriage, ActiveMcpSessions-Evict, McpRateLimiter-Cleanup, Stufe3PeriodicJob, FrontmatterBackfill (risikoreich). Koordinator und `scheduleRecurring` laufen parallel waehrend ~2-3 Wochen Migration.

**6. Welle 5 Release-Tier.**

**Entscheidung:** 3.2.x Silent-Rollout (gegen Plan-Empfehlung). Welle 5 wird als regulaere Minor-Reihe verteilt, kein 4.0-Bump. Konsequenz: TOOLS-Single-Source (FIX-PERF-26) bleibt internal, externe Konsumenten bestehender Skill-APIs werden vor Release manuell verifiziert.

### Vor Welle 6-Start

**7. Worker-Pattern Wahl.**

**Entscheidung:** Eigener `postMessage`-Wrapper, ca 150-250 Zeilen mit RPC-ID-Tracking, AbortController-Propagation und Error-Serialisierung. Begruendung: keine Comlink-Dependency (~150 KB Bundle, wuerde Welle-2-Gewinne zurueckholen), API-Surface ueberschaubar (3 DBs mit ca 30 Methoden zusammen), 10-15 Edge-Case-Tests fuer ID-collision/timeout/abort/error genuegen.

### Folgerung

Welle 0 ist mit Entscheidung 1 startklar. Wellen 2, 3, 5, 6 koennen direkt im Anschluss an ihre jeweilige Vorbedingung gestartet werden.

---

## 14. Verworfene Items aus dem zweiten Bericht

Keine. Der zweite Bericht ist konkret, mit Code-Refs und Vault-Belegen. Alle 10 neuen Items wurden uebernommen.

Falls bei Welle 1-Implementierung ein Item sich als falsch erweist, hier dokumentieren.

---

## 15. Referenzen

- [PERF-AUDIT-2026-06-30.md](PERF-AUDIT-2026-06-30.md): Detail-Findings, 82 verifizierte Items, file:line-Belege, VORHER/NACHHER-Beispiele.
- [feedback_globalfs_boot_race.md](../../.claude/projects/-Users-sebastianhanke-projects-obsidian-agent/memory/feedback_globalfs_boot_race.md): GlobalFS-Konstruktor braucht layoutHint, sonst Settings-Loss.
- [project_bug_history.md](../../.claude/projects/-Users-sebastianhanke-projects-obsidian-agent/memory/project_bug_history.md): KnowledgeDB-Corruption-Lehre, relevant fuer FIX-PERF-37 Recovery-Pfad.
- [review-bot-compliance.md](../../.claude/projects/-Users-sebastianhanke-projects-obsidian-agent/memory/review-bot-compliance.md): Obsidian-Bot-Regeln, gelten fuer alle UI-Aenderungen in Welle 1, 3, 5.
