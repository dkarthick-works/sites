# Manas Arora — Complete Swing Trading System

I've gone through the entire 35-minute interview, including the stock selection process, entry conditions, chart examples, position management, pyramiding, exit strategy, portfolio construction, risk management, market conditions and trading psychology.

I've reconstructed his explanations into a **structured trading playbook**, rather than simply summarising the interview.

I've also distinguished between:
- **Explicit rules:** What he directly specifies.
- **Observations:** What he has experienced in the market.
- **Discretionary decisions:** Where he relies on judgement.
- **Unspecified rules:** Details he doesn't fully explain, which would need clarification before automating or backtesting the system.

All performance figures below are his stated observations and examples, not independently verified results.

---

# 1. The core philosophy

**Timestamp: 00:00–04:25**

His entire trading system revolves around one fundamental principle:

> Stocks alternate between periods of volatility expansion and volatility contraction.

Stocks do not move continuously in one direction. Even a stock that eventually becomes a 10-bagger moves in steps.

A typical movement looks like this:

1. The stock makes a significant upward move.
2. It enters a resting or consolidation phase.
3. Volatility contracts.
4. Trading volume dries up.
5. The stock resumes its upward movement.
6. Another consolidation begins.

His objective is to capture the upward movement between these resting periods.

He does not want to participate in the entire journey of the stock.

He wants to participate in **the most profitable portion of the journey, in the shortest reasonable amount of time, with the smallest possible risk.**

## His trading philosophy

- Less effort, more reward.
- Fewer trades, better trades.
- Less screen time.
- Small, controlled losses.
- Large, potentially disproportionate winners.
- Concentrated positions rather than excessive diversification.
- Buy strength rather than weakness.
- Sell into strength rather than weakness.
- Allow the market to prove whether a trade is working.
- Avoid interfering unnecessarily with trades.

He specifically mentions that, unlike many short-term trading styles, his system can actually benefit from being away from the screen.

## Why swing trading?

According to him:

- It requires considerably less involvement than F&O trading and scalping.
- It requires more involvement than long-term investing.
- Capital can be recycled faster than in long-term investing.
- Smaller accounts can participate in less-liquid opportunities that larger accounts might struggle to trade.
- It is suitable for people with full-time jobs, provided they have some time to dedicate to the market.

It is not suitable for someone with absolutely no time to monitor positions.

---

# 2. Trading universe

**Timestamp: 03:13–04:25**

He trades exclusively in:

- Small-cap stocks.
- Mid-cap stocks.

He avoids large-cap stocks for this particular strategy.

## Why small and mid caps?

Because he is looking for significant percentage movements over relatively short periods.

His observations about the Indian stock market are:

| Stock category | Movement he discusses |
|---|---:|
| Average stock swing | 20–25% |
| Strong small/mid-cap swing | 40–50% |
| Upper range of a strong swing | 50–60% |
| Large-cap move of 40–50% in 1–2 months | Very unlikely |

These are his empirical expectations, not guaranteed limits.

One of the most important implications is that he uses the **typical magnitude of a swing in the Indian market to determine when to exit**.

He does not simply hold indefinitely while waiting for a stock to double.

---

# 3. Timeframes and indicators

**Timestamp: 09:42–10:45, 16:50–17:48, 25:46–26:22**

His system is remarkably minimal when it comes to indicators.

## Timeframes

| Timeframe | Purpose |
|---|---|
| Daily | Stock selection, trend identification, base formation, strong-start entry |
| 60-minute | Volatility contraction analysis and VCP entry |
| First five minutes of trading | Observing opening behaviour for a strong start |

He does not normally trade using five-minute or 15-minute charts.

He acknowledges that the same volatility contraction principle exists across:

- 5 minutes
- 30 minutes
- 60 minutes
- Daily
- Weekly
- Monthly

However, moving to lower timeframes generates more opportunities, more trades and more involvement.

That defeats his objective.

## Indicators and market information

| Indicator | Purpose |
|---|---|
| Volume | Initial stock discovery |
| Relative volume | Identifying unusually high activity |
| 20-period moving average | Identifying the trend and consolidation area |
| 20 EMA | Base formation and position management |
| 20 SMA | Broader market condition assessment |
| 5-period moving average | Trailing remaining positions after a large move |
| Price action | Entry, stop-loss and breakout confirmation |

He does not describe using:

- RSI
- MACD
- Bollinger Bands
- Supertrend
- Fibonacci retracements
- ADX
- Options open interest
- Fundamental valuation metrics

That does not necessarily mean he never uses them, but they are not part of the system explained in this interview.

---

# 4. Stock discovery — The volume scanner

**Timestamp: 04:25–08:49**

This is the first operational stage of the system.

His primary belief is:

**Every significant stock movement is accompanied by unusually high volume at some point near its beginning.**

Therefore, instead of running dozens of different scanners, he concentrates on volume.

He explains that many scanners eventually produce the same set of stocks.

For example, stocks appearing in a 52-week-high scanner will often have appeared earlier in a volume scanner.

## 4.1 Primary scanner

He demonstrates the following filters using TradingView's stock screener.

| Parameter | Condition |
|---|---:|
| Stock price | ≥ ₹30 |
| Daily percentage change | > 3% |
| Relative volume | Approximately 3× or greater |
| Minimum volume | 200,000 shares |
| Market-cap universe | Small and mid caps |

The small/mid-cap restriction comes from his stated trading universe, rather than a clearly described screener setting.

### Equivalent scanner logic

```text
Price >= 30
AND
Daily Change > 3%
AND
Relative Volume >= 3
AND
Volume >= 200000
```

## 4.2 Why these conditions?

### Minimum price of ₹30

This is the minimum price he demonstrates.

He does not explain the exact reasoning behind ₹30 or treat it as a sacred threshold.

### Daily change greater than 3%

He wants high-volume stocks moving upward.

A stock can exhibit extraordinary trading volume because it is experiencing heavy selling.

The positive price-change condition eliminates stocks falling on high volume.

### Relative volume of 3

He wants stocks trading approximately three times their normal volume.

This brings attention to unusual market activity.

The precise lookback period used to calculate relative volume is not specified.

### Minimum volume of 200,000 shares

He wants to exclude excessively illiquid stocks.

Although he trades small caps, he still requires enough liquidity to execute his trades.

## 4.3 Alternative scanner

He also demonstrates another scanner involving three-month performance.

| Parameter | Condition |
|---|---:|
| Three-month performance | ≥ 30% |
| Other parameters | Described as remaining the same |

His objective is to demonstrate that different scans frequently return the same strong stocks.

He also mentions the 52-week-high scanner as another possible discovery method.

However, he believes that someone starting out can rely primarily on the volume scanner.

## 4.4 Do not over-optimise scanner parameters

He explicitly says not to become fixated on questions such as:

- Why exactly 200,000 shares?
- Why exactly three times relative volume?
- Why exactly this particular scanner?

These parameters are discovery tools.

They are not the actual trading edge by themselves.

The edge comes from what happens **after the stock has been discovered**.

---

# 5. The most important distinction — Discovery is not entry

**Timestamp: 04:51–05:55**

This is probably one of the most important details in the entire interview.

He makes it very clear:

**A stock appearing in the scanner is not a buy signal.**

Most people make the mistake of buying a stock the day after discovering extraordinary volume.

He does not.

Instead, he waits for the stock to mature into a tradable setup.

## Typical setup development period

| Event | Approximate timing |
|---|---|
| Initial high-volume discovery | Day 0 |
| Stock enters watchlist | Day 0 |
| Consolidation develops | Following days/weeks |
| Volume contracts | Following weeks |
| Setup becomes ready | Approximately 1–2 months later |
| Entry | Only after an entry trigger |

His example:

If you scan a stock in January, it might become ready for a trade in February or March.

The initial volume event tells him:

> This stock deserves my attention.

It does not tell him:

> This stock should be bought tomorrow.

---

# 6. Master watchlist construction

**Timestamp: 07:28–08:49**

He operates with a limited universe of stocks.

## Step 1 — Discover stocks

Run the volume scanner and identify stocks showing unusual activity.

## Step 2 — Add them to a master watchlist

Continue adding qualifying stocks until the watchlist contains approximately:

**100 stocks.**

## Step 3 — Stop scanning

Once the watchlist reaches 100 stocks, he stops actively looking for additional names.

This is deliberate.

He wants to spend time understanding and tracking existing opportunities instead of constantly searching for new ones.

## Step 4 — Allow stocks to mature

Track these stocks over the coming weeks.

Wait for:

- Consolidation.
- Volume contraction.
- Volatility contraction.
- A suitable base.
- A valid entry opportunity.

## Step 5 — Establish a continuous opportunity cycle

After approximately one month, stocks in the watchlist should begin reaching different stages of setup development.

Some will be ready this week.

Others will be ready next week.

Others may take another month.

This creates a continuous pipeline of trading opportunities.

## Step 6 — Rebuild when necessary

He gives the example of a market crash destroying the setups of 40–50 stocks from the original list of 100.

In that situation:

1. Remove or disregard the damaged setups.
2. Restart the scanning process.
3. Replenish the watchlist.
4. Stop again when it reaches 100 names.

He does not specify an exact mechanical condition for declaring an individual setup destroyed.

---

# 7. What constitutes a valid setup?

**Timestamp: 05:15–05:55, 08:49–11:04**

Once a stock has been discovered, he looks for a particular sequence of price and volume behaviour.

## 7.1 Prior strength

The stock must have demonstrated strength through:

- A significant previous upward movement.
- Unusually high trading volume.
- An existing upward trend.

He is not searching for beaten-down stocks simply because they have become quiet.

He is looking for **quiet periods in previously strong stocks**.

## 7.2 Price consolidation

After the initial move, the stock should enter a resting period.

During this period:

- Price may decline moderately.
- The stock may move sideways.
- Individual candle ranges become smaller.
- Price begins trading in a narrower range.
- Selling pressure appears to diminish.

## 7.3 Volume contraction

He looks for a significant reduction in volume relative to the earlier high-volume event.

He specifically mentions an:

**80–90% reduction in trading volume.**

His example:

| Stage | Trading volume |
|---|---:|
| Initial discovery day | 1,000,000 shares |
| After contraction | 100,000–200,000 shares |
| Reduction | 80–90% |

A mathematical representation of his example would be:

```text
Volume contraction =
1 - (Current volume / Initial high volume)
```

For example:

```text
1 - (150,000 / 1,000,000)
= 85%
```

He does not specify whether this must be a single day's volume or an average over multiple days.

## 7.4 Volatility contraction

The size of the price bars should become considerably smaller.

Earlier in the trend, the stock may have had large price fluctuations.

As the setup matures:

- Daily bars become narrow.
- Price movement becomes controlled.
- Large downward corrections disappear.
- The stock begins trading tightly.

He describes this as the stock becoming almost dead.

## 7.5 Proximity to a rising 20-period moving average

He particularly likes stocks that become tight around a rising 20-period moving average.

The moving average helps him identify:

- Whether the stock is in an uptrend.
- Whether the stock has returned to a reasonable consolidation area.
- Whether the price action is becoming tight.

He refers to both a 20 MA and a 20 EMA during the interview, so the exact moving-average calculation is not consistently specified.

## 7.6 Why this setup works according to him

When a stock has:

- Demonstrated prior strength.
- Entered a consolidation.
- Experienced a significant reduction in volume.
- Experienced a significant contraction in volatility.

He believes the next major event is likely to be volatility expansion.

That expansion could occur in either direction.

However, he believes there is a higher probability of the stock continuing in its previous direction.

This is why he combines contraction with an existing uptrend.

The most attractive feature is the potential asymmetry:

- The stock has become tight enough to allow a small stop-loss.
- A successful breakout could produce a much larger move.

---

# 8. His two entry systems

He explains exactly two entry methods:

1. **Strong Start**
2. **VCP 60 — Volatility Contraction Pattern on the 60-minute chart**

Both methods are applied to stocks that have already qualified through his stock selection process.

They are alternative entry mechanisms into the same underlying type of opportunity.

---

# 9. Entry Method 1 — Strong Start

**Timestamp: 11:04–13:49**

This is his opening-session entry method.

He uses the daily chart and observes the first few minutes of the trading session.

## 9.1 Prerequisites

Before market opening, the stock should already have:

- Appeared in his master watchlist.
- Demonstrated prior high-volume strength.
- Formed a suitable consolidation.
- Experienced volume contraction.
- Experienced volatility contraction.
- Become tight near the rising 20-period moving average.
- Been shortlisted for the next trading day.

He is not applying this opening condition indiscriminately to every stock.

## 9.2 Opening conditions

The stock should:

1. Open above the previous day's closing price.
2. Demonstrate immediate buying strength.
3. Cross the previous day's high.
4. Ideally maintain an opening price equal to, or very close to, the day's low.
5. Demonstrate this strength within the first five minutes.

### Simplified conditions

```text
Today's Open > Previous Day's Close

AND

Current Price > Previous Day's High

AND

Today's Open ≈ Today's Low
```

## 9.3 Open equals low

This is an especially important characteristic.

He prefers:

```text
Open = Low
```

However, exact equality is not mandatory.

He accepts a difference of approximately:

**0.5%.**

A possible mathematical interpretation is:

```text
(Open - Low) / Open <= 0.005
```

### Why does he like Open = Low?

Because it indicates that sellers have been unable to push the stock materially below its opening price.

Buyers are in control from the beginning of the session.

He considers the probability better when this condition is present.

It is a preferred confirmation rather than an absolutely mandatory condition in every example.

## 9.4 First five minutes — Do nothing

He explicitly says that during the first three to five minutes:

- Observe.
- Do not immediately buy.
- Allow the opening price action to develop.
- Check whether buyers retain control.

For Indian equities, this would ordinarily mean observing approximately 9:15–9:20 AM.

After the first five minutes, he looks for the valid breakout.

## 9.5 Entry price

The ideal entry is when the stock crosses the previous day's high.

```text
Ideal entry = Previous day's high breakout
```

He understands that real-world execution may not allow him to enter at the perfect price.

He permits approximately 0.5% above the ideal entry.

His interview example uses an ideal entry of ₹1,703.

```text
Ideal entry = ₹1,703

0.5% tolerance = ₹8.515

Approximate acceptable price = ₹1,711.52
```

He does not describe a hard rejection rule for prices exceeding that tolerance, but approximately 0.5% is the execution flexibility he discusses.

## 9.6 Stop-loss

For Strong Start:

**The stop-loss is the low of the day.**

```text
Stop-loss = Current day's low
```

The logic is that buyers have demonstrated control.

If that opening strength is invalidated and the stock breaks its low, the trade is no longer behaving as expected.

## 9.7 Worked example

An illustrative example applying his rules:

| Parameter | Value |
|---|---:|
| Previous close | ₹990 |
| Previous high | ₹1,000 |
| Today's open | ₹995 |
| Today's low | ₹993 |
| Price after five minutes | ₹1,003 |
| Open-to-low difference | 0.20% |
| Entry | ₹1,003 |
| Stop-loss | ₹993 |
| Entry risk | 1.00% approximately |

This would satisfy the opening conditions, assuming the underlying daily setup was valid.

## 9.8 What if the stock does not trigger?

He does not force an entry.

A setup can remain valid for several consecutive days without producing an actual trade.

He may shortlist the same stock repeatedly for three or four days.

He continues tracking it until an entry appears or the setup deteriorates.

---

# 10. His actual Strong Start example — Neogen

**Timestamp: 08:59–13:49**

He demonstrates the process using Neogen.

The timeline is particularly useful because it shows how patient he is.

| Date | Event |
|---|---|
| April 22 | Extraordinary trading volume |
| April 22 evening | Stock would appear in the scanner |
| Following weeks | Stock is tracked |
| May 18 | Potential setup identified |
| May 19 | No valid entry |
| May 20 | Setup remains valid; no entry |
| May 22 | Stock becomes exceptionally tight |
| May 25 | Actual entry opportunity |

The discovery-to-entry period is approximately 33 calendar days.

This demonstrates three important concepts:

1. The scanner finds the stock well before the entry.
2. The setup can exist without an entry trigger.
3. He waits patiently for confirmation rather than anticipating the breakout.

---

# 11. Entry Method 2 — VCP 60

**Timestamp: 13:49–17:48**

VCP stands for **Volatility Contraction Pattern**.

However, he makes an important distinction:

He does not consider VCP merely a chart pattern.

He considers volatility contraction and expansion a fundamental principle of market behaviour.

## 11.1 When does he use VCP 60?

Suppose a stock has:

- A valid daily setup.
- Previously demonstrated high volume.
- A rising 20-period moving average.
- An established base.
- Very tight daily price action over the last two or three days.

But the stock does not produce a Strong Start in the morning.

He does not necessarily abandon it.

Instead, he examines the hourly chart for a tighter entry opportunity.

## 11.2 Chart configuration

He uses:

- Daily chart for the broader setup.
- 60-minute chart for the precise entry.

He describes having both charts available simultaneously.

## 11.3 What he looks for

He wants to see successively smaller corrections.

His example:

| Contraction | Correction magnitude |
|---|---:|
| Earlier correction | 7.28% |
| Later correction | Approximately 2.5% |
| Another figure mentioned | 2.2% |

The stock:

1. Corrects 7.28%.
2. Starts moving upward again.
3. Corrects only approximately 2.2–2.5%.
4. Attempts to move higher again.

The second correction is substantially smaller than the first.

This demonstrates that the stock is becoming tighter.

## 11.4 Why the contraction must be small

This is a particularly important risk-management principle.

He explains that if he intends to trade with a 3% stop-loss, he wants the stock's current volatility to be below 3%.

If a stock is routinely fluctuating 7%, a 3% stop-loss may be hit during perfectly normal price movement.

The setup is still too loose.

He therefore waits for volatility to contract sufficiently before entering.

```text
Intended stop-loss = 3%

Current contraction = 7%

Result: Too loose
```

Versus:

```text
Intended stop-loss = 3%

Current contraction = 2.5%

Result: Potentially suitable
```

**He does not simply select a stock and impose an arbitrary stop-loss.**

He waits for price behaviour to become compatible with his risk tolerance.

## 11.5 Entry trigger

Once the contraction becomes sufficiently tight, he places a buy trigger around the high that the stock is attempting to break.

Conceptually:

```text
Entry = Breakout above the latest contraction high
```

He does not know in advance whether the breakout will succeed.

He lets the stock trigger the trade.

The exact identification of the reference high is demonstrated visually in the interview but not completely described by the transcript.

## 11.6 Entry timing

Unlike Strong Start, this entry can occur later in the session.

He gives an example of approximately 11:00 AM.

The stock may have:

- Failed to gap up.
- Failed to produce a strong opening.
- Remained quiet during the morning.
- Subsequently developed a tight hourly contraction.

A valid VCP breakout can still provide an entry.

## 11.7 Execution tolerance

As with Strong Start, he accepts the possibility of entering approximately 0.5% above the ideal trigger.

## 11.8 Stop-loss

He mentions three closely related stop references:

- Low of the day.
- Low of the relevant breakout bar.
- Low of the contraction.

His example produces a stop distance of approximately 2.5%.

This is one area where his system is discretionary rather than completely mechanical.

The underlying principle is to place the stop beneath the tight price structure that justified the entry.

## 11.9 Worked example

An illustrative VCP 60 setup:

| Parameter | Value |
|---|---:|
| Previous correction high | ₹1,000 |
| Previous correction low | ₹927.20 |
| Previous contraction | 7.28% |
| Latest contraction high | ₹1,000 |
| Latest contraction low | ₹975 |
| Latest contraction | 2.5% |
| Breakout entry | ₹1,001 |
| Stop-loss | ₹975 |
| Trade risk | 2.60% approximately |

The earlier contraction is too wide for his intended risk.

The later contraction provides a more suitable entry structure.

---

# 12. Strong Start vs VCP 60

| Parameter | Strong Start | VCP 60 |
|---|---|---|
| Primary chart | Daily | Hourly |
| Underlying setup | Strong stock consolidating | Strong stock consolidating |
| Entry timing | First few minutes after opening observation | Potentially later in the session |
| Gap-up opening | Expected above previous close | Not required |
| Open approximately equal to low | Preferred | Not specified as required |
| Breakout reference | Previous day's high | Latest contraction high |
| Stop-loss | Day's low | Bar, contraction or day's low |
| Execution flexibility | Approximately 0.5% | Approximately 0.5% |
| Intended risk | Small, structure-dependent | Usually around 2–3% in his examples |
| Main advantage | Immediate buying strength | Tight entry without requiring a strong opening |

These are not two unrelated trading strategies.

They are two ways of entering a strong stock as it emerges from contraction.

---

# 13. Initial stop-loss and trade risk

**Timestamp: 15:27–16:40, 19:58–21:23**

Throughout the interview, he repeatedly refers to small stops.

The numbers he discusses are:

- 2%.
- 2.5%.
- 3%.

His typical stop appears to be approximately **2–3%**, depending on the setup.

He does not explicitly establish 3% as an inviolable universal maximum for every trade.

## His stop-loss philosophy

- Enter close to the invalidation point.
- Let the stock's structure determine the stop.
- Avoid entering stocks that are too volatile for the intended stop.
- Accept small losses quickly.
- Do not keep increasing the stop distance to accommodate a loose stock.

That last principle follows from his discussion of waiting for contraction rather than buying while volatility is still high.

## Risk calculation

```text
Trade risk % =
(Entry price - Stop-loss price) / Entry price × 100
```

Example:

```text
Entry = ₹1,000
Stop-loss = ₹975

Risk = 2.5%
```

With a 20% portfolio allocation:

```text
Portfolio risk = 20% × 2.5%
               = 0.5%
```

That distinction between trade risk and portfolio risk is central to his concentrated approach.

---

# 14. The first three days rule

**Timestamp: 17:59–19:51, 26:38–27:04**

This is one of the most important trade management rules in his entire system.

Whenever he enters a trade, he assumes:

**This could be my next 50% winner.**

He gives the trade the first three trading days to demonstrate its potential.

## During these three days

- Do not interfere unnecessarily.
- Do not close merely because the stock has produced a quick profit.
- Do not allow fear of losing unrealised gains to dictate the exit.
- Allow the stock to demonstrate whether it is a genuine winner.
- Continue respecting the protective stop-loss.

He specifically discusses the psychological difficulty of seeing:

- A 10% profit.
- A 20% profit.
- A decline from 20% back to 10%.
- The possibility of a much larger move.

His argument is that if you repeatedly close trades at the first sign of profit, you will never participate in the really large movements.

## Example

Suppose a stock produces:

| Day | Unrealised return |
|---|---:|
| Day 1 | +10% |
| Day 2 | +7% |
| Day 3 | +13% |
| Day 8 | +28% |
| Day 15 | +48% |

Closing the stock on Day 1 because it has already returned 10% could eliminate the opportunity to participate in the larger swing.

This is an illustrative example of his philosophy, not an actual trade from the interview.

## He accepts giving back unrealised profits

He acknowledges that sometimes:

- A stock goes up 10%.
- The next day the gain disappears.
- It ultimately fails to become a winner.

He accepts this as part of the cost of capturing larger winners.

He is not trying to protect every percentage point of unrealised profit immediately.

---

# 15. Expected trade distribution

**Timestamp: 19:27–19:51**

He says that when taking a trade, he treats every trade as a potential big winner.

However, out of ten trades, only approximately:

**Two or three become significant winners.**

The remaining trades may:

- Hit a small stop-loss.
- Produce a small gain.
- Give back unrealised profits.
- Fail to develop into meaningful winners.

An important distinction:

This does **not** necessarily mean his win rate is 20–30%.

It means that 20–30% of his trades become meaningful large winners, according to his description.

He does not provide enough information to calculate his actual win rate or expectancy.

## The underlying payoff structure

If we use his typical numbers:

| Potential outcome | Return | Reward relative to a 2.5% stop |
|---|---:|---:|
| Stop-loss | -2.5% | -1R |
| Moderate move | +10% | +4R |
| Good move | +20% | +8R |
| Strong move | +40% | +16R |
| Exceptional move | +50% | +20R |

These are theoretical reward-to-risk multiples, not realised performance figures.

His strategy depends on allowing approximately correct trades to produce disproportionately large returns relative to losses.

---

# 16. Holding period and time-based exits

**Timestamp: 19:51–21:23**

His holding period depends on how the stock behaves.

| Trade type | Typical holding period |
|---|---|
| Failed trade | Same day or next day |
| Losing trade | Approximately 1–2 days |
| Strong winner | Approximately 2–4 weeks |
| Extended winner | Occasionally up to 2 months |

## Does he use a time stop?

Generally, not as a separate requirement for his own style.

Because his stops are so tight, he believes a stock will ordinarily do one of two things:

1. Hit the stop-loss relatively quickly.
2. Start demonstrating strong upward movement.

He says it is rare for a stock with a 2% stop-loss to remain open for five days without either stopping out or showing progress.

He does not expect to hold a stock doing nothing for ten days.

## Exception — Wider stop-loss strategies

He explains that traders using wider stops may need a time-based invalidation rule.

For example:

- Give the trade approximately one week.
- Evaluate whether the stock is moving in the expected direction.
- Exit if the expected movement is not developing.

This is his suggestion for wider-stop traders, not a mandatory seven-day exit in his own system.

---

# 17. Pyramiding — Adding to winners

**Timestamp: 21:23–24:18**

Pyramiding is a significant part of his system.

He does not simply buy a stock once and wait for the final exit.

He may add to the same stock multiple times if it continues producing valid opportunities.

## 17.1 His golden rule for pyramiding

Whenever he considers adding to an existing position, he mentally removes the existing position.

He asks:

> If I did not already own this stock, would I initiate a completely new position here today?

If the answer is an obvious yes, he considers adding.

If the answer is no, the existing position is not a sufficient reason to buy more.

## 17.2 Conditions for adding

In his example, he looks for:

- A stock that has already demonstrated strength.
- A new consolidation or base.
- Price remaining near the 20 EMA.
- Tight price action.
- Remaining upside potential.
- A new VCP 60 or Strong Start trigger.

The stock should still be attractive as a fresh trade.

## 17.3 He prioritises existing winners

If an existing holding produces another excellent setup, he prefers it over buying a completely new stock.

He gives three reasons.

### Reason 1 — Easier management

There is one fewer independent stock to manage.

### Reason 2 — Better capital allocation

He can concentrate his capital in a stock that has continued to demonstrate favourable behaviour.

### Reason 3 — Proven relative strength

The existing stock has already survived market conditions.

If the broader market has been weak but the stock has remained strong, it has demonstrated resilience.

That makes it more attractive to him than an unproven opportunity.

## 17.4 His example of three entries

He demonstrates a stock where:

### First entry

- High-volume discovery.
- Previous upward movement of approximately 30–40%.
- Base formation near the 20-period moving average.
- Gap-up opening.
- Open approximately equal to low.
- Strong Start entry.

### Second entry

- Stock forms another valid consolidation.
- Remains close to the 20 EMA.
- Shows tight hourly contraction.
- VCP 60 triggers.

### Third entry

- Another valid setup develops.
- Another Strong Start appears.
- Additional capital is allocated.

The stock eventually completes a movement of approximately 50%.

He therefore captures the same underlying move through multiple entries.

## Important limitation

He demonstrates three entries, but he does not explicitly state that three is the maximum number of entries allowed.

He also does not specify the exact size of each addition.

---

# 18. Managing stop-losses while pyramiding

**Timestamp: 27:04–27:28**

This is a critical part of the system.

When a stock:

1. Moves upward.
2. Forms a new base.
3. Breaks out of that base.

He moves the stop-loss of the earlier position upward.

His objective is to make the first position effectively risk-free before or while adding another position.

## Illustrative example

### Initial entry

```text
Entry 1 = ₹100
Stop-loss = ₹97.50
Quantity = 1,000

Initial risk = ₹2,500
```

### Stock moves higher and forms another base

```text
Current price = ₹110
New base low = ₹107.50
```

He can raise the original stop-loss.

```text
Entry 1 = ₹100
Updated stop = ₹107.50
```

The original position now has a theoretical locked-in profit of ₹7.50 per share, assuming execution at that price.

### Second entry

```text
Entry 2 = ₹110
Stop-loss = ₹107.50
Quantity = 1,000

Additional risk = ₹2,500
```

The new position introduces fresh risk, but the earlier position now has a protective profit cushion.

This is what he means when he says:

- Allocation increases.
- The first position becomes free.
- Overall portfolio risk need not increase.

In real markets, overnight gaps, liquidity and slippage mean that a raised stop cannot make a position literally risk-free.

---

# 19. Exit strategy — One of his most distinctive rules

**Timestamp: 03:13–04:05, 24:18–26:38**

His exit system is based heavily on understanding the normal magnitude of a swing.

He does not use a fixed 2:1 or 3:1 reward-to-risk target.

He also does not simply hold everything until a long moving average breaks.

Instead, he starts distributing his position as the stock reaches what he considers the upper range of its likely movement.

## 19.1 Measure the move from the previous swing, not your entry

This is extremely important.

The stock does not know your entry price.

Suppose:

```text
Previous swing low = ₹100
First entry = ₹110
Second entry = ₹120
Third entry = ₹130
Current price = ₹150
```

The stock has already completed a 50% movement from its swing low.

However:

| Entry | Individual return at ₹150 |
|---|---:|
| ₹110 | +36.36% |
| ₹120 | +25.00% |
| ₹130 | +15.38% |

He would not expect another 50% movement from the third entry simply because he entered at ₹130.

The market's movement is measured independently of his personal cost basis.

### Formula

```text
Swing movement % =
(Current price - Reference swing low)
/
Reference swing low
× 100
```

The precise identification of his reference swing point is not mechanically defined in the transcript.

## 19.2 Begin preparing exits around 38–40%

He gives an example where the stock has already moved approximately 38%.

He understands that the 40% range is approaching.

At this stage, he begins preparing substantial sell orders.

He does not wait until the exact 50% target is reached.

## 19.3 Sell aggressively in the 40–50% region

Once the stock enters the 40% range, he begins selling aggressively.

He mentions selling approximately:

**70–80% of the allocated position.**

The exact percentage depends on the situation.

His focus is on locking in the major portion of the move.

## 19.4 Do not attempt to capture the last few percentage points

He warns that trying to squeeze out another 5% can result in giving back a significant portion of the entire movement.

He has observed traders becoming emotionally attached to a precise 50% target.

They refuse to sell at 40–45% because they want the full target.

He considers that a mistake.

## 19.5 Keep a smaller residual position

He mentions retaining approximately:

- 20%.
- 25%.
- 30%.

These figures vary slightly during the discussion.

The consistent principle is:

**Exit the majority of the position and allow a smaller portion to continue participating if the trend extends.**

## 19.6 Trail the remaining position with a shorter moving average

Once the stock has already advanced 40–50%, he does not like using the 20 EMA as a trailing stop.

The moving average may have become too distant from the current price.

His example:

```text
Current stock price = ₹900

20 EMA = ₹750

Potential giveback = ₹150
                   = 16.67%
```

He considers this excessive.

Instead, he suggests switching to a shorter moving average, such as a five-period moving average.

That provides a closer trailing reference.

He does not specify whether this is a 5 EMA or 5 SMA, or whether the exit requires a closing-price breach.

## 19.7 Exit the remaining position around the 60% region

If the stock continues advancing into approximately the 60% movement range, he sells whatever remains.

Again, this is his observed upper-range approach, not a universal mathematical limit on stock movements.

## Complete exit ladder

| Swing movement | His intended action |
|---|---|
| Early movement | Allow trade to develop |
| First three days | Avoid premature profit-taking |
| Approximately 38% | Begin preparing substantial exits |
| 40–50% | Sell aggressively |
| 40–50% | Reduce approximately 70–80% of the position |
| Remaining 20–30% | Trail with a shorter moving average |
| Around 60% | Exit remaining position |

His central principle is to **sell into strength while other market participants are still enthusiastic**.

---

# 20. Portfolio construction

**Timestamp: 27:32–29:51**

He takes a concentrated approach to portfolio construction.

## 20.1 Master watchlist vs actionable watchlist

There is an important distinction between these two lists.

| Watchlist | Number of stocks |
|---|---:|
| Master tracking watchlist | Approximately 100 |
| Next-day actionable watchlist | Maximum approximately 5–6 |
| Open positions in a small portfolio | Approximately 4–5 |

He does not intend to monitor 100 stocks actively during market hours.

He tracks 100 stocks to identify a handful of timely opportunities.

## 20.2 Why only five or six actionable stocks?

Because of:

- FOMO.
- Cognitive overload.
- Execution difficulties.
- Unnecessary decision-making.
- Overtrading.

He explains that even if you track 20 stocks, you will still experience FOMO when the 21st stock breaks out.

Therefore, the solution is not to keep increasing the watchlist.

The solution is to limit the universe.

## 20.3 How does he choose between multiple valid setups?

This is surprisingly straightforward.

**He takes the stock that breaks out first.**

Suppose he has five stocks on his actionable watchlist.

- Stock A triggers first — he takes Stock A.
- Stock B triggers next — he takes Stock B if he has remaining risk capacity.
- Other stocks trigger — he evaluates whether he can accommodate further exposure.

He does not describe a complex scoring or ranking system.

The market determines which qualifying stock demonstrates strength first.

Existing holdings producing another exceptional setup receive additional priority, as discussed in the pyramiding section.

## 20.4 Number of simultaneous positions

He says that a small account can be adequately allocated using approximately:

**Four to five positions.**

He describes this as a practical portfolio structure, rather than explicitly defining a hard maximum.

---

# 21. Position sizing and capital allocation

**Timestamp: 28:33–29:51**

His preferred position sizes are relatively concentrated.

| Account or experience context | Allocation discussed |
|---|---:|
| Small account with sufficient knowledge | 15–20% per stock |
| His usual target | 20% |
| Smaller account with strong risk discipline | 20–25% |

He mentions conventional warnings against allocating 25–30% to one stock but specifically endorses approximately 20–25% for sufficiently disciplined traders.

He makes it clear that this approach assumes:

- You understand stock selection.
- You understand entry conditions.
- You know how to execute stop-losses.
- You do not violate your risk-management rules.

## 21.1 Why does he concentrate?

Because he wants successful trades to meaningfully affect the entire portfolio.

His example:

```text
Portfolio allocation = 20%

Stock return = 40%

Portfolio contribution = 20% × 40%
                       = 8%
```

A single successful trade could therefore produce an 8% portfolio contribution before costs and partial exits.

Conversely, a trade with a tight stop produces a relatively small portfolio loss.

## 21.2 Portfolio risk calculations

| Position allocation | Stock stop-loss | Portfolio risk |
|---:|---:|---:|
| 15% | 2% | 0.30% |
| 15% | 3% | 0.45% |
| 20% | 2% | 0.40% |
| 20% | 2.5% | 0.50% |
| 20% | 3% | 0.60% |
| 25% | 2% | 0.50% |
| 25% | 2.5% | 0.625% |
| 25% | 3% | 0.75% |

He describes the downside as approximately 0.5–1% of the portfolio in a losing trade.

His concentration approach depends on respecting those tight stops.

## 21.3 Example with a ₹5 lakh portfolio

Using his usual 20% allocation:

```text
Total capital = ₹5,00,000

Allocation per stock = ₹1,00,000

Entry price = ₹500

Quantity = 200 shares

Stop-loss = ₹487.50

Risk per share = ₹12.50

Total theoretical risk = ₹2,500

Portfolio risk = 0.5%
```

If the stock moves 40% and the entire position is held:

```text
Gross profit = ₹40,000

Portfolio contribution = 8%
```

This illustrates the asymmetry he seeks.

It does not account for partial profit-taking, taxes, trading costs, liquidity or price gaps.

## 21.4 Total portfolio exposure

If five positions are each allocated 20% of capital, with a 2.5% stop:

```text
Total capital deployed = 100%

Combined initial theoretical stop risk
= 5 × 0.5%
= 2.5% of portfolio
```

This is a mathematical implication of his examples, not an explicitly stated maximum portfolio-risk rule.

Correlated small-cap positions could experience substantially larger losses during a market-wide gap down.

---

# 22. Market regime identification

**Timestamp: 29:51–31:16**

He does not blindly trade the system in every market environment.

He evaluates whether the market is conducive to his strategy.

## 22.1 How does he identify a strong market?

He looks for:

- Increasing numbers of valid setups.
- A growing watchlist.
- Stocks producing meaningful movements.
- Successful recent trades.
- The broader index trading above its 20-period moving average.

## 22.2 How does he identify a weak market?

He looks for:

- Fewer opportunities.
- Fewer valid setups.
- Smaller breakout movements.
- A watchlist that stops growing.
- Deteriorating recent trade performance.
- The broader index trading below its 20-period moving average.

He specifically refers to the 20 SMA when discussing improving conditions.

He does not specify whether he uses Nifty 50, Nifty 500, Nifty Midcap or another index.

## 22.3 His most important market indicator

The availability and quality of his own setups.

He argues that traders do not need an elaborate definition of a bear market.

When the market becomes unfavourable:

- Your setups disappear.
- Your existing setups become weaker.
- Your winners stop moving as far.
- Your trades stop working.

The market communicates its condition through the system itself.

---

# 23. What he does in a weak or bear market

**Timestamp: 30:13–31:16**

He does not fundamentally change his trading strategy.

He changes his exposure.

His preferred approach is:

**Do not trade when market conditions are bad.**

If he continues trading, he significantly reduces the amount of capital deployed.

## His example

| Market environment | Active capital |
|---|---:|
| Normal conditions | ₹5,00,000 |
| Weak conditions | ₹1,00,000–₹2,00,000 |
| Reduction | 60–80% |

He continues using the same underlying setup and entry principles.

He does not describe switching to:

- Short selling.
- Options buying.
- Intraday scalping.
- A completely different bear-market strategy.

He prefers to protect capital and wait.

## When does he return to normal exposure?

He looks for several signs:

1. More setups are appearing.
2. Market conditions are improving.
3. The index has moved above its 20 SMA.
4. His recent trades are working well.

Once those conditions improve, he returns to his regular trading capital.

He does not specify an exact number of profitable trades or a precise exposure-restoration schedule.

---

# 24. Drawdown management

**Timestamp: 31:16–33:10**

This is another extremely important component of the system.

He has rules not just for individual trades, but also for the account itself.

## 24.1 First response to a losing streak

Stop the bleeding.

He immediately focuses on reducing position size.

His example:

```text
Normal trading capital = ₹5,00,000

Reduced trading capital = ₹2,50,000
```

That is an approximately 50% reduction.

He then takes a few more trades with the smaller capital base.

## 24.2 If performance remains poor

If the smaller trades continue to perform badly, he recommends taking a complete break.

He mentions:

**One to two months away from the market.**

During that break:

- Stop trading.
- Stop continuously watching the market.
- Review previous trades.
- Analyse mistakes.
- Investigate emotional decision-making.
- Investigate revenge trading.
- Check whether the system was followed.

## 24.3 Personal responsibility

He rejects the tendency to blame the market for every loss.

His reasoning is that even when market conditions are poor, the trader is responsible for choosing how much risk to take.

If the market is clearly unfavourable and you continue trading with full exposure, your exposure decision is your responsibility.

---

# 25. Monthly loss budget

**Timestamp: 32:17–32:57**

He provides a particularly useful example of his personal risk framework.

## Monthly drawdown limit: 5%

He describes setting a monthly loss budget of approximately:

**5% of trading capital.**

## At a 2.5% monthly loss

Once he has lost half of the monthly budget:

- He reduces his trading capital.
- He trades smaller for the remainder of the month.

## At a 5% monthly loss

He stops trading for the month.

No attempt to recover the losses immediately.

No increasing position size.

No revenge trading.

## Example with ₹5 lakh

| Monthly account loss | Rupee loss | Action |
|---|---:|---|
| Less than 2.5% | Less than ₹12,500 | Normal risk, subject to market conditions |
| 2.5% | ₹12,500 | Reduce capital |
| 5% | ₹25,000 | Stop trading for the month |

He presents 5% and 2.5% as an example of his framework; the transcript does not establish whether these exact values are permanent across all accounts.

---

# 26. Consecutive loss circuit breaker

**Timestamp: 32:46–33:10**

He also suggests an alternative rule based on consecutive losses.

For example:

```text
If 10 consecutive trades are losses:
    Stop trading
```

The break could last:

- Two weeks.
- The remainder of the month.

He presents this as a possible rule traders can create for themselves, rather than definitively confirming that he personally applies exactly ten consecutive losses alongside the monthly budget.

## Why these circuit breakers matter

Without them, a trader may continue losing throughout a difficult market period.

When the next bull market finally arrives, the trader may spend the entire favourable period simply recovering previous losses.

His goal is to enter favourable conditions with capital intact.

---

# 27. His trading psychology

Several of his rules are designed to address specific psychological problems.

## 27.1 FOMO

**Solution:** Limit the actionable watchlist to five or six stocks.

You cannot capture every market movement.

Do not attempt to.

## 27.2 Fear of losing profits

**Solution:** Give trades at least the initial three days to prove themselves, unless the stop is hit.

Do not close a potential major winner merely because the first day was profitable.

## 27.3 Greed near the top

**Solution:** Understand the typical magnitude of an Indian equity swing.

Begin selling as the stock reaches its upper movement range rather than demanding the final few percentage points.

## 27.4 Attachment to existing holdings

**Solution:** Pretend you do not own the stock.

Would you still buy it today?

This helps determine whether pyramiding is justified.

## 27.5 Revenge trading

**Solution:** Reduce capital, enforce monthly loss limits and take complete breaks when necessary.

## 27.6 Overtrading

**Solution:** Use daily and hourly timeframes instead of continuously searching for smaller-timeframe opportunities.

## 27.7 Excessive market involvement

**Solution:** Build a system where the stock either demonstrates strength relatively quickly or hits a tight stop-loss.

## 27.8 Blaming external factors

**Solution:** Take responsibility for position sizing, market exposure and adherence to rules.

---

# 28. Automation and discretion

**Timestamp: 33:10–34:43**

The interviewer asks him whether his system can be automated using algorithms or AI.

His response makes an important distinction between **systematic trading and automated trading**.

## He considers his system systematic

He has defined rules for:

- Finding stocks.
- Identifying setups.
- Entering positions.
- Managing risk.
- Adding to positions.
- Exiting positions.
- Reducing exposure.

## He does not personally automate it

His reasons include:

- He does not receive trading opportunities every day.
- The system already requires relatively little effort.
- He relies on experience and intuition to recognise changing market conditions.
- He enjoys retaining discretion.
- He does not feel an immediate need to automate execution.

He acknowledges that someone with sufficient knowledge could attempt automation.

He specifically considers the Strong Start entry suitable for automation.

He also mentions the possibility of monitoring changing market conditions through market breadth.

He does not provide a precise breadth indicator or threshold.

---

# 29. His complete daily operating procedure

The following is my reconstruction of how all his individual explanations fit into one practical workflow.

The sequence is derived from the interview; he does not provide an exact minute-by-minute daily schedule.

## Phase A — Stock discovery

- [ ] Restrict the universe to small and mid caps.
- [ ] Run the high-volume scanner.
- [ ] Identify stocks trading above ₹30.
- [ ] Identify stocks up more than 3%.
- [ ] Check relative volume around 3× or greater.
- [ ] Check minimum volume of 200,000 shares.
- [ ] Add qualifying stocks to the master watchlist.
- [ ] Stop scanning when the list reaches approximately 100 stocks.

## Phase B — Daily watchlist review

- [ ] Check previously discovered stocks.
- [ ] Identify stocks with established upward momentum.
- [ ] Check whether price is consolidating.
- [ ] Check whether trading volume has dried up.
- [ ] Look for approximately 80–90% volume contraction.
- [ ] Look for narrow daily candles.
- [ ] Check whether price is near a rising 20-period MA.
- [ ] Identify stocks approaching potential breakouts.
- [ ] Evaluate existing holdings for additional entries.
- [ ] Select no more than five or six actionable stocks for tomorrow.

## Phase C — Pre-market risk assessment

- [ ] Check broader market direction.
- [ ] Check the index relative to its 20-period moving average.
- [ ] Check whether the number of setups is increasing or decreasing.
- [ ] Review recent trade performance.
- [ ] Check monthly drawdown.
- [ ] Determine whether normal, reduced or zero exposure is appropriate.
- [ ] Check available capital and risk capacity.

## Phase D — Opening session

- [ ] Observe the first three to five minutes.
- [ ] Do not immediately enter.
- [ ] Check whether the stock opened above the previous close.
- [ ] Check whether opening price is approximately equal to the low.
- [ ] Check whether the previous day's high is being crossed.
- [ ] Enter a valid Strong Start breakout.
- [ ] Place the stop-loss at the day's low.
- [ ] Avoid chasing materially beyond the intended entry.

## Phase E — Later session

- [ ] Review shortlisted stocks that failed to produce a Strong Start.
- [ ] Examine the 60-minute chart.
- [ ] Look for successively smaller contractions.
- [ ] Check whether volatility is compatible with a 2–3% stop.
- [ ] Identify the latest contraction high.
- [ ] Wait for a valid VCP 60 breakout.
- [ ] Enter only when triggered.
- [ ] Place the protective stop below the relevant structure.

## Phase F — Trade management

- [ ] Assume the trade could become a major winner.
- [ ] Respect the stop-loss.
- [ ] Avoid unnecessary interference during the first three days.
- [ ] Resist the temptation to prematurely book profits.
- [ ] Monitor whether the stock is demonstrating strength.
- [ ] Identify new bases and potential add-on opportunities.
- [ ] Raise earlier stop-losses as the stock advances and confirms new structures.

## Phase G — Pyramiding

- [ ] Pretend the stock is not already owned.
- [ ] Ask whether the current setup is independently worth buying.
- [ ] Check whether meaningful upside remains.
- [ ] Require another valid entry trigger.
- [ ] Prioritise a proven winner over a new stock when appropriate.
- [ ] Protect the earlier position before increasing exposure.

## Phase H — Exits

- [ ] Measure the stock's advance from the relevant swing reference.
- [ ] Prepare sell orders as the stock approaches a 40% movement.
- [ ] Sell aggressively into strength.
- [ ] Reduce approximately 70–80% of the position.
- [ ] Retain approximately 20–30% as a runner.
- [ ] Use a shorter moving average to trail the remaining position.
- [ ] Exit the remainder if the stock reaches the upper movement range around 60%.

## Phase I — Account protection

- [ ] Reduce exposure when setups become scarce.
- [ ] Reduce capital after a losing streak.
- [ ] Reduce trading size at approximately 2.5% monthly loss.
- [ ] Stop trading at approximately 5% monthly loss.
- [ ] Consider a consecutive loss circuit breaker.
- [ ] Take a complete break if reduced exposure does not improve performance.
- [ ] Review rule violations and emotional decisions.

---

# 30. Complete system in pseudocode

This is a conceptual representation of his system, not a fully backtestable implementation. Discretionary concepts have deliberately been left as named conditions rather than inventing precise thresholds.

```python
MASTER_WATCHLIST_SIZE = 100
DAILY_WATCHLIST_SIZE = 6

MIN_PRICE = 30
MIN_DAILY_CHANGE = 0.03
MIN_RELATIVE_VOLUME = 3
MIN_VOLUME = 200_000

NORMAL_ALLOCATION = 0.20

PREFERRED_STOP_RANGE = (0.02, 0.03)

ENTRY_TOLERANCE = 0.005
OPEN_LOW_TOLERANCE = 0.005

MONTHLY_REDUCTION_LEVEL = 0.025
MONTHLY_STOP_LEVEL = 0.05


# -------------------------------------
# 1. MARKET AND ACCOUNT RISK
# -------------------------------------

if monthly_loss >= MONTHLY_STOP_LEVEL:
    stop_trading_for_month()

elif monthly_loss >= MONTHLY_REDUCTION_LEVEL:
    reduce_trading_capital()

if market_conditions_are_weak():
    reduce_capital_or_stop_trading()


# -------------------------------------
# 2. STOCK DISCOVERY
# -------------------------------------

if master_watchlist_needs_rebuilding():

    for stock in small_and_midcap_universe:

        if (
            stock.price >= MIN_PRICE
            and stock.daily_change > MIN_DAILY_CHANGE
            and stock.relative_volume >= MIN_RELATIVE_VOLUME
            and stock.volume >= MIN_VOLUME
        ):
            add_to_master_watchlist(stock)

        if len(master_watchlist) >= 100:
            break


# -------------------------------------
# 3. SETUP IDENTIFICATION
# -------------------------------------

for stock in master_watchlist:

    if (
        stock.has_prior_strength
        and stock.has_prior_high_volume
        and stock.is_consolidating
        and stock.volume_has_dried_up
        and stock.volatility_has_contracted
        and stock.is_tight_near_rising_ma20
    ):
        consider_for_next_day(stock)


actionable_watchlist = shortlist_best_setups(
    maximum_stocks=6
)


# -------------------------------------
# 4. STRONG START ENTRY
# -------------------------------------

observe_first_five_minutes()

for stock in actionable_watchlist:

    strong_start = (
        stock.open > stock.previous_close
        and stock.current_price > stock.previous_high
    )

    preferred_confirmation = (
        (stock.open - stock.day_low) / stock.open
        <= OPEN_LOW_TOLERANCE
    )

    if strong_start and sufficient_risk_capacity():

        evaluate_opening_strength(
            stock,
            preferred_confirmation
        )

        if entry_is_acceptable(stock):
            enter_position(stock)
            set_stop(stock.day_low)


# -------------------------------------
# 5. VCP 60 ENTRY
# -------------------------------------

for stock in remaining_actionable_stocks:

    if (
        stock.hourly_contractions_are_shrinking
        and stock.latest_contraction
            < intended_stop_distance
        and stock.breaks_latest_contraction_high
        and sufficient_risk_capacity()
    ):
        enter_position(stock)

        set_stop(
            relevant_contraction_or_bar_low(stock)
        )


# -------------------------------------
# 6. POSITION MANAGEMENT
# -------------------------------------

for position in open_positions:

    if position.stop_loss_triggered:
        exit_position(position)
        continue

    if position.trading_days_held <= 3:
        avoid_unnecessary_profit_taking(position)

    if position.forms_new_valid_setup:

        if would_buy_as_new_position(position):

            if position.has_remaining_upside:

                if new_entry_trigger_confirmed(position):

                    raise_previous_stop(position)

                    if sufficient_risk_capacity():
                        add_to_position(position)


# -------------------------------------
# 7. PROFIT MANAGEMENT
# -------------------------------------

for position in open_positions:

    swing_move = calculate_move_from_swing_reference(
        position
    )

    if swing_move >= 0.38:
        prepare_profit_booking(position)

    if swing_move >= 0.40:

        if not position.major_profit_already_booked:

            exit_majority_of_position(
                position,
                approximate_fraction=0.75
            )

            trail_remaining_position(
                position,
                moving_average_period=5
            )

    if swing_move >= 0.60:
        exit_remaining_position(position)
```

---

# 31. What he does not fully specify

This section is important if the objective is eventually to replicate his system exactly, turn it into a scanner or build an automated trading platform.

Although he provides a very comprehensive overview, the interview does not contain every parameter necessary for a deterministic implementation.

| Component | Missing or ambiguous detail |
|---|---|
| Market-cap classification | Exact definition of small and mid caps |
| Relative volume | Lookback period and calculation method |
| Minimum volume | Current daily volume versus average daily volume |
| Three-month scanner | Exact combination with the original filters |
| Initial high-volume event | Whether the largest event or most recent event is used |
| Volume contraction | Single-day volume versus average volume |
| Volume contraction threshold | Whether 80–90% is mandatory or illustrative |
| Consolidation | Minimum and maximum duration |
| Base depth | Maximum acceptable daily correction |
| Tight daily candles | Exact percentage or ATR-based definition |
| Moving average | 20 EMA versus 20 SMA in different contexts |
| Moving-average proximity | Maximum distance allowed from the moving average |
| Moving-average slope | Exact definition of rising |
| Strong Start | Maximum acceptable opening gap |
| Strong Start timing | Whether breakout must occur before exactly 9:20 AM |
| Open equals low | Whether this is mandatory or only preferred |
| Entry tolerance | Whether 0.5% is a strict upper limit |
| VCP contractions | Minimum number of contractions |
| VCP pivot | Exact algorithm for identifying the breakout high |
| VCP stop-loss | Priority between day low, bar low and contraction low |
| Maximum trade risk | Whether a 3% stop is a hard maximum |
| Failed setup | Exact invalidation criteria before entry |
| Re-entry | Whether stopped-out stocks can be traded again immediately |
| First three days | Exact handling of exceptional moves during that period |
| Pyramiding size | Percentage allocated to each additional entry |
| Pyramiding frequency | Maximum permitted additions |
| Maximum concentration | Maximum combined allocation in one stock after pyramiding |
| Stop adjustment | Exact level to which the previous stop is raised |
| Swing reference | Exact definition of the low used to measure a swing |
| Partial exits | Exact price levels and quantities |
| Trailing average | 5 EMA versus 5 SMA |
| Trailing exit | Intraday breach versus closing-price confirmation |
| Market index | Which index determines the market regime |
| Market breadth | Exact breadth calculations and thresholds |
| Portfolio risk | Maximum combined open-position risk |
| Sector exposure | Maximum exposure to correlated sectors |
| Monthly drawdown | Starting equity versus monthly peak equity |
| Trading costs | Slippage, brokerage and taxes |
| Event risk | Earnings, corporate announcements and overnight gaps |
| Performance | Verified win rate, expectancy, CAGR and historical drawdown |

These are not necessarily weaknesses in his personal trading. Many of them may be decisions he makes visually or through experience.

But they prevent someone from claiming to have replicated his exact system merely by converting the interview into code.

---

# 32. All numerical parameters in one place

This is the condensed reference sheet extracted from the interview.

| Parameter | Value |
|---|---|
| Trading universe | Small and mid caps |
| Minimum stock price | ₹30 |
| Minimum daily gain | > 3% |
| Relative volume | Approximately 3× |
| Minimum volume | 200,000 shares |
| Alternative three-month performance | ≥ 30% |
| Master watchlist | 100 stocks |
| Watchlist rebuild example | 40–50 damaged setups |
| Daily actionable watchlist | 5–6 stocks |
| Typical discovery-to-setup period | 1–2 months |
| Desired volume reduction | 80–90% |
| Main moving average | 20-period |
| Tight daily candles mentioned | Last 2–3 days |
| Primary timeframe | Daily |
| Secondary timeframe | 60-minute |
| Opening observation period | 3–5 minutes |
| Open-to-low tolerance | Approximately 0.5% |
| Entry execution tolerance | Approximately 0.5% |
| Earlier VCP contraction example | 7.28% |
| Later VCP contraction example | 2.2–2.5% |
| Typical stock stop-loss discussed | 2–3% |
| Initial non-interference period | 3 trading days |
| Typical losing trade duration | 1–2 days |
| Typical winning trade duration | 2–4 weeks |
| Extended holding period | Occasionally 2 months |
| Big winners per 10 trades | Approximately 2–3 |
| Average swing observation | 20–25% |
| Strong small/mid-cap move | 40–50% |
| Upper swing range | 50–60% |
| Exit preparation | Approximately 38% movement |
| Major profit booking | 40–50% movement |
| Major position reduction | 70–80% |
| Remaining runner | 20–30% |
| Shorter trailing moving average | 5-period |
| Remaining position exit | Around 60% movement |
| Typical simultaneous positions | 4–5 |
| Suggested allocation | 15–20% |
| His usual allocation | 20% |
| Higher concentrated allocation | 20–25% |
| Portfolio loss discussed per losing trade | 0.5–1% |
| Weak-market active capital | 20–40% of normal in his example |
| Losing-streak capital reduction | 50% in his example |
| Monthly loss budget | 5% in his example |
| Monthly risk reduction | At 2.5% loss |
| Monthly trading halt | At 5% loss |
| Alternative consecutive loss limit | 10 trades |
| Suggested short trading break | 2 weeks |
| Extended break after poor performance | 1–2 months |

---

# 33. What I believe is the real edge of his system

After going through the complete interview, I would not describe his system as merely a volume breakout strategy or a VCP strategy.

The entry setup is only one component.

His system combines seven separate ideas.

### 1. Early momentum discovery

Find stocks experiencing unusual buying activity before they become obvious entry opportunities.

### 2. Patient setup development

Wait weeks for those stocks to mature rather than chasing the initial excitement.

### 3. Volatility compression

Wait until the stock becomes tight enough to justify a small, structurally meaningful stop-loss.

### 4. Confirmation-based entry

Enter only when the stock begins demonstrating renewed strength through Strong Start or VCP 60.

### 5. Asymmetric trade management

Lose small when wrong, but give potentially exceptional winners enough time to develop.

### 6. Concentration and pyramiding

Allocate meaningful capital to high-quality opportunities and add to stocks that continue proving themselves.

### 7. Adaptive exposure and capital preservation

Reduce risk during unfavourable markets and losing streaks so that capital remains available when the market improves.

---

## The entire system in one paragraph

Manas Arora identifies strong small- and mid-cap stocks through exceptional upward trading volume, adds them to a limited watchlist and waits approximately one to two months for price and volume to contract near a rising 20-period moving average. Once the stock becomes sufficiently tight, he enters through either a Strong Start breakout or a 60-minute volatility contraction breakout, generally using a 2–3% structural stop-loss. He concentrates approximately 20% of capital in a position, avoids unnecessary interference during the first three days, adds to proven winners through independent new setups, raises earlier stop-losses to control portfolio risk and begins selling aggressively when the stock's underlying swing approaches 40–50%. He trails a smaller remaining position for an extended move, reduces exposure when market conditions deteriorate and employs account-level loss limits to preserve capital.

**The defining characteristic of his system is not finding stocks that can go up 50%. It is finding situations where he can participate in a potential 50% movement while initially risking only around 2–3% on the stock.**

Source: [Original interview](https://www.youtube.com/watch?v=jE-fFzyElEM) · [Full timestamped English transcript](./timestamped.txt)
