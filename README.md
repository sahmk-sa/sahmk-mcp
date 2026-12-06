# SAHMK MCP Server

[![Official Source](https://img.shields.io/badge/Source-Official%20Only-0A66C2?style=for-the-badge)](https://github.com/sahmk-sa/sahmk-mcp)

> **Official distribution:** GitHub (`sahmk-sa/sahmk-mcp`) and PyPI (`sahmk-mcp`) only. Do not install from third-party forks.

Official SAHMK MCP server for [SAHMK](https://sahmk.sa/developers) — use Saudi market data inside AI agents such as Cursor and Claude Desktop.

This MCP exposes a curated set of Sahmk tools for AI agents, so assistants can query the Saudi market in natural language.

## Tools

| Tool | Use it for |
|------|------------|
| `get_quote` | Snapshot for one stock identifier (symbol, name, or alias) |
| `get_quotes` | Compare multiple stock identifiers in one call |
| `companies_list` | Company directory/symbol discovery with pagination |
| `get_market_summary` | Summary for `TASI` or `NOMU` |
| `get_market_movers` | Top movers by `gainers`, `losers`, `volume`, or `value` |
| `get_sectors` | Sector performance snapshot |
| `get_company` | Company profile and fundamentals |
| `get_financials` | Financial statements *(Starter+ plan)* |
| `get_ratios` | Calculated financial ratios *(Starter/Pro features vary)* |
| `compare_symbols` | Multi-symbol normalized ratio/metrics comparison *(Starter/Pro limits vary)* |
| `get_dividends` | Dividend history and yield data *(Starter+ plan)* |
| `get_depth` | Order-book depth (bid/ask ladder, spread, imbalance) *(entitlement-gated)* |
| `get_trades` | Live trade prints / tape, newest first or one session by `date` with cursor paging *(Pro+ plan)* |
| `get_events` | AI-generated stock event summaries *(Pro+ plan)* |
| `get_historical` | Historical and intraday OHLCV (`1min` … `1mo`) |
| `get_portfolios` / `get_portfolio` | List portfolios or read one |
| `get_portfolio_summary` | Cash, holdings, and P&L for one portfolio |
| `get_portfolio_performance` | Daily equity series for one portfolio |
| `get_portfolio_transactions` | Full transaction ledger, newest first |
| `create_portfolio` | Create a portfolio *(write)* |
| `create_portfolio_transaction` | Append one transaction or an atomic batch *(write)* |
| `reverse_portfolio_transaction` | Reverse the latest transaction *(write, destructive)* |
| `set_portfolio_holdings` | Reconcile to target holdings: dry run, then apply with `plan_token` *(write, destructive)* |

## Identifier-First Contract

- Canonical inputs for quote tools are `identifier` and `identifiers`.
- Legacy aliases `symbol` and `symbols` are still accepted for compatibility.
- Prefer canonical keys in prompts, tool calls, and client templates.
- Resolution is backend/SDK-backed (names, aliases, and symbols); MCP does not maintain its own symbol map.

## When to Use MCP vs SDK

- Use **MCP** for interactive agent workflows in tools like Cursor and Claude Desktop.
- Use the **Python SDK** for scripts, automation, dashboards, alerts, backtests, and application code.

SDK repo: [sahmk-sa/sahmk-python](https://github.com/sahmk-sa/sahmk-python)

## Get Your API Key

1. Sign up at [sahmk.sa/developers](https://sahmk.sa/developers)
2. Go to Dashboard → API Keys → Create Key
3. Copy your key (starts with `shmk_live_` or `shmk_test_`)

## Market Depth Access

`get_depth` is entitlement-gated. Request realtime/depth access from the developer dashboard:

[Request realtime access](https://www.sahmk.sa/developers/dashboard/realtime-access)

## Required Environment Variables

`SAHMK_API_KEY` is required for all server runs (Claude Desktop, Cursor, and direct CLI usage).  
Set it in your MCP client `env` config or export it before running `sahmk-mcp`.

Optional: `SAHMK_BASE_URL` overrides the default public Developer API host.

## API Host

Default REST base URL is `https://api.sahmk.sa/api/v1/` (aligned with `sahmk` SDK `0.17.0`).  
`https://app.sahmk.sa/api/v1/` remains a fully supported compatibility host — set `SAHMK_BASE_URL` if you need it:

```bash
export SAHMK_BASE_URL="https://app.sahmk.sa/api/v1"
```

Path shapes are unchanged (`/api/v1/`, `/api/v2/`, `/ws/v1/`). Portal/dashboard routes (`/api/developers/*`) stay on `app.sahmk.sa` and are not used by this MCP.

## Installation

```bash
pip install sahmk-mcp
```

Requires `sahmk>=0.22.0` for current MCP-SDK compatibility (default host `api.sahmk.sa`, market depth, live trades with session recovery, events, canonical historical intervals, and portfolio tools).

## Security

- Set API keys via environment variables (`SAHMK_API_KEY`).
- Never commit keys to source control or share them in logs.
- Rotate exposed keys immediately from your Sahmk dashboard.

## Configuration

### Claude Desktop

Add to `~/Library/Application Support/Claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "sahmk": {
      "command": "sahmk-mcp",
      "env": {
        "SAHMK_API_KEY": "your_api_key"
      }
    }
  }
}
```

Optional compatibility host override (same paths on `app.sahmk.sa`):

```json
{
  "mcpServers": {
    "sahmk": {
      "command": "sahmk-mcp",
      "env": {
        "SAHMK_API_KEY": "your_api_key",
        "SAHMK_BASE_URL": "https://app.sahmk.sa/api/v1"
      }
    }
  }
}
```

### Cursor

Add to `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "sahmk": {
      "command": "sahmk-mcp",
      "env": {
        "SAHMK_API_KEY": "your_api_key"
      }
    }
  }
}
```

Optional compatibility host override:

```json
{
  "mcpServers": {
    "sahmk": {
      "command": "sahmk-mcp",
      "env": {
        "SAHMK_API_KEY": "your_api_key",
        "SAHMK_BASE_URL": "https://app.sahmk.sa/api/v1"
      }
    }
  }
}
```

### Run Directly

```bash
export SAHMK_API_KEY="your_api_key"
sahmk-mcp
```

## Tool Input Constraints

- `get_market_summary.index`: `TASI` or `NOMU` (`NOMUC` alias is accepted and normalized).
- `get_market_movers.type`: `gainers`, `losers`, `volume`, or `value`.
- `get_market_movers.limit`: integer from 1 to 50.
- `get_quote.identifier` *(preferred)*: accepts numeric symbol, Arabic/English company name, or known alias.
- `get_quote.symbol` *(legacy alias)*: accepted for backward compatibility.
- `get_quotes.identifiers` *(preferred)*: maximum 50 identifiers per request.
- `get_quotes.symbols` *(legacy alias)*: accepted for backward compatibility.
- `get_financials.symbol`: prefers exact exchange symbol; MCP attempts SDK-backed identifier resolution for names/aliases when possible.
- `get_financials.period` and `get_financials.statement_period`: if both are provided, `period` takes precedence.
- `get_financials` supports optional passthrough params: `type`, `period`, `statement_period`, `history`, `metrics`, `result`, and `include_partial`.
- `get_financials` response is statement-block focused and does not include `meta`.
- `get_ratios.symbol`: prefers exact exchange symbol; MCP attempts SDK-backed identifier resolution for names/aliases when possible.
- `get_ratios.history`: defaults to `latest`.
- `get_ratios.period`: defaults to `annual`.
- `get_ratios.metrics`: defaults to `core`.
- `compare_symbols.symbols`: list of symbols (preferred) or comma-separated string; MCP attempts SDK-backed identifier resolution for names/aliases when possible.
- `compare_symbols.metrics`: defaults to `core`.
- `get_ratios` and `compare_symbols` include minimal `meta` only: `period`, `metrics`, `warnings`.
- Analytics tools do not expose backend/internal fields such as `applied_profile`, `plan`, or source diagnostics.
- `get_dividends.symbol`: prefers exact exchange symbol; MCP attempts SDK-backed identifier resolution for names/aliases when possible.
- `get_depth.symbol`: prefers exact exchange symbol; MCP attempts SDK-backed identifier resolution for names/aliases when possible.
- `get_depth.levels`: optional integer from 1 to 20 (backend default is typically 5; entitlement may cap below the request).
- `get_trades.symbol`: prefers exact exchange symbol; MCP attempts SDK-backed identifier resolution for names/aliases when possible.
- `get_trades.limit`: optional integer from 1 to 200 (backend default is typically 50).
- `get_trades.date`: optional `YYYY-MM-DD` (Asia/Riyadh). Reads one session from the recent tape (about three days) in receive order and adds a `page` object. Without it, prints are newest first.
- `get_trades.after_seq`: optional non-negative integer; only prints with a greater `trade_seq`. Requires `date`. A filter, not a cursor.
- `get_trades.cursor`: optional `page.next_cursor` from the previous page. Requires `date`. Follow it while `page.has_more` is true.
- `get_trades.events[].side`: optional trade side, one of `buy`, `sell`, or `null`.
- `get_events.symbol`: optional exact exchange symbol filter; omit for market-wide recent events.
- `get_events.limit`: optional integer from 1 to 100.
- `get_events.events[].source`: the official announcement the event was built from, `{"name": "Saudi Exchange" | "Capital Market Authority", "url": ...}`, or `null` when there is none.
- `get_historical.symbol`: prefers exact exchange symbol; MCP attempts SDK-backed identifier resolution for names/aliases when possible.
- `companies_list.market`: `TASI` or `NOMU` (`NOMUC` alias is accepted and normalized).
- `companies_list.limit`: integer greater than 0.
- `companies_list.offset`: integer greater than or equal to 0.
- `companies_list.accumulated_losses`: `flagged`, `not_flagged`, `unknown`, `not_applicable`, or a band (`20_35`, `35_50`, `50_plus`). Each row carries `screening.accumulated_losses` with `status` and `band`; Starter and above also get `percent_of_capital`, `as_of`, and `source`. Status comes from the Saudi Exchange list of companies with accumulated losses and company disclosures: a company not on the list is `not_flagged`, and `unknown` means neither source covers it. ETFs, closed-end funds, and Sukuk are `not_applicable`.
- `get_historical.interval`: `1min`, `5min`, `15min`, `30min`, `60min`, `1d`, `1w`, or `1mo` (default `1d`). A `1w` bar is one Saudi trading week, Sunday to Thursday (Saturday to Wednesday before 30 June 2013). Legacy aliases `30m`, `60m`, and `1m` are accepted; `1m` means one month, not one minute.
- `get_historical.adjustment`: `capital` (default) is adjusted for bonus shares, stock splits, and rights issues; cash dividends are not deducted. `none` is prices as traded, with no adjustment. Same fields either way; `adjusted_close` stays the capital-adjusted close. Daily, weekly, and monthly bars only; intraday bars are as traded. The response's `adjustment` field says which prices were returned. A symbol without unadjusted prices returns HTTP 422 `UNADJUSTED_UNAVAILABLE`.
- Portfolio tools take `portfolio_id` as a positive integer from `get_portfolios`.
- `create_portfolio_transaction`: single mode needs `transaction_type` (`deposit`, `buy`, `sell`, `withdrawal`, `dividend`, `fee`) and `amount_sar`; batch mode sends `transactions` plus `batch_idempotency_key` and no single-mode fields. Entries dated before the latest `executed_at` are rejected.
- `set_portfolio_holdings`: `scope` is `full` or `partial`; `cash_policy` is `auto_fund` or `require_cash`; `dry_run` defaults to true; applying needs the dry run's `plan_token`.
- Ambiguous identifiers raise `AMBIGUOUS_IDENTIFIER` with retry guidance and candidates when available.
- Invalid identifiers and plan-gated requests return the underlying API error.

### Tool Call Examples

- Company directory search: `companies_list(search="aramco")`
- Company directory by market alias normalization: `companies_list(search="acwa", market="NOMUC")`
- Company directory pagination: `companies_list(search="bank", limit=50, offset=100)`
- Preferred single quote call: `get_quote(identifier="أرامكو")`
- Legacy single quote call: `get_quote(symbol="2222")`
- Preferred batch quote call: `get_quotes(identifiers=["سبكيم", "كيان"])`
- Legacy batch quote call: `get_quotes(symbols=["2222", "1120"])`
- Financials by exact symbol: `get_financials(symbol="1120")`
- Financial ratios defaults: `get_ratios(symbol="1120")`
- Financial ratios advanced: `get_ratios(symbol="1120", history="5y", period="quarterly", metrics="extended")`
- Compare symbols defaults: `compare_symbols(symbols=["1120", "1180", "1010"])`
- Compare symbols extended: `compare_symbols(symbols=["1120", "1180", "1010", "2222"], metrics="extended")`
- Dividends by exact symbol: `get_dividends(symbol="1120")`
- Market depth by exact symbol: `get_depth(symbol="2222")`
- Market depth with levels: `get_depth(symbol="2222", levels=10)`
- Recent trades by exact symbol: `get_trades(symbol="2222")`
- Recent trades with limit: `get_trades(symbol="2222", limit=20)`
- One session, first page: `get_trades(symbol="2222", date="2026-11-22", limit=200)`
- Next page: `get_trades(symbol="2222", date="2026-11-22", cursor="<page.next_cursor>")`
- Prints after a known sequence: `get_trades(symbol="2222", date="2026-11-22", after_seq=204505)`
- Trades event side is additive and optional: each `events[]` item may include `side` = `buy`, `sell`, or `null`.
- Recent market events: `get_events(limit=10)`
- Events for one symbol: `get_events(symbol="1120", limit=5)`
- Historical by exact symbol: `get_historical(symbol="1120", interval="1d")`
- Historical with explicit daily date range args: `get_historical(symbol="1120", from_date="2026-01-01", to_date="2026-03-31", interval="1d")`
- Intraday historical by exact symbol (plan-gated by API key): `get_historical(symbol="1120", interval="60min")`
- One-minute bars: `get_historical(symbol="2222", interval="1min")`
- Monthly bars: `get_historical(symbol="2222", interval="1mo")`
- List portfolios: `get_portfolios()`
- Portfolio P&L: `get_portfolio_summary(portfolio_id=12)`
- Record a buy: `create_portfolio_transaction(portfolio_id=12, transaction_type="buy", symbol="2222", quantity=100, unit_price_sar=26.6, amount_sar=2660, idempotency_key="buy-2222-1")`
- Preview a reconcile: `set_portfolio_holdings(portfolio_id=12, scope="partial", cash_policy="auto_fund", holdings=[{"symbol": "2222", "quantity": 100, "avg_cost_sar": 26.0}])`
- Intraday historical with explicit date range args: `get_historical(symbol="1120", from_date="2026-05-01", to_date="2026-05-31", interval="60m")`

## Company Directory / Symbol Discovery

Use `companies_list` first to reduce invalid-symbol 404s before symbol-only tools.

1. Discover candidates by name or symbol fragment:
   - `companies_list(search="aramco")`
   - `companies_list(search="2222")`
2. Optionally scope discovery by market:
   - `companies_list(search="acwa", market="NOMUC")` (`NOMUC` is normalized to `NOMU`)
3. Pick a symbol from `results`, then call:
   - `get_quote(identifier="<symbol>")`
   - `get_financials(symbol="<symbol>")`
   - `get_dividends(symbol="<symbol>")`
   - `get_historical(symbol="<symbol>")`
4. For pagination loops, increment `offset` by `limit` until you reach `total`:
   - `companies_list(search="bank", limit=100, offset=0)`
   - `companies_list(search="bank", limit=100, offset=100)`
   - continue until `offset >= total`

### MCP Guidance Examples

- User: "سعر الراجحي" -> call `get_quote(identifier="الراجحي")`.
- Follow-up: "قوائم الشركة" -> if previous result includes `resolved_instrument.symbol = "1120"`, reuse it and call `get_financials(symbol="1120")`.

## Example Prompts

- "Give me a TASI summary and market mood."
- "Give me TASI market movers by gainers."
- "Give me NOMU market movers by value."
- "Show me sector performance."
- "Compare سابك, سبكيم, and 2222 by price change and net liquidity."
- "Show me NOMU summary for today."
- "Get financials for 2222."
- "Get dividends for 2222."
- "Show me the order book / market depth for 2222."
- "Show me the latest trades for 2222."
- "What are the latest stock events?"
- "Get 1d historical data for 1120 from 2026-01-01 to 2026-03-31."
- "Tell me about الراجحي and its sector."

Note: `get_financials` and `get_dividends` require Sahmk API access on Starter or higher. If unavailable for the current key, the MCP returns the underlying API error.
Note: `get_depth` is entitlement-gated — [request access](https://www.sahmk.sa/developers/dashboard/realtime-access). `get_trades` and `get_events` require Pro+. If unavailable for the current key, the MCP surfaces the API error.
Note: historical intervals are plan-gated. Starter gets `1d`/`1w`/`1mo`; Pro adds `15min`/`30min`/`60min`; Business adds `5min`; `1min` is Enterprise where enabled. Intraday date windows are limited by plan. A valid interval outside the plan, or a range past its window, returns `403 PLAN_LIMIT`. If unavailable for the current key, the MCP surfaces the API error (for example `403 PLAN_LIMIT`).

## Release Notes

- `0.14.1`: `get_financials` description covers the full statement lines, `statement_template`, and the sign rules. No code change; the lines come from the API.
- `0.14.0`: `get_events` events carry `source`, the official Saudi Exchange or CMA announcement, or `null`. Requires `sahmk>=0.22.0`.
- `0.13.2`: `companies_list` describes accumulated-loss status from the Saudi Exchange list and company disclosures.
- `0.13.1`: `get_historical.adjustment` describes `capital` and `none` by what they mean.
- `0.13.0`: require `sahmk>=0.21.0`; `get_historical` documents the response's `adjustment` field, the 422, and that cash dividends are not removed.
- `0.12.0`: require `sahmk>=0.20.0`; `companies_list.accumulated_losses` accepts `not_applicable` (ETFs, closed-end funds, Sukuk); `get_historical` documents Saudi trading weeks for `1w`.
- `0.11.0`: require `sahmk>=0.19.0`; `companies_list` adds `accumulated_losses` (status or band filter), and rows carry `screening.accumulated_losses`.
- `0.10.0`: require `sahmk>=0.18.0`; `get_historical` adds `adjustment` (`capital` default, or `none` for prices as traded).
- `0.9.0`: require `sahmk>=0.17.0`; `get_historical` accepts the canonical intervals (`1min`, `5min`, `15min`, `30min`, `60min`, `1d`, `1w`, `1mo`) plus legacy aliases; `get_trades` adds `date`, `after_seq`, and `cursor` for session recovery and returns `trade_seq` and `page`; add the nine portfolio tools available on the hosted server.
- `0.8.1`: bump minimum `sahmk` SDK requirement to `0.16.0`.
- `0.8.0`: add optional `side` to `get_trades` events (`buy`/`sell`/`null`) with backward-compatible output for payloads that omit it.
- `0.7.0`: default public Developer API host → `api.sahmk.sa` (require `sahmk>=0.15.0`); `app.sahmk.sa` still supported via `SAHMK_BASE_URL`.
- `0.6.0`: require `sahmk>=0.14.0`; add `get_trades` for recent live trade prints (Pro+).
- `0.5.1`: document market-depth entitlement request link in the README.
- `0.5.0`: require `sahmk>=0.13.0`; add `get_depth` (order-book ladder) and `get_events` (AI event summaries, Pro+).
- `0.4.7`: remove `include_quality` from public `get_financials` tool contract, normalize equivalent Arabic-Indic/ASCII digit inputs before identifier conflict checks, and improve Glama form UX with enum selectors for stable ratio/period options.
- `0.4.6`: add SDK-backed identifier fallback for `get_company` and symbol-first tools (`get_financials`, `get_ratios`, `compare_symbols`, `get_dividends`, `get_historical`) when name/alias inputs fail direct symbol lookup.
- `0.4.5`: align to `sahmk>=0.11.0`; extend `get_historical.interval` support to `30m`/`60m`; document intraday plan-gating behavior.
- `0.4.4`: docs: clarify official distribution channels (GitHub + PyPI only)
- `0.4.3`: Align MCP output contract: no financials `meta`; analytics `meta` is limited to `period`, `metrics`, and `warnings`.
- `0.4.2`: Add SDK method-name compatibility fallback for analytics (`get_ratios`/`ratios`, `compare_symbols`/`compare`).
- `0.4.1`: Require `sahmk>=0.9.1` in package dependency and runtime version guard.
- `0.4.0`: Add analytics ratios and compare tools; enhance financials optional parameters.

## License

MIT — see [LICENSE](https://github.com/sahmk-sa/sahmk-mcp/blob/main/LICENSE)
