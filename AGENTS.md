# AGENTS.md

## Project Overview

TradingLab is a client-side crypto trading strategy backtester. Static Next.js export deployed to Cloudflare Pages. No backend, no database, no auth.

**Live:** https://tradinglab.vip

## Commands

```bash
bun dev          # Start dev server (localhost:3000)
bun run build    # Production build (runs prebuild: test + lint first)
bun run lint     # ESLint
bun test         # Bun test runner with happy-dom
bun test <file>  # Single test file
```

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 16 (App Router, static export) |
| Language | TypeScript 5 (strict mode) |
| Runtime | Bun |
| UI | React 19, ShadCN (new-york style), Radix UI |
| Styling | Tailwind CSS 4, CSS variables for theming |
| Charts | Recharts |
| CSV Parsing | PapaParse |
| Live Prices | Hyperliquid SDK (`@nktkas/hyperliquid`) WebSocket |
| Testing | Bun test runner, Testing Library, happy-dom |
| CI/CD | GitHub Actions → Cloudflare Pages |

## Architecture Quick Reference

See [ARCHITECTURE.md](ARCHITECTURE.md) for the system's shape, constraints and key decisions.

```
app/                    # Multi-page app
app/page.tsx            # Home → landing page linking to the tools
app/backtester/         # Backtester route → <Backtester />
app/calculator/position-size/  # Position size calculator
app/calculator/profit/  # Profit calculator
app/guides/             # Trading guides index
components/             # Feature components + ui/ (ShadCN primitives)
components/calculators/ # Calculator feature components
hooks/                  # use-optimization (Web Worker), use-hyperliquid-prices, use-pagination
lib/                    # Validators, formatters, utilities
lib/calculations.ts     # Position size and profit calculation logic
lib/backtest/           # Core engine: runner, position manager, calculators
lib/backtest/optimization.worker.ts  # Web Worker for parallel backtest execution
```

**Data flow:** CSV Upload → Validate → Configure Strategy → Web Worker runs all parameter combos → Ranked results displayed (top 1000 only when ATR is on)

## Agent Roles

| Agent | Boundary |
|-------|----------|
| `clean-code-engineer` | Feature work, refactoring. Read ARCHITECTURE first. |
| `test-architect` | Test coverage. Colocated test files, Bun runner, happy-dom. |
| `codebase-search` | Cross-module exploration. Start from this file's directory map. |
| `tech-docs-writer` | Documentation. Follow the existing root docs. |

## Constraints

- **No backend.** Everything runs client-side. No API routes, no server functions.
- **No database.** No Prisma, no migrations. Data is ephemeral (CSV uploaded per session).
- **No auth.** No user accounts. Add no cookies of our own (theme preference is in localStorage); Google Analytics in `app/layout.tsx` sets its own.
- **Static export.** `next.config.ts` has `output: 'export'`. No SSR, no ISR.
- **Bun only.** No npm/yarn. Use `bun install`, `bun run`, `bunx`.
- **Prebuild gate.** `bun run build` runs `bun test && eslint` before building. Both must pass.
