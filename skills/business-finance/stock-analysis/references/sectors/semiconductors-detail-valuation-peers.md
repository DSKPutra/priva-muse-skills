# Semiconductors — valuation methods and peer construction in full

Detail for `semiconductors.md`. Open when choosing a multiple/DCF or building the peer set.

## How to value companies in this sector

**Start by placing the cycle, then choose the method.** Never quote a multiple before stating where you believe the silicon cycle, the memory cycle and the WFE cycle are — they are related but not synchronous, and the answer changes which method is valid.

**Fabless designers (logic, SoC, analog, RF, connectivity).** Cash-generative, asset-light, R&D-driven. Use **EV/Sales cross-checked against a growth-and-margin frame** (the classic anchor: a rough sum of revenue growth % and FCF margin %, compared across the peer set), **EV/FCF**, and **P/E on mid-cycle EPS**. A DCF is defensible with an explicit cycle in the forecast years — never straight-line a peak year into perpetuity. Always value on **GAAP** earnings or add SBC back; and use fully diluted share count including unvested awards.

**Pure-play foundries and IDMs with fabs.** Use **EV/EBIT** or **EV/(EBITDA − maintenance capex)**, **P/B against ROE** (book value here is real, replaceable capacity), and **EV per 12-inch-equivalent wafer of installed capacity against greenfield replacement cost** — a leading-edge fab's build cost is a genuine valuation floor and a barrier-to-entry measure at once. A DCF works only if capex is modelled as permanently high and cyclical, with explicit node transitions; the terminal value must assume continuing reinvestment at roughly depreciation-plus, not a harvest.

**Memory (DRAM, NAND, HBM).** The most commodity-like sub-sector: undifferentiated bits, price set by supply/demand balance, oligopoly discipline that periodically breaks. Value on **P/B through the cycle** (troughs historically near or below 1x book, peaks well above) and on **mid-cycle EPS**, never on trailing P/E, which is fully inverted. Model bit supply growth versus bit demand growth explicitly — that ratio, not any financial metric, sets the price. HBM is a partial exception: it is capacity-constrained, contracted ahead, and behaves more like a specialty logic product, so segment it out.

**Wafer fab equipment and materials.** Revenue is the derivative of customer capex, so amplitude is the highest in the chain. Value on **mid-cycle EPS × a through-cycle multiple**, and cross-check with **EV/Sales against normalised WFE spend**. Give explicit credit for the **installed-base / service and spares revenue**, which is recurring, high-margin and far less cyclical than tool sales — valuing it at the same multiple as tool revenue undervalues the better business. **Do not extrapolate a peak-capex year.**

**OSAT / ATMP (assembly, test, packaging).** Capital-intensive, thinner margin, closer to contract manufacturing. Use **EV/EBITDA net of maintenance capex**, ROCE against WACC, and capacity utilisation. Advanced packaging (2.5D/3D, CoWoS-class, fan-out, chiplet integration) commands genuinely better economics than commodity wire-bond and must be segmented separately.

**EDA and semiconductor IP licensors.** These are software/royalty businesses wearing a semiconductor label. Value them as such: **recurring revenue, backlog/RPO, net revenue retention, Rule-of-40 style frames, EV/FCF, DCF on royalty streams.** They are the least cyclical link in the chain because design activity continues through a downturn.

**What NOT to use.** Trailing P/E for anything cyclical here (inverted). Trailing EV/EBITDA for a fab owner (ignores the mandatory reinvestment that *is* the cost structure). PEG on a cyclical peak (the "G" is a cycle, not a trend). Dividend discount models (payouts are residual and subordinate to capex). Book-value screens for fabless firms (the assets are expensed). Perpetual-growth DCF terminal values without explicit ongoing capex at or above depreciation. And do not use a single point estimate at all — **present bear/mid/bull across a cycle scenario**, because the honest uncertainty here is a range, not a number.


## Peer set construction

A valid comparable shares **business model, position on the node/technology curve, end market, and cycle exposure**. The word "semiconductor" is not a peer set — it spans businesses with 3% capex intensity and 40% capex intensity.

**Splits that must never be mixed:**

- **Fabless vs foundry vs IDM vs OSAT vs equipment vs EDA/IP vs materials vs distributor.** Different capital intensity, different margin structure, different position in the cycle, different multiples. Mixing them makes every ratio comparison meaningless.
- **Leading edge vs mature/specialty node.** A ≤5nm foundry and a 180nm BCD/power specialty fab are in different industries. The first competes on R&D scale and roadmap; the second on differentiated process, fully depreciated tools and customer stickiness.
- **Logic vs memory vs analog/mixed-signal vs discrete/power vs sensors.** Memory is a commodity with a bit-price cycle; analog is a long-tail catalogue business with 10-year sockets and structurally high, stable margins; compute logic is a winner-take-most design race.
- **End market: AI/datacentre vs smartphone vs PC vs automotive vs industrial vs consumer.** These cycles are not synchronised and have diverged sharply — one can be at a record while another is in a deep correction. A "semis peer group" spanning both produces an average that describes nobody.
- **Silicon vs compound semiconductors (SiC, GaN, GaAs, InP).** Different substrates, different cost curves, different maturity, and a different competitive dynamic (substrate supply, not lithography).
- **Merchant vs captive.** A company selling into the open market is not comparable to one whose output is largely consumed by an affiliate or a single anchor customer at negotiated transfer prices.

**Additional dimensions to hold constant:** geography of manufacturing (subsidy regime, labour and utility cost, export-control exposure), stage of ramp (a company mid-fab-ramp is not comparable to one at steady state), and subsidy treatment (compare returns pre-subsidy).

**Cycle synchronisation is mandatory.** Comparing a company reporting a trough quarter with one reporting a peak quarter produces a conclusion about calendars, not businesses. If the peer set is not at the same cycle point, normalise everything to mid-cycle before comparing.
