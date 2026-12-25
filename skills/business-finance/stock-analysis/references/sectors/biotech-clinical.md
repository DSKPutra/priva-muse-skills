# Clinical-stage biotech and pre-revenue drug developers — sector playbook

Use when: no approved product and no product revenue — pre-clinical/clinical-stage developer, platform monetising only through partnerships, de-SPAC'd/reverse-merged research entity, or demerged innovator R&D arm of a profitable pharma parent. Any revenue is collaboration, grant or milestone income.

Market capitalisation is a probability-weighted claim on an approval that has not happened. Nothing on the income statement to value; balance sheet is cash and lab equipment; the assets that matter — trial data, patent life, regulatory relationships, platform — are expensed and never appear. Two governing facts: **the operating loss is a plan, not a failure**, and **outcomes are bimodal, so a single expected value describes a price that will never be observed.** With product revenue, or for biosimilars/generics/API/CDMO/CRO, stop and use `references/sectors/pharma-healthcare.md`.

## Why the generic ratio set fails here

Do not compute these; if a screener returns them, state they are undefined rather than printing with a caveat — a printed number gets ranked, and ranking on any of them inverts the conclusion.

- **Margins (OPM, gross, EBITDA, net) — undefined.** No revenue; a small collaboration line is one contract's recognition schedule, swinging margins hundreds of percent quarterly. A partnership's "profitable quarter" is deal timing.
- **P/E, PEG, EV/EBIT, EV/EBITDA — undefined, wrong-signed.** Earnings negative by design for years. EV/EBITDA doubly broken: EBITDA negative and EV often negative (cash > market cap).
- **P/S, EV/Sales — undefined.** On collaboration revenue they value the licensing calendar.
- **ROCE, ROIC, ROE, asset turnover — negative and inverted.** They *improve* when R&D is shut down. Capital employed is a cash pile awaiting deployment.
- **OCF/FCF — negative by design, a plan.** Ask whether burn buys option-value assets at the guided rate and cash reaches past the next readout. Positive FCF usually means trials paused. FCF yield meaningless; enterprise-FCF DCF impossible pre-approval.
- **Book value, P/B — computable, empty.** Book is cash/securities, so P/B restates market-cap-to-cash: the pipeline premium, an input not a valuation, collapsing mechanically as cash burns.
- **D/E, net debt/EBITDA, interest coverage — mis-signed.** Net-cash companies screen pristine quarters from insolvency; the constraint is runway vs catalyst timing. Venture debt binds via milestone covenants, convertibles via dilution, not default.
- **Current/quick ratio, working capital, inventory/receivable days, CCC — uninformative.** No inventory or trade receivables; current ratios 5–15x routine, 8x can coexist with nine months' runway.
- **"Growth" — not growth.** Rising R&D is more/larger trials: a commitment, not an achievement. Real growth is stage advancement and risk-adjusted value per rupee/dollar burned.
- **Dividend, payout, buyback — structurally zero.** Returned capital is pipeline capital unspent.
- **Terminal-growth DCF — invalid.** Cash flows end at loss of exclusivity; a perpetuity capitalises legally impossible revenue. Model the cliff, collapse revenue, no terminal value.

## The metrics that actually matter

Ranges are **indicative only** (funding cycle, therapeutic area, modality, venue, period all move them); a tight peer set and the company's own disclosure override them. Full definitions/reasoning: `biotech-clinical-detail-metrics.md`.

- **Runway and funding cliff** — (cash + equivalents + short-term securities + committed non-contingent milestones − debt due in window) ÷ avg quarterly operating cash use + capex (last 2–4Q, adjusted for step-ups; Phase III can double burn). Mark the calendar quarter cash ends. >8Q comfortable, 6–8 adequate, 4–6 raise being prepared, <4 funder sets terms. Must fund **past** the next readout +2–3Q, not "into" it: forced pre-readout financing hands upside to new money; runway is licensing leverage.
- **Net burn trajectory** — operating cash + capex, 8–12Q, decomposed. Rising on enrolment good, on headcount/facilities without advancement bad; falling on completion neutral, on pausing a hidden cut. Must map to trial starts/enrolment/completions; unexplained steps are the flag.
- **R&D share and programme split** — R&D/opex (65–80% genuine trials; sustained <55–60% corporate cost base), external vs internal, G&A/employee and % of burn (G&A outgrowing R&D >1yr = governance signal). Programme R&D is the real priority map.
- **Pipeline map** — per asset: programme, target/mechanism, modality (small molecule, mAb, bispecific, ADC, peptide, ASO/siRNA, cell, gene, vaccine, radioligand), indication/line, phase, trial ID, enrolment, next milestone/date, ownership, licensor burden. Registries (ClinicalTrials.gov, EU CTIS, CTRI) vs deck side by side; mismatches most informative. Lead asset >70–80% of risk-adjusted value = binary company. This is the uncapitalised balance sheet.
- **PoS base rates** (c.2011–2020, adjust for mechanism, effect size, design, read-across): I→II ~50–55%, **II→III ~28–32%** (real filter), III→filing ~55–60%, filing→approval ~88–92%, cumulative I→approval ~7–10% (oncology ~5%, CNS ~6%, infectious ~14%, rare ~17%, haematology ~20–25%). Prior to argue away from; justify deviations; sponsor-confidence anchoring over-values the sector.
- **rNPV per asset** — bottom-up peak sales, PoS-weighted, net of gross-to-net/COGS/S&M/residual development (costs weighted by probability incurred), taxed, 10–14% discount (15–20% pre-clinical/single/first-in-class), cliff explicit, licensor payments out, no terminal value. State peak sales, PoS, launch year, discount rate; sensitise together (peak sales/PoS correlated).
- **Catalyst calendar** — dated 24-month events: interims/DSMB, topline, conferences (ASCO/ESMO/AHA/AAN), IND/CTA, End-of-Phase-2, submissions/acceptances, PDUFA, advisory committees, CHMP, partnering/option deadlines; mark company-controlled vs external. ≥1 value-inflecting catalyst inside funded runway. PDUFA ~10mo standard/~6mo priority from acceptance (+~2mo filing decision); CHMP→Commission ~2mo. Slippage is data.
- **Trial design** — randomised/single-arm, blinded/open, active/placebo/external control, endpoint (hard/validated surrogate/unvalidated/biomarker), powered vs previously observed effect, N, alpha/multiplicity, ITT/mITT/per-protocol, missing data, enrolment velocity. Double-blind RCT on accepted endpoint is reference; less = explicit PoS haircut. Single-arm open-label confounds selection/natural history/placebo and makes accelerated approval a confirmatory liability; powering on a small Phase II point estimate ignores regression to the mean.
- **Addressable population** — incidence/prevalence → diagnosed → biomarker-eligible → trial-eligible → treated → reachable → share by entry order → duration/adherence → doses × net price. Rare loses at diagnosed, oncology at biomarker/line. "$10bn market" is pre-attrition prevalence; re-derived peak sales commonly 3–5x below deck.
- **Net price/reimbursement** — vs approved comparators; gross-to-net (US specialty 30–55%, Europe well below US net); payer mix/benefit type; HTA (NICE, G-BA/IQWiG, HAS, PBAC, CADTH) comparative evidence; IRA exposure (small molecules eligible materially earlier than biologics). HTA asks "better than what we pay for, per cost" — single-arm doesn't answer it.
- **Competition/entry order** — same indication/mechanism by phase/sponsor from registries, not deck. Third-plus undifferentiated caps share at low tens of percent. Competitor on-target failure can destroy value with no own event; success validates mechanism, compresses opportunity.
- **Partnering economics** — upfront, equity/premium, milestones split near-probable/distant-improbable, royalty tiers/base, territory, retained rights, cost-sharing, opt-out/reversion/change-of-control, who books sales. Judge **upfront ÷ headline biobucks**; headlines never enter valuation. Retained major-market rights signal conviction; credible large-pharma partner is top validation, **returning rights the strongest negative signal**.
- **Dilution/instruments** — shares basic/fully diluted 5–10yr, raise prices/discounts; ATM, warrants, convertibles, pre-funded warrants, PIPEs, royalty financings. Judge what raises bought. Reset/floorless convertibles are category risk, deadlier than failed trials. Model future dilution — as certain as burn.
- **EV/cash, implied PoS** — EV = market cap + debt − cash/securities; implied lead PoS = (market cap − net cash − other rNPV) ÷ unrisked lead NPV. Negative EV usually judges burn/governance. Implied 65% entering Phase III vs ~55–60% base rate makes the question concrete. Also success/failure prices.
- **Designations/exclusivity** — Fast Track, Breakthrough, RMAT, Orphan (US 7y exclusivity/waivers/credits, EU 10y), Priority Review, Accelerated Approval (surrogate + mandatory confirmatory), Priority Review Vouchers where authorised; patents, data exclusivity (US 5y NCE/12y biologics; EU 8+2, +possible 1), paediatric extensions. Designations save time, never evidence efficacy — **none lowers the bar**. Stack sets revenue window, often second driver after peak sales.
- **Ownership/track record** — insiders (Form 4; SEBI PIT/shareholding pattern), specialists/crossover (13F/13D-G), float/index; management prior INDs/trials/approvals/companies and endings. Specialist exit pre-readout outweighs sell-side; CMO/research-head departure pre-pivotal is a top signal.

## How to value

A portfolio of options; only probability/timing/cliff-explicit methods work. Full framework: `biotech-clinical-detail-valuation-peers.md`.

**Primary: rNPV asset by asset, summed.** Asset rNPV = Σ<sub>t</sub>[PoS × (net revenue − COGS − SG&A − royalties owed)(1−tax)]/(1+r)<sup>t</sup> − Σ<sub>t</sub>[P(reaching stage) × development cost]/(1+r)<sup>t</sup>. Company = ΣrNPV + net cash + PV committed non-contingent milestones − PV unallocated G&A − expected dilution cost. Revenue to loss of exclusivity then collapse. Weight costs by their own incurred probability (Phase III weighted at Phase II success), discount 10–14% diversified (higher single/first/pre-clinical), and don't haircut discount for science already in PoS — double-counting is the commonest model error.

**Report sum-of-pipeline plus cash:** PoS, unrisked NPV, rNPV, per-share per asset; net cash and central costs separate. Shows concentration, usually the key output.

**Cross-checks:** reverse implied PoS vs base rate/design; bimodal success (PoS=1 less dilution) vs failure (net cash/share less burn/restructuring plus residual pipeline) pair with weights, not mean alone; comparable licensing/M&A per same-phase/indication/modality asset (upfront, value/programme, deal/risk-adjusted peak sales, royalties; adjust territory/retained rights/acquirer patent-cliff motive); decision-tree/real-options where abandonment staging matters (not a black box); EV/cash, EV/programme, price/risk-adjusted peak sales, replication cost, PV of signed partnerships as platform floor.

**Never:** P/E, forward P/E, PEG, EV/EBITDA, EV/EBIT, EV/Sales, P/S, P/B anchor, ROCE/ROIC, dividend/FCF yield, terminal-growth DCF — even caveated.

## Peer set construction

Valid peers share **phase, modality, therapeutic area, funding position**; "biotech" is a listing category spanning order-of-magnitude risk. Never mix: clinical vs commercial stage; phase band (pre/I ~8%, II 15–30%, III/filed 50–60% cumulative success); modality (cost/manufacturing/COGS/pathway/exclusivity/IRA; cell/gene durability); therapeutic area (base rates, placebo, payer); single-asset binary vs platform portfolio; partnered vs wholly owned; funding position (3Q runway priced on financing, not "cheap"); in-licensed (upstream burdens) vs internal; listing venue/shareholder base (multiples don't transfer US↔India); IPO vs reverse-merged/de-SPAC. Align catalyst proximity and pre/post-money for unclosed financings. **3–6 genuine peers beat 15 sector-tag tickers**; no clean peer → precedent transactions.

## Red flags

Full list: `biotech-clinical-detail-red-flags-cycle-india.md`. Highest signal:

- **Data:** adjectives without effect size/CI/p/control/discontinuations; trivial-but-significant effects; ITT→mITT/per-protocol switches; endpoint/population/plan amended near unblinding (registry version history); subgroup rescue of missed primary; historical-control comparisons; DSMB "continue" marketed as positive (neutral); assets vanishing between decks; holds/refuse-to-file/complete-response disclosed late as "procedural".
- **Financing:** runway ending at/before readout; reset/ratchet/floorless convertibles, continuously drawn discounted equity lines; discounted-PIPE warrant overhang, pre-funded warrants flattering share count; continuous ATM (especially into good news); reverse splits, going concern, royalty monetisation as disguised debt; share count outgrowing pipeline progress.
- **Governance:** insider selling/10b5-1 adoption pre-readout (India: SEBI PIT, promoter pledge); CMO/clinical/CSO exit pre-pivotal; auditor/CFO churn; prior delisting/liquidation/pivots; paid promotion, comms outpacing clinical cadence; related-party CRO/CDMO/lab; shrinking disclosure — it deteriorates before the numbers.
- **Strategy:** partner returning rights/declining option/writing down; breadth over depth (dozen preclinical, animal-model platform); designations sold as de-risking; compassionate-use anecdotes as evidence; indication pivot to rarer population hiding peak-sales cut; prevalence-pool peak sales, above-comparator price, no comparative evidence.

## Cycle and structural context

**The funding cycle dominates and is exogenous to science.** Longest-duration cash flows in equities: rising rates compress the cohort regardless of outcomes; falling rates/open IPO windows re-rate indiscriminately. Track XBI/NBI or local index, IPO/follow-on volume, count trading below net cash — a large negative-EV cohort signals capitulation, then consolidation/reverse mergers/liquidations/capital returns, not same-name recovery. Lags: trial starts fall within a year of a winter, late pipelines thin in 2–3 years, CDMO/CRO books follow (cross-read with `pharma-healthcare.md` both ways).

**M&A is the exit; large-pharma patent cliffs set demand** — structural bid for de-risked late-stage oncology/immunology/neurology/metabolic assets. Takeout probability is real value for differentiated Phase II/III, highest when acquirer gap aligns with launch year; state it, don't base-case it.

**Underwrite explicitly:** IRA small-molecule/biologic asymmetry (modality choice at capital allocation); accelerated-approval reform (confirmatory underway at approval, faster withdrawal); oncology randomised dose-optimisation lengthening early development; Chinese-origin in-licensing compressing undifferentiated Western me-too scarcity; cell/gene/radioligand manufacturing/isotope capacity gating launch; modality waves (ADC, radiopharma, obesity/metabolic, cell/gene, AI discovery) moving multiples by filing category — distrust peer multiples, prefer rNPV.

## India vs global notes

**Routing:** very few genuine pre-revenue innovator listcos on NSE/BSE; the industry is generics/API/biosimilars/vaccines/CDMO/CRO (`pharma-healthcare.md`). Innovator R&D inside a profitable generics parent must be SOTP-separated from consolidated ratios; a demerged listed research entity belongs here. State the structure first.

**Accounting:** Ind AS 38 permits capitalising development post-feasibility ("intangible assets under development"); US ASC 730 mandates expensing, IFRS/IAS 38 mirrors India. Restate fully expensed before cross-border comparison; check capitalised balance vs programme progression.

Full table in detail file: CDSCO/DCGI + NDCT Rules 2019 vs FDA/EMA; CTRI prospective registration vs ClinicalTrials.gov/EU CTIS histories; SEBI LODR Reg 30/concalls vs 10-K/10-Q/8-K; QIP/preferential/promoter warrants (25% upfront, balance 18 months), no ATM, vs ATM/PIPE/pre-funded; shareholding pattern/SEBI PIT vs Form 4/13F/13D-G; DPCO/NLEM making India-only launches rarely viable (target US/EU or out-license); BIRAC/DBT/PRIP, Section 35(2AB) at 100% vs orphan credits/NIH/BARDA (grants non-recurring both sides); Rs crore, April–March year, half-yearly cash-flow granularity vs USD millions, explicit 10-Q runway.

## Checklist

Gate items; full 24-item list in `biotech-clinical-detail-red-flags-cycle-india.md`.

- [ ] No product revenue (else route/SOTP); generic ratios deleted, stated undefined.
- [ ] Runway quarters + cash-out quarter vs catalyst; 8–12Q burn reconciled to trials; R&D/G&A and programme split vs deck.
- [ ] Pipeline registry-vs-deck; PoS base rates, deviations justified; design scored, haircuts applied.
- [ ] rNPV per asset (funnel peak sales vs management, gap reported; risk-adjusted costs; cliff; no terminal value) + net cash − central costs − expected dilution.
- [ ] Implied PoS vs base rate; success/failure pair; precedent deals and EV/cash checks.
- [ ] Dated 24-month catalysts; reimbursement/HTA/IRA; competitor entry order and read-across.
- [ ] Partnerships upfront-vs-biobucks, royalties, retained rights, reversion; returns of rights first-order negative.
- [ ] Share-count/raise history, instrument overhang, insider/specialist moves, management IND-to-approval record.
- [ ] Designations for what they confer; exclusivity stack sets revenue window.
- [ ] India: Ind AS 38 restated, promoter/pledge/warrants, CTRI direct.
- [ ] 3–6 matched peers or none stated + precedent transactions; funding-cycle position and next-raise terms.

## Detail Files

Open with `muse.read` when needed:

- `references/sectors/biotech-clinical-detail-metrics.md` — full metric definitions, computation, ranges and reasoning; open when computing/interpreting any metric above.
- `references/sectors/biotech-clinical-detail-valuation-peers.md` — full rNPV/reverse/scenario/real-options framework and peer-split rationales; open when valuing or defending a peer set.
- `references/sectors/biotech-clinical-detail-red-flags-cycle-india.md` — full red flags, cycle/structural context, India vs global table, 24-item checklist; open for forensic checks, cycle positioning, India/global detail.
