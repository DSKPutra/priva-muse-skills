# Oil and gas — valuation and peer construction detail

Detail for `oil-gas.md`. Open when building NAV/SOTP, choosing multiples, or defending a peer set.

## How to value companies in this sector

Because earnings are cyclical and accounting is non-comparable, this sector is valued on **cash flow, asset value and normalised mid-cycle earnings** — essentially never on trailing P/E.

**Normalise the denominator first.** Before any multiple, build EBITDA / DACF at a mid-cycle deck — for example $65–75 Brent, $5–6/bbl Singapore complex GRM, ~₹3.5/litre normalised marketing margin — and apply the multiple to *that*. Applying a "cheap" multiple to peak earnings is the classic energy value trap and the most common single error in the sector.

**Cash-flow multiples (the working tools).**
- **EV/DACF** is the standard upstream multiple. DACF = cash flow from operations before working capital + after-tax interest expense. It neutralises differences in leverage and in the tax shield, making a levered and an unlevered producer comparable. Typical 3–6x; below ~3.5x on mid-cycle assumptions is historically cheap, above 7x demands growth or premium rock.
- **EV/EBITDAX** (EBITDA before exploration expense) exists specifically to neutralise successful-efforts vs full-cost, since exploration cost is expensed under one and capitalised under the other. Typical 3–6x for E&P, 4–7x for refiners, 7–10x for regulated gas transmission and CGD, which are annuity-like.
- **P/CF** is preferred to P/E throughout the sector because it steps around DD&A, which is unit-of-production based and moves with reserve revisions rather than economics.

**Asset-based valuation (the anchor).**
- **NAV / DCF of the production profile** is the primary upstream method: discount after-tax free cash flow field by field over the producing life at 10% nominal (the PV-10 convention embedded in SEC disclosure) or 8–12% by risk; add risked or unrisked value for probable/possible reserves and exploration acreage; subtract net debt, ARO and corporate G&A.
- Watch the convention: the **SEC standardised measure is PV-10 on 1P at trailing 12-month average prices** — a disclosure convention, not a valuation. Canadian and Australian practice quotes NPV10 pre-tax on 2P. Always rerun at strip or at your own deck before using either.
- **P/NAV** is the resulting yardstick: integrated majors and large caps typically 0.9–1.2x NAV; single-asset and junior E&Ps 0.4–0.7x, reflecting funding and execution risk. A persistent sub-0.5x for a producing, funded company usually signals a governance, fiscal-regime or decommissioning problem rather than an opportunity.
- **Transaction/screening comparables:** EV per boe of 2P reserves, and EV per flowing barrel ($ per boe/d of production). Both need adjusting for reserve life, oil/gas mix and fiscal regime, but they frame transaction value fast.
- **Replacement-cost benchmarks downstream:** EV per barrel/day of refining capacity against greenfield build cost (far higher in developed markets than in India or the Gulf), EV per *complexity-barrel* (capacity × Nelson index) to give credit for conversion, and EV per retail outlet or per tonne of marketing throughput.

**Normalised and cycle-aware earnings.**
- **Mid-cycle P/E** on normalised margins is legitimate; trailing P/E is not. The operating rule is inverted — a high or negative P/E at trough conditions is often the entry point, and a low P/E at peak margins is often the exit.
- **P/B against the company's own 10–15 year band** works as a crude cycle-position indicator, most usefully for refiners where book reflects real physical plant.
- **FCF yield stated at a specified crude price** ("X% FCF yield at $70 Brent") is the standard framing for the majors and large US independents, because it makes the price assumption explicit rather than burying it inside a trailing multiple. Quote at two or three prices, not one.

**Indian conventions that differ.**
- **SOTP is effectively mandatory for the Indian integrateds.** The OMCs each hold large listed stakes (upstream, gas transmission, LNG regas), conventionally valued at market with a 20–40% holdco discount, plus pipelines valued separately on EV/EBITDA, plus refining and marketing on segment EV/EBITDA. Consolidated P/E on these names is close to meaningless.
- **Conglomerate energy names are pure SOTP:** O2C on EV/EBITDA, telecom on EV/EBITDA or per subscriber, retail on EV/EBITDA or EV/sales, upstream on DCF, and new-energy build-out largely at invested capital until it generates cash.
- **Regulated gas is valued on regulated-return logic, not the oil cycle.** PNGRB sets transmission tariffs to deliver a post-tax return on capital employed (12% for natural gas pipelines, 14% for petroleum product pipelines) on an approved asset base, so RAB-style DCF plus steady EV/EBITDA and P/E apply. CGD is valued on EBITDA per scm, volume growth and P/E — infrastructure with a ramp.
- **Indian upstream must explicitly model the APM gas price formula ceiling and any windfall levy regime,** and should carry a governance/policy discount for PSU capital allocation. Standard practice: value the standalone E&P on DCF or EV/EBITDA, then add listed investments separately at a discount.
- **Disinvestment/privatisation optionality and government shareholding** create event-driven gaps no multiple captures. Treat as a separate scenario, not as a haircut baked into the base multiple.

**Do not use:** trailing P/E on its own, PEG, EV/Sales (revenue is a pass-through of feedstock and duties), P/B as a level judgement upstream, or any cross-company EPS comparison that ignores successful-efforts vs full-cost and LIFO vs weighted-average.

## Peer set construction

A valid comparable shares **sub-sector, fiscal regime, asset quality and price exposure** — not merely the label "energy". Mixing across these lines produces confidently wrong conclusions, and the correlation structure makes it worse: upstream and refining margins move in *opposite* directions, so a mixed peer set averages a signal against its own inverse.

**Splits that must not be mixed:**

- **Upstream vs refining vs marketing vs gas transmission/CGD vs oilfield services.** Five different business models, five different valuation frameworks. A CGD utility and an E&P do not belong in the same table under any circumstance.
- **Integrated vs pure-play.** Integrateds are internally hedged, so their consolidated volatility is structurally lower and their multiple structurally different. Compare integrated to integrated, and compare *segments* to pure-plays.
- **Conventional vs shale vs deepwater vs oil sands.** Base decline of 4–8% vs 25–40% changes the meaning of every capex, FCF and growth number. Capital intensity, cycle time and breakeven differ by more than the differences between many separate sectors.
- **Oil-weighted vs gas-weighted producers.** Different price benchmarks (Brent/WTI vs Henry Hub/JKM/TTF/APM), different transport economics, different demand cycles. Convert to boe only for scale, never for valuation.
- **Simple vs complex refiners.** A hydroskimmer at Nelson 4 and a deep-conversion refinery at Nelson 12+ have structurally different margins in the same crack environment. Benchmark complexity-adjusted.
- **PSU vs private (India) and NOC vs IOC (global).** State-controlled companies carry policy-driven pricing, forced acquisitions, government dividend demands and appointment-driven governance. A PSU at 5x EV/EBITDA is not "cheap versus" a private peer at 8x — the gap is largely a governance and policy discount, and it is usually justified.
- **Fiscal regime.** Royalty/tax regimes, production sharing contracts with cost recovery, and service contracts distribute upside completely differently at high prices. Two identical fields under different PSCs have different equity value.
- **Regulated vs merchant gas.** PNGRB-tariffed transmission and a merchant LNG trading book have almost nothing in common.

**Also align:** the **price deck** (comparing a company's FY at $95 Brent against a peer's at $70 is a comparison of years, not companies — restate to a common deck or a common period); accounting regime (successful-efforts vs full-cost, LIFO vs weighted-average, US GAAP vs IFRS vs Ind-AS); reserve reporting standard (SEC 1P at trailing-12-month prices vs SPE-PRMS 2P at forecast prices — these are not the same barrels); fiscal year end (Indian April–March vs calendar); and hedging posture.

Aim for 5–8 peers. State the basis explicitly, and benchmark every metric twice — against peers at a common deck, and against the company's own full-cycle history including its last trough.
