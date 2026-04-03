# Cross-Exchange Latency Arbitrage Bot — Development Roadmap

## Status Overview
| Status | Count |
|--------|-------|
| Not Started | 49 |
| In Progress | 0 |
| Done | 0 |

## Phase 1: Core Infrastructure and Price Feed
Establish the async foundation, configuration system, and Binance WebSocket price feed. This phase produces a running process that connects to Binance, streams live BTC/ETH prices, calculates rolling momentum, and logs all data — validating the critical sub-50ms latency requirement before building downstream components.

| # | Item | Status | Depends On | Target Files |
|---|------|--------|------------|-------------|
| 1.1 | Set up Python project structure: pyproject.toml with dependencies, src/ package layout, config.yaml schema | Not Started | — | pyproject.toml, src/, config.yaml |
| 1.2 | Implement config loader: read config.yaml for strategy params (threshold, kelly_fraction, risk_limits, momentum_model.k_btc, momentum_model.k_eth) and .env for secrets | Not Started | 1.1 | src/config/ |
| 1.3 | Implement BinancePriceFeed: async WebSocket client, connect to Binance miniTicker stream, parse JSON, maintain rolling deque of (timestamp_ms, price) for last 60 seconds | Not Started | 1.2 | src/feeds/binance_feed.py |
| 1.4 | Implement momentum calculator: compute 30s, 60s, 120s, 300s percentage changes from rolling price window | Not Started | 1.3 | src/feeds/binance_feed.py |
| 1.5 | Implement WebSocket reconnection: exponential backoff (1s, 2s, 4s, max 30s), connection health monitoring via ping/pong | Not Started | 1.3 | src/feeds/binance_feed.py |
| 1.6 | Implement TradeLogger foundation: structured JSON lines logging to rotating files with configurable rotation size | Not Started | 1.1 | src/orchestrator/trade_logger.py |
| 1.7 | Implement BotOrchestrator skeleton: asyncio.run() entry point, signal handlers for SIGINT/SIGTERM, component lifecycle management | Not Started | 1.2 | src/orchestrator/bot.py |
| 1.8 | Write latency benchmark: measure and log time from Binance server timestamp to local PriceUpdate emission, verify <50ms | Not Started | 1.3 | tests/test_latency.py |

## Phase 2: Polymarket Integration and Divergence Detection
Add Polymarket CLOB API integration for contract discovery and orderbook monitoring. Implement the divergence detection engine with the momentum-to-probability model. This phase produces trade signals without executing them — pure signal generation for validation.

| # | Item | Status | Depends On | Target Files |
|---|------|--------|------------|-------------|
| 2.1 | Implement PolymarketContractScanner: discover active crypto UP/DOWN contracts via Gamma API with tag/active/end_date filtering | Not Started | 1.2 | src/feeds/polymarket_scanner.py |
| 2.2 | Implement orderbook fetcher: initial snapshot via CLOB API /book, then subscribe to Polymarket WebSocket for live updates. Parse bids/asks, compute best bid/ask and implied probability | Not Started | 2.1 | src/feeds/polymarket_scanner.py |
| 2.3 | Implement contract lifecycle tracking: detect new contracts, track time_remaining_s, flag contracts approaching expiry (<60s remaining) | Not Started | 2.1 | src/feeds/polymarket_scanner.py |
| 2.4 | Implement liquidity filter: compute total depth in USDC from orderbook, reject contracts with depth < $50,000 | Not Started | 2.2 | src/feeds/polymarket_scanner.py |
| 2.5 | Implement DivergenceDetector: consume PriceUpdate and ContractUpdate queues, compute p_fair using logistic momentum model | Not Started | 1.3, 2.2 | src/detection/divergence.py |
| 2.6 | Calibrate momentum_to_probability model: p = 1 / (1 + exp(-k * momentum_pct * sqrt(time_remaining / 60))), initial k=15 | Not Started | 2.5 | src/detection/probability.py |
| 2.7 | Implement signal cooldown: suppress duplicate signals for same contract within 2-second window | Not Started | 2.5 | src/detection/divergence.py |
| 2.8 | Implement signal logging: log every divergence calculation (both above and below threshold) for model calibration | Not Started | 2.5, 1.6 | src/detection/divergence.py |
| 2.9 | Add paper mode signal tracking: record hypothetical entry and compare against resolution to compute theoretical win rate | Not Started | 2.5 | src/detection/divergence.py |

## Phase 3: Position Sizing and Risk Management
Implement the fractional Kelly position sizer and the full risk management suite including the -40% kill switch. This is the most critical phase — the Claude vs OpenClaw experiment proved that risk management quality is the primary determinant of survival and profitability.

| # | Item | Status | Depends On | Target Files |
|---|------|--------|------------|-------------|
| 3.1 | Implement KellyPositionSizer: full Kelly formula f* = (bp - q) / b for binary contracts, apply fractional multiplier (default 0.25) | Not Started | 2.5 | src/risk/kelly.py |
| 3.2 | Implement position cap logic: min(kelly_size, 8% of portfolio, 50% of orderbook depth, max_position_usdc) | Not Started | 3.1 | src/risk/kelly.py |
| 3.3 | Implement conservative mode: 0.5% capital per trade cap | Not Started | 3.1 | src/risk/kelly.py |
| 3.4 | Implement RiskManager: track portfolio state (capital, high_water_mark, drawdown, daily_pnl, open_positions, win_rate) | Not Started | 1.2 | src/risk/manager.py |
| 3.5 | Implement kill switch: if drawdown >= 40%, set is_killed = true, emit KillSwitchActivated, prevent all further trading | Not Started | 3.4 | src/risk/manager.py |
| 3.6 | Implement daily loss limit: track daily_realized_loss, halt trading when >= daily_loss_limit_pct of starting capital | Not Started | 3.4 | src/risk/manager.py |
| 3.7 | Implement concurrent position limit: max 5 simultaneous open positions | Not Started | 3.4 | src/risk/manager.py |
| 3.8 | Implement cost-averaging fallback (EXPERIMENTAL, disabled by default): for positions in loss, allow averaging down with entries below 35 cents, exit at break-even | Not Started | 3.4 | src/risk/cost_averaging.py |
| 3.9 | Implement state persistence: write PortfolioState to portfolio_state.json every 60 seconds, load on startup for crash recovery | Not Started | 3.4 | src/risk/manager.py |
| 3.10 | Implement daily limit reset: schedule reset_daily_limits() at UTC midnight via asyncio | Not Started | 3.6 | src/risk/manager.py |
| 3.11 | Write risk unit tests: verify kill switch triggers at exactly -40%, daily limit halts trading, position caps enforced | Not Started | 3.4, 3.5, 3.6 | tests/test_risk.py |

## Phase 4: Execution Engine and Paper Trading Validation
Build the order execution pipeline with EIP-712 signature support and Polymarket CLOB submission. Run the complete system in paper mode for at least one week (200+ trades) to validate end-to-end performance before live deployment.

| # | Item | Status | Depends On | Target Files |
|---|------|--------|------------|-------------|
| 4.1 | Implement ExecutionEngine: construct CLOB order payload using py-clob-client OrderBuilder with camelCase fields | Not Started | 3.1, 3.4 | src/execution/engine.py |
| 4.2 | Implement EIP-712 order signing: build typed data structure per Polymarket CLOB spec, sign with eth_account library | Not Started | 4.1 | src/execution/signing.py |
| 4.3 | Implement order submission: POST to CLOB API /order endpoint with signed payload, parse response for order_id and status | Not Started | 4.2 | src/execution/engine.py |
| 4.4 | Implement order lifecycle tracking: poll order status (PENDING -> LIVE -> MATCHED), timeout and cancel after 2 seconds if unfilled | Not Started | 4.3 | src/execution/engine.py |
| 4.5 | Implement fill detection and reporting: emit FillEvent with exact fill price, size, fees, and full latency breakdown | Not Started | 4.4 | src/execution/engine.py |
| 4.6 | Implement cancel_all(): iterate open orders and cancel each, used by kill switch and graceful shutdown | Not Started | 4.3 | src/execution/engine.py |
| 4.7 | Implement paper mode in ExecutionEngine: simulate fills at current best ask without submitting real orders | Not Started | 4.1 | src/execution/engine.py |
| 4.8 | Wire complete pipeline in BotOrchestrator: PriceFeed -> DivergenceDetector -> KellySizer -> RiskCheck -> ExecutionEngine -> RiskUpdate + AlertService | Not Started | 4.1, 3.4, 2.5 | src/orchestrator/bot.py |
| 4.9 | Implement AlertService: Telegram Bot API integration for trade fills, risk alerts, and daily summaries | Not Started | 1.2 | src/orchestrator/alerts.py |
| 4.10 | Run paper trading validation: operate for minimum 7 days, collect 200+ completed trades, compute win rate, average edge, average latency, max drawdown | Not Started | 4.8 | — |
| 4.11 | Document paper trading results and compare against 0x8dxd benchmarks (target: >70% win rate, sub-100ms latency) | Not Started | 4.10 | — |

## Phase 5: Live Deployment, Monitoring, and Scaling
Transition from paper to live trading with graduated position sizes. Establish monitoring, operational procedures, and scaling guidelines. Start with $1-5 per trade and scale only on evidence of live/paper convergence.

| # | Item | Status | Depends On | Target Files |
|---|------|--------|------------|-------------|
| 5.1 | Implement live/paper mode switch in config.yaml with explicit confirmation required for live mode | Not Started | 4.8 | src/config/, config.yaml |
| 5.2 | Deploy with minimal position sizes: start at $1-5 USDC per trade regardless of Kelly recommendation | Not Started | 5.1 | src/risk/kelly.py |
| 5.3 | Monitor first 50 live trades: compare fill prices, win rate, and latency against paper mode baselines | Not Started | 5.2 | — |
| 5.4 | Implement performance dashboard: real-time CLI display showing current positions, PnL, win rate, latency, drawdown, kill switch status | Not Started | 4.8 | src/orchestrator/dashboard.py |
| 5.5 | Implement graduated scaling protocol: if live win rate within 5% of paper win rate after 50 trades, double position size; repeat weekly | Not Started | 5.3 | src/risk/kelly.py |
| 5.6 | Configure systemd/pm2 process management for unattended operation with auto-restart on crash | Not Started | 5.1 | — |
| 5.7 | Implement health check endpoint: HTTP server on localhost exposing /health with component status for external monitoring | Not Started | 4.8 | src/orchestrator/health.py |
| 5.8 | Document operational runbook: daily checks, configuration changes, emergency procedures, kill switch manual override | Not Started | 5.1 | — |
| 5.9 | Implement edge compression monitoring: track average divergence window duration over time, alert when average drops below 1.5 seconds | Not Started | 2.5 | src/detection/divergence.py |
| 5.10 | Plan strategy evolution: when latency arb edge compresses below profitability threshold, evaluate oracle arb or market making as next strategies | Not Started | 5.9 | — |
