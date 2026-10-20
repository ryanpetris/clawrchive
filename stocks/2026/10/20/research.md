# Research Notes — Tech Stock Daily Briefing, October 20, 2026

Dense research notes, extra context, discarded/lower-priority findings, and uncertainty notes. See [details.md](details.md) for the briefing, [sources.md](sources.md) for full source text.

## Calendar Context

- **Today (Tue Oct 20, 2026):** Regular U.S. trading day. No early close. Market week (Sun Oct 18 – Sat Oct 24) has five trading days: Mon Oct 19 - Fri Oct 23.
- **Remaining trading days this week:** Wed Oct 21, Thu Oct 22, Fri Oct 23. Final market day of the week: **Fri Oct 23**.
- **Next trading day after today:** Wed Oct 21.
- **Next week (Sun Oct 25 – Sat Oct 31):** Trading days Mon Oct 26 - Fri Oct 30 (per Alpaca calendar; no U.S. holidays that week; Halloween is a normal trading day).
- **Verified via Alpaca market calendar:** Oct 19, 20, 21, 22, 23, 26, 27, 28, 29, 30 all list standard 09:30-16:00 sessions. No full holidays or early closes between now and Oct 31.
- **Settlement-day note:** Trading day Oct 23 settles Oct 26 (T+1); not market-relevant for this briefing.

## Premarket Data Points (multiple sources, slight variance)

- Nasdaq 100 futures: -0.5% (invezz: -150 pts, -0.5%; investrade: -147.50 to 29,574, -0.5%)
- S&P 500 futures: -0.09% to -0.14% (beinsure: -0.09%; investrade: -10.25, -0.14%)
- Dow futures: +0.14% to +0.19% (+72 to +99 pts)
- VXX +1.6% (stockmarketwatch)
- SOXX -1%+, SOXL -4%+ premarket (Yahoo Finance)
- 10Y: 5.12% (investrade, down 2 bps on the day but still above 5%); chartmill reported 5.14% Monday
- WTI: $100.60-108.15 depending on contract (Nov WTI +4.33% to $108.15 per investrade; other sources cite WTI ~$100+); Brent $111.25 (+1.56%)
- Gold -$26.70 to $4,133.40; EUR/USD 1.1211; USD/JPY 158.13

## Key Data Points for Watchlist Names (from Alpaca snapshots, Monday Oct 19 close)

| Ticker | Mon Close | Prev Close | Move |
|---|---|---|---|
| NVDA | 217.085 | 214.125 | +1.4% |
| AMD | 537.82 | 528.77 | +1.7% |
| INTC | 92.01 | 89.77 | +2.5% |
| AVGO | 334.65 | 328.69 | +1.8% |
| MU | 904.68 | 878.78 | +2.9% |
| TSM | 420.20 | 412.51 | +1.9% |
| QQQ | 718.31 | 709.82 | +1.2% |
| SMH | 548.35 | 539.84 | +1.6% |

Premarket (Alpaca late prints Tue ~12:16 UTC): QQQ 713.41 (vs 718.31 close), SMH 539.40, AVGO 332.04, INTC 90.08 — consistent with the -0.5% Nasdaq futures read and semis giving back Monday's gains.

**Alpaca quote caveat:** The latestQuote bid/ask fields for these symbols show very wide, apparently stale spreads (e.g., NVDA bid 207.19/ask 229.1; MU bid 867.35/ask 960.75). These look like circuit-breaker or auction-state artifacts from Monday's close; I used the daily bars and latest trades for actual reference prices instead. Note this in any future run — don't rely on the bid/ask columns from snapshots for premarket reads.

## Earnings Consensus (as reported by financial press; treat as consensus, not guarantees)

- **NFLX:** EPS $0.82-0.85 (tradingkey); stock -25% YTD; layoffs of 6% announced Oct 14; C-suite shakeup (Peter Rice in, Bela Bajaria out per thewrap/deadline). Options imply ±7.3% move. Revenue growth set to slow; watch Q4 guide.
- **SPCX:** Revenue ~$12.9B, EPS $0.14 (TipRanks); options imply ±7.8%. Second quarterly report since June IPO. Reuters reported a ~$40B financing package (~$10B bank loans + ~$30B IG debt) to buy Nvidia chips, Apollo likely to lead. RBC sees >50% upside; Deutsche Bank also weighing in. Lockup releases approaching.
- **META:** EPS ~$6.60, revenue ~$63.3B (tastylive); ~$10B legal charge; 2027 capex the key variable; Muse AI app 10.4M downloads since Sept 8 but retention trails ChatGPT (BNP via Benzinga, from Oct 19 briefing); options imply ~12% move. Morgan Stanley raised PT (details in details.md). Stock defended $694.88 Fibonacci support.
- **TSLA:** EPS ~$0.43-0.45 (Benzinga: $0.43; tradingkey context); prior-year $0.50. Q3 deliveries 486,532, +5.3% vs est (Seeking Alpha). Focus: auto GM ex-credits, China demand weakening, Cybercab/robotaxi, FSD, Optimus, SpaceX merger buzz (unconfirmed). Options imply ~7.4% move (Investopedia).
- **LRCX:** Q1 FY27 EPS $2.18 est (Reuters via TradingView); company guided EBIT $2.96-3.12B, GM 51-53% on Jul 29. Deutsche raised PT citing strong AI/DRAM spending. Reports Wed AMC.
- **TXN:** Reports Q3 Wed AMC; analog/industrial rebound narrative; little changed premarket Mon (ad-hoc news).
- **INTC:** Q3 Oct 29; est EPS $0.40 (up from $0.23), rev $16.50B (TipRanks).
- **AMD:** Q3 Nov 3; est EPS $1.94, rev $13.08B (TipRanks).
- **AMZN:** Q3 Oct 29; Morgan Stanley expects AWS to grow ~47% in 2027.

## Lower-Priority / Discarded Findings (kept for the record)

- **Disc Medicine (IRON) +30%** on APOLLO Phase 3 bitopertin webcast — biotech, out of scope. (investrade)
- **OpenWeave/OPNW +20.7% Mon** on a non-binding tokenized financing term sheet with Meridian ($1B, distributed AI compute using Tesla Powerwall) — speculative micro-cap, out of scope. (Benzinga)
- **Bitcoin <$81,500** — crypto correlates with risk sentiment; relevant only as a risk-appetite tell. (invezz)
- **Goldman copper forecast** ($14,700/t end-2026) — bullish for materials tied to grid/data-center buildout; tangential to tech but included in analyst table. (Investrade)
- **Samsung chip concerns (Asia)** — memory read-through; Samsung fell earlier in the week on weak memory outlook; CXMT (China) fell ~8% Monday despite an 8x revenue forecast (from Oct 19 notes). SK Hynix rebounded Monday on Chey Tae-won AI demand comments.
- **UPS/Amazon logistics** — UPS yields 6.7% after "firing Amazon" (Yahoo) — consumer/logistics, out of scope.
- **Netflix stock price ~$70** (tradingkey says rebounded above $70; another piece said $80 breakout question) — the stock is down ~25% YTD and trading in the $70s; strike prices suggest substantial YTD decline. Conflicting levels across sources; didn't put an exact price in details.md.

## Uncertainty / Data Gaps

- **Nvidia China orders:** Reuters-sourced, not company-confirmed. "5-10% supply" figure also per Reuters. Labeled unconfirmed in details.md.
- **SpaceX $40B financing:** Reuters-sourced, not company-confirmed; watch the earnings call for confirmation.
- **Meta/TSLA options implied moves:** from tastylive/investopedia respectively; approximate.
- **10Y yield:** 5.12% (investrade, premarket) vs 5.14% (chartmill, Monday close context); both above 5% — direction (rising) is the reliable signal, exact level varies by source/time.
- **Fed October hike probability:** ~15% per one Benzinga/FedWatch read on Monday; a December hike is "broadly expected" (Forbes). Both are point-in-time market-implied probabilities.
- **Microsoft/Alphabet earnings dates:** Not confirmed for the week of Oct 26-30 from gathered sources; flagged in details.md to verify. Microsoft and Alphabet typically report late Oct; treat specific dates as unconfirmed.
- **DAO/SPCX merger chatter:** "Tesla merger buzz" referenced by stocktwits/stockstory headlines; unconfirmed rumor — excluded from details except a mention in the RBC note row and TSLA catalyst column context. Not treated as a fact.

## Watch Items For Next Runs

1. **Micron Taiwan strike** — scheduled Thu Oct 22. Watch mediation outcome; any production impact statements; SK Hynix/SNDK read-throughs. Taiwan president publicly urging negotiation is a new development.
2. **NFLX/SPCX results** tonight — the immediate catalyst for Wed's tape.
3. **META/TESLA Wed PM** — the week's pivotal prints; watch META 2027 capex commentary (the AI-spending debate's biggest lever), TSLA auto margins.
4. **LRCX/TXN Wed PM** — WFE + analog recovery tell for semis.
5. **Oil/Brent >$110** — escalation headlines (Houthis, Hormuz, Iran cable threats) vs. any de-escalation; direct driver of yields and tech multiples.
6. **10Y >5.2%** — the level flagged since the Oct 19 briefing as the trouble line.
7. **FOMC Oct 27-28** — no presser month (per typical schedule; verify), decision Oct 28 ~2 PM ET; December hike expectations.
8. **Apple Oct 28 "Pro and Tell"** — first touchscreen MacBook Pro; consumer hardware catalyst.
9. **Intel Q3 Oct 29** — earnings with new foundry customer (Tesla 14A) narrative.
10. **Amazon Q3 Oct 29** — AWS growth, AI monetization, post-top-pick expectations.
11. **CoreWeave credit spreads** — bond yields near 15%; the market's AI-financing thermometer.
12. **HP/PC memory price pressure** — HP's SEC disclosure that global PC shipments shrink through 2027 on memory prices; watch Dell/SMCI margin commentary.