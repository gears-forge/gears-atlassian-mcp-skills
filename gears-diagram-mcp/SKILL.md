---
name: gears-diagram-mcp
description: Search, inspect, lint, and turn Confluence architecture diagrams and flowcharts (Cland Diagrams) into code, API contracts, or test cases via Atlassian Rovo MCP.
---

# Cland Diagram MCP Skill

Use this skill when connecting an MCP-compatible AI client (Claude Code, Claude Desktop, Cursor, Codex, or custom Rovo Studio agents) to the **Cland Diagram MCP** server (`gears-diagram-mcp`).

## Connection Setup

Competition installation: **Cland Diagrams for Confluence**. Commercial app: **Gears Draw for Confluence**. Choose the endpoint for the installed app. Check the available tools in the installed release.

1. Ensure **Cland Diagrams for Confluence** is installed on your Confluence Cloud site and **Atlassian Rovo** is enabled.
> **Consent first:** Before calling tools from an external client, the same user opens the app once in Confluence, selects **Allow access**, and runs one prompt with **Cland Diagram Assistant** in Rovo Chat. Forge needs this app consent entry for remote `asUser()` calls; without it, tool calls can fail.

2. In **Atlassian Administration → Apps → Sites → [Your Site] → Connected apps**, open **Cland Diagrams for Confluence**. In Studio, check for **Check ER diagram against SQL** alongside **Read Cland diagrams** and **Search Cland diagrams**. Enable external MCP access for the following tools in Connected apps:
   - `gears-search-diagrams`
   - `gears-read-diagrams`
   - `gears-check-diagram-sql` (Codegeist 2026 Judge Edition; the commercial app adds it in its next release)
3. Connect your MCP client to the endpoint for your installation.
   - Codegeist 2026 Judge Edition 2.10.0 endpoint (requires site enablement and successful OAuth consent): `https://mcp.atlassian.com/forge/8bf2e6df-4794-4dcd-9485-bf52c5f7b9d8`
   - Commercial app endpoint: `https://mcp.atlassian.com/forge/6e422ada-f9e0-4586-8df0-dcab43785836`

4. If the expected site appears but Accept is disabled, use the profile menu on the Atlassian consent screen, choose Switch account and reselect the authorized account. Verify the app, site and requested access again. Stop if the permissions exceed your authorization. After a temporary test, revoke the test client in Connected apps and restore the original site setting.

> **Permission Boundary:** Every tool call executes `asUser` using your OAuth 2.1 identity. You will never read pages or diagrams you do not have permission to view in Confluence.

---

## Core Operating Rules (External MCP Clients)

- **No implicit page context:** External IDE/CLI agents are not inside a Confluence browser tab. Always pass `pageId` (numeric Confluence content ID) when calling `gears-read-diagrams`.
- **Search first when `pageId` is unknown:** If the user names a system, service, topic, or page title rather than a numeric `pageId`, call `gears-search-diagrams` first to locate matching pages and obtain their numeric `id`.
- **Never hallucinate topology:** Base all architectural conclusions strictly on `diagrams[].pages[].nodes`, `edges`, `inside` (swimlane/container hierarchy), and `checks` returned by `gears-read-diagrams`.

---

## Standard Workflows (SOPs)

### 1. Architecture Review & Spec-to-Diagram Drift Check
1. If no `pageId` is given, call `gears-search-diagrams` with the system or feature keyword (optionally scoped by `spaceKey`).
2. Call `gears-read-diagrams` with `pageId` (and `macroId` if the user targets one specific diagram).
3. Report deterministic graph lint issues from `checks` first (`isolatedNodes`, `unlabeledEdges`, `danglingEdges`, `duplicateLabels`, `emptyContainers`).
4. Cross-check `page.text` (written Confluence specification) against `nodes` and `edges` to flag components or flows mentioned in prose but missing from the diagram (or vice versa).
5. Evaluate architectural risks (single points of failure, missing auth/trust boundaries, unbuffered synchronous chains) and rate findings `High` / `Medium` / `Low`.

### 2. Diagram-to-Code & Test Case Generation
1. Fetch the target flowchart or sequence/architecture diagram via `gears-read-diagrams(pageId)`.
2. Trace every directed edge (`from` → `to`, including branch `label` conditions) and container boundary (`inside`).
3. When generating **test cases**: produce one happy-path test per end-to-end path and one edge-case test per decision branch (`rhombus` / labeled outgoing edges), citing the exact node labels.
4. When scaffolding **code or API contracts**: map containers/swimlanes to modules or services, nodes to handlers/stores, and labeled edges to typed request/event interfaces.

### 3. Schema Drift Check Before Changing Data Code
1. Locate the ER diagram page (`gears-search-diagrams` with a table or service name if the `pageId` is unknown).
2. Call `gears-check-diagram-sql(sql: "<CREATE TABLE statements>", pageId: "<id>")` with the current migration or schema file. Pass `macroId` to check a single diagram.
3. Report the `summary` first, then for each table that is not `same`: tables only in the code or only in the diagram, then column differences (name, diagram definition, code definition). Foreign keys are compared only when `summary.foreignKeysCompared` is true. Never invent differences that are not in the result.
4. If the diagram is out of date, tell the user they can fix it in the editor: **Cland Diagrams → Code Import (0 pt) → Compare SQL with Diagram (0 pt) → Redraw the diagram from this SQL**. Do not edit the page yourself; the tool is read-only.

### 4. Dependency Blast-Radius Discovery Across Confluence
1. Call `gears-search-diagrams(query: "<component or datastore>", spaceKey: "<optional>")` (for example `"Kafka"`, `"Redis"`, `"Auth Service"`).
2. Present matching pages with links and `matchingLabels`. If zero results return, remind the user that only diagrams saved after content indexing was enabled are indexed.
3. For each critical hit, call `gears-read-diagrams(pageId)` to list upstream callers and downstream dependencies of that component. For ER diagrams report **References** for outgoing foreign keys and **Referenced by** for incoming foreign keys. Count tables and columns separately when identifiable. The saved graph shares structural checks with the editor. Distinguish unlabeled edges and your own interpretation from structural findings.
