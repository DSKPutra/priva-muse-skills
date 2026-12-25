# Risk Detail: Market, Policy and Legal (§§5–11)

Detail for `references/09-risk-and-macro.md`. Open with `muse.read` when FX, commodity, rate, regulatory, litigation, tax, or IP exposure needs full sizing tables and jurisdiction detail.

## 5. FX: economic exposure and the hedging book

The reported FX gain/loss line is the least important part of this. Analyse **economic** exposure: the mismatch between the currency of revenue, the currency of cost, and the currency of debt.

Build a three-row table by currency: % of revenue, % of costs, % of debt. Then:

| Exposure type | What it does | How to size it |
|---|---|---|
| Transaction | Contracted flows in a foreign currency | Net exposure per currency × expected move |
| Translation | Foreign subsidiaries restated into the reporting currency | Watch the cumulative translation adjustment (CTA) in equity; it is non-cash but it is real value |
| Economic / competitive | A competitor's currency devalues and undercuts you at home | Not on the balance sheet at all; the most-missed exposure |
| Balance-sheet mismatch | Hard-currency debt against local-currency revenue | The classic emerging-market blow-up; a devaluation becomes a solvency event |

**Interrogate the hedging book, do not just note that one exists.** Hedge ratio, tenor, instrument (forwards vs options vs natural hedge), the rate at which existing hedges are struck versus spot, and the roll-off schedule. A company hedged 80% for 12 months at rates far better than spot is enjoying a temporary earnings subsidy that will reverse — that is a forecastable margin headwind, not a risk. Say when it lands. Hedges delay exposure; they do not remove it.

- **US/global:** Item 7A carries the sensitivity table (typically EPS or fair-value impact of a 10% adverse move). Check for hyperinflationary subsidiaries under IAS 29 / ASC 830.
- **India:** the notes disclose hedged and **unhedged** foreign-currency exposure — the unhedged line is the one that matters. External commercial borrowings (ECB) carry RBI hedging expectations; IT exporters typically run long-dated USD forward books whose realised rate can differ materially from spot for several quarters.
- **Investor level (separate decision):** for a foreign-listed holding, the investor's base-currency translation is a distinct exposure from the company's operating FX. A correct stock call in a depreciating listing currency can still lose money. Flag it; do not conflate it with company risk.

---

## 6. Commodity and input-cost exposure

Two different situations, and conflating them produces nonsense:

1. **Price taker on output** (miners, steel, oil and gas producers, commodity chemicals). The commodity price *is* the business, not a risk factor bolted onto it. The real risk is position on the industry cost curve — a first-quartile producer survives the trough that kills the fourth quartile — plus balance-sheet capacity to sit through the trough. Do not present "commodity prices may fall" as a risk; present the trough-price EBITDA and the cash cost per tonne/barrel versus the curve.
2. **Price taker on input** (FMCG, autos, cement, packaging, food processing). Here the question is pass-through: magnitude, lag and mechanism.

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| Key input % of COGS | Largest single raw material or energy ÷ COGS | — | Determines whether a 20% input move is noise or the whole margin |
| Gross-margin sensitivity | bps of gross margin per 10% input-price move, assuming no pass-through | — | Converts a commodity chart into an EPS number |
| Pass-through lag | Months from input move to realised price change | 1 quarter good; 2–3 quarters painful | The lag, not the level, is what hits reported quarters |
| Hedge coverage and tenor | % of next-12-month requirement hedged, and at what strike | — | Same roll-off logic as FX |

A useful framing: **a distributor at 4% operating margin cannot absorb a 200bp input shock — it has no margin to absorb it with.** Thin-margin, high-throughput businesses are far more input-fragile than their revenue scale suggests. Contractual escalators (common in EPC, logistics and long-term supply agreements) materially change the answer; check whether they exist, what index they track, and the reset frequency.

---

## 7. Interest-rate sensitivity

Rates hit three channels at once — interest expense, demand, and the discount rate applied to the multiple — which is why rate shocks de-rate long-duration equities so violently.

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| Floating-rate debt share | Floating debt ÷ total debt | Lower is safer in a tightening cycle; not per se bad | Direct EPS transmission |
| EPS impact per +100bp | Floating debt × 1% × (1 − tax rate) ÷ shares | <3–5% of EPS is tolerable | Makes the exposure concrete |
| Repricing wall | Fixed debt maturing in the next 24 months × (current market rate − coupon) | — | Cheap legacy fixed debt repricing higher is a permanent, forecastable earnings cut |
| Duration gap (financials) | Asset duration − liability duration | Near zero for banks; deliberately positive for life insurers | See §21 — for lenders this replaces most of the above |
| Demand beta to rates | Historical volume correlation with policy rate / mortgage rate | — | Housing, autos, consumer durables, capital goods transmit rates through demand before interest expense |

Long-duration equities (loss-making growth, businesses whose value sits in terminal cash flows) carry rate risk in the multiple even with zero debt. Say so; it is frequently the largest rate exposure in the name.

---

## 8. Regulatory, policy, subsidy and tariff dependency

The question that matters: **what fraction of current profit exists because of a policy that could be withdrawn?**

Map the regimes that govern the business — price controls, licensing, environmental, sector regulators, data protection, tariffs — then quantify dependency:

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| Subsidy/incentive-dependent profit | Incentive income + tariff-protected margin ÷ EBIT | The lower the better; >25% is a policy-reversal bet | Distinguishes an economic business from a policy arbitrage |
| Regulated-price revenue share | Revenue subject to administered or formula pricing | — | Caps upside and transfers the operating risk to a regulator's discretion |
| Compliance cost / revenue | Direct compliance and licensing spend | Rising trend is the signal | Rising compliance cost is a moat for incumbents and a margin drag for everyone |
| Tariff-exposed cost base | Imported inputs subject to duty ÷ COGS | — | Tariff changes hit COGS with almost no lag |

Treat a policy tailwind as a **finite-life asset with an expiry date**, and check whether the market is capitalising it into a perpetual multiple. That mispricing is common and asymmetric.

- **India-specific:** production-linked incentive (PLI) schemes, export incentives (RoDTEP and predecessors), anti-dumping and safeguard duties, GST rate changes, state-level capital and power subsidies, sector regulators (RBI, IRDAI, TRAI, CERC/SERCs, NPPA drug price control), and environmental clearances / NGT orders. Many mid-cap manufacturing theses are, in substance, PLI-and-anti-dumping-duty theses; name that when it is true.
- **US/global:** IRA and similar credits, Section 232/301 tariffs, FDA/EMA approval and pricing pathways, EU CBAM (a tariff in all but name for carbon-intensive imports), sector-specific rate regulation for utilities, and the pending-rulemaking docket in the relevant agency.

---

## 9. Litigation, antitrust and enforcement exposure mapping

Do not summarise the legal-proceedings note. **Map** it: for each material matter record the claim, the plaintiff type, jurisdiction, stage, amount claimed, amount reserved, insurance cover, and realistic timeline.

| Check | What to look for |
|---|---|
| Reserve adequacy | Amount claimed vs amount reserved vs the disclosed "reasonably possible" range. Under ASC 450 a US filer reserves only when a loss is probable and estimable, and discloses a range for reasonably possible losses — that range is the number you should stress, not the reserve |
| Category | Product liability and mass tort (open-ended, compounding), class actions, environmental remediation and Superfund-type liability (long-tailed, joint-and-several), employment, contract, IP (§11) |
| Antitrust / competition | Market-share and pricing-conduct exposure; remedies can be structural (forced divestiture, mandated interoperability) rather than monetary — structural remedies impair the moat permanently, fines do not |
| Enforcement / regulatory | Bribery and corruption (FCPA, UK Bribery Act), securities enforcement, environmental prosecution. Look for deferred prosecution agreements and monitorships — they carry ongoing cost and constrain expansion |
| Serial pattern | Repeated settlements in the same category are a business-model signal, not bad luck |

**India-specific.** Material litigation must be disclosed under SEBI LODR Regulation 30 and in the offer/annual documents; the contingent-liabilities note plus CARO 3(vii)(b) gives you disputed statutory dues by forum (Commissioner Appeals, ITAT, High Court, Supreme Court). Note the timelines — a matter at Supreme Court stage may be a decade from resolution, which changes the discounting entirely. Also check National Company Law Tribunal (NCLT) proceedings, Competition Commission of India (CCI) orders, and SEBI/ED actions against promoters (governance overlap, `08-governance.md`).

**Sizing rule.** Compare the plausible adverse outcome to *annual earnings and to equity*, not to revenue. A single adverse judgment that exceeds two years of net profit is a solvency-adjacent event and belongs at the top of the risk map even at low probability.

---

## 10. Tax disputes and transfer pricing

An abnormally low effective tax rate is an earnings-quality issue *and* a risk. Both need saying.

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| Effective tax rate vs statutory | Tax expense ÷ PBT, compared to the domestic statutory rate | Within a few points, or explained by a **durable** reason (tax holiday with a stated expiry, R&D credit, geographic mix) | An unexplained gap normalises upward eventually and permanently cuts after-tax profit |
| Cash tax vs book tax | Taxes paid (cash flow statement) ÷ book tax expense | Converging over 3–5 years | A persistent gap means deferred liabilities accumulating or aggressive positions |
| Uncertain tax positions | Unrecognised tax benefits (ASC 740-10 / former FIN 48) balance and roll-forward | Small and stable vs earnings | Management's own estimate of what it might lose |
| Disputed tax demands | India: contingent-liabilities note, by tax head and forum | Small vs equity | Indian demands are often gross and include interest and penalty; assess winnability, not just size |
| DTA recoverability | Deferred tax assets ÷ equity, and the profit needed to use them | — | DTAs on carried-forward losses are worthless if profitability does not return; write-downs hit book value |

**Transfer pricing.** For any group with cross-border intercompany flows, ask where profit is booked relative to where value is created. Indicators: a subsidiary in a low-tax jurisdiction holding the IP; management fees and royalties flowing to the parent; a principal/limited-risk-distributor structure. Exposure is multiplied because a single position can be challenged by **both** tax authorities. India: Form 3CEB filings, DRP/ITAT transfer-pricing litigation, advance pricing agreements (APAs — an APA in place materially de-risks the exposure, so check for one). Global: OECD BEPS Pillar Two 15% global minimum tax progressively removes the benefit of low-tax structuring, which mechanically raises the ETR of groups that had engineered it below 15% — quantify that specifically for the name rather than mentioning it in passing.

---

## 11. IP portfolio and IP litigation

Where the moat is legal rather than economic, the moat has an expiry date printed on it.

- **Expiry mapping.** Build the revenue-weighted expiry schedule of the patents that protect the top products. For pharma this is the patent cliff and it is fully forecastable — the exclusivity date is public. Model the post-expiry revenue decline explicitly (generic entry can remove the majority of branded revenue within a year or two in an open market).
- **Validity risk.** A granted patent is not a safe patent. In the US, inter partes review at the PTAB invalidates a meaningful share of challenged claims; Paragraph IV ANDA filings signal a generic challenge years ahead; ITC Section 337 actions can block imports outright. India: Section 3(d) of the Patents Act restricts evergreening, and the compulsory-licence provisions exist — relevant for pharma theses built on patent protection in India.
- **Freedom to operate.** Is the company the defendant? Recurring infringement suits, non-practising-entity exposure, and royalty-bearing licences that could be renegotiated all sit on the cost line.
- **Trade secrets and non-patented know-how.** Protected by employment law and practice rather than registration; exposure runs through employee mobility (§13) and joint-venture technology transfer (§14–15).
- **Metrics worth carrying:** % of revenue from products losing exclusivity within five years; R&D spend versus the revenue at risk (does the pipeline replace the cliff?); litigation reserve versus the disputed royalty stream.
