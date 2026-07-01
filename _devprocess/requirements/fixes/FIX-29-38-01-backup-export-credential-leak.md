---
id: FIX-29-38-01
epic: EPIC-29
feature: null
adr-refs: []
plan-refs: []
depends-on: []
audit-refs: [AUDIT-038]
severity: High
created: 2026-06-26
---

# FIX-29-38-01: Backup-Export leakte gatewayHeaderValue, oauthToken und chatgptOAuth-Felder

## Symptom

Manueller Backup-Export schrieb fuenf Credential-Felder unverschluesselt in das Backup-Archiv: `gatewayHeaderValue`, `oauthToken`, `chatgptOAuthAccessToken`, `chatgptOAuthRefreshToken`, `chatgptOAuthExpiresAt`.

## Root Cause

`BackupTab.stripSensitiveFields()` hatte eine eigene, kuerzere Liste als `BackupSecretFilter.KNOWN_SECRET_KEYS`. AutoBackupRunner und manueller Export liefen ueber unterschiedliche Filter, Drift war vorprogrammiert.

## Fix

- `BackupSecretFilter.KNOWN_SECRET_KEYS` ([src/core/backup/BackupSecretFilter.ts](../../../src/core/backup/BackupSecretFilter.ts)) um die fuenf fehlenden Felder erweitert.
- Drift-Pin gegen `providerCredentialCrypto.__TEST_PROVIDER_CRED_KEYS`: Test schlaegt fehl, wenn beide Listen auseinanderlaufen.
- `BackupTab.stripSensitiveFields()` entfernt; manueller Export laeuft jetzt durch `filterSecretsFromDataJson` (gleiche Source-of-Truth wie AutoBackupRunner).
- Zwei neue Tests in `BackupSecretFilter.test.ts`.

## Verifikation

- Manueller Export-Round-Trip: alle bekannten Credential-Felder sind im Backup ge-REDACTED.
- Drift-Test grun.
