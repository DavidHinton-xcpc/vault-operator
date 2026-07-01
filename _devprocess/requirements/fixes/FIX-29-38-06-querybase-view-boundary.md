---
id: FIX-29-38-06
epic: null
feature: null
adr-refs: []
plan-refs: []
depends-on: []
audit-refs: [AUDIT-038]
severity: Medium
created: 2026-06-26
---

# FIX-29-38-06: QueryBaseTool extractFilters tautologische View-Grenze

## Symptom

`QueryBaseTool.extractFilters` erkannte View-Header nur fuer `table`-Views. In `.base`-Dateien mit anderen View-Types (cards, list, gallery, calendar, ...) lief der Filter-Extractor ueber die View-Grenze hinaus und mischte Filter-Regeln von Folge-Views in das aktuelle View-Result.

## Root Cause

Der View-Header-Match war hardcoded auf `view: table`. Andere View-Types matchten nicht und wurden als Filter-Body interpretiert. Tautologische Boundary: jeder View-Block sah aus wie eine direkte Fortsetzung des vorigen.

## Fix

- Parser nach Pure-Helper [src/core/tools/vault/baseQueryParser.ts](../../../src/core/tools/vault/baseQueryParser.ts) extrahiert.
- View-Header-Erkennung deckt alle Types ab: `table`, `cards`, `list`, `gallery`, `calendar` und beliebige andere Werte.
- `extractOrder` analog mitgezogen (gleiches Pattern, gleiche Boundary).
- 7 neue Tests in [src/core/tools/vault/__tests__/baseQueryParser.test.ts](../../../src/core/tools/vault/__tests__/baseQueryParser.test.ts) decken Multi-View-Boundary-Faelle ab.

## Verifikation

- Tests grun.
- Smoke-Test mit `.base`-Datei mit drei aufeinanderfolgenden Views (table -> cards -> list): jeder bekommt exakt seine Filter.
