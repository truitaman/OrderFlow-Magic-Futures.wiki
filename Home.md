# 🌊 OrderFlow Magic Futures
**Entries driven by real market pressure. Not candles. Not RSI. The actual order book.**
_Read what institutions are doing. Trade alongside them with native derivatives precision._
---

## 🔹 1. What is OrderFlow Trading in Futures?

Most trading strategies read **candles** — they look at where the price has been and try to predict where it goes next. That's called technical analysis. 
OrderFlow is different. Instead of looking at the past, it looks at **what is happening right now** in the live market.

On a Futures exchange like Hyperliquid, there are two live data sources:

### 📖 The Live Order Book
The order book is a real-time list of all pending Long (Bid) and Short (Ask) orders on the exchange. Think of it like a two-sided auction:
- The **bid side** = buyers waiting to go Long or close Shorts.
- The **ask side** = sellers waiting to go Short or close Longs.

When there are significantly more buyers than sellers by volume, the market has **bullish pressure**. When sellers dominate, it puts **bearish pressure** on the market.
Wick Magic Futures calculates this as an **imbalance score** from -1 (pure selling pressure) to +1 (pure buying pressure). This is your core sniper signal.

### 🔬 Public Trade History (PTH) & Telemetry
The order book shows *pending* orders. The PTH shows orders that have *already executed* — real trades that happened in the last 90 seconds. 

*Note for Hyperliquid users:* Hyperliquid is incredibly fast, but its WebSocket API might not always expose a granular Public Trade History (PTH) to Gunbot. **This is perfectly fine.** OrderFlow Mode works with full accuracy without it. The GA simply trains on **pure order book imbalance**, and you'll see `🔬 PTH trades 0 (n/a)` in the sidebar. The bot relies on the live depth, which is the purest signal anyway.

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
- **In a Long:** It will **block** you from buying if you are right underneath a HTF Resistance. 
- **In a Short:** It will **block** you from selling if you are right on top of a HTF Support.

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
- Price barely moving.
- Strong bid/ask side holding in the order book.

Wick Magic detects this pattern and uses it as **extra confirmation** for entries. Best used on major pairs (BTC, ETH, SOL) where institutional liquidity is thick.

---

## 🔹 6. Institution Hours

Crypto trades 24/7, but institutional volume isn't evenly distributed. The bulk of real order flow concentrates during the **London session** through the **New York close** (7–21 UTC). Outside those hours, order books are thinner and spoofing is common.

- **Scout mode** (default off-hours) — entries are still possible, but the conviction bar is raised. The orderflow threshold is multiplied by 1.4x (40% stricter) and Institutional absorption detection is forced on. Only the cleanest, highest-conviction signals get through.
- **Block mode** — zero entries allowed outside of institutional hours. Safe and simple.

*Note: Sells, partial exits, and trailing stops are NEVER affected by Institution Hours. You always take profits 24/7.*

---

## 🔹 7. Futures Margin & Compound Profits

### Native Exchange Telemetry (`LIQUIDATION_LIMIT`)
Unlike Spot bots that guess your capital, Wick Magic Futures reads Hyperliquid's raw websocket data. It knows your exact **Account Margin Usage** and **Unrealized PnL** (including funding fees). If your margin usage hits the danger zone (e.g., `LL_VALUE: 70%`), it hard-blocks all new entries to protect you from a margin call.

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

## 🔹 9. Auto-ATR DCA (Dynamic Spacing)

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

## 🔹 11. OrderFlow Settings Reference

### Core OrderFlow & Margin
- **Enable Orderflow Mode:** Master switch. All entries and rebuys driven by live OB imbalance and tape.
- **Leverage:** The leverage used for the position.
- **Liquidation Limit (LL):** Hard stop entries if native Margin Usage hits this %.
- **Institutional Absorption:** Detect large players defending levels by absorbing sell pressure.
- **Trap Guard:** Block entries on bull traps and rebuys on bear traps.
- **Dump Protection:** During confirmed dumps, lower the profit floor so consecutive partial sells keep firing.

### Rebuy & DCA
- **Allow Orderflow Re-Buy:** Allow additional entries when holding a bag, if signal confirms.
- **Re-Buy Below Last Buy (%):** Min % distance before a rebuy is allowed.
- **Re-Buy Down: Auto Spread:** Compute downward spread automatically from ATR instead of the fixed %.
- **Re-Buy Above: Only After Partial Sell:** Block upward scaling until the position has taken at least one partial profit.
- **Max Re-Buys per S/R Level:** Max entries allowed at the same S/R support level. When exhausted, blocked until price reaches the next structural zone.

### Support & Resistance
- **S/R Confluence:** Enable multi-timeframe pivot detection and confluence scoring.
- **S/R Proximity (%):** Max distance from an S/R zone to allow entry.

### Institution Hours
- **Enable Institution Hours:** Master switch for session gating.
- **Dead Zone Mode:** What happens outside the active session (`scout` or `block`).
- **Scout: OF Threshold Multiplier:** In scout mode, buy threshold is multiplied by this value (e.g., 1.4 = 40% stricter).

---

## 🔹 12. The OrderFlow Sidebar (Futures Edition)

When you enable Orderflow Mode, the Gunbot sidebar replaces classic metrics with live derivatives diagnostics:

- **🌊 Signal:** Current OB direction (BULLISH / BEARISH / NEUTRAL)
- **⚖️ Imbalance:** Normalized imbalance score [-1..+1]
- **🟢 Buy threshold:** GA-calibrated entry threshold
- **🔴 Sell threshold:** GA-calibrated exit threshold
- **⚠️ Margin Usage:** Global Account Margin Usage (Direct from Hyperliquid API)
- **📊 PnL (ROE %):** Native Return on Equity % including funding fees
- **📉 Unrealized P&L:** Live floating PnL
- **🧊 Iceberg bid/ask:** Detected iceberg orders near best spread
- **🪤 Trap guard:** CLEAR / 🐂 Bull trap / 🐻 Bear trap
- **📉 Entry if drops:** Target price for DCA. Shows `target ~price` or `⏳ IN ZONE`
- **🏗️ S/R gate:** ON with proximity % / OFF
- **🏗️ S/R zone:** Current DCA count vs max at the active S/R level (e.g. `2/3`)
- **🏦 Inst. Hours:** FULL POWER / SCOUT / BLOCKED

---

## 🔹 13. OrderFlow vs Classic Branch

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

## 🔹 14. Tips & Best Practices for Futures

- **Leverage is a multiplier of risk, not just profit.** The GA thresholds do not care about your leverage. If you run 20x, keep your `MIN_PROFIT` and DCA spreads wider. If you run 3x, you can scalp tighter.
- **Max Re-Entries per S/R Level** — Set to 2 or 3. In Futures, stacking 8 entries at the exact same support level because of chop is how accounts blow up. Let the bot wait for the *next* structural level if the first one fails.
- **Auto-ATR DCA is your friend.** In derivatives, fixed percentages (like 1%) mean nothing when BTC moves 5% in an hour. Use `ORDERFLOW_REBUY_DOWN_AUTO` mapped to the `long` (4h) timeframe to ensure your DCA net is cast at realistic volatility extremes.
- **Start with `orderflow_scalp`** on major pairs (BTC, ETH, SOL). These have the thickest order books, giving the GA the best training data.
- **No PTH on your Futures exchange? No problem.** OrderFlow Mode works perfectly on exchanges that don't support public trade history. The order book imbalance is the primary signal. You'll see `🔬 PTH trades 0 (n/a)` in the sidebar, and everything else runs normally.

---

## 🛍️ Get the Strategy

> 🛒 **[Purchase Wick Magic Here](https://www.gunbot.com/devcommunity/wickmagic)**

🛠 *To run this strategy on Hyperliquid, you need a valid Gunbot Defi license.*
Upgrade to Defi from Standard License – $190 → [Purchase here](https://checkout.gunbot.com/crazymop/promoStandardToDefi)
Upgrade to Defi from Pro License – $100 → [Purchase here](https://checkout.gunbot.com/crazymop/promoProToDefi)
🔑 Grab Gunbot Defi at [gunbot.com](https://checkout.gunbot.com/crazymop/ultimate)