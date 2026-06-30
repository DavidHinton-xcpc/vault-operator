---
id: AUDIT-040
project: vault-operator
date: 2026-06-30
scope: full-codebase audit on branch feature/audit-2026-06-30 (derived from feature/perf-implementation)
version: 3.1.1 + EPIC-40 perf changes
auditor: vault-operator security-audit skill (parallel finders + adversarial verify)
trigger: pre-release audit before EPIC-40 merge
verdict: Low (post-fix; initial High resolved on this branch)
summary: One High Zip-Slip in backup import (BackupTab.doImport) found, fixed in FIX-29-40-01 on the same branch via shared validateVaultRelativePath helper; SCA baseline unchanged from AUDIT-038-003. Re-audit confirms no surviving P1/P2 findings.
---

# Security Audit Report

| Field | Value |
|-------|-------|
| Project | vault-operator |
| Date | 2026-06-30 |
| Scan Scope | Full codebase on branch feature/audit-2026-06-30. SAST CWE, OWASP Top 10 (A01-A10), OWASP LLM Top 10 (LLM01-LLM10), SCA delta vs AUDIT-038-003, Zero Trust, code quality. |
| Risk Rating | Low (post-fix; initial High resolved on this branch) |

---

## Executive Summary

| Analysis Domain | Critical | High | Medium | Low | Info |
|-----------------|----------|------|--------|-----|------|
| Code findings (SAST, OWASP, Zero Trust, Quality) | 0 | 1 | 0 | 0 | 0 |
| OWASP LLM Top 10 | 0 | 0 | 0 | 0 | 0 |
| SCA (Dependencies) | 4 | 3 | 0 | 313 | 0 (all accepted per AUDIT-038-003) |
| License Compliance | 0 | 0 | 0 | 0 | 0 |

---

## Risk Verdict

Initial verdict was High due to a single arbitrary-write primitive in the backup import path (BackupTab.doImport). FIX-29-40-01 landed on the same branch and resolved H-1 via a shared `validateVaultRelativePath` helper (`src/core/utils/safeVaultPath.ts`, 18 unit tests). Re-audit delta confirms no surviving P1/P2 findings. SCA baseline unchanged. Release recommendation: green for EPIC-40 merge to dev.

---

## Findings

### H-1: Backup import writes attacker-controlled paths via vault.adapter without traversal validation (Zip-Slip)

- **Severity:** High
- **CWE:** CWE-22
- **OWASP:** A01
- **Location:** `src/ui/settings/BackupTab.ts:758-773`
- **Risk:** A malicious or tampered backup ZIP can cause Vault Operator to write arbitrary files outside the category root (and potentially outside the vault) because `fileEntry.path` is taken verbatim from the manifest and concatenated with `catDef.dir` before being passed to `app.vault.adapter.writeBinary(fullPath, ...)` and `app.vault.adapter.mkdir(dirPath)` with no `normalizePath`, no `..` rejection, no absolute-prefix rejection, no NUL guard, and no root-confinement check; the contrast with `SkillPackageImporter.isDangerousPath` (src/core/skills/SkillPackageImporter.ts:188-199) shows the project already has the hardening pattern that is missing here.
- **Remediation:** In `doImport` before each `mkdir`/`writeBinary`, reuse the `isDangerousPath` checks from `SkillPackageImporter` (reject empty, NUL, leading `/`, `X:\` / `X:/` drive-letter, `\\` UNC, and any `..` segment), then normalize `fullPath` and assert it starts with the expected `catDef.dir` prefix. For `extraFiles` entries, accept only paths that match the whitelist declared by `getCategories()` exactly. Abort the whole import on first violation and surface a `settings.backup.invalidFile` notice so a tampered backup cannot partially apply. Extract a shared `validateVaultRelativePath` utility from `isDangerousPath` to keep both call sites in sync.
- **Status:** Resolved (FIX-29-40-01, this branch). Shared `validateVaultRelativePath` helper extracted to `src/core/utils/safeVaultPath.ts`; `BackupTab.doImport` now validates every manifest-supplied path against `catDef.dir` (or whitelist for extraFiles) before any `mkdir`/`writeBinary`; `SkillPackageImporter.isDangerousPath` delegates to the same helper so both call sites cannot drift. 18 new unit tests cover empty, NUL, posix-absolute, Windows-drive, UNC, parent-segment, prefix-prefix attack and the two canonical AUDIT-040 exploit shapes. 154/154 tests green.

```ts
for (const fileEntry of catData.files) {
    const data = await readEntry(fileEntry.path);
    if (!data) continue;
    const fullPath = extraFileSet.has(fileEntry.path)
        ? fileEntry.path
        : (catDef.dir ? `${catDef.dir}/${fileEntry.path}` : fileEntry.path);
    if (catDef.root === 'global') {
        await this.globalFs.writeBinary(fullPath, data);
    } else {
        const dirPath = fullPath.includes('/') ? fullPath.slice(0, fullPath.lastIndexOf('/')) : '';
        if (dirPath && !(await this.app.vault.adapter.exists(dirPath))) {
            await this.app.vault.adapter.mkdir(dirPath);
        }
        await this.app.vault.adapter.writeBinary(fullPath, data.buffer);
    }
}
```

---

## SCA Disposition

AUDIT-038-003 documentation still holds. 4 critical + 3 high + 313 low advisories remain in the supply chain, all upstream-fix-blocked at audit date:

- `pptxgenjs -> image-size` (no upstream fix in supported pptxgenjs line).
- `@modelcontextprotocol/sdk -> ajv -> fast-uri / fast-deep-equal / fast-json-stable-stringify` (transitive, SDK pins ajv).
- `express -> mcp + express-rate-limit` (waiting on SDK to publish express 5 path).

No new advisories since AUDIT-038-003. No upstream fix has landed that we can adopt without a major-version bump in a transitive consumer. Quarterly monitoring continues per AUDIT-038-003 acceptance.

---

## Audit Summary Block (initial)

```
=== Security Audit Result ===

Overall risk: High

P1 (Must Fix, Critical + High): 1 finding
- H-1: Backup import Zip-Slip in BackupTab.doImport (src/ui/settings/BackupTab.ts:758-773), effort S

P2 (Should Fix, Medium): 0 findings

P3 (Consider, Low + Info): 0 findings
```

## Re-Audit Delta

```
=== Re-Audit Delta ===

Before: 1 P1, 0 P2, 0 P3
After:  0 P1, 0 P2, 0 P3
Resolved: H-1 (FIX-29-40-01)
New: none
```

Post-fix verdict: Low. Release recommendation: green. The shared `validateVaultRelativePath` helper is now consumed by both `BackupTab.doImport` and `SkillPackageImporter.isDangerousPath`, closing the drift surface the finder relied on for its exploit chain.

Positive findings (post-fix):
1. AUDIT-038/039 carryovers (BackupSecretFilter SoT plus drift-pin, anthropic baseUrl validateProviderUrl, SandboxBridge per-hop redirect re-check, IframeSandbox shared source-check helper, QueryBase parser view-boundary) are all intact and consumed by the new code.
2. EPIC-40 perf changes introduced no new attack surface that the 10 specialised finders could substantiate above confidence 8.
3. SafeStorage / providerCredentialCrypto / BackupSecretFilter drift-pin held across the structuredClone refactor in `GlobalSettingsService.encryptGlobal`.

---

## Rejected Candidates (Internal)

- skill-bundle-hash-downgrade: BuiltinSkillMaterializer marker stores a djb2 hash of the in-memory `BUNDLED_SKILLS` constant, not of materialized bytes on disk. The hash-skip cannot pin a backdoored builtin because the source of truth is the bundled constant itself. No exploit path.
- anthropic-gateway-key-doubleheader: Gateway mode forwards the gateway subscription key as `x-api-key` alongside the gateway header. Same secret, same destination, same TLS connection. Any leakage via APIM logging is gateway operator configuration, not a plugin defect. Hardening hygiene only.
- sca-audit-038-003-still-holds: Delta-confirmation of an already-accepted SCA disposition, not a new finding. No new CVE since AUDIT-038-003. Captured in SCA Disposition section instead.