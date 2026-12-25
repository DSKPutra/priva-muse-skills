# NBFCs and non-bank lenders — valuation and peer sets (detail)

Detail for `nbfc.md`. Open when building a valuation, choosing multiples, or constructing/defending a peer set.

## How to value companies in this sector

**Primary method — Price to Adjusted Book, anchored to sustainable ROE.**

The canonical relationship is **P/B = (ROE − g) / (COE − g)**. Book value here is the productive asset base — unlike an industrial, where book is sunk cost — and returns are earned directly on it, so the multiple is a function of how far sustainable ROE exceeds cost of equity. A lender earning 12% ROE against a 13% COE should trade *below* 1x book no matter how fast it grows, because growth at sub-COE returns destroys value and forces dilutive issuance. A 22% ROE franchise with a genuine low-cost funding moat can rationally sustain 4–6x book.

Use **adjusted** book (P/ABV), not reported. Deduct: net NPAs not covered by provisions; the uncovered portion of restructured and ARC-sold exposures (including security receipts carried at inflated values); goodwill and intangibles; deferred tax assets that depend on future profits materialising; capitalised sourcing costs. In DM this is framed as **Price/Tangible Book Value paired with ROTE** — the standard for US and European consumer and mortgage lenders.

Indicative 1-year-forward P/ABV bands (India): high-ROE, high-growth, low-credit-cost franchises 3.5–6x; solid secured retail lenders 2–3x; average diversified NBFCs 1.5–2.5x; prime HFCs 1.5–3x; gold-loan lenders 2–3x; sub-scale, high-credit-cost or governance-impaired names below 1x. DM specialty consumer and near-prime auto typically 0.8–1.6x TBV; prime mortgage originators often below book because ROTE sits near COE.

**Secondary methods.**

- **P/E on normalised credit cost.** Never use trailing P/E raw. Rebuild EPS with a through-cycle credit-cost assumption drawn from at least one full downturn, then apply a multiple. This corrects the classic error of buying at 8x peak-cycle earnings just before losses normalise. Indicative Indian bands: 12–18x for average quality, 25–40x for compounders with cycle-tested underwriting.
- **Residual income / excess return.** Theoretically cleanest: value = current book + PV of (ROE − COE) × book, projected with explicit capital consumption for growth. It sidesteps the FCFF problem entirely and makes the ROE-vs-COE spread the explicit driver.
- **FCFE / dividend discount.** FCFE = earnings − equity capital absorbed by RWA growth. This is the correct DCF for a lender. DDM works well for mature, low-growth, high-payout DM lenders.
- **P/AUM (or EV/AUM in DM deal contexts).** Cross-check and the standard M&A benchmark, especially for microfinance, gold-loan and affordable-housing platforms where the franchise is the distribution network. Indian precedent transactions have spanned roughly 1.5–3.5x book or 20–45% of AUM depending on ROA. Useful for loss-making or early-stage lenders where P/E is undefined, but it ignores asset quality completely — never standalone.
- **Sum-of-the-parts for holding structures.** Many Indian NBFC groups hold stakes in AMCs, insurance, broking or housing subsidiaries valued on entirely different conventions (AUM multiples for AMCs, embedded-value multiples for life insurance). Value each on its own basis and apply a holding-company discount — historically 20–50% in India.

**Do not use:** DCF on FCFF, EV/EBITDA, EV/Sales, EV/EBIT, ROCE-based screens, or any multiple with EV in the numerator. Debt is an operating input, so EV is undefined; and CFO is structurally negative for a growing lender. Any EV/EBITDA quoted for an NBFC is a data-provider artefact — say so and discard it.

**Sensitivity discipline.** At 6–10x leverage, a 25bp move in NIM or a 50bp move in credit cost swings ROE by 200–400bps, which can move justified P/B by a full turn. Always present valuation as a NIM × credit-cost grid, never a point estimate. State the COE you assumed (India: 12–14% is the usual working range; DM lenders 9–11%) because the whole framework hinges on it.

## Peer set construction

A valid comparable in this sector shares **asset class, funding profile and regulatory regime** — not merely the "NBFC" label. Get this wrong and every conclusion inverts, because yield, credit cost, opex and leverage all differ by 3–5x across sub-sectors.

Do not mix these:

- **Prime housing finance** (2.5–3.5% NIM, 10–40bps credit cost, 8–11x leverage, 15–25% C/I) with **affordable housing** (5–7% NIM, higher opex, different customer). They are different businesses sharing a regulator.
- **Secured retail** (vehicle, gold, LAP, mortgage) with **unsecured consumer / personal / digital lending**. LGD differs by an order of magnitude, so identical GNPA means completely different capital consumption.
- **Retail granular books** with **wholesale / developer / infrastructure lenders**. Retail fails gradually and statistically; wholesale fails in discrete, lumpy, correlated events. Loss distributions are not comparable and neither are the valuation multiples they deserve.
- **Microfinance** with anything else. Unsecured, joint-liability, politically exposed, geographically clustered, with regulatory rate and multiple-lending caps. It has its own cycle.
- **Gold loans** with other secured lenders. Short tenor, liquid collateral, auction-driven recovery, LTV capped by regulation, and an embedded gold-price sensitivity that no other product carries.
- **Deposit-taking (NBFC-D / thrifts / banks)** with **wholesale-funded NBFCs**. Deposit franchises have structurally cheaper, stickier funding and heavier regulation. Comparing their cost of funds and their multiples is meaningless.
- **Captive / OEM-linked financiers** with independent lenders — their sourcing cost, credit selection and growth are governed by the parent's product cycle.
- **Balance-sheet lenders** with **originate-to-distribute / fee-based platforms and fintech marketplaces**. The latter carry little credit risk and should be valued on earnings or revenue multiples, not book. Be alert to hybrids that claim to be asset-light while retaining FLDG.

Also align: stage of growth (a 40%-growing lender consuming capital vs a mature payer), country and rate cycle, accounting regime (Ind AS/IFRS 9 ECL vs older incurred-loss regimes vs US CECL), and — in India — listed vs unlisted and bank-promoted vs standalone, since parentage materially changes cost of funds.
