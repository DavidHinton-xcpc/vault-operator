---
id: IMP-40-04-01
epic: EPIC-40
feature: null
adr-refs: []
plan-refs: [_devprocess/analysis/PERF-PLAN-2026-06-30-konsolidiert.md]
depends-on: [IMP-40-00-01]
audit-refs: []
created: 2026-06-30
---

# IMP-40-04-01: Welle 4 Loop-Refactor und Cache-Strategie

## Status

**9 von 10 Items umgesetzt.** Alle Build-green.

## Umgesetzt

- **FIX-PERF-16**: ToolRegistry cached `getDefinition()` plus byName-Map; Invalidation auf register/unregister.
- **FIX-PERF-17**: `expandToolGroups` memoisiert (pure Funktion, gebundene Input-Domain).
- **FIX-PERF-18**: `sanitizeHistoryForApi` Single-Pass mit `isClean`-Bail.
- **FIX-PERF-19**: `estimateMessageTokens(msg)` Helper. Hot-Path-Caller ohne Array-of-One-Allokation.
- **FIX-PERF-20**: Cache-aware Condensing-Defer hinter `advancedApi.cacheAwareCondensing` Feature-Flag (default off in 3.x).
- **FIX-PERF-21**: Anthropic `cache_control` Marker auf `attempt_completion` gepinnt.
- **FIX-PERF-22**: Todo-Anchor lebt auf `safeHistory`, nicht mehr auf live `history`. Mid-stream throw kann den Transcript nicht mehr verschmutzen.
- **FIX-PERF-23**: pathIndex Map plus LRU-Cap plus `stableStringify`-Helper. O(1) write-invalidation statt Substring-Scan; recursive-stable Cache-Keys.
- **FIX-PERF-24**: Power-Steering-Reminder dedupliziert. Zwei identische Reminder hintereinander werden nicht mehr beide gepusht.

## Deferred

- **FIX-PERF-25**: Bereits via FIX-PERF-32 in Welle 1 erledigt (Skill-Discovery-Cache). Externe Vault-Event-Invalidation bleibt Followup.

## Verifikation

- 8/8 sanitizeHistoryForApi Tests.
- Build clean nach jedem Item.
