# 🌊 OrderFlow Magic Futures

**Entries driven by real market pressure. Not candles. Not RSI. The actual order book.**
*Read what institutions are doing. Trade alongside them with native derivatives precision.*

---

## 🆕 What's New in v1.5.28

*This documentation was refreshed in December 2026 for v1.5.28. The previous revision covered v1.5.25. Older highlights are kept below the new list.*

**💸 Funding now counts in your profit (v1.5.28)**
* **[Funding paid is recovered at the close](#-funding-paid-is-recovered-at-the-close-v1528)**: a position held for hours or days pays funding. The close in profit (Minimum Profit, Gain and trailing) now also covers the funding paid since the position opened, so a "profitable" close no longer ends as a net loss. Funding received never makes the close earlier, and the stop loss does not change. Hyperliquid, dYdX v4, AsterDex and Binance Futures.
* **Hyperliquid funding direction fixed**: funding paid was counted as a gain and funding received as a cost. The profit now subtracts what you paid and adds what you received, and the `📊 Cum. Funding` tile shows paid in red and received in green.
* **Binance Futures funding**: the real funding paid or received since the position opened is now read from Binance. It is recovered at the close like on the other exchanges, and the sidebar shows `📊 Cum. Funding` on Binance too (needs your API key in Gunbot).

**🎯 Better timing for entries and adds (experimental)**
* **[Shadow Entry](#-shadow-entry-experimental)**: waits for a better price before a new entry, so shorts open nearer the top and longs nearer the bottom. Fewer entries.
* **[Confluence Scale-In Gate](#-scale-in-pyramiding-into-winners)**: when the market trend runs strongly against your position, Scale-In only adds while the position is in profit.
* **Partials come before Scale-In**: a Scale-In add never fires before the newest entry has reached its partial close target, so the position trims first and then adds again.
* **DCA after Scale-Ins**: after a partial close followed by Scale-In adds, the DCA follows the newest entries, exactly as the `Next Re-Long / Re-Short` line on the chart shows.

**🛡️ Risk and position management (v1.5.28)**
* **[Risk Budget stop grows with DCA](#-risk-per-trade--auto-size)**: with Risk Per Trade on, DCA and Scale-In no longer pull the stop closer to price. The stop grows with the position and keeps the same price distance as the first entry.
* **[True Cost Basis Max Distance](#-true-cost-basis-max-distance-v1528)**: if the True Cost drifts too far from the exchange entry after many below-entry partials, it starts fresh from the exchange entry, so the position can actually reach its close again.

**🛠️ Fixes and improvements since v1.5.25**
* **Rejected closes on Hyperliquid are never treated as filled**: every close (not only Kill Position) that Hyperliquid rejects, for example with an expired API wallet, is reported as rejected and retried. The position keeps its state and the Circuit Breaker no longer counts a profit that never happened.
* **Binance Credits Trading Mode (EU)**: accounts that show their free margin in BNFCR no longer get every entry blocked with "Margin insufficient".
* **Kraken Futures**: a red `⚠️ Pair reversed` line in the sidebar when the pair is written the wrong way round (use `USD-SOL`, not `SOL-USD`), and no repeated entries when Kraken fills an order before Gunbot shows the position.
* **True Cost matches the exchange quantity**: a tiny leftover smaller than one lot no longer stays in the True Cost forever.
* **No false `UNEXPLAINED FLAT` with many pairs**: the bot's own closes are recognized again however many pairs you run.
* **Steadier OrderFlow reading on 5m and faster charts**: the calibration keeps a longer market memory and reacts less to short-lived noise.
* **[Clearer Total Capital and Trade Size help](#-total-capital-vs-trade-size)**: the editor now says clearly that Total Capital is real money (margin) and Trade Size is leveraged size (notional), with worked examples.

---

**🧮 Risk management for the whole account (v1.5.22 – v1.5.24)**
* **[Risk Budget](#-risk-budget--account-wide-risk-control)** — one shared daily and weekly loss budget for **all pairs on the exchange**. A fresh entry that does not fit is reduced or blocked, and the 🚦 Entry Gate tile shows `BLOCKED BY RISK BUDGET`. Exits, trailing, Kill Position and DCA are never blocked. Start in `monitor` mode to see what it would do without changing anything.
* **[Risk Per Trade & Auto Size](#-risk-per-trade--auto-size)** — set the maximum loss per position as a % of your capital. The Kill Position hard stop becomes exactly that amount, and Auto Size sizes every entry from the pair's own volatility, so each pair risks the same. Since v1.5.24 DCA, rebuys and Scale-In of that position also take the auto entry as their base.
* **[Kill Position ATR Timeframe](#kill-position-mode)** — the ATR behind the Kill Position stop, trail and take profit can follow the trading period, the long period or the daily candle. Wider, steadier stops for positions held for hours or days.

**🏄 Built for trends and swings (v1.5.24)**
* **[Trailing Only Full Close](#-trailing-only-full-close)** — the Kill Position trail becomes the only full close in profit. No fixed close at Minimum Profit capping your winners: it arms at Target ROE, follows the move and never closes below break-even plus fees.
* **[Confluence Flip Exit](#-confluence-flip-exit)** — once in profit, close the position when the Confluence Score turns against it, without waiting for the OrderFlow exit signal.
* **Wider trailing limits for swing trading** — Trailing (%) up to 10%, Max Dynamic Trail up to 15% and KP ATR Trail Distance Multiplier up to 12.
* **[Swing recipe](#-recipe-trend--swing-setup)** with the three features together.

**🛠️ Fixes and improvements in v1.5.20 – v1.5.25**
* **Native stop counts for the Circuit Breaker** — closes by the Exchange Safety Net stop loss or take profit on Hyperliquid are now added to the daily result (Circuit Breaker and Risk Budget).
* **Kill Position detects a rejected close on Hyperliquid** — for example with an expired API wallet. The close is retried on the next tick with a red notification, instead of waiting 10 minutes.
* **Buy Cooldown also counts from the last partial close** — no more buying back the slice you just sold a few seconds later.
* **Win Streak capped at 2× the Trade Size** — and changing the Trade Size sends the streak back to the base.
* **True Cost counts the whole cycle** — profits taken by partials above entry now offset the losses of below-entry partials, fees included, and every entry, DCA and partial is booked at the real filled quantity and price.
* **Minimum close profit includes the round-trip fees**, and **a partial never leaves dust**: if the rest would be below Min Volume to Sell, the whole position is closed instead.
* **Higher timeframe data stays current** — the 4h candle in progress is refreshed every base candle, so Confluence, the Institutional Trend and the HTF bias see the current price.
* **Kill Position USD fields without a cap** — Loss, Trail Distance, Take Profit and Trail Activation are plain number fields now.
* **Kraken Futures BTC collateral trades again**, and the editor labels show BTC with the BTC collateral presets.
* **Signal Pair on Binance, Kraken and Aster Futures** links its order book and tape correctly.
* **Lighter and steadier** — slow exchange answers no longer freeze the pair, public trade errors on Hyperliquid and Bybit no longer flood the logs, and the strategy keeps its trade data on the newest Gunbot builds.
* **Liquidation levels in the fill logs** — with the Liquidation Map on, every entry, DCA, partial and close line also shows the nearest cluster above and below price.

**🧲 Also in v1.5.19**
* **[Liquidation Map](#-liquidation-map-experimental-hyperliquid)** *(experimental, Hyperliquid)* — see where the nearest liquidation clusters sit above and below price, in the sidebar and as lines on the chart. A cluster close to price is highlighted with ⚠️. Observe only for now: entries, DCA and exits are not changed.

**Also in v1.5.17**
* **[Compound Profits grows with your capital](#compound-profits)** — the compounded profit is no longer added in full to every order. The Trade Size now grows in proportion to the profit made versus your Total Capital, the same on entries and DCA. Existing offsets keep working with the new rule.
* **Less log noise** — a change of S/R zone is logged and applied once per change, instead of on every tick until the next re-entry.

**Also in v1.5.16**

**🛡️ Protection**
* **[Kill Position DCA Guard](#-kill-position-dca-guard)** — no more adverse DCA right before the Kill Stop. If an add would leave too little room before your stop, it is skipped.
* **Kill Position trailing is now reliable on long-running positions** — the trailing kill only arms once the open profit really reaches the activation level, then stays armed until the position closes. It can no longer arm late and close a trade at a loss.
* **Exchange Safety Net: the native Take Profit now works on its own.** Only the native stop needs Kill Position. With Kill Position off the sidebar shows `SL off`.
* **Circuit Breaker** now counts every real close, including Liquidation Guard closes, and resets at UTC midnight before any emergency exit runs.
* **Restart and desync safety** — no DCA, rebuy or Scale-In on the candle right after a restart, no new entry on top of a filled order Gunbot cannot see yet, and no entries while candles are frozen.

**🎯 Smarter entries & exits**
* **[S/R Proximity Gate](#-3-support--resistance-confluence-futures-adapted)** — choose whether a fresh entry must be near an S/R level, or let entries happen anywhere while Smart S/R Bias and the Direction Exit stay active.
* **Higher-timeframe break confirmation** — Smart S/R Bias now confirms the break of a 4h or daily level with candles of that same timeframe, so a few 5-minute closes can no longer flip a major level.
* **[S/R Direction Exit upgrades](#-sr-direction-exit-v131)** — Min Hold (default 10 candles), Imbalance Mode, Strict Timeframe, optional Confluence Confirmation, safer handling of levels that act as both support and resistance, and a Max Position range up to 10×.
* **Direction Exit Re-Entry Lock** *(experimental)* — after a Direction Exit the same side is not reopened until price reclaims the broken level.
* **[Confluence Entry Gate](#-confluence-entry-gate-experimental)** *(experimental)* — fresh entries only open when the Confluence Score backs their side.
* **Partial closes are more precise** — the minimum close profit is checked at the real exit price, partials also work between the exchange entry and the True Cost, and a partial with a small Trade Size now sells the smallest valid amount instead of getting stuck under the exchange minimum.

**📈 Position management**
* **[True Cost Basis everywhere](#true-cost-basis-tcb)** — when below-entry partials are on, Target Exit, trailing, re-entries and the DCA ladder all follow the True Cost of the position. New `🧾 True Cost` and `💵 True uPnL` tiles and a TCB line on the chart.
* **[DCA Trading Limit Multiplier](#-dca-trading-limit-multiplier-experimental)** *(experimental)* — make each DCA buy bigger the deeper the ladder goes, manually or by ATR distance, with a hard cap.
* **[Win Streak Trading Limit](#-win-streak-trading-limit-experimental)** *(experimental)* — the next entry grows after every winning cycle and returns to the base size after a DCA or a losing close.
* **Scale-In: Allow While Underwater** — optionally allow Scale-In adds on a favorable bounce even when the position is still net negative.
* **Compound Profits rebuilt** — the offset lives in the pair state (no more config writes that restarted Gunbot), shorts are counted correctly, and switching Compound off resets it.
* **Min Notional** is now also the minimum for closes and partials, and the dust threshold. A full close is never blocked by the exchange minimum.

**🌐 Exchanges, editor & chart**
* **Futures Exchange is detected from the pair** — the strategy uses the pair's real Gunbot exchange, so a wrong editor value can no longer read the position with the wrong adapter.
* **Binance tape without API key issues** — public trades are read from the public feed when Gunbot's core returns an API-key error.
* **AsterDex Multi-Assets** and **BTC collateral mode** (Kraken / Binance) capital fixes.
* **New editor tabs:** ATR Strength, ROC Momentum and Chop Guard are grouped in one **Protections** tab. Alternative.me, CoinMarketCap and Mimix are grouped in one **Fear & Greed** tab.
* **[Chart lines](#-chart-lines)** — Entry, Target Exit, TCB, Kill Stop and Kill Trail lines on the price scale, plus S/R labels on the left edge.

<details>
<summary><b>Previously in v1.5.4</b></summary>

<br>

**🛡️ Protection**
* **Exchange Safety Net** — real stop-loss and take-profit trigger orders resting on Hyperliquid, so your protection survives a bot crash, a server reboot or an internet outage.
* **Open Interest Guard** — blocks new entries and DCA when the coin's market-wide Open Interest is dangerously high or moving too fast.
* **Kill Position Trail Activation** — the trailing kill only arms after a profit threshold, and it never closes a position at a loss. Works in USD and ATR mode.
* **Circuit Breaker** now short-circuits before any entry logic runs, so a blocked day is blocked everywhere.

**🎯 Smarter entries**
* **ATR Strength Classifier, ROC Momentum Filter and Chop Guard** — three market-regime filters that keep the strategy out of dead, fading or sideways conditions.
* **Confluence trend engine** — a fifth Institutional Trend method that only commits to a direction when enough independent confirmations agree, and holds its direction when they do not.
* **Self-correcting GA calibration** — the Genetic Algorithm also recalibrates early when the market runs strongly one-directional.
* **S/R improvements** — optional 4h-only levels, and S/R Direction Exit with its own timeframe filter and a loss mode measured either on price or on margin.
* **Weekend Mode `weekends-only`** for Institution Hours.
* **🚦 Entry Gate tile** — the sidebar tells you exactly which gate blocked a fresh entry.

**📈 Position management**
* **Scale-In** — a redesigned way to add to a winning position, with a separate cap for Long and Short.
* **DCA ladder resumes after a bounce** — as long as price is still on the losing side of your average entry.
* **Trailing Exit Min Profit (%)** — the minimum move from entry that a trailing exit needs before it may fire.
* **Min Notional (USD)** — blocks orders that are too small for the exchange instead of sending a doomed request.

**🌐 Exchanges & presets**
* **AsterDex Futures** — full support with live funding, Open Interest and tape.
* **BYDFi Futures** — available with position, margin and liquidation telemetry.
* **`hl_autopair` preset** — tuned for running several Hyperliquid pairs at once with AutoConfig rotation.
* Presets preserve many more of your personal risk settings when you switch.

</details>

---

## 🔹 1. What is OrderFlow Trading in Futures?

Most trading strategies read **candles** — they look at where the price has been and try to predict where it goes next. That's called technical analysis.

OrderFlow is different. Instead of looking at the past, it looks at **what is happening right now** in the live market.

On high-performance Futures exchanges like Hyperliquid, dYdX v4, Binance Futures, Kraken Futures and AsterDex, there are two live data sources:

### 📖 The Live Order Book

The order book is a real-time list of all pending Long (Bid) and Short (Ask) orders on the exchange. Think of it like a two-sided auction:
- The **bid side** = buyers waiting to go Long or close Shorts.
- The **ask side** = sellers waiting to go Short or close Longs.

When there are significantly more buyers than sellers by volume, the market has **bullish pressure**. When sellers dominate, it puts **bearish pressure** on the market.

Wick Magic Futures calculates this as an **imbalance score** from -1 (pure selling pressure) to +1 (pure buying pressure). This is your core sniper signal.

### 🔬 Public Trade History (PTH) & Tape Confirmation

The order book shows *pending* orders. The PTH shows orders that have *already executed* — real trades that happened in the last 90 seconds.

**Hyperliquid, dYdX v4, Binance Futures, Kraken Futures and AsterDex** all provide live, granular Public Trade History. Wick Magic Futures hooks directly into their WebSockets to read the live tape, cross-checking order book imbalances with real executed volume. If the book looks bullish but the tape shows aggressive sellers, the bot blocks the entry. *(Note: If you ever trade on an exchange without PTH, the GA gracefully falls back to pure order book training and continues to run with high accuracy).*

> **Binance tape note:** if Gunbot's core returns an API-key error when the strategy asks for public trades, Wick Magic now reads the same public tape from Binance's public feed instead, so tape confirmation keeps working.

### 🔄 True Bidirectional Logic

Because this is Futures, the OrderFlow engine understands direction:
- **Going Long:** You want a bullish OB imbalance (+). You fear hitting resistance levels. You DCA when price drops.
- **Going Short:** You want a bearish OB imbalance (-). You fear hitting support levels. You DCA when price rises.

The bot handles this inversion automatically. It doesn't just reverse the math; it reverses the market psychology.

---

## 🔹 2. The Machine Learning Engine

One of the most powerful parts of the OrderFlow Magic is that it **calibrates itself autoMagically** using a custom Genetic Algorithm (GA).

### What is a Genetic Algorithm?

A Genetic Algorithm borrows the idea of natural selection. Instead of hard-coding a fixed rule like "buy when imbalance > 0.35", the strategy:
1. Proposes many **candidate buy/sell thresholds**.
2. Tests them against **this pair's own recent market history**.
3. Keeps the candidates that would have traded best and **evolves** new ones from them.
4. Repeats until a clear winner emerges, which becomes the live trading threshold.

The GA trains on the same signal the live entry gate reads, so what it learns is what the bot actually trades on.

This means on `ETH-USD` the GA might settle on `buyTh: 0.52` while on `BTC-USD` it settles on `buyTh: 0.38`. No manual tuning needed. It recalibrates every 4 hours, immediately if ATR volatility shifts, and **early whenever the market has been running strongly in one direction**, so the thresholds never go stale in the middle of a sustained pump or dump.

**What you see in the sidebar:**
- `🧬 GA samples` — how many candles have been collected for training.
- `🟢 Buy threshold` — the GA's current calibrated entry level.
- `🔴 Sell threshold` — the GA's current calibrated exit level.

**Warmup Sampling**
When you add a brand new pair, the GA starts with zero samples. By default, **Warmup Sampling** is enabled — this blocks new orderflow entries until enough calibration samples have been collected (default 180 samples, one per candle: about 15 hours on 5m candles, 45 hours on 15m). This ensures your very first trade fires with properly calibrated thresholds, not blind guesses. Samples are saved with the pair, so a Gunbot restart does not start the count again. The `🧬 GA samples` tile shows the progress.

---

## 🔹 3. Support & Resistance Confluence (Futures Adapted)

Even with a perfect orderflow signal, entering in the middle of nowhere is reckless. Wick Magic adds a **multi-timeframe S/R gate**.

When S/R Confluence is enabled, orderflow entries are only allowed when the price is **near one of these confirmed zones**. But because this is Futures, it protects you bidirectionally:
- **In a Long:** It will **block** you from opening a long if you are right underneath an HTF Resistance.
- **In a Short:** It will **block** you from opening a short if you are right on top of an HTF Support.

**Daily Level Authority (v1.3.1)**
Support and resistance levels from the **daily timeframe** are always respected by the entry gate — even when they don't overlap with levels from other timeframes. A 1D support with 13 touches and high significance is a structural level that shouldn't be ignored just because the 5m and 1h pivots didn't land in the same zone. Before v1.3.1, these single-timeframe daily levels were invisible to the entry engine despite being displayed on the chart. Now they carry full gating authority alongside confluent zones.

**4h-Only Levels (optional)**
When price moves into a brand-new range, daily pivots may not have formed yet, and the entry gate would have nothing to work with. **Allow 4h-Only S/R Levels** (on by default) lets the gate also accept standalone levels from the long timeframe when no daily or confluent level is near price.

**S/R Proximity Gate (Entries)**
By default a **fresh entry** is only allowed when price is inside, or within **S/R Proximity (%)** of, a qualifying level (confluent, daily, and 4h-only when that option is on). Switch **S/R Proximity Gate (Entries)** off if you want fresh entries to be allowed anywhere. Smart S/R Bias and the S/R Direction Exit keep working, and DCA re-entries still require a nearby level. The sidebar `🏗️ S/R gate` tile shows `PROXIMITY OFF` in that case.

**S/R Zone Exhaustion (The DCA Shield)**
When price oscillates around the same support/resistance zone, the orderflow signal can fire multiple re-entries (DCA) at essentially the same price. You end up stacking leverage without any real progression.

**Max Re-Entries per S/R Level** solves this. Once you exhaust your allowed entries at a specific price band, new re-entries are blocked until price reaches the **next distinct structural level**.

---

## 🔹 4. Smart S/R Bias (Direction Gate)

Standard S/R Confluence only gates *whether* to enter near a zone. **Enable Smart S/R Bias** goes one step further — it gates *which direction* you can enter based on where price is relative to nearby zones.

**How it works**

| Price position | Zone type | Bias | Effect |
|---|---|---|---|
| Above a support zone | Support | **LONG only** | SHORT entries blocked |
| Below a support zone (confirmed break) | Support → Resistance | **SHORT only** | LONG entries blocked |
| Below a resistance zone | Resistance | **SHORT only** | LONG entries blocked |
| Above a resistance zone (confirmed break) | Resistance → Support | **LONG only** | SHORT entries blocked |

**Multi-Level Analysis (v1.3.1)**

Previous versions only looked at the single nearest S/R level. Starting in v1.3.1, Smart S/R Bias looks at **all levels within proximity** and builds a consensus from them, instead of trusting only the closest one. Major structural zones carry more authority than minor intraday levels.

This means a strong daily support sitting slightly further away can override a minor short-term resistance that happens to be closer. When nearby zones clearly disagree, the zone is treated as **contested** and entries are blocked in both directions until the picture clears.

**Break Confirmation**
A price crossing a zone is **not enough** to flip bias. The bot waits until **Break Confirmation Candles** have fully closed on the other side of the zone before considering the break confirmed. Until then, entries in the breakout direction are blocked (ambiguous zone).

**Each level confirms on its own timeframe (v1.5.16).** A break of a 4h level is confirmed with 4h candles, a break of a daily level with daily candles. Before, a few 5-minute closes under a 4h support could turn it into resistance and allow a short right on the floor. If the candles for that timeframe are not available yet, the break simply counts as not confirmed.

This prevents trading false breakouts where price spikes through a level and immediately reverses.

**Rules applied to new entries only.** Rebuys and DCA into an existing position are never affected by Smart S/R Bias.
**Requires S/R Confluence enabled** — Smart S/R Bias reads from the same multi-timeframe confluence engine.

### 🔄 S/R Direction Exit (v1.3.1)

Smart S/R Bias prevents bad entries — but what about positions that already exist? If the market structure shifts after you enter, the strategy needs a way to recognize it's on the wrong side and get out early rather than waiting for a full stop loss.

**S/R Direction Exit** is a safety net for exactly this scenario. It is **off by default**. When enabled, it monitors open positions against the live S/R bias and closes them early if three conditions align:

1. **Wrong side detected** — the S/R bias says LONG but you're in a SHORT (or vice versa). This happens when price bounces off a strong support/resistance that wasn't there when you entered, or when the landscape shifts after your entry.

2. **Imbalance confirms the reversal** — the live orderflow imbalance has flipped in the direction of the S/R bias. This prevents exiting on a temporary wick that touches a level but doesn't generate real buying/selling pressure.

3. **Position is small** — only fires for positions up to **Direction Exit Max Position (×)** times a single trade's margin (range 1–10). The idea is: if the strategy just entered (1–2 trades in), we detect the mistake quickly and cut it. Larger positions with multiple re-entries are managed by the normal exit engine. If you want it to stay active after several DCAs, set it to 1 + the number of DCAs you allow, plus 1 of headroom (e.g. 6 DCAs → 8).

The exit allows a configurable loss defined by **Direction Exit Max Loss (%)**. The position is small (capped by the max multiplier), so the absolute loss is bounded. The default of 2 is enough to escape most wrong-side entries within the first few candles of the reversal.

**Direction Exit Loss Mode**
The maximum loss can be measured in two ways:

| Mode | Meaning |
|---|---|
| `price` (default) | Percentage of **price change** from your entry. Independent of leverage. |
| `margin` | Percentage of the **margin you committed**. This is the real risk on your position and scales with your leverage automatically. |

Example with 5x leverage: a -2% price move is a -10% margin loss. In `margin` mode, a limit of 2 would trigger at a -0.4% price move, while in `price` mode it would wait for -2%.

**Direction Exit Timeframe**
Choose which S/R levels the exit is allowed to react to:

| Setting | Reacts to |
|---|---|
| `all` (default) | Every detected level, including short-term ones |
| `long` | Only higher-timeframe levels |
| `daily` | Only daily levels. The most conservative choice: it ignores intraday noise entirely. |

**Direction Exit Strict Timeframe** (on by default) — with Timeframe `long` or `daily`, levels that were merged with a short-term level are ignored, so the exit really only reacts to the higher timeframe you picked.

The sidebar tile shows the timeframe in use, for example `ARMED · 1D`. If the exit is enabled but S/R Confluence is off, the bot logs why it cannot run.

**Direction Exit Min Hold (candles)**
A minimum time in position, in candles of the main period, before the Direction Exit may close. Default **10** (range 0–20, `0` = off). This stops the exit from cutting a fresh entry on the first wobble around a level.

**Direction Exit Imbalance Mode**

| Mode | Meaning |
|---|---|
| `threshold` (default) | The order-book imbalance must cross the same calibrated exit threshold the OrderFlow exit uses. |
| `sign` | Any imbalance against the position counts. Previous behavior, very sensitive. |

**Direction Exit Confluence Confirmation** (off by default)
Adds one more confirmation before closing: the Confluence Score must also agree that the trend has turned against the position (it uses **Confluence Min Score**). Works with any Institutional Trend engine, not only `confluence`.

**Levels that are both support and resistance**
A level that acts as both support and resistance only counts toward an exit once the closes of the exit timeframe confirm on which side price really is. Until then it stays neutral. Entries are unchanged.

After triggering, a cooldown of 3 candles prevents re-triggering on the same move.

### 🔒 Direction Exit Re-Entry Lock (Experimental)

After a Direction Exit the move often keeps going, and a normal entry signal can reopen the same side a few candles later, only to be cut again. **Direction Exit Re-Entry Lock** (in the *Experimental & Logging* tab, off by default) prevents that loop:

* After a Direction Exit, the bot **does not reopen the same side** until price closes back beyond the broken S/R level, or 24 hours pass.
* The opposite side is not affected.
* Requires **S/R Direction Exit** to be enabled.

**On exchanges using limit orders** (like dYdX v4 with the Limit Orders setting enabled), the exit respects your order type — it places a limit order with slippage tolerance and tracks the fill through the standard pending-order system, just like any other exit.

---

## 🔹 5. Bull & Bear Trap Detection

### How It Works

Markets fake moves to liquidate high-leverage traders. A bull trap is a sharp push upward that quickly reverses. A bear trap is a sudden drop that quickly bounces back.

Wick Magic cross-checks the order book shape against the actual tape. If the book is showing one direction but real executed trades contradict it, the entry and the re-buy are blocked before you get caught in the fake move: LONG positions skip bull traps, SHORT positions skip bear traps.

You’ll see 🪤 Trap guard: CLEAR, 🐂 Bull trap or 🐻 Bear trap live in the sidebar.

---

## 🔹 6. Institutional Absorption

### What It Detects

When large market makers defend a price level, they absorb incoming pressure without allowing the price to break. This shows up as:
- High volume pushing against a level.
- Price is barely moving.
- Strong bid/ask side holding in the order book.

Wick Magic detects this pattern and uses it as **extra confirmation** for entries. Best used on major pairs (BTC, ETH, SOL) where institutional liquidity is thick.

---

## 🔹 7. Institution Hours

### Session Gating Logic

Crypto trades 24/7, but institutional volume isn't evenly distributed. The bulk of real order flow concentrates during the **London session** through the **New York close** (7–21 UTC). Outside those hours, order books are thinner, and spoofing is common.

- **Scout mode** (default off-hours) — entries are still possible, but the conviction bar is raised. The orderflow threshold is multiplied by 1.4x (40% stricter) and Institutional Absorption detection is forced on. Only the cleanest, highest-conviction signals get through.
- **Block mode** — zero entries allowed outside of institutional hours. Safe and simple.

**Weekend Mode**
Weekends are usually thin and spoof-prone, so they have their own setting:

| Weekend Mode | Behavior |
|---|---|
| `scout` (default) | Raised thresholds all weekend |
| `block` | No entries on weekends |
| `full` | Weekends are treated like weekdays |
| `weekends-only` | Weekdays always trade at full power, and the scout restrictions apply **only on weekends**. The session window is ignored on weekdays. |

*Note: Sells, partial exits, and trailing stops are NEVER affected by Institution Hours. You always take profits 24/7.*

---

## 🔹 8. Cross-Exchange Signal Pair

*Trade on Hyperliquid. Read the market on binance Futures. Best of both worlds.*

**The Problem: Not All Exchanges Are Equal**
Hyperliquid, dYdX v4, Binance Futures, Kraken Futures and AsterDex all give live tape (PTH), so on those exchanges you do not need a Signal Pair. It is useful when the pair you trade is thin (low volume, few trades) and a more liquid market of the same coin gives a cleaner signal, or on an exchange without tape. Check the `🔬 PTH trades` tile: if it shows trades without the 📡 icon, the tape comes from your own pair.

**Signal Pair** and **Signal Exchange** solve this permanently. They let you point the OrderFlow engine at a completely different pair and exchange as its **data source**, while the actual trades still execute on your configured futures exchange.

**How it works**
1. You configure `Signal Pair: USDT-ETH` and `Signal Exchange: binanceFutures`.
2. On every strategy tick, the bot reads the **live order book** and **PTH tape** from Binance Futures' `USDT-ETH` market via Gunbot's internal ledger.
3. All signal calculations — imbalance score, GA calibration, trap detection, iceberg detection — run against binance data.
4. The resulting buy/sell signal is applied to your Hyperliquid `USD-ETH` position.

You get the full two-layer OrderFlow signal (OB + PTH) with the execution quality of Hyperliquid's native cross-margin engine.

**Requirements**
- The signal pair **must be cycling in Gunbot** on the source exchange. The strategy fetches its data from Gunbot's internal ledger, which is only populated for active pairs. A dedicated cycling pair or a second active pair on the same Gunbot instance both work.
- If Signal Exchange is left empty, the bot defaults to the same exchange as the trading pair. This is useful for same-exchange signal routing (e.g., read a more liquid pair's OB to gate a low-cap pair on the same DEX).
- If both parameters are empty, the feature is fully disabled. Zero code path change, zero regression on existing configurations.
- **Signal Exchange** is the Binance Futures exchange: `binanceFutures` or `binancefutures`, upper or lower case doesn't matter. `binance` is Binance Spot, a different market.
- The source pair only has to cycle. Set **Open Positions Enabled** to `false` on it and it never opens a trade.

**Same-Exchange Mode**
Signal Pair also works within the same exchange. For example, if you trade a low-volume altcoin futures pair but want to use a more liquid pair's order book as the signal source, the same config applies with Signal Exchange left empty. The key requirement remains: the signal pair must be cycling.

**Sidebar**
When active, a dedicated tile appears in the sidebar immediately after the GA samples row:

```text
📡 Signal Pair    USDT-ETH @ binanceFutures

```

The `@ binanceFutures` suffix only appears when the signal exchange differs from the trading exchange. The tooltip confirms which pair and exchange are being used as signal source. The tile is hidden entirely when the feature is disabled.

---

## 🔹 9. Market Regime Filters

*A perfect OrderFlow signal in the wrong market is still a bad trade. These four filters decide whether the market is worth trading at all.*

OrderFlow reads pressure in the book. But pressure means different things in different conditions: in a dead market a small imbalance is noise, in a frenzy a large imbalance can be a trap, and in a flat range there is simply no trend to ride. The Market Regime Filters look at **how the market is behaving** and either raise the bar for entries or block them completely.

| Filter | What it looks at | What it does | Default |
| --- | --- | --- | --- |
| **⚡ Volatility Percentile Gate** | Current ATR against its own recent history | Multiplies entry thresholds by a factor you choose when volatility is unusually high | OFF |
| **📊 ATR Strength Classifier** | Current ATR against its rolling average | Raises entry thresholds slightly in very quiet and very violent markets | OFF |
| **📉 ROC Momentum Filter** | Candle-by-candle rate of change | Blocks a fresh entry when the move is losing steam | OFF |
| **🌀 Chop Guard** | ADX trend strength | Blocks fresh entries entirely while the market has no trend | OFF |

**How they combine**
* The two **threshold-based** filters (Vol Gate and ATR Strength) **stack** with each other and with the Institution Hours scout multiplier. If several are active at once, all multipliers apply.
* The two **blocking** filters (ROC Momentum and Chop Guard) only look at **fresh entries with no open position**. They never touch DCA, partial closes, trailing or any exit.
* All four are **off by default** and are never overwritten when you switch presets.
* In the editor, ATR Strength, ROC Momentum and Chop Guard live together in the **Protections** tab. The Volatility Percentile Gate stays in the *Orderflow Mode* tab.

---

### ⚡ Volatility Percentile Gate

*Automatically raises entry thresholds when the market gets too choppy. Fewer entries in chaos, full power in clean conditions.*

**What It Does**

In high-volatility environments, the orderbook imbalance signal generates more noise — false breakouts, whipsaws, and traps become more frequent. The Volatility Percentile Gate watches the ATR (Average True Range) over a rolling window of recent candles and compares the current ATR to its own history. If the current ATR is higher than a configured percentile of that history, the entry thresholds are automatically raised, making it harder for the OrderFlow signal to trigger a new entry.

This is **not** the same as the GA recalibration that fires every 4 hours when ATR shifts — that retrains the thresholds entirely. The Vol Gate is an **overlay** that temporarily multiplies the existing thresholds in real-time. When volatility cools down, the gate deactivates and thresholds return to normal instantly.

**How It Works**

1. The bot keeps a rolling history of recent ATR values (**Vol Gate Lookback**).
2. It shows where today's volatility sits in that history as a percentile (P0 = calmest, P100 = most violent).
3. If it is above your **Volatility Percentile Gate**, the entry thresholds are multiplied by the **Vol Gate Threshold Multiplier**.
4. This makes entries harder to trigger — the imbalance needs to be stronger to pass the gate.

The gate stacks with the Institution Hours scout multiplier and the ATR Strength Classifier. If several are active at the same time, all multipliers apply.

**Warmup Period**

The gate needs a minimum of **20 ATR samples** before it activates. Until then, the sidebar shows `warming (X/20)` and no filtering is applied. The warmup speed depends on the selected timeframe:

- **`period`** (e.g. 5m candles) → 20 samples in ~100 minutes. Fastest warmup, reacts to intra-candle spikes.
- **`long`** (e.g. 4h candles) → 20 samples in ~3.3 days. Smoother, detects sustained regime changes.
- **`daily`** (1D candles) → 20 samples in ~20 days. Broadest macro view.

**Recommendation:** Use `period` for protection against sudden dumps/pumps (reacts immediately). Use `long` for filtering prolonged choppy regimes. The `period` timeframe is the best general-purpose choice because the gate is designed to raise entry thresholds — you want it to react fast when volatility spikes, not hours later.

**Example — USDT-ZEC on Binance Futures**

```text
Volatility Percentile Gate:     80
Vol Gate Lookback (candles):    100
Vol Gate Threshold Multiplier:  1.5
Vol Gate Timeframe:             period
```

The bot collects the last 100 ATR values from 5-minute candles. If the current ATR is higher than 80% of those values (P80+), the GA thresholds are multiplied by 1.5×.

Normal conditions: GA says `buyTh = 0.35` → entry fires at imbalance ≥ 0.35.
Vol Gate active (P85): `buyTh = 0.35 × 1.5 = 0.525` → entry needs imbalance ≥ 0.525 to fire.

Result: in calm markets you trade normally; when ZEC starts whipsawing, the bot demands a much stronger signal before risking capital.

**Sidebar**

```text
⚡ Vol Gate    P45 / 80                  ← ATR at percentile 45, below gate (80). Normal trading.
⚡ Vol Gate    P88 / 80 ⚠️×1.5           ← ATR at percentile 88, ABOVE gate. Thresholds raised ×1.5.
⚡ Vol Gate    P72 / 80 (long)           ← Using 4h ATR. Normal trading.
⚡ Vol Gate    warming (15/20)           ← Not enough samples yet. No filtering applied.
```

When disabled (set to 0): the tile does not appear.

---

### 📊 ATR Strength Classifier

*Not every quiet market is safe and not every fast market is good. The classifier tells the bot which one it is in.*

**What it does**
The ATR Strength Classifier compares the current ATR with its own rolling average and puts the market into one of **five intensity levels**:

| Level | Meaning | Effect on entries |
| --- | --- | --- |
| 💀 **Dead** | Volatility at or below its normal average, market is asleep | Slightly higher bar |
| 🟡 **Weak** | Just above average, still sluggish | Marginally higher bar |
| 🟢 **Average** | Normal conditions | No change |
| 🔵 **Strong** | Healthy, trending volatility | No change |
| 🔴 **Rekt** | Extreme volatility spike | Clearly higher bar |

The idea is simple: entries are easiest to trust when volatility is normal or healthily trending. At both extremes the order book is less reliable, so the OrderFlow imbalance has to be a little stronger before the bot commits.

**Difference to the Volatility Percentile Gate**
* The **Vol Gate** only reacts to *high* volatility and uses a factor **you** configure.
* The **ATR Strength Classifier** reacts to *both* ends of the scale, needs no factor and is fully automatic.
* Use one, the other, or both. They stack.

**Warmup**
The classifier needs at least **10 candles** of ATR history before it classifies. Until then the tile shows `⏳ WARMING`.

**Parameters**

| Parameter | Default | Description |
| --- | --- | --- |
| **ATR Strength Classifier** | `false` | Master switch. |
| **ATR SMA Period** | `50` | Number of candles used for the rolling ATR average. Higher = steadier baseline, slower to adapt. Lower = more reactive. Minimum 10. |

**Sidebar**

```text
📊 ATR Strength    🟢 AVERAGE ×1.00      ← normal conditions, thresholds untouched
📊 ATR Strength    💀 DEAD ×1.xx         ← sleepy market, entry bar raised
📊 ATR Strength    🔴 REKT ×1.xx         ← extreme volatility, entry bar raised
📊 ATR Strength    ⏳ WARMING ×1.00      ← collecting candles, no effect yet
```

The `×` value is the multiplier currently applied to the OrderFlow entry thresholds. When the classifier is disabled the tile does not appear.

---

### 📉 ROC Momentum Filter

*Do not chase a move that is already running out of breath.*

**The problem**
OrderFlow can fire a perfectly valid entry at the tail end of a move. Price is still travelling in your direction, but every candle is smaller than the one before it. By the time your order fills, the impulse is over and the market is about to pause or reverse.

**What it does**
The ROC (Rate of Change) Momentum Filter measures how much price moved candle after candle. If the **last N readings are all shrinking in size**, the move is fading and the fresh entry is blocked. The bot then waits for a new burst of momentum before it is allowed to enter.

**Important details**
* Only checks **fresh entries** (no open position). DCA and exits are never affected.
* Only blocks when the latest move is **in your entry direction**. A shrinking move against your direction is a recovery, not a fade.
* Tiny wiggles are ignored. The strongest reading in the window must reach the minimum magnitude before the check activates.

**Auto-Override on Confluence Trend**
When **Institutional Trend Engine** is set to `confluence`, you can enable *Auto-Override on Confluence Trend*. If the Confluence engine already clearly supports your entry direction, a single-candle momentum wobble is treated as noise and the veto is skipped. Use this if the filter keeps vetoing entries during confirmed trending moves.

**Parameters**

| Parameter | Default | Description |
| --- | --- | --- |
| **ROC Momentum Filter** | `false` | Master switch. |
| **Auto-Override on Confluence Trend** | `false` | Skip the veto when the Confluence trend already agrees with the entry direction. Only has an effect when the Institutional Trend Engine is `confluence`. |
| **ROC Candle Span** | `1` | Number of candles between each ROC measurement. 1 compares each close with the previous close. Raise it for smoother readings on noisy pairs. |
| **ROC Lookback Bars** | `3` | How many consecutive readings must all be shrinking to trigger the block. Range 2–6. |
| **ROC Min Magnitude %** | `0.2` | Minimum size of the strongest reading before the deceleration check activates. |

**Sidebar**

```text
📉 ROC Filter    ✅ Active | p1 b3 ≥0.2%
```

Read it as: span 1 candle, 3 bars, minimum magnitude 0.2%. When a block happens, the **🚦 Entry Gate** tile shows `⛔ BLOCKED BY ROC ACCEL`.

---

### 🌀 Chop Guard

*If there is no trend, there is nothing to trade.*

**The problem**
In a flat, ranging market the order book flickers constantly. Imbalance readings cross your thresholds again and again, entries fire, price goes nowhere and stops get hit. A threshold multiplier alone can still let some of those signals through.

**What it does**
Chop Guard is a **hard block**. It reads the **ADX** (trend strength) from Gunbot for the pair. While ADX stays below your floor, the market has no real directional trend and **all fresh OrderFlow entries are blocked**. As soon as ADX rises back above the floor, entries are allowed again.

**Important details**
* ADX is calculated on the pair's own **Candle Period (min)**, not on a higher timeframe. Choose the period you want the guard to read.
* Only affects **fresh entries**. Open positions, DCA and exits are untouched.
* Requires **Orderflow Mode** enabled. It has no effect on the classic TA entry path.
* If Gunbot has no ADX reading yet, the guard **fails open**: it does not block, and the tile tells you it is not protecting at that moment.

**Choosing the floor**
* **Lower floor** — blocks only the flattest conditions.
* **Higher floor** — also blocks weak trends. More conservative, fewer entries.
* The default of `18` targets clearly sideways markets. Pairs that whipsaw a lot around their stop levels usually benefit from it.

**Parameters**

| Parameter | Default | Description |
| --- | --- | --- |
| **Chop Guard** | `false` | Master switch. |
| **ADX Floor** | `18` | Fresh entries are blocked while ADX is below this value. |

**Sidebar**

```text
🌀 Chop Guard    ✅ OK · ADX 27.4 / 18           ← trend is strong enough
🌀 Chop Guard    ⛔ BLOCKING · ADX 14.2 / 18     ← sideways, entries held back
🌀 Chop Guard    ⚪ N/A (position open)           ← guard only gates fresh entries
🌀 Chop Guard    ⏳ NO DATA                       ← no ADX yet, NOT protecting right now
```

If Chop Guard is enabled while Orderflow Mode is off, the tile reads `⚪ OFF (Orderflow only)`, to make clear it is doing nothing.

Hover the tile to see how long ago the guard last blocked an entry and how many blocks it has made since the process started.

---

### 👻 Shadow Entry (Experimental)

*Don't sell the low of a pullback. Don't buy the top of a bounce.*

OrderFlow entries follow the flow. Sometimes that means a new short opens at the low of a pullback right before price bounces, or a long opens at a local top.

**Shadow Entry** (*Experimental & Logging* tab, off by default) makes a fresh entry wait. Before a new **short**, the bot follows an imaginary **long** from the current price. The real short only opens once that imaginary long would have closed with your **Minimum Profit**, so price has already moved up and the short starts nearer the top. Longs work the other way round.

* Only **fresh entries** wait. Rebuys and DCA of an open position are not affected.
* Expect **fewer entries**, at better prices.
* Your normal entry rules still apply on top.

**Sidebar:**

```text
👻 Shadow entry    waiting virtual          ← the imaginary opposite trade has just started
👻 Shadow entry    WAIT vLONG 0.12% / 0.30% ← it has made 0.12% of the 0.30% it needs, entry held back
👻 Shadow entry    OK vLONG 0.31% / 0.30%   ← target reached, the short may open on the next signal
👻 Shadow entry    n/a                      ← a position is open, nothing to wait for
```

The log shows `OF ENTRY blocked by Shadow Entry` while it holds an entry back.

> **Tip:** try it on one pair first. It shines in ranges with sharp pullbacks. In a strong one-way trend it can make you wait longer.

### 🚦 Entry Gate — Why Isn't It Entering?

Every fresh entry has to pass several gates: GA warmup, session hours, S/R proximity and bias, trap guard, tape confirmation, absorption, volume, momentum, chop and, when enabled, the Confluence Entry Gate. When several protections are active it can be hard to tell which one is holding the bot back.

The **🚦 Entry Gate** tile in the sidebar answers that question. It shows the **first gate that rejected the current tick's entry attempt**:

```text
🚦 Entry Gate    ✅ CLEAR                        ← nothing blocked, an entry can fire when the signal is there
🚦 Entry Gate    ⛔ BLOCKED BY CHOP GUARD        ← the gate that said no
🚦 Entry Gate    ⛔ BLOCKED BY SMART SR
🚦 Entry Gate    ⚪ N/A (position open)           ← DCA has its own gates, shown in their own tiles
```

Possible gate names include `GA WARMUP`, `INST HOURS`, `INST VOLUME`, `SR PROXIMITY`, `SMART SR`, `TRAP GUARD`, `PTH TAPE`, `ABSORPTION`, `ROC ACCEL`, `CHOP GUARD`, `CONFLUENCE GATE`, `CIRCUIT BREAKER` and `UNEXPLAINED FLAT`. Hover the tile for extra detail on the block.

> **`UNEXPLAINED FLAT`** means the position disappeared on the exchange without any of the strategy's own exits closing it (for example a manual close, or an order that filled while Gunbot was down). The bot waits a short cooldown before entering again, so it never stacks a new position on top of something it did not see happen.

> **Support tip:** if a user reports "the bot is not entering", the Entry Gate tile is the first thing to check.

---

## 🔹 10. Kill Position — USD Hard Stop & Trailing Stop

*Your last line of defence. Independent of everything. Always watching.*

### What It Is

Kill Position is an emergency exit mechanism that monitors your **unrealized PnL in USD** on every strategy tick, independently of all other logic — trend state, OF signal, DCA counter, cooldowns, nothing affects it. If the position hits the configured threshold, it closes immediately at market.

It is not a stop-loss in the traditional sense. It does not interact with the normal exit path. It runs **first**, before any other check, and returns immediately after closing. Think of it as a circuit breaker.

The uPnL value is read **directly from the exchange adapter** (Hyperliquid, dYdX, Binance, Kraken, AsterDex) — it already includes accumulated funding fees. This is your true net exposure at the time of the check, not a guessed calculation.

### Kill Position Mode

Kill Position supports two modes, selectable via **Kill Position Mode** in the GUI:

**USD Mode (default)** — Fixed dollar thresholds. You set a flat USD amount for the hard stop, trail distance, and take profit. Simple and predictable: "$100 stop means $100 stop" regardless of the pair or volatility.

**ATR Mode** — Dynamic thresholds that auto-scale with volatility and position size. Instead of a fixed dollar amount, the stop/trail/TP are calculated as:

```
threshold = multiplier × ATR × position_qty
```

This means on a volatile pair like USDT-ZEC with a high ATR, the stop is naturally wider than on a stable pair like USDT-BTC. As volatility contracts, the stop tightens automatically. No manual tuning needed per pair.

**Which ATR? (KP ATR Timeframe, v1.5.22)** The ATR can follow one of three timeframes:

| Value | Use it for |
| --- | --- |
| `period` | Default, same as before: the pair's own candle period (e.g. 5m). Tight stops for scalping. |
| `long` | The long period (Period Long of your preset: 1h on the `_fast` presets, 4h on the others). Wider and steadier stops for positions held for hours. |
| `daily` | Daily candles. The widest stop, for multi-day holds. |

Whatever you choose, the same value drives the engine, the chart lines, the sidebar, the DCA Guard and the native stop of the Exchange Safety Net, so all of them always show the same level.

**USD and ATR together.** In ATR mode, **Kill Position Loss (USD)** still acts as a **safety floor**: the hard stop uses whichever is larger, the ATR threshold or this USD value. A quiet, low-volatility stretch can therefore never shrink your stop below the minimum you set.

**Kill Position Loss** accepts decimals (e.g. `0.5`). `0` is not allowed: it is read as the default `100`. With a small trade size use a small floor (e.g. `0.5`) so the ATR distance decides the stop. The stop is measured from your **average entry**, so after a DCA it moves with it. The native stop of the Exchange Safety Net follows the same level in ATR mode.

**Example — USDT-ZEC on Binance Futures (ATR Mode):**

```text
Kill Position Mode:              ATR
KP ATR Hard Stop Multiplier:     2.2
KP ATR Trail Distance Multiplier: 1.4
KP ATR Take Profit Multiplier:   3.0
```

If ZEC's current ATR is $1.50 and your position is 10 ZEC:
- Hard stop = 2.2 × $1.50 × 10 = **-$33.00** (kills if uPnL drops to -$33)
- Trail distance = 1.4 × $1.50 × 10 = **$21.00** from peak uPnL
- Take profit = 3.0 × $1.50 × 10 = **+$45.00** (kills at +$45 profit)

Next day, ZEC volatility drops and ATR becomes $0.80:
- Hard stop auto-tightens to 2.2 × $0.80 × 10 = **-$17.60**
- Trail distance tightens to 1.4 × $0.80 × 10 = **$11.20**
- Take profit tightens to 3.0 × $0.80 × 10 = **+$24.00**

No config change needed — it adapts by itself.

**Mode 1: Hard Stop (Kill Position Loss (USD))**
Define a maximum tolerable loss in USD. If unrealized PnL drops to or below the negative of your Kill Position Loss (USD), the position is closed at market immediately. In ATR mode, this threshold is calculated dynamically from **KP ATR Hard Stop Multiplier**. With [Risk Per Trade %](#-risk-per-trade--auto-size) on, the hard stop is exactly your risk per trade instead (tagged `[Risk]` in the sidebar).

```text
Enable Kill Position (uPnL Stop): true
Kill Position Loss (USD):         100      ← close if uPnL <= -$100 (USD mode)
```

* **Kill Position Loss must fit your position size.** The stop is placed where your unrealized loss reaches this amount, so its distance from your average entry is *Loss ÷ position size*. If the loss is close to or larger than your margin (position value ÷ leverage), liquidation comes first and the stop never acts. In ATR mode this USD value is the minimum, so a large value also overrides the ATR distance. Rule of thumb: $100 position at 5x → margin $20 → use a loss of about **$8–15**, not $100.


**Mode 2: Trailing Stop (Enable Trailing Stop)**
The trailing mode adds a **profit-protection layer** on top of the hard stop. The bot continuously tracks the **peak unrealized PnL** reached during the life of the position. If the current uPnL drops more than your Trail Distance below that peak, the kill fires. In ATR mode, the trail distance is calculated from **KP ATR Trail Distance Multiplier**.

```text
Enable Kill Position (uPnL Stop): true
Enable Trailing Stop:             true
Trail Distance (USD):             50   ← close if uPnL drops $50 from peak (USD mode)
```

**Trail Activation (v1.4.2)**
A trailing kill must never turn a brand-new position into an instant loss. That is why the trail only **arms once profit has reached the activation level**:

* **USD mode:** **KP Trail Activation (USD)**
* **ATR mode:** **KP ATR Trail Activation Multiplier** (× ATR × position quantity)

* **Default `0` = safe automatic behavior.** The activation is set equal to the trail distance, so the earliest possible trail exit is **break-even, never a loss**.
* **Values lower than the trail distance are raised automatically** to it. You will see a one-time log line and a `⚠️` marker on the sidebar tile.
* **Set it higher than the trail distance** for a profit-only exit. Example: trail distance $3 and activation $5. The trail arms at +$5 and the earliest possible exit is +$2.
* The trailing level **never goes below $0**. The trailing stop can never close a position at a loss. Loss protection is the job of your hard stop.
* **v1.5.16:** the trail arms only when the **current** open profit reaches the activation level, and once armed it stays armed until the position closes. On positions that stay open for hours it can no longer arm late, with the trade already in loss, and close it right away.

**Mode 3: Flat USD Take Profit (Kill Position Take Profit (USD))**
A fixed dollar profit target independent of ROE percentage. If your unrealized PnL reaches +$X, the position closes immediately at market — no trailing, no waiting for an OF signal. In ATR mode, use **KP ATR Take Profit Multiplier** (set to 0 to disable).

```text
Enable Kill Position (uPnL Stop): true
Kill Position Take Profit (USD):  30   ← close as soon as uPnL >= +$30 (USD mode)
```

All three modes are independent and can be combined. Hard stop and trailing run in parallel. Take profit fires on its own.

**Interaction with other features**

* Kill Position runs **before** the OrderFlow check, trailing stop, partial sell logic, dump protection, and all other exits.
* It fires on every tick while a position is open. There is no cooldown between checks.
* The peak tracker resets to zero automatically when the position is fully flat.
* On Hyperliquid you can mirror this stop on the exchange itself with the [Exchange Safety Net](#-12-exchange-safety-net-hyperliquid).
* A **GUI notification** fires at the moment the kill triggers, displaying the reason (hard stop, trailing stop, or take profit) and the exact PnL at close.
* When ATR mode is active, the logs include the full formula (e.g. `2.2×ATR×qty`) for easy diagnostics.
* **Rejected closes are retried (Hyperliquid, v1.5.21).** If the exchange rejects the close order, for example because your API wallet expired, the log shows `ORDER_REJECTED`, a red notification fires and the close is retried on the next tick. Nothing is booked (cooldown, Win Streak, Circuit Breaker) until the position is really closed. If you see it, renew your API wallet first.

**Sidebar**

When ATR mode is active, the sidebar shows the `[ATR]` tag and the calculated thresholds:

```text
🔪 Kill Position    $-2.10 / -$33.0 [ATR] | TP +$45.0 | Trail: peak $12.3 → stop $-8.7
```

When USD mode is active: `🔪 Kill Position    $-2.10 / -$100 | Trail: peak $12.3 → stop $-37.8`
With Risk Per Trade: `🔪 Kill Position    $-2.10 / -$20.00 [Risk] | Trail: peak $12.3 → stop $-8.7`
When disabled: `🔪 Kill Position    OFF`
A `⚠️` at the end of the tile means the trail activation was automatically raised to the trail distance.

**Chart:** while a position is open, the chart shows a `🔪 Kill Stop` line (with an `[ATR]` tag in ATR mode) at the price where the hard stop fires, and a `🔪 Trail` line once the trailing kill is armed. See [Chart Lines](#-chart-lines).

### 🏄 Trailing Only Full Close

*Let the winners run. The trail decides when to leave.*

**The problem:** the normal full close takes profit at **Minimum Profit to Exit** (or follows the dynamic trailing). In a choppy market that is exactly what you want. In a trending market it caps every winner: the bot closes at +1% while the move goes +8%.

**What it does:** with **Trailing Only Full Close** on, the Kill Position trailing stop becomes **the only full close in profit**:

* There is **no fixed full close** at Target ROE / Minimum Profit and **no dynamic trailing**.
* The trail **arms at Target ROE** (or at your trail activation, if that is higher), then follows the peak of the move.
* It **never closes below break-even plus fees**, so once armed the trade cannot end in a loss.
* **Partial closes, the hard stop, S/R Direction Exit and [Confluence Flip Exit](#-confluence-flip-exit) keep working as usual.**

**Requirements:** Enable Kill Position **and** Enable Trailing Stop. Without both, the switch does nothing and the normal exits stay in place.

**Example — ETH Long, 1 ETH at $3,000, Target ROE 2%, ATR mode on the `long` (4h) timeframe**

```text
Kill Position:                     true
Enable Trailing Stop:              true
Trailing Only Full Close:          true
Kill Position Mode:                ATR
KP ATR Timeframe:                  long
KP ATR Trail Distance Multiplier:  2
Target ROE (%):                    2
```

With a 4h ATR of $40 the trail distance is 2 × $40 × 1 = **$80**.
* At +2% (uPnL $60) the trade is at Target ROE, but the trail distance is larger, so the trail waits until uPnL reaches **$80** to arm.
* Price runs to $3,250 (peak uPnL $250). The trail sits at $250 − $80 = **+$170**.
* Price pulls back to $3,170: the position closes at **+$170**, almost 6%, where the fixed close would have taken 1%.
* If instead the move stalls right after arming (peak $90), the stop never goes below break-even plus fees: the worst case is a small win, never a loss.

**Viable setups**

| Style | Kill Position Mode | KP ATR Timeframe | Trail Distance | Notes |
| --- | --- | --- | --- | --- |
| **Intraday trend** | ATR | `period` | Multiplier 2–3 | Holds minutes to hours. Keep partials on to bank part of the move. |
| **Swing (4h)** | ATR | `long` | Multiplier 3–6 | Holds hours to days. Pair with Confluence Flip Exit. |
| **Position (daily)** | ATR | `daily` | Multiplier 2–4 | Multi-day holds. Use low leverage, the stop is wide. |
| **Fixed dollars** | USD | — | Trail Distance (USD) | Simple, but the same distance on every pair and in every market. |

> **Tip:** in ATR mode a larger multiplier also means the trail needs more profit to arm. If you want it to arm right at Target ROE, keep the trail distance in dollars close to Target ROE in dollars.

### 🧯 Kill Position DCA Guard

*Never double the position right before the stop.*

**The problem:** a position is close to its Kill Stop, the OrderFlow signal fires an adverse re-entry (DCA) and the position doubles. The stop is measured in USD, so with twice the size it is now only half the price move away, and it fires almost immediately. A real case: a SHORT with uPnL -$2.30 on a -$3 stop re-entered, doubled, and was killed after a ~0.7% move.

**What it does:** when Kill Position is enabled, an adverse OrderFlow re-entry (DCA) is **skipped** if, after that add, less than **Kill Position DCA Guard (%)** of your Kill Position loss would be left before the stop.

```text
Kill Position Loss (USD):      3
Kill Position DCA Guard (%):   50
Current uPnL:                  -2.30   → only $0.70 (23%) of room left → DCA skipped
```

* Works in **USD and ATR mode**. In ATR mode the stop is recalculated with the new position size before deciding.
* **Scale-In adds are not affected** (they only happen while in profit).
* Default **50**, range 0–90, `0` disables it. Preserved when you switch presets.

### Circuit Breaker — Daily Realized PnL Limit

*Prevents runaway losses in a single trading day.*

The Circuit Breaker is a daily safety net that tracks the **accumulated realized PnL** (from full closes, partial closes, and kill position exits) across the entire day. If your realized losses for the day exceed a configured percentage of your CAPITAL, all new entries — both OrderFlow and TA — are blocked until UTC midnight.

This protects against cascading kills: if a pair hits Kill Position three times in a volatile day, the Circuit Breaker stops the bot from opening a fourth position that could lose even more.

**How it works:**
1. Every time a position is closed (full sell, partial sell, Kill Position, Liquidation Guard close, or since v1.5.22 the native stop loss / take profit of the Exchange Safety Net), the real realized PnL of that close is added to the daily accumulator.
2. At UTC midnight, the accumulator resets to zero automatically. The reset happens before any emergency exit of the new day is counted.
3. If the accumulator drops below -X% of CAPITAL, all entries are blocked. Exits and trailing continue normally — the bot can still close positions to protect you, it just won't open new ones. While blocked, the 🚦 Entry Gate tile shows `BLOCKED BY CIRCUIT BREAKER`.

**Example — USDT-ZEC on Binance Futures:**

```text
Circuit Breaker — Max Daily Loss %: 3.5
CAPITAL:                            400
```

Threshold = 3.5% of $400 = **-$14.00**

If ZEC kills at -$8, then re-enters and kills again at -$7, the daily accumulator reaches -$15.00 → exceeds the -$14 threshold → **all entries blocked** until midnight UTC. The bot won't try to catch the falling knife a third time.

Set to `0` to disable (default).

**Sidebar:**

```text
🚨 Circuit Breaker    $-15.00 / -$14.0 ⛔     ← entries blocked
🚨 Circuit Breaker    $-5.20 / -$14.0          ← within limits, normal trading
🚨 Circuit Breaker    OFF                      ← disabled (0%)
🚨 Circuit Breaker    Account-wide             ← Risk Budget on enforce: see the Risk Budget tile
```

The Circuit Breaker protects **one pair**. To protect the **whole account** across many pairs, use the Risk Budget below.

### 🧮 Risk Budget — Account-Wide Risk Control

*Nine pairs, one account, one budget.*

**The problem:** with several pairs on one account, each pair only watches its own losses. Nine pairs can each stay inside their own Circuit Breaker while the account as a whole loses far more than you planned in a day.

**What it does:** **Risk Budget** keeps **one shared budget per exchange** for all your pairs. Before every **fresh entry** it checks:

* the account's **realized loss of the day** and **of the week**,
* plus the **risk of every open position** on the exchange (each position's risk is its Kill Position stop),
* plus the risk of the new entry.

If the new entry fits, it opens normally. If only part of it fits, it is **reduced**. If it does not fit, it is **blocked** and the 🚦 Entry Gate tile shows `BLOCKED BY RISK BUDGET`. Profits of the day do not widen the budget.

**What it never touches:** exits, trailing, Kill Position, partials and DCA are **never blocked**. It only decides about fresh entries.

**Modes (Risk Budget, Futures Safety tab):**

| Value | What happens |
| --- | --- |
| `off` | Default. Nothing changes, each pair works on its own. |
| `monitor` | Calculates everything and logs what it **would** do (`WOULD BLOCK` / `WOULD REDUCE`), but changes nothing. The sidebar tile shows 👁. |
| `enforce` | Entries are really reduced or blocked. |

**With Risk Budget on, two existing settings change meaning:**
* **CAPITAL** (with Risk Capital Source `fixed`) is read as the capital of **the whole account**, not of the pair. It is not added up across pairs: set the same value on every pair.
* **Circuit Breaker — Max Daily Loss %** becomes the **daily limit of the whole account**.

**Limits and resets:**
* **Daily limit:** Max Daily Loss % of the risk capital. Resets at **00:00 UTC**.
* **Weekly limit:** Risk — Max Weekly Loss % (optional, `0` = off). Resets on **Monday 00:00 UTC**.
* The budget survives restarts and AutoConfig pair rotation.

**Risk Capital Source:**

| Value | Capital used |
| --- | --- |
| `fixed` | Your CAPITAL, read as the account's capital. Predictable. |
| `wallet_equity` | Your real account equity, fixed at the start of each day and week so the limits do not shrink with the day's own losses. The budget grows and shrinks with the account. |
| `wallet_free` | Same as `wallet_equity`, and the risk per trade also shrinks as free margin gets used: an automatic brake when many positions are open. |

With the BTC collateral presets CAPITAL is always used. In the wallet modes Compound is not applied to the entry, because the size already follows the account.

**Example — 4 pairs on Hyperliquid, CAPITAL 4,000 on every pair, Max Daily Loss 2%, Risk Per Trade 0.5%**

```text
Daily limit:        2% × 4,000   = $80
Risk per position:  0.5% × 4,000 = $20

Three positions open                     → open risk $60
One of them closed today at -$5          → day realized -$5
Room for a new entry: 80 − 5 − 60        = $15
```

The fourth pair wants to enter with $20 of risk. Only $15 fit, so the entry is **reduced** to 75% of its size. Later another position is stopped out at -$20: the room is gone and every fresh entry on the account is **blocked** until 00:00 UTC. The positions that are still open keep being managed normally.

**Sidebar:**

```text
🧮 Risk Budget    D $-25 / -$80 · W $-40 / -$240 · open $60       ← enforce, within limits
🧮 Risk Budget    👁 D $-25 / -$80 · open $60                      ← monitor mode, logs only
🧮 Risk Budget    D $-85 / -$80 · open $40 ⛔                       ← new entries blocked on this pair
```

`D` is the account's realized result of the day, `W` of the week, `open` the risk of all open positions. Green within limits, orange from 75% of the daily limit used, red when blocked.

### 🎯 Risk Per Trade & Auto Size

*Risk the same amount on every trade, on every pair.*

**The problem:** a fixed Trade Size risks very different amounts on a calm pair and on a volatile one. And a fixed USD stop has to be recalculated by hand every time the account grows or shrinks.

**Risk Per Trade %** sets the **maximum loss per position** as a % of the risk capital. The Kill Position **hard stop becomes exactly that amount** in USD, in USD and in ATR mode. Trail and take profit keep their own settings.

**Risk Auto Size** then sizes every **fresh entry** from the pair's own volatility, so that the stop at your risk per trade sits at a sensible distance:
* **Calmer pairs** get **larger** entries, **volatile pairs** get **smaller** ones. Every pair risks the same dollars.
* Never below **Min Notional**, never above **CAPITAL**.
* It replaces Trading Limit, Compound and Win Streak **on the entry**.
* **Since v1.5.24**, DCA, rebuys and Scale-In of that position take the auto entry size as their base, and their own multipliers still apply. Positions opened before that update keep the Trading Limit until they close.
* Right after a start, until enough volatility data is loaded, the entry uses your Trading Limit and the log says so.

**Requirements:** Risk Budget = `enforce`, Kill Position **on**, Risk Per Trade % above 0. Add Risk Auto Size for the volatility-based size. In `monitor` mode the values are only shown.

**Example — Risk Per Trade 0.5% of $4,000 = $20 per position**

```text
Pair        Volatility   Auto entry (illustrative)   Max loss
USDC-BTC    calm         ≈ $900                      $20
USDC-HYPE   volatile     ≈ $300                      $20
```

Both positions lose at most $20 at the Kill Stop. With a fixed Trade Size of $500 on both, the HYPE trade would risk far more than the BTC one.

**The stop grows with DCA and Scale-In (v1.5.28)**

Risk Per Trade is the max loss of the **entry**. When DCA, rebuys or Scale-In add to the position, the stop grows with it and stays at the **same price distance** as the entry. Before v1.5.28 the stop stayed at the same dollar amount, so every add pulled it closer to price, and a normal move could hit the stop right when the DCA should have worked.

```text
HYPE long, Risk Per Trade $20
Entry       $300 position   →  stop at -$20   (a move of about 6.7% against you)
After DCA   $600 position   →  stop at -$40   (still about 6.7% away)
```

The account-wide Risk Budget counts the real risk of each open position, so the extra risk of the DCA is included in your daily and weekly limits.

**Sidebar:**

```text
🎯 Risk / Trade    $20.00 · size $300               ← max loss per position and next auto entry
🎯 Risk / Trade    $20.00 · size $300 · ×0.75       ← entry reduced to fit the Risk Budget
```

The tile turns orange if Kill Position is off: then there is no stop enforcing the risk.

### ✅ Viable Risk Budget Setups

| Setup | Risk Budget | Capital Source | Max Daily Loss % | Weekly Loss % | Risk Per Trade % | Auto Size | For whom |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **1. Observe first** | `monitor` | `fixed` | 3 | 8 | 0.5 | off | Everyone, for a few days, before enforcing. Read the `WOULD BLOCK / WOULD REDUCE` lines. |
| **2. Account brake only** | `enforce` | `fixed` | 3 | 8 | 0 | off | You keep your own Trade Size and Kill Position Loss per pair, and just want a daily and weekly cap for the account. |
| **3. Equal risk per pair** | `enforce` | `fixed` | 2 | 6 | 0.5 | on | Several pairs with very different volatility (BTC, SOL, HYPE...). |
| **4. Grows with the account** | `enforce` | `wallet_equity` | 2 | 6 | 0.5 | on | A dedicated account, where you want limits and sizes to follow the real balance. |
| **5. Many pairs, automatic brake** | `enforce` | `wallet_free` | 2 | 6 | 0.25–0.5 | on | AutoConfig rotation or 10+ pairs on one account. |

**Rules for every setup:**
* **Keep Kill Position on**, so every position has a defined risk.
* **Use the same Risk settings and the same CAPITAL on all pairs of the exchange.** The budget is shared: different values on different pairs make it hard to read.
* Risk settings are **never changed by a preset switch**. You set them, you own them.
* Stop loss distance stays your decision: Risk Per Trade sets how much you lose, Auto Size sets how big you enter.

---

## 🔹 11. Liquidation Guard — Native Margin Protection

*Your ultimate safety net against total position loss.*

### What It Is

The **Liquidation Guard** is a native safety mechanism designed specifically for the high-risk environment of Futures trading. While Kill Position focuses on your PnL in USD, the Liquidation Guard focuses on something more fundamental: **how far away are you from losing your entire margin?**

In Futures, every position has a **Liquidation Price** — the exact price at which the exchange will forcibly close your position and seize your collateral. If the market ever reaches that price, your margin is gone. The Liquidation Guard prevents this by closing your position automatically before you ever get there.

### How It Works

The bot reads your Liquidation Price directly from the exchange API on every tick and compares it to the current market price. When the gap between them shrinks below your configured safety buffer, it fires an immediate market close.

**Direction-aware:**

* **Long position:** Your liquidation price is *below* your entry. The guard fires if price drops too close to that floor.
* **Short position:** Your liquidation price is *above* your entry. The guard fires if price rises too close to that ceiling.

Think of the buffer as a safety corridor. The exchange will liquidate you at 0% distance. You're telling the bot to get out at 20% distance — giving you a comfortable margin for slippage, API latency, and volatility spikes.

### Parameters

| Parameter | Default | Description |
| --- | --- | --- |
| **Enable Liquidation Guard** | `true` | Activates real-time liquidation distance monitoring. |
| **Liquidation Buffer (%)** | `20` | Minimum allowed distance between current price and liquidation price. If the gap drops below this %, the guard fires immediately. |

### Why 20%?

In highly volatile markets — flash crashes, sudden pumps — price can move faster than an API can report. A 20% buffer gives the bot enough room to:

1. Detect the danger zone
2. Submit the market order
3. Get it filled

...before the exchange's own liquidation engine activates. In calmer markets you'll rarely get close to it. In extreme conditions, it can be the difference between a controlled exit and a total margin wipe.

> **Tip:** On high-leverage setups (10x+), consider increasing the buffer to 30–40%. The higher your leverage, the closer your liquidation price is to your entry, and the faster price can close that gap.

### Sidebar

```text
🪢 Rekt Liq. Price    3105.42   (35.4% away)
🛡️ Liq. Limit         35.4% / 20% → 3730.10

```

* **Rekt Liq. Price** — Your actual liquidation price from the exchange, with the current percentage distance shown in real time.
* **Liq. Limit** — Current distance vs your configured buffer, and the price at which the bot will close the position. The tile turns orange as the distance approaches the buffer and red once it is inside it.

---

## 🔹 12. Exchange Safety Net (Hyperliquid)

*Your stop keeps working even when the bot does not.*

### The Problem with Software Stops

Every stop described so far, including Kill Position and the Liquidation Guard, is a **software stop**. It lives inside the strategy and only works while Gunbot is running, connected and ticking. If your server reboots, your VPS loses its connection, Gunbot crashes or the power goes out, an open leveraged position has **no protection at all** until the bot is back.

### What the Safety Net Is

The **Exchange Safety Net** places **real trigger orders directly on Hyperliquid**. These orders are held by the exchange itself, independent of the bot. If the bot goes offline for any reason, the orders stay on the book and execute when price reaches them.

It is a **safety net behind your software stop, not a replacement for it.** While the bot is alive, Kill Position remains your primary stop.

### How the Safety Net Works

1. When a position is open and Kill Position is enabled, the bot places a **reduce-only Stop Market order** tied to the position.
2. The stop level is calculated from your **Kill Position Loss**, in USD or ATR mode, and is placed **slightly wider** than the software stop. The bot's own stop therefore always gets the first chance to act. The native order only fires if the software stop could not.
3. Optionally, a **Take Profit Market order** is placed too. When no custom target is set, it mirrors your strategy's own **Target ROE**. Since v1.5.16 the take profit **works on its own**: it does not need Kill Position, and it can rest on the exchange even with the native stop off.
4. If Kill Position is switched off, the native stop is not placed (and a resting one is cancelled), because its level comes from Kill Position Loss. The take profit keeps working.
5. The orders are **kept in sync automatically**:
   * They are resized when the position size changes through a DCA, a partial close or a Scale-In.
   * They are moved when your average entry changes.
   * They are cancelled when the position closes or flips side.
   * After a restart, the bot recognizes and re-adopts its own orders instead of duplicating them, and cleans up any orphaned trigger it finds.
6. If a native trigger fills while the bot is offline or between ticks, the bot notices on its next cycle that the position was closed by the exchange, and **resets its internal state** (trailing, DCA counters, partial-close tracking) so the next cycle starts clean.

### Requirements

* **Hyperliquid only.** Other exchanges are not supported by the Safety Net yet.
* **For the native stop:** **Enable Kill Position (uPnL Stop)** must be ON with a loss value configured. Without it there is no stop level to calculate, so only the take profit (if enabled) is placed.
* **For the native take profit:** nothing else is required. It works with or without Kill Position.
* The native stop uses the same distance as Kill Position, plus a small buffer. If **Kill Position Loss** is too large for the position, the long stop would land at or below zero and can't be placed; the sidebar then shows `SL n/a (Kill loss > position)`. See the Kill Position Loss tip above.
* **Live trading only.** Native triggers are never armed in paper or test modes.
* Hyperliquid enforces a **$10 minimum order value**. A trigger below that is not sent.
* A trigger that would already be triggered at the current price is never sent.

### Safety Net Parameters

| Parameter | Default | Description |
| --- | --- | --- |
| **Enable Exchange Safety Net** | `false` | Master switch. Places real trigger orders on Hyperliquid that survive a bot crash, network outage or server shutdown. The stop needs Kill Position on with a loss value set; the take profit can be used on its own. |
| **Place Stop Loss** | `true` | Places the native Stop Market order when a position is open. Needs Kill Position enabled. On by default, because a safety net without a stop order defeats the purpose. |
| **Place Take Profit** | `false` | Places a native Take Profit Market order. Works with or without Kill Position and the native stop. Off by default: the strategy already manages profit-taking through trailing and OrderFlow exits, so this is only an optional hard floor in case those do not fire. |

### Example — ETH Long on Hyperliquid

```text
Kill Position:            ON
Kill Position Loss (USD): 100
Exchange Safety Net:      ON
Place Stop Loss:          ON
```

You are long 0.5 ETH from an average entry of $2,500. The software stop sits where the unrealized loss reaches -$100, at about **$2,300**. The Safety Net rests a native stop **a little below that**. On a normal day the bot's Kill Position closes you first and the native order is cancelled automatically. If Gunbot is offline while ETH dumps, Hyperliquid closes the position at the native level. Without the Safety Net, nothing would have happened at all.

### Safety Net Sidebar

```text
🛟 Native SL/TP    SL 2260.0000 (9.60%) / TP off                  ← stop resting on the exchange
🛟 Native SL/TP    SL 2260.0000 (9.60%) / TP 2530.0000 (1.20%)    ← stop and take profit resting
🛟 Native SL/TP    SL n/a (Kill loss > position) / TP off         ← Kill Position Loss too large for this position, lower it
🛟 Native SL/TP    SL off / TP 2530.0000 (1.20%)                  ← Kill Position off: only the take profit rests
🛟 Native SL/TP    no position                                    ← nothing to protect
🛟 Native SL/TP    KILL_POSITION_OFF                              ← Kill Position and Place Take Profit are both off: nothing to place
🛟 Native SL/TP    OFF                                            ← Safety Net disabled
```

The percentage is the distance from the current price to the trigger. The tile turns red when price is very close to the native stop.

> **Tips**
> * Do not cancel the native orders by hand on Hyperliquid. The bot will simply place them again.
> * Use Kill Position in **ATR mode** if you want the safety level to follow volatility. The native stop follows the calculated software level.
> * Turn on **Place Take Profit** only if you want an exchange-side profit floor. Most users leave it off.

---

## 🔹 13. Funding Rate Intelligence 💸

*The hidden tax of Futures trading — now fully visible and actively managed.*

### What is a Funding Rate? (For Beginners)

When you trade perpetual futures (the type of contract used on Hyperliquid, dYdX, Binance Futures, and Kraken Futures), you are **not buying or selling the underlying asset**. You are holding a synthetic contract that tracks the price of that asset indefinitely — it never expires.

This creates a structural problem: **the contract price can drift away from the real spot price**. To prevent this, exchanges invented the **funding rate** — a periodic payment between Long holders and Short holders that keeps the contract price anchored to spot.

**The mechanic is simple:**

* When the contract is trading **above spot** (demand is bullish, longs are dominant), **Longs pay Shorts**. This discourages excessive long positions and pulls the contract price back down toward spot.
* When the contract is trading **below spot** (demand is bearish, shorts are dominant), **Shorts pay Longs**. This discourages excessive short positions and pushes the contract price back up toward spot.

**This payment happens every 1–8 hours** (depending on the exchange) and is settled directly from your margin balance — no action required from you. It is automatic and unavoidable.

**A concrete example:**

> You open a $1,000 Long on ETH perpetuals on Binance Futures with 3x leverage. Your margin is $333.
> The current funding rate is +0.04% (positive — longs pay shorts).
> Every 8 hours, Binance deducts **0.04% × $1,000 notional = $0.40** from your margin and credits it to short holders.
> Over a single 24-hour day (3 settlement windows), you've paid **$1.20** just to hold the position — completely invisible if you're not watching.
> At high rates (e.g., +0.2% per 8h during a bull frenzy), holding $5,000 long notional for a week costs **$52.50 in funding alone**. That's real money silently bleeding from your margin.

**The annualized perspective:**
Funding rate impact becomes clear when annualized:

* Binance Futures: 3 settlements per day × 365 days = **1,095 per year**. A +0.04% 8h rate annualizes to **~43.8% APR**.
* Hyperliquid, dYdX, Kraken: 1 settlement per hour × 24 × 365 = **8,760 per year**. A +0.003% 1h rate annualizes to **~26.3% APR**.

---

### 🔍 Why the Funding Rate Goes High

Funding does not rise at random. It climbs for one specific reason:

1. **Aggressive long demand.** When a market turns bullish, a large wave of traders opens long positions with leverage, betting that price will rise.
2. **The perp drifts above spot.** That heavy buying pressure pushes the perpetual futures price **above the underlying spot price**.
3. **Funding pulls it back.** To bring the perp price back down toward spot, the funding rate turns **positive**. Traders holding longs now pay a periodic fee directly to traders holding shorts. The stronger the demand for longs, the higher that payment climbs, which encourages short sellers to step in and closes the gap.

The mirror image works the same way. When aggressive selling pushes the perp **below** spot, funding turns **negative** and shorts pay longs.

> **Calm markets are not zero.** On Binance-style exchanges, including AsterDex, funding in a quiet market typically sits at a small fixed baseline of **+0.0100% per 8 hours**. That comes from a built-in interest component and says nothing about sentiment. Only readings meaningfully above or below that baseline reflect real premium or discount.

---

### 💰 Who Pays Whom

Funding is simply a penalty paid by **whoever is pushing the perpetual price away from the spot index**:

| Situation | Funding | Longs | Shorts |
|---|---|---|---|
| Perp price **higher** than spot | **Positive** | ❌ Pay | ✅ Receive |
| Perp price **lower** than spot | **Negative** | ✅ Receive | ❌ Pay |

One consequence surprises many traders: **if a coin is pumping hard and the perp is more expensive than spot, anyone holding a short is actually receiving money at every funding interval, not paying it.**

---

### 🩸 Why Shorts Die in a Squeeze (Even While Funding Pays Them)

A common assumption is that shorts get wrecked in a pump because funding is punishing them. It is not.

In a short squeeze, aggressive buyers and cascading liquidations lift the perp price above spot. That makes funding **positive**, so the shorts are **earning** the funding payment. It does not save them:

* A trader might collect a 0.05% funding payment.
* Meanwhile the underlying price rockets 15% against the position.
* The loss on the trade wipes out the account collateral and triggers liquidation.

They are destroyed purely by **price exploding upward**, even while the funding mechanic is technically paying them.

**The lesson for your setup:** funding is a small carry cost or income, while price is the real risk. The Funding Rate Guard protects you from paying an expensive carry. It does **not** protect you from a violent move against your position. That job belongs to Kill Position, the Liquidation Guard, the Exchange Safety Net and the Open Interest Guard.

---

### ⚖️ Price Premium, Not Headcount

Funding does not look at how many traders are short, and it does not measure who is "crowded."

In every derivatives market, the total dollar value of all open longs **always equals** the total dollar value of all open shorts. For every contract bought, someone had to sell it. Open Interest is therefore always exactly 50/50, and funding exists for **one reason only**: to tether the perp price to spot. If aggressive traders bid the perp above spot, longs pay shorts until the gap closes. It is never a tax on whichever side happens to have more accounts.

**So what does a high funding rate actually tell you?**
* **Aggressive, one-sided demand** is currently pushing the perp away from spot.
* **Holding that side is getting expensive.** It works as a **cost-of-carry alarm**.
* **The move may be stretched.** A stretched move can unwind quickly, but funding alone is not proof of a reversal. In a strong trend, high funding can persist for weeks.

Experienced traders use funding as a cost-of-carry alarm and as one input among several, never as a stand-alone reversal signal.

---

### 🆕 Live Funding Rate Intelligence (v1.2.7)

Wick Magic Futures v1.2.7 adds **native, real-time Funding Rate monitoring** for Hyperliquid, dYdX v4, Binance Futures and Kraken Futures. AsterDex was added later with the same features. This is not a simple REST poll — the strategy connects via the same live WebSocket feeds already used for order book data, getting funding rate updates the moment they change:

| Exchange | Data Source | Settlement Frequency | What's Shown |
| --- | --- | --- | --- |
| **Hyperliquid** | WebSocket | Every 1 hour | Rate per 1h, Mark Price, Cumulative Funding since position open, Next settlement countdown |
| **dYdX v4** | WebSocket | Every 1 hour | Next funding rate prediction (oracle-derived), Oracle Price, Next settlement countdown |
| **Binance Futures** | REST polling (every 30s) | Every 8 hours | Rate per 8h, Mark Price, Next settlement countdown |
| **Kraken Futures** | WebSocket | Every 1 hour | Current rate + next period prediction, Mark Price, Next settlement countdown |
| **AsterDex** | WebSocket | Varies per symbol (1h, 4h or 8h) | Rate with the real settlement interval, Mark Price, real Cumulative Funding since open, Next settlement countdown |

**Sidebar Tiles (per exchange)**

**For Hyperliquid**:

```text
📌 Mark Price         2174.35
💸 Funding Rate       -0.0028% / 1h  (red = negative, shorts pay longs)
📊 Cum. Funding       -$0.24 since open
⏰ Next Funding       45m 12s

```

**For dYdX v4**:

```text
📌 Oracle Price       78,360.00
💸 Funding Rate       -0.0034% / 1h
📊 Cum. Funding       -$0.12 since open
⏰ Next Funding       47m 35s

```

**For Binance Futures**:

```text
📌 Mark Price         47,563.9
💸 Funding Rate       +0.0015%        (green = positive, longs pay)
📊 Cum. Funding       +0.1084 USDT    (green = received, needs your API key in Gunbot)
⏰ Next Funding       6h 36m

```

**For Kraken Futures**:

```text
📌 Mark Price         2,172.10
💸 Funding Rate       +0.0021% / 1h
🔮 Next Funding Est.  +0.0019% / 1h   (predicted next period rate)
⏰ Next Funding       3m 22s

```

**For AsterDex**:

```text
📌 Mark Price         2,625.05
💸 Funding Rate       +0.010000%/8h
📊 Cum. Funding       +0.0000 USDT
⏰ Next Funding       475m 12s

```

**Funding Rate color coding:**

🟢 Green — Positive rate. The perp trades above spot: longs pay shorts.
🔴 Red — Negative rate. The perp trades below spot: shorts pay longs.

> **Note on Cumulative Funding:** Hyperliquid and dYdX v4 expose the cumulative funding paid/received **since the current position was opened**. This is displayed in the sidebar as `Cum. Funding` and shows whether funding has been a net positive or negative contributor to your position PnL: **red = paid, green = received**. On Binance Futures the real funding since the open is read from Binance's own records and shown in the same tile (it needs your API key in Gunbot). AsterDex reports the **real** cumulative funding from its income history, which requires your API keys to be set up in Gunbot.

### 💸 Funding Paid Is Recovered at the Close (v1.5.28)

*A close "in profit" should really be in profit.*

**The problem:** the close in profit used to look only at your entry price. On a position open for days, funding is paid at every settlement. A close at +0.5% could end as a net loss once that funding was counted.

**What changed:** the full close in profit (**Minimum Profit**, **Gain** and **trailing**) now also covers the **funding paid since the position opened**. The target line on the chart moves with it.

* **Funding received** never makes the close earlier. It simply stays in your pocket.
* The **stop loss does not change**: Kill Position and the other protections work exactly as before.
* **Automatic**, nothing to configure.
* Works on **Hyperliquid**, **dYdX v4**, **AsterDex** and **Binance Futures** (AsterDex and Binance need your API keys in Gunbot). A Gunbot restart keeps counting from the open. Kraken Futures and BYDFi do not report funding per position yet, so there the close works as before.

**Example — ETH long held for 3 days**

```text
Position                 $2,000
Minimum Profit           0.5%  →  close target before   +$10
Funding paid since open  -$6
Close target now         +$16 on price  →  +$10 left after the $6 of funding
```

Without this, the position would have closed at +$10 on price and kept only $4 after funding.

**Real example — Binance Futures, December 2026**

```text
USDT-BTC  SHORT   📊 Cum. Funding  +0.1084 USDT  (green)  ← received: the close target does not change
USDT-AAVE LONG    📊 Cum. Funding  -0.2044 USDT  (red)    ← paid: the close waits for $0.20 more on price
```

The log confirms it once after each funding payment:

```text
[BN_FUNDING] 💰 USDT-AAVE LONG | funding since 2026-12-10T14:24 = -0.2044 USDT (6 events, + = received, - = paid) | used in profit close
```

> **Tip:** if you hold positions for days, check the `📊 Cum. Funding` tile. A red value tells you how much the close still has to recover.

---

### 🛡️ Funding Rate Guard

Knowing your funding rate is useful. **Acting on it automatically is powerful.**

The **Funding Rate Guard** is an entry blocker that prevents the bot from opening new positions or adding DCA when annualized funding exceeds a configurable threshold. It is designed to protect you from silently entering during periods of extreme funding cost — the kind that can quietly erase profit margins on every cycle.

**How the annualization works:**
The Guard compares rates on a standardized **annualized %** basis, regardless of settlement frequency:

* **Binance Futures:** `rate × 3 × 365 × 100` (8h × 3 per day × 365 days)
* **Hyperliquid, dYdX v4, Kraken Futures:** `rate × 24 × 365 × 100` (1h × 24 per day × 365 days)
* **AsterDex:** `rate × (24 ÷ interval in hours) × 365 × 100`. The settlement interval differs per symbol (1h, 4h or 8h), so the strategy reads the real interval of each symbol. Until it has loaded, the guard stays inactive instead of guessing.

This means a Binance rate of +0.04% and a Hyperliquid rate of +0.005%/h are both roughly equivalent to ~44% APR — and both would trigger a Guard set to 50%.

**What it blocks (by default):**

* All new OF entries (LONG and SHORT)
* All DCA/rebuy orders
* **Does NOT block exits, partial closes, or trailing stops.** You always close freely.

**Side-Aware Mode**
By default, the Funding Rate Guard blocks entries whenever the annualized rate exceeds your threshold — regardless of whether your side is paying or receiving. When you enable **Side-Aware Mode**, the guard becomes directional: it only blocks entries when YOUR side would be paying funding. If you are on the receiving side, the guard never fires — funding is your tailwind, not a cost.

| Funding Rate | Your Side | Side-Aware OFF | Side-Aware ON |
|---|---|---|---|
| +0.1% (longs pay) | LONG | ⛔ Blocked | ⛔ Blocked (you pay) |
| +0.1% (longs pay) | SHORT | ⛔ Blocked | ✅ Allowed (you receive) |
| -0.05% (shorts pay) | SHORT | ⛔ Blocked | ⛔ Blocked (you pay) |
| -0.05% (shorts pay) | LONG | ⛔ Blocked | ✅ Allowed (you receive) |

**New Entries Only**
When enabled, the Funding Rate Guard only blocks **brand-new position entries** (when you have no open position). DCA and re-entries into an existing position are allowed even if funding exceeds the threshold. This is useful if you want funding protection for your initial entry but still want to average into a trade that's already in progress.

**Sidebar when Guard is active:**

```text
🛡️ Funding Guard      🚫 BLOCKED (342.0% PAY)

```

`PAY` means your side pays funding, `RECV` means your side receives it. When funding is within limits:

```text
🛡️ Funding Guard      ✅ OK (44.0% RECV)

```

---

### 💡 How to Use Funding Rate Intelligence

**For position management:**
Watch the `💸 Funding Rate` tile during an open position. If funding suddenly spikes sharply positive while you're Long, aggressive long demand is stretching the perp above spot and your carry cost is climbing with it. Consider tightening your trailing stop or taking a partial exit, because a stretched move can unwind quickly. Remember that funding itself is a small cost: the real risk in a sharp reversal is price, so keep Kill Position and the Liquidation Guard properly set.

**For entry decisions:**
Extremely positive funding (longs paying heavily) on an asset you want to Short means you'll be *receiving* funding payments for every hour you hold. Your carry is positive. That's an additional tailwind on top of your directional trade. Conversely, if funding is deeply negative and you want to go Short, you'll be *paying* funding every period. That's a headwind eating into your edge.

**For the Guard:**
Enable **Side-Aware Mode** if you want the guard to work with your direction instead of blindly blocking on any high rate. With Side-Aware ON, a Short trader during a high positive funding phase (longs paying shorts) will never be blocked — they're getting paid. Without Side-Aware, that same high rate blocks everyone regardless of direction.

Set **Max Annualized Funding Rate (%)** conservatively. A rate of 300% APR sounds extreme but in crypto it happens regularly during bull phases. The default suggestion is 300–500% depending on your risk tolerance. Below 200% is overly restrictive and will block too many good entries.

Enable **New Entries Only** if you want the guard to protect your initial entry but leave DCA untouched. This is ideal for traders who prefer funding awareness at the start of a new cycle but don't want it interfering once they're already managing a position.

**Quick reference:**

| Funding Rate | Direction | Long trader | Short trader |
|---|---|---|---|
| Positive (+) | Longs pay Shorts | ❌ You pay | ✅ You receive |
| Negative (-) | Shorts pay Longs | ✅ You receive | ❌ You pay |
| Near zero | Balanced | Neutral | Neutral |

**Exchange-specific tips:**
- **Hyperliquid**: Watch the Cum. Funding tile to see the real cost of carry since you opened. If it's eating into your theoretical PnL significantly, consider whether the trade thesis still holds.
- **dYdX v4**: The Next Funding Est. tile gives you a preview of the next settlement before it happens. If the prediction spikes, you can decide whether to exit before you get hit.
- **Binance**: The 8-hour settlement window means you have more time to react. Monitor the Next Funding countdown. If a settlement is minutes away and the rate is high, consider delaying a new entry until after it passes.
- **Kraken Futures**: The prediction tile is particularly valuable here. Kraken computes the next period's predicted rate from live order book imbalance, giving you a real-time forward indicator.

---

### Recommended Settings for Funding Rate Guard

| Market Condition | Suggested Max Annualized Funding Rate (%) |
|---|---|
| Conservative (low risk tolerance) | `200%` |
| Standard (most users) | `300%` |
| Aggressive (accept higher carry cost) | `500%` |
| Disabled (trust your OF signal) | `0` (set to 0 to disable) |

> **Preset default:** every preset ships with the Funding Rate Guard switched **on** at 300%. **Max Annualized Funding Rate (%)** is preserved when you change presets.

> **Pro tip:** During bull market phases, positive funding rates on major pairs routinely hit 200–400% annualized. If you run a short bias strategy (Institutional preset in SHORT mode), high positive funding is actually your friend because you receive funding — enable **Side-Aware Mode** and you won't be blocked. The Guard is most useful for Long-biased strategies where high positive funding silently erodes your edge, or for Short-biased strategies when funding goes deeply negative.

---

## 🔹 14. Open Interest Guard

*Know when the whole market is loaded like a spring.*

### What is Open Interest? (For Beginners)

**Open Interest (OI)** is the total value of all futures contracts that are currently open on a coin, across **every trader on the exchange**. It is not your position. Think of it as the total amount of leveraged bets on the table.

* **Rising OI** means new leveraged money is entering the market.
* **Falling OI** means positions are being closed or liquidated.
* **Very high OI** means a lot of leverage is stacked on one coin. When price moves hard against those leveraged positions, liquidations feed on each other and cascade into violent, one-way moves.
* **A sudden jump or collapse in OI** often comes right before abnormal volatility.

### ⚖️ Longs Always Equal Shorts

Open Interest counts every contract **once**, and every contract has two sides. For each long there is a short of exactly the same size, so Open Interest is **always 50/50**. It can never tell you that "more traders are long" or "more traders are short."

What it tells you is **how much leveraged money is at stake**. Directional pressure shows up in **price** and in the **funding rate** (see Section 13), not in Open Interest.

### 🔄 What Makes Open Interest Rise or Fall

| Event | Effect on Open Interest |
|---|---|
| A new buyer and a new seller open a position against each other | ⬆️ Rises |
| A long and a short both close their positions | ⬇️ Falls |
| Positions are forcibly closed by liquidations | ⬇️ Falls |
| A trader hands an existing position to another trader | ➡️ Unchanged |

### 📈 Reading Price and Open Interest Together

| Price | Open Interest | Typical reading |
|---|---|---|
| ⬆️ Up | ⬆️ Up | New leveraged money is entering **with** the move. The trend is gaining fuel, and leverage is building. |
| ⬆️ Up | ⬇️ Down | The rally is being driven by shorts closing or being liquidated (a squeeze). Little fresh conviction, so it can fade quickly. |
| ⬇️ Down | ⬆️ Up | New leveraged positions are pressing the move down. Fuel is building on the downside. |
| ⬇️ Down | ⬇️ Down | Longs are closing or being liquidated (a flush). The move may be running out of forced sellers. |

These are typical readings, not guarantees. Treat them as context for the OrderFlow signal, never as a signal on their own.

### 💥 Why Large Open Interest Is Dangerous

Liquidations are **forced market orders**. The more leveraged positions are open, the more forced orders a single hard move can trigger. Each wave of liquidations pushes price further, which triggers the next wave. That is how a cascade starts.

It is the same lesson as in the funding section: a trader in a squeeze is not destroyed by a small funding payment but by **price exploding against the position**. Open Interest tells you how much of that explosive fuel is sitting in the market right now.

### 🛡️ From Information to Protection

The Open Interest Guard turns that information into protection: it **blocks new entries and DCA** when the market looks over-leveraged or unstable. It never blocks exits, partial closes or trailing stops.

### Two Independent Checks

**1. Absolute OI Guard**
Blocks when the coin's total OI notional in USD (Open Interest × mark price) is **above a ceiling you set**. Use it as a proxy for an over-leveraged, squeeze-prone market.

**2. OI Deviation Guard**
Blocks when OI has **moved more than X% in either direction** within a rolling time window. A surge or a collapse in OI is often a warning of cascading liquidations.

Either check can be used alone, or both together. If **either** trips, entries are blocked.

### OI Guard Parameters

| Parameter | Default | Description |
| --- | --- | --- |
| **Enable Absolute OI Guard** | `false` | Blocks new entries and DCA when total coin-wide OI notional exceeds the ceiling below. |
| **Max OI Notional (USD)** | `0` | The OI ceiling in USD. `0` disables the absolute check even if the toggle is on. Use the sidebar Open Interest tile to find the typical range for your pair. |
| **Enable OI Deviation Guard** | `false` | Blocks when OI moved more than the configured percentage within the window below. |
| **Max OI Deviation (%)** | `25` | Maximum absolute OI change allowed inside the window. Example: 25 blocks entries if OI jumped or dropped by more than 25%. |
| **OI Deviation Window (minutes)** | `15` | Lookback used to measure the change. Also used for the sidebar deviation display, even when the guard itself is off. |
| **New Entries Only** | `false` | When enabled, both guards only block brand-new positions. DCA and re-entries into an existing position are allowed even if the thresholds are exceeded. |

### OI Supported Exchanges

| Exchange | How OI is read |
| --- | --- |
| **Hyperliquid** | Live, on the same WebSocket feed already used for funding and mark price. |
| **dYdX v4** | Live, from the same market feed already used for funding and oracle price. |
| **AsterDex** | Polled every 60 seconds. |

On exchanges that do not provide OI to the strategy, the guard stays inactive.

### How to Set It Up

1. **Watch first.** Leave both guards off and observe the `📈 Open Interest` and `📉 OI Deviation` tiles for a few days on your pair. The deviation tile works even with the guard disabled.
2. **Set the ceiling** a comfortable distance above the OI level you normally see. You want the guard to trigger only when the market is genuinely stretched, not on an ordinary busy day.
3. **Set the deviation** so that only abnormal moves trip it. The default of 25% in 15 minutes is a sensible starting point for most pairs.
4. Enable **New Entries Only** if you want protection at the door but do not want the guard to stop DCA on a position you already manage.

### Example — BTC on Hyperliquid

```text
Enable Absolute OI Guard:    true
Max OI Notional (USD):       4,500,000,000
Enable OI Deviation Guard:   true
Max OI Deviation (%):        25
OI Deviation Window (min):   15
New Entries Only:            true
```

Normal day: OI sits around $3.8B and moves a few percent per hour. Entries work as usual.
Stretched day: OI climbs above $4.5B. New positions are blocked until OI cools down. Your open position keeps running its normal exit logic and can still DCA.
Cascade: OI falls 30% within 15 minutes as a wave of liquidations hits. New entries are blocked until the window calms down.

### OI Guard Sidebar

```text
📈 Open Interest         $3,812,445,120
📉 OI Deviation 15m      +3.2%                 ← turns red beyond the configured maximum
🛡️ OI Guard              ✅ OK                  ← shown when either guard is enabled
🛡️ OI Guard              🚫 BLOCKED
```

The OI Guard tile tooltip lists the active limits, for example `Abs max $4,500,000,000 | Dev max 25%/15m (new entries only)`.

**Live example — AsterDex, USDT-ETH**

```text
📈 Open Interest         $237,070,898
📉 OI Deviation 15m      -0.0%
```

On AsterDex, Open Interest is refreshed every 60 seconds, so the tiles move in small steps instead of tick by tick. The same tiles are available on Hyperliquid and dYdX v4.

> **Tip:** the OI Guard and the Funding Rate Guard complement each other. Funding tells you which side is **paying** to keep the perp tethered to spot, Open Interest tells you **how much leveraged money** is at stake. Extreme readings on both at the same time describe a large, aggressively one-sided market that can unwind violently.


### 🧲 Liquidation Map (Experimental, Hyperliquid)

Open Interest tells you **how much** leveraged money is in the market. The Liquidation Map tells you **where** it would be forced out.

**What is a liquidation cluster? (For Beginners)**
Every leveraged position has a liquidation price: the price where the exchange closes it by force. When many positions share roughly the same liquidation price, they form a **cluster**. If price reaches that level, all those forced orders hit the market at once. That burst is what draws the long wicks you see on the chart.

* **🟢 Short liquidations sit above price.** Shorts are closed with forced **buys**, so a cluster above is fuel for a squeeze up.
* **🔴 Long liquidations sit below price.** Longs are closed with forced **sells**, so a cluster below is fuel for a flush down.

Large clusters often act as **magnets**: price tends to travel to them, sweep them, and then reverse. Once a cluster has been swept it disappears from the map, because those positions no longer exist.

**What the map shows**
* The **3 nearest clusters on each side** in the sidebar, with their price, size in USD and distance from price.
* The **2 nearest clusters on each side** as lines on the chart.
* A cluster **close to price** turns orange with ⚠️ in the sidebar and becomes a solid, stronger line on the chart.
* The **biggest cluster on each side** in the tooltip, even when it is further away.

**How it behaves**
* **Observe only.** In this version the map does not change entries, DCA, exits or any other decision. It is there for you to read alongside the chart.
* **Hyperliquid only.** On other exchanges the toggle does nothing.
* **Warm-up.** Right after start the sidebar shows `🧲 Liq Map  scanning…` for a few minutes. The map gets more complete the longer the bot runs.
* **Survives restarts.** After a Gunbot restart the map comes back within a few minutes instead of starting from zero. While it reloads, the sidebar stays in `scanning…`.
* **Shared and light.** All Hyperliquid pairs with the map on share one scan, so adding pairs does not multiply the load on the exchange API.
* **In the fill logs.** Every entry, DCA, partial and close log line also shows the nearest cluster above and below price at that moment, so you can check afterwards whether price respected them.

**How to read it**
* **Long positions:** a large long cluster just below price is a likely flush zone. That is where the deep wicks tend to land, so it is a level to watch for DCA and wick entries, not one to panic at.
* **Short positions:** a large short cluster just above price is squeeze fuel. Opening a fresh short right under it means standing in front of the squeeze.
* **Targets:** price often runs to the nearest big cluster in its direction. A target just before that cluster tends to fill more reliably than one just after it.

> **Note:** a cluster is a level where liquidations **would** happen, not a guarantee that price will get there. Use it as confluence with S/R, OrderFlow and the trend, not as a signal on its own.

**Liquidation Map Parameter**

| Parameter | Default | Description |
| --- | --- | --- |
| **Liquidation Map (Hyperliquid, experimental)** | `false` | Shows the nearest liquidation clusters above and below price in the sidebar and on the chart. Observe only. Found in **Experimental & Logging**. |

**Liquidation Map Sidebar**

```text
🧲 Liq Map           scanning…                   ← warm-up, first minutes after start
🧲 Shorts ↑1 ⚠️      94.41 · $2.18M (+2.16%)     ← orange: close to price
🧲 Shorts ↑2         100.40 · $4.16M (+8.63%)
🧲 Longs ↓1          89.92 · $0.06M (-2.69%)
🧲 Longs ↓2          88.56 · $0.65M (-4.30%)
```

**Live example — Hyperliquid, USDC-SOL**

```text
Chart:   🧲 Liq Shorts ↑ $4.42M   (98.96)
         🧲 Liq Shorts ↑ $2.18M   (94.41)
         ── price 92.54 ──
         🧲 Liq Longs ↓ $0.28M    (90.16)
         🧲 Liq Longs ↓ $0.65M    (88.56)
```

Two short clusters sit above price, the closer one at about +2%, and two smaller long clusters below. Here the upside holds the bigger liquidation fuel.
---

## 🔹 15. Institutional Trend Mode

*Let macro structure decide your direction. Then let OrderFlow decide your entry.*

**The Problem with Fixed Direction in AUTO Mode**
When Position Direction is set to `auto`, the bot decides each tick whether to go Long or Short based on a trend indicator. The default method uses SuperTrend on the main period — which works well on trending markets but can produce noisy directional flips on choppy pairs or when the period TF is too fast.

**Institutional Trend Mode** replaces the default auto-direction logic with a choice of five well-established macro bias methods, each configurable on any timeframe.

**Architecture: Direction vs Entry**
Institutional Trend Mode is a **direction selector only**. It answers one question: *should we be Long or Short right now?* It does not gate entries. Once the direction is set, the full OrderFlow signal pipeline (imbalance, S/R confluence, trap detection, absorption) still runs as normal and validates whether to actually fire an order.

This separation is deliberate and critical. **Trend = direction. OF = entry validator. These two layers never interfere with each other.**

**The Five Engines (Institutional Trend Engine)**

The editor default is `supertrend`. Your choice of engine and timeframe is never overwritten when you switch presets.

**`sma200`**
Price above the 200-period SMA → LONG. Price below → SHORT. Clean, classic, and widely respected as a macro filter. No parameters to tune beyond the timeframe.

**`supertrend`**
Direction derived from the SuperTrend indicator on the selected timeframe (SuperTrend Period, SuperTrend Multiplier). SuperTrend adapts to volatility via ATR, making it more responsive than a fixed moving average on fast-moving pairs.

**`smacross`**
SMA100 vs SMA200 crossover. SMA100 > SMA200 → LONG. SMA100 < SMA200 → SHORT. The crossover is inherently slower than price-vs-SMA200, generating fewer direction flips and reducing noise on ranging pairs. Best suited for longer timeframes where you want maximum directional stability.

**`emadual`** *(v1.2.8+)*
A two-filter system that requires **both** a daily and a long-timeframe indicator to agree before committing to a direction.

- **EMA33 daily** — the 33-period Exponential Moving Average on daily candles. The number 33 is a practical approximation of 34, which belongs to the Fibonacci sequence — a reference used by professional and institutional traders for decades. On TradingView it is one of the most common moving averages applied on daily charts. When price is above this line the macro bias is bullish; when below it is bearish.
- **EMA200 long TF** — the 200-period Exponential Moving Average on your configured long timeframe (e.g., 1h or 4h). This confirms whether the medium-term structure agrees with the daily picture.

**How the two filters interact:**

| EMA33 daily | EMA200 long TF | Result |
|---|---|---|
| Price above | Price above | **LONG** |
| Price below | Price below | **SHORT** |
| Disagreement | Disagreement | **SuperTrend tiebreaker** |

When the two filters agree, the bot trades in that direction with full conviction. When they disagree — for example, the daily is still bullish but the 4h has already broken below its EMA200 — the bot treats the situation as ambiguous and defers to the SuperTrend direction instead of forcing a side.

**Why this matters in practice:**
Standard moving average filters can lag. A single SMA200 on a daily chart may stay bullish for weeks into a bear market because SMA lines are slow. EMA33 reacts faster to price changes while still operating on daily candles — so a real macro reversal shows up earlier, before a significant drawdown builds. The EMA200 on the long TF adds a second sanity check from a shorter perspective. Together they provide capital preservation in prolonged bear moves while remaining reactive enough to catch trend resumptions.

**The `CONFLICT` state:**
When both EMAs disagree you will see `CONFLICT` displayed in amber in the sidebar. This is not an error — it means the market is in a transitional zone. The bot continues trading using the SuperTrend tiebreaker but the amber color is a visual reminder that macro conviction is lower.

**`emadual` is best paired with `Institutional Trend Timeframe: long`** set to your 4h candle period (e.g., `PERIOD_LONG: 240`). This gives you EMA33 daily as the macro lens and EMA200 4h as the structural confirmation — the classic combination used in professional trading environments.

**`confluence`** *(new)*
Instead of relying on a single indicator to decide direction, `confluence` weighs several independent confirmations at once and only commits to LONG or SHORT when enough of them agree.

**Why use it:** single-indicator modes can whipsaw when price oscillates around their reference level. Confluence needs broad agreement before it flips, which means fewer false side changes and more stable positioning in choppy markets. Direction is also **sticky**: when the market is in a no-man's-land where neither side has enough support, the bot holds its last committed direction instead of flipping.

**New sidebar tiles when `confluence` is active:** Bull Score, Bear Score, Grade (A+ to C) and HTF Bias, so you can always see what the engine is thinking.

```text
🏛️ Inst. Trend    LONG
🏛️ Bull Score     6.5
🏛️ Bear Score     2.0
🏛️ Grade          A
🏛️ HTF Bias       BULL
```

⚙️ All parameters have sensible defaults. Advanced users can tune the minimum confidence and the moving-average periods in the Trend & Direction section.

| Parameter | Default | Description |
| --- | --- | --- |
| **Confluence Min Score** | `5` | Minimum confidence required to commit to a direction. Higher = fewer direction flips, more selective. Range: 2–9. |
| **Confluence: Use VWMA** | `true` | Enables an additional volume-weighted component. |
| **Confluence: HTF Weight** | `1.5` | How much the higher-timeframe bias dominates. Higher = the higher timeframe has more say. |
| **Confluence: Fast EMA** | `9` | Fast EMA period. |
| **Confluence: Slow EMA** | `21` | Slow EMA period. |
| **Confluence: Trend EMA** | `55` | Macro EMA period. |

Pair Confluence with the **ROC Momentum Filter**'s *Auto-Override on Confluence Trend* option (see Section 9) to keep entries flowing during confirmed trending moves.

**Timeframe Selection (Institutional Trend Timeframe)**

All engines can be pointed at any of three timeframes:

| Value | Description |
| --- | --- |
| `period` | Main candle period (e.g., 5m) |
| `long` | Long timeframe (e.g., 1h or 4h) |
| `daily` | Daily candles |

For most use cases, `long` gives a stable macro bias while execution stays fast on the short TF. `daily` gives the smoothest bias but may lag during fast trending moves.

**Fallback Behavior**
If the required indicator values are not yet computed (e.g., bot just started and hasn't collected enough candles for SMA200), the system gracefully falls back to the default SuperTrend direction from the main period. Direction locks in correctly once sufficient candle history has been collected — no manual intervention required.

### 🧭 Confluence Entry Gate (Experimental)

Institutional Trend is a direction selector, not an entry gate. That means a SHORT can still open right after a bounce, at the moment the trend read has gone neutral. **Confluence Entry Gate** (in the *Experimental & Logging* tab, off by default) closes that gap:

* A **fresh entry** only opens when the **Confluence Score of its own side** is at least **Confluence Min Score** and **higher than the opposite side**.
* Rebuys and DCA are not affected.
* It uses the Confluence settings of the *Trend & Direction* tab (EMAs, VWMA, HTF Weight, Min Score), and works with any Institutional Trend engine.
* Result: fewer entries, higher quality. When it blocks, the 🚦 Entry Gate tile shows `BLOCKED BY CONFLUENCE GATE`.

```text
🧭 Confluence gate    OK (6.5/2.0)       ← own side has enough score and leads
🧭 Confluence gate    BLOCK (3.0/2.5)    ← not enough conviction, fresh entry held back
🧭 Confluence gate    warming            ← not enough candles yet
```

The two numbers are the bull and the bear score.

### 🧭 Confluence Flip Exit

*For a trend follower, the trend turning is the exit signal.*

**Confluence Flip Exit** (Profit Taking Settings tab, Orderflow Mode, off by default) closes the position **once it is at or above Target ROE** when the **Confluence Score turns against it**: the opposite side reaches Confluence Min Score and leads. It does not wait for the OrderFlow exit signal.

* Only closes **in profit** (at or above Target ROE, measured from the True Cost when it is active). In loss it does nothing: that is the job of the hard stop and S/R Direction Exit.
* Works with **any Institutional Trend engine**. It uses the Confluence settings of the *Trend & Direction* tab.
* Works together with **Trailing Only Full Close**: whichever comes first closes the trade. The trail protects the profit on a pullback, the flip exit takes you out when the trend itself turns.
* The log shows `🧭 CONFLUENCE_FLIP_EXIT` with both scores when it fires.

**Example — SOL Short at Target ROE**

```text
Bull / Bear score before:   2.0 / 6.5     ← trend backs the short, hold
Bull / Bear score now:      5.5 / 4.0     ← bull side reached Min Score 5 and leads → close
```

### 🧪 Recipe: Trend & Swing Setup

Trailing Only Full Close, Confluence Flip Exit and the wider trailing limits were built to work together. A starting point for 4h swings on major pairs (BTC, ETH, SOL):

```text
Preset:                             orderflow_institutional
Institutional Trend Engine:         confluence
Institutional Trend Timeframe:      long
Target ROE (%):                     2
Kill Position:                      true
Enable Trailing Stop:               true
Trailing Only Full Close:           true
Kill Position Mode:                 ATR
KP ATR Timeframe:                   long
KP ATR Hard Stop Multiplier:        3
KP ATR Trail Distance Multiplier:   3
Confluence Flip Exit:               true
Leverage:                           2–3
```

* **Entry:** OrderFlow as usual, direction from Confluence.
* **Exit in profit:** the trail on a pullback, or the flip exit when the trend turns, whichever comes first. Partials keep banking part of the move.
* **Exit in loss:** the hard stop, or S/R Direction Exit if you use it.
* Add **Risk Per Trade %** with Risk Budget on `enforce` to make the stop a fixed % of your account.

**Prefer to keep the classic exits but with more room?** Leave Trailing Only Full Close off and raise **Trailing (%)** to 2–4 and **Max Dynamic Trail (%)** to 6–10. The editor now allows up to 10% and 15%.

> Swing settings hold positions for hours or days: funding is paid on every settlement. Keep an eye on the 💸 Funding Rate tile and consider the Funding Rate Guard.

### 🧪 Recipe: 15m OrderFlow with DCA

A starting point for 15-minute entries with DCA, e.g. `orderflow_institutional_fast`:

* **Kill Position Mode:** `ATR`
* **KP ATR Timeframe:** `long`
* **KP ATR Hard Stop Multiplier:** `3`
* **Kill Position Loss (USD):** `0.5`
* **Kill Position DCA Guard (%):** `50`
* **Re-Entry DCA: Auto Spread** on, with the same timeframe.

The stop sits behind the first DCAs. Check the Kill line on the chart before going live.

---

## 🔹 16. Futures Margin & Compound Profits

### 💡 Total Capital vs Trade Size

The two most important fields, and the most often confused:

| Field | What it is | Real money? |
| --- | --- | --- |
| **Total Capital** | The most of **your own wallet money (margin)** this pair can use. | ✅ Yes, not leveraged |
| **Trade Size Per Entry** | The size of **each single entry** as the exchange shows it (position value). | ❌ No, leveraged size (notional) |

The bot never opens Total Capital at once. It opens entries of Trade Size one by one (first entry, DCA, re-entries) and stops adding when the position would use more margin than Total Capital.

**Example: 1,000 USDT wallet, Leverage 5, 5 pairs**

```text
Total Capital per pair     200      (1,000 / 5 pairs)
Trade Size Per Entry       50       → each entry uses 50 / 5 = 10 USDT of real money
Biggest possible position  200 × 5  = 1,000 USDT notional per pair
```

### Native Exchange Telemetry & Funding

Unlike Spot bots that guess your capital, Wick Magic Futures reads raw websocket data from exchanges like Hyperliquid, dYdX v4, Binance Futures, Kraken Futures and AsterDex. It knows your exact **Account Margin Usage**, **Unrealized PnL**, and **natively includes accumulated funding fees** directly into the ROE calculations. What you see is your true net profitability.

If your margin usage hits the danger zone (e.g., Liquidation Buffer: 20%), it hard-blocks all new entries to protect you from a margin call.

**Unified Accounts & Multi-Collateral**
Some exchanges allow you to use non-USD assets as margin for Futures positions. Wick Magic Futures natively supports this:

* **Hyperliquid (Unified Account):** If your account is set to Unified mode, your spot USDC balance is automatically available as collateral for perps positions. The strategy reads both your perps and spot balances via the Hyperliquid API, combining them into a single real available margin figure. No manual transfers needed — if you hold USDC in spot, it backs your futures trades.
* **Kraken Futures (Multi-Collateral):** Kraken Futures allows you to use BTC, ETH, EUR, and other assets as margin alongside USD. The strategy connects via a dedicated real-time WebSocket feed that reads your full multi-collateral balance across all assets. Your configured **Total Capital** acts as a per-pair allocation cap, while the WebSocket provides the real margin ceiling from your entire portfolio.
* **Binance Futures:** The strategy reads your native margin and position data directly from the Binance Futures API. Standard USDT-margined and USDC-margined contracts are fully supported.
* **AsterDex:** Reads your native margin, position, liquidation price and real cumulative funding, with live funding, Open Interest and tape data.
* **BYDFi:** Position, margin and liquidation data are read through Gunbot. The Funding Rate Guard, the Open Interest Guard and the Exchange Safety Net are not available on BYDFi.

**Futures Exchange is detected automatically.** The strategy reads the position through the adapter of the pair's real Gunbot exchange. If the **Futures Exchange** editor value is missing it is filled from the pair, and if it does not match the pair's exchange you get a one-time warning while the pair's exchange is used. This prevents a Binance pair from being read with the Hyperliquid adapter (and blocked by Hyperliquid's $10 minimum).

**Collateral fixes in v1.5.16**
* **BTC collateral mode** (Kraken `orderflow_krakenfutures_btc*` and Binance `orderflow_binancefutures_btc*`): every capital check now uses the converted USD value. With CAPITAL `1` BTC, re-buys and DCA are no longer blocked as if the budget were $1.
* **AsterDex Multi-Assets:** pairs whose coin is also a collateral asset (SOL, ETH, BTC...) are no longer blocked by the capital guard. CAPITAL counts only what the pair really has open.

> **Tip:** On exchanges where Gunbot cannot see your full collateral (e.g., non-USD assets on Kraken Futures, or spot USDC on Hyperliquid Unified Accounts), set your **Total Capital** to match your total available margin in USD. The strategy uses it as the effective margin budget.

### Compound Profits

Trade Size adjusts automatically based on cumulative realized PnL. Every time a full cycle closes, the bot calculates the net PnL and adds it to a running offset: the total profit or loss of your completed cycles.

**Since v1.5.17 the Trade Size grows in proportion to that profit versus your Total Capital.** If your completed cycles made +5% of your Total Capital, every order of the next cycle (entry, re-entry and DCA) is 5% bigger. If they lost 5%, every order is 5% smaller.

* **Winning cycles:** every order of the next cycle is slightly larger, in line with your real return.
* **Losing cycles:** every order shrinks the same way to protect capital.
(Hard floor at 25% of base size to prevent infinite shrinking).

**Why it changed:** before, the full offset was added to *every* order of the cycle, DCA included. A few winning cycles plus several DCAs could then use far more capital than the profit actually made. Existing offsets keep working with the new rule, so there is nothing to reset. Set **Total Capital** to your real budget for the pair, since compound now measures your return against it.

> **Example:** Total Capital 400 USDT, Trade Size 20. Your closed cycles made +12 USDT (+3% of capital). Every order of the next cycle uses **20.60 USDT**, a DCA included, instead of 32 USDT with the old rule.

**What changed in v1.5.16**
* The compound offset is kept in the **pair state**, not written to `config.js`. Every config write restarted the Gunbot core, which is now gone.
* **Shorts** are counted correctly.
* The offset is only seeded while a position is open, never right after a close, and the closes are walked in the right order.
* **Switching Compound Profits off resets it.** Turn it back on to start again from your base Trade Size.

### 🔥 Win Streak Trading Limit (Experimental)

*Size up while the pair is winning. Back to base the moment it stops.*

**Win Streak Trading Limit (%)** (in the *Experimental & Logging* tab, `0` = off) raises the **next entry** after every cycle closed in profit:

* Each winning cycle adds this % of your Trade Size to the next entry. Example with Trade Size 10 and 50%: 10 → 15 → 20 → 25...
* The **first DCA** of a cycle or a **losing close** (Kill Position, Liquidation Guard, stop) sends it back to the base Trade Size. After a DCA it can step up again on the next profitable close.
* Only the **entry** grows. DCA and re-buys keep their normal size.
* Long and short keep their own streak.
* **Capped at 2× the Trade Size** (v1.5.24). Changing the Trade Size sends the streak back to the base. **CAPITAL** still caps the exposure.
* When it is on, it **replaces Compound Profits** for the entry size.

```text
🔥 Win Streak    3 → TL 25.00 USD      ← 3 winning cycles in a row, next entry 25 USD
🔥 Win Streak    0 → TL 10.00 USD      ← back to base
```

**Min Notional (USD)**
An order can end up below the exchange's minimum order value, either because Compound shrank your trade size or because your Trade Size is simply small. **Min Notional (USD)** handles both cases:
* **With Compound Profits on**, an entry or re-entry that the compound floor would push below the minimum is **sized up to Min Notional** instead, so a losing streak can never leave the bot unable to trade.
* **Otherwise**, an order below the minimum is **blocked and logged** instead of sending a doomed request to the exchange.

Set it to your exchange's minimum. Recommended on Hyperliquid: `11` (the exchange minimum is $10, and Hyperliquid also enforces a hard $10 floor regardless of this setting). `0` disables the check.

Since v1.5.16 Min Notional also sets:
* the **minimum size for closes and partials**, and
* the **dust threshold**: a position below it is treated as dust and gets one clean close attempt.

A **full close is never blocked** by the exchange minimum. The minimum only applies to opening and to partials. If a partial slice would end up just under the minimum, the partial sells the smallest amount that meets it, as long as the position allows it.

---

## 🔹 17. Dump & Pump Protection & Elastic Exits

In Futures, holding a losing position while the market trends against you is fatal — whether you're **long in a dump** or **short in a pump**.

**Dump & Pump Protection:** During a sharp, confirmed adverse orderbook move, the bot's normal Minimum Profit requirement might be too high for upper DCA lots to exit in time. Dump & Pump Protection temporarily **lowers the profit floor** (e.g., to 0.4%) when the OB confirms adverse pressure — **bearish for LONG positions (dump), bullish for SHORT positions (pump)** — allowing the bot to rapid-fire partial exits and reduce your exposure quickly before the move deepens.

> ⚠️ Hard rule: the position must still be **in profit** (price on the correct side of Break Even) before any exit fires. Closing at a loss is never permitted — unless **Allow Partial Close Below Entry** is enabled, which permits per-fill profitable reductions below the position average. See [Below-Entry Partial Close](#-below-entry-partial-close-soft-reduction).

**Elastic Trailing:** The bot dynamically widens its trailing stop during high volatility (so you don't get wicked out) and tightens it when the market slows down (to lock in gains). Applies to both LONG and SHORT exits.

**Partial closes at the real exit price:** partials sell at market, so their minimum close profit (**Partial Close Min ROE**) is checked at the real exit price. Before, with Dump/Pump Protection lowering the target, the check could be taken at the lowered target and the partial never fired. The chart line and the `Next Partial Close OF` tile no longer show a target below that floor. While a partial waits for the Heikin Ashi candle to turn, the `🌊 Partial SELL` tile shows `⏳ waiting HA red` (LONG) or `⏳ waiting HA green` (SHORT) instead of `READY`.

**Trailing Exit Min Profit (%):** A trailing exit intentionally does not wait for the full *Minimum Profit to Exit* target, so a sharp reversal is not left waiting for it. By default it only requires a small fee-covering minimum (roughly twice your exchange fee). If you find trailing exits firing on almost no real move from entry, set **Trailing Exit Min Profit (%)** to the minimum move from your average entry that a trailing exit needs before it may fire. For example `1` requires at least 1%. Leave it at `0` to keep the default fee-based floor. It does not affect the full profit target, which still uses *Minimum Profit to Exit*.

---

## 📉 Below-Entry Partial Close (Soft Reduction)

> **Toggle:** `Allow Partial Close Below Entry`  
> **Default:** `false` (disabled)  
> **Works with:** Both OrderFlow and Legacy partial close modes, LONG and SHORT

By default, Wick Magic Futures only allows partial closes when the close price is **above your position's average entry** (for LONG) or **below it** (for SHORT). This is a safety measure — the exchange calculates PnL against your average entry, so closing below it registers as a realized loss.

When **Allow Partial Close Below Entry** is enabled, the strategy looks at your position **fill by fill** instead of as one averaged block. If you bought some units at a lower price and the current price is above *that specific fill*, the strategy will close those units — even though the current price is still below your overall position average.

**⚠️ This is technically a soft reduction, not a "profit".** The exchange will report it as a realized loss because it measures against your position's average entry price. However, the specific units being closed were acquired at a lower price — so from a per-fill perspective, they're profitable.

### Why use it

In ranging or slowly recovering markets, your position can get stuck:

- You DCA'd multiple entries at different prices
- Price recovered above your cheapest fills but hasn't reached your average entry yet
- Standard partial close is blocked — nothing happens, position is frozen
- You wait... and the market drops again

With this toggle, the cheap fills get closed while they're profitable. This **reduces your exposure** and **captures the volatility** instead of sitting frozen waiting for a full recovery that may never come.

### Example — LONG position

```
Fill 1:  Buy 1.0 ETH @ $2,500
Fill 2:  Buy 1.0 ETH @ $2,000
Fill 3:  Buy 1.0 ETH @ $1,800

Position:  3.0 ETH
Avg Entry: $2,100 (exchange-reported)
Current price: $1,850
```

| | Standard mode | Below-Entry mode |
|---|---|---|
| Can close Fill 3? | ❌ No — $1,850 < $2,100 avg entry | ✅ Yes — $1,850 > $1,800 fill price |
| Exchange reports | — | Realized loss (~$250) |
| Actual fill P&L | — | +$50 on that 1.0 ETH |
| Remaining position | 3.0 ETH @ $2,100 | 2.0 ETH (expensive fills remain) |

After the partial close, the exchange recalculates your average entry **downward** (the "loss" gets absorbed). But the **true cost** of your remaining 2.0 ETH is actually **higher** — you sold the cheap fill and kept the expensive ones. This is why the strategy tracks True Cost Basis.

### Example — SHORT position

```
Fill 1:  Short 1.0 SOL @ $150
Fill 2:  Short 1.0 SOL @ $180
Fill 3:  Short 1.0 SOL @ $200

Position:  3.0 SOL SHORT
Avg Entry: $176.67 (exchange-reported)
Current price: $195
```

| | Standard mode | Below-Entry mode |
|---|---|---|
| Can close Fill 3? | ❌ No — $195 > $176.67 avg entry | ✅ Yes — $195 < $200 fill price |
| Exchange reports | — | Realized loss |
| Actual fill P&L | — | +$5 on that 1.0 SOL |
| Effect | Position frozen | Exposure reduced |

### True Cost Basis (TCB)

This is the critical safety mechanism. Without it, below-entry partials would corrupt your GAIN target.

**The problem:** after closing cheap fills below entry, the exchange's average entry drifts lower (for LONG). If your GAIN target still uses the exchange entry, it would trigger too early — and the final close could be a net loss because you kept only the expensive fills.

**The solution:** Wick Magic tracks the **true weighted average cost** of your remaining fills. When TCB is active, the GAIN target is calculated from TCB instead of the exchange entry.

```
Before partial:  TCB = $2,100 (same as exchange entry)
After closing Fill 3 (1.0 @ $1,800):
  Remaining fills = Fill 1 ($2,500) + Fill 2 ($2,000)
  TCB = ($2,500 + $2,000) / 2.0 = $2,250  ← real cost now
  Exchange entry = ~$1,971  ← distorted, NOT used for GAIN
```

### What the True Cost Drives (v1.5.16)

When **Allow Partial Close Below Entry** is on and a True Cost is being tracked, the whole position is managed against it, not against the distorted exchange entry:

* **Target Exit** — the full-close target, its chart line and its sidebar tile are measured from the True Cost.
* **Trailing** — the trailing stop only arms once the position is really in profit against the True Cost, and resets against it. No more trailing line that can never sell.
* **Re-entries and DCA** — the ladder follows the True Cost, so the bot keeps recycling lots after partials and bounces instead of freezing.
* **Partials between entry and True Cost** are allowed, and their minimum close profit is measured on the slice that is sold.
* The sidebar **Full Close** reference uses the same True Cost.

### TCB Persistence

* The True Cost is kept in the **pair state** and is **never written to `config.js`** (every config write used to restart the Gunbot core).
* On a **first entry** it starts from the **exchange entry price**, so a stale value from an older cycle can never leak in.
* When the position grows (DCA, Scale-In), the new size is added at its **real filled quantity and price**, taken from the exchange's own order history. Right after a partial, a stale position update from the exchange is ignored, so the True Cost stays exactly where the partial left it.
* **The whole cycle counts (v1.5.19+).** Every partial updates the True Cost with what it really earned or lost, fees included. Profits taken by partials above entry offset the losses of below-entry partials, so the True Cost does not sit higher than needed to close the cycle at zero. It never goes better than the exchange entry.
* **No phantom lots.** If Gunbot stores the same order twice after a restart, it is read only once.
* **No dust.** A partial that would leave less than Min Volume to Sell closes the whole position instead, as a normal full close.
* It survives Gunbot's own state reverts and restarts.
* On full position close, it resets automatically.

### 🎯 True Cost Basis Max Distance (v1.5.28)

After many below-entry partials taken at a loss, the True Cost of what is left can drift so far from price that the position would almost never reach its close. Example: a HYPE short with the exchange entry at 62 and a True Cost of 40. The short would need HYPE to fall to 40 before it could close.

**True Cost Basis Max Distance %** (Profit Taking Settings tab, next to Allow Partial Close Below Entry) sets a limit. When the True Cost moves more than this % away from the exchange entry **against the position** (above the entry for a long, below it for a short), it is dropped and the position starts fresh from the **exchange entry**.

* Losses already taken by earlier partials **stay as realized losses**. Nothing is hidden, the position simply gets a reachable target again.
* Needs **Allow Partial Close Below Entry** on.
* `0` = off (default). **Recommended for crypto: `25`.**

```text
HYPE short   exchange entry 62.00   True Cost 40.00   (35% away)
Max Distance 25  →  True Cost back to 62.00, the short can close near its entry again
```

**Manual recovery override:** the editor field **True Cost Basis (auto)** is only for emergencies. Leave it at `0` for normal use. Set it only if the pair state was lost in the middle of a cycle. A value more than 15% away from the current entry is ignored, and it is used for one cycle only. Never copy it to other pairs.

### What You See

**Sidebar (🎯 Position section):**
* `🧾 True Cost` — your TCB value and drift % vs the exchange entry. Green when tracking normally, red when the True Cost is worse than the exchange entry (expected: the remaining fills are the expensive ones).
* `💵 True uPnL` — unrealized PnL and ROE measured against the True Cost, so it includes the losses booked by below-entry partials. The exchange uPnL/ROE tiles keep using the exchange entry.

**Chart:**
* A `🧾 TCB` line at the True Cost price.
* Below-entry partial close targets appear as **orange lines** (instead of normal pink), making it easy to distinguish which partials are below your average entry.

### ⚠️ Important warnings

1. **The exchange will show realized losses.** This is expected. The exchange doesn't know your per-fill intent — it sees every close below avg entry as a loss. Your net P&L across the full position cycle should be the same or better.
2. **Your GAIN target shifts up.** After removing cheap fills, the remaining position is more expensive. TCB handles this automatically, but be aware that your full-close target will be higher than what the exchange entry suggests.
3. **Works best with multiple DCA entries at spread prices.** If all your fills are clustered at similar prices, there won't be any "cheap fills" to close. The feature shines with wide DCA spreads.
4. **Partial Close Min ROE (%) still applies.** In below-entry mode it is measured on the fill being sold (not on the average entry), and always at the real exit price.

### When to enable this

✅ Ranging markets where price bounces between your DCA levels but never fully recovers. Wide DCA spreads where bottom fills keep getting profitable and then dropping again. Pairs with high volatility but no sustained trend — capture the chop instead of waiting.

❌ Strong trending markets where a full recovery is likely — standard mode is more efficient. Positions with only 1-2 entries at similar prices — nothing to "reduce" profitably.

### Interaction with other features

- **Compound Profits**: TCB and Compound are independent trackers. Both can run simultaneously.
- **Dump & Pump Protection**: Below-entry partials still respect **Dump/Pump Protection** — the lowered profit floor applies to the fill-based calculation, checked at the real exit price.
- **Kill Position**: Uses unrealized PnL from the exchange, not TCB. If Kill Position triggers, it closes the full position regardless of TCB state.
- **Same Ratio**: Compatible. Only the price gate changes, not the sizing logic.

---

## 🔹 18. Auto-ATR DCA & Scale-In

### 💧 Auto-ATR DCA (Dynamic Spread)

Instead of guessing fixed percentage drops for your DCA (Re-Entry DCA Spread), Wick Magic Futures can look at the **Average True Range (ATR)**.

* High volatility? The DCA spread widens automatically to catch deeper wicks.
* Low volatility? The DCA spread tightens to keep accumulating in a tight range.

You can map this to the Period TF, Long TF, or Daily TF, and fine-tune the spacing with **Re-Entry ATR Multiplier**.

**How far is the next DCA?** With **Re-Entry DCA: Auto Spread** on, the distance from your last order is **Re-Entry ATR Multiplier × ATR** of the timeframe set in **Re-Entry DCA: Auto Spread Timeframe** (`long` = Period Long, e.g. 1h on `orderflow_institutional_fast`). The `📉 Next DCA` tile in the sidebar shows the exact price.

**The DCA ladder never freezes after a bounce.** A DCA normally has to land at a better price than your previous order. Earlier versions stopped the ladder for good the first time price bounced slightly and one order landed a bit worse than the last. Now a re-entry that is priced worse than the previous order is still allowed, as long as price remains **on the losing side of your overall average entry**. In other words: if averaging in still makes sense, the ladder keeps working. With below-entry partials on, "your average entry" means the **True Cost** of the position, so re-entries keep recycling lots after partials too.

**DCA after Scale-Ins:** after a partial close followed by Scale-In adds above it, the DCA follows the newest entries, as the `Next Re-Long / Re-Short` line on the chart already shows. No more dead zone between the old partial and the last add.

**Kill Position DCA Guard:** with Kill Position enabled, an adverse DCA that would leave too little room before the Kill Stop is skipped. See [Kill Position DCA Guard](#-kill-position-dca-guard).

**Restart & desync safety:** no DCA, rebuy or Scale-In is placed on the candle right after a restart, because the order history may still be incomplete. New entries without a position are not affected. If Gunbot stops receiving fills or candles (for example a dropped WebSocket), the strategy will not enter again on top of a filled order it cannot see yet, and pauses entries while candles are frozen.

### 📐 DCA Trading Limit Multiplier (Experimental)

*Bigger buys deeper in the ladder, so the average comes down faster.*

By default every DCA uses your normal Trade Size. **DCA Trading Limit Multiplier** (in the *Experimental & Logging* tab, `off` by default) makes each DCA buy bigger the deeper the ladder goes. It applies to every DCA, classic TA and OrderFlow re-entries, but **never to the first entry and never to Scale-In**.

| Mode | How the DCA grows |
| --- | --- |
| `off` | Normal Trade Size for every DCA. |
| `manual` | Each DCA is a fixed % bigger than the previous one. Separate factor for Long and Short (`1` = disabled). |
| `atr` | The DCA grows with how far price has moved against your average entry, measured in ATR of the timeframe you choose (`period`, `long` or `daily`). Separate sensitivity for Long and Short (`0` = disabled). |

* **Max Multiplier** caps any single DCA, in multiples of your Trade Size (default `3`).
* **CAPITAL** and **Min Notional** still apply after the multiplier.
* Short defaults are neutral (`1` / `0`): a short squeeze has no natural ceiling, so a growing short DCA carries more risk.
* The sidebar shows a `📈 DCA TL Mult` tile with the current multiplier and the size of the next DCA, e.g. `×1.47 → 36.75 USD (manual, DCA step 5)`.

> ⚠️ This raises your exposure quickly in a deep move. Set CAPITAL and your Kill Position with that in mind.

---

### 🚀 Scale-In (Pyramiding into Winners)

*DCA adds to a loser to improve your average. Scale-In adds to a winner to ride the trend.*

**What it is**
Scale-In lets the strategy **add to a position that is already in profit**, instead of only averaging down. It is a controlled form of pyramiding. It is **off by default**.

**The safety rules**
Every Scale-In add must pass all of these:

1. **The position must be genuinely in profit.** Scale-In never fires while you are losing.
2. **Profit must still be below your Target ROE.** Once the trailing stop arms at the profit target, Scale-In **locks for the rest of the cycle**. You never pyramid into a move that is already being harvested.
3. **The OrderFlow signal and the S/R rules still apply**, exactly as for any other entry.
4. **A cap on the number of adds per cycle**, set separately for Long and Short.
5. Optionally, **at least one partial close must have happened first**.

**Scale-In: Allow While Underwater** (off by default) relaxes rule 1: it also allows an add on a favorable bounce while the position is still net negative overall, for example after an adverse DCA extended the position at a worse price. Scale-In and adverse DCA trigger on opposite moves from the last fill, so they take turns instead of competing. **Scale-In Max Adds** still caps it. Rule 2 (below the Target ROE) still applies.

**Confluence Scale-In Gate** *(experimental, Experimental & Logging tab, off by default)* makes Allow While Underwater safer. While the **Confluence trend is strongly against your position** (strongly bearish for a long, strongly bullish for a short), Scale-In only adds while the position is **in profit**, never below your entry. When the market turns sideways or in your favor, Allow While Underwater works again. It uses **Confluence Min Score**. DCA and rebuys are not affected.

**Partials come first.** With partial closes on, a Scale-In add never fires before the newest entry has reached its partial close target. The newest slice takes its partial first, and the next add counts from there, so the position trims on the way up instead of only growing.

**Direction — a raw price rule**
**Scale-In Direction** decides on which side of your **last order price** an add may trigger. It is a plain price direction, the same for Longs and Shorts:

| Setting | Add fires when |
| --- | --- |
| `above` | Price is above the last order |
| `below` | Price is below the last order |
| `both` | Either of the two |

Because the profit rule always applies, a direction that is adverse for your side simply will not add anything unless you are still ahead. In practice:
* **Long:** `above` is the classic pyramid (add as price climbs).
* **Short:** `below` is the classic pyramid (add as price falls).
* **Both:** useful in ranging markets where you want to add on either side of the last fill while in profit.

**Parameters**

| Parameter | Default | Description |
| --- | --- | --- |
| **Enable Scale-In** | `false` | Master switch. |
| **Scale-In Direction** | `above` | `above`, `below` or `both`, relative to the last order price. |
| **Scale-In Spread Above Last Order (%)** | `0` | Distance above the last order required to trigger an add. Set 0 to disable this direction entirely. |
| **Scale-In Spread Below Last Order (%)** | `0.5` | Distance below the last order required to trigger an add. Independent of the Re-Entry DCA Spread. |
| **Scale-In Max Adds (Long)** | `3` | Maximum adds per cycle while the position is Long. `0` = unlimited (your capital limit is the only brake). Resets when the cycle closes. |
| **Scale-In Max Adds (Short)** | `3` | Same, applied while the position is Short. |
| **Scale-In: Allow While Underwater** | `false` | Also allow adds on a favorable bounce while the position is still net underwater. Max Adds still applies. |
| **Re-Entry Scale: Auto Spread** | `false` | Calculate the "above" spread automatically from ATR instead of the fixed percentage. |
| **Re-Entry Scale: Auto Spread Timeframe** | `long` | Timeframe used for that ATR: `period`, `long` or `daily`. |
| **Scale Only After Partial Close** | `true` | Blocks every Scale-In add until at least one partial close has happened. |

> ⚠️ **Note on Scale Only After Partial Close:** it is ON by default, and partial closes need at least two entries in the position. If you want Scale-In to work from the very first profitable move, switch it off.

**Example — SOL Long**

```text
Enable Scale-In:                         true
Scale-In Direction:                      above
Scale-In Spread Above Last Order (%):    0.5
Scale-In Max Adds (Long):                3
Scale Only After Partial Close:          false
Target ROE (%):                          1.2
```

You are long SOL from $150.00.
* Price rises to $150.75, which is 0.5% above your last order and about +0.5% in profit. That is inside the profit window (above 0%, below 1.2%). **Add #1 fires.**
* Price keeps climbing, and each further 0.5% above the newest fill can trigger another add, up to 3 in total.
* Once profit reaches the 1.2% target, the trailing stop arms and Scale-In **locks** for the cycle. From here the strategy only manages the exit.

**Sidebar**

```text
📈 Scale up        target ~150.75            ← next Scale-In trigger (Long)
📉 Scale down      target ~149.25            ← next Scale-In trigger (Short)
📈 Scale up        ⏳ IN ZONE                ← price is at the trigger and the profit window allows the add
📈 Scale up        ⏳ waiting profit         ← price is at the trigger, but the position is not yet in the profit window
📈 Scale up        🔒 LOCKED (trail armed)   ← no more adds this cycle
🔒 Above guard     WAITING PARTIAL           ← Scale Only After Partial Close is holding it back
```

**When to use it**
✅ Trending pairs with clean momentum, where you want to size up into strength.
❌ Choppy, mean-reverting markets, and low-leverage setups where you would rather keep the position small. Remember that every add also raises your total exposure, so set **Scale-In Max Adds** with your leverage and capital in mind.

---

## 🔹 19. OrderFlow Presets

Wick Magic Futures ships with **11 ready-to-trade profiles** plus a full manual mode. Each preset auto-configures timeframes, profit targets, trailing behavior, session gating, and all internal tuning — while always preserving your personal settings. These are never overwritten by a preset switch:

* **Account & sizing:** Total Capital, Trade Size, Leverage, Futures Exchange, Position Direction, Entry Cooldown, Compound Profits (OF and Classic TA), Win Streak Trading Limit, Institutional Absorption
* **Direction & modes:** Institutional Trend Engine and Timeframe, Trend Shield Engine, Profit Target Mode, Dead Zone Mode
* **Risk settings:** Max Annualized Funding Rate (%), **all Kill Position settings** (the master switch, Trailing Stop, the USD loss / trail / take-profit values, the mode, the ATR multipliers, the trail activation and the Kill Position DCA Guard), Circuit Breaker, Volatility Percentile Gate, ATR Strength Classifier, ROC Momentum Filter, Chop Guard, and the S/R Direction Exit loss mode, max loss and max position

> **Your stop is never switched off by a preset.** Before v1.5.5 a preset switch could turn Kill Position off without warning. Kill Position is always set by you: no preset touches it.

### How Presets Work

Select a **Strategy Preset** from the Gunbot editor dropdown. The engine applies the preset once, then locks — any manual change you make afterward is yours and won't be overwritten unless you switch to a different preset. Switching presets mid-run is fully supported: the engine detects the change on the next tick and re-applies the new profile cleanly.

---

### Standard Profiles

### `orderflow_scalp`

Fast entries on a 5-minute candle with 4-hour trend context. Designed for 24/7 operation on liquid pairs.

* No Institution Hours gating — runs around the clock.
* Moderate profit targets and trailing range.
* S/R Confluence and Smart S/R Bias enabled.

### `orderflow_scalp_fast`

Same 5-minute entry candle as Scalp, but with **1-hour trend context** instead of 4 hours. Reacts faster to trend changes with tighter profit targets and trailing stops. Ideal for volatile markets or pairs with fast-moving structure.

### `orderflow_institutional`

Higher-conviction entries on a 15-minute candle with 4-hour trend context. Built for quality over quantity.

* **Institution Hours active** (7 AM – 9 PM UTC, scout mode outside hours).
* Institutional Absorption detection ON.
* Wider trailing range and higher profit targets.
* Dump/Pump Protection enabled.

### `orderflow_institutional_fast`

Same 15-minute entry candle as Institutional, but with **1-hour trend context**. Combines the session-aware conviction of Institutional with faster trend reactivity and tighter profit targets.

---

### Hyperliquid Profile

### `hl_autopair`

Built for Hyperliquid traders who run **several pairs at once** with Gunbot AutoConfig rotation. It starts from the Scalp profile (5-minute entries with 4-hour trend context) and adds stricter margin discipline, so that five simultaneous pairs cannot overextend your account:

* **Max DCA Trades: 1** per position instead of 2 (classic TA mode only; in OrderFlow mode re-entries are limited by **Max Re-Entries per S/R Level** and **Total Capital**).
* **Smart Capital ON**, with an earlier 85% usage threshold.
* **Funding Rate Guard in New Entries Only mode.** It blocks new positions during extreme funding but never abandons a position that is already open.
* **Institution Hours OFF**, because rotating pairs would otherwise be cut out of session.

Capital, Trade Size, Leverage and Direction are set per pair by AutoConfig and are never touched by this preset.

---

### Kraken Futures Profiles

### `orderflow_krakenfutures_full`

For Kraken Futures traders with **multi-collateral portfolios** (USD, BTC, ETH, EUR, etc.). The strategy dynamically reads your true available margin in real time via a dedicated WebSocket connection and uses it as your trading budget. Your configured **Total Capital** acts as a per-pair allocation cap, while the live WebSocket data provides the real margin ceiling.

Uses 5-minute entry candles with 1-hour trend context and the same profit targets as Scalp.

### `orderflow_krakenfutures_full_fast`

Same as the Full Collateral profile above but with **tighter targets and faster trailing** for more reactive trading on Kraken Futures multi-collateral accounts.

### `orderflow_krakenfutures_btc`

Built for Kraken Futures traders who hold and think in BTC. Set your **Total Capital** and **Trade Size** directly in Bitcoin — the strategy auto-converts everything to USD in the background using the live BTC price. All sidebar metrics (Total Capital, Trading Limit, Used Capital, PnL) display natively in BTC.

Uses 5-minute entry candles with 1-hour trend context and the same profit targets as Scalp.

### `orderflow_krakenfutures_btc_fast`

Same BTC-native experience as above but with **tighter targets and faster trailing**. For Kraken Futures BTC holders who want faster cycle times.

---

### Binance Futures Profiles

### `orderflow_binancefutures_btc`

For Binance Futures traders who want to **set their capital and trade size in BTC** instead of USD. The strategy auto-converts to USD notional using the live BTC price — all position sizing, capital guards, and compound profit tracking operate in real USD behind the scenes, while you configure and monitor everything in BTC.

This is particularly useful for trading pairs like USDT-BTC where the minimum notional (0.001 BTC) makes USD-based sizing impractical at high BTC prices.

Uses 5-minute entry candles with 4-hour trend context (same cadence as Scalp).

### `orderflow_binancefutures_btc_fast`

Same BTC-native configuration as above but with **1-hour trend context**. Tighter profit targets and faster trailing for quicker cycle times on Binance Futures.

---

### Manual Mode

### `customized`

Full manual control. All parameters are user-defined — no preset values are applied. The engine only fills missing keys and normalizes types but never overwrites your settings. Use this when you want to build your own configuration from the ground up.

---

### Preset Comparison Table

The table below shows the **key differences** between each profile. All other settings (OrderFlow core, S/R, GA calibration, etc.) are shared across profiles.

| Setting | Scalp | Scalp Fast | Institutional | Inst. Fast | HL AutoPair | KF Full | KF Full Fast | KF BTC | KF BTC Fast | BF BTC | BF BTC Fast |
|---|---|---|---|---|---|---|---|---|---|---|---|
| **Candle Period (min)** | 5 | 5 | 15 | 15 | 5 | 5 | 5 | 5 | 5 | 5 | 5 |
| **Candle Period (long)** | 240 | 60 | 240 | 60 | 240 | 60 | 60 | 60 | 60 | 240 | 60 |
| **Target ROE (%)** | 1.2 | 0.9 | 2 | 1.4 | 1.2 | 1.2 | 0.9 | 1.2 | 0.9 | 1.2 | 0.9 |
| **Minimum Profit (%)** | 0.9 | 0.6 | 1.2 | 0.8 | 0.9 | 0.9 | 0.6 | 0.9 | 0.6 | 0.9 | 0.6 |
| **Trailing (%)** | 0.5 | 0.35 | 0.75 | 0.5 | 0.5 | 0.5 | 0.35 | 0.5 | 0.35 | 0.5 | 0.35 |
| **Min Trail (%)** | 0.3 | 0.2 | 0.4 | 0.3 | 0.3 | 0.3 | 0.2 | 0.3 | 0.2 | 0.3 | 0.2 |
| **Max Trail (%)** | 2 | 1.5 | 3 | 2 | 2 | 2 | 1.5 | 2 | 1.5 | 2 | 1.5 |
| **DCA Drop (%)** | 1 | 0.75 | 1.5 | 1 | 1 | 1 | 0.75 | 1 | 0.75 | 1 | 0.75 |
| **Max DCA Trades** (TA mode only, not used by OrderFlow) | 2 | 2 | 1 | 1 | 1 | 2 | 2 | 2 | 2 | 2 | 2 |
| **Entry Cooldown** | 2 | 2 | 5 | 4 | 2 | 2 | 2 | 2 | 2 | 2 | 2 |
| **Institution Hours** | OFF | OFF | ON | ON | OFF | OFF | OFF | OFF | OFF | OFF | OFF |
| **Dump/Pump Protect** | OFF | OFF | ON | ON | OFF | OFF | OFF | OFF | OFF | OFF | OFF |
| **S/R Proximity (%)** | 1 | 0.8 | 1 | 0.8 | 1 | 1 | 0.8 | 1 | 0.8 | 1 | 0.8 |
| **Smart Capital** | OFF | OFF | OFF | OFF | ON (85%) | OFF | OFF | OFF | OFF | OFF | OFF |
| **Funding Guard** | ON | ON | ON | ON | ON, entry-only | ON | ON | ON | ON | ON | ON |

**How to read this table:**
* **Standard vs Fast**: Fast variants tighten the profit targets and trailing for shorter hold times. The Scalp and Institutional Fast profiles also move the long candle period from 4 hours to 1 hour, which makes their trend filter more reactive.
* **Scalp vs Institutional**: Institutional uses 15-minute candles (fewer but higher-conviction entries), wider targets, Dump/Pump Protection and enforces Institution Hours. Scalp runs 24/7 with 5-minute candles and tighter targets.
* **KF / BF variants**: Same core logic as Scalp, with automatic collateral handling for their respective exchanges. The standard Kraken profiles already use 1-hour trend context, the standard Binance BTC profile uses 4 hours. Set your Total Capital and Trade Size in BTC on the BTC profiles: the strategy converts everything internally.
* **HL AutoPair**: Scalp values with stricter capital discipline (1 DCA, Smart Capital at 85%, entry-only funding guard) for multi-pair AutoConfig rotation.
* **Funding Guard**: every preset switches the Funding Rate Guard on. Your **Max Annualized Funding Rate (%)** is always preserved.

---

## 🔹 20. Editor Settings Reference

Below are the key parameters configurable directly from the Gunbot GUI editor, organized by section. Parameter names shown are the **GUI labels** users see in the editor. Defaults shown are the editor defaults. Presets can set different starting values, see Section 19.

### Preset Configuration

| Parameter | Default | Description |
| --- | --- | --- |
| **Strategy Preset** | `orderflow_scalp` | Choose a preset profile. Options: `orderflow_scalp`, `orderflow_scalp_fast`, `orderflow_institutional`, `orderflow_institutional_fast`, `hl_autopair`, `orderflow_krakenfutures_btc`, `orderflow_krakenfutures_btc_fast`, `orderflow_krakenfutures_full`, `orderflow_krakenfutures_full_fast`, `orderflow_binancefutures_btc`, `orderflow_binancefutures_btc_fast`, or `customized`. See Section 19 for a full comparison of what each preset changes. |
| **Total Capital (USD)** | `1000` | Total **margin** budget this pair can use: real money, not leveraged. See [Total Capital vs Trade Size](#-total-capital-vs-trade-size). Preserved across presets. For Kraken Futures with multi-collateral: set this to your total available margin value in USD. For BTC collateral presets (KF or BF): set this value in BTC — the strategy auto-converts to USD using the live BTC price. |
| **Trade Size Per Entry (USD notional)** | `25` | Leveraged size (notional) of each single entry, not real money. Margin used = Trade Size ÷ Leverage (50 at 5x = 10 of real money). For BTC collateral presets: set this value in BTC (e.g. 0.001) — auto-converted to USD notional. |
| **Compound Profits** | `false` | Automatically adjusts Trade Size after each completed full close, in proportion to the realized PnL versus your Total Capital, the same on entries and DCAs. Hard floor at 25% of base value. |
| **Warmup Sampling** | `true` | Blocks new Orderflow entries until enough GA calibration samples are collected (default 180 samples, one per candle: about 15 hours on 5m candles, 45 hours on 15m). Re-entries on existing positions are never blocked. |
| **Compound Profits (Classic TA)** | `false` | Same as Compound Profits but for the classic TA entry branch. |
| **Min Notional (USD)** | `0` | Minimum USD notional for OrderFlow entries and re-entries. With Compound on, a compounded size below it is raised to it; otherwise orders below it are blocked and logged instead of being sent to the exchange. When set, it is also the minimum size for closes and partials, and positions below it are treated as dust. A full close is never blocked. Set to your exchange minimum. Recommended `11` on Hyperliquid. `0` disables. |
| **Futures Exchange** | `hyperliquid` | Select the futures exchange: `hyperliquid`, `dydx`, `binancefutures`, `krakenFutures`, `bydfi`, `asterfutures`. Tells the strategy which adapter to use for reading native position data. If it is missing it is filled from the pair's Gunbot exchange, and on a mismatch the pair's real exchange is used (with a one-time warning). |

### Essential Strategy Settings

| Parameter | Default | Description |
| --- | --- | --- |
| **Position Direction** | `auto` | Choose `long`, `short`, or `auto` (algorithm decides based on trend). |
| **Candle Period (min)** | `5` | Timeframe of each candle in minutes. Options: 1, 3, 5, 15, 30, 60. |
| **Candle Period (long)** | `240` | Long timeframe for trend filter and S/R levels. Options: 60, 120, 240, 360, 480, 720, 1440. |
| **Candle History Length** | `400` | Number of candles to fetch for indicator calculations. |
| **Ignore Trades Before** | `0` | Timestamp to avoid processing historical trading data. |
| **Open Positions Enabled** | `true` | Allow or disable opening new positions and increasing existing ones. |
| **Close Positions Enabled** | `true` | Allow or disable closing positions. |
| **Stop After Full Close** | `false` | After the position is fully closed, don't open a new one. |
| **Entry Cooldown (candles)** | `3` | Minimum number of candles to wait between any two entries. Since v1.5.24 it also counts from the last partial close, so a slice is not bought back right after it was sold. |

### Trend & Direction

| Parameter | Default | Description |
| --- | --- | --- |
| **⭐ Enable Institutional Trend** | `true` | Replaces the default AUTO direction logic with a configurable macro trend method. Only applies when Position Direction is `auto`. Does not gate entries — direction only. |
| **Institutional Trend Engine** | `supertrend` | Macro bias method: `sma200` (price vs SMA200), `smacross` (SMA100 vs SMA200 cross), `supertrend` (SuperTrend direction), `emadual` (EMA33 daily + EMA200 long TF, conflict uses SuperTrend tiebreaker), `confluence` (multi-confirmation engine, sticky direction). |
| **Institutional Trend Timeframe** | `long` | Timeframe for the Institutional Trend indicator: `period` (main TF), `long` (HTF), `daily`. |
| **Enable Trend Shield (Entry Gate)** | `false` | Block entries when trend signals are against your position direction. Independent of Institutional Trend — this is an entry gate, not a direction selector. |
| **Trend Shield Engine** | `supertrend` | Engine for Trend Shield: `supertrend`, `sma200`, `confirm`. |
| **SuperTrend Period** | `10` | ATR period used by SuperTrend. |
| **SuperTrend Multiplier** | `3` | ATR multiplier used by SuperTrend. |
| **Trend Debug Logs** | `false` | Enable verbose trend diagnostics in console. |
| **Confluence Min Score** | `5` | Confluence engine only. Minimum confidence required to commit to a direction. Higher = fewer direction flips. Range: 2–9. |
| **Confluence: Use VWMA** | `true` | Enables an additional volume-weighted component. |
| **Confluence: HTF Weight** | `1.5` | How much the higher-timeframe bias dominates. |
| **Confluence: Fast EMA** | `9` | Fast EMA period. |
| **Confluence: Slow EMA** | `21` | Slow EMA period. |
| **Confluence: Trend EMA** | `55` | Macro EMA period. |

### Futures Safety

| Parameter | Default | Description |
| --- | --- | --- |
| **Leverage** | `3` | Leverage multiplier. Set to 0 for dynamic leverage (exchanges like Kraken Futures that set leverage automatically). Range: 1–50. |
| **Enable Liquidation Guard** | `true` | Emergency-close the entire position if price nears the liquidation price. |
| **Liquidation Buffer (%)** | `20` | Trigger emergency close if price is within this percentage of the liquidation price. Range: 2–50%. |
| **Keep Minimum Position** | `false` | Always keep a minimum position size after partial closes. |
| **Keep Min Value (USD notional)** | `0` | Minimum position notional to preserve. |
| **Enable Kill Position (uPnL Stop)** | `false` | Master switch for the USD-based emergency exit. Closes the entire position at market if uPnL hits the configured threshold. Runs before all other logic on every tick. |
| **Enable Trailing Stop** | `false` | Activates trailing mode. Tracks the peak uPnL reached during the position. Fires if uPnL drops more than Trail Distance below that peak. Only arms once profit reaches the Trail Activation level, and never closes below break-even. Hard stop remains active in parallel. |
| **Kill Position Loss (USD)** | `100` | Maximum tolerable loss in USD. Closes position immediately if unrealized PnL (funding-adjusted, from exchange) drops to or below -$X. In ATR mode it acts as a safety floor: the stop uses whichever is larger, this value or the ATR threshold. Replaced by Risk Per Trade % when that is on. Any value. |
| **Trail Distance (USD)** | `50` | Trail distance in USD from peak uPnL. Example: peak was +$200, trail is $50 → kill fires at +$150 uPnL. Any value. |
| **Kill Position Take Profit (USD)** | `0` | Flat USD take profit target. If unrealized PnL reaches +$X the position closes immediately. Set to 0 to disable. Independent of ROE trailing — ideal for small entries where a fixed dollar target makes more sense than a percentage. Any value. |
| **Kill Position Mode** | `USD` | `USD` = fixed dollar thresholds (classic). `ATR` = dynamic thresholds that scale with volatility and position size. In ATR mode, stop/trail/TP are computed as multiplier × ATR × position_qty, auto-adjusting per pair and market conditions. |
| **KP ATR Hard Stop Multiplier** | `2.2` | ATR mode only. Hard stop distance = this × ATR × position_qty. Higher = wider stop. Example: 2.2 × ATR of $1.50 × 10 qty = -$33 kill threshold. Range: 0.5–5. |
| **KP ATR Timeframe** | `period` | ATR mode only. Timeframe of the ATR used by Kill Position: `period` (default, the pair's candle period), `long` or `daily`. Longer = wider, steadier stops for positions held longer. |
| **KP ATR Trail Distance Multiplier** | `1.4` | ATR mode only. Trail distance from peak uPnL = this × ATR × position_qty. Lower = tighter trail. Range: 0.2–12. |
| **KP ATR Take Profit Multiplier** | `0` | ATR mode only. Take profit = this × ATR × position_qty. Set to 0 to disable. Example: 3.0 × ATR of $1.50 × 10 qty = +$45 TP. Range: 0–6. |
| **KP Trail Activation (USD)** | `0` | USD mode only. The trail only arms once uPnL reaches this value. `0` = automatic: set to the trail distance, so the earliest exit is break-even and never a loss. Values below the trail distance are raised to it. Set above the trail distance for a profit-only exit. |
| **KP ATR Trail Activation Multiplier** | `0` | ATR mode only. The trail only arms once uPnL reaches this × ATR × position quantity. `0` = automatic (same as the Trail Distance Multiplier). Set higher for a profit-only exit. Scales with volatility and position size. |
| **Trailing Only Full Close** | `false` | Needs Kill Position and Enable Trailing Stop. The Kill Position trail becomes the only full close in profit: no fixed close at Target ROE / Minimum Profit and no dynamic trailing. Arms at Target ROE, never closes below break-even plus fees. See Section 10. |
| **Kill Position DCA Guard (%)** | `50` | Only when Kill Position is enabled. Skips an adverse OrderFlow re-entry (DCA) if, after the add, less than this % of your Kill Position loss would be left before the Kill Stop. Works in USD and ATR mode. Scale-In adds are not affected. `0` disables. Range: 0–90. |
| **Circuit Breaker — Max Daily Loss %** | `0` | Daily realized PnL circuit breaker. If accumulated realized losses for the day exceed this % of CAPITAL, all new entries (OF and TA) are blocked until UTC midnight. Set to 0 to disable. Example: 3.5 means stop opening new positions after losing 3.5% of your CAPITAL in one day. With Risk Budget on, it is the daily limit of the whole account. Range: 0–20. |
| **Risk Budget (Account-Wide)** | `off` | `off`, `monitor` (logs only) or `enforce`. One shared daily and weekly loss budget for all pairs on the exchange. Fresh entries that do not fit are reduced or blocked; exits, trailing, Kill Position and DCA never are. See Section 10. |
| **Risk Capital Source** | `fixed` | `fixed` = CAPITAL, read as the account's capital (not added up across pairs). `wallet_equity` = real account equity, fixed at the start of each day and week. `wallet_free` = same, and the risk per trade shrinks as free margin is used. |
| **Risk Per Trade %** | `0` | Max loss per position as % of the risk capital. With Risk Budget on enforce, the Kill Position hard stop is exactly this amount. Requires Kill Position on. `0` = off. Range: 0–10. |
| **Risk Auto Size** | `false` | Needs Risk Per Trade % above 0 and Risk Budget on enforce. Sizes every fresh entry from the pair's volatility so each pair risks the same. DCA, rebuys and Scale-In use the auto entry as their base. Never below Min Notional, never above CAPITAL. |
| **Risk — Max Weekly Loss %** | `0` | Account-wide weekly loss limit as % of the risk capital. Blocks new entries on all pairs until Monday 00:00 UTC. `0` = off. Range: 0–50. |

### Exchange Safety Net (Hyperliquid)

| Parameter | Default | Description |
| --- | --- | --- |
| **Enable Exchange Safety Net** | `false` | Places real trigger orders directly on Hyperliquid that survive a bot crash, network outage or server shutdown. The stop needs Kill Position on with a loss value set; the take profit can be used on its own. Hyperliquid only. See Section 12. |
| **Place Stop Loss** | `true` | Places a native Stop Market order when a position is open. Derived from Kill Position Loss, slightly wider so the software stop acts first. Needs Kill Position enabled. |
| **Place Take Profit** | `false` | Places a native Take Profit Market order. When no custom target is set it mirrors your Target ROE. Works with or without Kill Position. |

### Smart Capital Management

| Parameter | Default | Description |
| --- | --- | --- |
| **Enable Hard Stop** | `false` | Closes a portion of the position once capital usage threshold is reached. |
| **Usage Threshold (%)** | `90` | Percent of capital used to trigger reduction. Options: 65, 70, 75, 80, 85, 90. |
| **Hard Reduction (%)** | `20` | Portion of position to close when triggered. Options: 20, 30, 40, 50, 70, 80, 90. |

> **How Smart Capital measures usage:** Capital usage is calculated based on your **actual margin committed** to the position — not the full notional value. For example, with 5x leverage and a $200 notional position, your real margin is $40. Smart Capital compares that $40 against your configured Total Capital to determine your usage percentage. This ensures the threshold fires accurately regardless of your leverage level.

### Orderflow Mode

| Parameter | Default | Description |
| --- | --- | --- |
| **Enable Orderflow Mode** | `true` | Master switch for live OB imbalance and tape analysis. |
| **Signal Pair** | *(empty)* | Pair to use as the OrderFlow signal source instead of the trading pair. Example: `USDT-ETH`. Must be actively cycling in Gunbot on the configured Signal Exchange. Leave empty to use the trading pair. |
| **Signal Exchange** | *(empty)* | Exchange to read Signal Pair data from. Example: `binance`. Leave empty to use the same exchange as the trading pair. Only has effect when Signal Pair is also set. |
| **Allow Orderflow Re-Entry** | `true` | Allow orderflow to increase position (DCA) if signal confirms. |
| **Re-Entry DCA Spread (%)** | `0.5` | Required % move against position before DCA allowed. Range: 0–3%. |
| **Re-Entry DCA: Auto Spread** | `true` | Compute DCA spread automatically from ATR instead of fixed percentage. |
| **Re-Entry DCA: Auto Spread Timeframe** | `long` | Timeframe for automatic DCA spread: `period`, `long`, `daily`. |
| **Enable Scale-In** | `false` | Master switch for adding to a position that is in profit. Every add requires real profit and a position still below the Target ROE. Never fires while losing. See Section 18. |
| **Scale-In Direction** | `above` | Which side of the last order price can trigger an add: `above`, `below` or `both`. Raw price direction, the same for Long and Short. |
| **Scale-In Spread Above Last Order (%)** | `0` | Distance above the last order required to trigger an add. `0` disables this direction. |
| **Scale-In Spread Below Last Order (%)** | `0.5` | Distance below the last order required to trigger an add. Independent of the Re-Entry DCA Spread. |
| **Scale-In Max Adds (Long)** | `3` | Maximum adds per cycle while Long. `0` = unlimited. Resets when the cycle closes. |
| **Scale-In Max Adds (Short)** | `3` | Same, while Short. |
| **Scale-In: Allow While Underwater** | `false` | Also allow Scale-In adds on a favorable bounce while the position is still net underwater (e.g. after an adverse DCA). Max Adds still applies. |
| **Re-Entry Scale: Auto Spread** | `false` | Compute the Scale-In "above" spread automatically from ATR. |
| **Re-Entry Scale: Auto Spread Timeframe** | `long` | Timeframe for the automatic Scale-In spread: `period`, `long`, `daily`. |
| **Scale Only After Partial Close** | `true` | Blocks every Scale-In add until at least one partial close has happened. |
| **Re-Entry: Ignore OF Side** | `false` | Allow re-entry based on price level even if OF disagrees. |
| **Exit: Ignore OF Side** | `false` | Allow exits based on profit targets even if OF disagrees. |
| **Exit: Extreme Bull Block** | `0.9` | Block long exit if bullish imbalance is too strong (prevents selling into a rally). Range: 0.5–1.0. |
| **Exit: Extreme Bear Block** | `-0.9` | Block short exit if bearish imbalance is too strong (prevents covering into a dump). Range: -1.0 to -0.5. |
| **Iceberg Confirmation** | `false` | Require hidden large orders near best price for entry. |
| **PTH Tape Confirmation** | `true` | Use Public Trade History as second-layer confirmation. |
| **Institutional Absorption** | `true` | Detect institutional absorption patterns. |
| **Orderbook Depth** | `10` | Number of orderbook levels to scan for imbalance calculation. Range: 5–50. |
| **Imbalance Threshold (raw)** | `0.45` | Raw imbalance threshold before GA calibration kicks in. Range: 0.05–1. |
| **Bullish Imbalance Fallback** | `0.45` | Fallback buy threshold when GA is not yet calibrated. Range: 0.05–1. |
| **Bearish Imbalance Fallback** | `-0.45` | Fallback sell threshold when GA is not yet calibrated. Range: -1 to -0.05. |
| **Iceberg Detection (%)** | `0.005` | Minimum hidden volume ratio to flag iceberg. |
| **Iceberg Near Price (%)** | `0.2` | How close to best price an iceberg must be to count. Range: 0.01–1%. |
| **Iceberg Min Levels** | `10` | Minimum orderbook levels with iceberg activity. Range: 1–10. |
| **Dump/Pump Protection** | `false` | Temporarily lower profit floor during confirmed adverse OB pressure for faster partial exits. |
| **Dump Protect Min Profit (%)** | `0.4` | Lowered profit floor during dump/pump events. Range: 0–1%. |
| **Regime ATR Delta (%)** | `0.5` | ATR change threshold to trigger GA recalibration. Range: 0–5%. |
| **Re-Entry ATR Multiplier** | `1.0` | Multiplier applied to the ATR-based auto DCA spread. Higher = wider spacing between re-entries. Only active when Auto Spread is enabled. Range: 0.1–5. |
| **Exit: Ignore All OF Conditions** | `false` | Completely bypass all orderflow exit conditions. Exits fire on profit target and trailing only. Use with caution. |
| **Partial Close: TA Exit Signal** | `false` | Allow partial closes triggered by HA color flip (TA signal) in addition to orderflow conditions. |
| **Volatility Percentile Gate** | `0` | When ATR is above this percentile of recent history, entry thresholds are raised by the multiplier below. Reduces entries during extreme volatility (chop/whipsaw). Set to 0 to disable. Example: 80 means thresholds are raised when ATR is higher than 80% of recent candles. Range: 0–99. |
| **Vol Gate Lookback (candles)** | `100` | Number of candles to consider for the ATR percentile calculation. Larger window = smoother, slower adaptation. Range: 20–500. |
| **Vol Gate Threshold Multiplier** | `1.5` | When the vol gate is active, entry thresholds (buyTh/sellTh) are multiplied by this value, making entries harder to trigger. 1.5 = 50% harder thresholds. Stacks with Institution Hours scout multiplier. Range: 1–3. |
| **Vol Gate Timeframe** | `period` | Which ATR timeframe to use for the volatility percentile calculation. `period` = standard candle period (e.g. 5m), `long` = PERIOD_LONG candles, `daily` = 1D candles. |

### Smart S/R Bias

| Parameter | Default | Description |
| --- | --- | --- |
| **S/R Confluence** | `true` | Enable multi-timeframe Support/Resistance confluence detection. Daily levels are always included even without multi-TF overlap. |
| **S/R Proximity (%)** | `1` | How close price must be to an S/R level to consider entry valid. Major levels get a slightly wider proximity. Range: 0.1–5%. |
| **S/R Confluence Zone (%)** | `1` | Max gap between timeframe pivots to merge into one zone. Range: 0.1–5%. |
| **Allow 4h-Only S/R Levels** | `true` | When no daily or confluent level is near price, also accept standalone long-timeframe levels as valid entry zones. |
| **S/R Proximity Gate (Entries)** | `true` | ON: a fresh entry needs price inside or within S/R Proximity % of a qualifying level. OFF: fresh entries are allowed anywhere; Smart S/R Bias and the Direction Exit stay active, and DCA still needs a nearby level. |
| **Enable Smart S/R Bias** | `true` | Restricts new entries based on all nearby S/R zones. Near support → only LONG. Near resistance → only SHORT. Major levels carry more authority. Requires S/R Confluence enabled. |
| **Break Confirmation Candles** | `3` | Number of candles that must close on the other side of an S/R zone to confirm a breakout or breakdown. Counted on the level's own timeframe (4h candles for a 4h level, daily for a daily level). Options: 1–10. |
| **Max Re-Entries per S/R Level** | `2` | Maximum re-entries allowed at the same S/R level before waiting for the next distinct zone. Range: 0–10. |
| **S/R Direction Exit** | `false` | Early exit when the position contradicts the S/R bias and the imbalance has flipped. Only fires for small positions (up to Max Position × margin). Allows a small configurable loss to escape wrong-side entries quickly. |
| **Direction Exit Max Position (×)** | `2` | Maximum position size (as multiple of a single trade's margin) for S/R Direction Exit to activate. Larger positions are managed by normal exit logic. To keep it active after DCAs: 1 + allowed DCAs + 1. Range: 1–10. |
| **Direction Exit Max Loss (%)** | `2` | Maximum ROE loss tolerated when closing a wrong-side position. The position is small (capped by max multiplier), so absolute loss is bounded. Range: 0.5–10%. |
| **Direction Exit Loss Mode** | `price` | How Max Loss is measured: `price` (percentage of price change, leverage-independent) or `margin` (percentage of margin used, scales with leverage). |
| **Direction Exit Timeframe** | `all` | Which S/R levels the exit may react to: `all`, `long` (higher timeframe only) or `daily` (most conservative). |
| **Direction Exit Min Hold (candles)** | `10` | Minimum time in position, in main-period candles, before the Direction Exit may close. `0` = off. Range: 0–20. |
| **Direction Exit Imbalance Mode** | `threshold` | `threshold`: the imbalance must cross the calibrated exit threshold. `sign`: any imbalance against the position counts (previous behavior, very sensitive). |
| **Direction Exit Strict Timeframe** | `true` | With Timeframe `long` or `daily`, ignore levels merged with a short-term level. |
| **Direction Exit Confluence Confirmation** | `false` | Extra confirmation before closing: the Confluence Score must also confirm the trend turned against the position. Works with any Institutional Trend engine. |

### Institution Hours (Orderflow)

| Parameter | Default | Description |
| --- | --- | --- |
| **Enable Institution Hours** | `false` | Master switch for session gating. |
| **Dead Zone Mode** | `scout` | Off-hours behavior: `scout` (raised thresholds) or `block` (no entries). |
| **Weekend Mode** | `scout` | Weekend behavior: `scout`, `block`, `full` (normal trading) or `weekends-only` (weekdays always full power, scout applies only on weekends). |
| **Session Start (UTC hour)** | `7` | Hour when full-power trading begins. Options: 0–23. |
| **Session End (UTC hour)** | `21` | Hour when full-power trading ends. Options: 0–23. |
| **Scout: OF Threshold Multiplier** | `1.4` | Entry threshold multiplier in scout mode. Range: 1.0–2.5. |
| **Scout: PTH Delta Floor** | `0.62` | Minimum delta ratio required by PTH in scout mode. Range: 0.5–0.95. |
| **Scout: Require Absorption** | `true` | Require institutional absorption detection in scout mode. |
| **Scout: Require Volume** | `true` | Require above-average volume in scout mode. |
| **Scout: Volume Multiplier** | `1.3` | Volume must be at least this × average in dead zone. Range: 1.0–3.0. |

### Protections

*ATR Strength Classifier, ROC Momentum Filter and Chop Guard share one tab. They only filter fresh entries (no open position). See Section 9.*

| Parameter | Default | Description |
| --- | --- | --- |
| **ATR Strength Classifier** | `false` | Classifies the market into Dead / Weak / Average / Strong / Rekt. Quiet and extreme conditions raise the entry bar. Stacks with Scout mode and the Vol Gate. |
| **ATR SMA Period** | `50` | Number of candles used for the rolling ATR average. Minimum 10. |
| **ROC Momentum Filter** | `false` | Blocks fresh entries when the last N rate-of-change readings are all shrinking, meaning the move is losing steam. |
| **Auto-Override on Confluence Trend** | `false` | Skip the veto when the Confluence trend already backs the entry direction. Only has an effect with Institutional Trend Engine `confluence`. |
| **ROC Candle Span** | `1` | Candles between each ROC measurement. |
| **ROC Lookback Bars** | `3` | Consecutive shrinking readings needed to block. Range 2–6. |
| **ROC Min Magnitude %** | `0.2` | Minimum size of the strongest reading before the check activates. |
| **Chop Guard** | `false` | Hard-blocks fresh Orderflow entries while ADX is below the floor (no clear trend). Requires Orderflow Mode. |
| **ADX Floor** | `18` | Entries are blocked while ADX is below this value. ADX is read on the pair's own Candle Period. |

### Profit Taking Settings

| Parameter | Default | Description |
| --- | --- | --- |
| **Profit Target Mode** | `price` | How profit targets are calculated: `price` (percentage from break-even) or `roe` (return on equity / margin). |
| **Minimum Profit to Exit (%)** | `0.9` | Minimum profit % required before any full close is allowed. |
| **Trailing Exit Min Profit (%)** | `0.5` | Minimum move from your average entry that a trailing exit needs before it may fire. `0` keeps the default fee-based floor. Does not affect the full profit target. |
| **Confluence Flip Exit** | `false` | Orderflow Mode. Once the position is at or above Target ROE, closes it when the Confluence Score turns against it. Works with Trailing Only Full Close. See Section 15. |
| **Target ROE (%)** | `1.2` | Profit target before taking profit. Trailing activates here. |
| **Partial Close Min ROE (%)** | `0.7` | Minimum profit % required to allow a partial position close. |
| **Require HA Color Flip to Exit** | `false` | Require Heikin Ashi candle color change confirmation before full close. |
| **Enable Partial Close** | `true` | Allow reducing position size before full exit when in profit. |
| **Same Ratio for Closes** | `true` | Partial closes use the same size ratio as entries. |
| **Legacy Fast Partial Close** | `true` | Use the fast legacy partial close path (lot-by-lot immediate dispatch). |
| **Partial Close: Orderflow Gate** | `false` | Decouple partial sell method from entry method — use OF exit gate for partial closes even when entries are classic TA. |
| **Allow Partial Close Below Entry** | `false` | Close individual fills that are profitable even when price is below avg entry. Tracks True Cost Basis (TCB) automatically. See [Below-Entry Partial Close](#-below-entry-partial-close-soft-reduction). |
| **True Cost Basis Max Distance %** | `0` | Needs Allow Partial Close Below Entry. If the True Cost moves more than this % away from the exchange entry against the position, the position starts fresh from the exchange entry. Losses already taken stay as realized losses. `0` = off. Recommended for crypto: `25`. |
| **True Cost Basis (auto)** | `0` | Manual recovery override only. The strategy tracks the True Cost in the pair state and never writes it here. Leave at `0`; set it only after losing the pair state mid-cycle. Ignored if more than 15% away from the current entry, used for one cycle only. Never copy it to other pairs. |

### Limit Orders

| Parameter | Default | Description |
| --- | --- | --- |
| **Enable Limit Orders** | `false` | Place limit orders with smart orderbook placement instead of market orders. |
| **OL Max Price Drift (%)** | `0.1` | Maximum allowed price move before cancelling and re-placing limit order. Range: 0.05–2%. |
| **OL Orderbook Depth** | `10` | Number of top orderbook levels to consider for placement. |
| **OL Time To Live (seconds)** | `15` | Max seconds a limit order stays open before re-evaluation. |
| **OL Price Offset** | `0` | Price offset from best level. Range: 0–5. |
| **OL Close Slippage %** | `0` | Allowed slippage on close orders. Range: 0–0.5%. |


### Trailing Settings

| Parameter | Default | Description |
| --- | --- | --- |
| **Trailing (%)** | `0.5` | Dynamic trailing stop that captures best achievable profit. Range: 0–10%. |
| **Min Dynamic Trail (%)** | `0.3` | Minimum trailing distance. Range: 0–10%. |
| **Max Dynamic Trail (%)** | `2` | Maximum trailing distance. Range: 0.2–15%. |
| **Minimal Trailing** | `0.2` | Tighter trailing % for high-volatility situations. Range: 0.05–1%. |
| **Enable Elastic Trailing** | `true` | Recalculate trailing stop based on volatility, volume and other metrics. |
| **Detailed Trailing Logs** | `false` | Enable verbose trailing diagnostics in console. |

### Fear & Greed

*Alternative.me (free), CoinMarketCap (API key required) and the Mimix scaling profile share one tab, ordered by source. Cache and CMC debug settings are no longer in the editor and keep their default values; existing configs are kept.*

| Parameter | Default | Description |
| --- | --- | --- |
| **Enable Fear & Greed (Alternative.me)** | `false` | Use the Alternative.me FGI as a global shield that blocks entries in extreme sentiment. |
| **FGI Minimum Entry** | `40` | Below this value, new entries are blocked. |
| **FGI Tight Exit** | `80` | Above this value, tight trailing/exit mode is enabled. |
| **FGI Strict Mode** | `false` | Apply FGI gating to DCA re-entries as well as new entries. |
| **Enable CMC Fear & Greed** | `false` | Activates the CoinMarketCap FGI module (requires API key). |
| **CoinMarketCap API Key** | *(empty)* | Your CMC API key. |
| **CMC Minimum Entry** | `40` | Below this value, new entries are blocked. |
| **CMC Strict Mode** | `false` | Apply CMC gating to DCA re-entries. |
| **Use CMC Scale Trading Limit** | `false` | Dynamically scale Trade Size Per Entry using CMC FGI. |
| **Use FGI Mimix Profile** | `false` | Dynamically scales Trade Size Per Entry by sentiment: bigger entries in fear, smaller in greed. |
| **Multiplier: Extreme Fear (0-24)** | `1.25` | Capital multiplier during Extreme Fear. Range: 0.1–5. |
| **Multiplier: Fear (25-44)** | `1.1` | Capital multiplier during Fear. Range: 0.1–5. |
| **Multiplier: Neutral (45-54)** | `1.0` | Capital multiplier during Neutral sentiment. Range: 0.1–5. |
| **Multiplier: Greed (55-74)** | `0.8` | Capital multiplier during Greed. Range: 0.1–5. |
| **Multiplier: Extreme Greed (75-100)** | `0.6` | Capital multiplier during Extreme Greed. Range: 0.1–5. |

> **Mimix with CoinMarketCap:** the band ranges above are the Alternative.me bands. When the source is CoinMarketCap, Mimix uses CMC's own bands (0-20 / 20-40 / 40-60 / 60-80 / 80-100), so a CMC reading of 58 is scaled as Neutral, not as Greed.

### Funding

| Parameter | Default | Description |
| --- | --- | --- |
| **Enable Funding Rate Guard** | `false` | Blocks all new entries and DCA when the annualized funding rate exceeds the configured maximum. Active on Binance Futures, Kraken Futures, Hyperliquid, dYdX v4 and AsterDex. All presets switch it on. Exits, partial closes, and trailing stops are never blocked. |
| **Max Annualized Funding Rate (%)** | `300` | Maximum annualized funding rate allowed before entries are blocked. Example: 300 blocks entries when the annualized rate exceeds 300% per year. Standard rates during calm markets are 10–50% annualized. During bull frenzies rates can spike to 200–500%+. Recommended range: 200–500. This value is preserved across preset changes. |
| **Side-Aware Mode** | `false` | When enabled, the guard only blocks entries when YOUR side is paying funding. If you are on the receiving side (e.g. Short during high positive funding), the guard never fires. When disabled, the guard blocks any entry when annualized funding exceeds the threshold regardless of direction. |
| **New Entries Only** | `false` | When enabled, the funding guard only blocks brand-new position entries (no open position). DCA and re-entries into an existing position are allowed even if funding exceeds the threshold. Useful if you want funding protection for fresh entries but still want to average into an existing trade. |

### Open Interest Guard

| Parameter | Default | Description |
| --- | --- | --- |
| **Enable Absolute OI Guard** | `false` | Blocks new entries and DCA when the coin's total Open Interest notional exceeds the ceiling below. Hyperliquid, dYdX v4 and AsterDex. |
| **Max OI Notional (USD)** | `0` | Ceiling for the absolute check. `0` disables it even if the toggle is on. |
| **Enable OI Deviation Guard** | `false` | Blocks when Open Interest moved more than the configured percentage inside the window below. |
| **Max OI Deviation (%)** | `25` | Maximum absolute OI change allowed inside the window. |
| **OI Deviation Window (minutes)** | `15` | Lookback for the deviation measurement. Also drives the sidebar deviation tile. |
| **New Entries Only** | `false` | Both OI guards only block brand-new positions. DCA into an existing position is allowed. |

### TA Indicators

| Parameter | Default | Description |
| --- | --- | --- |
| **RSI Length** | `14` | RSI indicator period. |
| **RSI Entry Level (oversold)** | `30` | RSI level considered oversold for entries. |
| **RSI Exit Level (overbought)** | `70` | RSI level considered overbought for exits. |
| **Ultra RSI Entry Level (oversold)** | `33` | Relaxed oversold level for Ultra Aggressive mode. Range: 20–50. |
| **Ultra RSI Exit Level (overbought)** | `71` | Relaxed overbought level for Ultra Aggressive mode. Range: 60–90. |
| **Low Volume Threshold** | `0.2` | Volume ratio below which the market is considered quiet. Range: 0–2. |
| **High Volume Threshold** | `2` | Volume ratio above which volume is considered unusually high. Range: 0–3. |
| **Volume Lookback Period** | `50` | Number of candles to compute average volume. |
| **Wick Ratio Index Threshold** | `0.2` | Minimum wick-to-body ratio for wick-based entries. Range: 0.1–1. |
| **Bollinger Bands STD** | `1.25` | Standard deviation multiplier for Bollinger Bands. |
| **SMA Period** | `50` | Simple Moving Average period. |
| **DCA Spread (%)** | `0.5` | Spread for TA-mode DCA entries. Range: 0.1–3%. |

### TA Entry Modes

| Parameter | Default | Description |
| --- | --- | --- |
| **Aggressive Mode** | `false` | Enable aggressive entry logic (relaxed conditions). |
| **Ultra Aggressive Mode** | `false` | Enable ultra aggressive entry logic (most relaxed). |
| **Enable Breakout Entry** | `false` | Detect and trade price breakouts. |
| **Breakout Without Trend Gate** | `false` | Allow breakout entries even without a confirmed trend. |
| **Stack Breakouts After Partial** | `false` | Allow additional breakout entries after a partial close. |
| **Enable Pullback Entry (Trend)** | `false` | Entry on trend pullbacks with confirmed trend. |
| **Enable Pullback Entry (No Trend)** | `false` | Entry on pullbacks without requiring a confirmed trend. |
| **Use Heikin Ashi Entry** | `true` | Use Heikin Ashi candle signals for TA entries. |
| **Use Heikin Ashi 2-Candle Entry** | `false` | Require two consecutive HA candles for confirmation. |
| **Exit Drop Fallback (%)** | `0.5` | Fallback exit trigger if price drops this % from peak. Range: 0.1–5%. |

### Breakout & Pullback Configuration

| Parameter | Default | Description |
| --- | --- | --- |
| **Breakout Lookback Bars** | `75` | Number of bars to scan for the highest high / lowest low. Range: 10–200. |
| **Breakout Buffer (%)** | `0.5` | Price must exceed the breakout level by this %. Range: 0–3%. |
| **Breakout RSI Level** | `80` | RSI must be above this for breakout confirmation. Range: 60–95. |
| **Breakout Cooldown (candles)** | `15` | Minimum candles between breakout entries. Range: 1–50. |
| **Breakout Timeframe** | `normal` | `normal` (main period) or `long` (HTF breakouts). |
| **Bollinger Band Breakout** | `false` | Use BB upper/lower band as breakout trigger. |
| **BB Breakout: Close Confirm** | `false` | Require candle close outside BB, not just wick. |
| **Pullback Cooldown (candles)** | `10` | Minimum candles between pullback entries. Range: 1–30. |
| **RSI Pullback Confirmation Level** | `31` | RSI must cross up through this level for pullback confirmation. Range: 20–50. |
| **Pullback Up Price (%)** | `0` | Required price rebound % to confirm pullback. Range: 0–3%. |

### DCA & Re-Entry Settings (Classic TA)

| Parameter | Default | Description |
| --- | --- | --- |
| **DCA Drop (%)** | `1` | Required price drop % before DCA fires. Range: 0.1–10%. |
| **DCA Zone Threshold (%)** | `0.5` | Dead-zone around DCA level to avoid micro-entries. Range: 0.1–5%. |
| **DCA Aggressive Range (%)** | `3` | DCA spread range for aggressive mode. Range: 1–15%. |
| **Max DCA Trades** | `2` | Maximum DCA trades allowed. **Classic (TA) mode only.** In OrderFlow mode re-entries are limited by **Max Re-Entries per S/R Level** and by **Total Capital**. Range: 0–10. |
| **RSI DCA Max Level** | `60` | RSI must be below this for DCA to fire. Range: 30–80. |
| **Force DCA Always On** | `false` | Bypass DCA cooldowns and conditions. |
| **DCA Freeze Threshold (%)** | `0` | Freeze DCA entries if price drops below this % from entry. Range: 0–3%. |

### Experimental & Logging

| Parameter | Default | Description |
| --- | --- | --- |
| **Enable Console Logging** | `true` | Show detailed strategy logs in the Gunbot console. |
| **Dump Log to File** | `false` | Write full logs to disk (performance impact). |
| **Direction Exit Re-Entry Lock (experimental)** | `false` | After an S/R Direction Exit, the same side is not reopened until price closes back beyond the broken level (or 24h pass). Requires S/R Direction Exit. |
| **DCA Trading Limit Multiplier** | `off` | `off`, `manual` or `atr`. Makes each DCA buy bigger the deeper the ladder goes. Never applies to the first entry or to Scale-In. See Section 18. |
| **DCA TL Multiplier: Manual Factor (Long)** | `1.08` | Manual mode, Long. Each DCA is this factor bigger than the previous one. `1` = disabled. |
| **DCA TL Multiplier: Manual Factor (Short)** | `1` | Manual mode, Short. Neutral by default. |
| **DCA TL Multiplier: ATR Timeframe** | `long` | ATR mode. Timeframe used to measure the distance from entry: `period`, `long` or `daily`. |
| **DCA TL Multiplier: ATR Sensitivity (Long)** | `0.25` | ATR mode, Long. How fast the DCA grows with the distance below the average entry. `0` = disabled. |
| **DCA TL Multiplier: ATR Sensitivity (Short)** | `0` | ATR mode, Short. Disabled by default. |
| **DCA TL Multiplier: Max Multiplier** | `3` | Hard cap for any single DCA, in multiples of the Trade Size, in both modes. |
| **Confluence Entry Gate** | `false` | Fresh entries only open when the Confluence Score backs their side (at least Min Score and above the other side). Rebuys and DCA are not affected. See Section 15. |
| **Shadow Entry (OrderFlow, experimental)** | `false` | A fresh entry waits until an imaginary trade on the other side would have closed at Minimum Profit, so shorts open nearer the top and longs nearer the bottom. Fewer entries. Rebuys and DCA are not affected. See Section 9. |
| **Confluence Scale-In Gate** | `false` | Only with Scale-In Allow While Underwater. While the Confluence trend is strongly against the position, Scale-In only adds in profit. Uses Confluence Min Score. DCA and rebuys are not affected. See Section 18. |
| **Liquidation Map (Hyperliquid, experimental)** | `false` | Shows the nearest liquidation clusters above and below price in the sidebar and on the chart. Observe only. See Section 14. |
| **Win Streak Trading Limit (%)** | `0` | Each cycle closed in profit raises the next entry by this % of the Trade Size, up to 2× the Trade Size. Back to base on the first DCA, a losing close or a change of Trade Size. Replaces Compound for the entry when on. `0` = off. See Section 16. |
| **Strategy Nickname** | `Wick Magic Futures` | Display name shown in tournament and leaderboard stats. |

---

## 🔹 21. The OrderFlow Sidebar (Futures Edition)

When you enable Orderflow Mode, the Gunbot sidebar replaces classic metrics with live derivatives diagnostics. Since v1.5.4 the tiles are grouped into **sections**, so you can find what you need at a glance. Tiles for features that are switched off are hidden, and position tiles only appear while a position is open.

### 📊 Performance & Status

| Tile | Description |
| --- | --- |
| **🌊 OrderFlow Fut 1.5.28** | Strategy version and active branch: `LONG` / `SHORT` |
| **⚠️ Pair reversed** | Kraken Futures only, in red: the pair is written the wrong way round and the bot cannot see the position. Shows the right name, e.g. `use USD-SOL`. |
| **ROC (annualized)** | Annualized return on capital since the pair started trading |
| **🕯️ Heikin Color** | Current Heikin Ashi candle color: `green` / `red` |
| **🕒 Days Trading** | How many days this pair has been running |
| **⚙️ Mode** | `💰 CLOSE` (in position) / `💼 OPEN` (flat) |

### 🎯 Position

| Tile | Description |
| --- | --- |
| **⚠️ Margin Usage** | Global Account Margin Usage direct from the exchange API |
| **💰 Position margin** | Actual margin committed to the current position (notional divided by leverage). Your real collateral exposure. |
| **💵 Margin available** | Available margin for new positions |
| **📦 Position size** | Current open position size in quote currency |
| **🧾 True Cost** | True Cost Basis and its drift vs the exchange entry, e.g. `2,250.00 (+3.42%)`. Only with Allow Partial Close Below Entry and a tracked True Cost. |
| **💵 True uPnL** | Unrealized PnL and ROE measured against the True Cost (includes losses booked by below-entry partials). |

### 🛟 Risk & Protection

| Tile | Description |
| --- | --- |
| **🪢 Rekt Liq. Price** | Liquidation price from the exchange and the current distance to it |
| **🛡️ Liq. Limit** | Current distance vs your configured buffer, and the price at which the bot will close. Example: `35.4% / 20% → 3,730.10`. Red when inside the danger zone. |
| **🔪 Kill Position** | `OFF`, or current uPnL vs kill threshold, with take-profit and trail info. `[ATR]` tag in ATR mode, `[Risk]` when the stop comes from Risk Per Trade %. A `⚠️` marker means the trail activation was automatically raised to the trail distance. |
| **🧮 Risk Budget** | Only with Risk Budget on. The account's realized result of the day (`D`) and week (`W`) vs their limits, and the risk of all open positions (`open`). `👁` = monitor mode, `⛔` = new entries blocked on this pair. |
| **🎯 Risk / Trade** | Only with Risk Per Trade % above 0. Max loss per position, the auto entry size and `×0.75`-style reduction when the Risk Budget trims the entry. Orange if Kill Position is off. |
| **🚨 Circuit Breaker** | `OFF` / `$-5.20 / -$14.0` (within limits) / `$-15.00 / -$14.0 ⛔` (entries blocked) / `Account-wide` (Risk Budget on enforce). Resets at UTC midnight. |
| **🛟 Native SL/TP** | State of the Exchange Safety Net on Hyperliquid: `OFF`, `no position`, `KILL_POSITION_OFF`, or the resting trigger levels with distance to price, e.g. `SL 2260.0000 (9.60%) / TP off`. `SL off` means Kill Position is off and only the take profit rests. |

### 🚪 Exit & Trailing

*These tiles appear only while a position is open.*

| Tile | Description |
| --- | --- |
| **📐 Profit Mode** | `Price %` or `ROE (÷10x)`: how GAIN, Minimum Profit and the other profit thresholds are interpreted |
| **🎯 Target Exit** | Price target for full exit based on your profit target. Measured from the True Cost when it is active. |
| **🎗️ Dyn Trailing** | Current dynamic trailing % |
| **🔻 Trailing Stop** | Current absolute trailing stop price |
| **🌊 Partial SELL** | `ACTIVE` / `READY` / `⏳ waiting HA red` (LONG) / `⏳ waiting HA green` (SHORT): partial close state. The waiting state means the target is reached and the partial waits for the Heikin Ashi candle to turn. |
| **🌊 Next Partial Close OF** | Price of the next OrderFlow partial close, with distance. Shows `🎯 Full Close active` when price is already in the full-close zone. Needs a position with at least 2 entries. |
| **Order Type** | `🧱 Limit` (Limit Orders mode) / `💸 Market` |

### 🌊 Signal & Entries

| Tile | Description |
| --- | --- |
| **🌊 Signal** | Current OB direction: `BULLISH` / `BEARISH` / `NEUTRAL`, with what entries and exits currently need |
| **📡 Signal Pair** | Source pair and exchange when cross-exchange mode is active. Example: `USDT-ETH @ binanceFutures`. Hidden when disabled. |
| **🚦 Entry Gate** | `✅ CLEAR` / `⛔ BLOCKED BY <gate>` / `⚪ N/A (position open)`. Shows the first gate that rejected a fresh entry. See Section 9. |
| **⚖️ Imbalance** | Normalized imbalance score `[-1..+1]` |
| **🟢 Buy threshold** | GA-calibrated entry threshold (green = signal active) |
| **🔴 Sell threshold** | GA-calibrated exit threshold |
| **🧬 GA samples** | Samples collected vs minimum required. ✓ = calibrated. The tooltip shows the next recalibration. |
| **🧊 Iceberg bid / ask** | Detected iceberg orders near best spread |
| **🪤 Trap guard** | `CLEAR` / `🐂 Bull trap` / `🐻 Bear trap` |
| **🔬 PTH trades** | Public Trade History sample count and age. A 📡 marks a Signal Pair source. |
| **🔄 Rebuy enabled** | Whether DCA re-entries are active |
| **🔒 Above guard** | Scale-In guard state: `OFF` / `PARTIAL OK ✓` (only after a real partial close) / `WAITING PARTIAL` |
| **📉 Next DCA (drop)** / **📈 Next DCA (rise)** | Target price for the next DCA (drop for Long, rise for Short). `🎯 IN ZONE` when active, `⛔ S/R 2/2` when the S/R zone limit is reached. |
| **📈 Scale up** / **📉 Scale down** | Target price for the next Scale-In add. `⏳ IN ZONE` when the add can fire, `⏳ waiting profit` when price is at the trigger but the position is not yet in the profit window, `🔒 LOCKED (trail armed)` once the trail has armed. |
| **🏗️ S/R gate** | `ON (±x%)` with proximity, `PROXIMITY OFF` when the S/R Proximity Gate is switched off, or `OFF` |
| **🧭 Confluence gate** | Only with Confluence Entry Gate on: `OK (bull/bear)` / `BLOCK (bull/bear)` / `warming` |
| **👻 Shadow entry** | Only with Shadow Entry on: `waiting virtual` / `WAIT vLONG 0.12% / 0.30%` / `OK …` / `n/a` while a position is open |
| **🏗️ S/R zone** | DCA count vs max at the active S/R level (e.g. `1/2`) |
| **🔄 S/R DirExit** | `OFF` / `ON · all` (no position) / `ARMED · 1D` (position open, watching, with the timeframe it reacts to) |
| **🐋 Absorption** | Institutional absorption detection: `ON` / `OFF` |
| **🏦 Inst. Hours** | `FULL POWER` / `SCOUT` / `BLOCKED` with current UTC hour |
| **🔍 Scout Thresholds** | The scout-mode requirements currently applied (only in scout mode) |
| **🚫 Buy Gate** | `BLOCKED` in Institution Hours block mode |
| **📊 ATR Strength** | `🟢 AVERAGE ×1.00`: current market intensity level and the multiplier applied |
| **🌀 Chop Guard** | `✅ OK · ADX 27.4 / 18` / `⛔ BLOCKING · ADX 14.2 / 18` / `⏳ NO DATA` / `⚪ OFF (Orderflow only)` |
| **📉 ROC Filter** | `✅ Active \| p1 b3 ≥0.2%` |
| **⚡ Vol Gate** | `warming (15/20)` / `P45 / 80` (normal) / `P88 / 80 ⚠️×1.5` (active). Shows the ATR timeframe when not `period`. |
| **🕒 Buy Cooloff** | `ACTIVE` / `CLEAR`: entry cooldown state |

### 🏛️ Trend & Filters

| Tile | Description |
| --- | --- |
| **🏛️ Inst. Trend** | Current Institutional Trend bias: `LONG` / `SHORT` / `CONFLICT` (emadual) / `NEUTRAL` (confluence) / `WARMING`, with the indicator values behind it |
| **🏛️ Bull Score / Bear Score / Grade / HTF Bias** | Confluence engine only: the two scores, the grade and the higher-timeframe bias |
| **Trend Shield** | State of the Trend Shield entry gate, when enabled |
| **CMC FGI Index** | Live CMC Fear & Greed Index with sentiment band |
| **FGI Buy Gate / FGI DCA Gate** | `ALLOW` / `BLOCK`: whether FGI permits new entries / DCA |

### 💰 Capital

| Tile | Description |
| --- | --- |
| **🏦 Total Capital** | Configured capital limit for this pair |
| **💼 Used Capital** | Actual margin committed to open positions (not notional). Accurate across all leverage modes. |
| **📊 Capital Used (%)** | Percentage of total capital in use |
| **🤖 Smart Capital** | `ENABLED` / `DISABLED` from your config, or `FIRED` once the hard reduction has triggered |
| **📈 Realized P&L** | Cumulative realized profit for this pair |
| **📉 Unrealized P&L** | Live floating PnL from the exchange |
| **📊 PnL (ROE %)** | Return on Equity from the exchange adapter (funding-adjusted) |
| **💰 Trading Limit / ⚡ MIMIX Active** | Effective trade size, including the MIMIX sentiment multiplier when active |
| **📈 DCA TL Mult** | Only with DCA Trading Limit Multiplier on: current multiplier and size of the next DCA, e.g. `×1.47 → 36.75 USD (manual, DCA step 5)` |
| **🔥 Win Streak** | Only with Win Streak Trading Limit on: winning cycles in a row and the next entry size, e.g. `3 → TL 25.00 USD` |
| **💰 Compound** | Compound offset: `+0.41 → 20.41 USD` |

### 💸 Funding & Market

| Tile | Description |
| --- | --- |
| **📌 Mark Price** | Live mark price from the exchange (**Oracle Price** on dYdX v4) |
| **💸 Funding Rate** | Live funding rate per settlement period. 🟢 Green = positive (longs pay shorts). 🔴 Red = negative (shorts pay longs). On AsterDex the tile also shows the symbol's settlement interval. |
| **📊 Cum. Funding** | Cumulative funding since the position opened (Hyperliquid, dYdX v4, AsterDex and Binance Futures). Red = paid, green = received. Funding paid is recovered by the close in profit (v1.5.28). |
| **🔮 Next Funding Est.** | Predicted next period funding rate (Kraken Futures only) |
| **⏰ Next Funding** | Countdown to the next funding settlement |
| **🛡️ Funding Guard** | `✅ OK (44.0% RECV)` / `🚫 BLOCKED (342.0% PAY)`: current annualized rate and whether your side pays (`PAY`) or receives (`RECV`). Only shown when the guard is enabled. |
| **📈 Open Interest** | Coin-wide Open Interest in USD (Hyperliquid, dYdX v4, AsterDex) |
| **📉 OI Deviation** | OI change over the configured window, e.g. `+3.2%` |
| **🛡️ OI Guard** | `✅ OK` / `🚫 BLOCKED`. Only shown when either OI guard is enabled. |
| **🧲 Liq Map** | `scanning…` while the Liquidation Map warms up or reloads after a restart (Hyperliquid, experimental). |
| **🧲 Shorts ↑1..3** | Nearest short liquidation clusters above price: price · size in USD (distance). Orange with ⚠️ when close to price. |
| **🧲 Longs ↓1..3** | Nearest long liquidation clusters below price, same format. The tooltip shows the band and the biggest cluster on each side. |

### 📦 Volume

| Tile | Description |
| --- | --- |
| **📉 Current Volume** | Current candle volume |
| **📊 Avg Volume** | Average candle volume (used for volume gating) |
| **📦 Total Volume** | Total traded volume for this pair |

### 📈 Chart Lines

While a position is open, the chart shows the levels that matter, with their labels pinned to the price scale so they stay readable:

| Line | Meaning |
| --- | --- |
| **📍 Entry** | Your average entry from the exchange |
| **🎯 Target Exit** | The full-close target (green). Always visible while in position, hidden while a native Take Profit is resting on the exchange. Measured from the True Cost when it is active. |
| **🧾 TCB** | The True Cost Basis, when below-entry partials are on |
| **🔪 Kill Stop** | Where the Kill Position hard stop fires, with `[ATR]` in ATR mode |
| **🔪 Trail** | The Kill Position trailing level, once armed, with the peak uPnL |
| **Next Partial / Next DCA / Next Re-Buy / Scale** | The next partial close, DCA or Scale-In trigger. A partial that is held back by the last-slice or minimum-position rules is marked as blocked. Below-entry partials are orange. |
| **S/R levels** | Support and resistance lines, with their labels on the left edge |
| **🧲 Liq Shorts ↑ / Liq Longs ↓** | The 2 nearest liquidation clusters on each side with their size in USD (Liquidation Map, Hyperliquid). Green above, red below. Solid with ⚠️ when close to price, dashed otherwise. |

Buy and sell bubbles show the real fill price and quantity returned by the exchange. On Binance Futures, an order the exchange rejects draws no bubble.

---

## 🔹 22. Real Trade Examples (Long & Short)

Both of these examples reflect an aggressive 5m scalping configuration on Hyperliquid/dYdX (ETH-USD), utilizing **3x Leverage**, **~$20 notional base size**, and **Auto Spread DCA** (dynamically adapting to ATR volatility). *The screenshots were taken on an earlier build, so some tile names may differ slightly from the current sidebar described in Section 21.*

### 📈 Example 1: The Long Position (Precision OrderFlow Exit)

The bot successfully accumulated a position, rode the reversal, and is now securing profits at the exact local top.

* **Position:** LONG 0.0760 ETH.
* **Status:** In Profit (`PnL: +1.66%`).
* **The Engine at Work:** The price rallied to 2210.0, surpassing the 1.20% profit target. The Elastic Trailing engine was actively following the price up, securing a safety net at 2207.82. However, the live order book detected a bearish shift in market pressure at the top.
* **Action:** Instead of waiting for the price to drop back down and hit the trailing stop, the OrderFlow exit gate fired. The bot instantly executed a full market close exactly at 2210.0, front-running the reversal and locking in the maximum gain before the market could pull back.

![long_trade_hyperliquid-USD-ETH](https://github.com/user-attachments/assets/f81b4013-a495-4bac-ba69-336ee46872cd)

### 📉 Example 2: The Short Position (Actively Averaging Up)

The bot is managing an open SHORT position, automatically scaling its base size with compounded profits (`+0.41 → 20.41`).

* **Position:** SHORT 0.0091 ETH on a $1000 base capital.
* **Status:** Currently in a minor drawdown (`Unrealized P&L: -0.14 USD` | `ROE: -0.43%`). Funding fees are calculated natively into this ROE.
* **The Engine at Work:** The price has moved slightly against the entry, but the OrderFlow is strongly `🔴 BEARISH` (`-0.6558` imbalance vs `-0.3541` threshold). The trap guard is CLEAR, and the GA is fully calibrated (`2000 samples`).
* **Action:** The bot is patiently waiting. If the price continues to rise against the position, it is ready to hit the next structural DCA target (`~3221.79`). Because the live order book confirms heavy selling pressure is still present, the bot will confidently average up (add to the short) the moment price touches the resistance zone (`S/R zone 1/2`). Meanwhile, the Margin Usage is at a very safe `0.99%`, keeping the account completely protected from liquidation risk.

<img width="1280" height="620" alt="short-trade-hyperliquid-USD-ETH_lowres" src="https://github.com/user-attachments/assets/feffcde5-26fd-4fc5-ac25-cb4851bc0b14" />

---

## 🔹 23. OrderFlow vs Classic Branch

| Feature | Classic (TA) | OrderFlow Futures |
| --- | --- | --- |
| **Entry signal** | Heikin Ashi, RSI, WRI, breakouts | Live OB imbalance + Native Futures Mechanics |
| **DCA** | Configurable drop % ladder | Rebuy via OF signal near S/R |
| **Self-adapting** | No (fixed thresholds) | Yes (GA recalibrates every 4h) |
| **Rebuy spacing** | Fixed % drop between levels | ATR-derived per timeframe (period, long, daily) |
| **S/R zone limits** | None | Max re-buys per support/resistance level |
| **Smart S/R Bias** | None | Direction gate: support → LONG, resistance → SHORT |
| **Partial sell** | HA-candle or grouped legacy | OF exit gate (bearish signal) + Elastic Trailing |
| **Dump/Pump protection** | None | Lowers profit floor during confirmed adverse pressure |
| **Trap protection** | None | Bull/bear trap detection |
| **Session gating** | None | Institution Hours (scout or block) |
| **Auto-compounding** | Compound Profits (proportional to return on capital) | Compound Profits (proportional to return on capital) |
| **Cross-exchange signals** | None | Signal Pair + Signal Exchange |
| **Emergency exit** | Kill Position (USD hard stop + trailing from peak uPnL + flat TP) | Kill Position (USD hard stop + trailing from peak uPnL + flat TP) |
| **Liquidation safety** | Liquidation Guard (percentage-based distance buffer) | Liquidation Guard (percentage-based distance buffer) |
| **AUTO direction logic** | Institutional Trend Mode (sma200 / supertrend / smacross / emadual / confluence) | Institutional Trend Mode (sma200 / supertrend / smacross / emadual / confluence) |
| **Funding awareness** | Live rate, countdown, cumulative carry cost, annualized Guard | Live rate, countdown, cumulative carry cost, annualized Guard |
| **Market regime filters** | None | Vol Gate, ATR Strength, ROC Momentum, Chop Guard |
| **Open Interest awareness** | None | Absolute and deviation OI Guard |
| **Exchange-side protection** | None | Native stop and take-profit triggers on Hyperliquid (Exchange Safety Net) |
| **Adding to winners** | None | Scale-In with per-side caps and a profit window |
| **Growing DCA size** | DCA Trading Limit Multiplier (experimental) | DCA Trading Limit Multiplier (experimental) |
| **Growing entry size** | Win Streak Trading Limit (experimental) | Win Streak Trading Limit (experimental) |
| **Stop-aware DCA** | None | Kill Position DCA Guard |
| **Trend-backed entries** | None | Confluence Entry Gate (experimental) |
| **True Cost tracking** | None | True Cost Basis drives target, trailing and re-entries after below-entry partials |

---

## 🔹 24. Tips & Best Practices for Futures

* **Leverage is a multiplier of risk, not just profit.** The GA thresholds do not care about your leverage. If you run 20x, keep your Minimum Profit to Exit and DCA spreads wider. If you run 3x, you can scalp tighter.
* **Max Re-Entries per S/R Level** — Set to 2 or 3. In Futures, stacking 8 entries at the exact same support level because of chop is how accounts blow up. Let the bot wait for the *next* structural level if the first one fails.
* **Smart S/R Bias + S/R Confluence is the ultimate entry filter.** Confluence gates *where* to enter, Bias gates *which direction*. Together they ensure you're always trading the right side of the right zone — not guessing.
* **Auto-ATR DCA is your friend.** In derivatives, fixed percentages (like 1%) mean nothing when BTC moves 5% in an hour. Use Re-Entry DCA: Auto Spread mapped to the `long` (4h) timeframe to ensure your DCA net is cast at realistic volatility extremes.
* **Start with `orderflow_scalp`** on major pairs (BTC, ETH, SOL). These have the thickest order books, giving the GA the best training data.
* **Signal Pair is optional.** Hyperliquid has its own tape. Use a Signal Pair only for thin pairs (few trades in the `🔬 PTH trades` tile), pointing to the same coin on a more liquid market, e.g. Binance Futures. The signal pair just needs to be cycling with Wick Magic Futures — a second Gunbot instance or a second active pair on the same instance both work.
* **Kill Position is a safety net, not a strategy.** Set Kill Position Loss (USD) at a level you'd genuinely accept as a max loss, not as a micro stop-loss. It closes at market. Reserve it for black swan protection, not normal DCA management.
* **Institutional Trend Mode + AUTO works best on slow timeframes.** On `long` (4h) TF with `smacross`, direction flips once or twice a day at most. Combine with `orderflow_institutional` preset for a clean swing setup that only trades with the macro structure. If you want faster reactivity, try `orderflow_institutional_fast` — same session-aware logic but with 1-hour trend context.
* **`emadual` is the recommended mode if you want capital protection in bear markets.** Set `Institutional Trend Timeframe: long` and `PERIOD_LONG: 240` (4h candles). The bot will only trade Long when both the daily EMA33 and the 4h EMA200 are below price — meaning both the macro and medium-term structure agree. In a bear market where SMA200 is still lagging bullish, the EMA33 daily reacts earlier and switches the bot to SHORT before the drawdown deepens. If you see `CONFLICT` in the sidebar, the two filters disagree — the bot will use SuperTrend as a tiebreaker and keep trading, but treat it as a signal to review your pair's macro context manually.
* **Watch the Funding Rate tile before entering.** If you're about to open a Long and the funding rate is +0.15%/h (annualized ~1,314%), you're entering a trade where every single hour costs you 0.15% of notional. That's fine for a scalp that lasts 20 minutes. It's catastrophic for a swing trade held overnight.
* **Treat negative funding as a perk, not a buy signal.** High negative funding (shorts paying longs) means the perp trades at a discount to spot because of aggressive selling. If a bullish OF signal fires on such a day, you get a bonus: the book shows buying pressure and you are paid to be Long. But funding only says the perp is at a discount, not how many traders are short, and a discount can persist in a genuine downtrend.
* **Enable Funding Rate Guard on Long-biased strategies.** Set `Max Annualized Funding Rate` to 300–400%. During a bull frenzy, when aggressive long demand pushes the perp far above spot, the Guard silently sits out — then resumes as soon as the premium normalizes. On Short-biased strategies (or `auto` mode where the bot picks direction independently), consider disabling it or setting it very high.
* **Kraken Futures traders: watch the `🔮 Next Funding Est.` tile.** Kraken predicts the next period's rate in real time from live order book data. If the estimate is spiking before settlement, you can decide to delay your next entry until after the settlement clears — especially useful if you're about to add a DCA lot.
* **Supported Exchanges:** Hyperliquid, dYdX v4, Binance Futures, Kraken Futures and AsterDex are supported with live PTH, order book depth, and native Funding Rate telemetry. Funding data arrives in real time via dedicated WebSocket connections (Binance via 30s REST poll, AsterDex Open Interest via a 60s poll). You get the ultimate, uncompromised OrderFlow experience with real tape confirmation on all these venues. BYDFi is also selectable in the editor, with position, margin and liquidation telemetry.
* **Unified Accounts & Multi-Collateral:** On Hyperliquid, if you hold USDC in Spot and use a Unified Account, it automatically serves as collateral for your perps positions — no transfers needed. On Kraken Futures, BTC/ETH/EUR and other assets count as margin. Use the `orderflow_krakenfutures_full` preset for dynamic collateral reading, or `orderflow_krakenfutures_btc` if you configure in BTC. On Binance Futures, use `orderflow_binancefutures_btc` to set Total Capital and Trade Size directly in BTC — the strategy auto-converts to USD notional behind the scenes.

* **On Hyperliquid, turn on the Exchange Safety Net.** It costs nothing, and it is the only protection that still works when your server does not. Pair it with Kill Position, because the native stop is derived from it.
* **If the bot is not entering, look at the 🚦 Entry Gate tile first.** It names the exact gate that said no, so you do not have to guess between S/R, session hours, tape, momentum or chop.
* **Start gentle with the regime filters.** ATR Strength is a good first step because it needs no tuning. Add the Chop Guard for pairs that whipsaw around their stops in sideways markets. Add the ROC Momentum Filter if you keep getting entered at the very end of a move.
* **Using Confluence as your trend engine? Enable the ROC filter's Auto-Override.** The trend read then wins over single-candle momentum noise during confirmed trending moves.
* **Watch Open Interest before you set the guard.** Leave the OI Guard off for a few days and observe the tiles. Set the ceiling above the level you normally see, so the guard only acts when the market is genuinely stretched.
* **Scale-In: keep Max Adds low when you run high leverage.** Every add raises your total exposure. It works best on clean, trending pairs. Remember that Scale Only After Partial Close is on by default.
* **Leave Kill Position Trail Activation at 0 unless you know what you want.** The automatic setting guarantees a trailing kill can never close below break-even.
* **Running several Hyperliquid pairs with AutoConfig? Use `hl_autopair`.** Its single DCA and earlier Smart Capital threshold keep the combined margin under control.
* **Keep the Kill Position DCA Guard on.** The default of 50% stops the classic accident: a DCA that doubles the position right before the stop.
* **Set Min Notional to your exchange minimum.** It now also protects partials and dust cleanup, not only entries. `11` on Hyperliquid.
* **Using S/R Direction Exit with DCA?** Raise Direction Exit Max Position to 1 + your allowed DCAs + 1, otherwise the exit stops watching after the first adds.
* **Want only the big levels to close you out?** Set Direction Exit Timeframe to `long` or `daily` and leave Strict Timeframe on.
* **Treat the experimental features as experimental.** DCA Trading Limit Multiplier and Win Streak Trading Limit raise your exposure. Try them with a small CAPITAL first, and keep CAPITAL as your hard cap.
* **On Hyperliquid you can rest a native Take Profit even without Kill Position.** The stop part of the Safety Net still needs Kill Position.
* **Running more than two pairs on one account? Turn on the Risk Budget.** Start with `monitor` for a few days, read the `WOULD BLOCK / WOULD REDUCE` lines, then switch to `enforce`. Use the same Risk settings and CAPITAL on every pair of the exchange.
* **Risk Per Trade between 0.25% and 1%.** With a daily limit of 2–3%, that leaves room for several stopped trades before the account stops for the day.
* **Trailing Only Full Close is for trending markets.** In a range, the fixed close at Minimum Profit takes more small wins. Try it on one pair first and compare.
* **Swing settings pay funding.** A position held for days pays (or receives) funding at every settlement. Check the funding tile before you switch a pair to the swing recipe.
* **See `ORDER_REJECTED` on Hyperliquid?** Your API wallet has probably expired. Renew it in Hyperliquid (More → API), put the new key in Gunbot and restart.
* **Kraken Futures pairs go collateral first:** `USD-SOL`, `USD-XBT`. With `SOL-USD` the bot trades but never sees the position. The sidebar shows `⚠️ Pair reversed` with the right name.
* **Binance in Credits Trading Mode (EU)?** It works since v1.5.27: the free margin is read from BNFCR.
* **Holding positions for days?** Funding paid is now recovered at the close on Hyperliquid, dYdX v4, AsterDex and Binance Futures. Keep an eye on `📊 Cum. Funding`: red means the close still has funding to recover.
* **Many below-entry partials?** Set True Cost Basis Max Distance to `25`, so the True Cost can never drift out of reach.
* **Getting shorts at the low of a pullback?** Try Shadow Entry on one pair. Fewer entries, better prices.

---

## 🛍️ Get the Strategy

> 🛒 **[Purchase Wick Magic Here](https://www.gunbot.com/devcommunity/wickmagic-futures)**

🛠 *To run this strategy on Hyperliquid/dYdX, you need a valid Gunbot Defi license.*

* Upgrade to Defi from Standard License – $300 → [Purchase here](https://checkout.gunbot.com/crazymop/promoStandardToDefi)
* Upgrade to Defi from Pro License – $100 → [Purchase here](https://checkout.gunbot.com/crazymop/promoProToDefi)

🔑 Grab Gunbot Unlimited Subscription at [gunbot.com](https://checkout.gunbot.com/crazymop/unlimitedMonthly)

### Configure the exchange that executes your orders

Use the Gunbot setup guide for the exchange where your orders are placed, not necessarily the exchange that supplies your signals. For example, if you read Binance market data but execute on Hyperliquid, follow the Hyperliquid guide for order execution.

- [Hyperliquid setup](https://www.gunbot.com/support/docs/exchange-setup/api-keys/hyperliquid-api-configuration/)
- [Aster Futures setup](https://www.gunbot.com/support/docs/exchange-setup/api-keys/aster-api-configuration/)
- [dYdX v4 setup](https://www.gunbot.com/support/docs/exchange-setup/api-keys/dydx-v4-api-configuration/)
- [Binance Futures setup](https://www.gunbot.com/support/docs/exchange-setup/api-keys/binance-futures-api-key-creation/)