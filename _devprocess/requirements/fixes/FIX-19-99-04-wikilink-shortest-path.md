---
id: FIX-19-99-04
epic: EPIC-19
feature: FEAT-03-17
adr-refs: []
plan-refs: []
depends-on: []
audit-refs: []
created: 2026-06-29
---

# FIX-19-99-04: Wikilinks in Tool-Outputs respektieren Obsidian shortest-path und werden im Chat klickbar

## Symptom

User-Repro 2026-06-29:

1. Wikilinks im Frontmatter und in Tool-Outputs zeigen `[[Notes/Foo]]` statt `[[Foo]]`, obwohl die Obsidian-Setting auf shortest-path steht.
2. Tool-Output-Bereich im Chat zeigt `[[Foo]]` und `[Text](url)` als plain text, also nicht klickbar.

## Root Cause

- `IngestTriageTool.renderSearchSection` ([src/core/tools/vault/IngestTriageTool.ts](../../../src/core/tools/vault/IngestTriageTool.ts) Zeile 412) und `RecallMemoryTool.formatExternalRef` ([src/core/tools/memory/RecallMemoryTool.ts](../../../src/core/tools/memory/RecallMemoryTool.ts) Zeile 288) hardcoden den vollen `.path` in den Wikilink, statt `app.metadataCache.fileToLinktext(file, '', true)` zu nutzen.
- `AgentSidebarView.onToolResult` / `onToolProgress` ([src/ui/AgentSidebarView.ts](../../../src/ui/AgentSidebarView.ts) Zeilen 2223 und 2251) rendern `outputEl.createEl('pre').setText(content)`, also Plain Text.

## Fix

- Neuer Pure-Helper [src/core/tools/vault/shortestLinktext.ts](../../../src/core/tools/vault/shortestLinktext.ts) kapselt `fileToLinktext(file, '', true)` mit Safe-Fallback fuer Ghost-Links plus 5 Tests in `__tests__/shortestLinktext.test.ts`.
- `IngestTriageTool` und `RecallMemoryTool` nutzen den Helper.
- `AgentSidebarView.onToolResult` und `onToolProgress` switchen auf `MarkdownRenderer.render()` statt `<pre>.setText()`. Wikilinks und Markdown-Links werden klickbar.

## Verifikation

- 3562/3563 Tests gruen (1 expected fail), `tsc` clean, Build clean (main.js 5.0 MB), deployed.
