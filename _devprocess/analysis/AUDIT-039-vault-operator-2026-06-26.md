---
id: AUDIT-039
project: vault-operator
date: 2026-06-26
scope: delta-on-branch fix/audit-038-all-waves
version: 3.1.1 + AUDIT-038 fixes
auditor: vault-operator security-audit skill (parallel reviewers + adversarial verify)
trigger: per-item audit on fix branch before merge
verdict: GREEN (post-fix-loop)
summary: 1 High resolved (regression introduced by AUDIT-038 fix), 5 Medium / 3 Low deferred to backlog
---

# Security Audit Report

| Field | Value |
|-------|-------|
| Project | vault-operator |
| Date | 2026-06-26 |
| Scan Scope | Delta on branch `fix/audit-038-all-waves`. SAST + OWASP Top 10 + OWASP LLM Top 10 + SCA delta + Zero Trust on the 9 source files touched by AUDIT-038 fixes. |
| Risk Rating | initial: HIGH (1 regression) -> RESOLVED post-fix-loop -> Medium deferred only |

---

## Executive Summary

| Analysis Domain | Critical | High | Medium | Low | Info |
|-----------------|----------|------|--------|-----|------|
| Code findings (SAST, OWASP, Zero Trust, Quality) | 0 | 1 | 5 | 3 | 0 |
| SCA (Dependencies) | 0 | 0 | 0 | 0 | 0 (delta -- see AUDIT-038 for accepted findings) |
| License Compliance | 0 | 0 | 0 | 0 | 0 |
| Total | 0 | 1 | 5 | 3 | 0 |

Der Branch fix/audit-038-all-waves loest alle sechs AUDIT-038-Issues korrekt. Die Verifikation per parallelem Review hat eine echte Regression aufgedeckt (H-1 unten), die im Fix-Loop sofort behoben wurde. Die verbleibenden Medium- und Low-Findings sind groesstenteils pre-existing Schwaechen, die durch die Refaktorierung sichtbar wurden, kein Backslide. Release-Empfehlung: GREEN nach H-1-Fix.

---

## Findings (nach Prioritaet)

Inline-Format: `**{ID}** - {Severity} / {CWE-ID} / {path:line} - Risk: {1 Satz} - Remediation: {1 Satz} - Status / Effort`

### P1: Must Fix (Critical + High)

- **H-1** - High / CWE-200 (Cleartext Storage) / `src/ui/settings/BackupTab.ts:732` - Risk: `sanitizeSettings()` schrieb importierte `<<REDACTED>>`-Sentinels unveraendert in `plugin.settings`, woraufhin `saveSettings()` den Literal-String encrypted und die echten Credentials des Users dauerhaft korrumpiert. Regression eingefuehrt durch FIX-038-001 (Sentinel statt leerer String). - Remediation: neuer Helper `stripRedactedFromImport()` rekursiv vor `sanitizeSettings()`-Merge angewendet; gefiltere Felder fallen auf DEFAULT_SETTINGS-Default zurueck, User muss neu authen statt unbenutzbarer Cred-String. - **Resolved** / S

### P2: Should Fix (Medium)

- **M-1** - Medium / CWE-918 (SSRF, DNS rebinding) / `src/core/sandbox/SandboxBridge.ts:441-462` - Risk: `isAllowedUrl()` matched nur den Hostname-String gegen die Allowlist, fuehrt aber keine DNS-Resolution-Validierung durch. Ein registrierter Domain wie `evil.example.com` mit A-Record auf 127.0.0.1 oder 169.254.169.254 wuerde durchgelassen. Pre-existing pattern, durch Refactor jetzt im neuen Fetcher sichtbar. - Remediation: zwei-Phasen-Guard analog `WebFetchTool.guardUrl()` (Lines 276-334): fast phase + OS resolver lookup. - **Deferred to backlog** / M
- **M-2** - Medium / CWE-400 (Resource exhaustion) / `src/core/sandbox/SandboxBridge.ts:280-293` - Risk: `fetchOnceWithoutRedirects()` akkumuliert Response-Chunks ohne Body-Size-Limit; eine allowlisted CDN koennte Gigabytes streamen und Memory erschoepfen. Pre-existing (Obsidian's requestUrl hatte ebenfalls keinen expliziten Cap), durch direkten node:https-Refactor jetzt explizit in unserem Code. - Remediation: `MAX_RESPONSE_SIZE = 10 * 1024 * 1024`; pro `data`-Event totalBytes pruefen, `res.destroy()` bei Ueberschreitung. - **Deferred to backlog** / S
- **M-3** - Medium / CWE-400 (Slow-loris) / `src/core/sandbox/SandboxBridge.ts:299-301` - Risk: `req.setTimeout(15_000)` greift nur bei initialem Connection-Stillstand, nicht bei tropfenweisen Data-Events. Ein boesartiger CDN koennte den Sandbox-Bridge dauerhaft beschaeftigen. - Remediation: zusaetzlicher per-chunk data-arrival-timeout; analog `WebFetchTool.requestOnce` socket-rebinding-Check. - **Deferred to backlog** / S
- **M-4** - Medium / CWE-601 (Open redirect / protocol downgrade) / `src/core/sandbox/redirectGuard.ts:76` - Risk: Protocol-Downgrade von HTTPS auf HTTP wird nicht explizit blockiert. Heute mitigated durch `SandboxBridge.isAllowedUrl()` HTTPS-only-Check, aber wenn der Helper an anderer Stelle ohne diesen Check wiederverwendet wird, faellt die Mitigation weg. - Remediation: in `followAllowlistedRedirects()` explizit `if (initialIsHttps && nextIsHttp) throw` ergaenzen (defense in depth). - **Deferred to backlog** / S
- **M-5** - Medium / CWE-200 (Sensitive response header leak) / `src/core/sandbox/SandboxBridge.ts:283-289` - Risk: Response-Header werden komplett an den Sandbox-Caller weitergegeben, inkl. `Set-Cookie`, `Authorization`, `WWW-Authenticate`. - Remediation: Header-Allowlist (z.B. `content-type`, `content-length`, `cache-control`) statt Komplettpass-Through. - **Deferred to backlog** / S

### P3: Consider (Low + Info)

- **L-1** - Low / CWE-400 (parser DoS) / `src/core/tools/vault/baseQueryParser.ts:28` - Risk: `yaml.split('\n')` auf einer extrem grossen `.base`-Datei kann Memory erschoepfen, kein File-Size-Cap. Pre-existing pattern (alle Parser im Codebase). - Remediation: `if (yaml.length > 1024 * 1024) throw` -- low priority weil .base-Files vom User selbst kuratiert sind. - **Deferred to backlog** / S
- **L-2** - Low / CWE-548 (ESM/CJS import style) / `src/core/sandbox/SandboxBridge.ts:11-12` - Risk: `import https from 'https'` und `import http from 'http'` ohne `node:`-Prefix; in ESM-Mode preferred die Codebase teils `node:`-prefixed Imports. Cosmetic / Review-Bot-Risiko, kein Security-Impact. WebFetchTool nutzt denselben Import-Style. - Remediation: keine, oder konsistent `node:`-Prefix einfuehren in einer Folge-PR. - **Accepted (consistent with WebFetchTool pattern)** / S
- **L-3** - Low / CWE-833 (Identity comparison docs) / `src/core/sandbox/iframeSandboxSourceCheck.ts:25-31` - Risk: Reference-Equality `===` ist korrekt, aber JSDoc dokumentiert die Anforderung nicht explizit ("expectedSource muss die exakte iframe.contentWindow-Referenz sein, nicht Proxy"). - Remediation: JSDoc-Note hinzufuegen. - **Deferred to backlog** / S

### Falsch-positive / Hallucinations (gefiltert)

Der parallele Review hat zwei Findings doppelt-zugeordnet zu `as LLMProvider`-Typ-Assertions (CWE-670 + CWE-1104) im neuen Test `anthropic-url-guard.test.ts:17-22`. Beide sind Lint-/Style-Drift, kein Security-Issue. Verworfen.

---

## SCA: Vulnerable Dependencies

Kein Delta zu AUDIT-038 ISSUE-003. Die 144 Findings (2 critical, 3 high, 139 low) sind unveraendert. Die Akzeptanz-Dokumentation steht im AUDIT-038 (image-size@2.0.2 ist latest mit `*`-range CVE; express@5.2.1 ist latest, via `@modelcontextprotocol/sdk@1.29.0`). Keine neue Vuln durch die Overrides (`image-size>=2.0.2`, `minimatch>=10.0.3`, `glob>=10.4.5`) eingefuehrt.

| Package | Version | CVE | Severity | Fix Version |
|---------|---------|-----|----------|-------------|
| image-size | 2.0.2 (latest) | CVE-2025-71329 / CVE-2025-71330 | Critical | none upstream |
| pptxgenjs | 4.0.1 (latest) | inherited via image-size | Critical | none upstream |
| express | 5.2.1 (latest) | CVE-2024-10491 | High | none upstream |
| @modelcontextprotocol/sdk | 1.29.0 (latest) | inherited via express | High | none upstream |
| express-rate-limit | 8.5.2 | inherited via express | High | none upstream |

## License Compliance

Keine Aenderung. Alle direkten Runtime-Dependencies sind MIT / Apache-2.0 / BSD-style (siehe AUDIT-038 fuer die volle Liste).

---

## Scope and Tools

- Tools: vitest (test-suite, 3553 Tests after H-1 fix), npm audit (SCA), parallele Reviewer (8 agents per-fix + cross-cutting), adversarial verification fuer das eine kritische Finding.
- Files analyzed: 9 (5 modified + 4 new): `src/api/providers/anthropic.ts`, `src/core/backup/BackupSecretFilter.ts`, `src/core/sandbox/IframeSandboxExecutor.ts`, `src/core/sandbox/SandboxBridge.ts`, `src/core/sandbox/iframeSandboxSourceCheck.ts`, `src/core/sandbox/redirectGuard.ts`, `src/core/tools/vault/QueryBaseTool.ts`, `src/core/tools/vault/baseQueryParser.ts`, `src/ui/settings/BackupTab.ts`. Plus `package.json` overrides.
- Excluded: Rest der Codebase (kein Delta zu AUDIT-038 in der letzten 24h). Manual penetration testing. Performance benchmarks.

---

## Re-Audit Delta (Step 4)

```
Before fix-loop: 0 P1 (anfaenglich) -> nach Review 1 P1 (H-1), 5 P2, 3 P3
After fix-loop:  0 P1, 5 P2, 3 P3
Resolved:        H-1 BackupTab REDACTED_SENTINEL import regression
New:             none
```

H-1 in derselben Datei gefixt (BackupTab.ts) plus neuer Pure-Helper `stripRedactedFromImport()` mit 7 Tests. Full Test-Suite weiterhin gruen (3553 passed + 1 expected fail).

## Release Recommendation

**GREEN** fuer Patch-Release `3.1.2`. Vorbedingungen erfuellt:
- Alle sechs AUDIT-038-Issues gefixt + Tests
- H-1-Regression gefixt + Tests
- Build clean, Test-Suite gruen
- npm audit auf historisch niedrigem Stand (152 -> 144)
- 5 Medium + 3 Low als Backlog-Items dokumentiert, keine davon ist neu durch diesen Branch eingefuehrt (alle pre-existing oder defense-in-depth)
