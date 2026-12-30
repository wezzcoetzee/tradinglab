# Architecture

## Overview

TradingLab ([tradinglab.vip](https://tradinglab.vip)) is a set of crypto trading tools: an SMA crossover backtester, position-size and profit calculators, and written guides. It is a Next.js static export with no server of its own, so all computation runs in the visitor's browser.

## Topology

```mermaid
flowchart LR
    subgraph browser["Browser"]
        Pages["Pages and UI"]
        Worker["Backtest Web Worker"]
        Calc["Calculators"]
        Ticker["Price ticker"]
    end
    CSV["OHLC CSV file"] -->|"parsed and validated"| Pages
    Pages -->|"rows and strategy config"| Worker
    Worker -->|"progress and results"| Pages
    Pages -->|"form inputs"| Calc
    Pages -->|"renders in header"| Ticker
    HL["Hyperliquid API"] -->|"mid prices over WebSocket"| Ticker
    HL -->|"previous day prices over HTTP, every 5 min"| Ticker
    Pages -->|"page analytics"| GA["Google Analytics"]
    CF["Cloudflare Pages"] -->|"serves static files"| Pages
```

| Part | Job | Where |
|---|---|---|
| Pages and UI | Routes, CSV upload, strategy form, result views | [`app/`](app), [`components/`](components) |
| Backtest Web Worker | Runs every strategy configuration and ranks the results | [`lib/backtest/`](lib/backtest), started by [`hooks/use-optimization.ts`](hooks/use-optimization.ts) |
| Calculators | Position size and profit maths, independent of the backtest engine | [`lib/calculations.ts`](lib/calculations.ts) |
| Price ticker | Live prices and 24h change for a fixed list of coins | [`hooks/use-hyperliquid-prices.ts`](hooks/use-hyperliquid-prices.ts) |

## Main flow: a backtest

```mermaid
sequenceDiagram
    participant U as "User"
    participant UI as "Backtester page"
    participant H as "useOptimization"
    participant W as "Web Worker"
    U->>UI: "Choose CSV and settings"
    UI->>UI: "Parse and validate both"
    U->>H: "Run Optimization"
    H->>W: "CSV rows and strategy config"
    W->>W: "Compute every SMA (and ATR) once"
    loop "Each SMA x leverage (x ATR) config"
        W->>W: "Simulate day by day and tally stats"
        W-->>H: "Progress, every 100 configs"
    end
    W->>W: "Replay the best survivor keeping each day"
    W-->>H: "Ranked results, stats, best run, buy and hold"
    H-->>UI: "Render results"
```

The entry point of the engine is `runOptimization()` in [`lib/backtest/optimizer.ts`](lib/backtest/optimizer.ts). Cancelling terminates the worker.

## Boundaries and constraints

**Hosting**

- The build is a static export ([`next.config.ts`](next.config.ts)). API routes, server actions and request-time rendering have nowhere to run.
- A push to `main` deploys to production ([`cloudflare-pages.yml`](.github/workflows/cloudflare-pages.yml)). The workflow does not run on pull requests, so lint and tests are first run by CI after the merge.
- [`public/staticwebapp.config.json`](public/staticwebapp.config.json) is Azure Static Web Apps format, so its security headers and CSP are not applied on Cloudflare Pages, which reads a `_headers` file. Its `connect-src` does not allow Hyperliquid, so copying the CSP across as it is would break the price ticker.

**Input data**

- CSV rows are treated as daily candles, oldest first. Nothing checks or sorts the order, so a newest-first file is backtested backwards without an error.
- A file needs at least 161 rows ([`lib/types.ts`](lib/types.ts)).

**Simulation rules** ([`backtest-runner.ts`](lib/backtest/backtest-runner.ts))

- Signals and fills use the daily close: long above the SMA, short below it.
- No trade happens in the first 160 rows, and buy and hold buys on row 161 so the two compare from the same day. An SMA longer than 161 days has no value yet on that row, so it starts later than the baseline.
- Equity is margin plus cash set aside by ATR partial closes plus unrealized PnL. The run is liquidated when equity at the day's worst price (low for longs, high for shorts) reaches zero.
- PnL is linear (USD-margined) for both longs and shorts.
- An ATR stop fires at most once per position, and the day it fires takes no SMA signal. Cash it sets aside is used again at the next signal trade.

**Results**

- `stats` (total, profitable, liquidated) counts every configuration. With ATR on, `results` holds only the top 1000 survivors, so counts must not be derived from it. It is empty when every configuration is liquidated.
- Configs run in summary mode, without per-day rows. Only the best survivor has them.

## Key decisions

| Decision | Instead of | Why |
|---|---|---|
| Static export on Cloudflare Pages | A server backend | No server to run, and hosting is free |
| All indicator and backtest work in one Web Worker | Running on the main thread | The UI stays responsive, and up to 967,140 config objects are never cloned between threads |
| A single worker | Several workers with `SharedArrayBuffer` | Simpler code with acceptable speed |
| Keep the top 1000 results when ATR is on | Keeping every result | Holding them all uses too much memory in a browser tab |
