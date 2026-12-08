# FundingData MCP server

- **Server:** `https://fundingdata.com/mcp` (remote, Streamable HTTP)
- **MCP Registry name:** `com.fundingdata/mcp` ([server.json](server.json))
- **Docs:** https://fundingdata.com/docs/mcp · REST API: https://fundingdata.com/docs · OpenAPI: https://fundingdata.com/openapi.json
- **Support:** https://fundingdata.com/support · Terms: https://fundingdata.com/terms

The server is hosted by FundingData; this repository holds its documentation and registry entry, not server code. The text below is https://fundingdata.com/docs/mcp.md as of 8 December 2026, 11:35 UTC; the live page is the current version.


FundingData runs a remote [Model Context Protocol](https://modelcontextprotocol.io) server. An MCP client (Claude, Cursor, VS Code, your own agent) connects to it and calls the tools below; the answers are the same cited records as the REST API, sized for a model's context.

- **Endpoint:** `POST https://fundingdata.com/mcp` — Streamable HTTP, JSON-RPC 2.0, stateless (no session id; `GET`/`DELETE` answer 405).
- **Protocol versions:** 2025-06-18, 2025-03-26, 2024-11-05 (negotiated in `initialize`; default 2025-06-18).
- **Methods:** `initialize`, `tools/list`, `tools/call`, `ping`. `server/discover` (the probe of the stateless 2026-07-28 revision) is answered 400: start with `initialize`.

## Key or OAuth

| | API key | OAuth 2.1 |
|---|---|---|
| What the client stores | `Authorization: Bearer fdk_…` (or `X-Api-Key`) | nothing — it signs in through the browser |
| Set up | create a key in the console (Keys & agents) | add `https://fundingdata.com/mcp` as a server; approve on the FundingData consent page with your account or a pasted key |
| Opens | `/mcp` and the REST API | `/mcp` and `/v1/usage` only |
| Discovery | — | `/.well-known/oauth-protected-resource/mcp` → `/.well-known/oauth-authorization-server` (RFC 9728, RFC 8414), dynamic registration (RFC 7591), PKCE S256, rotating refresh tokens |

Both carry the account's plan and records quota; MCP calls are metered like REST calls (records returned).

## Client configs

### Claude Code

```bash
claude mcp add --transport http fundingdata https://fundingdata.com/mcp --header "Authorization: Bearer fdk_YOUR_KEY"
```

Without a key: `claude mcp add --transport http fundingdata https://fundingdata.com/mcp`, then run `/mcp` in Claude Code and choose **Authenticate**.

Plugin: six FundingData skills (investor shortlist, competitor funding map, funding claim check, company funding history, weekly digest, fund filings watch) with this server, from [foresmedia/fundingdata-skills](https://github.com/foresmedia/fundingdata-skills):

```
/plugin marketplace add foresmedia/fundingdata-skills
/plugin install fundingdata@fundingdata-skills
```

### Claude Desktop

- **OAuth:** Settings → Connectors → **Add custom connector** → `https://fundingdata.com/mcp`, then approve on the FundingData consent page.
- **With a key:** `claude_desktop_config.json` starts local (stdio) servers, so a remote URL with a header goes through the `mcp-remote` bridge. The `Authorization:${FD_AUTH}` form (no space after the colon, the value in `env`) avoids the argument-splitting problem a space in `--header` causes.

```json
{
  "mcpServers": {
    "fundingdata": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://fundingdata.com/mcp", "--header", "Authorization:${FD_AUTH}"],
      "env": { "FD_AUTH": "Bearer fdk_YOUR_KEY" }
    }
  }
}
```

### Cursor

`~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{ "mcpServers": { "fundingdata": { "url": "https://fundingdata.com/mcp", "headers": { "Authorization": "Bearer fdk_YOUR_KEY" } } } }
```

Leave out `headers` to sign in with OAuth instead. Install link (OAuth): [https://cursor.com/install-mcp?name=fundingdata&config=eyJ1cmwiOiJodHRwczovL2Z1bmRpbmdkYXRhLmNvbS9tY3AifQ==](https://cursor.com/install-mcp?name=fundingdata&config=eyJ1cmwiOiJodHRwczovL2Z1bmRpbmdkYXRhLmNvbS9tY3AifQ==)

### VS Code

`.vscode/mcp.json` — the key is asked for once and kept in VS Code's secret storage:

```json
{
  "servers": {
    "fundingdata": { "type": "http", "url": "https://fundingdata.com/mcp", "headers": { "Authorization": "Bearer ${input:fd-key}" } }
  },
  "inputs": [ { "type": "promptString", "id": "fd-key", "description": "FundingData API key", "password": true } ]
}
```

### Any client / curl

```bash
curl -s -X POST https://fundingdata.com/mcp -H "Authorization: Bearer $FUNDINGDATA_API_KEY" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"resolve","arguments":{"name":"mistral"}}}'
```

These configs follow each client's documented format; check the client's own docs if a version changed it.

## Tools

With a key or token, `tools/list` returns only the tools your plan can call; without one it returns the whole catalog, so a client can read the schemas before signing in (calling a tool then needs a key). **Bold** parameters are required; every parameter has a description and, where the values are fixed, an enum (the sector list is the live `/v1/facets` vocabulary).

| Tool | Title | When to use | Parameters | Plan |
|---|---|---|---|---|
| `company` | Company funding history | Funding history of one company — HQ, founders, total raised, rounds, investors, citations. | name, domain, id, fields, include | every plan |
| `investor` | Investor activity | Activity of one investor — deal count, capital in joined rounds, sector/geo/stage mix and a page of its portfolio (newest first). | **name**, fields, limit, offset, include | every plan |
| `fund_marks` | Mutual fund marks (SEC N-PORT) | Mutual funds' fair-value marks on one PRIVATE company, from SEC N-PORT filings (Fidelity, T. Rowe Price, Franklin, …): per quarter-end period and share class (Series G, Common, …), how many funds hold it, the median / min / max US$ per share and the total value held, each with the filing as citation. | **name** | paid plans |
| `unreported_filings` | SEC filings without press coverage | SEC Form D placements of tech and biotech companies that NO funding round in the record matches: the issuer told the SEC it sold securities, and no press-reported round matches it (same legal name with first sale -21/+120 days, or a name variant that a referee read and ruled a different company or financing). | days, min, q, limit, offset | paid plans for the full list; Free gets the counts and a preview of referee-checked filings |
| `report_correction` | Report a correction | Report a wrong field on a record (a round or event id, or a company / investor name) with the proposed value and an evidence URL. | **recordId**, recordKind, **field**, proposedValue, evidenceUrl, note | every plan |
| `resolve` | Resolve a name | Resolve a free-text name to the exact company / investor names the other tools accept — exact matches flagged, close names listed, best set only when one candidate clearly wins. | name, kind, domain | every plan |
| `rounds_search` | Search funding rounds | Search startup funding rounds worldwide, newest first. | fields, sector, stage, includeEstimated, geo, period, investor, … | every plan |
| `round` | One round with its evidence | One funding round by id (id on any rounds_search row) with its evidence[]: the source the fields were read from (role extracted_from, with the fields it backs), other sources of the same round (corroborates), field checks against a page (verification), and corrections[]. | **id**, fields | every plan |
| `investors_search` | Search investors | List investing firms, ranked by capital deployed in joined rounds (sort=deployed), deal count (deals) or the latest deal (recent); q filters by name. | q, sort, limit, offset | every plan |
| `events_search` | Acquisitions, IPOs, fund closes, fund filings, grants | Capital events other than rounds: acquisitions (incl. SEC 8-K), IPOs (S-1/F-1 → 424B4, data.stage), fund closes reported in the press (fund_close: a VC/PE firm's fund), SEC Form D filings of venture capital funds (fund_filing: fundSizeUSD is the total offering on the filing and amountSoldUSD what was sold so far; a filing, not a close) and public grants. | **type**, geo, company, dateFrom, dateTo, limit, offset | every plan |

## Recipes

- **A name from a user:** `resolve {name}` → take `best` (or ask when `ambiguous`) → `company {name}` / `investor {name}`, or `company {id}` with a `companyId` from a round row.
- **A filtered list:** pick `sector` / `stage` / `geo` values from the enums in the tool schema → `rounds_search` with `fields` for compact rows (startup equity by default; `instrument: "all"` for every instrument) → page with `offset: nextOffset`.
- **What backs a figure:** `round {id}` → `evidence[]`: the source the fields were read from (`role: extracted_from`, with `fields`), other sources of the same round, field checks; `corrections[]`.
- **Acquisitions, IPOs, fund closes, SEC Form D fund filings, grants:** `events_search {type}` (`fund_filing` is a Form D of a venture capital fund: an offering and the amount sold so far, not a close).
- **Totals:** REST `GET /v1/stats?geo=&period=` (not an MCP tool since 2026-11-26).
- **Older tool names** (`funding_rounds`, `dossier`, `ecosystem_stats`, …) keep working until 2027-01-25 with a deprecated note naming the replacement.

## Limits

- Rows a call on list tools, by plan: Free 25, Pro 100, API 100. A `limit` above the plan's cap is clamped; the answer's `warnings` say so and `planLimit.rows` gives the cap. Nested lists longer than that are cut with a `…Truncated` note giving the total.
- Daily request cap per account, all of its keys together: Free 100, Pro 1,000, API 10,000; resets 00:00 UTC (HTTP 429 `daily_key_limit`).
- `company` and `investor` answer compactly by default (short round rows, 10 portfolio rows, no `byQuarter`); `fields` or `include: "full"` returns more.
- Arguments are checked against the tool's `inputSchema` before the call runs. A wrong type, a value outside an enum or a missing required argument comes back as `isError: true` with `problems[]`; an argument the tool does not take is ignored and listed in `warnings`.
- Records returned count against the plan's monthly records, as on REST. The burst limit is the API's: 400 requests per 10 s per API key (an OAuth token counts on the key or account it was issued for).
- Every result carries `as_of`; every record carries its `citation`.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| HTTP 401, `WWW-Authenticate: Bearer … resource_metadata=…` | no credential sent | add the `Authorization` header, or let the client run the OAuth flow |
| HTTP 401 `invalid_credentials` | the key is unknown, revoked or mistyped | create a new key in the console under Keys & agents |
| HTTP 401 `invalid_token` | the OAuth token expired or was revoked | re-authenticate the server in the client |
| JSON-RPC `-32602` `unknown tool` / `tool not available for API keys` | the tool name is wrong, or the plan does not include it | call `tools/list` to see what this credential can call |
| `isError: true` with `problems[]` | an argument does not match the schema | fix the arguments named in `problems` |
| `isError: true` `plan_required` | a paid tool on Free | see [/pricing](https://fundingdata.com/pricing) |
| HTTP 403 `origin not allowed` | a browser page on another origin called `/mcp` | call it from a server, or from https://fundingdata.com |
| HTTP 429 | burst limit or the key's daily cap | wait `Retry-After` seconds |
| HTTP 402 / `isError` `monthly_quota` | the plan's records for the month are used up | `accepts[]` lists the ways to continue (a checkout link, credits); `/v1/usage` shows the meter |
