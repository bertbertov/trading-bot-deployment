# trading-bot-deployment

Deploy live trading bots with multi-layer signal validation, multi-broker execution, and self-healing infrastructure.

## What It Does

- Deploys trading bots across MT5 (MetaAPI), Bybit, Alpaca, and IBKR with unified execution layer
- 10-layer signal validation pipeline that filters garbage signals before any order touches the market
- LLM-powered news gate that kills trading during FOMC, CPI, NFP, and other high-impact events
- Economic calendar blackout windows with configurable buffers (default: 30min before, 15min after)
- Self-healing watchdog with WhatsApp alerts via Baileys — auto-restarts crashed bots, alerts on anomalies
- Position sizing with Kelly Criterion adjusted for regime (trending vs ranging vs volatile)
- Bracket order management with proper SL/TP for each broker's API quirks

## Real Results

| Bot | Market | Strategy | Status | Key Metric |
|-----|--------|----------|--------|------------|
| Diana | XAUUSD (MT5) | Signal follower, 10-layer validation | Live | Filters ~70% of incoming signals |
| Albert | XAUUSD (MT5) | Autonomous SMC+HMM+Raghee 34-EMA | Live | PF 2.10 on 7,700+ bars |
| GLD Bot | GLD (Alpaca) | Bracket orders, gold tracking | Live | Fixed SL direction bug (SELL brackets need limit > stop) |
| Stock Bot | US Equities (IBKR) | Warrior rules + IBKR execution | Live | Paper $1M, API port 4002 |
| Scalp Bot | BTC/ETH (Bybit) | Crypto scalping | Live | Sub-second execution |

## Architecture

```
Signal Source (Telegram / Internal Strategy)
    |
    v
[1] Symbol Validation ──> reject unknown symbols
[2] Timeframe Check ────> reject if outside trading window
[3] Direction Confidence -> reject low-confidence signals
[4] Spread Filter ──────> reject if spread > threshold
[5] Volatility Gate ────> reject if ATR outside bounds
[6] Correlation Check ──> reject if correlated position open
[7] News Blackout ──────> reject during FOMC/CPI/NFP +-buffer
[8] LLM News Gate ─────> Claude/Gemini scans headlines
[9] Position Sizing ────> Kelly Criterion * regime adjustment
[10] Execution Routing ─> MT5 / Bybit / Alpaca / IBKR
    |
    v
Order Placed (market/limit with bracket SL/TP)
    |
    v
Monitoring Loop
    |
    ├── P&L tracking (per-trade + daily)
    ├── Drawdown circuit breaker (kills bot at -3% daily)
    ├── Watchdog heartbeat (systemd + WhatsApp alerts)
    └── Auto-restart on crash (3 attempts, then alert human)
```

## Tech Stack

- **Execution**: Python, MetaAPI (MT5), ccxt (Bybit), alpaca-trade-api, ib_insync (IBKR)
- **Validation**: Custom pipeline, XGBoost regime detection, HMM state machine
- **News Gate**: Claude API / Gemini API with 4-key rotation (~60 RPM)
- **Infrastructure**: systemd services, Docker (IBKR gateway), Tailscale VPN
- **Alerts**: Baileys WhatsApp API, Telegram bot
- **Data**: SQLite for trade log, MT5 historical bars, TradingView webhooks

## Installation

```bash
# Install as Claude Code skill
claude skill install bertbertov/trading-bot-deployment

# Or clone directly
git clone https://github.com/bertbertov/trading-bot-deployment
```

## Key Lessons Learned

1. **Alpaca SL direction bug**: SELL bracket orders need `limit_price` ABOVE `stop_price`. The API silently rejects the order otherwise — no error, just nothing happens.
2. **IBKR gateway dies silently**: Docker container stays "healthy" but the TWS gateway inside disconnects. Need an application-level heartbeat, not just container health checks.
3. **MetaAPI rate limits**: Batch your position queries. One call per symbol per tick will get you throttled fast.
4. **Never trust signal sources blindly**: Even "premium" Telegram channels send garbage at 3 AM. The 10-layer filter exists because every layer has caught real bad signals in production.
5. **Systemd is better than cron for bots**: `Restart=on-failure` with `RestartSec=5` handles 99% of crash recovery. Cron-based watchdogs add unnecessary complexity.

## Related Skills

- [signal-validation-pipeline](https://github.com/bertbertov/signal-validation-pipeline) — Deep dive into the 10-layer filter
- [trading-backtesting](https://github.com/bertbertov/trading-backtesting) — XGBoost + HMM + Raghee framework
- [vps-production-ops](https://github.com/bertbertov/vps-production-ops) — systemd, watchdog, deployment patterns

## Author

**Albert Kamalov** — [LinkedIn](https://linkedin.com/in/albertkamalov) | [GitHub](https://github.com/bertbertov)
