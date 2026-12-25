# Insurance brokers, TPAs and distribution — sector playbook

Use when the company **places, distributes or administers** insurance but does not underwrite it: retail commercial/personal brokers, benefit consultants, reinsurance/wholesale brokers, MGAs/MGUs/coverholders, TPAs, claims/health-benefit administrators, insurance marketing firms, corporate agents, PoSP aggregators, online distributors.

**This is not an insurer. Do not route it to `insurance.md`.** No underwriting risk, no float, and **no combined ratio, solvency ratio, reserve development, persistency, claims ratio, embedded value or VNB** — state that explicitly; a provider supplying one has mis-classified the entity. Economically a **high-margin professional-services roll-up** paid a percentage of somebody else's premium, negligible fixed capital, balance sheet dominated by other people's money — closer to an asset manager/consulting compounder than a carrier.

Two facts govern everything. Revenue is a *percentage of premium*, so it rides the underwriting cycle without its risk: a soft P&C market shrinks revenue with zero client/volume loss. Most listed players are serial acquirers, so reported growth, margin, returns and book value are acquisition-accounting artefacts until organic is separated from bought.

## Why the generic ratio set fails here

Most ratios are *computable* here — the trap is several are systematically wrong, flattering or punishing the wrong companies.

- **Headline growth** = organic + acquired + FX + fiduciary income + disposals. Never quote without the organic decomposition; undisclosed organic = unverified growth.
- **"Revenue" is not one thing:** net commission/fees retained vs gross billings/premium handled; wholesaler/MGA gross-up of sub-broker/producer payouts varies. Ind-AS 115 / ASC 606: broker is *agent*, premium is not revenue, but sub-broker agent/principal calls differ. Confirm the base before comparing margins.
- **OPM/GAAP margin is mis-signed against acquirers:** acquired customer-relationship/non-compete amortisation is large, non-cash, zero for organic peers. Use **EBITDAC**; look at GAAP too, never compare forms across peers.
- **EV/EBITDA: right family, usually built wrong.** Add deferred/earnout/contingent liabilities (debt-like, often several % of market cap, often omitted by screeners); never net fiduciary cash (trust money, not the company's, cannot repay debt). Rebuild screener EV.
- **D/E broken:** equity is mostly goodwill, tangible net worth often negative. Binding constraint is **net debt/EBITDAC** incl. earnouts; covenant "run-rate synergy" add-backs flatter it 0.5–1.5x — read the credit agreement.
- **ROCE/ROE distorted oppositely:** acquirer capital = goodwill (past deal prices); organic capital ~zero/negative, ROCE explodes. Use **ROTIC vs cumulative acquisition spend**.
- **Current ratio/WC/days contaminated:** fiduciary assets ~offset by fiduciary liability pin CR near 1.0x; premiums receivable/payable are pass-through, DSO measures settlement calendar. Own-account fee receivables only, or nothing.
- **FCF genuinely meaningful:** capex 1–2% of revenue, should track EBITDAC; persistent gap is the key anomaly. Use FCF before fiduciary movements (seasonality/rate swings); earnout payments split operating/financing under IFRS and US GAAP (above acquisition-date fair value to operating).
- **P/E two-headed:** GAAP EPS depressed by amortisation, distorted by earnout remeasurement — a *gain* when acquisitions underperform. Adjusted/cash EPS is directionally right but interrogate it: relationships churn, retention costs money.
- **P/B meaningless, reverse of the carrier case:** no reserves/portfolio/regulatory capital; assets are relationships, producer teams, binders, data. Book is a deal-price residue; negative tangible equity is not distress alone.
- **Insurer metrics undefined** (combined/loss ratio, solvency/RBC, reserve triangles, persistency, VNB margin, embedded value, float, investment leverage). Exception: an MGA/MGU's *carrier* loss ratio on the delegated book is the binder-renewal leading indicator — business continuity, not profitability.

## Metrics that actually matter

Ranges **indicative only** (market, sub-sector, cycle, rates); tight peers and own 5–10 year record override them. Full definitions: `insurance-brokers-services-detail-metrics.md`.

| Metric | Indicative range | What decides it |
|---|---|---|
| **Organic growth** ex-M&A (first 12m), FX, honestly fiduciary income; reconcile reported = organic+M&A+FX+fiduciary+other | Soft 2–5%; hard 7–12%; sustained 6–8%+ best-in-class; below premium-rate growth = share loss | Most watched, most shapeable. Check when acquired revenue enters base, "same-store" excluding lost accounts, one-offs, intra-group transfers, mid-year annualisation; definition change in a weak quarter = governance flag |
| **Revenue mix** commission / client fees / contingent / fiduciary | Retail 60–80% commission; large/benefits 40–60% fee | Fees defensive, disclosed, lower-margin; commission scales with premium **rate** — soft market costs 5–10% of revenue, no client lost. Fee shift may be moving upmarket |
| **Contingent/supplemental** (insurer profit-share on volume/growth/loss experience + fixed supplementals), % revenue and % EBITDAC | 3–8% revenue retail, higher wholesale/MGA; ~100% incremental margin | 6% of revenue can be 15–20% of EBITDAC, but lowest quality: collapses after catastrophe/loss-trend years, lumpy, conflict/disclosure risk. Strip out, re-run growth/margin; rising contingents masking flat base = quality-of-earnings problem |
| **EBITDAC margin** (before interest/tax/D&A and **change in earn-out payables**) | Large retail 25–33%; mid-cap 20–28%; wholesale/MGA 30–40%; reinsurance 25–35%; TPA 10–20% | Sector OPM and valuation denominator; "C" stops failing deals booking earnout write-backs as income. Police adjusted-EBITDAC gap: recurring transaction/integration/restructuring add-backs are opex; sharp jump = mix, not efficiency |
| **Compensation ratio** incl. producer commissions, share pay, incentives | Retail 50–60%; wholesale/MGA 40–50%; benefits 55–65%; stability > level | Comp is 55–70% of costs — this *is* the margin, and firm-vs-producer bargaining. Falling ratio: back-office leverage or underpaid producers about to leave. Check share pay excluded from "adjusted" |
| **Fiduciary income** on trust premiums: balance, yield, % revenue/EBITDAC | ~1% revenue at zero rates to 5–8%+ at high rates; ~100% to EBITDAC | Not float: brief, segregated, no risk assets. Manufactures margin expansion in hiking cycles, reverses in cutting. Separate from organic yourself if needed; check trust-account bank concentration |
| **Client retention**, revenue-weighted, gross vs net (rate/exposure/cross-sell) | Commercial 90–95%; large/benefits 92–96%; personal 85–92%; <~88% commercial explain | Compounding engine; renewals need almost no incremental work. Acquired books from departing founders leak 10–20% over 3 years, hidden while excluded from organic base |
| **Producer economics**: revenue/producer, validated mix, hires/departures/lift-outs, non-compete law | 3–5 years to net contributor; low top-decile attrition | Book walks out on two legs; leads organic growth 2–3 years. Hiring freeze = pre-sale cosmetic; heavy hiring depresses margin rightly. US state non-compete law drives portability |
| **Revenue/employee**, same market/sub-sector, 5y trend | Up toward wholesale/MGA/large accounts; down toward TPA/personal | Operating-leverage proxy; honest test of "digital distribution". Offshore/GCC mix can shift it for cost reasons |
| **FCF conversion** (OCF pre-fiduciary − capex)/EBITDAC | 70–90% healthy; persistent <~60% needs cause | Referee for over-adjusted EBITDAC: capitalised commissions/software, earnouts in OCF, disputed fees, cash interest, cash add-backs |
| **M&A economics**: deals, revenue acquired, multiples, earnout/rollover share, earnout liabilities % market cap, acquired retention 24/36m | Tuck-ins 6–12x EBITDA vs listed 12–20x; earnouts 15–35% of consideration | Story is **multiple arbitrage** (buy 9x, consolidate 16x): real, finite, mechanical, reversible — score separately from operations. Late-cycle deals buy peak, hard-market-inflated earnings at peak multiples |
| **Net debt/EBITDAC** incl. deferred/contingent, leases, seller notes; excl. fiduciary cash; vs covenant | Listed 2.5–4.5x; PE 5.5–7.5x+; >~5x with organic <4% fragile | Converts soft-market decline into equity problem (fixed producer comp gears EBITDAC). Stress −10% revenue vs covenant headroom; maturities, floating share, earnout timing |
| **Goodwill/intangibles, tangible NW, ROTIC** (post-tax EBITA / (cumulative deal spend + organic tangible capital)) | Goodwill+intangibles 60–80% assets normal; ROTIC > WACC and rising | Did deal money earn a return? CGU impairment headroom is the delayed admission of overpayment/run-off |
| **Organic decomposition**: premium **rate** / **exposure units** (values, payroll, headcount, fleet) / **net new business** / commission-rate; vs P&C rate index | Hard market: rate most of growth; soft: net new must carry | Good business vs good market: 9% organic, rates +10% = share loss; 4%, rates −3% = winning. Exposure = structural inflation benefit. Carriers silently cut commission % |
| **Wholesale/MGA**: delegated share, top-3 capacity concentration, binder length/termination, carrier loss ratio, E&S share | Top-3 <~50% delegated revenue; 3y+ binders stronger | Higher margin for delegated underwriting/pricing/claims, but few carriers lend the balance sheet; poor program loss ratio withdraws capacity, revenue gone in one cycle. E&S surges when standard markets contract, drains when they reopen |
| **TPA/admin**: lives, claims, fee basis (PEPM/per-claim/% premium), revenue/life, top-5 concentration, auto-adjudication, turnaround, SLA penalties | One carrier/scheme >~20% revenue material | **Contract services**, 10–20% margins, customer is insurer/self-funded employer. Existential risk **in-sourcing**: one loss, double-digit revenue, 90 days' notice. Ops quality leads renewal/regulatory attention |

## Valuation

Cash/earnings methods work, balance-sheet methods do not. Full framework: `insurance-brokers-services-detail-valuation-peers.md`.

- **EV/EBITDAC primary** — sector currency, validated by private M&A. EV = market cap + gross debt + deferred/contingent + leases − **own** cash. Value on less-adjusted EBITDAC, show the gap. Indicative: large-cap high-teens–low-20s in strong markets, mid-cap low–mid teens, TPA high-single–low teens; re-anchor to peers.
- **P/E twice**, GAAP and adjusted/cash, both shown. Amortisation add-back is fair only if acquired books grow at 24–36m; if they run off and need replacing deals, it proxies a real recurring cost.
- **FCF yield/DCF primary**: FCFF/FCFE is legitimate here. Model organic growth/margin/cash tax/interest/maintenance capex; acquisition spend incl. earnouts as **separate investing line** with own return — never one blended growth rate (assumes free, infinite, constant-multiple deals).
- **SOTP** for genuinely mixed retail/wholesale-MGA/reinsurance/TPA. Cross-checks: EV/revenue only in tight sub-sector; private multiples; reverse valuation — implied organic growth + acquired run-rate vs pipeline/balance-sheet capacity.
- **Never** P/B, P/TBV, insurer metrics (P/EV, VNB, price/GWP, combined/solvency), ROCE screens, PEG on blended growth.

## Peer set

Share **revenue model, cycle exposure, regulatory regime**, not the "insurance" label. Never mix: broker vs insurer; retail vs wholesale/MGA; commercial vs benefits vs personal vs reinsurance; broker vs TPA; serial acquirer vs organic (compare organic growth, EBITDAC margin, FCF conversion only); listed vs PE-owned (leverage, covenant add-backs, bond-only disclosure); Indian licence categories; digital platforms vs traditional brokers (CAC/cohort/contribution — run `exchanges-payments.md`/`it-saas.md` alongside). Align market/cycle, accounting and gross-vs-net revenue, fiscal year, rate environment, size. 5–8 peers, basis stated, benchmark vs peers *and* own history.

## Red flags

Full list: `insurance-brokers-services-detail-red-flags-cycle-india.md`.

- Organic definition changes/disclosure stops; M&A-only growth while organic decelerates (deal size/multiples/leverage rise, arbitrage narrows — chart 5 years).
- Acquired run-off post-earnout/non-compete, surfacing as weak organic 2–3 years after deal-heavy periods; earnout write-back gains not stripped by the "C".
- Recurring adjusted add-backs; cumulative GAAP-to-adjusted gap, FCF conversion as referee. Margin from fiduciary/contingents, not operations — restate; rate cuts remove it.
- Contingents rising as revenue share (cat-year collapse, conflict risk; cf. mid-2000s US enforcement). Producer attrition/lift-outs/litigation, hiring freeze, abnormally falling comp ratio.
- Wholesale/MGA binder/capacity loss, deteriorating delegated loss ratio; TPA concentration/in-sourcing.
- **Fiduciary handling**: commingling, delayed remittance, funding operations from trust money, segregation findings — first-order integrity flag, how brokers actually fail.
- Leverage >~5x incl. earnouts, organic <4%, floating debt; goodwill impairment/thin CGU headroom.
- Revenue recognised at bind (IFRS 15/ASC 606) front-loads/seasonalises; unconfirmed contingent accruals; capitalised commissions/software outgrowing revenue.
- Conduct/regulatory: disclosure, transparency, mis-selling, claims penalties; India IRDAI findings, licence conditions, payouts via non-broking group entities sidestepping limits.

## Cycle and structure

**The P&C cycle moves revenue without volume** — never read decline as failure or surge as success without the rate index; decompose rate/exposure/net new, state cycle position. Exposure units = structural inflation benefit; isolate real volume before crediting management. Rates hit margin via fiduciary income, directly and quickly. Wholesale/MGA is counter-cyclical to standard capacity yet levered to rates. Consolidation defines the sector: fragmentation plus PE bidding sets tuck-in multiples, hence arbitrage and acquirer returns — track private multiples. Threats: carrier-direct personal/small-commercial, commission compression, transparency, low-touch automation. Supports: EM penetration, cyber/climate/D&O/specialty complexity, self-funded benefits. TPA cycle is contractual (in-sourcing vs outsourcing complexity): model renewals/lives, not rates.

## India vs global

Full table: `insurance-brokers-services-detail-red-flags-cycle-india.md`.

- **IRDAI licences:** direct/reinsurance/composite brokers (2018 Regulations; capital broadly ₹75 lakh/₹4 crore/₹5 crore, net-worth maintenance); separately corporate agents, web aggregators, insurance marketing firms, MISPs, PoSPs; renewal can be conditioned/suspended. Global: US state licensing/NAIC, UK FCA CASS 5 client money, EU IDD.
- **Broker vs agent is legally central:** broker = client's, any insurer; corporate agent = insurer's, broadly ≤3 tie-ups each in life/general/health. Determines model, conflicts, peers. Globally retail/wholesale/MGA matters more.
- **EOM regulations (FY2024)** replaced product commission caps with board-approved insurer-level expense ceilings — material revenue-mechanics change, live channel repricing. Globally commission is market-set; disclosure governs transparency.
- **Bancassurance** dominates Indian life (banks as corporate agents, often group insurer; mis-selling/captive scrutiny from IRDAI/RBI) and competes for the same pool — include in competitive analysis.
- **Digital:** web aggregator is a licence; platforms converted to direct broker; **Bima Sugam** marketplace is a disintermediation scenario, not certainty; PoSP scales low-ticket. TPAs: 2016 Health Services Regulations, % premium or per-claim/life, in-house insurer pressure, turnaround/repudiation/grievance focus; globally ASO/PEPM.
- **Disclosure:** Indian listed universe thin, online-skewed; traditional brokers/TPAs mostly unlisted/promoter/PE — peer sets may need unlisted/cross-border names, say so. Ind-AS 115, ₹ crore/lakh, April–March, quarterly + concall; promoter/pledge, group related-party flows, CARO. Global deep listed universe — read 10-K non-GAAP reconciliations. GST 18% on commission/services, TDS, PoSP pass-through presentation; US surplus-lines taxes/stamping via wholesaler.

## Checklist

- [ ] No underwriting risk (risk books to `insurance.md`); insurer metrics stated n/a; P/B, P/TBV, ROCE, days deleted with reasons; revenue gross/net established.
- [ ] Organic growth + definition checked; reported reconciled; rate/exposure/net-new decomposition vs rate index, cycle stated; revenue split commission/fees/contingents/fiduciary, restated ex-last-two.
- [ ] EBITDAC and adjusted gap itemised; fiduciary balance/yield/% EBITDAC, ±200bps sensitivity; retention and acquired-book retention 24/36m; producer economics, comp ratio, revenue/employee 5y.
- [ ] EV rebuilt (add contingent, exclude fiduciary cash); net debt/EBITDAC vs covenant, −10% revenue stress; M&A scored separately with ROTIC; FCF conversion reconciled (<~60–70% investigated).
- [ ] GAAP + adjusted EPS with add-back view; EV/EBITDAC, defined P/E, DCF with deals as separate investing line.
- [ ] Wholesale/MGA capacity/binders/loss ratio; TPA lives/concentration/renewals/in-sourcing; fiduciary segregation/remittance/findings/bank concentration.
- [ ] India licence category/tie-ups, EOM repricing, bancassurance, Bima Sugam, related parties. Peers same sub-sector/market/rates/acquisitive profile/presentation, basis stated; benchmark peers + own 5–10y; no single-metric conclusion.

## Detail Files

Open with `muse.read` when needed:

- `references/sectors/insurance-brokers-services-detail-metrics.md` — full metric definitions, ranges and reasoning; open when computing/interpreting any metric above.
- `references/sectors/insurance-brokers-services-detail-valuation-peers.md` — full valuation framework and peer-split rationales; open for multiples/DCF/SOTP or peer construction.
- `references/sectors/insurance-brokers-services-detail-red-flags-cycle-india.md` — full red flags, cycle/structure, India vs global table, 25-item checklist; open for forensic, cycle or India/global work.
