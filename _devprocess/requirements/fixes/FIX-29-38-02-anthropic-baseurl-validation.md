---
id: FIX-29-38-02
epic: EPIC-04
feature: null
adr-refs: []
plan-refs: []
depends-on: []
audit-refs: [AUDIT-038]
severity: High
created: 2026-06-26
---

# FIX-29-38-02: AnthropicProvider baseUrl umging validateProviderUrl

## Symptom

Der AnthropicProvider akzeptierte beliebige `baseUrl`-Werte aus der User-Settings, einschliesslich Loopback, AWS-IMDS-IPs (169.254.169.254), RFC1918-Adressen und plaintext HTTP. OpenAI- und Bedrock-Provider hatten die Validierung bereits, Anthropic nicht.

## Root Cause

`AnthropicProvider` Konstruktor reichte `config.baseUrl` direkt an den `Anthropic`-Client weiter, ohne den vorhandenen `validateProviderUrl`-Guard zu durchlaufen.

## Fix

- [src/api/providers/anthropic.ts](../../../src/api/providers/anthropic.ts) Zeile 97 ruft `validateProviderUrl('anthropic', config.baseUrl, { gatewayMode })`.
- Gateway-Mode bleibt erlaubt (eigene Allowlist), Direct-Mode blockt SSRF-faehige Targets.
- Neuer Test [src/api/providers/__tests__/anthropic-url-guard.test.ts](../../../src/api/providers/__tests__/anthropic-url-guard.test.ts) deckt 7 Cases ab: loopback, IMDS, RFC1918, HTTP-only, gateway-mode-allowed, gateway-mode-blocked, valid-public.

## Verifikation

- 7 neue Tests grun.
- Manueller Smoke: Anthropic-Provider mit `baseUrl=http://169.254.169.254` startet nicht; gleiche URL mit Gateway-Mode ist erlaubt wenn in Allowlist.
