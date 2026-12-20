---
name: cland-latex-mcp
description: Validate LaTeX syntax, scan published Confluence pages for formula rendering issues, and submit human-reviewed formula insert or edit proposals via Atlassian Rovo MCP.
---

# Cland LaTeX MCP Skill

Use this skill when connecting an MCP-compatible AI client (Claude Code, Claude Desktop, Cursor, Codex, or custom Rovo Studio agents) to the **Cland LaTeX MCP** server (`cland-latex-tools`).

## Connection Setup

1. Ensure **Cland LaTeX for Confluence Codegeist** is installed on your Confluence Cloud site and **Atlassian Rovo** is enabled.
> **Consent first:** Before calling tools from an external client, open **Cland LaTeX Inline** or **Cland LaTeX Block** once inside Confluence (or run one prompt with **Cland LaTeX Assistant** in Rovo Chat) and approve access so Forge records your user-level `asUser()` consent.

2. In **Atlassian Administration → Apps → Sites → [Your Site] → Connected apps**, open **Cland LaTeX for Confluence Codegeist** and enable external MCP access for the tools you need:
   - Read-only tools (`GET`):
     - `check-latex-formula`
     - `check-latex-batch`
     - `check-page-formulas`
   - Human-reviewed proposal tools (`CREATE`):
     - `request-formula-insert`
     - `request-formula-edit`

3. Connect your MCP client to the Judge Edition endpoint:
   - Codegeist 2026 Judge Edition endpoint: `https://mcp.atlassian.com/forge/33598b3b-29f7-4a09-8769-637dd0d77c59`

4. Complete the OAuth 2.1 consent flow for your Confluence site. After a temporary test, revoke the external client in Connected apps and disable external MCP exposure if no longer needed.

> **Permission & Safety Boundary:** Every tool call executes via `api.asUser()` under your OAuth 2.1 identity. AI tools can never directly publish changes to Confluence. Proposal tools store a 15-minute pending request scoped to `(your accountId, target pageId)` that must be reviewed and published by you inside Confluence (**More actions → Apps → Review Cland AI change**).

---

## Core Operating Rules

- **No implicit page context:** External IDE/CLI agents are not inside a Confluence browser tab. Always pass numeric `pageId` values.
- **Check before proposing edits:** Call `check-page-formulas` immediately before `request-formula-edit` so you have the latest published `version` and one-based Cland formula `index` in document order.
- **Renderability ≠ mathematical proof:** `supported: true` guarantees MathJax v4 can render the expression, not that the underlying equation is scientifically or mathematically correct.
- **Preserve raw LaTeX:** Never translate or alter user LaTeX expressions, identifiers, or numeric IDs. Use JSON escaping for backslashes when calling `check-latex-batch`.
- **Never claim a proposal was published:** When `request-formula-insert` or `request-formula-edit` returns `status: "awaiting_review"`, instruct the user to open the published page and review it in Confluence.

---

## Standard Workflows (SOPs)

### 1. Validate & Fix Equations Before Authoring
1. For a single equation, call `check-latex-formula(source, display, language)`.
2. For 2–8 equations in one turn, pass a JSON array string to `check-latex-batch(itemsJson, language)`.
3. If `supported` is `false`, relay the exact actionable `reason` (e.g., missing closing brace, mismatched delimiter, undefined command), propose a fixed expression, and re-verify until `supported` is `true`.

### 2. Audit Formula Health Across Specification Pages
1. Call `check-page-formulas(pageIds: "12345,67890", language: "en-US")` with 1 to 5 comma-separated numeric page IDs.
2. Note each page's `version`, `cland.total`, `cland.supported`, and any 1-based `issues[].index` positions.
3. Report inaccessible pages (`errorCode: "page_unavailable"`) separately—never treat permission failures as clean pages.

### 3. Propose a Human-Reviewed Insertion
1. Verify the target LaTeX renders via `check-latex-formula`.
2. Call `request-formula-insert(pageId, source, display, alignment?, language?)`.
   - `alignment` applies to block formulas only (`left`, `center`, or `right`).
3. On `status: "awaiting_review"`, tell the user: *"Nothing has been published yet. Within 15 minutes, open page `<pageId>` in Confluence with the same account and choose **More actions → Apps → Review Cland AI change** to preview and publish or discard."*

### 4. Propose a Human-Reviewed Formula Edit
1. Call `check-page-formulas(pageIds: "<pageId>")` to get the exact published `version` and confirm the 1-based `index` of the target Cland formula.
2. Verify the replacement LaTeX via `check-latex-formula`.
3. Call `request-formula-edit(pageId, version, index, source, alignment?, language?)`.
4. If the tool returns `content_changed`, `unpublished_changes`, or `draft_unverified`, stop and ask the user to publish/discard drafts or re-run the check—never force an overwrite.
5. On `status: "awaiting_review"`, instruct the user to open **More actions → Apps → Review Cland AI change** to compare **Current LaTeX** vs **Proposed LaTeX** and live-rendered preview before publishing.
