# Clinical-stage biotech — valuation and peer construction in full

Detail for `biotech-clinical.md`. Open when building an rNPV, reverse/scenario valuation, or constructing/defending a peer set.

## How to value companies in this sector

The task is to value a portfolio of options on future cash flows that do not yet exist. Only methods that make probability, timing and the exclusivity cliff explicit are usable.

**Primary — rNPV, built asset by asset, then summed.** For every programme in the pipeline:

> Asset rNPV = Σ<sub>t</sub> [ PoS × (peak-sales-derived net revenue<sub>t</sub> − COGS<sub>t</sub> − SG&A<sub>t</sub> − royalties owed<sub>t</sub>) × (1 − tax) ] / (1+r)<sup>t</sup> − Σ<sub>t</sub> [ P(reaching that stage) × remaining development cost<sub>t</sub> ] / (1+r)<sup>t</sup>

Then: **Company value = Σ asset rNPV + net cash + PV of committed non-contingent milestone receipts − PV of unallocated G&A over the development period − expected financing dilution cost.** Model revenue only to loss of exclusivity and let it collapse; no perpetuity, no terminal growth. Risk-adjust the cost lines at their own probability of being incurred, not at the approval probability — a Phase III that will only run if Phase II succeeds should be weighted at the Phase II success rate. Discount at 10–14% for a diversified clinical-stage pipeline, higher for single-asset, first-in-class or pre-clinical situations; do not additionally haircut the discount rate for scientific risk, which is already in the PoS (double-counting risk is the most common technical error in these models).

**Sum-of-the-pipeline plus cash is the reporting format.** Present a table of assets with PoS, unrisked NPV, rNPV and per-share contribution, then net cash and central costs as separate lines. This makes the valuation auditable and shows immediately how concentrated the value is — which is usually the most important output.

**Comparable transaction multiples per asset.** Benchmark against precedent licensing and M&A deals for assets at the same phase, in the same indication and modality: upfront payment per Phase I / Phase II / Phase III asset, total acquisition value per programme, deal value as a multiple of risk-adjusted peak sales, and royalty rates struck for comparable mechanisms. Deal comparables are the market's revealed price for exactly this kind of risk and are far more relevant than any equity multiple. Adjust for territory, retained rights and whether the acquirer was strategically motivated by a specific patent cliff.

**Reverse valuation — solve for the implied probability.** Strip net cash from market capitalisation, subtract the rNPV of secondary assets, and divide the residual by the unrisked NPV of the lead asset. The result is the probability of success the market is paying for. Compare it to the phase base rate and to the trial's design quality, and state the comparison explicitly in the output. This converts "expensive or cheap" into a testable claim and is the single most useful discipline in the sector.

**Scenario valuation, because the distribution is bimodal.** Compute the share price in the success case (rNPV at PoS = 1, less remaining dilution) and in the failure case (usually net cash per share, less continuing burn and any restructuring cost, plus residual value of the remaining pipeline). An expected value between the two describes a price the stock will never trade at after the readout. Report the pair and the probability weight, not just the mean.

**Real options / decision-tree framing where staging matters.** A pipeline is a sequence of abandonment options: management pays for the next stage only if the current one succeeds. A decision tree over phase transitions, or a simple binomial option framing on a single asset, captures the value of the right to abandon that a static rNPV understates. Useful mainly for high-volatility, early-stage or platform situations; do not let it become a black box.

**Secondary cross-checks.** EV/cash and negative-EV screening; EV per clinical-stage programme; price to risk-adjusted peak sales; the cost and time it would take a competitor to replicate the pipeline from scratch; and, for platform companies, the PV of the partnership economics already signed as a floor on platform value.

**Do not use, in any form:** P/E, forward P/E, PEG, EV/EBITDA, EV/EBIT, EV/Sales, P/S, P/B as a valuation anchor, ROCE or ROIC screens, dividend yield, FCF yield, or a DCF with a terminal growth rate. Each is either undefined or actively inverted here, and reporting any of them — even with a caveat — invites a comparison that cannot be made.

---

## Peer set construction

A valid comparable shares **phase, modality, therapeutic area and funding position**. "Biotech" is not a peer set; it is a listing category containing companies whose risk profiles differ by an order of magnitude.

Splits that must never be mixed:

- **Clinical-stage vs commercial-stage.** The moment there is product revenue, the entire framework changes and the company belongs in `pharma-healthcare.md`. A pre-revenue developer and a newly commercial one are different instruments.
- **Phase band.** Pre-clinical/Phase I, Phase II, and Phase III/filed are three distinct risk classes with roughly 8%, 15–30% and 50–60% cumulative success respectively. Comparing EV per programme across them is meaningless.
- **Modality.** Small molecule, monoclonal antibody, bispecific, ADC, peptide, oligonucleotide, cell therapy, gene therapy, vaccine and radioligand differ in development cost, manufacturing complexity, COGS at launch, regulatory pathway, exclusivity length and IRA treatment. Cell and gene therapy in particular carry manufacturing and durability risks that no antibody peer shares.
- **Therapeutic area.** Oncology, CNS, rare disease, immunology, metabolic and infectious disease have materially different base rates, trial sizes, placebo-response problems and payer dynamics. A CNS asset and a haematology asset at the same phase are not equally risky.
- **Single-asset vs platform.** A single-asset company is a binary event with a date on it. A platform company is a portfolio whose value depends on whether the platform itself is validated — ideally by a partnership someone else paid for. Never blend them in one multiple.
- **Partnered vs wholly owned.** A partnered asset carries less financing risk and less upside; the royalty and milestone structure changes the economics so much that the same molecule is worth very different amounts in the two structures.
- **Funding position.** A company with eight quarters of runway and one with three are priced on different things — the second is priced on financing terms, not science. Do not read the second as "cheap" relative to the first.
- **Origin of the asset.** Internally discovered vs in-licensed. In-licensed assets carry upstream royalty and milestone obligations that reduce the economics materially and are easy to miss.
- **Listing venue and shareholder base.** Nasdaq/NYSE biotech, European listings, and NSE/BSE innovator entities differ in disclosure requirements, specialist-investor depth, index inclusion and the availability of follow-on financing. A US-listed peer's multiple does not transfer to an Indian-listed R&D entity or vice versa.
- **IPO'd vs reverse-merged/de-SPAC'd shells.** Different governance quality, different overhang structures, different warrant and earn-out complexity.

Also align on catalyst proximity — a company two months from a Phase III readout trades on a different basis from an identical company two years out — and on whether the valuation is stated pre- or post-money for any announced but unclosed financing. Peer sets here should be small and honest: **three to six genuine comparables beats fifteen tickers sharing a sector tag**, and where no clean peer exists, precedent licensing transactions for similar assets are a better benchmark than any listed company.
