# Semiconductors — red flags, cycle, India and global filings in full

Detail for `semiconductors.md`. Open when checking forensic flags, placing the cycle, or analysing an Indian listing / global filing.

## Sector-specific red flags

**Channel stuffing and the sell-in/sell-through gap.** Revenue recognised on shipment to distributors while distributor inventory weeks climb is borrowed revenue that reverses violently. Watch for: distributor weeks rising while revenue grows; a change in revenue recognition convention; extended payment terms or expanded return/price-protection rights; and receivables growing materially faster than revenue. This is the most common way a semiconductor company delays admitting a correction.

**Depreciation-life extensions and reclassification.** Extending fab equipment life from 5 to 6+ years, or moving tools between asset classes, lifts EPS with zero cash effect. Legitimate for genuinely long-lived mature-node tools; a warning sign at the leading edge. Quantify the EPS impact and restate.

**Capex falling below depreciation for multiple years at a manufacturer.** Reads as excellent FCF and is usually a decision to skip or delay a node. It is close to irreversible — re-entering a node you sat out requires both capital and a customer base that has already migrated.

**Capitalising costs that should be expensed.** Pre-production fab costs, ramp-up losses, and development spend capitalised into CWIP or intangibles; also watch for prolonged accumulation in capital work-in-progress without transfer to fixed assets, which defers depreciation. Under Ind-AS 38 / IAS 38, development capitalisation is permitted on criteria; check whether a peer group expenses the same spend.

**Non-GAAP that excludes recurring items.** SBC, acquisition amortisation, "ramp-up costs", "restructuring" that recurs annually, and inventory write-downs that later reverse into margin as the written-down stock is sold (which inflates a future quarter's gross margin — a real and recurring pattern worth checking after any large write-down).

**Backlog and order-book inflation.** Double-ordering across suppliers during shortages, non-cancellable-in-name-only agreements, and "long-term supply agreements" or customer prepayments presented as demand certainty. Ask what happens to the LTA if the customer's end demand halves — usually it is renegotiated.

**Design-win language substituting for revenue.** Companies late in a socket cycle emphasise pipeline, wins and "engagements" precisely when converting revenue is weakening. Check the lag: if wins announced three years ago have not become revenue, they will not.

**Single-socket dependency being quietly lost.** The signals are subtle and lead the financials: a customer announcing in-house silicon, a competitor's win at the same customer, declining share of a customer's bill of materials, or the supplier moving from sole- to dual-source. None of this appears in the accounts until the revenue is gone.

**Yield problems disguised as mix.** Gross margin missing guidance during a ramp, attributed to "product mix", when the real cause is a slow yield curve on a new node. Cross-check with customer commentary and with whether the ramp schedule slipped.

**Government-grant dependency and clawbacks.** A project whose IRR only works with subsidy, milestone conditions that may be missed, grants announced but not received, and grant accounting that flatters ROCE. Check the cash flow statement for actual receipts against announced amounts.

**Inventory write-down asymmetry.** Large write-downs at the trough (understating cost) followed by sale of that inventory at zero cost basis (overstating recovery margins). Normalise gross margin across both periods.

**India-specific.** Companies re-badging themselves as "semiconductor" plays with no fab, no ATMP line and no chip revenue — verify the actual revenue mix and whether an announced MoU has converted into a signed agreement, a land allotment, disbursed incentive, and equipment orders. Also check promoter pledge, related-party technology-licence and royalty payments to an overseas partner, CARO comments on capital advances and CWIP, and whether announced capacity is a policy application or a funded project.


## Cycle and structural context

**The silicon cycle.** Historically 3–4 years peak to peak, driven by the mismatch between capacity added in 24–36 month lumps and demand that moves continuously. The classical sequence: lead times extend → customers over-order and build safety stock → suppliers read the double-ordering as demand and add capacity → end demand normalises → channel destocks → shipments fall far below consumption → utilisation and margins collapse → capex is cut → the next shortage. **Lead times and distributor inventory weeks turn before revenue; revenue turns before earnings; earnings turn before the multiple re-rates.** Know which of these you are looking at.

**The inventory correction specifically.** Corrections are amplification events, not demand events. Because the channel holds several weeks of stock and customers hold their own, a modest slowdown in end demand produces a disproportionate collapse in supplier shipments while the pipeline drains, then a disproportionate snap-back when it refills. **Do not model a correction as a demand forecast** — model the pipeline. The reliable trough signal is inventory days normalising across supplier, distributor and customer simultaneously, plus lead times bottoming, not an improvement in reported earnings.

**The WFE cycle rides on top and swings harder.** Equipment orders are the derivative of customer capex plans, so a 15% cut in foundry capex can mean a 30%+ decline in tool orders, and the reverse on the way up. Book-to-bill is the leading indicator. Service and installed-base revenue is the shock absorber.

**Memory runs its own cycle.** Bit supply growth (from both new fabs and node migration, which yields more bits from the same wafers) against bit demand growth sets price, and price moves multiples in both directions. Oligopoly discipline moderates the amplitude but has broken repeatedly.

**Structural: node economics have changed.** Cost per transistor no longer falls reliably with each shrink; EUV tools, multi-patterning, mask sets and design costs have risen faster than density gains for many designs. The industry response — chiplets, 2.5D/3D advanced packaging, heterogeneous integration — moves value toward packaging and toward whoever controls the interconnect. Consequence: **advanced packaging capacity is now a genuine bottleneck and a valuation driver in its own right**, and mature nodes remain highly profitable rather than obsolete.

**Structural: customer disintermediation.** Large end-customers (hyperscalers, handset and auto OEMs) increasingly design their own silicon and buy foundry capacity directly. This is good for foundries and packaging, bad for merchant chip vendors selling into those same accounts. Check whether a company's largest customer is also a prospective competitor.

**Structural: AI demand concentration.** A large share of recent industry growth is concentrated in datacentre accelerators, HBM and the advanced packaging and networking around them, funded by a small number of buyers. That concentration is both the growth story and the principal risk: a capex pause at a handful of customers propagates through the entire leading-edge chain. Treat it as a scenario, not a trend line.

**Regulation and geopolitics.** Export controls on advanced compute, lithography tools and, increasingly, on manufacturing equipment and design software, are now a first-order determinant of addressable market and can change without commercial warning. Entity-list additions, licence requirements, foreign direct product rules, outbound investment screening and tariffs all bear directly on revenue. Simultaneously, large subsidy programmes (US, EU, Japan, Korea, China, India) are deliberately building duplicative capacity, which is supportive for equipment vendors and a medium-term oversupply risk for manufacturers, especially at mature nodes. **Geographic concentration of leading-edge capacity in a single strait-adjacent region is an unhedgeable tail risk** — handle it explicitly in scenarios rather than by ignoring it.


## India vs global notes

**The listed universe is different from the global one — check what the company actually does.** India has no operating leading-edge logic fab (as of 2026). The listed "semiconductor" exposure is overwhelmingly: chip *design services* and VLSI engineering (people businesses, valued like IT services — headcount, utilisation, billing rate, attrition, not wafer economics), EMS and PCB assembly (contract manufacturing economics), power/discrete and packaging aspirants, and equipment/materials suppliers. **Apply the design-services or EMS frame to those, not this one.** Reserve this playbook for genuine fab, ATMP/OSAT and semiconductor-materials businesses.

**Policy framework (India-specific).** The India Semiconductor Mission provides fiscal support of up to 50% of project cost for fabs, display fabs, compound-semiconductor/ATMP/OSAT units, with state governments layering additional support; the Design Linked Incentive scheme supports design companies on a smaller scale. For any company citing these: verify approval status, the actual disbursement schedule, milestone and employment conditions, clawback provisions, and how much has been received in cash versus announced. An approval is not a fab.

**Accounting (Ind-AS).** Government grants follow **Ind-AS 20** — an entity may present a capital grant either as deferred income released to P&L over the asset's life or as a deduction from the asset's carrying amount. The second materially inflates reported ROCE for a decade. **Identify the policy and restate to gross cost for comparability with global peers.** Development-cost capitalisation under Ind-AS 38 mirrors IAS 38; check it against peer treatment. Leases under Ind-AS 116 bring tool and building leases on balance sheet. Watch capital work-in-progress ageing disclosures (Schedule III requires a CWIP ageing and completion schedule) — prolonged CWIP with slipping completion dates is a direct read on project execution.

**Disclosure gaps (India).** Indian filings rarely disclose fab utilisation, wafer starts, yield, node mix, book-to-bill or channel inventory. You will often have to reconstruct these from the concall transcript, the annual report's management discussion, capacity tables in the directors' report, and industry sources. **If a KPI is unavailable, say so explicitly rather than substituting a financial ratio for it.** Concalls are the richest source of operational commentary; read the Q&A, not just the prepared remarks.

**India-specific governance items.** Promoter holding and pledge levels; related-party transactions, especially technology licences, royalty and off-take arrangements with an overseas technology partner (common in Indian fab and ATMP joint ventures — check whether the royalty is arm's-length and whether it scales with volume); CARO 2020 reporting on capital advances, loans to related parties and use of borrowed funds; and the gap between announced MoUs and signed, funded, land-allotted, equipment-ordered projects. Figures are in crore/lakh — normalise before any cross-border comparison, and state the INR/USD rate used.

**Global filings (US/EU/Asia).** US 10-K/10-Q under GAAP via EDGAR: expect segment reporting (ASC 280) including disclosure of any customer above 10% of revenue, extensive risk factors on export controls and concentration, and detailed commitments notes covering purchase obligations and capacity agreements. Taiwanese, Korean and Japanese manufacturers disclose **monthly revenue**, which is the highest-frequency real-time cycle indicator available anywhere in the sector — use it. Foundries and equipment makers also disclose capacity, utilisation commentary, node-mix revenue splits and capex guidance in quarterly decks that have no Indian equivalent. IFRS filers under IAS 20 face the same grant-presentation choice as Ind-AS filers; check it the same way.
