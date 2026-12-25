# Waste/environmental — valuation and peer construction in full

Detail for `waste-environmental.md`. Open when valuing a company or building/checking a peer set.

## How to value companies in this sector

**Primary — EV/EBITDA with environmental liabilities added to enterprise value.** Use EBITDA rather than earnings because D&A is estimate-driven (airspace amortisation rates, acquired-intangible amortisation) and capital structures differ. But the standard EV is wrong here. Construct:

> **Adjusted EV = market cap + net debt + closure/post-closure liability + remediation reserves + unfunded financial assurance + pension deficit + minorities − equity-accounted stakes at value**

Use the recorded liability as the minimum; where the discount rate looks aggressive relative to peers or to the market rate on comparable-duration debt, re-discount the undiscounted disclosure yourself and use that. State which you used. Indicative multiples: high-quality integrated solid waste in developed markets 11–15x adjusted EV/EBITDA; non-integrated collection-only 6–9x; hazardous and specialty waste 8–12x; recycling-led lower and cycle-dependent; Indian concession-based operators 6–10x. Indicative only, and the spread within each band is explained mostly by internalisation rate and contracted-revenue share.

**Co-anchor — FCF yield on honest maintenance capex.** Because these are cash-compounding businesses with modest growth, FCF yield is often more decision-useful than the multiple. Compute FCF after maintenance *and* landfill development capex (see `waste-environmental-detail-metrics.md`), and compare to the company's own definition. A gap between the two definitions of more than a couple of points of revenue is itself a finding. Cross-check FCF yield against the ten-year government bond in the same currency; the sector's claim to a premium multiple is a bond-like, inflation-linked cash stream, so that spread is the real question.

**Asset-based — value per unit of airspace and per tonne of annual capacity.** Permits cannot be reproduced, so private-market transaction evidence in currency per remaining cubic yard (or tonne) of permitted airspace, and per tonne of annual disposal or collection volume, gives a replacement-value floor that is genuinely informative — unusual for a services business. Useful for cross-checking a roll-up's acquisition prices against public trading multiples, and for judging whether an old, nearly depleted asset base is being valued as though it were perpetual.

**DCF — the correct primary method for a single landfill or a concession, and a useful discipline for the group.** Model a landfill explicitly as a depleting asset: volume over remaining permitted life, gate rate escalating at contracted or historical rates, then the closure spend and 30-plus years of post-closure monitoring as explicit negative cash flows after the site stops accepting waste. Never apply a perpetuity growth rate to a landfill with a finite airspace estimate — that single error is responsible for a large share of the sector's mis-valuations. For concessions, model to the end of the concession term with a terminal value equal to the contractual residual or transfer value, which is frequently zero.

**Concession and annuity structures — value the contract, not the company.** For Indian MSW, waste-to-energy and hybrid-annuity wastewater projects, build a project-level equity cash-flow model over the concession term and solve for equity IRR against cost of equity, then sum SPVs and deduct holdco debt and costs. The logic is identical to a HAM road; cross-reference `references/sectors/infra-capitalgoods.md`. The critical input is not tariff but collection probability from the municipal counterparty.

**Sum-of-the-parts — the default for anything mixed.** A group with solid waste services, a hazardous-waste business, an environmental-remediation consultancy, a waste-to-energy IPP and an equipment-manufacturing arm must be valued piece by piece on each piece's own convention. A single blended multiple across those is arithmetic without meaning.

**Do not use:** unadjusted EV/EBITDA (understates by excluding closure and remediation obligations); P/B (permits carry no meaningful book value; goodwill dominates in roll-ups); standalone P/E (distorted by amortisation policy, ARO revisions, remediation charges and divestiture gains); EV/Sales across companies with different line-of-business mix or different gross-vs-net revenue recognition; DDM; and any single national multiple applied to a company whose market positions are heterogeneous — decompose or state the limitation.

## Peer set construction

A valid comparable shares *degree of vertical integration, waste stream, contract structure and regulatory regime*. Label similarity is worthless: "waste management" spans a landfill monopoly and an asset-light broker.

**Splits that must never be mixed:**

- **Integrated (owns disposal) vs collection-only vs pure disposal vs brokers.** Integrated operators earn the disposal margin; collection-only companies pay it away; pure landfill/transfer companies have higher margins and shorter effective asset lives; brokers gross up revenue for third-party disposal they never touch and show low single-digit margins on inflated revenue. Their EBITDA margins are not on the same scale and should never appear in one table.
- **Municipal solid waste vs hazardous/industrial (RCRA Subtitle C or Indian HOWM Rules) vs medical/biomedical vs E&P and radioactive waste.** Different permitting difficulty, different pricing power, and completely different liability tails. Hazardous waste commands higher margins precisely because the permit and the liability are heavier.
- **Waste services vs waste-to-energy IPPs vs equipment manufacturers.** WtE profit is largely a power tariff or PPA (`utilities-power.md`); equipment is order-book capital goods (`infra-capitalgoods.md`). Both are routinely bundled into "environmental services" indices and both destroy a peer set.
- **Landfill-led markets vs incineration-led markets.** In much of northern Europe and Japan, landfilling is effectively prohibited or heavily taxed; airspace is irrelevant and the moat is incinerator permits plus district-heating offtake. Comparing a US or Indian landfill operator to a European WtE operator on EV/EBITDA compares two different assets.
- **Franchise/contract-heavy vs open-market commercial-heavy.** Different growth ceilings, different pricing mechanics, different re-bid risk profiles.
- **Recycling-exposed on revenue-share vs fee-for-service.** One is a commodity business; the other is a service annuity.
- **Water: regulated utilities vs contract O&M operators vs EPC builders vs technology/product companies.** Four different playbooks behind one word.
- **India-specific: concession/BOT SPV operators vs asset-owning private operators vs EPC contractors to municipal bodies.** Under Ind-AS service concession accounting the first group's reported revenue and margin are an artefact of the accounting model chosen, not of operations — see `waste-environmental-detail-red-flags-cycle-india.md`.

**Also align:** market density (a metro-focused operator and a rural one are not comparable regardless of size); accounting regime (ARO discount rates, airspace estimation practice and remediation-reserve conventions differ enough between US GAAP, IFRS and Ind-AS to make margins and multiples non-comparable without adjustment); fiscal year; the share of revenue from acquisitions in the last three years; and revenue recognition gross vs net of third-party disposal.

Aim for 4–8 peers. State the basis in the report, and benchmark every metric twice — against peers and against the company's own 5–10 year record.
