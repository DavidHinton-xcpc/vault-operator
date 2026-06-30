---
id: FIX-29-38-04
epic: EPIC-05
feature: null
adr-refs: []
plan-refs: []
depends-on: []
audit-refs: [AUDIT-038]
severity: Medium
created: 2026-06-26
---

# FIX-29-38-04: SandboxBridge.requestUrlBridge folgte Redirects ohne per-hop Validation

## Symptom

Eine Sandbox konnte ueber `requestUrlBridge` an eine allowlisted URL adressieren. Wenn der Server mit 3xx auf eine nicht-allowlistete Folge-URL antwortete, folgte der eingebaute Redirect-Mechanismus diesem Hop ohne erneute Validation. Damit konnte die Sandbox indirekt nicht-allowlistete Hosts treffen.

## Root Cause

`SandboxBridge.requestUrlBridge` nutzte Obsidian `requestUrl`, das transparent Redirects folgt. Allowlist-Check wurde nur auf die initiale URL angewandt.

## Fix

- Eigener `node:https`-basierter Fetcher `fetchOnceWithoutRedirects` ([src/core/sandbox/SandboxBridge.ts](../../../src/core/sandbox/SandboxBridge.ts)) folgt keinen Redirects automatisch.
- Pure-Helper [src/core/sandbox/redirectGuard.ts](../../../src/core/sandbox/redirectGuard.ts) `followAllowlistedRedirects` re-validiert jeden Hop gegen die Allowlist (max 3 Hops, danach Fehler).
- 8 neue Tests in [src/core/sandbox/__tests__/redirectGuard.test.ts](../../../src/core/sandbox/__tests__/redirectGuard.test.ts) decken Block, Hop-Limit, relative Location, IP-Literal ab.

## Verifikation

- Tests grun. main.js +0.1 MB durch eigenen Fetcher (akzeptiert).
- Manueller Smoke: Sandbox-Fetch an `httpbin.org/redirect-to?url=http://example-blocked.invalid` wird beim Redirect-Hop blockiert.
