# SAHMK MCP Server

[![Official Source](https://img.shields.io/badge/Source-Official%20Only-0A66C2?style=for-the-badge)](https://github.com/sahmk-sa/sahmk-mcp)

> **Official distribution:** GitHub (`sahmk-sa/sahmk-mcp`) and PyPI (`sahmk-mcp`) only. Do not install from third-party forks.

Official [SAHMK](https://sahmk.sa/developers) MCP server. It gives AI agents such as Claude and Cursor live Saudi market data (TASI and Nomu), fundamentals, and your SAHMK portfolios, so an assistant can answer market questions in plain language.

## Two Ways to Connect

| | Hosted server | This package |
|---|---|---|
| Where it runs | SAHMK runs it at `https://mcp.sahmk.sa/mcp` | On your machine, as `sahmk-mcp` |
| Install | Nothing | `pip install sahmk-mcp` |
| Sign-in | Your SAHMK account (OAuth) in the client | `SAHMK_API_KEY` in the client config |
| Best for | Clients that accept a remote MCP URL, such as Claude and ChatGPT | Clients that launch a local command, such as Claude Desktop and Cursor, or when you want a specific API key |

Both expose the same 24 tools over the same data, and your plan decides what each tool returns either way. To use the hosted server, add `https://mcp.sahmk.sa/mcp` as a remote MCP server (connector) in your client and sign in. Setup guide: [mcp.sahmk.sa](https://mcp.sahmk.sa/). The rest of this README covers the local package.

## Tools

| Tool | Use it for |
|------|------------|
| `get_quote` | Snapshot for one stock identifier (symbol, name, or alias) |
| `get_quotes` | Compare multiple stock identifiers in one call |
| `companies_list` | Company directory/symbol discovery with pagination |
| `get_market_summary` | Summary for `TASI` or `NOMU`, and whether the market is open (uses two API requests) |
| `get_market_movers` | Top movers by `gainers`, `losers`, `volume`, or `value` |
| `get_sectors` | Sector performance snapshot |
| `get_company` | Company profile and fundamentals |
| `get_financials` | Financial statements *(Starter+ plan)* |
| `get_ratios` | Calculated financial ratios *(Starter/Pro features vary)* |
| `compare_symbols` | Multi-symbol normalized ratio/metrics comparison *(Starter/Pro limits vary)* |
| `get_dividends` | Dividend history and yield data *(Starter+ plan)* |
| `get_corporate_actions` | Completed bonus issues and share splits *(Starter+ plan)* |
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
- Names, aliases, and symbols are resolved by the SAHMK API; the server keeps no symbol map of its own.

## When to Use MCP vs SDK

- Use **MCP** for interactive agent workflows in tools like Claude and Cursor.
- Use the **Python SDK** for scripts, automation, dashboards, alerts, backtests, streaming, and application code.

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

Optional: `SAHMK_BASE_URL` overrides the REST base URL. The default is `https://api.sahmk.sa/api/v1`.

## Installation

```bash
pip install sahmk-mcp
```

Python 3.10 or newer. Installs the [`sahmk`](https://github.com/sahmk-sa/sahmk-python) SDK (`>=1.6.0`) and `fastmcp`.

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
- `get_financials.symbol`: prefers exact exchange symbol; a name or alias is resolved when possible.
- `get_financials.period` and `get_financials.statement_period`: if both are provided, `period` takes precedence.
- `get_financials` optional parameters: `type`, `period`, `statement_period`, `history`, `metrics`, `result`, and `include_partial`.
- `get_financials` returns the statement blocks and no `meta`.
- `get_ratios.symbol`: prefers exact exchange symbol; a name or alias is resolved when possible.
- `get_ratios.history`: defaults to `latest`.
- `get_ratios.period`: defaults to `annual`.
- `get_ratios.metrics`: defaults to `core`.
- `compare_symbols.symbols`: list of symbols (preferred) or comma-separated string; names and aliases are resolved when possible.
- `compare_symbols.metrics`: defaults to `core`.
- `get_ratios` and `compare_symbols` return a short `meta`: `period`, `metrics`, `warnings`.
- `get_dividends.symbol`: prefers exact exchange symbol; a name or alias is resolved when possible.
- `get_dividends.limit` / `get_dividends.offset`: history is newest announcement first, up to 50 rows a page. The response's `total` and `has_more` say whether another page follows at `offset + limit`.
- `get_corporate_actions.symbol`: prefers exact exchange symbol; a name or alias is resolved when possible.
- `get_corporate_actions.action_type`: optional `BONUS_ISSUE` or `SHARE_SPLIT`. Rights issues, capital reductions, reverse splits, and cash dividends are not included.
- `get_depth.symbol`: prefers exact exchange symbol; a name or alias is resolved when possible.
- `get_depth.levels`: optional integer from 1 to 20 (default 5; your entitlement may cap below the request).
- `get_trades.symbol`: prefers exact exchange symbol; a name or alias is resolved when possible.
- `get_trades.limit`: optional integer from 1 to 200 (default 50).
- `get_trades.date`: optional `YYYY-MM-DD` (Asia/Riyadh). Reads one session from the recent tape (about three days) in receive order and adds a `page` object. Without it, prints are newest first.
- `get_trades.after_seq`: optional non-negative integer; only prints with a greater `trade_seq`. Requires `date`. A filter, not a cursor.
- `get_trades.cursor`: optional `page.next_cursor` from the previous page. Requires `date`. Follow it while `page.has_more` is true.
- `get_trades.events[].side`: optional trade side, one of `buy`, `sell`, or `null`.
- `get_events.symbol`: optional exact exchange symbol filter; omit for market-wide recent events.
- `get_events.limit`: optional integer from 1 to 100.
- `get_events.events[].source`: the official announcement the event was built from, `{"name": "Saudi Exchange" | "Capital Market Authority", "url": ...}`, or `null` when there is none.
- `get_historical.symbol`: prefers exact exchange symbol; a name or alias is resolved when possible.
- `companies_list.market`: `TASI` or `NOMU` (`NOMUC` alias is accepted and normalized).
- `companies_list.limit`: integer greater than 0.
- `companies_list.offset`: integer greater than or equal to 0.
- `companies_list.accumulated_losses`: `flagged`, `not_flagged`, `unknown`, `not_applicable`, or a band (`20_35`, `35_50`, `50_plus`). Each row carries `screening.accumulated_losses` with `status` and `band`; Starter and above also get `percent_of_capital`, `as_of`, and `source`. Status comes from the Saudi Exchange list of companies with accumulated losses and company disclosures: a company not on the list is `not_flagged`, and `unknown` means neither source covers it. ETFs, closed-end funds, and Sukuk are `not_applicable`.
- `get_historical.interval`: `1min`, `5min`, `15min`, `30min`, `60min`, `1d`, `1w`, or `1mo` (default `1d`). A `1w` bar is one Saudi trading week, Sunday to Thursday (Saturday to Wednesday before 30 June 2013). Legacy aliases `30m`, `60m`, and `1m` are accepted; `1m` means one month, not one minute.
- `get_historical.adjustment`: `capital` (default) is adjusted for bonus shares, stock splits, and rights issues; cash dividends are not deducted. `none` is prices as traded, with no adjustment. Same fields either way; `adjusted_close` stays the capital-adjusted close. Daily, weekly, and monthly bars only; intraday bars are as traded. The response's `adjustment` field says which prices were returned. A symbol without unadjusted prices returns HTTP 422 `UNADJUSTED_UNAVAILABLE`.
- `get_historical.limit` / `get_historical.offset`: bars come oldest first, 500 a call by default and up to 2000. When `has_more` is true the latest bars are missing, and the result starts with a `note` giving the next `offset`.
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
- Bonus issues and splits: `get_corporate_actions(symbol="1010")`
- Market depth by exact symbol: `get_depth(symbol="2222")`
- Market depth with levels: `get_depth(symbol="2222", levels=10)`
- Recent trades by exact symbol: `get_trades(symbol="2222")`
- Recent trades with limit: `get_trades(symbol="2222", limit=20)`
- One session, first page: `get_trades(symbol="2222", date="2026-11-22", limit=200)`
- Next page: `get_trades(symbol="2222", date="2026-11-22", cursor="<page.next_cursor>")`
- Prints after a known sequence: `get_trades(symbol="2222", date="2026-11-22", after_seq=204505)`
- Each trades `events[]` item may carry `side`: `buy`, `sell`, or `null`.
- Recent market events: `get_events(limit=10)`
- Events for one symbol: `get_events(symbol="1120", limit=5)`
- Historical by exact symbol: `get_historical(symbol="1120", interval="1d")`
- Historical with explicit daily date range args: `get_historical(symbol="1120", from_date="2026-01-01", to_date="2026-03-31", interval="1d")`
- Next page of a long range: `get_historical(symbol="1120", from_date="2022-01-01", offset=500)`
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

## Changelog

See [CHANGELOG.md](https://github.com/sahmk-sa/sahmk-mcp/blob/main/CHANGELOG.md).

## License

MIT — see [LICENSE](https://github.com/sahmk-sa/sahmk-mcp/blob/main/LICENSE)
