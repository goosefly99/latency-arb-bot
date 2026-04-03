# AGENTS.md — Cross-Exchange Latency Arbitrage Bot

## Overview
A production-ready Python bot that exploits the structural pricing lag between Binance spot prices and Polymarket CLOB contract odds. It monitors Binance WebSocket streams at sub-50ms latency, detects divergences from implied fair value, and executes trades against stale Polymarket pricing before the orderbook reprices.

## Tech Stack
- Python 3.11+ with asyncio
- asyncio for event loop and coroutine management
- websockets for Binance WebSocket price feed
- aiohttp for Polymarket CLOB REST API and Telegram Bot API
- pydantic for data validation, settings, and message types
- py-clob-client (official Polymarket CLOB client with OrderBuilder, L1/L2 auth helpers)
- eth-account for Ethereum EIP-712 typed data signing
- web3.py for Polygon network interaction
- python-dotenv for environment variable / secrets loading
- PyYAML for config.yaml parsing
- structlog for structured JSON logging
- numpy / scipy for numerical computations and model calibration
- pytest + pytest-asyncio for async unit and integration tests
- USDC on Polygon for trading capital

## Architecture
- **BinancePriceFeed** — Async WebSocket client streaming real-time BTC/ETH prices from Binance with rolling momentum calculation
- **PolymarketContractScanner** — Monitors active short-duration UP/DOWN contracts via Gamma API discovery and CLOB WebSocket orderbook updates
- **DivergenceDetector** — Core signal engine comparing CEX-derived fair probability against Polymarket implied probability using a calibrated logistic model
- **KellyPositionSizer** — Computes optimal position size using fractional Kelly criterion with layered caps
- **ExecutionEngine** — Handles order construction, EIP-712 signing, CLOB submission, and fill tracking with L2 HMAC-SHA256 auth
- **RiskManager** — Central risk control enforcing per-trade limits, daily loss limits, concurrent position limits, and the -40% drawdown kill switch
- **AlertService** — Real-time Telegram notifications for trades, risk events, and daily summaries
- **TradeLogger** — Structured JSON-lines logging for signals, trades, risk events, and performance metrics
- **BotOrchestrator** — Top-level coordinator managing component lifecycle, async pipeline wiring, paper/live mode, and graceful shutdown

## Conventions
- All source code in `src/` with absolute imports
- Tests in `tests/` mirroring src/ structure
- Config loaded from `config.yaml` via Pydantic Settings
- Async-first: all I/O operations use asyncio
- Logging via structlog
- Type hints required on all public functions
- Environment variables for secrets (POLYMARKET_PRIVATE_KEY, POLYMARKET_API_KEY, POLYMARKET_SECRET, POLYMARKET_PASSPHRASE, BINANCE_API_KEY, TELEGRAM_BOT_TOKEN, TELEGRAM_CHAT_ID)

## Directory Structure
```
src/
  feeds/          # BinancePriceFeed, PolymarketContractScanner
  detection/      # DivergenceDetector, probability models
  execution/      # ExecutionEngine, order management, EIP-712 signing
  risk/           # RiskManager, KellyPositionSizer, kill switches
  orchestrator/   # BotOrchestrator, AlertService, TradeLogger, health checks
  config/         # Configuration loading, validation
tests/
config.yaml
```
