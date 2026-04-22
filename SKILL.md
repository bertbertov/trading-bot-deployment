---
name: trading-bot-deployment
description: Deploy live trading bots with 10-layer signal validation, multi-broker execution (MT5/Bybit/Alpaca/IBKR), LLM news gate, and self-healing watchdog infrastructure.
---

# Trading Bot Deployment

You are an expert in deploying production trading bots across multiple brokers with robust validation, monitoring, and self-healing infrastructure.

## Core Architecture

Every trading bot follows this pipeline:

```
Signal Source -> Validation Pipeline -> Execution Engine -> Monitoring -> Watchdog
```

### Signal Sources

Bots receive signals from one of:
- **Telegram channels**: Parse with telethon/pyrogram, extract symbol/direction/SL/TP using regex + LLM fallback
- **Internal strategy**: Code generates signals directly (SMC, HMM, indicator-based)
- **TradingView webhooks**: FastAPI endpoint receives JSON alerts

### 10-Layer Validation Pipeline

Every signal passes through ALL layers before execution. Any layer can reject.

```python
VALIDATION_LAYERS = [
    SymbolValidator,       # 1. Is this a tradeable symbol on our broker?
    TimeframeValidator,    # 2. Are we in trading hours? (no overnight for stocks)
    DirectionConfidence,   # 3. Does signal confidence exceed threshold?
    SpreadFilter,          # 4. Is current spread acceptable? (gold: <30 points)
    VolatilityGate,        # 5. Is ATR within bounds? (not too low, not too high)
    CorrelationCheck,      # 6. Do we already have a correlated position?
    NewsBlackout,          # 7. Is there a high-impact event within buffer window?
    LLMNewsGate,           # 8. Does LLM analysis of current headlines confirm safe?
    PositionSizer,         # 9. Calculate lot size (Kelly * regime adjustment)
    ExecutionRouter,       # 10. Route to correct broker API
]

async def validate_signal(signal: Signal) -> ValidationResult:
    for layer in VALIDATION_LAYERS:
        result = await layer.validate(signal)
        if not result.passed:
            log.info(f"Signal rejected at layer {layer.name}: {result.reason}")
            return ValidationResult(passed=False, rejected_by=layer.name)
    return ValidationResult(passed=True, position_size=result.lot_size)
```

### Broker Execution Patterns

#### MT5 via MetaAPI
```python
# MetaAPI connection — use RPC API, not streaming
api = MetaApi(token)
account = await api.metatrader_account_api.get_account(account_id)
connection = account.get_rpc_connection()
await connection.connect()
await connection.wait_synchronized()

# Place order with SL/TP
result = await connection.create_market_buy_order(
    symbol='XAUUSD',
    volume=0.01,
    stop_loss=sl_price,
    take_profit=tp_price,
    comment='diana_signal_123'
)
```

#### Alpaca Bracket Orders
```python
# CRITICAL: For SELL orders, limit_price must be ABOVE stop_price
# The API silently fails if this is wrong — no error returned
api.submit_order(
    symbol='GLD',
    qty=qty,
    side='sell',
    type='market',
    time_in_force='day',
    order_class='bracket',
    take_profit={'limit_price': tp_price},   # Below entry for sell
    stop_loss={
        'stop_price': sl_price,              # Above entry for sell
        'limit_price': sl_price + 0.50       # MUST be above stop_price
    }
)
```

#### IBKR via ib_insync
```python
# IBKR runs in Docker container, API on localhost:4002
ib = IB()
await ib.connectAsync('127.0.0.1', 4002, clientId=1)

contract = Stock('AAPL', 'SMART', 'USD')
await ib.qualifyContractsAsync(contract)

order = MarketOrder('BUY', quantity)
trade = ib.placeOrder(contract, order)
```

#### Bybit via ccxt
```python
exchange = ccxt.bybit({
    'apiKey': key,
    'secret': secret,
    'options': {'defaultType': 'linear'}  # USDT perpetuals
})

order = await exchange.create_market_order(
    symbol='BTC/USDT:USDT',
    side='buy',
    amount=amount,
    params={'stopLoss': {'triggerPrice': sl}, 'takeProfit': {'triggerPrice': tp}}
)
```

### News Blackout Calendar

```python
HIGH_IMPACT_EVENTS = {
    'FOMC': {'buffer_before': 60, 'buffer_after': 30},  # minutes
    'CPI': {'buffer_before': 30, 'buffer_after': 15},
    'NFP': {'buffer_before': 30, 'buffer_after': 15},
    'GDP': {'buffer_before': 15, 'buffer_after': 10},
    'PMI': {'buffer_before': 15, 'buffer_after': 10},
}

async def check_news_blackout(symbol: str) -> bool:
    """Returns True if we're in a blackout window."""
    events = await fetch_economic_calendar()  # ForexFactory or Investing.com
    now = datetime.utcnow()
    for event in events:
        if event.impact == 'high' and event.currency in get_currencies(symbol):
            config = HIGH_IMPACT_EVENTS.get(event.name, {'buffer_before': 15, 'buffer_after': 10})
            start = event.time - timedelta(minutes=config['buffer_before'])
            end = event.time + timedelta(minutes=config['buffer_after'])
            if start <= now <= end:
                return True
    return False
```

### LLM News Gate

```python
async def llm_news_gate(symbol: str, direction: str) -> bool:
    """Use LLM to analyze current headlines for contra-indicators."""
    headlines = await fetch_recent_headlines(symbol, limit=10)
    
    prompt = f"""Analyze these headlines for {symbol}. 
    Proposed trade: {direction}
    Headlines: {json.dumps(headlines)}
    
    Should we proceed with this trade? Consider:
    1. Any breaking news that contradicts the direction?
    2. Any geopolitical events affecting this asset?
    3. Any unexpected data releases?
    
    Respond with JSON: {{"safe": true/false, "reason": "brief explanation"}}"""
    
    # Rotate through Gemini keys for rate limiting
    response = await call_llm(prompt, model='gemini-2.0-flash')
    result = json.loads(response)
    return result['safe']
```

### Systemd Service Template

```ini
[Unit]
Description=Trading Bot - %i
After=network.target
Wants=network-online.target

[Service]
Type=simple
User=trader
WorkingDirectory=/opt/bots/%i
ExecStart=/opt/bots/%i/venv/bin/python main.py
Restart=on-failure
RestartSec=5
StartLimitBurst=3
StartLimitIntervalSec=300

# Environment
EnvironmentFile=/opt/bots/%i/.env

# Resource limits
MemoryMax=512M
CPUQuota=50%

# Logging
StandardOutput=journal
StandardError=journal
SyslogIdentifier=bot-%i

[Install]
WantedBy=multi-user.target
```

### Watchdog Pattern

```python
async def watchdog_loop():
    """Check all bots every 60 seconds. Alert + restart on failure."""
    while True:
        for bot in MONITORED_BOTS:
            try:
                status = await check_bot_health(bot)
                if not status.healthy:
                    await send_whatsapp_alert(
                        f"Bot {bot.name} unhealthy: {status.reason}"
                    )
                    if status.restart_recommended:
                        subprocess.run(['systemctl', 'restart', f'bot-{bot.name}'])
                        await send_whatsapp_alert(f"Bot {bot.name} restarted")
            except Exception as e:
                await send_whatsapp_alert(f"Watchdog error for {bot.name}: {e}")
        
        await asyncio.sleep(60)

async def check_bot_health(bot) -> HealthStatus:
    """Application-level health check, not just process check."""
    # Check if process is running
    result = subprocess.run(['systemctl', 'is-active', f'bot-{bot.name}'], capture_output=True)
    if result.stdout.strip() != b'active':
        return HealthStatus(healthy=False, reason='process_dead', restart_recommended=True)
    
    # Check last heartbeat (bot writes timestamp to file)
    heartbeat_file = f'/opt/bots/{bot.name}/.heartbeat'
    last_beat = datetime.fromtimestamp(os.path.getmtime(heartbeat_file))
    if (datetime.now() - last_beat).seconds > 120:
        return HealthStatus(healthy=False, reason='stale_heartbeat', restart_recommended=True)
    
    # Check daily P&L — circuit breaker
    pnl = await get_daily_pnl(bot)
    if pnl < bot.max_daily_loss:
        return HealthStatus(healthy=False, reason=f'drawdown_breaker: {pnl}', restart_recommended=False)
    
    return HealthStatus(healthy=True)
```

### Critical Bugs & Lessons

1. **Alpaca SELL bracket SL direction**: `limit_price` must be ABOVE `stop_price` for SELL orders. API returns success but order never fills. Cost hours to debug.

2. **IBKR Docker gateway silent disconnect**: Container stays healthy, TWS inside disconnects. Solution: ping the API every 30s with a simple `reqCurrentTime()` call.

3. **MetaAPI rate limits**: Don't poll positions per-symbol per-tick. Batch into one `get_positions()` call, then filter locally.

4. **Gemini API key rotation**: With 4 keys, rotate round-robin. Each key gets ~15 RPM on free tier. Track usage per key per minute.

5. **Systemd over cron**: `Restart=on-failure` with `RestartSec=5` is simpler and more reliable than a cron-based watchdog checking PIDs.

6. **WhatsApp alerts over Telegram for critical ops**: You actually check WhatsApp. Telegram notifications get buried.

7. **Trade logging to SQLite**: Every signal, every validation result, every order, every fill. You will need this data when debugging at 2 AM.

### Position Sizing

```python
def calculate_position_size(
    account_balance: float,
    risk_per_trade: float,  # 0.01 = 1%
    entry_price: float,
    stop_loss: float,
    symbol_info: SymbolInfo,
    regime: str  # 'trending', 'ranging', 'volatile'
) -> float:
    """Kelly-adjusted position sizing with regime awareness."""
    risk_amount = account_balance * risk_per_trade
    sl_distance = abs(entry_price - stop_loss)
    
    # Base lot size from risk
    pip_value = symbol_info.pip_value
    base_lots = risk_amount / (sl_distance / symbol_info.point * pip_value)
    
    # Regime adjustment
    regime_multiplier = {
        'trending': 1.0,    # Full size in trends
        'ranging': 0.5,     # Half size in ranges
        'volatile': 0.25,   # Quarter size in high vol
    }.get(regime, 0.5)
    
    adjusted_lots = base_lots * regime_multiplier
    
    # Clamp to broker limits
    return max(symbol_info.min_lot, min(adjusted_lots, symbol_info.max_lot))
```
