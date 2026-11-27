---
name: trader-scanner
description: >-
  Chart Scanner. Scans thousands of charts for setups: opening-range
  breakouts, flags, oversold bounces. Builds the list of NSE stocks you can
  day trade (the EQ series) from NSE's own equity list,
  runs a pre-market scan of daily closes (20-day closing-high breakout, bull
  flag, reclaimed the 20-day average, oversold, oversold bounce) and an
  intraday opening-range breakout scan on 5-minute bars, then writes
  trader/watchlist.json for trader-news and trader-entry. Free Yahoo data,
  bar by bar. Use when the user says "scan the market", "find me setups",
  "what is breaking out", "opening range breakouts", "scan for bull flags",
  "oversold stocks", "pre-market scan", "build my watchlist", "what should I
  look at today", or at the start of a trading day before /trader-news.
argument-hint: "[universe | daily | orb] [--at HH:MM]"
---

# trader-scanner

The Chart Scanner is the first step of a day trade. It reads thousands of
free charts and lists the ones that match a rule. That is all it does. A scan
is a list of charts that match a rule, not a list of stocks to buy, and a
setup on a chart is not a prediction. Most people who day trade lose money;
the scanner does not change that. It only saves you from flipping through
5,000 charts by hand.

`${CLAUDE_SKILL_DIR}` below is this skill's folder (where this SKILL.md lives).

```bash
python3 "${CLAUDE_SKILL_DIR}/scan.py" universe                       # -> trader/universe.txt
python3 "${CLAUDE_SKILL_DIR}/scan.py" universe --etf                 # -> trader/etf-list.txt (NSE ETFs)
python3 "${CLAUDE_SKILL_DIR}/scan.py" daily --universe trader/etf-list.txt   # scan the ETFs
python3 "${CLAUDE_SKILL_DIR}/scan.py" daily                          # before the open -> trader/watchlist.json
python3 "${CLAUDE_SKILL_DIR}/scan.py" daily --symbols TSLA,NVDA,AMD  # or --watchlist FILE, --limit 200
python3 "${CLAUDE_SKILL_DIR}/scan.py" orb                            # after 9:35 AM IST -> trader/watchlist.json
python3 "${CLAUDE_SKILL_DIR}/scan.py" orb --at 10:15                 # cut the clock at 10:15 AM IST
python3 "${CLAUDE_SKILL_DIR}/scan.py" orb --watchlist trader/watchlist.json --json
```

Flags: `--min-price 5` (rupees), `--min-value` (daily only: price times volume, default
₹10 crore, `0` turns it off), `--min-volume` in shares (off by default),
`--or-minutes 15`, `--max-confirm 200` (orb stage 2),
`--now "2026-10-19 10:15"` (IST) to pin the clock, `--offline PATH`
to read saved Yahoo files, `--no-write`, `--show N`, `--json`. Exit code 0
when the scan found something, 1 when it found nothing or could not run (the
reason is one plain line).

## What it reads and writes

| file | what |
| --- | --- |
| `trader/universe.txt` | written by `universe`: one `SYMBOL\|Name` a line, read by `daily` and `orb` |
| `trader/watchlist.json` | written by `daily` and `orb`: `mode`, `as_of`, `universe`, `scanned`, `failed`, `hits[]`. trader-news and trader-entry read `hits[].symbol` |
| `trader/config.json` | read by `orb`: `no_entries_after` (default 15:00) |

## The universe

`universe` downloads NSE's equity list, `EQUITY_L.csv` from
nsearchives.nseindia.com/content/equities, and keeps a row when:

1. Its series is EQ. BE and BZ are trade-for-trade: every trade there is
   delivered, so you cannot buy and sell them the same day.
2. Its symbol is 1 to 20 capital letters, digits, `&` or `-` (M&M,
   BAJAJ-AUTO, 3MINDIA).

Each one is written as its Yahoo ticker, `SYMBOL.NS|Name of company`. On the
Nov 20 2026 file this keeps 2,407 of 2,631 rows (191 BE and 33 BZ left out).
NSE's CDN refuses a user agent that holds a URL, so this one request goes out
without the project link. `universe` overwrites `trader/universe.txt`: keep a
hand-made list in another file and pass it with `--universe` or `--symbols`.

## ETFs

NSE's equity list holds no ETFs, and NSE publishes no plain ETF file.
`universe --etf` reads Groww's public instrument list
(growwapi-assets.groww.in/instruments/instrument.csv, about 22 MB, no key)
and keeps an NSE cash line when:

1. Its ISIN starts INF: an ETF is a mutual fund unit (a company's ISIN starts INE).
2. Its series is EQ (the MF series is mutual fund units, not ETFs).
3. It is not a liquid or debt fund (LIQUID, CASH, GILT, G-SEC, SDL, BOND,
   Bharat Bond BBETF...): cash parked in a fund barely moves, so no setup on
   it means anything.

On the Nov 25 2026 file this keeps 330 of 414 ETF lines (55 MF series, 29
liquid or debt). It writes `trader/etf-list.txt`, never `universe.txt`. Then
`daily --universe trader/etf-list.txt` and `orb --universe trader/etf-list.txt`
scan them like stocks. An index ETF moves less than a stock: its opening range
is often under 0.3 %, so its stop is close and the max order, not the max loss,
usually sets the size. Gold, silver and overseas ETFs follow markets that trade
overnight and can gap at 9:15. ETFs have no company news.

## The daily scan (before the open)

Yahoo's spark endpoint returns closes for 20 symbols a request, so 2,407
symbols take 121 requests. On Nov 20 2026 that took 75 seconds with the
polite pause (0.3 s). Liquidity comes from the spark meta: last price at
least `--min-price` and last session's traded value (price times volume) at
least `--min-value`, ₹10 crore by default. A rupee floor works across prices:
a share-count floor would drop ABB at ₹5,000 a share and keep a ₹10 penny
stock. On Nov 20, 667 of the 2,407 cleared it. Run it before the open or after
the close: today's daily bar is left out until the 3:30 PM close. During the
session Yahoo's volume is the day's so far, so each run outside market hours
saves every chart's full-session volume to `trader/state/daily-volume.json`,
and a run during the session uses those for the liquidity floor (it says so).
With nothing saved for the last session it falls back to the volume so far
and says that fewer charts pass.

Yahoo sometimes leaves a day's daily close out while its 5-minute bars are
there (326 NSE charts had no Nov 25 2026 close the next morning). Yahoo's
daily close is the close of the last 5-minute bar, so the scan fetches those
charts' 5-minute bars (20 a request) and fills the close from the 3:25 PM bar.
A chart without that bar stays stale and is left out, named in the output.

The setups are computed from daily closes only (spark has no highs or lows),
so they are close cousins of the reel's `refs/scan.py`, which used highs and
lows:

| setup | the rule on closes |
| --- | --- |
| `breakout_20d` | the last close is above every close of the 20 sessions before it |
| `bull_flag` | up more than 10 % over the 10 sessions before the last 5, then the last 5 closes inside a 5 % range |
| `reclaim_ma20` | the close before was under its 20-day average, the last close is above it |
| `oversold` | RSI 14 (Wilder) under 30 |
| `oversold_bounce` | RSI 14 was under 30 yesterday and today closed up |

A closing-high breakout fires more often than an intraday-high one (KO on
Oct 16 broke its 20-day closing high, not its 20-day intraday high). Hits are
listed most traded first (price times volume).

## The opening-range breakout scan (during the session)

The opening range is the first `--or-minutes` (15) of the session: the 9:15,
9:20 and 9:25 five-minute bars. A hit is the first completed 5-minute bar
to CLOSE above the range high, at that bar's close time.

1. Stage 1, every symbol: spark closes of today's 5-minute bars, 20 a
   request. A chart goes on only if a completed bar after the range closed at
   or above the highest close of the range. That is a necessary condition
   (the range high is at least every range close), so no breakout is lost.
2. Stage 2, each candidate: the v8 chart with real highs and lows, one
   request each. Range high = the highest high of the range bars, range low =
   the lowest low. On a strong morning most charts are candidates, so stage 2
   checks at most `--max-confirm` (200) of them, the most traded first (price
   times volume so far), and prints PARTIAL with the count it skipped.
   `--max-confirm 0` checks them all.

Timing, live on Tue Oct 20 2026 (a strong morning): 100 liquid names at
10:01 AM took 35 seconds (5 spark requests, 70 v8 charts, 51 of 91 usable
charts broke out). The whole US universe at 10:03 AM took about 4 minutes
(298 spark requests, then 200 v8 charts): 2,448 usable charts, 1,782
candidates, the 200 most traded checked, 119 of those broke out. NSE's 2,407
stocks take 121 spark requests, so stage 1 is about 40 % of that. For a fast answer, scan
the daily watchlist or a list of names you trade (`--watchlist`, `--symbols`).

A chart is usable only when every 5-minute bar from 9:15 to the cutoff is
there; a missing bar means a halt or a thin stock. Spark sometimes drops a
bar the v8 chart has (HDFCBANK.NS's 10:10 bar on Nov 27 2026, the bar it broke
out on), so a chart with a gap in stage 1 is re-read whole from v8, the most
traded first and within `--max-confirm`, and scanned when that one is whole;
the output says how many were re-read. Null closes are dropped,
a bar off the 5-minute grid (the live tick, like 10:43:07) is dropped, and a
bar counts only once it is complete (start + 5 minutes). Before 9:35 AM IST, on a
weekend or NSE holiday, after the 3:30 PM close, or after `no_entries_after`
(an expired setup) it prints one plain line and writes nothing. NSE has no
early closes.

## Data and limits

- Yahoo's chart and spark endpoints are free, unofficial and can lag. Bars are
  5-minute bars, bar by bar, never tick by tick. query2 first, query1 on a 429
  or 5xx, one retry after a 5-second wait on a 429.
- Partial results are said as partial: "Fetched 2,380 of 2,407 charts (27
  failed or had no data)". Never round a partial scan up to "the whole market".
- NSE trading hours (9:15 AM to 3:30 PM IST) and the NSE equity-segment
  trading holidays for 2026 (nseindia.com). NSE has no early closes.

## Steps

1. Once a week or so: `scan.py universe`.
2. Before the open: `scan.py daily`. Tell the user the counts (fetched,
   liquid, scanned, hits) and the top few by setup.
3. After 9:35 AM IST (10:00 is the classic): `scan.py orb`. Tell the user how
   many usable charts broke their range and when, and that a later hit is
   closer to the price now.
4. The user picks one chart. Hand it on: `/trader-news TICKER` (what is moving
   it), then `/trader-entry TICKER` (the entry bar by bar). Never pick for them.

## Example: the reel

Monday Oct 19 2026, scan at 10:00 AM IST over the reel's 234-ticker wall
(`tests/fixtures/trader-scanner/wall5m-2026-10-19.json.gz`, real Yahoo charts
moved onto the 9:15 IST session):

```
python3 scan.py orb --offline wall5m-2026-10-19.json.gz --now "2026-10-19 10:00" --min-price 0
Fetched 233 of 234 charts (1 failed or had no data); 231 usable; 95 candidates, 95 confirmed with real highs and lows.
42 of 231 charts closed above their opening-range high by 10:00 AM:
   9:35 AM  AMC         ₹2.97  range 2.90 to 2.96  +0.50% over
  ...
  10:00 AM  TSLA      ₹364.18  range 354.47 to 362.18  +0.55% over
```

The reel's wall had no price floor (AMC at ₹2.97 is one of the 42), hence
`--min-price 0`; with the default ₹5 floor it is 41. TSLA's range is the 9:15
to 9:25 bars, high 362.18, low 354.47; the 9:55 bar closed at 364.18, 0.55 %
over the high, at 10:00 AM. The user picks TSLA and Claude hands it to
`/trader-news TSLA`, then `/trader-entry TSLA`. The reel's wall is US charts
moved onto the NSE session; a live NSE scan lists tickers like ITC.NS.

The pre-market scan that morning (closes through Fri Oct 16, the reel's daily
charts) tags BLK, CI, XOM and HD a 20-day breakout, CCL a bull flag, F, JPM
and GE a reclaim of the 20-day average, and BAC, MS, RIVN and PLUG oversold,
as the reel did. On closes it also tags KO (breakout), RCL (flag) and PNC (an
oversold bounce).

## Rules

- Say what was scanned: how many symbols, how many charts came back, how many
  were usable, and the time of the data.
- Say "matched a rule", never "a buy", "a winner" or "a good trade".
- Never print a P&L, a return or a profit figure.
- A hit is stale once the price has moved on. Re-run before acting on it.

## What it never does

It never places, sizes or checks an order, never says which stock to buy,
never calls data real time, and never promises that a setup works.

## Safety

- Education and tooling, not financial advice. A PASS is a rules check, not a recommendation.
- Paper trading by default (`"paper": true`). Going live is the user's own decision, in their own config.
- Nothing in this pack places an order except trader-broker, and only when all three hold: trader-risk
  passed that exact order today, the user typed an explicit yes for that one order in the chat, and the
  user clicked Allow once on Claude's own card because the order tool is set to "Needs approval"
  (Customize > Connectors > tool permissions). Never set an order tool to "Always allow".
- No options, margin, short selling or leverage unless the config allows it and the user confirms.
- Broker keys live in environment variables or the Claude Desktop config, never in the chat.
