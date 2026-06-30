---
id: FIX-29-40-01
epic: EPIC-29
feature: null
adr-refs: []
plan-refs: []
depends-on: []
audit-refs: [AUDIT-040]
severity: High
created: 2026-06-30
---

# FIX-29-40-01: Backup-Import Zip-Slip in BackupTab.doImport

## Symptom

AUDIT-040 H-1 (CWE-22 / OWASP A01). Ein praeparierter Backup-ZIP konnte ueber `fileEntry.path` (verbatim aus dem Manifest) `vault.adapter.writeBinary(fullPath, data)` mit beliebigem `fullPath` auf der Festplatte aufrufen. Schutzpattern `isDangerousPath` existierte in [SkillPackageImporter.ts](../../../src/core/skills/SkillPackageImporter.ts) bereits, war im Backup-Pfad aber nicht wiederverwendet.

Exploit-Schritte: User akzeptiert einen Backup-Import; das Manifest enthaelt z.B. `../../../etc/passwd` als `fileEntry.path` oder eine Windows-Drive-Letter / UNC / Null-Byte-Variante. `mkdir` plus `writeBinary` werden mit dem nicht-validierten Pfad aufgerufen.

## Root Cause

[BackupTab.doImport](../../../src/ui/settings/BackupTab.ts) baute `fullPath` aus `catDef.dir + '/' + fileEntry.path` (oder verbatim fuer `extraFiles`) ohne `normalizePath`, ohne `..`-Reject, ohne Absolut-Prefix-Reject, ohne NUL-Guard, ohne Root-Confinement.

## Fix

- Neuer Helper [src/core/utils/safeVaultPath.ts](../../../src/core/utils/safeVaultPath.ts) mit `isDangerousVaultPath(p)` und `validateVaultRelativePath(p, { expectedPrefix })`. Konsolidiert die existierende `isDangerousPath`-Logik plus eine neue optionale Prefix-Confinement-Pruefung (verhindert auch den Prefix-Prefix-Angriff `BackupCat-evil` vs `BackupCat`).
- [BackupTab.doImport](../../../src/ui/settings/BackupTab.ts) validiert jeden Pfad vor `mkdir`/`writeBinary`:
  - Dir-walked Eintraege: `validateVaultRelativePath(fullPath, { expectedPrefix: catDef.dir ?? '' })`.
  - Verbatim `extraFiles`-Eintraege: Whitelist-Match plus `validateVaultRelativePath(fullPath)` Basis-Check.
  - Bei Reject: throw, der ganze Import bricht ab und der User sieht `settings.backup.importFailed` Notice.
- [SkillPackageImporter.isDangerousPath](../../../src/core/skills/SkillPackageImporter.ts) delegiert jetzt an `isDangerousVaultPath`. Beide Call-Sites koennen nicht mehr driften.

## Verifikation

- 18 neue Unit-Tests in `__tests__/safeVaultPath.test.ts`: leer, NUL, Posix-absolut, Windows-Drive, UNC, parent-segment, Backslash-parent-segment, vault-relativer Happy-Path, Prefix-Match, Prefix-Equal, Prefix-Prefix-Angriff (`BackupCat-evil` muss raus), Traversal-trotz-Prefix-Match, leerer Prefix als "no confinement", trailing-slash-Normalisierung, plus die zwei kanonischen AUDIT-040-Exploit-Shapes.
- 154/154 Vault-Operator-Tests grun.
- Build clean (main.js 5,0 MB unveraendert).
