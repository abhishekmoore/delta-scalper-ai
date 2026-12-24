# Delta Scalper AI

Standalone multi-agent-assisted Delta Exchange futures scalping service.

> **Safety status:** Shadow mode only. This scaffold does not place, amend, or cancel orders. Live trading is intentionally disabled. Execution requires a separately reviewed implementation with account reconciliation, exchange-side protective orders, and testnet validation.

## Architecture

Six decision-support agents feed a deterministic risk gate:

1. **Scout** — market availability, liquidity and spread checks.
2. **News** — news context interface; currently reports unavailable rather than inventing headlines.
3. **Sentiment** — price-action proxy only; not social-media sentiment.
4. **Charts** — EMA regime, ATR and short-timeframe breakout context.
5. **Risk** — deterministic eligibility checks.
6. **Decision** — emits a shadow LONG/SHORT/FLAT decision with reasons.

A deterministic execution/position manager is deliberately not implemented in this phase. LLM outputs are never trusted to size or route orders.

## Safety invariants

- `TRADING_MODE=SHADOW` only.
- `LIVE_ORDERS_ENABLED=false` only.
- Isolated margin is required in configuration.
- Maximum one open position is the configured ceiling.
- Maximum risk per entry: 1% of equity.
- Maximum margin allocation: 5% of equity.
- Default leverage 3x; hard cap 5x.
- BTCUSD and ETHUSD are excluded by default.
- Missing equity, unverified margin mode, stale data, an existing position, or invalid stop/target rejects a candidate.

These are guardrails for a future reviewed execution path, not a guarantee against exchange, network, or market risk.

## Requirements

- Node.js 20+
- npm

## Setup

```bash
npm install
cp .env.example .env
# Edit .env locally. Never commit it.
npm run typecheck
npm test
npm run build
npm start
```

The service defaults to shadow mode and starts without credentials for public market-data analysis. Account-authenticated endpoints are not yet wired to the risk pipeline; consequently the current evaluator rejects entries until equity and isolated-margin verification are implemented.

## HTTP endpoints

- `GET /health` — process and safety-mode status.
- `GET /reports/latest` — latest shadow evaluation.
- `POST /control/start` — begin market scanning.
- `POST /control/stop` — stop market scanning.

**Do not expose control routes publicly.** Put the service behind a firewall and authenticated reverse proxy before remote access. Initial control endpoints are unauthenticated and intended only for localhost/private-network use.

## Deployment

The example systemd unit expects the project at `/opt/delta-scalper-ai`. Keep its `.env` file owner-readable only, use a dedicated Linux user, and restrict network access. Never commit API secrets.

## Current phase limitations

- No order placement, order cancellation, leverage changes, or margin changes.
- No live account equity/position/order reconciliation.
- No exchange-side stop-loss or take-profit placement/verification.
- News and social sentiment integrations are placeholders.
- SQLite lock storage is a scaffold; it is not yet coupled to exchange position lifecycle.
- Not production-ready until typecheck, tests, build, shadow soak, testnet execution, and operational recovery tests pass.

## License

Private project unless the repository owner chooses otherwise.
