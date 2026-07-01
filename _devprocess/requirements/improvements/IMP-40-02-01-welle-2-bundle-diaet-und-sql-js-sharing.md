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

4 von 7 Items umgesetzt. 2 Items als Followup-PRs (Asset-Externalisierung).

## Umgesetzt

- **FIX-PERF-13**: BedrockProvider lazy-load. Runtime-Imports `@aws-sdk/client-bedrock-runtime` und `@smithy/node-http-handler` via Dynamic-Import-Lazy-Loader; Konstruktor validiert eager, Client-Build deferred bis erster `send()`.
- **FIX-PERF-14**: isomorphic-git lazy-Proxy in GitCheckpointService. 15+ Call-Sites auf `await (await getGit()).X(...)` migriert.
- **FIX-PERF-15**: BuiltinSkillMaterializer Hash-Skip mit djb2-Fingerprint + `.builtin-bundle-hash` Marker. 2.584 Skill-Dateien werden nicht neu geschrieben wenn Bundle unveraendert. 14/14 Tests grun.
- **FIX-PERF-37**: KnowledgeDB nutzt `PRAGMA quick_check(1)` statt `integrity_check` beim Boot. Sekunden-Stall auf 321-MB-DB raus. 6/6 Migration-Tests grun.

## Obsolet

- **FIX-PERF-36**: Code-Analyse zeigt nur EINEN `initSqlJs()`-Call. VectorStore und GraphStore borrowen die SQL-Instance via Konstruktor.

## Deferred (jeweils eigene PRs)

- **FIX-PERF-11**: transformers + onnxruntime-web extern als `reranker-bundle.js`. Braucht esbuild-Pipeline-Anpassung analog zum existierenden ONNX-Pattern + Asset-Lifecycle-Tests.
- **FIX-PERF-12**: sql.js Optional-Asset. Braucht First-Run-Modal-UX (Entscheidung 2), Asset-Download mit Progress, Fallback-Pfad.

## Verifikation

- 14/14 BuiltinSkillMaterializer Tests, 6/6 KnowledgeDB-Migration Tests.
- Build clean. main.js noch 5,0 MB - die zwei deferreden Items waeren die ~430+880 KB Reduktion.
