# CzAI Data Remote MCP (`io.github.TomasCzentner/czai-data-mcp`)

**Zero-PII US commercial roof and European renewable energy analytics over Streamable HTTP Remote MCP.**

Connect Claude, ChatGPT, Cursor, or any Streamable HTTP MCP client to `https://data.czai.dev/mcp` to query verified U.S. commercial roofs (>= 20,000 sq ft across Texas, Florida, Colorado, and North Carolina) and European utility-scale renewable SPVs (>= 10 MW) with short-lived signed aerial imagery URLs (USDA NAIP 0.60m and NOAA NGS 0.30m public domain).

## Instant Public Sample Mode (50 Rows per State, Zero Signup)

Use the public read-only sample tokens below to inspect live schemas, weather signals, and signed aerial WebP pairs from the public sample tier (50 rows per state, 0 PII):

- Texas (7,314 full pack): `Authorization: Bearer SAMPLE_READONLY_TX50`
- Florida (8,236 full pack): `Authorization: Bearer SAMPLE_READONLY_FL50`
- Colorado (3,804 full pack): `Authorization: Bearer SAMPLE_READONLY_CO50`
- North Carolina (3,723 full pack): `Authorization: Bearer SAMPLE_READONLY_NC50`

Every sample response includes an `upgrade_hint` linking to the self-serve Payoneer checkout page (`https://data.czai.dev/#packs`) for full dataset access (OAuth 2.1 PKCE / scoped Bearer API key and private R2 imagery).

## Quickstart

Discovery and preview methods (`initialize`, `tools/list`, `get_free_sample`, `get_pack_manifest`, `get_workflow_guide`) work without authentication over Streamable HTTP (`get_free_sample` returns up to 10 verified 0-PII rows per state with `_meta.connect_url`). Full 50-row sample and paid queries accept either **OAuth 2.1 PKCE S256** (auto-discovered via RFC 9728) or a public 50-row read-only sample token (`SAMPLE_READONLY_TX50`, `SAMPLE_READONLY_FL50`, `SAMPLE_READONLY_CO50`, `SAMPLE_READONLY_NC50`).

### Claude Code (CLI)

```bash
claude mcp add --transport http czai-data https://data.czai.dev/mcp \
  --header "Authorization: Bearer SAMPLE_READONLY_TX50"
```

### Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "czai-data": {
      "url": "https://data.czai.dev/mcp",
      "type": "streamable-http",
      "headers": {
        "Authorization": "Bearer SAMPLE_READONLY_TX50"
      }
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "czai-data": {
      "type": "http",
      "url": "https://data.czai.dev/mcp",
      "headers": {
        "Authorization": "Bearer SAMPLE_READONLY_TX50"
      }
    }
  }
}
```

### Claude.ai / Claude Desktop / ChatGPT (Custom Connector)

1. Add a new Remote MCP / Custom Connector pointing to `https://data.czai.dev/mcp`.
2. For full paid regional packs, complete the automatic **OAuth 2.1 PKCE S256** sign-in (discovered via `https://data.czai.dev/.well-known/oauth-protected-resource`).
3. For immediate zero-signup evaluation (50 verified buildings per state), configure the header `Authorization: Bearer SAMPLE_READONLY_TX50`.

### Windsurf (`mcp_config.json`)

```json
{
  "mcpServers": {
    "czai-data": {
      "serverUrl": "https://data.czai.dev/mcp",
      "headers": {
        "Authorization": "Bearer SAMPLE_READONLY_TX50"
      }
    }
  }
}
```

### Direct HTTP Smoke Check (`curl`)

```bash
# 1. Public discovery (no auth required)
curl -sS -X POST https://data.czai.dev/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'

# 2. Stage 1 compact search (50-row Texas sample, light budget)
curl -sS -X POST https://data.czai.dev/mcp \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer SAMPLE_READONLY_TX50" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"search_roofs","arguments":{"city":"Houston","solar_free_only":true,"response_budget":"light","limit":5}}}'
```

## Tools Exposed (11 Tools: Zero-Auth Preview + 2-Stage Progressive Disclosure + Adaptive `response_budget`)

- **Zero-Auth Discovery and Instant Preview:**
  - `get_free_sample` (up to 10 verified 0-PII rows for TX, FL, CO, or NC without authentication, plus `_meta.connect_url`)
  - `get_pack_manifest` and `get_workflow_guide`
- **Stage 1 Compact Search (`light` <= 12 KB / `standard` <= 32 KB / `deep` <= 64 KB):**
  - `search_roofs` (Texas: Houston, DFW, San Antonio, Austin)
  - `search_fl_roofs` (Florida Hurricane Coast: NOAA NHC/SPC wind swaths)
  - `search_co_roofs` (Colorado Front Range: NOAA SPC hail history)
  - `search_nc_roofs` (North Carolina: NOAA SPC hail and wind)
  - `search_eu_spvs` (European utility-scale renewable SPVs >= 10 MW)
- **Stage 2 On-Demand Dossier, Signed Imagery, and Multi-State Permits/Zoning:**
  - `get_roof_dossier` (full canonical Core + homogeneous `weather_signals[]` + GSD-bounded screening findings)
  - `get_roof_imagery` (short-lived <= 900s Cloudflare R2 signed GET URLs for raw 0-EXIF Before/After WebP captures)
  - `get_roof_permits_and_zoning` (multi-state municipal commercial permits and zoning/land regime across 23,077 paid roofs and 200 isolated sample rows via `SAMPLE_READONLY_{FL,TX,NC,CO}50`: FL 89.4% zoning/LU & 35.6% permits, TX 71.0% zoning/land regime incl. Houston Ch. 42 & 39.9% permits, NC 89.1% binding zoning & 35.4% permits, CO 34.1% binding zoning & 26.3% permits; distinguishes `binding_zoning`, `future_land_use_fallback`, and `no_municipal_zoning_jurisdiction`, and derives `effective_roof_age_yr` strictly from finalized/completed/closed `reroof` permits)

## Key Properties

- **Zero PII by Design:** Corporate legal entities, county parcel rolls, FEMA building footprints, NOAA weather archives, and USDA NAIP / NOAA NGS public-domain imagery only.
- **Informational Screening Boundary:** Aerial outputs are informational satellite screening only, not certified roof or structural inspections.
- **Machine Discovery:**
  - `https://data.czai.dev/llms.txt`
  - `https://data.czai.dev/SKILL.md`
  - `https://data.czai.dev/.well-known/agent-card.json`
  - `https://data.czai.dev/.well-known/mcp/server-card.json`

## License

MIT License. See [LICENSE](./LICENSE).
