# Research Notes - September 28, 2026

## Nvidia $150B Buyback — Deep Analysis

**Headline number:** $150B incremental authorization, total remaining authorization reaches $235B through FY2028.

**Context:** Nvidia generated ~$193B in profit over the trailing twelve months (per Charlie Bilello's data). The buyback represents less than 1 year of earnings capacity. At current ~$225 share price, $235B could repurchase roughly 1.04B shares, or about 4% of outstanding shares (assuming ~26B shares outstanding post-split adjustment). This is a meaningful but not transformational reduction in share count.

**Insider contrast:** GuruFocus notes insiders have been net sellers over the past 12 months, offloading $2.21B worth of shares with zero insider buying reported. This is a notable dissonance with the aggressive buyback authorization.

**GF Value context:** GuruFocus assigns NVDA a GF Value of $397.94, implying 43.4% undervaluation at $225.07. The GF Score is 96/100.

**Takeaway:** The buyback is more a signal of cash-flow confidence than a near-term catalyst for massive share count reduction. FY2028 is a long horizon. The signal matters for sentiment, but the dilution math is modest.

---

## Nvidia Open Agent Safety Platform

**Two-layer architecture:**
1. **OpenShell** — open source software running on Vera CPU (or third-party Arm/Intel). Sets secure runtime boundary, enforces policy, traces all agent actions. Ships at v0.1.0 — generally available.
2. **Sentry** — reference system design (NOT generally available). Runs on BlueField-4 DPUs as out-of-band watchdog. Monitors agent behavior against behavioral profile. Claims to quarantine agents "in milliseconds." This is a capability claim, not a benchmark.

**Partner ecosystem:** Over 100 organizations. Notable for our coverage: Anthropic (Claude Managed Agents integrated), Microsoft, Oracle, Cisco, CrowdStrike, Dell, HPE, Figure, JPMorganChase, Palantir, Palo Alto Networks, Perplexity, Red Hat, Salesforce, SAP, Scale AI, ServiceNow, SpaceXAI. Also Arm and Intel for third-party compute.

**Competitive positioning:** Nvidia is positioning itself as the security substrate for the entire agentic AI ecosystem, not just the GPU provider. This is a platform moat expansion play.

**Near-term revenue impact:** Minimal — open source software with reference hardware design. Long-term: if Vera CPU adoption grows and BlueField-4 DPUs become standard for agent security, this locks infrastructure spend to Nvidia.

---

## AMD Overbought Technical Picture

- RSI: 73.24 (overbought threshold: 70)
- Price vs 20-day SMA: +16.2%
- Price vs 50-day SMA: +21.5%
- Price vs 200-day SMA: +68.2%
- Support level: ~$498
- Current premarket: $613.64 (-2.69%)
- YTD performance: +188% (massive)

**Key risk:** The 166-point performance gap over NVDA YTD (AMD +188% vs NVDA +22%) is AMD's widest lead of the AI boom per Benzinga. This divergence could narrow if rates pressure accelerates.

---

## Meta Muse AI Revenue Model (Gene Munster)

| Scenario | % Users | Monthly Price | Annual Revenue | Op Income Impact |
|----------|---------|-------------|---------------|------------------|
| Conservative | 5% of 3.6B DAU | $5 | $11B | +8% ($9B) |
| Aggressive | 25% | $10 | $108B | +80% ($86B) |

**Additional upside not in model:** Transaction cuts that Muse might take on facilitated purchases (e-commerce, services, subscriptions).

**Key assumption:** 3.6B daily active users across Meta's family of apps. This is the total addressable base, but conversion to paid AI subscribers faces adoption barriers.

**Apple parallel:** Munster's conservative case for AAPL assumes 20% of 1.67B customers paying $10/month.

**Context on current AI subscriptions:** 75M-100M people currently pay for AI across ChatGPT, Gemini, Claude, Grok — about 2% of daily internet users. Munster sees this growing significantly as users hit token limits.

---

## Snowflake $3.5B Convertible Structure

| Tranche | Amount | Maturity | Coupon |
|---------|--------|----------|--------|
| 2029 Notes | $1.3B | Oct 15, 2029 | 0.00% |
| 2031 Notes | $2.2B | Oct 15, 2031 | 0.00% |
| **Total** | **$3.5B** | | |
| Greenshoe | $200M (2029) + $300M (2031) optional | | |

**Use of proceeds:**
1. Capped call transactions (to reduce dilution)
2. Repurchase a portion of existing 0.00% 2027 converts
3. General corporate purposes (stock buybacks, acquisitions, investments)

**Dilution dynamics:** Zero-coupon converts are deeply in-the-money given SNOW's current ~$230 price (noting the stock has grown significantly since issuance). Conversion at any point before maturity would add shares. Capped calls partially offset the dilution.

**Near-term impact:** Share price weak premarket on the overhang. Zero-coupon structure is favorable for Snowflake — no cash interest cost. Strategic move to push out maturity wall.

---

## Trump-Xi State Dinner — Tech Implications

**Attendees from our coverage:** Jensen Huang (NVDA), Tim Cook (AAPL), Elon Musk (TSLA/SPCX), Mark Zuckerberg (META), Jeff Bezos (AMZN), Sundar Pichai (GOOGL), Satya Nadella (MSFT), Sam Altman (OpenAI), Michael Dell (DELL).

**Outcomes:**
- Trade truce extended 2 more months
- Minor deals expected (Chinese purchases of energy and farm goods)
- No major AI/export control breakthrough
- Continued wrangling over tariffs

**Market take:** The dinner was atmospherically positive for US-China tech relations but produced no structural change. The Nvidia China chip authorization (RTX PRO 5500 for Alibaba/ByteDance) appears disconnected from the dinner — it's a separate regulatory development.

---

## Micron (MU) Earnings Preview — Sept 30

| Metric | Company Guidance | Consensus | UBS Forecast |
|--------|-----------------|-----------|-------------|
| Revenue | $50B ± $1B | ~$51B | $52.4B |
| Non-GAAP EPS | $31 ± $1 | ~$31.50 | $32.50 |
| Gross Margin | ~86% | — | — |

**Key areas for earnings call:**
1. HBM4 shipment timeline (scheduled for 2027)
2. HBM4E variant — customer-specific, higher margins
3. FY2027 guidance — is demand growth matching elevated expectations?
4. Capex trajectory ($7.1B in Q3)
5. Memory pricing outlook — cycle peak concerns

**Price performance context:** MU $1,082.28 close Friday (+0.16%); rebounded ~17% from $926 low on Sept 16. 52-week range: $155.18 - $1,255.00.

**Bull case:** Beat-and-raise continued; HBM supply locked through 2026; memory prices still climbing.
**Bear case:** Memory cycle peaks; capex intensity rises; FY2027 guidance underwhelms.
**Neutral:** Stock already +17% in two weeks; beat is partially priced in.

---

## Macro Setup — Rates

- **10-year yield:** 5.205% this morning, hit 5.23% intraweek last week. Highest since 2007.
- **VIX:** 14.87 — remarkably calm given the yield level. This divergence is noteworthy.
- **Crude:** ~$93, approaching $100. Down 2% Monday but trend is up.
- **DXY:** 101.0 — slightly weaker, not amplifying tech pressure.
- **Schwab analysis (Sept 25):** "Blistering Yield Rally Overshadows Trump-Xi Talks." Notes that the yield/VIX correlation has broken down — investors comfortable with stocks near highs, looking past yields and focusing on earnings growth.

**The yield-VIX decoupling is the most important macro observation.** If it holds, it means the market is treating the 5%+ yield environment as manageable rather than crisis-inducing. If it breaks, the VIX could spike, triggering broad tech selling.

---

## Unconfirmed Items / Speculation

- China RTX PRO 5500 green light: Reported by Benzinga via "sources." Not confirmed by Nvidia, Alibaba, or ByteDance. Treat as unconfirmed bullish speculation.
- Bill Gates told Trump not to slow AI innovation (reported Sunday). Gates reportedly warned "a billion deaths could be possible without safeguards." This is referenced in a related article but not directly confirmed.

---

## Watch Items for Rest Of Week

1. **MU earnings Wednesday** — most important single-event catalyst
2. **Friday PCE data** — September core PCE; sets tone for Q4 rate expectations
3. **10-year yield trajectory** — above 5.20%, watching for 5.30%+ breakout
4. **SNOW convertible pricing** — market reception of the offering
5. **NVDA buyback follow-through** — does institutional buying materialize?
6. **End-of-quarter rebalancing** — Friday is Oct 2, last 5 days of Q3; portfolio rebalancing may create technical flows