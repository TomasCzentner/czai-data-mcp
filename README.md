# CzAI Data Remote MCP (`dev.czai/data-mcp`)

**B2A / B2B2A geospatial and European energy infrastructure analytics for AI agents and engineering teams.**

Readable by humans, executable by agents. `dev.czai/data-mcp` exposes structured, zero-PII European renewable energy asset intelligence (>10 MW SPVs), public corporate registry provenance, and Copernicus Sentinel-2 construction deltas over Streamable HTTP Remote MCP.

## Key Properties

- **Protocol-native Remote MCP:** Streamable HTTP endpoint at `https://data.czai.dev/mcp`.
- **Zero-PII by design:** Public legal entities, official permits, and earth observation telemetry only.
- **Verifiable provenance:** Every response includes `_provenance` (`verified_at`, `source_registry`, `source_url`, `dataset_version`, `pii_status`).
- **OAuth 2.1 PKCE + BYOK Zero-Storage:** Connects via OAuth 2.1 or scoped Bearer token without storing third-party workspace keys.
- **Machine Discovery:**
  - `https://data.czai.dev/llms.txt`
  - `https://data.czai.dev/.well-known/agent-card.json`
  - `https://data.czai.dev/.well-known/mcp/server-card.json`

## Quickstart

### Cursor (`.cursor/mcp.json`)

Add the snippet from [`.cursor/mcp.json`](./.cursor/mcp.json) to your project or user configuration:

```json
{
  "mcpServers": {
    "czai-data": {
      "url": "https://data.czai.dev/mcp",
      "type": "streamable-http"
    }
  }
}
```

### Claude (Custom Connector / Remote MCP)

1. Open **Settings -> Connectors -> Add custom connector**.
2. Set the Remote MCP server URL to `https://data.czai.dev/mcp`.
3. Complete the OAuth 2.1 PKCE flow or provide your scoped Bearer token.

### Antigravity / Generic Streamable HTTP Clients

Point your MCP client configuration to `https://data.czai.dev/mcp` using `streamable-http` transport and load [`SKILL.md`](./SKILL.md) for `0/1/N` BYOK Zero-Storage workflow guidance.

## Registry Metadata

- **Official MCP Registry:** `server.json` (`2025-12-11` schema, `dev.czai/data-mcp`)
- **Glama:** `glama.json`
- **Documentation & Research:** [https://czai.dev/research](https://czai.dev/research) and [https://data.czai.dev](https://data.czai.dev)

## License

MIT License. See [LICENSE](./LICENSE).
