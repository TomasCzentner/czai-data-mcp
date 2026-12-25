---
name: czai-data-mcp
description: Connect AI agents to CzAI Remote MCP (https://data.czai.dev/mcp) for zero-PII European renewable energy SPV, corporate registry, and Sentinel-2 infrastructure analytics using 0/1/N BYOK Zero-Storage composition.
---

# CzAI Data Remote MCP Skill (`dev.czai/data-mcp`)

Use this skill when an engineering, M&A, or infrastructure team needs deterministic, verifiable analytics on European renewable energy assets (>10 MW SPVs), public corporate registry milestones, and Copernicus Sentinel-2 construction deltas.

## Endpoint and Authentication

- **Remote MCP URL:** `https://data.czai.dev/mcp`
- **Transport:** Streamable HTTP (`2025-11-25` / `2026-03-25`)
- **Authentication:** OAuth 2.1 PKCE (RFC 9728 / CIMD) or scoped `Authorization: Bearer <token>`
- **Privacy Guarantee:** `0-PII` (legal entities, public infrastructure permits, and satellite telemetry only; zero personal emails, phone numbers, or individual profiles).

## Adaptive Composition (`0 / 1 / N` BYOK Zero-Storage)

CzAI never stores third-party API keys or downstream workspace credentials. Adapt your output to the tools available in the user's own environment:

1. **Mode 0 (Standalone Analytics):**
   - Query `https://data.czai.dev/mcp` and return a clean Markdown table, CSV, or JSON brief directly in the conversation.
   - Always preserve the `_provenance` metadata (`verified_at`, `source_registry`, `source_url`, `dataset_version`, `pii_status`).

2. **Mode 1 (Single Local Tool Composition):**
   - If the user has one local MCP server active (for example Notion, Google Sheets, or a local DuckDB/SQLite workspace), export the structured result using the user's own local MCP credentials.

3. **Mode N (Multi-System Infrastructure Workflow):**
   - Combine `dev.czai/data-mcp` with multiple local tools (for example spatial GIS layers, internal diligence docs, and engineering trackers) while keeping all external keys strictly local to the user's runtime.

## Guardrails for Agents

- Do not invent asset capacities, MW totals, or registry dates; cite only values returned by the MCP tools and their `_provenance` block.
- Respect pagination cursors (`limit`, `next_cursor`) and avoid unbounded loops.
- Separate historical multi-year benchmarks from specific auction cuts (such as Italy 2019-2029 historical universe vs FER X 2026 >= 10 MW cut).
