# Valuation detail — SOTP, private market value, replacement cost, sector overrides, India vs US

Detail for `06-valuation.md`. Open when running a non-accounting cross-check (SOTP, private market value, replacement cost/Tobin's q), when the sector playbook may override the generic method, or when India (Ind-AS/NSE-BSE) vs US/global conventions affect an input. Sector playbook paths below are relative to `references/`.

## SOTP, private market value and replacement cost

Multiples and DCFs both start from the same accounting. These three cross-checks do not — which is why at least one belongs in every deep dive.

**Sum of the parts.** Value each segment on its own appropriate method — a multiple where a clean peer set exists, a DCF where it does not — then:

- Capitalise **unallocated corporate costs** as a negative-value stub at the same multiple, rather than ignoring them.
- Deduct **net debt, minorities and pension** at the consolidated level using the bridge in `06-valuation-detail-ev-wacc-dcf.md`.
- Deduct **tax on disposal** wherever the thesis relies on selling an asset carried at historic cost.
- Apply a **holdco/conglomerate discount** and state whether it is structural (poor capital allocation, no intent to unlock) or temporary (a demerger is announced and dated). In India these discounts are structurally wide — 40–70% is common — and have persisted for decades. Assuming one closes is a thesis, not an adjustment.
- Report the **implied stub**: if market cap minus the value of listed stakes is near zero or negative, the operating business is being given away — genuinely interesting when the stakes are liquid and monetisable, a trap when they are not.
- Hunt for **understated assets**: land and property at historic cost, cross-holdings in listed entities, unconsolidated JVs, brands never capitalised, carry-forward tax losses (check usability — s.79 in India on ownership change, s.382 in the US), and a loss-making incubating unit whose losses mask a profitable core.

**Private market value.** What would an informed industrial or PE buyer pay for the whole thing? Anchor on precedent transaction EV/EBITDA in the same sector and geography, including a control premium of typically 20–35%. This behaves like a floor only when the asset is genuinely acquirable — check whether it is. A 60%+ promoter holding, a golden share, a sectoral FDI cap or a regulatory-approval requirement can make a company unbuyable, and the PMV then unrealisable.

**Replacement cost and Tobin's q.** `q = EV ÷ replacement cost of productive assets`. This is the supply-side test and the most useful valuation tool in capacity-driven industries. When q is well below 1, nobody builds new capacity, supply tightens and returns eventually recover; when q is far above 1, new supply is coming and current returns will fade — which is why a commodity producer at a low P/E and a high q is a sell, not a bargain. Use the physical denominators the industry itself uses: EV/tonne (cement, steel), EV/key (hotels), EV/bed (hospitals), EV/MW (power, data centres), EV/subscriber and EV/MHz (telecom), EV/acre or per saleable sq ft (real estate), EV/dwt or broker vessel values (shipping). Compare against current greenfield build cost and recent asset transactions. In deeply distressed situations, run **liquidation value** and net current asset value as the true floor, haircutting receivables and inventory realistically.

## Sector overrides

**The sector playbook overrides the generic defaults in `06-valuation.md`.** Applying a generic P/E across sectors is the valuation equivalent of ranking companies on operating margin.

| Sector | Default method breaks because | Use instead |
|---|---|---|
| **Banks, NBFCs, HFCs** | Debt is raw material; EV and EV/EBITDA are undefined. | P/B and P/ABV against ROE, justified P/B = (ROE − g)/(COE − g), RoRWA, stressed-book scenarios. `sectors/banks.md`, `sectors/nbfc.md` |
| **Life insurers** | Accounting profit is an artefact of new-business strain. | P/EV, VNB multiple, appraisal value. General insurers: combined ratio with P/B. `sectors/insurance.md` |
| **REITs, InvITs, developers** | Depreciation on appreciating assets destroys the earnings base. | AFFO yield, NOI cap-rate spread, NAV; developers on land-bank NAV plus pre-sales. `sectors/realestate-reit.md` |
| **Miners, steel, oil & gas, commodity chemicals** | P/E is inverted across the cycle — lowest at the peak. | Mid-cycle EV/EBITDA, P/NAV at a stated commodity deck, EV per tonne or boe of reserve, cost-curve position. `sectors/metals-mining.md`, `sectors/oil-gas.md`, `sectors/chemicals-cement.md` |
| **Airlines, hotels** | Leases and operating leverage dominate; earnings swing through zero. | EV/EBITDAR, EV per seat-km or per key, fleet replacement cost. `sectors/aviation-hotels.md` |
| **Shipping** | Asset values move faster than earnings. | P/NAV on broker vessel valuations, EV per dwt, mid-cycle charter rates. `sectors/shipping-logistics.md` |
| **Regulated utilities** | Returns are capped by the regulator. | Multiple of regulated asset base, allowed vs achieved RoE, dividend discount model. `sectors/utilities-power.md` |
| **Holdcos, conglomerates, asset managers** | Consolidated multiples blend unlike businesses. | SOTP with an explicit, justified holdco discount; AUM-based multiples for managers. `sectors/holdco-assetmgr.md` |
| **Loss-making growth / new-age** | There is no E for the P/E. | EV/Sales decomposed to an implied steady-state margin, EV/gross profit, cohort unit economics, reverse DCF on the implied margin. |
| **IT services, SaaS** | The growth-versus-margin trade-off is a choice, not a fact. | EV/FCF, EV/Sales against Rule-of-40, retention-adjusted economics. `sectors/it-saas.md` |
| **Pharma** | Value sits in a pipeline with binary outcomes. | Base-business EV/EBITDA plus probability-adjusted rNPV per asset. `sectors/pharma-healthcare.md` |

## India (Ind-AS/NSE-BSE) vs US/global conventions

**India-specific**

- **Units.** Market cap and EV in ₹ crore (1 crore = 10 million; 1 lakh = 100,000). State the unit in every table; mixing crore and million is the most common presentation error in India-focused output.
- **Standalone vs consolidated.** Screeners routinely serve standalone P/E and ROCE for companies whose economics are consolidated. Every valuation input must be consolidated — and the EV bridge must then carry the minority interest consolidation creates.
- **Accounting seams that break the multiple history.** Ind AS 116 lease capitalisation (FY20) lifted EBITDA and EV; the s.115BAA election to a ~25.17% effective tax rate (FY20 onward) lifted EPS. Neither is operating. Restate pre-FY20 years before plotting a ten-year multiple band.
- **Surplus treasury sits in "current investments"** (liquid mutual funds), not in cash. Deduct it in the bridge *and* remove its yield from EBIT.
- **CCPS, CCDs, warrants and ESOP pools** in recently listed companies materially change the diluted count. The share-capital and ESOP notes in the annual report are the source; the exchange filing cover page is not.
- **Promoter holding, pledge and open-offer mechanics.** SEBI's takeover code triggers a mandatory open offer past the 25% threshold with a formula-based price floor; delisting runs through reverse book-building. These create observable floors and ceilings in control situations. High promoter holding with a thin free float can sustain a multiple well above fundamentals — and can collapse it when pledged shares are invoked.
- **Holdco discounts:** structurally wide/durable in India — see SOTP above; never model closing without a named, dated catalyst.
- **Buybacks:** since the October 2024 change, buyback proceeds are taxed in shareholders' hands as deemed dividend, materially altering the buyback-versus-dividend calculus for Indian companies. Verify the current-year treatment before comparing shareholder yield across the India/US boundary.
- **Frictions a gross return ignores:** STT on both legs, exchange charges, stamp duty, GST on brokerage, and LTCG on listed equity above an annual exemption with a higher STCG rate. Verify current-year rates — they have changed repeatedly.
- **Concalls and investor presentations** frequently disclose segment EBIT, capacity, utilisation, order book and per-unit realisations absent from the filing, and these are essential for SOTP and EV-per-unit work. Cite the quarter.
- **CARO 2020** disclosures on related-party loans and unrecorded transactions are a direct cross-check on whether the "surplus cash" you deducted in the bridge is genuinely available to shareholders.

**US/global**

- **10-K, 10-Q, DEF 14A via EDGAR.** Segment data under ASC 280 for SOTP; the Reg G non-GAAP reconciliation sizes the adjusted-versus-GAAP gap for you.
- **SBC is large and must be treated as a cost.** US technology "adjusted EBITDA" and "adjusted FCF" that add SBC back overstate owner returns directly and materially.
- **Leases under ASC 842 (2019)** create the same series break as Ind AS 116, but US GAAP retains the operating/finance distinction in the P&L, so EBITDA is *not* affected identically to IFRS. Check before comparing EBITDA multiples across the standards boundary.
- **Convertibles with capped calls** need careful dilution treatment; the if-converted count in the 10-K may not reflect the hedge.
- **The 2017 US tax change** creates a discontinuity in historical P/E and EV/EBIT series.
- **Negative book equity** is normal in mature US firms after decades of buybacks; P/B is undefined and should be suppressed rather than printed.
- **A 1% excise on net buybacks** (from 2023) slightly reduces buyback yield.
- **NOL usability** is capped after an ownership change (s.382), so a headline NOL balance is worth less than face value in an SOTP.
- **ADRs** carry withholding tax and depositary fees, and the ADR price embeds an FX view — value the underlying in local currency and translate separately.
