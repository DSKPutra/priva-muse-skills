# Risk Detail: Organisation and External (§§12–18)

Detail for `references/09-risk-and-macro.md`. Open with `muse.read` when cyber, human capital, country, sanctions, climate, disruption/AI, or hidden-liability work needs the full checks.

## 12. Cybersecurity, data privacy and IT resilience

For data-intensive, platform, financial and healthcare businesses this is now a first-order operational risk, and it is under-covered in most analyses because it produces no line item until it produces a very large one.

| Check | What to look for |
|---|---|
| Disclosure | **US:** 10-K Item 1C describes risk-management processes, board oversight and management expertise; Form 8-K Item 1.05 requires disclosure of a material incident within four business days of the materiality determination. **India:** CERT-In directions require incident reporting within six hours; the Digital Personal Data Protection Act 2023 carries penalties up to ₹250 crore per instance of certain failures, and RBI/IRDAI/SEBI impose sector-specific IT and outsourcing frameworks |
| Incident history | Prior breaches, the disclosed cost, whether the remediation is complete, and whether the same failure mode recurs |
| Attack-surface concentration | Single data centre or single cloud region; a critical legacy core system (core banking, policy admin, ERP) mid-migration; third-party/vendor access as the ingress path — supply-chain compromise is now a leading vector |
| Regulatory regime | GDPR (up to 4% of global turnover), CCPA/CPRA, sectoral rules (HIPAA, PCI-DSS). Data-localisation requirements can force duplicated infrastructure |
| Resilience | Recovery-time and recovery-point objectives, tested failover, cyber-insurance limits and exclusions (many policies exclude nation-state acts) |
| Cost of a breach | Direct remediation + regulatory fine + customer attrition + class action, against annual EBIT |

The value-relevant question is **whether trust is the product**. For an exchange, a payments processor, a bank, or a healthcare data business, a serious breach damages the franchise itself, not just the P&L — that is a permanence-column-5 risk. For a cement plant it is an IT expense.

---

## 13. Organisational health and human capital

For people-driven businesses (IT services, consulting, asset management, specialty pharma R&D, brokerages) human capital *is* the productive asset, and it is entirely off the balance sheet.

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| Voluntary attrition | Voluntary exits ÷ average headcount, trailing 12m | Highly sector-specific; compare to direct peers and to the company's own history only. Indian IT services disclose it quarterly and it swings widely with the demand cycle | Rising attrition raises replacement and wage cost before it shows in margin, and signals culture or compensation stress |
| Revenue and gross profit per employee | Revenue ÷ headcount, tracked over time | Rising | The cleanest productivity cross-check; falling revenue/employee while headcount grows is a margin warning |
| Utilisation and bench (services) | Billable hours ÷ available hours | Sector norm; disclosed by Indian IT firms | Both too low (idle cost) and too high (burnout, delivery risk) are bad |
| Employee cost / revenue | — | Stable or improving | A sudden jump usually means retention spending, i.e. an attrition problem being paid off |
| Senior-management turnover | Departures of CxO / business-head level in 24 months | Low | Repeated senior exits, especially CFO, are a governance and integrity signal — see `07-forensic-red-flags.md` |
| Key-person dependence | Is the franchise the founder, a star fund manager, a lead scientist? | — | Concentrated human capital can leave, and often takes clients with it |

Read Glassdoor-type employee sentiment, LinkedIn headcount trend and job postings as **alternative-data corroboration** of the reported story: hiring that contradicts a growth narrative, or a shrinking sales organisation alongside guided acceleration, is a real signal. Also check succession planning, union/collective-bargaining agreements and their renewal dates, safety and injury rates for industrial operations, and — India — contract-labour dependence and the associated regulatory exposure.

---

## 14. Country, political and sovereign risk

For overseas operations, split **demand exposure** (revenue from a country) from **asset exposure** (production, licences, cash trapped there). Asset exposure is far harder to exit.

Assess per material country: political stability and rule of law, contract enforceability and the local courts, expropriation and forced-localisation history, capital controls and repatriation restrictions, local-content mandates, currency convertibility and peg sustainability, sovereign rating and CDS spread, and the host regulator's track record with foreign owners.

- **Trapped cash.** Quantify it. Cash that cannot be repatriated should be haircut or excluded from a net-debt calculation and from any sum-of-the-parts valuation; treating it at face value overstates value.
- **Sovereign linkage.** For companies whose customer is a government or state utility, sovereign stress arrives as receivables, not as headlines.
- **Valuation.** If you add a country risk premium in the discount rate, say the size and the basis (typically the sovereign default spread, sometimes scaled for equity volatility) — and do not also haircut the cash flows for the same risk. Double-counting country risk is a common error.
- **India-specific for inbound/outbound:** FDI sectoral caps and press-note restrictions on investment from land-bordering countries; ODI rules for Indian companies' overseas subsidiaries; and for domestically-focused names, state-level political risk (land, power tariffs, local approvals) is often more binding than national risk.

---

## 15. Sanctions, export controls and geopolitics

Distinct from country risk: here the risk is that a **third-country government** makes it illegal to keep doing what the company does.

- **Sanctions.** OFAC SDN and sectoral lists, EU and UK regimes, secondary sanctions that reach non-US parties. Screen for revenue, assets, suppliers and counterparties in sanctioned jurisdictions, and for ownership links (the 50%-ownership rule captures entities not themselves listed).
- **Export controls.** US EAR and Entity List, the foreign direct product rule (which reaches products made abroad with US technology), ITAR for defence, and the equivalent EU/Japan/Netherlands controls that matter for semiconductor equipment. The relevant question is not only "does the company sell to a restricted party" but "could its product become controlled". Advanced computing, semiconductor equipment, and dual-use materials are the live categories.
- **Inbound/outbound investment screening.** CFIUS and equivalents can block M&A; outbound-investment rules restrict capital into specified technology sectors. This constrains the growth path, not just current operations.
- **Chokepoints.** Map physical supply routes: Taiwan Strait, Strait of Hormuz, Red Sea/Suez, Panama. Route disruption shows up as freight cost and inventory first.
- **The lesson to carry:** the 2022 Russia exit showed that geopolitical exposure resolves not as a discount but as a **write-off** — assets became unsaleable and unhedgeable at any price. Geopolitical asset exposure therefore belongs in the permanence column, not the cyclical one.

---

## 16. ESG: climate physical and transition risk, cross-sector

Ignore aggregate ESG scores as an analytical input; rating providers disagree with each other substantially. Analyse **financially material** exposures, and note separately that ESG scores matter as a *flow* signal because mandated funds trade on them.

**Transition risk** (policy, technology, market shifting away from carbon):
- Carbon cost exposure: tonnes CO₂e × plausible carbon price ÷ EBIT. Under EU ETS and CBAM this is already a cash cost for European operations and for exporters into the EU in covered sectors (cement, steel, aluminium, fertiliser, electricity, hydrogen).
- Stranded assets: reserve life and asset life extending past plausible demand — thermal coal, refining, ICE powertrain tooling.
- Demand-side substitution: EV penetration against ICE component makers, renewables against thermal generation, and the second-order effects (grid, storage, copper).
- Financing and insurance exclusion: banks and insurers withdrawing from high-carbon assets raises cost of capital before it raises operating cost.

**Physical risk** (the part usually skipped): geolocate the major plants, mines, ports, warehouses and data centres, then check flood plain, cyclone/hurricane exposure, wildfire, heat stress on process efficiency and labour, and — critically for India — **water availability**. Water is the binding physical constraint for thermal power, cement, textiles, beverages, paper and semiconductors well before sea-level rise is.

**Social and governance components that convert into cash flow:** supply-chain labour practice and forced-labour import bans (which stop shipments outright), product safety and recall history, community and land-acquisition opposition to expansion, and safety incident rates for industrial operators. In India, mandatory disclosure sits in the **BRSR** (Business Responsibility and Sustainability Report) for the top 1,000 listed companies by market capitalisation, with BRSR Core assurance for the top tier — use its quantitative sections (energy, water, emissions, safety, complaints) rather than the narrative. Globally use CSRD filings, ISSB/IFRS S1–S2 reporting and the emissions notes.

---

## 17. Technological disruption and the AI-obsolescence test

The moat questions belong in `02-core-factors.md`; here the question is sharper and more uncomfortable.

**Ask explicitly: could this product or service be structurally displaced within the holding horizon?** Then answer it with evidence rather than reassurance. Diagnostic indicators: market-share trend (not level), unit-price deflation, R&D or capex intensity versus the credible attackers, the share of revenue from products less than five years old, the age of the current product cycle, and whether new entrants are appearing and being funded.

**The AI-obsolescence test.** For each major revenue line, classify:
1. **Displaced** — the value delivered is the production of text, code, images, routine analysis, tier-1 support, or the arbitrage of an information asymmetry that a model now closes. Per-seat or per-hour pricing on such work is the exposed configuration; effort-based pricing collapses faster than outcome-based pricing.
2. **Compressed** — the work survives but the labour content and therefore the price falls. Headcount-linked revenue models (staffing, traditional IT services, BPO) are structurally exposed even where demand persists.
3. **Neutral or amplified** — the constraint is physical, regulatory, relationship-based, or a proprietary data/distribution asset the model cannot access. Here AI lowers cost and may widen the moat.

Then ask the harder second-order questions: does the company own **proprietary data or a distribution choke point** that makes it a beneficiary rather than a victim? Is the incumbency legal or regulatory (which AI does not dissolve)? And is the disruption arriving through the customer's budget rather than the product — for example, a customer whose own headcount falls buying fewer seats?

Be calibrated in both directions. Disruption narratives are over-applied at the top of hype cycles and under-applied to slow structural decline. Where you conclude "compressed", give the timeline and the observable that would confirm it — pricing per unit of work, revenue per employee, and headcount trend are the fastest tells.

---

## 18. Tail risk, hidden liabilities and contagion

Inventory the exposures that do not appear in EBITDA and can nonetheless consume the equity:

- **Unfunded pension and post-retirement obligations** versus market capitalisation. A deficit approaching a meaningful fraction of market cap makes the pension scheme a senior claim on future cash flow, and it is rate-sensitive in the opposite direction to the assets.
- **Guarantees**, letters of comfort, and support undertakings to associates, JVs and — India especially — group companies.
- **Derivative notionals** and counterparty exposure, especially where hedging has drifted into position-taking.
- **Asset-retirement and decommissioning obligations** (mines, oil and gas, nuclear, landfills), which are long-dated, discounted, and highly sensitive to the discount rate and cost inflation.
- **Warranty, recall and product-liability tails**, and environmental remediation.
- **Variable interest entities / structured entities** and any consolidation boundary that looks designed.
- **Insurance adequacy** against maximum probable loss, including the exclusions.

Then run the contagion question: which of these fire **together** with the leverage and concentration risks already identified? The failure mode that actually destroys equity is rarely one risk at full size; it is three medium risks with a common driver arriving in the same quarter while financing is closed.
