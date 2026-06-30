---
id: FIX-29-38-05
epic: EPIC-05
feature: null
adr-refs: []
plan-refs: []
depends-on: []
audit-refs: [AUDIT-038]
severity: Medium
created: 2026-06-26
---

# FIX-29-38-05: IframeSandboxExecutor init-handler akzeptierte spoofed sandbox-ready

## Symptom

Der `init`-Handler in `IframeSandboxExecutor` pruefte die Message-Origin nicht so streng wie der spaetere `handleMessage`. Eine spoofed `sandbox-ready` Message von einem anderen Iframe konnte die Init-Phase abschliessen, bevor der echte Sandbox-Frame geladen war.

## Root Cause

Beide Handler hatten eigene Source-Check-Logik, die voneinander divergierte. Die `init`-Variante war strikt-genug fuer den Happy-Path, aber nicht fuer adversariale Frames.

## Fix

- Source-Check als Pure-Helper `isFromOwnSandboxFrame()` in [src/core/sandbox/iframeSandboxSourceCheck.ts](../../../src/core/sandbox/iframeSandboxSourceCheck.ts) extrahiert.
- Beide Handler (`init` plus `handleMessage` in [src/core/sandbox/IframeSandboxExecutor.ts](../../../src/core/sandbox/IframeSandboxExecutor.ts)) konsumieren denselben Helper. Drift ist nicht mehr moeglich.
- 5 neue Tests in [src/core/sandbox/__tests__/iframeSandboxSourceCheck.test.ts](../../../src/core/sandbox/__tests__/iframeSandboxSourceCheck.test.ts).

## Verifikation

- Tests grun.
- Manueller Smoke: spoofed `sandbox-ready` aus anderem Iframe wird ignoriert; echte Sandbox initialisiert weiterhin.
