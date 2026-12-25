# Infrastructure, EPC, capital goods and defence — detail: valuation and peer construction

Detail for `infra-capitalgoods.md`. All ranges indicative only; a company's own 5–10 year history and closest sub-sector peers override every absolute band.

## How to value companies in this sector

**Sum-of-the-parts (SOTP) is the default, not an optional refinement.** This is the core Indian-market convention and the main departure from a generic checklist. A single consolidated multiple applied to an infra group is almost always wrong, because it prices a capital-light cyclical services business and a finite-life annuity asset with the same number.

Standard SOTP build-up:

1. **Core EPC business** — EV/EBITDA of roughly 7–12x, or P/E of 12–20x on standalone/core earnings, using **mid-cycle rather than peak margin**. The multiple is justified by order-book visibility, working-capital discipline and segment mix, not by growth alone. Names with >2.5x book-to-revenue, sub-100-day working capital and clean cash conversion earn the top of the band; state-government-exposed contractors on 200-day cycles trade at 6–10x P/E and deserve to.
2. **Concession / BOT / HAM / transmission SPVs** — DCF or NPV of free cash flow to equity over the **remaining** concession life, discounted at cost of equity (roughly 12–15% in India). Terminal value must be zero or the residual transfer value only. A common street shortcut is P/BV on invested equity: 0.8–1.2x for operational HAM/annuity assets, 1.0–1.5x for de-risked toll assets with proven traffic, and below 1.0x (often 0.3–0.6x) for under-construction or traffic-disappointing assets. **Never apply a P/E to a concession** — the asset amortises to zero by design.
3. **Real estate / land bank, listed investments, InvIT and subsidiary stakes** at market or NAV, with a holding-company discount of 20–30% where relevant.
4. **Less net *recourse* debt at the parent.** SPV non-recourse debt is already embedded inside the SPV equity value — deducting it again double-counts.

**Why EV/EBITDA for assets and earnings multiples for services.** Operating infrastructure assets are capital-intensive with heavy D&A and different leverage, so EV/EBITDA neutralises capital structure and depreciation policy. The EPC arm is asset-light and its "capital" is working capital, so earnings-based multiples and core ROCE are more informative there.

**Developed-market conventions differ.**

- **E&C services firms** (AECOM, Jacobs, WSP, Stantec, Fluor, Quanta) are valued on **EV/EBITA** — not EBITDA, because acquisition intangible amortisation is deliberately included for serial acquirers — at roughly 8–14x, and on P/E on adjusted EPS at 15–25x. Margins and multiples are computed on **Net Service Revenue**, excluding pass-through subcontractor cost.
- **Backlog multiples** (EV / backlog, typically 0.2–0.6x) are a cross-check only, never primary — backlog is at contract value, not gross profit.
- **Regulated infrastructure** (transmission, water, regulated-till airports) is valued on **Regulated Asset Base**: EV/RAB, where 1.0x means the market pays exactly the allowed asset base and any premium is a bet on beating the allowed return or on RAB growth. Applies to UK/EU utilities, Indian TBCB transmission and regulated airports.
- **Toll roads and yield assets** globally trade on EV/EBITDA (10–16x for concession operators) plus DCF on remaining life.
- **Defence primes** are valued on P/E and EV/EBITDA with a visibility premium (global primes historically ~15–22x earnings; Indian defence PSUs have re-rated far above that on order-book and indigenisation narratives). Free cash flow conversion and the signed-vs-pipeline split matter more than backlog headline.

**India-specific instruments.** InvITs (transmission and highway vehicles, including NHAI's sponsored trust) are valued on **distribution yield versus the 10-year G-Sec spread** (typically 250–450bps), on NDCF (net distributable cash flow) per unit, DPU growth, and P/NAV — the same logic as FFO/AFFO and cap rates for REITs. This also gives you the right way to value a developer's mature assets: **at the price a yield vehicle would pay, not at book.**

**Multiples to avoid.** P/B on an asset-light EPC (book is mostly stranded working capital); trailing P/E at cycle peak; EV/Sales (revenue is a POC estimate and includes pass-through); and any consolidated DCF that assumes perpetual-growth terminal value while a large share of assets have contractually finite lives.

**Cross-checks worth running.** Replacement-cost and per-unit metrics (EV per lane-km, per ckt-km, per MW, per MTPA of installed capacity) for asset owners; and **market cap ÷ order book** as a sanity screen — a contractor trading at 1.5x its order book on 6% margins is pricing in a decade of flawless execution.

**Product capital goods are valued completely differently.** Quality Indian capital-goods franchises with MNC parentage and high aftermarket share have long traded at 40–70x earnings against 8–25x for global peers, driven by scarcity value, negative working capital, cash-rich balance sheets and domestic-capex-cycle positioning. Do not benchmark these against EPC contractors, and do not assume the Indian premium is available on a developed-market listing of the same parent.

## Peer set construction

The commonest analytical error in this sector is a peer table that mixes business models. Build the peer set on **contract structure and client type**, not on the exchange's sector label.

Splits that must not be mixed:

- **Contractor vs concession owner vs product OEM.** Three different return profiles, capital intensities and valuation frameworks. A company that is all three requires three separate peer sets, one per segment, reassembled in SOTP.
- **Vertical.** Roads, water/irrigation, T&D and transmission, railways/metro, buildings and factories, urban infra, oil & gas and refinery LSTK, marine and dredging, tunnelling, defence. Margins, working-capital cycles, competitive intensity and PQ barriers differ by a factor of two or more across these.
- **Client type.** Central agencies (NHAI, PGCIL, Railways, NTPC, MoD) vs state departments (PWD, irrigation, municipal bodies) vs private capex vs export/EPC-abroad. This single variable often explains more of the working-capital and ROCE difference between two "road contractors" than anything about their operations.
- **Contract structure.** LSTK/fixed-price vs item-rate vs cost-plus vs EPC-with-escalation. Also the pass-through content, which mechanically sets the margin optics.
- **Scale and PQ tier.** A contractor qualified for a single project of a few hundred crore competes in a fundamentally different, more commoditised market than one qualified for multi-thousand-crore tunnels or HV transmission. Do not put them in one table.
- **Defence PSU vs private defence.** Nominated-order PSUs with cost-audit pricing are not comparable to private primes winning competitive tenders, and neither is comparable to a defence-adjacent components supplier.

Normalisation steps before any cross-company comparison:

1. **Rebuild margin on a comparable revenue base.** Where disclosed, strip pass-through/free-issue material to get an NSR-equivalent. Where not disclosed, do not compare margin at all — compare EBITDA per unit of core capital employed and cash conversion instead.
2. **Use standalone/core numbers, not consolidated**, for the contracting comparison; handle SPVs separately.
3. **Match the point in the order-execution cycle.** A company one year into a large new backlog and one in the final year of an old one show different margins for reasons unrelated to quality.
4. **Compare working-capital days on the full definition** (contract assets + retention included), or the comparison is worthless.
5. **Global comparisons:** compare Indian EPC to global E&C services only on cash conversion, book-to-bill and ROCE — never on margin, since NSR-based DM margins are structurally higher on a smaller revenue base.
