# Power / regulated utilities — valuation and peer set (detail)

Detail for `utilities-power.md`. Open when building a sum-of-the-parts or multiples, or constructing/defending a peer set.

## How to value companies in this sector

Utilities are valued as **regulated capital stocks and contracted cash-flow streams**, not as earnings multiples. A diversified utility must be valued sum-of-the-parts; a single blended P/E on such an entity is close to meaningless.

**1. EV/RAB (or P/RAB) — primary for regulated networks.** The tool of choice for UK/EU transmission and distribution, and increasingly for Indian transmission and InvIT-held networks. You pay a premium or discount to the regulator-approved capital base depending on whether the company can out-earn its allowed return, beat its totex allowance and grow the RAB. Typical range 1.0–1.4x. Above ~1.4x embeds aggressive outperformance or aggressive growth; below 1.0x implies the market expects disallowance or chronic under-earning. It works because the regulator has effectively fixed both the numerator (allowed return) and the denominator (capital).

**2. P/B read against earned ROE — the standard cross-check** for US regulated utilities and Indian regulated PSUs. Justified P/B ≈ (earned ROE − g) / (Ke − g). Because allowed ROE is administratively set and stable, P/B is a far more stable and comparable anchor than P/E. A utility earning its allowed 15.5% RoE against a ~12% cost of equity supports a meaningful premium to book; one earning 9% against the same Ke should trade below book. US regulated utilities have historically traded 1.6–2.2x book; Indian regulated PSUs 1.0–2.5x depending on the growth and payout cycle.

**3. Long-horizon DCF, modelled control period by control period.** This is one of the few sectors where a 10–20 year explicit DCF is genuinely defensible, because the tariff formula, PPA tenor and asset life are contractually known. Model each regulatory period separately — allowed return, capex allowance, incentive/penalty, true-ups — and take terminal value off **closing RAB**, not a perpetuity growth rate. For contracted IPPs, model to PPA expiry with an explicit and conservative re-contracting or residual-value assumption; never a full-value perpetuity beyond the contract.

**4. DDM and dividend yield versus the sovereign bond.** Utilities are yield instruments and trade on the spread of dividend yield over the 10-year government bond; a widening spread is often the cleanest valuation signal in the sector. Test coverage against FFO less maintenance capex, not EPS.

**5. EV/EBITDA in preference to P/E**, because it neutralises capital structure, the enormous depreciation charge and differing tax positions (MAT, deferred tax, accelerated depreciation on renewables). Indicative bands: regulated networks 9–13x; contracted renewables 9–12x; contracted thermal 6–9x; merchant generation 4–7x on **mid-cycle** spreads. Always adjust EBITDA for capitalised interest and capitalised O&M, strip late-payment surcharge and other income, and neutralise regulatory deferral account movements.

**6. EV/MW and EV/kW as a replacement-cost sanity check.** India: greenfield coal roughly ₹8–9.5 crore/MW, solar ₹3.5–4.5 crore/MW, onshore wind ₹6–7.5 crore/MW, hydro ₹8–14 crore/MW; transmission per ckt-km or per MVA. US/EU: CCGT roughly $800–1,200/kW, utility-scale solar $900–1,300/kWac, onshore wind $1,300–1,700/kW, battery storage $250–400/kWh. Buying operating capacity materially below replacement cost is the classic entry signal in merchant power; paying well above it requires a demonstrable contract or grid-position advantage.

**7. Project-level equity IRR / NPV build-up for renewable and contracted IPPs, then aggregated.** Value each asset as discounted contracted cash flow to PPA end plus residual, net of project debt; add corporate overhead as a negative. This is how sponsors and lenders themselves underwrite, and it exposes auctions won at uneconomic tariffs that a consolidated EV/EBITDA hides completely.

**8. CAFD / NDCF yield for YieldCos and InvITs.** Indian power InvITs are valued on Net Distributable Cash Flow yield (typically 9–12%) and on NAV per unit versus market price, with careful attention to whether distributions are return *of* capital rather than return *on* capital, and to the residual asset life behind the yield. DM YieldCos are valued on CAFD yield plus DPS growth guidance.

**9. Merchant generation — value the fleet as a strip of spread options, not a stable EBITDA multiple.** Run mid-cycle and stressed spark/dark/clean-spark spreads through the plant's actual heat rate and dispatch profile; add explicit value for capacity-market payments and ancillary services; haircut for hedge roll-off. Merchant EBITDA must never be capitalised at a peak-of-cycle multiple — that is how power cycles are lost.

**Practical output for a diversified utility:** a sum-of-the-parts — regulated transmission at RAB or P/B, regulated distribution at P/B against earned RoE, contracted renewables at project DCF or EV/MW, merchant thermal at a low mid-cycle EV/EBITDA, and any manufacturing/EPC/mining arm on its own sector basis — less holdco net debt, less contingent liabilities, less a holdco discount (typically 15–25%).

**Do not use:** consolidated P/E on a mixed-asset utility; EV/Sales (revenue is a pass-through artefact); PEG; FCF yield on reported FCF; a perpetuity-growth terminal value on a contracted asset with a finite PPA; or peak-spread EV/EBITDA on merchant capacity.

## Peer set construction

A valid comparable shares the **regulatory regime, contracting structure and technology** — not merely the label "power". Mixing across these lines produces confidently wrong conclusions, because the multiple is a function of who bears price and volume risk.

**Splits that must not be mixed:**

- **Regulated network vs contracted generation vs merchant generation.** Different risk, different cost of capital, different multiple band. This is the primary split and it overrides every other similarity.
- **Generation vs transmission vs distribution.** Structurally different margin optics (85–92% vs 4–10% EBITDA margin), different KPI sets, different regulatory instruments. Never place a discom and a transco on the same margin chart.
- **Cost-plus regulated vs competitively-bid (TBCB/auction) assets, even inside the same company.** A cost-plus transmission line earns a formula return with true-ups; a TBCB line earns whatever the winning bid implied and carries the cost over-run risk itself.
- **Fuel type and fuel logistics.** Pithead coal, imported coal, domestic-linkage coal, gas/CCGT, hydro, nuclear, solar, wind, and storage have different variable costs, dispatch positions, capex per MW and terminal-value risk. A pithead and an imported-coal plant are not comparables.
- **Counterparty quality.** A genco selling to financially sound discoms or to central agencies is not comparable to one selling into states with a wide ACS–ARR gap and a renegotiation history, even at identical tariffs.
- **State-owned/PSU vs private.** Different cost of debt, different capital allocation incentives, government dividend and disinvestment overhangs, and different willingness to bid aggressively.
- **Corporate utility vs InvIT/YieldCo.** Yield vehicles have no retained growth, different tax treatment, an external sponsor/manager and a distribution-yield valuation basis. Do not put them in a P/E or P/B scatter with operating companies.
- **Consolidated vs standalone.** For groups with EPC, manufacturing, mining or trading arms, compare standalone regulated entities to each other and handle the rest in the SOTP.

**Also align:** regulatory jurisdiction and control-period stage (a company one year into a new control period faces a different lag from one at the end); accounting regime (Ind-AS 114 regulatory deferral accounts vs US GAAP ASC 980 regulatory assets vs IFRS without a regulatory-account standard — these are not comparable line items); fiscal year end (India April–March, most DM calendar); asset vintage (a fully-depreciated fleet flatters ROCE and depresses future rate base); and growth stage (a company mid-build will show weak ROCE and negative FCF for structural, not quality, reasons).

Aim for 5–8 peers. State the basis explicitly, and benchmark every operational metric **twice** — against peers, and against the regulator's normative level, which is the standard the company is actually paid against.
