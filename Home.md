# 🌊 OrderFlow Magic Futures
**Entries driven by real market pressure. Not candles. Not RSI. The actual order book.**
*Read what institutions are doing. Trade alongside them with native derivatives precision.*

---

## 🔹 1. What is OrderFlow Trading in Futures?

Most trading strategies read **candles** — they look at where the price has been and try to predict where it goes next. That's called technical analysis. 
OrderFlow is different. Instead of looking at the past, it looks at **what is happening right now** in the live market.

On high-performance Futures DEXes like Hyperliquid and dYdX v4, there are two live data sources:

### 📖 The Live Order Book
The order book is a real-time list of all pending Long (Bid) and Short (Ask) orders on the exchange. Think of it like a two-sided auction:
- The **bid side** = buyers waiting to go Long or close Shorts.
- The **ask side** = sellers waiting to go Short or close Longs.

When there are significantly more buyers than sellers by volume, the market has **bullish pressure**. When sellers dominate, it puts **bearish pressure** on the market.
Wick Magic Futures calculates this as an **imbalance score** from -1 (pure selling pressure) to +1 (pure buying pressure). This is your core sniper signal.

### 🔬 Public Trade History (PTH) & Tape Confirmation
The order book shows *pending* orders. The PTH shows orders that have *already executed* — real trades that happened in the last 90 seconds. 

Both **Hyperliquid and dYdX v4** provide live, granular Public Trade History. Wick Magic Futures hooks directly into their WebSockets to read the live tape, cross-checking order book imbalances with real executed volume. If the book looks bullish but the tape shows aggressive sellers, the bot blocks the entry. *(Note: If you ever trade on an exchange without PTH, the GA gracefully falls back to pure order book training and continues to run with high accuracy).*

### 🔄 True Bidirectional Logic
Because this is Futures, the OrderFlow engine understands direction:
- **Going Long:** You want a bullish OB imbalance (+). You fear hitting resistance levels. You DCA when price drops.
- **Going Short:** You want a bearish OB imbalance (-). You fear hitting support levels. You DCA when price rises.

The bot handles this inversion automatically. It doesn't just reverse the math; it reverses the market psychology.

---

## 🔹 2. The Machine Learning Engine

One of the most powerful parts of the OrderFlow Magic is that it **calibrates itself autoMagically** using a custom Genetic Algorithm (GA).

### What is a Genetic Algorithm?
Instead of hard-coding "buy when imbalance > 0.35", the algorithm:
1. Creates a **population of candidate thresholds** (e.g., 60 random buy/sell threshold pairs).
2. Tests each candidate against the last 200–2000 real candle samples for this specific pair.
3. **Scores each candidate** — did it correctly predict the next candle direction?
4. **Selects the best performers**, breeds them, and runs again.
5. After 220 generations, the best-performing threshold pair becomes the live trading threshold.

This means on `ETH-USD` the GA might settle on `buyTh: 0.52` while on `BTC-USD` it settles on `buyTh: 0.38`. No manual tuning needed. It recalibrates every 4 hours, or instantly if ATR volatility shifts.

**What you see in the sidebar:**
- `🧬 GA samples` — how many candles have been collected for training.
- `🟢 Buy threshold` — the GA's current calibrated entry level.
- `🔴 Sell threshold` — the GA's current calibrated exit level.

### Warmup Sampling
When you add a brand new pair, the GA starts with zero samples. By default, **Warmup Sampling** is enabled — this blocks new orderflow entries until enough calibration samples have been collected (default 120-180 samples). This ensures your very first trade fires with properly calibrated thresholds, not blind guesses.

---

## 🔹 3. Support & Resistance Confluence (Futures Adapted)

Even with a perfect orderflow signal, entering in the middle of nowhere is reckless. Wick Magic adds a **multi-timeframe S/R gate**.

When S/R confluence is enabled, orderflow entries are only allowed when the price is **near one of these confirmed zones**. But because this is Futures, it protects you bidirectionally:
- **In a Long:** It will **block** you from opening a long if you are right underneath an HTF Resistance. 
- **In a Short:** It will **block** you from opening a short if you are right on top of an HTF Support.

### S/R Zone Exhaustion (The DCA Shield)
When price oscillates around the same support/resistance zone, the orderflow signal can fire multiple re-entries (DCA) at essentially the same price. You end up stacking leverage without any real progression.

**Max Re-Entries per S/R Level** solves this. Once you exhaust your allowed entries at a specific price band, new re-entries are blocked until price reaches the **next distinct structural level**. 

---

## 🔹 4. Bull & Bear Trap Detection

Markets fake moves to liquidate high-leverage traders. A **bull trap** is a sharp push upward that quickly reverses. A **bear trap** is a sudden drop that quickly bounces back.

Wick Magic cross-checks the order book shape against the actual tape. If a trap is detected, the entry is blocked. 
You'll see `🪤 Trap guard: CLEAR` or `🐻 Bear trap` live in the sidebar. 

---

## 🔹 5. Institutional Absorption

When large market makers defend a price level, they absorb incoming pressure without allowing the price to break. This shows up as:
- High volume pushing against a level.
- Price is barely moving.
- Strong bid/ask side holding in the order book.

Wick Magic detects this pattern and uses it as **extra confirmation** for entries. Best used on major pairs (BTC, ETH, SOL) where institutional liquidity is thick.

---

## 🔹 6. Institution Hours

Crypto trades 24/7, but institutional volume isn't evenly distributed. The bulk of real order flow concentrates during the **London session** through the **New York close** (7–21 UTC). Outside those hours, order books are thinner, and spoofing is common.

- **Scout mode** (default off-hours) — entries are still possible, but the conviction bar is raised. The orderflow threshold is multiplied by 1.4x (40% stricter) and Institutional absorption detection is forced on. Only the cleanest, highest-conviction signals get through.
- **Block mode** — zero entries allowed outside of institutional hours. Safe and simple.

*Note: Sells, partial exits, and trailing stops are NEVER affected by Institution Hours. You always take profits 24/7.*

---

## 🔹 7. Futures Margin & Compound Profits

### Native Exchange Telemetry & Funding
Unlike Spot bots that guess your capital, Wick Magic Futures reads raw websocket data from exchanges like Hyperliquid and dYdX v4. It knows your exact **Account Margin Usage**, **Unrealized PnL**, and **natively includes accumulated funding fees** directly into the ROE calculations. What you see is your true net profitability. 

If your margin usage hits the danger zone (e.g., `Liquidation Limit: 70%`), it hard-blocks all new entries to protect you from a margin call.

### Compound Profits
Trade Size adjusts automatically based on cumulative realized PnL. Every time a full cycle closes, the bot calculates the net PnL and adds it to a running offset. 
- **Winning cycle:** Next entries are slightly larger.
- **Losing cycle:** Next entries shrink to protect capital. 
(Hard floor at 25% of base size to prevent infinite shrinking).

---

## 🔹 8. Dump Protection & Elastic Exits

In Futures, holding a losing position while the market trends against you is fatal.

**Dump Protection:** During a sharp, confirmed orderbook dump, the bot's normal Minimum Profit requirement might be too high for upper DCA lots to exit. Dump Protection temporarily **lowers the profit floor** (e.g., to 0.2%) when the OB confirms bearish pressure, allowing the bot to rapid-fire partial sells and reduce your exposure quickly before the bottom falls out.

**Elastic Trailing:** The bot dynamically widens its trailing stop during high volatility (so you don't get wicked out) and tightens it when the market slows down (to lock in gains).

---

## 🔹 9. Auto-ATR DCA (Dynamic Spread)

Instead of guessing fixed percentage drops for your DCA (`Re-Buy Below Last Buy %`), Wick Magic Futures can look at the **Average True Range (ATR)**. 
- High volatility? The DCA spread widens automatically to catch deeper wicks.
- Low volatility? The DCA spread tightens to keep accumulating in a tight range.

You can map this to the Period TF, Long TF, or Daily TF.

---

## 🔹 10. OrderFlow Presets

Two pre-tuned profiles:

### `orderflow_scalp`
Fast entries. 5m candles. Designed for 24/7 operation on liquid pairs.
- Tight trailing, tight targets.
- No Institution Hours gating (runs around the clock).
- Dump Protection enabled.
- Re-Buy Above: Only After Partial Sell enabled (No blind scaling up).

### `orderflow_institutional`
Slower, higher-conviction entries. 15m candles. Designed for quality setups during active hours.
- **Institution Hours active** (7 AM – 9 PM UTC, scout mode).
- Absorption detection ON.
- Wider trailing range, higher profit targets.
- Dump Protection enabled.

---

## 🔹 11. Editor Settings Reference

Below are the key parameters configurable directly from the Gunbot GUI editor.

### Preset Configuration
| Parameter | Default | Description |
|-----------|---------|-------------|
| **Strategy Preset** | `orderflow_scalp` | Choose a preset profile (`orderflow_scalp` or `orderflow_institutional`). Automatically adjusts internal logic. |
| **Total Capital (USD)** | `1000` | Total margin capital this pair can use. Preserved across presets. |
| **Trade Size Per Entry (USD notional)** | `20` | Notional amount used for each individual entry. Actual margin used depends on leverage. |
| **Compound Profits** | `false` | Automatically adjusts Trade Size after each completed full close by adding/subtracting realized PnL. Hard floor at 25% of base value. |
| **Warmup Sampling** | `true` | Blocks new Orderflow entries until enough GA calibration samples are collected (default 180 samples). |
| **Futures Exchange** | `hyperliquid` | Select the futures exchange this strategy is running on (e.g., `hyperliquid`, `dydx4`). Tells the strategy which adapter to use for reading native position data. |

### Essential Strategy Settings
| Parameter | Default | Description |
|-----------|---------|-------------|
| **Position Direction** | `long` | Choose `long`, `short`, or `auto` (algorithm decides based on trend). |
| **Candle Period (min)** | `5` | Timeframe of each candle in minutes. |
| **Candle Period (long)** | `120` | Long timeframe for trend filter and S/R levels. |
| **Candle History Length** | `400` | Number of candles to fetch for indicator calculations. |
| **Ignore Trades Before** | `0` | Timestamp to avoid processing historical trading data. |
| **Open Positions Enabled** | `true` | Allow or disable opening new positions and increasing existing ones. |
| **Close Positions Enabled** | `true` | Allow or disable closing positions. |
| **Stop After Full Close** | `false` | After the position is fully closed, don't open a new one. |
| **Entry Cooldown (candles)** | `2` | Minimum number of candles to wait between any two entries. |

### Futures Safety
| Parameter | Default | Description |
|-----------|---------|-------------|
| **Enable Liquidation Guard** | `false` | Emergency-close the entire position if price nears the liquidation price. |
| **Liquidation Distance (%)** | `50` | Trigger emergency close if price is within this percentage of the liquidation price. |
| **Keep Minimum Position** | `false` | Always keep a minimum position size after partial closes. |
| **Keep Min Value (USD notional)** | `0` | Minimum position notional to preserve. |

### TA & Trend Settings
| Parameter | Default | Description |
|-----------|---------|-------------|
| **RSI Length** | `14` | Number of candles to compute RSI levels. |
| **RSI Entry Level** | `30` | Minimum RSI to consider entry conditions met. |
| **RSI Exit Level** | `70` | RSI level used for exit confirmation. |
| **Low Volume Threshold** | `0.2` | Min relative volume (vs avg) for entries. |
| **High Volume Threshold** | `2` | Max relative volume to avoid overbought/oversold spikes. |
| **Volume Lookback Period** | `50` | Number of candles to compute average volume. |
| **Wick Ratio Index Threshold** | `0.2` | Minimum WRI to confirm directional pressure. |
| **Bollinger Bands STD** | `1.25` | Standard deviation for custom Bollinger Bands. |
| **SMA Period** | `50` | Period for SMA in BB and WRI calculations. |
| **DCA Spread (%)** | `0.5` | Minimum % drop (longs) or rise (shorts) to allow re-entry. |
| **Enable Trend Shield** | `false` | Block entries when trend signals are against your position direction. |
| **Trend Engine** | `supertrend` | Select trend engine (currently supported: supertrend). |
| **SuperTrend Period** | `10` | ATR period used by SuperTrend. |
| **SuperTrend Multiplier** | `3` | ATR multiplier used by SuperTrend. |

### Profit Taking Settings
| Parameter | Default | Description |
|-----------|---------|-------------|
| **Minimum ROE to Exit (%)** | `0.7` | Minimum ROE% required before any full close is allowed. |
| **Target ROE (%)** | `1.2` | ROE target before taking profit. Trailing activates here. |
| **Partial Close Min ROE (%)** | `0.5` | Minimum ROE% required to allow a partial position close. |
| **Require 1 Red HA Candle to Exit**| `false` | Require HA candle color change confirmation before full close. |
| **Enable Partial Close** | `true` | Allow reducing position size before full exit when in profit. |
| **Same Ratio for Closes** | `false` | Partial closes use the same size ratio as entries. |

### Trailing Settings
| Parameter | Default | Description |
|-----------|---------|-------------|
| **Trailing (%)** | `0.5` | Dynamic trailing stop that captures best achievable profit. |
| **Min Dynamic Trail (%)** | `0.3` | Minimum trailing distance. |
| **Max Dynamic Trail (%)** | `2` | Maximum trailing distance. |
| **Minimal Trailing** | `0.2` | Tighter trailing % for high-volatility situations. |
| **Enable Elastic Trailing** | `true` | Recalculate trailing stop based on volatility, volume and other metrics. |

### Fear & Greed Index (FGI) Settings
| Parameter | Default | Description |
|-----------|---------|-------------|
| **Enable Fear & Greed Index** | `false` | Use FGI to block entries in extreme sentiment. |
| **FGI Minimum Entry** | `40` | Below this value, new entries are blocked. |
| **FGI Tight Exit** | `80` | Above this value, tight trailing/exit mode is enabled. |
| **Enable CMC Fear & Greed** | `false` | Activates CoinMarketCap FGI module (Requires API key). |
| **Use CMC Scale Trading Limit** | `false` | Dynamically scale `TRADING_LIMIT` using CMC FGI. |

### FGI Mimix Scaling Profile
| Parameter | Default | Description |
|-----------|---------|-------------|
| **Use FGI Mimix Profile** | `false` | Dynamically scales `TRADING_LIMIT` by sentiment: bigger entries in fear, smaller in greed. |
| **Multiplier: Extreme Fear** | `1.25` | Capital multiplier during Extreme Fear (0-24). |
| **Multiplier: Fear** | `1.1` | Capital multiplier during Fear (25-44). |
| **Multiplier: Neutral** | `1.0` | Capital multiplier during Neutral sentiment (45-54). |
| **Multiplier: Greed** | `0.8` | Capital multiplier during Greed (55-74). |
| **Multiplier: Extreme Greed**| `0.6` | Capital multiplier during Extreme Greed (75-100). |

### Smart Capital Management
| Parameter | Default | Description |
|-----------|---------|-------------|
| **Enable Hard Stop** | `false` | Closes a portion of the position once capital usage threshold is reached. |
| **Usage Threshold (%)** | `90` | Percent of capital used to trigger reduction. |
| **Hard Reduction (%)** | `20` | Portion of position to close when triggered. |

### Limit Orders
| Parameter | Default | Description |
|-----------|---------|-------------|
| **Enable Limit Orders** | `false` | Place limit orders with smart orderbook placement instead of market orders. |
| **OL Max Price Drift (%)** | `0.2` | Maximum allowed price move before cancelling and re-placing limit order. |
| **OL Orderbook Depth** | `10` | Number of top orderbook levels to consider for placement. |
| **OL Time To Live (s)** | `15` | Max seconds a limit order stays open before re-evaluation. |

### Orderflow Mode
| Parameter | Default | Description |
|-----------|---------|-------------|
| **Enable Orderflow Mode** | `true` | Master switch for live OB imbalance and tape analysis. |
| **Allow Orderflow Re-Entry** | `true` | Allow orderflow to increase position (DCA) if signal confirms. |
| **Re-Entry DCA Spread (%)** | `0.5` | Required % move against position before DCA allowed. |
| **Re-Entry DCA: Auto Spread**| `false` | Compute downward spread automatically from ATR. |
| **Re-Entry DCA: Auto Spread TF**| `period`| Timeframe for automatic DCA spread (`period`, `long`, `daily`). |
| **Re-Entry Scale Spread (%)**| `0.5` | Allow scaling up into profit (0 to disable). |
| **Re-Entry Scale: Auto Spread**| `false` | Compute scaling spread automatically from ATR. |
| **Scale Only After Partial Close**| `true` | Scaling blocked until at least one partial close has occurred. |
| **Re-Entry: Ignore OF Side** | `false` | Allow re-entry based on price level even if OF disagrees. |
| **Max Re-Entries per S/R Level**| `1` | Maximum re-entries allowed at the same S/R level. |
| **Exit: Ignore OF Side** | `false` | Allow exits based on profit targets even if OF disagrees. |
| **Exit: Extreme Bull Block** | `0.9` | Block long exit if bullish imbalance is too strong. |
| **Exit: Extreme Bear Block** | `-0.9` | Block short exit if bearish imbalance is too strong. |
| **Iceberg Confirmation** | `false` | Require hidden large orders near best price for entry. |
| **PTH Tape Confirmation** | `true` | Use Public Trade History as second-layer confirmation. |
| **Institutional Absorption** | `false` | Detect institutional absorption patterns. |
| **S/R Confluence** | `true` | Enable multi-timeframe Support/Resistance confluence detection. |
| **S/R Proximity (%)** | `1` | How close price must be to a S/R level to consider entry valid. |
| **S/R Confluence Zone (%)** | `1` | Max gap between timeframe pivots to merge into one zone. |

### Institution Hours (Orderflow)
| Parameter | Default | Description |
|-----------|---------|-------------|
| **Enable Institution Hours** | `false` | Master switch for session gating. |
| **Dead Zone Mode** | `scout` | `scout` (raised thresholds) or `block` (no entries). |
| **Weekend Mode** | `scout` | `scout`, `block`, or `full`. |
| **Session Start (UTC hour)** | `7` | Hour when full-power trading begins. |
| **Session End (UTC hour)** | `21` | Hour when full-power trading ends. |
| **Scout: OF Threshold Mult** | `1.4` | Entry threshold multiplier in scout mode. |
| **Scout: PTH Delta Floor** | `0.62` | Minimum delta ratio required by PTH in scout mode. |
| **Scout: Require Absorption**| `true` | Require institutional absorption detection in scout mode. |
| **Scout: Require Volume** | `true` | Require above-average volume in scout mode. |
| **Scout: Volume Multiplier** | `1.3` | Volume must be at least this × average in dead zone. |

---

## 🔹 12. The OrderFlow Sidebar (Futures Edition)

When you enable Orderflow Mode, the Gunbot sidebar replaces classic metrics with live derivatives diagnostics:

- **🌊 Signal:** Current OB direction (BULLISH / BEARISH / NEUTRAL)
- **⚖️ Imbalance:** Normalized imbalance score [-1..+1]
- **🟢 Buy threshold:** GA-calibrated entry threshold
- **🔴 Sell threshold:** GA-calibrated exit threshold
- **⚠️ Margin Usage:** Global Account Margin Usage (Direct from exchange API)
- **📊 PnL (ROE %):** Native Return on Equity % including funding fees
- **📉 Unrealized P&L:** Live floating PnL
- **🧊 Iceberg bid/ask:** Detected iceberg orders near best spread
- **🪤 Trap guard:** CLEAR / 🐂 Bull trap / 🐻 Bear trap
- **📉 Entry if drops:** Target price for DCA. Shows `target ~price` or `⏳ IN ZONE`
- **🏗️ S/R gate:** ON with proximity % / OFF
- **🏗️ S/R zone:** Current DCA count vs max at the active S/R level (e.g. `2/3`)
- **🏦 Inst. Hours:** FULL POWER / SCOUT / BLOCKED

---

## 🔹 13. Real Trade Examples (Long & Short)

Both of these examples reflect an aggressive 5m scalping configuration on Hyperliquid/dYdX (ETH-USD), utilizing **3x Leverage**, **~$20 notional base size**, and **Auto Spread DCA** (dynamically adapting to ATR volatility). 

### 📈 Example 1: The Long Position (Actively Averaging Down)
The bot is managing an open LONG position and has already banked +$10.87 in realized profit, which is now compounding into the next base sizes (`+10.87 → 30.87`).
- **Position:** LONG 0.0760 ETH on a $1000 base capital.
- **Status:** Currently in a drawdown (`Unrealized P&L: -4.73 USD` | `ROE: -5.51%`). Note that funding fees are already factored natively into the ROE calculation.
- **The Engine at Work:** The price has dropped, but the OrderFlow is strongly `🟢 BULLISH` (`0.6394` imbalance vs `0.5186` threshold). Real trades are firing (`216 PTH trades 1s ago`), and absorption is ON.
- **Action:** The bot is patiently waiting for the price to hit the next structural DCA target (`~3168.04`). Because the order book confirms buyers are aggressively stepping in, it will pull the trigger with confidence the moment price touches the zone (`S/R zone 1/2`). Margin usage is at a safe `5.00%`.

![long_trade_hyperliquid-USD-ETH](https://github.com/user-attachments/assets/f81b4013-a495-4bac-ba69-336ee46872cd)

### 📉 Example 2: The Short Position (Riding Profits)
The bot successfully caught a downward move and is managing an open SHORT position, automatically scaling its base size with compounded profits (`+0.41 → 20.41`).
- **Position:** SHORT -0.0163 ETH on an $840 base capital.
- **Status:** In Profit (`Unrealized P&L: +0.32 USD` | `ROE: +2.82%`). Funding fees are calculated natively into this ROE.
- **The Engine at Work:** The market remains under heavy bearish pressure. The OrderFlow Signal is strongly `🔴 BEARISH` (Imbalance is `-0.4354` vs the `-0.3541` threshold). Real trades are firing rapidly (`310 PTH trades 2s ago`), and the trap guard is CLEAR.
- **Action:** Because the live tape and order book both validate the downward trend, the bot lets the profit run. It will not close the trade until the bearish pressure lifts or the dynamic trailing stop is hit. Even while floating a profit, the Margin Usage is barely `0.45%`, keeping the account completely safe from liquidation spikes.

<img width="2557" height="1240" alt="short-trade-hyperliquid-USD-ETH" src="https://github.com/user-attachments/assets/a2126241-d57a-412d-b918-5a71ccb7c635" />

---

## 🔹 14. OrderFlow vs Classic Branch

| Feature | Classic (TA) | OrderFlow Futures |
|---------|-------------|-------------------|
| **Entry signal** | Heikin Ashi, RSI, WRI, breakouts | Live OB imbalance + Native Futures Mechanics |
| **DCA** | Configurable drop % ladder | Rebuy via OF signal near S/R |
| **Self-adapting** | No (fixed thresholds) | Yes (GA recalibrates every 4h) |
| **Rebuy spacing** | Fixed % drop between levels | ATR-derived per timeframe (period, long, daily) |
| **S/R zone limits** | None | Max re-buys per support/resistance level |
| **Partial sell** | HA-candle or grouped legacy | OF exit gate (bearish signal) + Elastic Trailing |
| **Dump protection** | None | Lowers profit floor during confirmed dumps |
| **Trap protection** | None | Bull/bear trap detection |
| **Session gating** | None | Institution Hours (scout or block) |
| **Auto-compounding**| None | Compound Profits (cumulative PnL offset) |

---

## 🔹 15. Tips & Best Practices for Futures

- **Leverage is a multiplier of risk, not just profit.** The GA thresholds do not care about your leverage. If you run 20x, keep your `MIN_PROFIT` and DCA spreads wider. If you run 3x, you can scalp tighter.
- **Max Re-Entries per S/R Level** — Set to 2 or 3. In Futures, stacking 8 entries at the exact same support level because of chop is how accounts blow up. Let the bot wait for the *next* structural level if the first one fails.
- **Auto-ATR DCA is your friend.** In derivatives, fixed percentages (like 1%) mean nothing when BTC moves 5% in an hour. Use `ORDERFLOW_REBUY_DOWN_AUTO` mapped to the `long` (4h) timeframe to ensure your DCA net is cast at realistic volatility extremes.
- **Start with `orderflow_scalp`** on major pairs (BTC, ETH, SOL). These have the thickest order books, giving the GA the best training data.
- **Hyperliquid & dYdX v4 Native Support:** Both next-gen DEXes are fully supported with live Public Trade History (PTH) and order book depth. You get the ultimate, uncompromised OrderFlow experience with real tape confirmation.

---

## 🛍️ Get the Strategy

> 🛒 **[Purchase Wick Magic Here](https://www.gunbot.com/devcommunity/wickmagic)**

🛠 *To run this strategy on Hyperliquid/dYdX, you need a valid Gunbot Defi license.*
Upgrade to Defi from Standard License – $190 → [Purchase here](https://checkout.gunbot.com/crazymop/promoStandardToDefi)
Upgrade to Defi from Pro License – $100 → [Purchase here](https://checkout.gunbot.com/crazymop/promoProToDefi)
🔑 Grab Gunbot Defi at [gunbot.com](https://checkout.gunbot.com/crazymop/ultimate)