# Building a Defensible Peer Set

Use this at Stage 5, before any statement of the form "margins are high", "the stock is cheap", "returns are best in class" — every such claim is a comparison, and the peer set is its denominator.

A metric means nothing without its sector and the company's own history; the peer set makes the first half operational. Get it wrong and the answer inverts confidently, because the set decides whether metrics read as strength or weakness — and it is the easiest place to cheat unnoticed: drop two outperformers, a mediocre company becomes a compounder. Construct explicitly, normalise to one accounting basis, present ranks not absolutes, record exclusions and why.

## 1. What a true comparable is: the six axes

A peer is not "same sector". Its economics respond to the same drivers in roughly the same way, so a ratio difference evidences execution, not structure. Score every candidate on all six; failing two badly makes it context, not a peer.

| Axis | Check | Why |
|---|---|---|
| **End market** | Actual revenue mix, not GICS/NSE tag; what the customer buys, why they switch. Agrochemical- vs pharma-intermediate makers share a tag, almost no demand driver. | Tags mix distributors with manufacturers, marketplaces with retailers. Cyclicality, pricing power, working-capital rhythm come from the end market. |
| **Business model / value-chain position** | Manufacturer vs assembler vs distributor vs franchisor vs marketplace; owned vs asset-light; gross vs net revenue; integration. | Margin *levels* follow chain position: a 4% net-margin distributor and 25% brand owner can earn identical capital returns. Comparing margins ranks models, not businesses. |
| **Capital intensity** | Gross block/revenue, capex/revenue (5-yr), asset turnover, WC days; leases what the subject owns? | Hinge between margin and return — same ROCE, 3x margin gap from turnover. Differing >~2x, only ROCE/ROIC comparisons survive. |
| **Geography / regulatory regime** | Where revenue is earned (not listed); tariff/price-control, labour, tax, subsidies, revenue vs cost currency. | Domestic Indian formulations vs US-generics exporter: pricing, customer concentration, tax and margin/ROE gaps are largely regime, not skill. |
| **Scale** | Revenue and unit scale (plants, stores, installed base); largest/smallest revenue inside ~10x. | Scale buys procurement, fixed-cost absorption, distribution, cheaper capital. ₹500 crore vs ₹50,000 crore measures unbuyable advantages; small caps are noisier. |
| **Framework / fiscal calendar** | IFRS, EU-IFRS, US GAAP, Ind-AS, J-GAAP, PRC GAAP per ticker; year-end and exact TTM window. | Ratios differ by framework; Ind-AS is IFRS-converged with carve-outs, a third dialect. Unaligned, you rank policy and calendar luck (§6). |

**Scoring:** Pass/Partial/Fail per axis, grid in the comp sheet. Fail on end market, value-chain position or capital intensity excludes from core (unfixable). Framework/calendar fails are fixable — normalise (§6), keep. Scale fail: reference-only, never in a percentile.

## 2. Operating comps vs valuation comps: two different sets

Do not use one list for both jobs.

- **Operating comps** — "is this a good business, run well?" Driven by business-model similarity: end market, value-chain position, capital intensity. Listing and valuation are irrelevant; a PE-owned competitor filing public accounts, or an unlisted foreign subsidiary filing in India (MCA/ROC), is a valid operating comp with no share price.
- **Valuation comps** — "what should this trade at?" Adds comparable *growth*, *return on capital*, and *risk/liquidity/market regime*. Same business growing at 4% instead of 20%, or listed where multiples structurally halve, is an excellent operating comp and a terrible valuation comp.

The commonest error is importing one market's multiple onto another's peers. Indian mid-caps have traded at a persistent premium to global sector medians for long stretches — domestic liquidity, index flows, growth expectations, not accounting. Crossing markets, split the table by market and state the historical cross-market spread; never blend into one median and call the subject cheap or dear.

## 3. Sourcing the candidate list

Never from memory or one screener tab; triangulate ≥3 independent sources (ranked list with biases: sourcing detail file). Best first: (1) company's own disclosure — 10-K Item 1, Indian MD&A, above all the concall, where management naming a rival unprompted reveals who they lose deals to; (2) customer/channel evidence — same tenders, shelf, vendor list, RFP; (3) rating rationales (CRISIL/ICRA/CARE; Moody's/S&P/Fitch) with explicit peer tables; (4) CCI / DOJ-FTC relevant-market definitions, the most rigorously argued sets where they exist; (5) sell-side and screener tabs (screener.in, Trendlyne, Tijori; CapIQ/FinViz) as starting pool only; (6) GICS/NAICS/NIC/NSE-BSE indices to generate and check misses, never validate; (7) DRHP "Basis for Offer Price" / S-1 — issuer-chosen, flattery-biased; (8) compensation peer groups (DEF 14A) — mine names, they skew larger to justify pay; (9) EDGAR full-text for the subject named in rivals' risk factors.

**India:** many real competitors are unlisted; MCA/ROC filings are cheap, association volume/capacity data often covers them. Excluding them biases toward whoever chose to list. Note at least the unlisted market share. **Survivorship:** peer history includes acquired, delisted and bankrupt names; survivors-only history overstates sector stability and returns.

## 4. Sizing and tiering

**Target 5–10 core peers.** Below 4, percentiles are arithmetic theatre (with 3 peers the "75th percentile" is one company). Above ~12 you are admitting axis-failures and the median drifts to the sector tag.

| Tier | Definition | Use |
|---|---|---|
| **Core** | Passes all six axes, or fails only fixable ones (framework, calendar) and is normalised. | Generates percentiles, medians, the relative verdict. |
| **Adjacent** | Same end market, different value-chain position or materially different capital intensity. | Context and sanity checks; quote individually, never blend into the core median. |
| **Reference** | Global best-in-class in the same business, any market or scale. | "What does world-class look like?" — a ceiling, not a benchmark. |
| **Excluded** | Failed an axis unfixably, or data unusable. | Listed with the reason; part of the deliverable (§12). |

Fewer than 4 core after honest filtering: do not pad. Say so and shift weight to own-history benchmarking (§8). A thin honest set plus a deep own-history series beats a fat contaminated one.

## 5. Peer-set quality diagnostics

Run before conclusions; ranges indicative (vary by market/period; argued exception beats the band). Definitions: sourcing detail file.

| Metric | Healthy | Alarm |
|---|---|---|
| Core count | 5–10 | <4 noise; >12 tag drift |
| Size dispersion (largest÷smallest revenue) | ≤10x (≤5x pref.) | Scale masquerading as quality |
| Revenue-mix overlap (Ind-AS 108/ASC 280 segments) | ≥60% core | Different companies, shared label |
| Capital-intensity spread (gross block/revenue, max÷min) | ≤2–3x | Beyond: margins invalid, ROCE/ROIC only |
| Framework homogeneity | 100% post-normalisation; flag <70% before | Ranking measures policy |
| Period alignment (max TTM offset) | ≤1 quarter | Opposite sides of a commodity/rate move |
| Gross-margin CV (std÷mean) | <0.30–0.40 | High = cost-classification differences, a data alarm |
| Leave-one-out median | No removal moves it >~10–15% | Else conclusion is about one company |

## 6. Normalising before comparing anything

The skipped step that makes most comp tables wrong. One basis for all members, in ladder order, each adjustment recorded with its note reference — unsourced, it is indistinguishable from a fudge. Full ladder: normalisation detail file.

1. **Framework** per ticker (does the 20-F reconcile IFRS→GAAP?); 2. **consolidation** — minority share, EV grossed up for minorities, equity-accounted JVs, ESOP trusts; 3. **gross vs net revenue** (IFRS 15/ASC 606; marketplaces, travel, distribution, ad-tech, EPC; check take rate); 4. **leases** — IFRS 16 vs ASC 842, build both conventions (post-cash-rent; fully capitalised, ROU in capital employed), state which the table uses; 5. **capitalisation** — IAS 38 development vs US R&D expensing, software/interest/maintenance, baseline usually expense-all; 6. **cost classification** — depreciation/freight/R&D/SBC in COGS vs SG&A, nature vs function; rebuild at EBITDA/EBIT; 7. **LIFO** (US only) restated to FIFO via reserve net of tax; 8. **goodwill/PPA** — EBIT with and without acquired-intangible amortisation; 9. **one-offs symmetrically** — adjusted reconciled to statutory, recurrence counted, cumulative add-backs vs profit, gains stripped as rigorously as losses, mid-cycle for cyclicals; 10. **currency** — average P&L, closing balance sheet, per year, never spot on history; 11. **organic bridge** — FX/M&A/scope/extra week, 12-month anniversary; 12. **fiscal offset** — TTM rebuilt from quarters to one window, 53-week/stub flagged; 13. **tax** — holidays, SEZ, India's optional regime; pre-tax or normalised rate; 14. **share count** — diluted weighted average, split/bonus/rights-adjusted history, market cap over *all* classes; 15. **restatements/transitions** — IAS 8, Item 4.02, full vs modified retrospective, transition year marked on charts; 16. **provider definitions** — "debt" incl. leases? EPS basic/diluted/adjusted? Hand-verify top/bottom three hits; 17. **cash-flow classification** — interest/dividends, supply-chain finance flattering leverage and CFO.

**Proportionality:** adjust if it could move the ranked metric more than the gap to the peer median — 22% margin vs 21% median, a 400bp lease difference decides it; vs 8%, it does not. **Screen:** steps 1, 4, 6, 12 minimum. **Deep dive:** all 17, bridge shown.

## 7. Presenting: percentiles, not raw numbers

Present **position within the set**; raw tables invite column-sorting, the single-metric ranking this skill forbids.

1. Per metric: subject **percentile**, peer **median**, **IQR** — `ROCE 19.4% — 80th pctile (median 14.1%, IQR 11–17%)`.
2. State **direction** per metric (higher better ROCE; lower net debt/EBITDA, WC days); one inversion corrupts any composite.
3. Show **dispersion**: 80th percentile, IQR 11–17% is a real gap; spanning 18.5–19.6%, rounding.
4. <~6 peers: **rank of N** ("3rd of 6"), not percentile.
5. **Own-history percentile alongside** (5–10y distribution): best-in-class-but-decaying and worst-but-improving only surface in the two-axis view.
6. **Medians, not means**; no composite score without components and weights — composites hide margin-vs-turnover trade-offs.
7. **Absolutes too, secondarily:** 90th percentile of a 6%-ROIC industry vs 11% WACC is best of a value-destroying set. Cross-check relative verdicts against ROIC-vs-WACC.

## 8. When the company has no good peers

Peerless companies exist: sole licensees, unusual conglomerates, first-of-kind models, monopoly concessions. Do not invent a set; say so and substitute, in order:

1. **Own history, primary.** 10-year (min 5) series vs its own distribution (median, range, current percentile), split cycle vs structure by overlaying the driver (commodity price, rates, utilisation, book-to-bill). Low-end margin in a trough is normal; at a cycle peak, something structural broke. Adjust for standard transitions (§6, item 15).
2. **Cross-sector only via ROIC vs WACC** — the one unit-free comparison: earning more on invested capital than it costs? ROIC = NOPAT/invested capital; NOPAT = EBIT×(1−normalised tax); invested capital = debt + equity + lease liabilities − cash/non-operating assets (= net working capital + net fixed assets + capitalised intangibles), on §6 conventions. WACC: local risk-free (India 10-yr G-Sec, US 10-yr Treasury), market ERP, business beta, actual after-tax debt cost. Report spread + growth (negative spread + growth destroys value faster, in software, cement and shipping alike) and duration — years positive of ten, widening or narrowing. Never cross-sector: margin, turnover, WC days, EV/EBITDA, P/E, net debt/EBITDA, gross margin.
3. **Sub-segment peering** (Ind-AS 108/ASC 280), sum-of-the-parts with explicit holdco discount — nearly always beats a forced company comp.
4. **Analogue peering:** different product, same structure (high-retention subscription, toll annuity, franchised network). Labelled analogue, structural questions only, never multiples.
5. **Historical cases:** how the model played out elsewhere, what killed failures. Qualitative only, no imported numbers.

## 9. The traps

**Conglomerate contamination.** A diversified peer's ratios blend unlike businesses and drag the median to a mixture nobody operates. Use segment disclosure (unallocated costs/transfer pricing distort segment EBIT — state it) or Adjacent tier. Reverse: diversified subject vs focused peers.

**Size mismatch.** Beyond ~10x revenue you measure scale, both ways: large peers' procurement/distribution/funding edge; small peers' ratios flattered by one contract on a small base and an earlier growth curve. Cap dispersion, tier by size, compare unit economics (per store/tonne/MW/seat) where scale is the question.

**Chosen to flatter.** Most dangerous, invisible in output, usually by omission — strongest rival "not comparable", weakest "close enough". Fixes together: criteria written **before** seeing numbers; exclusion list with reasons; leave-one-out (§5); **adversarial test** — most hostile defensible set, does the verdict survive? If it flips between two defensible sets, report "depends on the comparison set", both shown. Inherited sets carry incentives: IPO lists (high price), compensation groups (large comparators), presentation charts (chosen to win).

**Misleading tags.** Built for indices, not analysis: payments/exchanges reclassified tech↔financials move the "sector median" unaided; "Consumer Discretionary" spans autos/luxury/restaurants, "Industrials" defence/staffing, "Diversified Financials" is no business model; consumption indices bundle staples with hotels and tobacco; companies self-select NAICS/exchange tags, sometimes toward higher multiples. Tags generate; six axes validate. One dropdown filter is not a peer set.

**Time-varying sets.** Verify comparability in *each* year of a multi-year median; a peer may have divested out of the business.

**Circular valuation.** Cheap vs peer median is nothing if the sector is expensive. Anchor one leg absolutely — reverse DCF, ROIC-vs-WACC, long-run multiple range.

## 10. Worked illustration: one company, three peer sets

Hypothetical; full detail in worked/sectors file. Subject: engineered components, ~₹4,000 crore, Ind-AS, March year-end, EBITDA margin 14%, ROCE 17%, EV/EBITDA 13x, owns plants, ~70% domestic.

- **A, sector tag** (two EPC conglomerates, a distributor, asset-light outsourcer): medians 9% / 14% / 22x → *compounder, unjustifiably cheap*. False: unlike models dragged operating medians down, faster growers the multiple up.
- **B, flattery by omission** (three ₹600–1,200 crore peers + loss-making turnaround; two real ₹5,000–7,000 crore rivals excluded): 10% / 11% → *category leader*.
- **C, defensible** (six manufacturers ₹2,000–9,000 crore, 4.5x dispersion, majority-domestic, one TTM, normalised: development expensed, freight reclassified, ROU in capital, recurring "restructuring" reversed, subject's asset-sale gain removed): medians 15.5% / 21% / 12x vs subject 13.2% / 15.5% / 13x → *2nd-lowest margin of 7, 6th of 7 ROCE, premium multiple, own-history ROCE 30th percentile, gap widening three years: share-losing operator at a full price.*

No reported number changed. Biggest swing: **who was in the set** — selection before precision. Normalisation still mattered at the margin: unnormalised, 14% vs 13.9% median read as parity, not deficit.

## 11. Sector translation

Six axes hold everywhere; some sectors' standard metrics are undefined or inverted — read `references/sectors/` first, full table in worked/sectors file. **Banks/NBFCs:** EBITDA/EV/net debt meaningless; loan-book mix, funding (never blend deposit- with wholesale-funded), NIM, cost-to-income, through-cycle credit cost, GNPA/coverage, capital adequacy; ECL (IFRS 9) vs CECL provisioning differs. **Insurers:** IFRS 17 broke the series; one regime/product mix, VNB margin, persistency, combined ratio, solvency. **REITs:** IAS 40 fair value vs US cost model kills EPS/P/E; FFO/AFFO, NAV, occupancy, WALE, cap rate, LTV. **Miners/E&P:** successful-efforts vs full-cost; AISC cost-curve, reserve life/grade, mid-cycle, never trailing P/E. **Utilities:** same regulatory regime only; RAB growth, allowed vs achieved RoE — cross-regime compares regulators. **Holdcos:** segment-peer, SOTP, discount vs other holdcos.

## 12. Documenting the set so it can be audited

The peer table is a deliverable, not scratch work. Include: (1) selection criteria written before selection — six axes with chosen thresholds (size band, revenue-mix overlap, geography); (2) inclusion table — ticker, exchange, revenue, framework, fiscal year-end, TTM window, Pass/Partial/Fail per axis; (3) exclusion list with reasons and the axis failed — the strongest defence against unconscious flattery; (4) adjustment log — every normalisation per company, note/filing reference and quantum, so a reader can get from reported to your number; (5) convention statement — lease convention, capitalisation baseline, currency-rate convention, tax normalisation, TTM window; (6) as-of date and source for every price and multiple; (7) sensitivity note — conclusion under the adversarial set (§9), or that it does not change, the strongest form of the relative claim. Undocumented, the table cannot be updated, audited or defended, and reintroduces single-metric ranking the moment anyone sorts a column.

## Checklist

- [ ] Criteria written **before** peer numbers; six-axis scores recorded; unfixable fails out of core.
- [ ] ≥3 sourcing routes; unlisted (MCA/ROC) and delisted/acquired considered.
- [ ] 5–10 core, dispersion ≤10x, tiers marked; operating ≠ valuation set, cross-market spreads stated.
- [ ] Diagnostics: overlap, capital-intensity spread, TTM ≤1Q apart, gross-margin CV, leave-one-out.
- [ ] Framework per ticker; one lease convention, ROU in capital; capitalisation baseline common.
- [ ] Gross/net revenue, minorities, cost classification checked; margins at EBITDA/EBIT.
- [ ] One-offs symmetric; currency average/closing; TTM rebuilt; transitions marked; provider definitions read, extremes hand-verified.
- [ ] Percentile/rank + median/IQR + direction; own-history percentile; absolutes and ROIC-vs-WACC.
- [ ] Adversarial set tested/disclosed; sector metrics where standard ratios undefined.
- [ ] Exclusions, adjustment log, conventions, as-of dates published; indicative ranges yield to peer/own-history evidence.

## Detail Files

- `~/workspace/custom-skills/stock-analysis/references/10-peer-set-detail-sourcing-diagnostics.md` — §3 ranked candidate sources, India unlisted/survivorship notes, §5 diagnostic definitions. Open with `muse.read` when building the candidate list or running quality diagnostics.
- `~/workspace/custom-skills/stock-analysis/references/10-peer-set-detail-normalisation.md` — §6 full 17-step adjustment ladder with consequences of skipping each step. Open with `muse.read` before normalising any peer set beyond Screen-mode minimums.
- `~/workspace/custom-skills/stock-analysis/references/10-peer-set-detail-worked-sectors.md` — §10 full three-peer-set hypothetical and §11 sector-translation table. Open with `muse.read` when illustrating peer-set sensitivity or peering banks, insurers, REITs, miners, utilities or holdcos.
