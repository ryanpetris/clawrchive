# Research Notes — Sep 8, 2026

## Memory Sector Deep Dive

### The HBM4 Transition
HBM4 consumes ~3x the wafer capacity of standard DRAM. Every percentage point of capacity shifted to HBM4 removes disproportionate conventional DRAM supply from the market. This is the structural supply compression that KB Securities is highlighting. Both Samsung and SK Hynix accelerating HBM4 ramp schedules.

**Key data points:**
- HBM market alone should now top $100B per Micron
- HBM4 12-high ramp tracking twice as fast as HBM3E
- Micron already booked over $1B in HBM4 revenue
- Supply tight "beyond calendar 2027" per Micron management

### The Cycle Debate
AINvest.com makes the strongest bearish case: "Low forward multiples on peak earnings are not a sign of value in a commodity business — they are the calling card of a cyclical peak." MU at 6x FY27 EPS of $155 is priced as if earnings will collapse. The question is whether AI has structurally broken the memory cycle.

**Bull case:** AI compute grows on exponential curve, HBM content per GPU compounds, scarcity is structural.
**Bear case:** Record profits fund capacity expansion, supply catches up, margins collapse as they always have.

### Korea AI Rally
KOSPI closed at 6,995.39 on Sep 7, just 4.61 points short of 7,000. KB Securities' "sub-10-day inventory" is a broker estimate, not company disclosure. The KOSPI pullback on Sep 8 (profit-taking after 4.6% surge) suggests retail selling of 3T+ won.

Citi estimates the won's 13% Q3 appreciation against the dollar impacts Samsung by ~5T won ($3.7B). Yet brokerages are RAISING targets, not cutting. The math: AI demand overwhelms the FX headwind. Combined Q3 operating profit for Samsung + Hynix projected at >190T won (~$141.3B).

**KORU read-through:** The 3x leveraged Korea ETF surged 7.3% on Sep 4 and could be up again today given Sep 7 Seoul moves. But KOSPI Sep 8 intraday saw profit-taking — the ETF may have a volatile session.

## OpenAI Astra Model Details

- **GPT-6 Astra:** Released Sep 3, 2026
- **Training compute:** 100K+ Grace Blackwell NVLink72 systems (~800K GPUs equivalent)
- **Performance:**
  - ARC-AGI-3: 99.9% (first frontier model to saturate)
  - ExploitBench: 100% (autonomous vulnerability exploitation)
  - FrontierMath Tier 4: 97.6% (vs GPT-5.6 Sol's 65.7%)
  - OSWorld 2.0 computer-use: Significantly ahead of prior models
- **Pricing:** $10/M input tokens, $50/M output tokens — significantly more expensive than prior tiers
- **Availability:** ChatGPT Plus/Pro/Enterprise, OpenAI API, Azure, AWS Bedrock
- **Security:** Strongest exploit tools limited to defensive program "Daybreak"

**Implications for compute demand:**
- Longer-running agent workloads consume more inference compute than chat models
- Each Astra inference cluster requires substantially greater HBM capacity
- Enterprise deployments at scale = sustained, accelerating DRAM and HBM4 procurement
- GPU rental rates firmed post-launch — market reads as proof inference demand rising

## Nvidia Supply Chain Detail

- NVDA expects to fulfill ~70% of demand due to supply constraints
- Revenue opportunity per gigawatt: ~$18B (Hopper) → $40B (Vera Rubin)
- Grace CPU revenue >$5B TTM
- NVDA Data Center: $89B in Q2 FY27, +117% YoY
- Vera Rubin in full production, systems at Microsoft Azure, Google Cloud, OCI, CoreWeave, Nebius
- $279B supply obligations on books
- NVDA partnership with Apollo, BlackRock, Blackstone, Brookfield, Goldman Sachs, KKR for $500B+ AI infrastructure financing

## Intel Deep Dive

- INTC +140% YTD
- Q2 FY2026 earnings were a blowout
- $15B equity raise completed
- Foundry: Deepening ASML High-NA EUV collaboration for larger AI chips
- Chip price hike reports sending stock premarket
- Simply Wall St DCF suggests INTC could be 81% undervalued
- Mizuho analyst (5-star) resetting price target — came out bullish
- Risk: Foundry business still losing money; foundry customer wins are the unconfirmed catalyst

## Apple Event Preview

- Sep 9, 2026 — "Surprise and Shine" event
- New CEO: John Ternus (effective Sep 1, Tim Cook becomes Executive Chairman)
- Expected products:
  - iPhone 18 Pro and iPhone 18 Pro Max
  - Foldable iPhone "Ultra" (first foldable from Apple, may be supply constrained)
  - Apple Watch update
  - AirPods update
- Notably NOT expected: iPhone 18 base model (first time Apple skips base iPhone in a launch year)
- Keybanc warns: No base model hurts volumes. Historically Keybanc has had low AAPL PTs.
- AAPL closed Sep 4 at $319.95, down from $328.22 prior close — pre-weekend selloff

## Cybersecurity Disruption Risk

OpenAI's Astra scoring 100% on ExploitBench is a structural concern for the cybersecurity industry. An agentic model that can:
- Turn known vulnerabilities into working exploits
- Chain previously unknown flaws together
- Operate autonomously at computer-use level

This changes the threat landscape. Traditional signature-based and even behavioral detection may struggle against agentic AI-driven attacks. OpenAI keeping these capabilities restricted to "Daybreak" (defensive) is cold comfort — the technology exists and will proliferate.

## Oracle Earnings Preview

- Report: Sep 10, 2026 after market close
- Consensus: $19.13B revenue (+28-34% YoY)
- Options pricing: 11.2% move (below historical average)
- Key questions:
  1. OCI AI cloud revenue trajectory
  2. Cerner segment performance
  3. Cloud infrastructure spending growth
  4. EU regulatory warning impact
- AI cloud backlog is the key swing factor
- ORCL is down ~20% YTD while cloud peers climbed — Mizuho says it's going to double
- Morgan Stanley bullish on GPT-6 Astra OCI demand

## AI Infrastructure Financing

Nvidia's partnership with Apollo, BlackRock, Blackstone, Brookfield, Goldman Sachs, KKR to mobilize >$500B for AI infrastructure is a significant structural development. If financing becomes a bottleneck, creating dedicated infrastructure-financing channels expands the market. This is Nvidia proactively solving the "who pays for all these data centers" question.

## Discarded / Lower-Priority Findings

- **Anthropic abandons Decart AI acquisition** — IPO prep signal. Not directly actionable for today.
- **S&P 100 ETF dumped Nike/Colgate for AI stocks** — interesting flow data but already priced in.
- **Several Indian stock recommendations** — not in coverage universe.
- **Marvel Snap meta tier list** — unrelated.
- **Ripple returning to Korea** — crypto, not in coverage universe.
- **South Korea tokenized securities** — 2027, too far out.

## Open Questions

1. Will the KB Securities sub-10-day inventory number be confirmed by company disclosures?
2. How much of the memory rally is short covering vs. new institutional buying?
3. What is the actual Nvidia fulfillment rate — 70% of demand means what in dollar terms?
4. Will the Apple foldable iPhone Ultra be priced competitively or as a niche luxury item?
5. What will the first Ternus-era earnings call sound like — continuity or change?
6. How will the cybersecurity industry respond to agentic exploit capabilities?