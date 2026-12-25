# Return on capital, DuPont decomposition and the arithmetic of compounding

Use this at Stage 4 with clean financials: how much does the company earn on the money tied up in it, is that above its cost of capital, and will the next rupee invested earn what the last did? Margin says what is kept per rupee or dollar of sales; return on capital says what is earned on the money required to make that sale, and only the second compounds. At 35% on capital, 10% growth takes a quarter of profit and the rest goes to owners; at 11%, almost everything must be ploughed back for the same growth. That separates a compounding machine from a treadmill, invisible on the income statement.

Ranges are indicative only — sector, capital intensity, accounting, rates and local cost of capital move them. 12% ROIC is excellent for a regulated utility, roughly value-neutral for an Indian manufacturer at 12–13% WACC, poor for asset-light software. Peers and the company's own 5–10 year record override every band; quote a band only with what the peer set actually earns.

## 0. Sector gate — where this arithmetic breaks

Run first; here standard ratios are undefined, inverted, or measure the wrong thing.

| Sector | Use instead |
|---|---|
| Banks — debt is raw material; invested capital, NOPAT, EV, ROIC meaningless; 8–15× assets/equity normal | ROA 1.0–1.8% and ROE 12–18% with CET1/CAR, NIM, cost-to-income, credit cost, RoRWA — `sectors/banks.md` |
| NBFCs/HFCs — leverage is the product | Lender DuPont: ROA = NIM + fees − opex − credit cost, × multiplier; leverage vs regulatory ceiling — `sectors/nbfc.md` |
| Insurers — new-business strain depresses ROE when writing profitable growth; capital vs float meaningless | Life ROEV, VNB margin, variances; general combined ratio, ROE ex-investment gains — `sectors/insurance.md` |
| REITs/InvITs — fair-valued assets are the business; ROIC collapses to cap rate | AFFO/NOI yield, cap rate vs debt cost, LTV — `sectors/realestate-reit.md` |
| Miners, commodity, refiners — spot ROCE procyclical nonsense | Mid-cycle-price ROCE, return per tonne, all-in sustaining cost — `sectors/metals-mining.md` |
| Regulated utilities — return set by regulator (India CERC/SERC allowed RoE; US rate cases) | Allowed vs achieved RoE, regulated asset base growth, regulatory assets/under-recoveries — `sectors/utilities-power.md` |
| Holdcos/conglomerates — consolidated ROIC blends unrelated businesses | Segment returns (§7), sum-of-the-parts — `sectors/holdco-assetmgr.md` |
| Negative invested capital (exchanges, subscription, ticketing, quick commerce, platforms) — float/payables fund it, ROIC infinite or nonsensically negative | Say so: a strength, not a data error. ROE, tangible return with stated floor, cash per unit of fixed capital |
| Loss-making/early-stage — negative NOPAT, ratios uninterpretable | Unit economics, contribution, cohort payback, path to positive ROIC — `13-situations.md` |
| Airlines, shipping, retail, hotels — leases distort capital and EBIT by regime | Lease-adjusted invested capital always; EV/EBITDAR on capitalised base |

## 1. Why a 20% margin can beat a 30% margin

```
ROE  = Net margin × Asset turnover × Equity multiplier
ROIC ≈ NOPAT margin × Capital turnover  (NOPAT/Sales × Sales/Invested capital)
```

Margin is one of three terms. A distributor at 4% NOPAT margin × 5.0× turnover and a branded manufacturer at 20% × 1.0× both earn 20% ROIC. Ranking can invert: 6% EBIT margin × 4.0× = 18% after 25% tax, versus 25% × 0.5× = 9.4%; against 12% WACC the low-margin business compounds (+6 points) while the high-margin one destroys value (−2.6). **Margin is a ratio to sales; shareholders own capital, not sales.** Likewise 18% ROE from 12% × 1.2× × 1.25× leverage is self-funding, while 18% from 9% × 0.5× × 4.0× needs continuous credit and mean-reverts in a downturn — never compare headline ROEs undecomposed. Margin position within sector beats margin level (20% in distribution is an outlier, 30% in enterprise software unremarkable; `10-peer-set.md`), and growth is only valuable above cost of capital: sub-WACC growth destroys value while sales, EBITDA and often EPS rise. Illustrations: turnover detail.

## 2. Which metric, and building it honestly

Use at least three — ROCE or ROIC (economics), ROE (equity view), CROIC (reality check); where they diverge is where the analysis lives. All eleven definitions/ranges are in the metrics detail file. Load-bearing distinctions: **ROE** (attributable profit ÷ average equity, minority excluded both sides; India >15% good, >20% strong, sustained >25% rare without leverage) is contaminated by leverage, buybacks, one-offs. **ROCE** (EBIT ÷ (total assets − current liabilities)) is the pre-tax Indian default (>15% decent, >20% good, >25% strong), not comparable to after-tax ROIC but cleaner across tax regimes. **ROIC** (NOPAT ÷ average invested capital) is judged against WACC, not a band (broadly US >12%, India >14–15%). **ROA** is leverage-free; ROE − ROA is the leverage contribution. **ROTIC** excludes goodwill, so its gap to ROIC prices acquisition premiums. **CROIC** should run within ~70–100% of ROIC over five years.

**NOPAT** (debt-free profit matching a debt-plus-equity denominator): EBIT + operating-lease interest where the regime leaves it in lease cost (US GAAP; IFRS 16/Ind AS 116 already exclude it) + expensed R&D only if capitalised in the denominator, less its amortisation, + impairments/non-recurring charges − non-recurring gains, pension normalisation where distorted, then × (1 − normalised cash tax rate). Cash taxes ÷ pre-tax profit over 3–5 years, not statutory or one year's rate: India's 115BAA (~25.2% effective; ~17.2% under 115BAB) is not comparable with pre-FY20 ~34.9%, and the US 2018 cut (35% → 21% federal) breaks series likewise — cross-cycle, hold tax constant or use pre-tax ROCE. Never add back stock-based compensation: a real transfer from owners creating no invested capital, which is why heavy-SBC ROIC is flattered. Match non-operating income to its assets on both sides or neither; never pair 100% consolidated profit with capital excluding minority interest.

**Invested capital** by both routes, reconciled — a gap means misclassification. Operating: net working capital (excl. excess cash, debt in current liabilities) + net PP&E + CWIP + right-of-use assets + goodwill/acquired intangibles (total version) + capitalised R&D/brand − non-interest-bearing operating liabilities. Financing: debt + lease liabilities + equity + minority interest − excess cash and non-operating investments. Decisive adjustments (full table in metrics detail): capitalise leases in pre-FY2020 Indian/pre-2019 US history at ~8× rent (ASC 842 still depresses US EBIT vs IFRS; Ind AS 116 stepped Indian EBIT up at FY2020 transition); add back cumulative impairments, else destroying capital shrinks the denominator and lifts ROIC; subtract excess cash above ~2–5% of revenue, stating the assumption (net-cash Indian IT/pharma ~25% ROE but 40%+ ROIC ex-idle cash — the gap is the allocation problem); remove non-operating investments with their income (India Section 186 group loans); report CWIP in and out (Schedule III ageing shows if it will earn); capitalise R&D/brand for intangible businesses (3–5 years software, 5–10 pharma; expensing is the largest overstatement in US tech/pharma ROIC); flag Ind AS 16 revaluations; average capital, beginning-of-period for ROIIC/acquisitions, never year-end; gross-asset cross-check for depreciated bases. Apply identically to peers and history, and state the definition — a differently-based ROIC is worse than none.

## 3. ROIC versus WACC: the spread is the whole game

Value is created only above WACC; below it each new rupee returns less than it cost. Economic profit = (ROIC − WACC) × invested capital, sustained and growing. Estimate WACC from current market data, never memory, as a range: cost of equity = risk-free rate + beta × ERP (India 10-year G-sec, ERP 5.5–7%, historically low-to-mid-teens; US 10-year Treasury, ERP 4.5–5.5%, high-single to low-double digits — state inputs and date); marginal after-tax cost of debt, not legacy average; market-value weights. Never two decimals: test both ends of e.g. 11–13%, and if the verdict flips inside the range, that is the finding. The India/US gap is structural — 12% clearing the US bar can be value-neutral in India — so compare spreads across markets, never raw ROIC. Report ROIC, WACC range, spread in bps, economic profit in currency, years positive of the last 7–10. Red flags: ROIC below WACC while capex/M&A accelerates; narrowing spread; adjusted EPS emphasised while economic profit stagnates; positive only in a boom.

## 4. DuPont, turnover, leverage

3-step ROE (margin × turnover × multiplier) says what kind of business; 5-step (tax burden × interest burden × operating margin × turnover × leverage) says where ROE comes from. Run five terms over 5–10 years, find the biggest percentage-point mover, classify operations- versus financing-driven: ROE up on refinancing and leverage with margin/turnover flat means the balance sheet improved, not the business. Same table for 2–3 peers; financials use ROE = ROA × multiplier, ROA split NIM + fees − opex − credit cost. Rising leverage is almost never good alone — cheapest ROE manufacture, fastest way to lose the company. Term warnings: turnover detail file.

Turnover is ROIC's forgotten half. Sales/invested capital is the clean term; asset turnover 2–4× distribution/retail, 0.8–1.5× manufacturing, 0.3–0.5× utilities/telecom, sector-relative only. Falling fixed-asset turnover with rising capex is building into absent demand; working-capital turnover is usually Indian manufacturing's largest controllable lever (negative working capital is a feature in retail/QSR/subscription); rising capital intensity without margin benefit means falling returns. An inventory/receivables build flatters profit and depresses turnover at once — cross-check the cash conversion cycle (`04-balance-sheet-and-cashflow.md`). Red flags: assets outgrowing sales two-plus years; turnover far below peers unexplained; improvement only from write-offs or leasing.

Leverage contribution ≈ ROE − ROA, adding only while ROIC exceeds after-tax cost of debt and subtracting at the same multiple when that inverts; 11% ROIC funded at 9% pre-tax has almost no cushion. Stress at trough ROIC with today's debt. Negative/near-zero tangible equity (large US consumer/aerospace names after debt-funded buybacks) makes ROE meaningless — use ROIC/ROTIC. Indian promoter pledging is hidden equity leverage compounding with financial leverage (`08-governance.md`).

## 5. ROIIC: will the next rupee earn what the last did

Average ROIC is history; incremental return is the forecast. ROIIC = (NOPAT_t − NOPAT_t−3) ÷ (capital_t−1 − capital_t−4), denominator lagged a year, rolling 3- and 5-year windows; single-year is noise. NOPAT 100 → 130 on capital 500 → 900: ROIC 20% → still-respectable 14.4%, but ROIIC 30/400 = 7.5%, below 11–12% WACC — new capital destroys value, the legacy business subsidises expansion, blended ROIC drifts to 7.5% amid record profits. Highest-value calculation here; almost nobody runs it.

Pair with reinvestment rate = (capex + acquisitions + Δworking capital − depreciation) ÷ NOPAT; growth ≈ rate × ROIIC. Reinvesting 50% at 20% compounds ~10% self-funded; 90% at 8% compounds ~7% consuming all cash, creating nothing. Guidance implying reinvestment above 100% of NOPAT needs debt or dilution — say so. Red flags: incremental below average and WACC; big capex/acquisitions, flat NOPAT three years on; ROIIC falling with scale; no project returns on the concall.

## 6. Real, durable, honestly stated

**Cash:** CROIC (FCF or CFO − maintenance capex, ÷ capital; state capex definition) audits ROIC inflated by revenue ahead of cash, capitalised opex, understated depreciation, or working capital that never unwinds. Five-year CROIC versus ROIC gap beyond a few points needs explanation; growth excuses it only if growth capex is identifiable. CFO/net income >1.0 rolling 3–5 years is baseline, sustained <0.8 serious (`03-earnings-quality.md`); separate maintenance capex (depreciation a crude floor) first. Rising accrual ratio (NOPAT − FCF) ÷ average capital means more return exists only on paper.

**Goodwill:** tangible return (operations) versus total ROIC (price paid, premiums included); the gap is capital allocation — 40% tangible, 9% total: good businesses, bad prices; roll-ups headline tangible. Check goodwill + acquired intangibles % of capital, gap trend, impairment history, and whether company disclosure quietly uses the tangible base.

**Durability/normalisation:** 7–10 years through a downturn — mean/median, volatility, trough ROIC (honest floor; worst year 14% vs −3% is a different animal), years above WACC, drawdown, trend. Durable high low-volatility returns are the strongest moat evidence; narrative claiming a widening moat while ROIC fell six years loses to numbers (`02-core-factors.md`). Normalise mid-cycle: strip and list non-recurring items, normalise tax, average realised prices/spreads for cyclicals (spot gives lowest P/E, highest ROCE at the top), quantify reported vs normalised in one line, recompute without adjustments excluded five years running. Red flags: WACC cleared only at cycle top; one year carrying the average; no downturn history; each peak lower; annual "one-time" items; adjustments excluding only unfavourable items.

## 7. Benchmarking, fade, segments

Benchmark twice: peers (`10-peer-set.md`) on the same window, aligned years, accounting normalised first (leases, R&D, revaluation, goodwill, consolidation each move ROIC points), percentile rank on ROIC/margin/turnover separately, rank trend over level; and own 5-/10-year record — beating peers while decaying against itself signals sector decline. Excess returns fade toward WACC as capital arrives; fade rate drives value more than next year's growth. Assess persistence, industry resistance (network effects, regulated monopolies, distribution, switching-cost software, low-innovation brands: decades; commodity manufacturing without cost advantage, hardware, undifferentiated services: ~3 years), runway (25% ROIC that cannot grow < 20% with a decade of runway; runway × ROIIC is the engine), and what breaks it — entrant, technology, regulation, input, first observable sign. State the competitive advantage period in valuation and fade ROIC to WACC beyond it (`06-valuation.md`); perpetual today's-ROIC assumes defeating competition forever, usually the largest overpayment source.

Segment EBIT ÷ segment capital employed where disclosed (Ind AS 108 usually gives assets and liabilities; ASC 280 often does not — fall back on margins plus segment capex). Segments above/below WACC and five years of incremental-capital destination expose a high-return core funding chronic losses, invisible consolidated; capital flowing to the lowest-return segment indicts management (`08-governance.md`); a crown jewel dragged down grounds sum-of-the-parts/demerger. Red flags: aggregated/redefined segments, one segment carrying the group, reporting changed after underperformance. Detail: durability file.

## 8. Buybacks and denominator effects

Buybacks shrink equity: income 100 on equity 500 is 20% ROE; debt-funded buyback to equity 250, income 92 after interest, reads 36.8% with ROIC flat or lower and risk higher. ROE up, ROIC not: financial engineering. Test price against intrinsic value and cycle position, judge payout against reinvestment ROIIC not a norm (25% incremental: reinvest; 6%: distribute), track share count and book value per share. India: rarer, often tender-offer (promoters tendering is exit dressed as return), taxed in shareholders' hands since October 2024, pushing dividends — compare total shareholder yield (dividends + net buybacks). Red flags: hollowed equity, EPS guidance with stalled book value per share, borrowed dividends below WACC.

## 9. Fourteen ways a reported ROIC lies

(1) Write-offs shrank denominator, impairments not added back. (2) Buybacks shrank equity. (3) Leases off denominator; US GAAP vs IFRS ROCE compared raw. (4) R&D/brand expensed, principal asset missing. (5) Idle cash left in, or netted undisclosed. (6) CWIP earning nothing, or excluded silently. (7) Fully depreciated base, return impossible at replacement cost. (8) Associates/JVs mismatched. (9) Minorities mismatched. (10) One-off gains in numerator. (11) Tax breaks (115BAA, US 2018, expiring holidays) breaking series. (12) Year-end not average capital. (13) SBC creating no capital, overstating vs cash payers. (14) Off-balance-sheet structures — securitised receivables, JV assets, SPVs, supplier finance: earnings consolidated, capital not.

## 10. India versus US, in brief

India defaults to pre-tax ROCE (screener.in, sell-side); US to after-tax ROIC, often company-defined in the 10-K — read their definition, always say which you quote. ROE denominator: Indian net worth (Schedule III, excl. revaluation surplus, minorities) vs US equity attributable to parent. Leases: Ind AS 116 (FY2020) split rent and stepped EBIT up — adjust earlier years; ASC 842 (2019) capitalises the balance sheet but leaves lease cost in opex, so US EBIT runs below an IFRS peer's. Also in the detail table: tax, goodwill (NCLT schemes can adjust it against reserves, removing capital without touching P&L — read the scheme), CWIP ageing, Section 186/CARO related-party capital, consolidated-vs-standalone basis (standalone ROE meaningless for a group), crore/lakh units on every figure, concall vs investor-day/proxy dialogue, promoter pledging vs dual-class/VIE governance.

## 11. Report and checklist

Report: 10-year table (ROCE/ROIC, ROE, NOPAT margin, capital turnover, CROIC, trough highlighted); capital definition in one sentence with adjustments' percentage-point effect; ROIC vs WACC range, spread bps, economic profit; DuPont vs 2–3 peers; ROIIC 3/5-year vs average and WACC, compounds-or-dilutes verdict; reported vs normalised gap; fade assumption; segment returns and incremental-capital destination.

- [ ] Sector gate first. NOPAT on normalised cash tax, no SBC add-back, non-operating income and minorities matched.
- [ ] Capital by both routes reconciled; leases, R&D, impairments, excess cash, non-operating investments handled, effects noted; average/beginning capital; goodwill in and out.
- [ ] WACC range from current inputs; spread, economic profit, years above WACC.
- [ ] ROE with 3-step DuPont (5-step if tax/interest moved); margin vs turnover vs peers.
- [ ] ROIIC vs average/WACC; reinvestment × ROIIC vs guidance; CROIC vs ROIC gap explained.
- [ ] 7–10 years with trough; normalised vs reported; peers and own record; fade period explicit.
- [ ] Segments and capital destination; ROE rise matched by ROIC or financing named; fourteen-lies scan; definition, basis, currency, units, period beside every number.

## Detail Files

- `~/workspace/custom-skills/stock-analysis/references/05-returns-detail-metrics-capital.md` — eleven metric definitions/ranges, NOPAT build, capital routes and adjustment table. Open with `muse.read` when computing returns or deciding adjustments.
- `~/workspace/custom-skills/stock-analysis/references/05-returns-detail-dupont-turnover.md` — worked illustrations, DuPont method/term warnings, turnover metrics, leverage stress. Open with `muse.read` when decomposing ROE or judging capital efficiency.
- `~/workspace/custom-skills/stock-analysis/references/05-returns-detail-durability-segments.md` — cash conversion, goodwill, cycle statistics, normalisation, benchmarking, fade, segments. Open with `muse.read` when testing durability or splitting by segment.
- `~/workspace/custom-skills/stock-analysis/references/05-returns-detail-india-us.md` — buyback/payout tests, full India vs US table. Open with `muse.read` for capital-return effects or cross-market comparison.
