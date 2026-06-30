# Performance Baseline 2026-06-30

> Welle 0 / MEAS-04 Baseline-Dokument.
> Vorgaenger: [PERF-PLAN-konsolidiert](PERF-PLAN-2026-06-30-konsolidiert.md), [PERF-AUDIT](PERF-AUDIT-2026-06-30.md).
> Status: Mess-Infrastruktur ist live, Heute-Werte werden mit dem ersten Lauf auf dem Benchmark-Vault eingetragen.

Dieses Dokument fixiert die Performance-Baseline gegen die jede Welle ihre Wirkung beweisen muss. Ohne diese Tabelle sind Welle 1 bis 6 nur Bauchgefuehl.

---

## 1. Reality-Check des produktiv-Vaults

| Groesse | Wert | Quelle |
|---|---|---|
| `knowledge.db` Groesse | 321 MB | zweiter Audit-Bericht |
| Markdown-Dateien im Vault | 3.653 | zweiter Audit-Bericht |
| Conversations im History-Panel | 368 | zweiter Audit-Bericht |
| Skill-Verzeichnisse | 79 | zweiter Audit-Bericht |
| Skill-Dateien (inkl. Versionen) | 2.584 | zweiter Audit-Bericht |
| sql.js-Instanzen | 3 (knowledge, vector, graph) | Code-Inspektion |
| `main.js` Bundle | 5,1 MB | `npm run build` |
| `console.debug`-Aufrufstellen | 365 | `grep -c "console.debug" src/**/*.ts` |

Die Benchmark-Vault-Fixture aus [benchmark-vault.mjs](../../scripts/benchmark-vault.mjs) bildet die ersten beiden Achsen mit 5.000 Notes und 1.000 Conversations ab. Die 300-MB-DB wird durch einen vollen Index-Rebuild des Plugins erzeugt.

---

## 2. Mess-Infrastruktur (Welle 0)

| MEAS | Was | Wo |
|---|---|---|
| MEAS-01 | PerformanceMarks-Service mit Spans und Points | [PerformanceMarks.ts](../../src/core/observability/PerformanceMarks.ts) |
| MEAS-01 | `plugin.boot` Span | [main.ts onload](../../src/main.ts) |
| MEAS-01 | `sidebar.onOpen` Span | [AgentSidebarView onOpen](../../src/ui/AgentSidebarView.ts) |
| MEAS-01 | `agent.run:<taskId>` Span | [AgentTask run](../../src/core/AgentTask.ts) |
| MEAS-02 | `send.click` Point | [AgentSidebarView handleSendMessage](../../src/ui/AgentSidebarView.ts) |
| MEAS-02 | `send.firstTurn.host` Span | gleicher Pfad |
| MEAS-02 | `send.firstTurn.provider` Span | [AgentTask main loop](../../src/core/AgentTask.ts) |
| MEAS-02 | `send.firstToken` Point | gleicher Pfad |
| MEAS-03 | Benchmark-Vault-Generator | [scripts/benchmark-vault.mjs](../../scripts/benchmark-vault.mjs) |
| MEAS-05 | CI-Workflow auf `vault-operator-dev` | `.github/workflows/perf-budget.yml` (folgt) |

### Mess-Anleitung

```js
// Im Plugin-Code oder Dev-Console:
import { getPerformanceMarks } from 'src/core/observability/PerformanceMarks';
const report = getPerformanceMarks().toJSON();
console.log(report.measures);  // alle Spans: { name, duration, startTime }
console.log(report.points);    // alle One-Shot-Marks: { name, timestamp }
```

`{ log: true }`-Spans / -Points emitten zusaetzlich eine `console.debug`-Zeile mit `[perf]`-Praefix. Damit landen die Werte im `ConsoleRingBuffer` und koennen via `recall_logs`-Tool oder Dev-Console abgefragt werden.

### Bekannte Einschraenkung

`agent.run`-Spans schliessen nicht auf jedem early-return-Pfad in `AgentTask.run()`. Der naechste `start('agent.run:<taskId>')` ueberschreibt das stale Active-Span-Entry; die nicht beendete Run wird im Report fehlen. Wirkt nicht auf andere Metriken. Wird mit Welle 4 (`try/finally`-Wrapper) sauber geschlossen.

---

## 3. Ziele und Baseline

Die Spalte "Heute" wird mit dem ersten Messlauf auf dem Benchmark-Vault gefuellt (siehe Abschnitt 4 unten). Bis dahin stehen dort die im konsolidierten Plan geschaetzten Werte aus dem zweiten Audit-Bericht.

| Metrik | Heute (Schaetzung) | Ziel nach Welle 1 | Ziel nach Welle 3 | Ziel nach Welle 6 |
|---|---|---|---|---|
| Sidebar warm (TTI, `sidebar.onOpen`) | 3-6 s | <2 s | <500 ms | <500 ms |
| Cold-Boot (`plugin.boot`) | 3-6 s | -300 bis -800 ms | <1 s | <1 s |
| Send-Klick bis erstes Token (TTFT, host-Anteil `send.firstTurn.host`) | ungemessen | <500 ms | <300 ms | <150 ms |
| Send-Klick bis erstes Token (Provider-Anteil `send.firstTurn.provider`) | ungemessen | unveraendert | unveraendert | unveraendert |
| Settings-Toggle-Schreibungen pro Slider-Drag (1 s) | ~100 | 1-4 | 1-4 | 1-4 |
| Bundle `main.js` | 5,1 MB | unveraendert | unveraendert | 3,5-4,1 MB nach Welle 2; <3 MB nach Welle 6 |
| Idle-Wakeups (`powermetrics -i 60000`) | ~120/min | <20/min | <20/min | <10/min |
| Enrichment-Wallclock auf 10k Chunks | ~3-6 h | unveraendert | unveraendert | <1 h nach Welle 5 (FIX-PERF-30) |
| Keyword-Search-Latenz warm | hunderte ms | <100 ms | <50 ms | <10 ms nach Welle 5 |
| Editor-Latenz Keystroke (1000-Note-Vault) | ~100-300 ms | unveraendert | unveraendert | <50 ms nach Welle 5 (FIX-PERF-29) |
| Lange-Session-Heap (50 Turns) | wachsend, mehrere MB pro Turn | unveraendert | unveraendert | 60-80% Reduktion nach Welle 5 (leak-01) |

---

## 4. Erst-Messlauf (geplant)

```bash
# 1. Benchmark-Fixture erzeugen
node scripts/benchmark-vault.mjs ~/Obsidian/PerfBench --seed=1337

# 2. Obsidian: neuen Vault auf ~/Obsidian/PerfBench oeffnen, Vault Operator installieren
# 3. Settings -> Knowledge -> Rebuild Index (wartet bis knowledge.db ~300 MB)
# 4. Sidebar schliessen und neu oeffnen (warm). Dev-Console:
#      const r = window.app.plugins.plugins['vault-operator']
#        .ringBuffer.query({ pattern: '\\[perf\\]' });
#      r.map(e => e.message).forEach(console.log);
# 5. Send-Klick auf ein Testprompt. Erneute Dev-Console-Abfrage.
# 6. Werte in Abschnitt 3 "Heute" einsetzen, dieses Dokument committen.
```

Die Werte aus Schritt 6 sind die einzige Wahrheit fuer Welle-Regressionen. Sobald MEAS-05 live ist, ueberprueft CI sie automatisch auf jedem PR gegen `dev`.

---

## 5. Versionierung

Dieses Dokument hat Datum-im-Namen, weil Baselines mit dem Refactor altern. Wenn Welle 1 abgeschlossen ist, kommt `PERF-BASELINE-2026-07-XX.md` mit den neuen "Heute"-Werten. Vorgaenger wird verlinkt, nicht ueberschrieben.

---

## 6. Referenzen

- [PERF-PLAN-2026-06-30-konsolidiert.md](PERF-PLAN-2026-06-30-konsolidiert.md): Wellenplan und Entscheidungen.
- [PERF-AUDIT-2026-06-30.md](PERF-AUDIT-2026-06-30.md): Detail-Findings.
- [PerformanceMarks.ts](../../src/core/observability/PerformanceMarks.ts): Mess-Service.
- [benchmark-vault.mjs](../../scripts/benchmark-vault.mjs): Fixture-Generator.
