# Pharma and healthcare — valuation and peer sets

Detail for `pharma-healthcare.md`. Open when building a valuation or constructing/defending a peer set.

## How to value companies in this sector

There is no single method. **The sub-sector dictates the tool**, and using the wrong one produces confident nonsense.

### Clinical-stage biotech (no product revenue)
Risk-adjusted NPV (rNPV/eNPV), built asset by asset. For each programme: bottom-up epidemiology peak sales, net of gross-to-net, × cumulative probability of success from the current phase, discounted at 10–14% (higher for single-asset or first-in-class), with the patent/exclusivity cliff modelled explicitly and revenue collapsing to near zero after LOE — **no perpetuity**. Sum the assets, subtract PV of unallocated G&A and expected future financing dilution, add net cash. Cross-checks used in practice: EV/cash (to find negative-EV situations), EV per programme, price-to-risk-adjusted-peak-sales (0.5–2x), and comparable licensing-deal economics (upfront + milestones + royalty %). **Do not use** P/E, EV/EBITDA, P/B, or a DCF with terminal growth — all are inapplicable.

### Commercial innovator pharma
P/E on core EPS (adding back acquired-intangible amortisation), EV/EBITDA, and a DCF that models the in-line portfolio to LOE *plus* a separately risk-adjusted pipeline — effectively a sum-of-the-parts of a melting ice cube plus an option. Terminal growth must be low (0–2%) because patents expire; this is precisely why large-cap pharma structurally trades at a discount to other high-margin businesses, and mistaking that discount for cheapness is a classic error. Developed-market ranges have historically run ~10–16x core EPS and ~8–13x EV/EBITDA, with the multiple driven almost entirely by 5-year LOE exposure and pipeline depth. US IRA Medicare price negotiation and EU international reference pricing now sit inside the terminal-value assumption, not outside it.

### Generics and Indian pharma
Consolidated P/E remains the headline convention (quality Indian names have historically traded ~22–35x forward core EPS, mid-caps 15–22x), but the real work is a **sum-of-the-parts by segment**, because segments deserve very different multiples. Indicative, historical, and cycle-dependent:

| Segment | Indicative EV/EBITDA | Why |
|---|---|---|
| India branded formulations | 25–35x | Annuity-like, prescriber moat, price/mix pricing power |
| CDMO / CRAMS | 20–35x | Long contracts, high switching costs, innovator stickiness |
| Complex generics / specialty | 15–25x | Limited competition, defensible for years |
| API | 10–15x | Cyclical, China-price exposed, commoditising |
| Emerging markets / RoW | 10–15x | Fragmented, FX-exposed, distributor-dependent |
| US plain generics | 7–12x | Price-erosion treadmill, binary FDA risk, 3-consortium buyer power |

Always strip one-off exclusivity profits out of the base before applying any multiple, and haircut or separately value plants under regulatory action. Prefer EV/EBITDA over P/E where acquisition amortisation is large. P/B and dividend yield are close to useless.

### Hospitals and providers
EV/EBITDA is primary, stated consistently pre- or post-Ind AS 116/IFRS 16. Historically the convention was **EV/EBITDAR** (rent-adjusted) precisely so owned-property and leased operators could be compared — that logic still applies, so restate to a rent-inclusive basis before comparing an asset-light operator to an owner. Because ramping units depress consolidated numbers, the more accurate approach is a unit-level DCF or a two-part valuation: mature units on a full multiple, plus new units carried at or below invested capital until they cross breakeven. Cross-checks: EV per operational bed, EV per *mature* bed, and replacement cost (which also captures the land, licence and clinical-talent barrier to entry). Indian listed chains have traded roughly 18–30x EV/EBITDA (premium names higher); large US for-profit operators far lower, ~7–10x — reflecting payer-mix and reimbursement risk, not lower quality. **P/E is poor here** because heavy depreciation on new units distorts it for years. Diagnostics chains: EV/EBITDA (India historically 25–40x, compressing as competition and online-aggregator pricing intensify), supported by same-store growth and revenue per patient. Healthcare real estate in REIT structures: FFO/AFFO and cap rates, never EBITDA multiples.

### Cross-cutting rules
- Capitalise compliance risk explicitly: a plant under warning letter should be valued at a discount or excluded from the base entirely.
- Treat regulated-price exposure (DPCO/NLEM in India, IRA and reference pricing abroad) as a **permanent margin cap**, not a cyclical headwind.
- Never apply a peak-cycle multiple to peak-exclusivity earnings — that error compounds two mistakes in the same number.
- For a mixed group, valuing on consolidated EBITDA alone will systematically misprice it; the segment mix *is* the valuation.

---

## Peer set construction

A valid comparable shares **business model, end-market regulator, and stage of capex cycle** — not merely the word "pharma".

Splits that must never be mixed in one peer set:
- **Innovator vs generic vs API vs CDMO vs provider.** Different revenue durability, different capital intensity, different multiples. A CDMO compared to a generics maker on EV/EBITDA is meaningless.
- **US-exposed vs India-domestic-only.** FDA binary risk, price erosion and litigation exposure are present in one and absent in the other. A domestic-branded pure play deserves a structurally higher multiple.
- **Clinical-stage vs commercial biotech.** Once there is product revenue, the entire valuation framework changes.
- **Owned-real-estate vs leased vs O&M hospitals.** Compare only on EBITDAR and ROCE, never on EBITDA margin or D/E.
- **Mature-network vs expansion-phase providers.** A chain with 80% mature beds and one with 40% are at different points on the same curve; compare mature-unit metrics, not consolidated ones.
- **B2C vs B2B diagnostics.** B2B/reference-lab revenue carries lower margin and worse receivables; a blended margin comparison is misleading.
- **Acquisitive vs organic pharma.** Any ROCE, ROE or reported-EPS comparison across this line is invalid without normalising for goodwill and acquired-intangible amortisation.

Also normalise for: R&D intensity (or restate margins at a common R&D%), one-off exclusivity contribution in the base year, IFRS 16 treatment, and geographic revenue mix. Peer sets here are usually small — three to six genuine comparables beats fifteen loosely related tickers, and where no clean peer exists, the company's own 5–10 year history becomes the primary benchmark.
