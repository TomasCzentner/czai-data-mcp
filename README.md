# CzAI Data Remote MCP (`io.github.TomasCzentner/czai-data-mcp`)

**Zero-PII US commercial roof and European renewable energy analytics over Streamable HTTP Remote MCP.**

Connect Claude, ChatGPT, Cursor, or any Streamable HTTP MCP client to `https://data.czai.dev/mcp` to query verified U.S. commercial roofs (>= 20,000 sq ft across Texas, Florida, Colorado, and North Carolina) and European utility-scale renewable SPVs (>= 10 MW) with short-lived signed aerial imagery URLs (USDA NAIP 0.60m and NOAA NGS 0.30m public domain).

## Instant Public Sample Mode (50 Rows per State, Zero Signup)

Use the public read-only sample tokens below to inspect live schemas, weather signals, and signed aerial WebP pairs from `DB_SAMPLE` (50 rows per state, 0 PII):

- Texas (7,314 full pack): `Authorization: Bearer SAMPLE_READONLY_TX50`
- Florida (8,236 full pack): `Authorization: Bearer SAMPLE_READONLY_FL50`
- Colorado (3,804 full pack): `Authorization: Bearer SAMPLE_READONLY_CO50`
- North Carolina (3,723 full pack): `Authorization: Bearer SAMPLE_READONLY_NC50`

Every sample response includes an `upgrade_hint` linking to the self-serve Payoneer checkout page (`https://data.czai.dev/#packs`) for full dataset access (`DB_PAID` + OAuth 2.1 PKCE / scoped Bearer API key + private R2 imagery).

## Quickstart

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

### Claude / ChatGPT (Custom Connector / Remote MCP)

1. Set the Remote MCP server URL to `https://data.czai.dev/mcp`.
2. Authenticate via **OAuth 2.1 PKCE S256** (auto-discovered via RFC 9728) for full paid packs, or pass `Authorization: Bearer SAMPLE_READONLY_TX50` to test the 50-row sample tier immediately.

## Tools Exposed (2-Stage Progressive Disclosure + Adaptive `response_budget`)

- **Stage 1 Compact Search (`light` <= 12 KB / `standard` <= 32 KB / `deep` <= 64 KB):**
  - `search_roofs` (Texas: Houston, DFW, San Antonio, Austin)
  - `search_fl_roofs` (Florida Hurricane Coast: NOAA NHC/SPC wind swaths)
  - `search_co_roofs` (Colorado Front Range: NOAA SPC hail history)
  - `search_nc_roofs` (North Carolina: NOAA SPC hail and wind)
  - `search_eu_spvs` (European utility-scale renewable SPVs >= 10 MW)
- **Stage 2 On-Demand Dossier and Signed Imagery:**
  - `get_roof_dossier` (full canonical Core + homogeneous `weather_signals[]` + GSD-bounded screening findings)
  - `get_roof_imagery` (short-lived <= 900s Cloudflare R2 signed GET URLs for raw 0-EXIF Before/After WebP captures)
- **Discovery and Guides:**
  - `get_pack_manifest` and `get_workflow_guide`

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
