# LevelX — Auto Level Chart

Free trading chart analysis for Gold (XAUUSD), BTC, Ethereum, SOL and TRUMP.

Educational tool, not financial advice.

## Build specification

```text
LEVELX — DETAILED BUILD PROMPT

Build a complete, production-quality web app called "LevelX" (tagline: Auto Level Chart).
It is a FREE trading chart analysis tool for Gold (XAUUSD), BTC, Ethereum, SOL and TRUMP.
All UI text in simple English. Mobile-first, very user-friendly, minimal text, no clutter.
Design: premium clean trading-app look like TradingView/Binance, light AND dark theme toggle
(sun/moon button, choice remembered, default dark), big readable numbers, rounded cards.

PAGES (multi-page, bottom navigation on mobile):
1. Login / Sign up (free) — name + mobile/email + password (hashed, never plain text).
2. Home — symbol cards only: symbol, live price, ENTRY / WAIT / NO TRADE chip. Nothing else.
3. Chart — full TradingView-style chart (details below).
4. Signals — public track record: every signal saved with result TP hit / SL hit / expired,
   win rate, average R, losses shown honestly, results by setup-score band.
5. My Record — user's daily journal: login time, entries taken today, each entry
   (symbol, Long/Short, entry, SL, TP, result), win rate, best symbol.
6. Guide — short simple-English how-to.
7. Admin (owner only) — total users, active today, entries today, per-user daily record.

CHART (must feel exactly like TradingView):
- Symbol + timeframe top-left, OHLC legend, clean grid, right price axis with numbers,
  bottom time axis (PKT), crosshair with price/time labels, last-price line + tag,
  fullscreen button, candle-close countdown, LIVE dot.
- Live forming candle moves up/down with market (crypto via Binance public API, no key;
  Gold via a free source, show "Market Closed" on weekend with last price, no fake movement).
- One-finger drag pans horizontally AND vertically, pinch zoom around centre,
  mouse wheel zoom, double-tap reset, Center button. On-screen zoom/pan buttons as fallback.
- CRITICAL: every drawing is anchored in price+time coordinates. When panning/zooming,
  lines and boxes move/zoom WITH the candles and never leave their price. No snap-back.
- Volume indicator pane at bottom: green/red volume bars + MA line, on/off toggle,
  aligned with candles. Real volume only; hide/label honestly if a symbol has none.

AUTO DRAWINGS (on START, all labelled in writing, clean view default):
- Support / Resistance (strong vs weak, touch count)
- Swing High / Swing Low
- PDH / PDL (previous day high/low)
- Current Day High / Low
- Bullish / Bearish FVG zones (fresh vs mitigated)
- Bullish / Bearish Order Blocks
- Liquidity: Equal Highs (EQH) / Equal Lows (EQL), sweep detection
- Confluence "Strong Zone" when levels cluster, with test count
- Only nearest zones on chart by default; far zones in a list below / "Show All" toggle.
- Far zones must never compress the price scale. Labels never overlap candles unreadably.

LONG / SHORT (mandatory, always placed):
- Two big separate buttons above chart: LONG, SHORT, plus BOTH.
- LONG shows only the Long box, SHORT only the Short box, BOTH shows both in separate
  non-overlapping columns. Never stacked on top of each other.
- Boxes dark transparent so candles show through. Entry, SL, TP1, TP2, TP3, RR labelled.
- Verdict: big ENTRY or WAIT or NO TRADE. No forced entry: sideways market, RR below 1:2
  or high volatility = "No clean setup".
- Setup score 0-100 (trend, sweep, FVG, order block, confirmation) with breakdown,
  labelled as confluence, not a guarantee.
- "Why this trade?" card in simple English + invalidation level.
- Multi-timeframe confirmation strip (5m / 15m / 1H trend).
- Signals only on candle close, no repaint: a saved signal never shifts or disappears.
  Every signal gets a unique Signal ID.
- "I took this trade" button records the user's entry; outcome tracked TP/SL/open,
  manual close allowed. ENTRY alarm sound + browser notification on WAIT -> ENTRY.
- Risk calculator: balance + risk % -> suggested lot. Daily guard: max entries/losses warning.
- Session indicator (London/New York open-closed, PKT) + high-impact news warning (CPI/NFP/FOMC).
- One-tap copy of Entry/SL/TP for MT5. NO auto-trading, ever.

RULES:
- Free for now, no subscription/payment. Login only to count users and keep daily records.
- Disclaimer footer: "Educational tool, not financial advice." No profit guarantees.
- Fast: quick ENTRY/WAIT first, detail after. Works on phone and desktop.
- Verify before delivery: signup/login/logout, admin count, symbol switching redraws,
  pan/zoom anchoring (level line stays on its price), live BTC candle moving,
  Long-only / Short-only / Both views, light + dark theme, volume pane.

```
