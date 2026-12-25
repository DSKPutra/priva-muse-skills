# Semiconductors, foundries, fabless designers, equipment and capital-intensive hardware — sector playbook

Use this when: the company designs, manufactures, packages, tests, or supplies tools/materials for integrated circuits — foundries, fabless designers, IDMs, memory, OSAT/ATMP, wafer-fab-equipment (WFE), EDA/IP, materials, and capital-intensive hardware (photonics, power modules, packaging substrates) sharing their economics.

Three compounding facts break the generic checklist. This is a **fixed-cost manufacturing business on a physics roadmap**: the same fab prints 55% gross margin at 95% utilisation, negative at 60%, with no change in management or pricing. **Spending precedes revenue by two to four years** and depreciates for a decade, so returns look worst when investing into a genuine upcycle. And an **inventory cycle stacks on a capex cycle**: supplier demand is the second derivative of end demand — a 5% device-sales dip can collapse orders 30% on destocking. Separate cycle from franchise, and read utilisation, yield, node mix, channel inventory and book-to-bill, which no ratio contains.

## Why the generic ratio set fails here

Suppress the metric, or replace it with the cycle-normalised or business-model-specific version — do not print it with a footnote.

- **P/E — inverted across the cycle, the single most common way to buy the top.** A 20% revenue decline can take EPS down 60–80% because depreciation, fab fixed costs and R&D are committed. The stock screens at 6–9x on peak earnings just as the correction begins, and at 40x, 80x or a loss at the trough when risk-reward is best. For memory, foundry and WFE this inversion is near-total. **Treat a mid-single-digit P/E on record earnings as a warning, not a valuation.** Only mid-cycle normalised EPS makes a P/E interpretable, and for memory barely even then. Mature-node analog/microcontroller businesses and EDA/IP licensors are the exceptions where trailing P/E carries real information.
- **OPM and gross margin — largely a utilisation and depreciation artifact, not pricing power.** Incremental gross margin on marginal wafers is often 70–90%. Identical foundries at 95% and 65% utilisation print margins 20+ points apart. Comparing OPM across a foundry, a fabless designer, an OSAT and an EDA vendor is a category error. Decompose margin into **utilisation, node/product mix, yield, ASP and depreciation load** before attributing any of it to management.
- **EV/EBITDA — actively misleading for anyone who owns a fab.** Depreciation *is* the business: capacity obsoletes on a node cadence and must be rebuilt continuously. A leading-edge fab running 15–35% of revenue as capex converts "6x EV/EBITDA" into fair or expensive on any cash measure. Use **EV/(EBITDA − maintenance capex)**, EV/EBIT, or EV/FCF on normalised capex. EV/EBITDA is defensible only for fabless designers and EDA, where D&A is small and mostly acquisition-related.
- **FCF — correctly signed for fabless, mis-signed for anyone building capacity.** Deeply negative FCF while sanctioning fabs into a genuine upcycle is the thesis executing, not distress. Conversely, harvesting — capex below depreciation, skipping the node transition — prints beautiful FCF for two or three years while the position erodes irreversibly, because you cannot re-enter a node you skipped. **Split capex into maintenance/technology-upgrade versus greenfield capacity, compare capex to depreciation, and treat capex < D&A for multiple years at a leading-edge manufacturer as a red flag.** For fabless firms, FCF is clean and central.
- **ROCE / ROIC — distorted by the depreciation cycle in both directions.** A fully depreciated 200mm fab shows spectacular ROCE on a near-zero denominator; a just-commissioned 300mm fab shows negative ROCE while capital sits in CWIP. Government subsidies netted off asset value, acquisition goodwill, and capitalised versus expensed development compound this. Compute ROIC on **mid-cycle EBIT** and sanity-check manufacturers against **replacement cost of installed capacity**. For fabless designers ROCE is nearly meaningless — the real capital is expensed R&D.
- **P/B — near-useless for fabless, genuinely informative for manufacturers.** A fabless designer's assets (expensed R&D, IP, sockets) are off balance sheet; P/B of 15–25x says nothing. For memory and foundries book value approximates replaceable capacity, and **P/B is a reliable cycle-timing tool** — memory troughs cluster near or below 1x, peaks well above.
- **D/E and net debt/EBITDA — procyclical and structurally incomplete.** Always test against **trough EBITDA**. Reported debt routinely misses multi-year take-or-pay wafer agreements, customer capacity prepayments, equipment commitments placed 12–18 months ahead, tool/building leases, and non-cancellable materials contracts. Read the commitments note before forming a leverage view.
- **Current ratio — contaminated by prepayments and deliberate inventory build.** Customer prepayments and equipment deposits crush the ratio while signalling the opposite of stress; strategic inventory ahead of a ramp or export restrictions does the same. Never read it without the composition.
- **Reported revenue growth — often channel behaviour, not demand.** Analog/MCU/discrete suppliers sell into distributors on **sell-in** or **sell-through** conventions, and firms change convention. "Growth" can be channel fill; collapse can be destocking with end demand flat. Reconcile against distributor weeks-of-inventory and sell-through.
- **Non-GAAP EPS — excludes real costs.** Stock-based compensation can run 10–25% of revenue and is recurring and dilutive; acquisition amortisation is real for a serial acquirer. Use GAAP as the base; if using non-GAAP, add SBC back and track **net dilution after buybacks** — many buybacks merely fund dilution.
- **Backlog and "design win pipeline" — quoted as contracted, frequently not.** Backlog is often cancellable and inflated by double/triple-ordering in shortages. A design win is an *option* on revenue: it converts 12–36 months later, at volumes the customer controls, and can be lost at the next platform refresh.

## The metrics that actually matter

Ranges are **indicative only**; own full-cycle history and same-cycle direct peers override them. Definitions/mechanisms: `semiconductors-detail-metrics.md`.

| Metric | Indicative range / test |
|---|---|
| **Fab utilisation** (starts ÷ capacity; infer from shipments, margin bridges, "loadings") | >90% tight/profitable; 80–90% workable; <70–75% = 10+ pts margin compression. Largest short-run margin driver. |
| **Capex intensity** (maintenance vs greenfield vs packaging; vs D&A) | Leading foundry/memory 30–45% peak, high-teens–25% mid-cycle; mature 10–15%; OSAT 15–25%; fabless 1–3%; equipment/EDA 2–5%. Capex < D&A sustained = under-investment. |
| **Depreciation % revenue; equipment life** | Foundry/memory 20–35%; fabless <5% ex-amortisation. 5y life conservative; 6–8y extension — quantify EPS, restate. |
| **WSPM**, 300mm-equivalent (300mm ≈ 2.25x 200mm) | Capacity outgrowing shipments >2–3 quarters presages utilisation/margin trouble. Forecasts must reconcile to capacity. |
| **Blended wafer ASP** | Mix-driven rise healthy; shortage-price rise reverses. Flat volume + falling ASP = destocking. |
| **Advanced-node mix** (≤7/5/3nm vs 16/28 vs ≥40nm) | Rising majority from two newest nodes; one node behind is usually terminal (merchant). Specialty: judge BCD/BiCMOS/SiC/GaN/RF/power, not nm. |
| **Yield / D0 ramp** | New node 30–60% → mature 80–90%+ over 4–8 quarters. Large die disproportionately yield-sensitive. |
| **Cost per good die** | **Cost/transistor no longer falls reliably below ~7nm** (EUV, multi-patterning, masks) — hence chiplets/packaging and profitable mature nodes. |
| **Inventory — own DOI (raw/WIP/FG) + distributor weeks** | Own: fabless 60–100d, IDM/analog 90–130d, foundry 60–90d. Distributor 7–9wk normal, 12+ correction. **Best early warning**; rising FG + channel + flat demand precedes revenue fall 1–3 quarters. Raw/WIP pre-ramp is benign. |
| **Book-to-bill; WFE** (equipment/materials) | >1.0 expansion; <0.9 for 2+ quarters contraction. Backlog 6–12 months normal; WFE swings 30–40% peak-to-trough. |
| **R&D intensity** (+ absolute spend) | Fabless logic 20–35%; analog 12–18%; foundry 7–9%; memory 8–12%; OSAT 3–6%; EDA/IP 30–40%. Tape-out: tens–hundreds of $m. |
| **Customer concentration** (>10% disclosed: ASC 280 / Ind-AS 108) | Top-5 >50% or single >20% belongs in the discount rate. One lost socket = 15–30% of revenue. Captive customer = moat; dual-sourcing/own silicon = countdown. |
| **Design wins / socket life / revenue vintage** | Win→revenue: consumer 9–18m, industrial 2–3y, auto 3–5y; sockets then 7–15y (auto/ind) vs 12–24m (consumer). |
| **Cycle-average FCF** (4–5y) | Fabless 20–35% margin mid-cycle; manufacturers often negative 2–3 build years, positive on average; memory negative at trough normal. |
| **Government incentives / net capex** | Support 25–50% of project cost common. Cash vs announced, clawbacks, grant accounting; restate returns pre-subsidy. |
| **Export / geographic exposure** | Flag >~60% capacity in one country; >~15–20% restricted-market revenue. |

## How to value

**Place the cycle first, then choose the method.** State where the silicon, memory and WFE cycles each are — related but not synchronous — before quoting any multiple. Detail: `semiconductors-detail-valuation-peers.md`.

- **Fabless designers:** **EV/Sales** cross-checked on a growth-plus-FCF-margin frame, **EV/FCF**, **P/E on mid-cycle EPS**. DCF only with an explicit cycle — never straight-line a peak year. Value on GAAP (or add SBC back), fully diluted shares including unvested awards.
- **Foundries and IDMs with fabs:** **EV/EBIT** or **EV/(EBITDA − maintenance capex)**, **P/B against ROE**, and **EV per 12-inch-equivalent wafer of capacity vs greenfield replacement cost** (a valuation floor and barrier measure at once). DCF only with permanently high, cyclical capex and explicit node transitions; terminal value assumes reinvestment at roughly depreciation-plus, not a harvest.
- **Memory (DRAM/NAND/HBM):** commodity bits, price set by supply/demand. **P/B through the cycle** (troughs near/below 1x) and **mid-cycle EPS**; never trailing P/E. Model bit supply growth vs bit demand growth explicitly. HBM is a partial exception — capacity-constrained and contracted ahead — so segment it out.
- **WFE and materials:** **mid-cycle EPS × through-cycle multiple**, cross-checked with **EV/Sales against normalised WFE spend**. Value **installed-base/service and spares revenue** separately — recurring, high-margin, far less cyclical than tools. Do not extrapolate a peak-capex year.
- **OSAT/ATMP:** **EV/EBITDA net of maintenance capex**, ROCE vs WACC, utilisation. Advanced packaging (2.5D/3D, CoWoS-class, fan-out, chiplets) has genuinely better economics than commodity wire-bond — segment it.
- **EDA and IP licensors:** software/royalty businesses. **Recurring revenue, backlog/RPO, net revenue retention, Rule-of-40 frames, EV/FCF, DCF on royalties.** Least cyclical link — design activity continues through downturns.
- **Do not use:** trailing P/E for anything cyclical; trailing EV/EBITDA for a fab owner; PEG on a cyclical peak; dividend discount models; book-value screens for fabless; perpetual-growth DCF without ongoing capex at/above depreciation. **Present bear/mid/bull across a cycle scenario**, not a single point estimate.

## Peer set construction

A valid comparable shares **business model, node/technology position, end market, and cycle exposure**. "Semiconductor" spans 3% and 40% capex intensity and is not a peer set. Never mix:

- fabless vs foundry vs IDM vs OSAT vs equipment vs EDA/IP vs materials vs distributor;
- leading edge (≤5nm) vs mature/specialty (e.g. 180nm BCD/power) — different industries;
- logic vs memory vs analog/mixed-signal vs discrete/power vs sensors;
- end markets — AI/datacentre vs smartphone vs PC vs automotive vs industrial vs consumer (cycles unsynchronised, sharply diverged);
- silicon vs compound semiconductors (SiC, GaN, GaAs, InP) — substrate supply, not lithography, sets the dynamic;
- merchant vs captive/affiliate output at transfer prices.

Also hold constant manufacturing geography (subsidy, cost, export controls), ramp stage, and subsidy treatment (compare pre-subsidy). **Cycle synchronisation is mandatory** — a trough quarter vs a peak quarter is a conclusion about calendars. Normalise to mid-cycle before comparing.

## Sector-specific red flags

Full mechanisms: `semiconductors-detail-red-flags-cycle-india.md`.

- **Channel stuffing:** sell-in revenue while distributor weeks climb; convention change; extended terms/return/price-protection; receivables outgrowing revenue.
- **Depreciation-life extensions** (5 → 6+ years) lifting EPS with no cash effect — quantify and restate.
- **Capex < depreciation for years** at a manufacturer: excellent FCF, usually a skipped, near-irreversible node.
- **Capitalising** pre-production/ramp/development costs; prolonged CWIP deferring depreciation (check Ind-AS 38/IAS 38 vs peers).
- **Non-GAAP excluding recurring items:** SBC, acquisition amortisation, annual "restructuring", write-downs reversing into later margin.
- **Backlog inflation:** double-ordering, cancellable-in-name-only LTAs, prepayments as demand certainty — LTAs renegotiate when demand halves.
- **Design-win language substituting for revenue**; three-year-old wins that are not revenue will not become revenue.
- **Socket quietly lost:** customer in-house silicon, competitor win, falling BOM share, sole- → dual-source.
- **Yield problems disguised as "mix"** on ramp-quarter margin misses.
- **Grant dependency:** IRR only with subsidy, missed milestones, announced-not-received, ROCE-flattering accounting.
- **Write-down asymmetry:** trough write-downs, then zero-basis sales flattering recovery margin — normalise both periods.
- **India re-badging:** no fab/ATMP/chip revenue behind the label; MoU ≠ signed agreement, land, disbursement, equipment orders. Plus pledge, related-party royalty, CARO capital-advance/CWIP comments.

## Cycle and structural context

Detail: `semiconductors-detail-red-flags-cycle-india.md`.

**Silicon cycle:** 3–4 years peak to peak — lead times extend → over-ordering → capacity added on phantom demand → destocking → shipments below consumption → utilisation/margin collapse → capex cut → shortage. **Lead times and distributor weeks turn before revenue, revenue before earnings, earnings before the multiple.** Corrections amplify, not reflect, demand: model supplier + distributor + customer inventory. Trough = inventory days normalising everywhere plus lead times bottoming, not better earnings. **WFE swings harder** (15% capex cut → 30%+ tool-order fall; book-to-bill leads; service revenue cushions). **Memory:** bit supply growth vs bit demand growth sets price; oligopoly discipline has broken repeatedly.

**Structural:** value moves to chiplets, 2.5D/3D packaging and interconnect — **advanced packaging is a bottleneck and valuation driver**; mature nodes stay profitable. Hyperscalers/handset/auto OEMs design own silicon and buy foundry capacity directly (good for foundries, bad for merchant vendors — is the largest customer a prospective competitor?). AI growth concentrates in accelerators/HBM/packaging funded by few buyers: scenario, not trend. Export controls (compute, lithography, equipment, software; entity lists, FDPR, tariffs) can remove revenue without warning; US/EU/Japan/Korea/China/India subsidies build duplicative capacity — good for equipment, mature-node oversupply risk. **Leading-edge geographic concentration is an unhedgeable tail risk** — scenario it.

## India vs global notes

Detail: `semiconductors-detail-red-flags-cycle-india.md`.

India has no operating leading-edge logic fab (as of 2026). Listed exposure is mostly **design services/VLSI** (value like IT services), **EMS/PCB assembly** (contract manufacturing), power/discrete and packaging aspirants, equipment/materials. **Apply those frames, not this one**; reserve this playbook for genuine fab/ATMP/materials.

India Semiconductor Mission: up to 50% of project cost (fabs, display, compound/ATMP/OSAT) plus state support; Design Linked Incentive smaller. Verify approval, disbursement, milestones, clawbacks, cash received — an approval is not a fab. **Ind-AS 20** grants may be deferred income or deducted from asset value (the latter inflates ROCE for a decade — restate to gross). Watch Ind-AS 38 capitalisation, Ind-AS 116 leases, Schedule III CWIP ageing. Utilisation/yield/node/book-to-bill/channel data are rarely disclosed — reconstruct from concall Q&A, MD&A, capacity tables, and **say when a KPI is unavailable**. Check pledge, related-party royalty to overseas partners, CARO 2020, MoU-to-funded gap; normalise crore/lakh, state INR/USD.

Globally: US 10-K/10-Q gives ASC 280 >10% customers and commitments notes. Taiwanese/Korean/Japanese **monthly revenue** is the sector's highest-frequency cycle indicator — use it. Foundry/equipment decks disclose capacity, utilisation, node mix, capex guidance. IAS 20 = same grant choice as Ind-AS 20.

## Checklist

- [ ] Place silicon, memory and WFE cycles, on evidence, before quoting a multiple; classify the model precisely and apply its frame.
- [ ] No trailing P/E for cyclicals (mid-cycle EPS only); no EV/EBITDA for fab owners (EV/EBIT or EV/(EBITDA − maintenance capex)).
- [ ] Decompose margin: utilisation, mix, yield, ASP, depreciation. Utilisation <~75% = margin event. WSPM vs shipments, ASP mix vs price, node mix/roadmap, yield evidence.
- [ ] Capex/revenue and capex/D&A over five years, split maintenance/greenfield/packaging; depreciation policy and any life extension restated.
- [ ] Inventory by raw/WIP/FG, distributor weeks, sell-in/sell-through; equipment: book-to-bill, backlog, push-outs, service share.
- [ ] R&D absolute through cycle; concentration + in-house-silicon risk; win lag, socket life, revenue vintage.
- [ ] Cycle-average FCF vs capex; GAAP, SBC back, net dilution. Grants restated pre-subsidy; geography/export exposure mapped.
- [ ] Commitments note before leverage; leverage on trough EBITDA. Peers matched on model, node, end market, cycle point.
- [ ] India: real revenue vs MoU, ISM/DLI disbursement, Ind-AS 20, CWIP, pledge/royalty. Global: TW/KR/JP monthly revenue.
- [ ] Bear/mid/bull across a cycle scenario, not a single target price.

## Detail Files

- `~/workspace/custom-skills/stock-analysis/references/sectors/semiconductors-detail-metrics.md` — full metric definitions, indicative ranges and why each matters (utilisation, capex, depreciation, WSPM, ASP, node mix, yield, cost per good die, inventory pipeline, book-to-bill, R&D, concentration, design wins, cycle FCF, incentives, export exposure); open with `muse.read` when computing or interpreting a metric.
- `~/workspace/custom-skills/stock-analysis/references/sectors/semiconductors-detail-valuation-peers.md` — valuation method by sub-sector, methods to avoid, and peer-set splits in full; open with `muse.read` when choosing a multiple/DCF or building peers.
- `~/workspace/custom-skills/stock-analysis/references/sectors/semiconductors-detail-red-flags-cycle-india.md` — red flags, silicon/WFE/memory cycles, structural shifts, India policy/accounting/disclosure/governance and global filings in full; open with `muse.read` for forensic checks, cycle placement, or an Indian listing.
