---
id: FIX-29-38-03
epic: null
feature: null
adr-refs: []
plan-refs: []
depends-on: []
audit-refs: [AUDIT-038]
severity: High
created: 2026-06-26
---

# FIX-29-38-03: npm-audit Supply-Chain Sweep

## Symptom

`npm audit` meldete 152 Advisories, davon 6 critical und 4 high.

## Root Cause

Drei transitive Dependencies hatten verfuegbare Patches, wurden aber durch nicht-gepinnte Versionen alter Consumer beibehalten:
- `image-size` (CVE-2023-...): genutzt durch pptxgenjs im Office-Pfad.
- `minimatch` (ReDoS): mehrere Consumer.
- `glob` (Path-Traversal-faehig): build-tools.

## Fix

- `package.json` overrides erweitert: `image-size>=2.0.2`, `minimatch>=10.0.3`, `glob>=10.4.5`.
- `package-lock.json` regeneriert.

## Verifikation

- `npm audit` Counts: 152 -> 144 (6 crit -> 2, 4 high -> 3, 142 low -> 139).
- Verbleibende Advisories sind dokumentiert und akzeptiert:
  - `image-size` CVE-2025-71329/71330: 2.0.2 ist latest, einziger Consumer pptxgenjs im Built-in-Office-Pfad.
  - `express` 5.2.1 CVE-2024-10491 / sonatype-2021-0078: via `@modelcontextprotocol/sdk@1.29.0` (latest), nur lokaler Transport.
  - `pptxgenjs` "https"-Architecture-Quality: kein konkreter CVE.

## Folge-Aktion

Quartalsmonitoring auf neuere upstream-Versionen.
