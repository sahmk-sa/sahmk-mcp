# Changelog

All notable changes to the `sahmk-mcp` server are documented in this file.

## Unreleased

## 1.5.0

- `get_market_summary` also returns `market_status`: whether the market is open, the current session, and when it next opens and closes, the same as the hosted server. This uses one more API request per call.
- Requires `sahmk` 1.6.0 or later (`market_status()`).

## 1.4.0

- `get_historical` takes `limit` and `offset`. Bars come oldest first, 500 per call by default, so a longer range was missing its latest bars with no way to page to them. The result now starts with a `note` that says where the bars stop and how to continue, the same as the hosted server.
- New tool `get_corporate_actions`: completed bonus issues and share splits, with the share counts before and after (Starter and above).
- Portfolio, `get_ratios` and `compare_symbols` descriptions match the hosted server: record a deposit before a buy, preview holdings before applying, confirm before changing anything, and which ratio options need Pro.
- `get_company` and `companies_list` describe `delisted_on` as the last session listed, not the last traded.
- Requires `sahmk` 1.4.0 or later (`corporate_actions()`).

## 1.3.0

- `companies_list` takes `include_inactive` (Starter and above) to also list delisted and transferred symbols, and every result carries `listing_date`, `market_listing_date`, `delisted_on`, `inactive_reason` and `related_symbols`.
- `get_company` documents the same listing fields, which every plan gets.
- Requires `sahmk` 1.3.0 or later (`companies(include_inactive=...)`).

## 1.2.0

- `get_quote`, `get_quotes`, `get_market_summary`, `get_market_movers`, `get_sectors`, `get_company` and `get_historical` take an optional `data_mode` (`realtime` or `delayed`). `delayed` returns 15-minute delayed prices on any plan; on `get_historical` it applies to intraday intervals and returns only bars that closed at least 15 minutes ago.
- Requires `sahmk` 1.2.0 or later.

## 1.1.0

- `get_dividends` takes `limit` and `offset` and returns `total` and `has_more`, to page through histories longer than 50 rows.
- Requires `sahmk` 1.1.0 or later.

## 1.0.0

First stable release. From 1.0 tool names and inputs follow semantic versioning: breaking
changes only arrive in a new major version.

- Every tool carries a display title and read-only, idempotent and destructive hints, the same as the hosted server. Before, only the portfolio tools did.
- README covers the hosted server at `https://mcp.sahmk.sa/mcp` and when to use it.
- Tool descriptions state defaults and accepted values directly.
- The runtime `sahmk` version check now matches the package requirement (`sahmk>=0.22.0`).
- PyPI classifier updated from "4 - Beta" to "5 - Production/Stable".
- `set_portfolio_holdings` and batch `create_portfolio_transaction` accept Arabic-Indic digits in `symbol` (`٢٢٢٢`), as single transactions already did. Thanks to @hajuanas92-code.
- `get_market_summary`, `get_market_movers` and `get_sectors` reject an unknown `index` before calling the API.

## 0.14.1

- `get_financials` description covers the full statement lines, `statement_template`, and the sign rules. No code change; the lines come from the API.

## 0.14.0

- `get_events` events carry `source`, the official Saudi Exchange or CMA announcement, or `null`. Requires `sahmk>=0.22.0`.

## 0.13.2

- `companies_list` describes accumulated-loss status from the Saudi Exchange list and company disclosures.

## 0.13.1

- `get_historical.adjustment` describes `capital` and `none` by what they mean.

## 0.13.0

- Require `sahmk>=0.21.0`; `get_historical` documents the response's `adjustment` field, the 422, and that cash dividends are not removed.

## 0.12.0

- Require `sahmk>=0.20.0`; `companies_list.accumulated_losses` accepts `not_applicable` (ETFs, closed-end funds, Sukuk); `get_historical` documents Saudi trading weeks for `1w`.

## 0.11.0

- Require `sahmk>=0.19.0`; `companies_list` adds `accumulated_losses` (status or band filter), and rows carry `screening.accumulated_losses`.

## 0.10.0

- Require `sahmk>=0.18.0`; `get_historical` adds `adjustment` (`capital` default, or `none` for prices as traded).

## 0.9.0

- Require `sahmk>=0.17.0`; `get_historical` accepts the canonical intervals (`1min`, `5min`, `15min`, `30min`, `60min`, `1d`, `1w`, `1mo`) plus legacy aliases; `get_trades` adds `date`, `after_seq`, and `cursor` for session recovery and returns `trade_seq` and `page`; add the nine portfolio tools.

## 0.8.1

- Require `sahmk>=0.16.0`.

## 0.8.0

- `get_trades` events carry an optional `side` (`buy`, `sell` or `null`).

## 0.7.0

- Default API host is `api.sahmk.sa` (require `sahmk>=0.15.0`); set `SAHMK_BASE_URL` to use another host.

## 0.6.0

- Require `sahmk>=0.14.0`; add `get_trades` for recent live trade prints (Pro+).

## 0.5.1

- Document market-depth entitlement request link in the README.

## 0.5.0

- Require `sahmk>=0.13.0`; add `get_depth` (order-book ladder) and `get_events` (AI event summaries, Pro+).

## 0.4.7

- `get_financials` no longer takes `include_quality`. Arabic-Indic and ASCII digits are treated as the same symbol. Ratio and period options are enums.

## 0.4.6

- `get_company`, `get_financials`, `get_ratios`, `compare_symbols`, `get_dividends` and `get_historical` resolve a company name or alias when it is not a symbol.

## 0.4.5

- Require `sahmk>=0.11.0`; `get_historical.interval` accepts `30m` and `60m`; intraday intervals depend on the plan.

## 0.4.4

- README states the official distribution channels (GitHub and PyPI).

## 0.4.3

- `get_financials` returns no `meta`; `get_ratios` and `compare_symbols` return a short `meta` with `period`, `metrics` and `warnings`.

## 0.4.2

- `get_ratios` and `compare_symbols` work with both the older and newer `sahmk` method names.

## 0.4.1

- Require `sahmk>=0.9.1`.

## 0.4.0

- Add `get_ratios` and `compare_symbols`; `get_financials` takes optional parameters.
