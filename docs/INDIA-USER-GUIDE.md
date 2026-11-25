# The Day Trader skill: user guide for the Indian market (NSE)

This guide covers everything you need to day trade NSE stocks with the 11
trader skills: setting up, the daily routine, each skill in detail, the files
they share, the rules they enforce and what they cannot do.

> **Not financial advice.** This is software that reads free public data and
> does arithmetic. It does not know your situation and cannot see the future.
> Most people who day trade lose money. You can lose money. Paper trade first,
> decide for yourself, and talk to a SEBI-registered adviser if you need advice.

---

## Contents

1. [The daily workflow at a glance](#1-the-daily-workflow-at-a-glance)
2. [One-time setup](#2-one-time-setup)
3. [The daily workflow, step by step](#3-the-daily-workflow-step-by-step)
4. [The skills in detail](#4-the-skills-in-detail)
5. [Your rules: trader/config.json](#5-your-rules-traderconfigjson)
6. [The files the skills share](#6-the-files-the-skills-share)
7. [NSE specifics: hours, holidays, tickers](#7-nse-specifics-hours-holidays-tickers)
8. [Placing the order with an Indian broker](#8-placing-the-order-with-an-indian-broker)
9. [What works in India and what does not (yet)](#9-what-works-in-india-and-what-does-not-yet)
10. [Troubleshooting](#10-troubleshooting)
11. [Glossary](#11-glossary)
12. [Fine print for Indian traders](#12-fine-print-for-indian-traders)

---

## 1. The daily workflow at a glance

All times are India time (IST). NSE's regular session runs from 9:15 AM to
3:30 PM, Monday to Friday, except trading holidays.

| Time (IST) | What you do | Say to Claude | What you get |
|---|---|---|---|
| **Weekly (e.g. Sunday)** | Refresh the list of tradeable NSE stocks | "Refresh the NSE universe" | `trader/universe.txt` (~2,400 EQ-series stocks) |
| **8:00 – 9:00** | Pre-market scan of yesterday's closes | `/trader-scanner` or "pre-market scan" | `trader/watchlist.json`: breakouts, flags, oversold charts |
| **8:30 – 9:10** | Narrow the list; read the news | "keep only the banks" · `/trader-news` | A shorter watchlist; headlines per stock |
| **9:00 – 9:15** | Pre-open session: watch, do nothing | "is the market open?" | The opening bell alert |
| **9:15 – 9:30** | The opening range forms. **Do not trade.** | | |
| **9:35 – 10:00** | Opening-range breakout scan | `/trader-scanner` (orb mode) | Which charts closed above their 15-minute range, and when |
| **9:45 – 15:00** | **Entry window.** Pick ONE chart and time the entry | `/trader-entry SBIN.NS` | WAITING / TRIGGERED / EXPIRED |
| **Right after a trigger** | Set the stop and the target | `/trader-exit` | `trader/plan.json` |
| | Replay the plan 10,000 times | `/trader-timemachine` | Odds + an honest verdict |
| | Size the position to your max loss | `/trader-budget` | `trader/orders.json` (one bracket order) |
| | Check it against your limits | `/trader-risk` | PASS or BLOCK, with the reason |
| | See the ticket; say yes or no | `/trader-broker` | A plain ticket; you place it with your broker (section 8) |
| | Set the alerts | `/trader-alerts` | Stop, target and "flat by 15:15" alerts |
| **While the trade is open** | Check alerts every few minutes | `/loop 5m /trader-alerts` | One line per alert that rang |
| **15:00** | No new entries after this | | trader-risk blocks late entries |
| **15:15** | **Flat by.** Close anything still open | "flatten my position" | A sell ticket |
| **15:30** | Market closes | | |
| **After 15:30** | Review the day; tomorrow's pre-market scan | `/trader-scanner` (daily) | Tomorrow's watchlist |

The chain, one trade:

```
scanner → news → entry → exit → timemachine → budget → risk → broker → alerts
 (what)   (why)  (when)  (out)   (odds)        (size)   (rules) (yes)   (watch)
```

Each skill reads what the one before it wrote in the `trader/` folder, so you
never copy numbers between steps.

---

## 2. One-time setup

### 2.1 Install

The skills live in this repository. To use them in any project:

```bash
cp -r trader-* ~/.claude/skills/
```

Or project-local: copy the `trader-*` folders into your project's
`.claude/skills/`. You need **Python 3.8 or newer**. Nothing to pip install;
everything is standard-library Python.

Check it works (offline, about a minute):

```bash
python3 -m unittest discover -s tests -v
```

### 2.2 Set your rules

Copy the example config and edit it, or just tell Claude your numbers ("my
budget is ₹2,00,000 and I want to risk at most ₹1,000 a trade") and it fills
the file for you.

```bash
cp trader-budget/config.example.json trader/config.json
```

**All money values are in rupees** (the money keys end in `_inr`). A config
from an older version with `_usd` key names still loads: those values are
read as rupees. A sensible starting point for a ₹5 lakh account:

```json
{
  "budget": 500000,
  "cash_buffer_pct": 10,
  "max_position_pct": 75,
  "max_order_inr": 100000,
  "min_order_inr": 5000,
  "max_loss_per_trade_inr": 5000,
  "max_daily_loss_inr": 15000,
  "max_trades_per_day": 3,
  "max_orders_per_day": 10,
  "min_reward_risk": 1.0,
  "require_stop": true,
  "no_entries_before": "09:45",
  "no_entries_after": "15:00",
  "flat_by": "15:15",
  "paper": true,
  "blocked": [],
  "allow_options": false,
  "allow_margin": false,
  "allow_short": false,
  "pdt_guard": false,
  "sec_user_agent": "Your Name you@example.com"
}
```

Every key is explained in [section 5](#5-your-rules-traderconfigjson).

A common rule of thumb is to risk no more than 1 % of the account on one
trade (₹5,000 on ₹5 lakh) and no more than 3 % in a day. These are your
numbers to choose, not a recommendation.

### 2.3 Build the NSE universe

```bash
python3 trader-scanner/scan.py universe
```

This downloads NSE's own equity list (`EQUITY_L.csv`) and keeps the **EQ
series** only, about 2,400 stocks. BE and BZ series stocks are
trade-for-trade (every trade must be delivered), so you cannot day trade
them, and they are left out. Re-run it once a week to pick up new listings.

### 2.4 Your own lists (optional)

Keep hand-made lists in their own files, one `SYMBOL.NS|Company name` a line,
for example `trader/my-list.txt` with the Nifty 50:

```
HDFCBANK.NS|HDFC Bank Ltd.
RELIANCE.NS|Reliance Industries Ltd.
SBIN.NS|State Bank of India
```

Then scan only that list: `scan.py daily --universe trader/my-list.txt`.
Never call your own file `universe.txt`: `scan.py universe` overwrites it.

**ETFs.** NSE's equity list has no ETFs. Build a separate ETF list once a week:

```bash
python3 trader-scanner/scan.py universe --etf
```

It writes `trader/etf-list.txt` (about 330 NSE ETFs: index, sector, gold,
silver, overseas; liquid, gilt and bond funds left out) and never touches
`universe.txt`. Scan it like stocks: `scan.py daily --universe trader/etf-list.txt`,
then `scan.py orb --universe trader/etf-list.txt` after 9:35. Every other skill
works on an ETF ticker (`NIFTYBEES.NS`) as it does on a stock. Things that differ:

- An index ETF moves far less than a stock. Its opening range is often under
  0.3 %, so the stop is close and the max order, not the max loss, sets the size.
- Stick to liquid ETFs (NIFTYBEES, BANKBEES, GOLDBEES, SILVERBEES, JUNIORBEES,
  CPSEETF). A thin ETF can trade well away from the value of what it holds (its iNAV).
- Gold, silver and overseas ETFs follow markets that trade overnight and can
  gap at 9:15.
- ETFs have no company news: the index, gold or the rupee moves them.

### 2.5 Keep the computer awake

The entry watch and the alerts run on your computer. A sleeping laptop pauses
them, and they catch up late when it wakes. During the session keep the lid
open and the Claude app running.

---

## 3. The daily workflow, step by step

This walks through one ordinary trading day.

### Step 0 · The night before or early morning: is tomorrow a trading day?

Ask "is the market open tomorrow?" or run:

```bash
python3 trader-alerts/alerts.py clock
```

It knows NSE's 2026 holidays (section 7.2) and works out IST itself, whatever
time zone your computer is set to.

### Step 1 · 8:00 – 9:00 AM: the pre-market scan

> "Run the pre-market scan" · `/trader-scanner`

```bash
python3 trader-scanner/scan.py daily
```

It reads the previous sessions' daily closes for every stock in
`trader/universe.txt` (121 requests, about 75 seconds) and keeps only the
liquid ones: a price of at least ₹5 and at least **₹10 crore traded** in the
last session. On a typical day about 650–800 of ~2,400 stocks clear that.

Then it tags five setups:

| Setup | The rule (on daily closes) | What it looks like |
|---|---|---|
| `breakout_20d` | Last close above every close of the 20 sessions before it | A fresh 20-day high |
| `bull_flag` | Up more than 10 % over 10 sessions, then 5 closes inside a 5 % range | A sharp move, then a tight pause |
| `reclaim_ma20` | Yesterday under its 20-day average, today above it | Recovered its average |
| `oversold` | RSI 14 under 30 | Sold off hard |
| `oversold_bounce` | RSI 14 under 30 yesterday, closed up today | Sold off, then a green day |

Hits are listed most traded first. A typical strong-market morning gives
hundreds of hits, which is too many to watch.

**Narrow it down.** Tell Claude what to keep, for example:

- "Keep only the oversold ones"
- "Keep only Nifty 50 stocks"
- "Keep the top 20 by traded value"

Claude backs up the full list before trimming it.

**Run it before the open or after the close.** During the session, volume is
the day's so far and today's daily bar is not counted until the 3:30 close.

### Step 2 · 8:30 – 9:10 AM: the news

> `/trader-news HDFCBANK.NS SBIN.NS` · "any news on my watchlist?"

```bash
python3 trader-news/news.py --tickers HDFCBANK.NS SBIN.NS --hours 24
```

It shows new headlines per stock (Yahoo Finance), in IST, tagged (earnings,
analyst, deal, legal, regulatory, macro...), each shown once. It also prints
how far each stock is from the previous close and marks anything 3 % or more
as **MOVING**.

**Important for India:** Yahoo's headline feed covers NSE stocks thinly, and
the SEC filings it reads do not apply to Indian companies. Before trading a
stock, also check:

- **NSE corporate announcements** (nseindia.com → Companies → Corporate
  Announcements): board meetings, results dates, dividends, block deals.
- **The results calendar.** A results announcement during market hours, or
  the night before, can gap a stock past any stop.
- **The F&O ban list**, if the stock is in F&O: a stock in the ban period
  often moves unusually.

A big move with no headline is worth a look on Moneycontrol or the exchange
site before you trust the chart.

### Step 3 · 9:00 – 9:15 AM: the pre-open session

NSE runs a pre-open call auction from 9:00 to 9:15 that sets the opening
price. The skills do not trade it. Set the opening bell alert if you like:

```bash
python3 trader-alerts/alerts.py add --opening-bell
```

### Step 4 · 9:15 – 9:30 AM: the opening range forms

The **opening range** is the high and low of the first 15 minutes: the 9:15,
9:20 and 9:25 five-minute bars. Nothing happens yet. The scanner and the
entry timer say "range still forming" until 9:30.

### Step 5 · 9:35 – 10:00 AM: the opening-range breakout scan

> `/trader-scanner` (after 9:35) · "what's breaking out?"

```bash
python3 trader-scanner/scan.py orb --watchlist trader/watchlist.json
```

A **hit** is the first completed 5-minute bar that **closes above** the
opening-range high. A wick above is not a hit. The scan lists each hit with
its time, price, the range and how far over the range it closed.

- Scanning just the watchlist takes seconds; the whole universe takes a few
  minutes (`scan.py orb` with no `--watchlist`).
- 10:00 AM is the classic time. Earlier hits are further from the price now.
- **The orb scan replaces `trader/watchlist.json`** with its own hits.
- After 15:00 (`no_entries_after`) it says the setup has expired.

### Step 6 · 9:45 AM – 3:00 PM: time the entry

> `/trader-entry SBIN.NS` · "watch SBIN and tell me when to get in"

**You pick the chart.** Claude never picks for you.

```bash
python3 trader-entry/entry.py check SBIN.NS            # one check now
python3 trader-entry/entry.py watch SBIN.NS --until 15:00   # bar by bar until it triggers
```

It answers in one line:

| Status | Meaning |
|---|---|
| `NOT OPEN YET` / `MARKET CLOSED` | Before 9:15, a weekend or a holiday |
| `RANGE FORMING` | Before 9:30: the opening range is not complete |
| `WAITING` | No bar has closed above the level yet; it says how far away |
| `TRIGGERED` | A bar closed above: the time and the price |
| `EXPIRED` | Past 15:00 without a trigger |
| `NO DATA` | Yahoo returned no bars (wrong ticker, halt, or a feed problem) |

Options:

- **A level instead of the range:** `--setup level --level 1180` (for example
  a 20-day high from the scanner).
- **Volume check:** `--min-volume-x 1.5` also needs the trigger bar's volume
  at 1.5× the range bars' average.
- **1-minute bars:** `--interval 1m`.

**No entries before 9:45**, even if a bar triggers at 9:35. It gives the
first, noisiest half hour time to settle.

If the trigger is more than one bar old when you see it, it says so: a late
entry is a different trade.

### Step 7 · Right after the trigger: the exit plan

> `/trader-exit` · "set my stop and target"

```bash
python3 trader-exit/exit.py plan --write
```

The stop and the target are set **before** you buy.

| Stop | Where it goes |
|---|---|
| `or-mid` (default) | The opening-range midpoint |
| `or-low` | The opening-range low: wider, so fewer shares |
| `price:1150` | Your price |
| `pct:1` | 1 % under the entry |
| `atr:1.5` | 1.5× the 14-bar average true range under the entry |

| Target | |
|---|---|
| `2R` (default) | Entry + 2 × the risk a share |
| `1R`, `1.5R` | One or one and a half times the risk |
| `price:1200` | Your price |

**R** is the risk a share: entry minus stop. A 2R target makes twice what the
stop loses, if it gets there.

It refuses a stop at or above the entry, a target at or below it, or a stop
so tight (under 0.05 % of the price) that normal wiggle would hit it.

### Step 8 · The Time Machine: what are the odds?

> `/trader-timemachine` · "run the time machine"

```bash
python3 trader-timemachine/timemachine.py run --until 15:15 --write
```

It rebuilds the rest of today 10,000 times from the stock's own 5-minute bars
over the last 60 days, and re-runs the same rule on every one of those real
sessions. You get:

- **Target first / stop first / neither** (still open at 15:15)
- The median price at 15:15 and the range 90 % of replays fall in
- The average R
- **The history:** how the same rule did on each real past session
- **One verdict line:** "Close to a coin flip", "Leans toward the target",
  "Strongly toward the stop" and so on

The verdict weighs the target's size: a 2R plan only needs the target first
in 1 of 3 decided replays to break even.

**Use `--until 15:15` on NSE.** Yahoo's NSE feed often leaves the 15:20 and
15:25 bars empty, so too few sessions reach 3:30. 15:15 is your flat-by time
anyway.

The seed (19 by default) makes every run repeatable. It is a simulation, not
a prediction: results days, halts and news can do things the last 60 days
never did.

### Step 9 · Size it

> `/trader-budget` · "how many shares?"

```bash
python3 trader-budget/size.py --write
```

The size is the **smallest** of four limits, and it tells you which one
decided:

| Limit | Shares |
|---|---|
| Max loss | `max_loss_per_trade_inr` ÷ risk a share |
| Position cap | budget × `max_position_pct` ÷ entry |
| Max order | `max_order_inr` ÷ entry |
| Cash | (budget − cash buffer) ÷ entry |

Worked example with the config above (₹5 lakh, ₹5,000 max loss): entry
₹1,170, stop ₹1,160 (₹10 risk a share).

| Limit | Math | Shares |
|---|---|---|
| Max loss | 5,000 ÷ 10 | 500 |
| Position cap | 3,75,000 ÷ 1,170 | 320 |
| Max order | 1,00,000 ÷ 1,170 | **85 (decides it)** |
| Cash | 4,50,000 ÷ 1,170 | 384 |

85 shares = ₹99,450. Loss at the stop: 85 × 10 = ₹850.

It writes one bracket order (buy, stop-loss, take-profit) to
`trader/orders.json`. It refuses, and writes nothing, if one share already
risks more than your max loss, the order is under the minimum, or the price
has run so far that reward:risk is under your minimum.

If the price has moved since the plan, refresh it first so the size uses the
higher price: `python3 trader-alerts/alerts.py quote SBIN.NS --write`.

### Step 10 · The risk check

> `/trader-risk` · "check my order"

```bash
python3 trader-risk/check.py
```

PASS or BLOCK, order by order, with the reason and the fix. It checks the
stop is there and on the right side, the loss at the stop, reward:risk,
today's total risk against the daily limit, trades per day, the entry window
(9:45 – 15:00, market open), order and position size, cash buffer, no
margin, no shorts, no options, the blocked list and duplicates. Full list in
[section 4.7](#47-trader-risk-risk-manager).

**A BLOCK is final for that order.** Change the order (fewer shares, a closer
stop, wait for the window) and check again, or skip the trade. Claude never
loosens a limit for you.

### Step 11 · The ticket and your yes

> `/trader-broker` · "show me the ticket"

```bash
python3 trader-broker/ticket.py show
```

It shows each order that passed as a plain ticket: buy N shares of X, the
stop-loss, the take-profit and the max loss at the stop. You reply yes or no
for that one order; your reply is recorded word for word.

**In India you place the order yourself** with your broker (Zerodha, Upstox,
Angel One, ICICIdirect...). See [section 8](#8-placing-the-order-with-an-indian-broker)
for how to enter the stop and target there. Then tell Claude the fill:

```bash
python3 trader-broker/ticket.py result --index 1 --status placed --filled-qty 85 --filled-price 1170.50
```

Recording the fill matters: trader-risk counts today's trades and today's
total risk from this log.

### Step 12 · While the trade is open: alerts

> `/trader-alerts` · "watch my trade"

```bash
python3 trader-alerts/alerts.py add --from-plan
```

This adds three alerts in one go: the **stop**, the **target** and **flat by
15:15**. Then check them every few minutes:

> `/loop 5m /trader-alerts`

Each alert rings once. An alert is information, never an order: when the stop
alert rings, your broker's stop order does the selling, not Claude. Free
quotes are delayed, and a price can pass a level between two checks.

Other alerts you can set any time:

```bash
python3 trader-alerts/alerts.py add --symbol RELIANCE.NS --below 1400
python3 trader-alerts/alerts.py add --symbol ITC.NS --pct 3          # 3 % from the previous close
python3 trader-alerts/alerts.py add --at 14:45 --label "review open trades"
```

### Step 13 · 3:15 PM: flat by the close

> "flatten my position" · "get me out"

Anything still open is closed by 15:15, win or lose. No overnight holds.

```bash
python3 trader-broker/ticket.py flatten --symbol SBIN.NS --qty 85
python3 trader-risk/check.py
python3 trader-broker/ticket.py show
```

A sell that only closes what you hold is **never** blocked by the day limits
or the entry window: getting out is always allowed.

In your broker, cancel the open stop-loss and target orders first, then sell
the shares. (If you used an intraday/MIS product, your broker will square it
off automatically near the close anyway, usually 3:15 – 3:25 PM, often with
a fee. Do not rely on that: flat by 15:15 is the plan.)

Record the exit:

```bash
python3 trader-broker/ticket.py fill --symbol SBIN.NS --side sell --qty 85 --price 1178.00
```

### Step 14 · After 3:30 PM: review and prepare

- `python3 trader-broker/ticket.py log`: every yes, placement and fill today.
- `python3 trader-risk/check.py --no-write` with an empty orders file shows
  how much of today's limits you used.
- Run tomorrow's pre-market scan now (`scan.py daily`) so the watchlist is
  ready in the morning.

### The rhythm, in short

1. **Scan** before the open, **narrow** the list, **read** the news.
2. Let the **range form** (9:15 – 9:30). Scan for **breakouts** at 10:00.
3. **Pick one.** Watch it bar by bar. When it triggers: **plan → replay →
   size → check → yes**.
4. **Alerts** while it runs. **Flat by 15:15.**
5. **At most three trades a day.** Stop for the day once the daily loss limit
   is used.

---

## 4. The skills in detail

### 4.1 trader-scanner · Chart Scanner

Finds charts that match a rule. A hit is a chart that matched a rule, never
"a buy".

| Command | What it does |
|---|---|
| `scan.py universe` | Rebuild `trader/universe.txt` from NSE's equity list |
| `scan.py universe --etf` | Build `trader/etf-list.txt`: NSE's ETFs (liquid and debt funds left out) |
| `scan.py daily --universe trader/etf-list.txt` | Scan the ETFs instead of stocks |
| `scan.py daily` | Pre-market setups on daily closes |
| `scan.py daily --universe trader/my-list.txt` | Only your list |
| `scan.py daily --symbols SBIN.NS,ITC.NS` | Only these |
| `scan.py orb` | Opening-range breakouts so far today, whole universe |
| `scan.py orb --watchlist trader/watchlist.json` | Only the watchlist (fast) |
| `scan.py orb --at 10:15` | Cut the clock at 10:15 |

Flags: `--min-price 5` (₹), `--min-value` (daily: traded value floor, default
₹10 crore, `0` = off), `--min-volume` (shares), `--or-minutes 15`,
`--max-confirm 200` (orb: how many candidates to confirm with real highs and
lows; `0` = all), `--show N`, `--json`, `--no-write`,
`--now "2026-11-23 10:00"` to replay a time.

**How the orb scan works:** stage 1 reads closes of today's 5-minute bars for
every symbol and keeps any whose close got above the range's highest close.
Stage 2 confirms each candidate with real highs and lows. On a strong morning
it confirms the 200 most traded and says PARTIAL with the count it skipped.

A chart only counts when every 5-minute bar from 9:15 is there. A missing
bar usually means a halt, a circuit lock or a thinly traded stock.

### 4.2 trader-news · News Monitor

| Command | What it does |
|---|---|
| `news.py` | Everything on the watchlist, the plan and the portfolio |
| `news.py --tickers SBIN.NS ITC.NS --hours 12` | These, the last 12 hours |
| `news.py --all` | Include items already shown |
| `news.py --move-pct 2` | Mark moves of 2 % or more as MOVING |
| `news.py --no-sec` | Skip SEC filings (they do not apply to NSE stocks) |
| `news.py --dry-run` | Look without marking items as seen |

Shows only what is new since the last check, newest first, in IST, each item
once. State is kept in `trader/state/news.json` for 30 days.

Headlines are leads, not facts: Claude opens and reads a story before
telling you something happened, and says so when a story is paywalled.

Run it on a schedule during the session: `/loop 15m /trader-news`.

### 4.3 trader-entry · Entry Timer

| Command | What it does |
|---|---|
| `entry.py check SBIN.NS` | Status now (opening-range breakout, 5-min bars) |
| `entry.py check SBIN.NS --write` | Also save `trader/entry.json` |
| `entry.py check SBIN.NS --setup level --level 1180` | A level you give |
| `entry.py watch SBIN.NS --until 15:00` | One line per closed bar; stops on the trigger |
| `entry.py watchlist` | Every hit in `trader/watchlist.json` |

The rules: only **closed** bars count; the trigger is the first bar that
**closes above** the level (a close exactly at the level is not above); one
trigger per setup per day; long side only.

### 4.4 trader-exit · Exit Planner

| Command | What it does |
|---|---|
| `exit.py plan` | From `trader/entry.json`: midpoint stop, 2R target |
| `exit.py plan --stop or-low --target 1.5R --write` | Your choice, saved |
| `exit.py plan --symbol SBIN.NS --entry 1170 --or-high 1168 --or-low 1150` | Plan by hand |
| `exit.py plan --entry 1172` | Plan ahead before a trigger |
| `exit.py show` | The current plan |

The stop rounds away from the entry (down) to the paisa; the target rounds
half up. Flat by defaults to 15:15. Rules: never move a stop further away
once the trade is on.

### 4.5 trader-timemachine · Time Machine

| Command | What it does |
|---|---|
| `timemachine.py run --until 15:15 --write` | 10,000 replays + history, saved |
| `timemachine.py run --replays 20000 --seed 7` | More replays, another seed |
| `timemachine.py run --symbol SBIN.NS --date 2026-11-23 --entry 1170 --stop 1160 --target 1190 --entry-time "10:00 AM"` | A plan given by hand |
| `timemachine.py chart --from` | An ASCII fan chart of the saved run |

It needs at least 20 full sessions in the last 60 days. A bar that touches
both the stop and the target counts as the stop. A gap through the stop
counts as −1R here; a real fill can be worse.

### 4.6 trader-budget · Budget Manager

| Command | What it does |
|---|---|
| `size.py` | Size from the plan and config |
| `size.py --write` | Write `trader/orders.json` |
| `size.py --limit --write` | A limit order at the plan's entry |
| `size.py --limit 1171.50` | A limit order at ₹1,171.50 |

Whole shares only. Sizes at the higher of the plan's entry and a fresh
(under 15 minutes old) price from `trader/prices.json`. Never shrinks a stop
to fit more shares.

### 4.7 trader-risk · Risk Manager

`check.py` (records verdicts), `check.py --no-write` (look only),
`check.py --json`.

| Check | Blocks an entry when |
|---|---|
| stop | No stop while `require_stop` is true, or a stop on the wrong side |
| loss | Shares × (entry − stop) over `max_loss_per_trade_inr` |
| reward:risk | (target − entry) ÷ (entry − stop) under `min_reward_risk` |
| daily loss | Today's max losses at the stops, plus this one, over `max_daily_loss_inr` |
| trades | `max_trades_per_day` entries already placed today |
| window | Before 9:45, after 15:00, or the market is closed |
| size | Under `min_order_inr` or over `max_order_inr` |
| position | The stock would be over `max_position_pct` of the account |
| cash | Would leave less than the cash buffer, or need margin |
| short | Selling more than you hold |
| asset | Options (unless allowed), crypto, a malformed ticker |
| blocked | The ticker is on your `blocked` list |
| duplicate | The same stock and side twice, or already placed today |
| daily limit | `max_orders_per_day` orders already placed today |
| format | A malformed order or bracket |

**Daily loss counts each entry's full max loss, win or lose.** Three trades
at ₹5,000 risk each use up a ₹15,000 day, even if two of them won.

Exits (sells that only reduce what you hold) are checked for format, asset
and shorts only. Everything else is a warning for an exit, never a BLOCK.

An edited order needs a new check: the broker step matches each order to its
verdict by fingerprint, and yesterday's PASS does not count today.

### 4.8 trader-broker · Order Executor

| Command | What it does |
|---|---|
| `ticket.py show` | Every ticket, READY or not |
| `ticket.py approve --index 1 --reply "yes"` | Record your yes, word for word |
| `ticket.py result --index 1 --status placed --filled-qty 85 --filled-price 1170.50` | Record the placement and fill |
| `ticket.py fill --symbol SBIN.NS --side sell --qty 85 --price 1190` | Record an exit fill |
| `ticket.py flatten --symbol SBIN.NS --qty 85` | Build the closing sell |
| `ticket.py log` | Today's log |

Only a ticket that passed trader-risk **today** is READY. One order per
question, never "yes to all". "Sure", "ok" or a yes that names a different
stock is not recorded as a yes.

`ticket.py` never talks to a broker. The automatic route (Alpaca) does not
trade NSE stocks; see section 8.

### 4.9 trader-alerts · Price Alerts

| Command | What it does |
|---|---|
| `alerts.py clock` | NSE open or closed, next open |
| `alerts.py add --from-plan` | Stop, target and flat-by alerts from the plan |
| `alerts.py add --opening-bell` | Rings when NSE opens |
| `alerts.py add --symbol X --stop P` / `--target P` | One level |
| `alerts.py add --symbol X --pct 3` | A 3 % move from the previous close |
| `alerts.py add --at 15:15 --label "flat by close" --before-close` | A time |
| `alerts.py check` | Ring what hit (exit 0 if something rang) |
| `alerts.py quote SBIN.NS --write` | Fetch a price into `trader/prices.json` |
| `alerts.py list` / `alerts.py reset ID` | See or re-arm alerts |

Alerts from a plan carry the plan's date, so yesterday's stop never rings
today.

### 4.10 trader-analyst · Earnings Analyst (US companies)

Reads reported numbers from SEC EDGAR: revenue, margins, EPS, quarter by
quarter. **It only works for companies that file with the SEC**, so not for
NSE-listed stocks. For Indian companies, read the quarterly results on NSE's
corporate filings page or the company's investor relations site. You can
paste a results press release or earnings call transcript into the chat and
ask Claude to sum up what changed.

### 4.11 trader-pelosi · Pelosi Tracker (US Congress)

Tracks stock trades by members of the US Congress. It has nothing to do with
Indian markets and is included because it ships with the pack.

---

## 5. Your rules: trader/config.json

All amounts are rupees. All times are IST.

| Key | Default | Meaning |
|---|---|---|
| `budget` | yours | The money this is for. Only money you can afford to lose |
| `cash_buffer_pct` | 10 | Always keep this % in cash |
| `max_position_pct` | 75 | Largest single position, % of budget |
| `max_order_inr` | yours | Largest single order, ₹ |
| `min_order_inr` | yours | Smallest order worth placing, ₹ |
| `max_loss_per_trade_inr` | yours | Most one trade may lose if the stop fills at the stop, ₹ |
| `max_daily_loss_inr` | yours | Total of today's max losses at the stops, ₹ |
| `max_trades_per_day` | 3 | New entries per day |
| `max_orders_per_day` | 10 | All orders per day |
| `min_reward_risk` | 1.0 | Target distance ÷ stop distance must be at least this |
| `require_stop` | true | No entry without a stop |
| `no_entries_before` | "09:45" | Earliest entry |
| `no_entries_after` | "15:00" | Latest entry |
| `flat_by` | "15:15" | Everything closed by this time |
| `fractional` | false | NSE has no fractional shares; keep false |
| `broker` | "alpaca" | See section 8 |
| `paper` | true | Paper trading. Keep it true until you have watched it work |
| `blocked` | [] | Tickers you never trade, e.g. `["YESBANK.NS"]` |
| `allow_options` / `allow_margin` / `allow_short` | false | Keep off |
| `pdt_guard` | false | A US rule; leave off in India |
| `sec_user_agent` | yours | "Your Name you@example.com"; only for the SEC tools |

---

## 6. The files the skills share

Everything lives in `trader/` in your project.

| File | Written by | Read by |
|---|---|---|
| `config.json` | you | every skill |
| `universe.txt` | scanner (`universe`) | scanner |
| `my-list.txt` (your own) | you | scanner (`--universe`) |
| `watchlist.json` | scanner | news, entry, scanner (`--watchlist`) |
| `entry.json` | entry | exit |
| `plan.json` | exit | timemachine, budget, alerts, news, broker |
| `timemachine.json` | timemachine | you |
| `orders.json` | budget, broker (`flatten`) | risk, broker |
| `prices.json` | alerts (`quote --write`) | budget, risk |
| `portfolio.json` | broker | budget, risk, news, alerts |
| `alerts.json` | alerts | alerts |
| `state/risk.json` | risk | broker |
| `state/broker.json` | broker | risk (today's trades and losses) |
| `state/news.json`, `state/alerts.json` | news, alerts | themselves (what was shown or rang) |

You can open and read every file; they are plain JSON or text.

---

## 7. NSE specifics: hours, holidays, tickers

### 7.1 Hours

| Session | Time (IST) |
|---|---|
| Pre-open call auction | 9:00 – 9:15 |
| Regular session | **9:15 – 15:30** |
| Opening range (this pack) | 9:15 – 9:30 |
| Entry window (this pack) | 9:45 – 15:00 |
| Flat by (this pack) | 15:15 |
| Closing session | 15:40 – 16:00 (not used) |

IST is UTC+5:30 all year, with no daylight saving. The tools work it out
themselves, whatever your computer's time zone. NSE has no early-close days.
The Diwali Muhurat evening session is not covered.

### 7.2 2026 trading holidays

Jan 15 (Maharashtra municipal elections), Jan 26 (Republic Day), Mar 3
(Holi), Mar 26 (Shri Ram Navami), Mar 31 (Shri Mahavir Jayanti), Apr 3 (Good
Friday), Apr 14 (Dr. Baba Saheb Ambedkar Jayanti), May 1 (Maharashtra Day),
May 28 (Bakri Id), Jun 26 (Muharram), Sep 14 (Ganesh Chaturthi), Oct 2
(Mahatma Gandhi Jayanti), Oct 20 (Dussehra), Nov 10 (Diwali-Balipratipada),
**Nov 24 (Prakash Gurpurb Sri Guru Nanak Dev)**, Dec 25 (Christmas).

NSE publishes the 2027 list in December. Until the tools are updated, they
say the holiday list for any other year is unknown. Check
nseindia.com → Resources → Exchange Communication → Holidays.

### 7.3 Tickers

The skills use Yahoo Finance tickers: the NSE symbol plus `.NS`.

| Company | Ticker |
|---|---|
| State Bank of India | `SBIN.NS` (not `SBI.NS`) |
| Reliance Industries | `RELIANCE.NS` |
| Mahindra & Mahindra | `M&M.NS` |
| Bajaj Auto | `BAJAJ-AUTO.NS` |
| 3M India | `3MINDIA.NS` |

If you are unsure of a symbol, search `trader/universe.txt`:

```bash
grep -i "state bank" trader/universe.txt
```

### 7.4 Series

Only **EQ** series stocks can be bought and sold the same day. BE and BZ
series (trade-for-trade) must be delivered, so the universe leaves them out.
A stock can move between series; rebuild the universe weekly.

### 7.5 Price bands (circuits)

NSE stocks have daily price bands (commonly 2 %, 5 %, 10 % or 20 %). A stock
locked at its upper or lower circuit may have no sellers or no buyers: your
stop may not fill at all until the lock breaks. Be very careful with stocks
near their band, and avoid small-caps in the 2 % and 5 % bands for day
trading.

### 7.6 Liquidity

The scanner's ₹10 crore traded-value floor keeps out the thinnest stocks, but
a stock just over it can still have wide spreads. Under about ₹100 a share,
the tick size and the spread can be a large part of a small stop.

---

## 8. Placing the order with an Indian broker

### 8.1 The situation today

`/trader-broker` was built for **Alpaca**, a US broker that does not trade
NSE stocks. In India, every step up to and including the ticket works, but
**you place the order yourself** in your broker's app or website. Claude does
not place Indian orders.

### 8.2 Turning the ticket into broker orders

The ticket gives you four numbers: **the stock, the quantity, the stop-loss
and the take-profit (target)**. Product type: choose **intraday (MIS)** if
you want the broker's automatic square-off as a safety net, or **CNC
(delivery)** if you want no automatic square-off. Either way, you close by
15:15.

Many Indian brokers no longer offer bracket orders for stocks, so you
usually build the bracket yourself:

1. **The buy:** a market order, or a limit order at the ticket's price, for
   the ticket's quantity.
2. **The stop-loss:** as soon as the buy fills, a sell **SL** (stop-loss
   limit) or **SL-M** (stop-loss market, where your broker still offers it)
   order at the stop price. With SL, set the limit a little below the
   trigger so it fills in a fast market.
3. **The target:** a sell limit order at the target price, **or** use your
   broker's **GTT OCO** (one-cancels-other) or cover order, if it has one,
   to hold both the stop and the target together.

If you place the stop and the target as two separate orders, **when one
fills, cancel the other at once**, or you could end up short.

Check your broker's help pages for which of these order types it offers and
how it handles them.

### 8.3 Tell Claude what happened

```bash
python3 trader-broker/ticket.py approve --index 1 --reply "yes"
python3 trader-broker/ticket.py result --index 1 --status placed --filled-qty 85 --filled-price 1170.50
python3 trader-broker/ticket.py fill --symbol SBIN.NS --side sell --qty 85 --price 1160
```

Or just say: "I bought 85 SBIN at 1,170.50" and "the stop filled at 1,160".
This keeps the daily-loss and trades-per-day limits accurate.

### 8.4 Paper trading first

Before risking real money, run the whole routine for a few weeks with
`"paper": true`: write down what you would have done and record "fills" at
the prices the alerts show. Several Indian brokers and websites also offer
paper trading or virtual-money platforms.

---

## 9. What works in India and what does not (yet)

| Skill | NSE status |
|---|---|
| Scanner | ✅ Full: NSE universe, EQ series, rupee liquidity floor, IST session |
| News | ⚠️ Partial: Yahoo headlines are thin for NSE; no NSE/BSE announcements; SEC filings do not apply |
| Entry | ✅ Full: 9:15 session, 9:45 – 15:00 window |
| Exit | ✅ Full: 15:15 flat-by |
| Time Machine | ✅ Full: use `--until 15:15` |
| Budget | ✅ Full: rupees, whole shares |
| Risk | ✅ Full: accepts `.NS` tickers, IST window, NSE holidays |
| Broker | ⚠️ Ticket and log only: no Indian broker connection; place orders yourself |
| Alerts | ✅ Full: NSE clock and 2026 holidays, Yahoo quotes |
| Analyst | ❌ US (SEC) companies only |
| Pelosi | ❌ US Congress only |

Other limits:

- **Long only.** No short selling (intraday shorts are possible on NSE, but
  this pack plans longs only).
- **No F&O.** No futures or options.
- **Free data, not real time.** Yahoo's endpoints are unofficial, can lag by
  a minute or more and can rate-limit you. Bars are 5-minute (or 1-minute),
  never tick by tick. Check prices against your broker before acting.
- **Holidays after 2026** need updating when NSE publishes the 2027 list.

---

## 10. Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `MARKET CLOSED` | Weekend or NSE holiday. `alerts.py clock` gives the next open |
| `RANGE FORMING` | Before 9:30. Wait for the 9:25 bar to close |
| The scan says "No setups" with only a few symbols | `trader/universe.txt` is short or stale: run `scan.py universe` |
| A ticker returns no data | Wrong symbol (e.g. `SBI.NS` instead of `SBIN.NS`), or it is not EQ series. Check `trader/universe.txt` |
| News shows an unrelated company | Yahoo matched a US ticker with the same letters (e.g. "SBI", a US fund). Ignore it |
| `no SEC CIK for X.NS` | Normal: Indian companies do not file with the SEC |
| Time Machine: too few full sessions | Use `--until 15:15` (the NSE feed often misses the last bars) |
| Budget refuses: zero shares | One share risks more than your max loss. Use a closer stop, or skip |
| Budget refuses: reward:risk too low | The price ran up since the plan. A late entry is a different trade |
| Risk: BLOCK window | Before 9:45 or after 15:00. Wait, or skip |
| Risk: BLOCK daily loss | Today's risk budget is used up. Stop for the day |
| Broker: NOT READY | The order changed or was not checked today. Run `/trader-risk` again |
| Alerts did not ring | The laptop slept, the app was closed, or the price passed the level between checks |
| Prices look stale | Yahoo lags or rate-limits. Wait a minute and retry, or check your broker |

---

## 11. Glossary

| Term | Meaning |
|---|---|
| **Opening range (OR)** | High and low of the first 15 minutes (9:15 – 9:30) |
| **ORB** | Opening-range breakout: a bar closing above the OR high |
| **Bar / candle** | One 5-minute (or 1-minute) period: open, high, low, close, volume |
| **Closed bar** | A bar whose 5 minutes are over. Only closed bars count |
| **R** | Risk a share: entry minus stop. A 2R target is twice that above the entry |
| **Reward:risk** | (Target − entry) ÷ (entry − stop) |
| **Stop-loss** | The price where the setup has failed and you get out |
| **Bracket** | A buy with an attached stop-loss and take-profit |
| **Flat by** | The time every position must be closed (15:15) |
| **RSI 14** | A 0–100 momentum gauge over 14 sessions; under 30 is "oversold" |
| **20-day average (MA20)** | The average of the last 20 closes |
| **ATR** | Average true range: the typical size of a bar |
| **EQ / BE / BZ** | NSE series. Only EQ can be day traded |
| **MIS / CNC** | Broker product types: intraday (auto square-off) / delivery |
| **SL / SL-M** | Stop-loss limit / stop-loss market orders |
| **GTT OCO** | Good-till-triggered, one-cancels-other: a stop and a target together |
| **Circuit / price band** | The daily limit on how far an NSE stock can move |
| **Seed** | The number that makes a Time Machine run repeatable |
| **Paper trading** | Practice trades with no real money |

---

## 12. Fine print for Indian traders

**Not financial advice.** The software reads public data and does
arithmetic. A scan hit is a chart that matched a rule. A PASS is a rules
check. A Time Machine verdict is a simulation. None of them is a
recommendation, and none of them promises a profit.

**Most day traders lose money.** SEBI's own studies of individual traders
have found that a large majority lose money in intraday trading. Size every
trade so a loss is one you can live with, and stop for the day at your daily
limit.

**No trade without your yes.** Nothing in this pack places an order on its
own. In India, you place every order yourself.

**A stop is a plan, not a guarantee.** A gap, a fast market or a circuit lock
can fill a stop well past its price, or not at all. The max loss shown is the
loss at the stop price.

**Costs.** Every intraday round trip pays brokerage, Securities Transaction
Tax (STT), exchange transaction charges, SEBI fees, stamp duty and GST. On a
small stop these can be a meaningful share of the expected move. The skills
do not include them: check your broker's charges calculator and factor them
into your stop and target.

**Taxes.** In India, intraday (non-delivery) equity trading is generally
treated as *speculative business income* and taxed at your slab rate, not as
short-term capital gains, and losses can only be set off against speculative
income. You may need to keep books and file ITR-3. Nothing here is tax
advice: talk to a chartered accountant.

**Margin and leverage.** Brokers offer intraday leverage on MIS orders. This
pack sizes from your own budget with `allow_margin: false`. Leverage
multiplies losses as well as gains.

**The data is free and unofficial.** Yahoo Finance's endpoints are not an
official NSE feed. They can lag, change or stop working. Your broker's price
is the one that fills.
