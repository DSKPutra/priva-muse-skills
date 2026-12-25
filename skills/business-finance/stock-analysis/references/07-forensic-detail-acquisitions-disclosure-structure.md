# Forensic Detail — Acquisitions, Disclosure, Auditor, People, Structure, Tax (§6–§11)

Detail for `references/07-forensic-red-flags.md` §6–§11.

## §6 Acquisition accounting

Pair with the serial-acquirer overlay in `references/13-situations.md`; organic-growth separation and the M&A-pause test are in main §6.

Purchase-accounting levers in the business-combination note:
- **Fair-value step-ups** (inventory, fixed assets) depress post-deal gross margin, then get added back as "non-cash purchase accounting adjustment", permanently.
- **Restructuring/contingency reserves created on acquisition**, later released to earnings — charge never touches P&L going in, release boosts it coming out.
- **PPA skewed to goodwill / indefinite-lived intangibles** (not amortised) over finite-lived (amortised) — raises EPS for years, no economic difference.
- **Earnout remeasurement** through P&L — a gain when the acquired business underperforms.
- **Bargain purchase gains** — immediate "profit" from buying cheaply; never recurring.
- **Recurring "integration"/"deal" costs** every year are operating expenses; adjusted EBITDA excluding them overstates earning power by that amount.
- **Same-store decay under pro-forma presentation** — acquired businesses shrinking after acquisition is the roll-up signature.

| Metric | Healthy | Why |
|---|---|---|
| Goodwill ÷ total assets | Modest vs deal history | High = balance sheet is prices paid, not assets owned |
| (Goodwill + intangibles) ÷ equity | Well below 100% | Above 100% = negative tangible equity; leverage on reported equity meaningless |
| Tangible book value (equity − GW − intangibles) | Positive for most non-software | Capital actually behind the debt |
| Impairment headroom: discount rate, terminal growth | Consistent with own cost of capital, realistic growth | Passing only on terminal growth above nominal GDP is not passing |

Market cap persistently below book with no impairment is the market disagreeing with the balance sheet — usually right first. Impairment right after the narrative breaks confirms value destruction; the failure was not marking it earlier.

## §7 Disclosure and metric games

**Non-GAAP.** Tally "exceptional/one-off/restructuring/impairment" over five years — annual items are recurring. GAAP-to-adjusted gap as % of profit, and whether it widens. Add-backs of ordinary opex, share-based compensation (real cost paid in dilution — quantify), "growth investments" that are opex. Big-bath charges around CEO/CFO transitions, released later = cookie jar. US: read the Reg G / Item 10(e) reconciliation, not the press-release headline.

**Bespoke KPIs.** Catalogue each (ARR, bookings, backlog, GMV, MAU/DAU, take rate, "cash EBITDA", "contribution margin ex-marketing", "adjusted community EBITDA", store-level economics) with its exact filing definition. Ask: (a) reconciles to an audited number? (b) definition changed YoY? (c) steering attention because audited numbers rolled over? Not inherently illegitimate — for subscription/platform businesses they may be most informative — but unaudited, management-defined, definitionally unstable. Record the definition alongside every use; never value on a metric whose definition moved in the measured period.

**Year-over-year redline.** Diff consecutive annual reports/10-Ks (and proxy/DRHP) for risk factors, policy/critical-estimate language, segment definitions, useful lives, capitalisation policy, KPI definitions, MD&A tone, concentration disclosures. **The highest-signal finding is a deletion** — volume disclosure vanishing when volumes fell, a KPI dropped, a named customer gone, a segment merged into "others". Segment redefinition resets comparability exactly when it would damage. Tooling: EDGAR full-text/comparison (US); India — MD&A, segment note, related-party entity list, contingent liabilities, CARO clauses, concall (questions stopped being answered, analysts stopped covering).

## §8 Auditor signals

| Signal | Where | Why |
|---|---|---|
| Opinion: unqualified / qualified / adverse / disclaimer | Auditor's report | Anything but unqualified is first-order, never a footnote |
| Going-concern emphasis | Auditor's report, Emphasis of Matter | Doubt the entity survives 12 months |
| KAMs / CAMs | Auditor's report | Auditor naming hardest-to-audit numbers — start there |
| Resignation/dismissal | US 8-K Item 4.01; India SEBI LODR Reg 30 filing + resignation letter | Mid-cycle resignation among highest-severity signals; read auditor's and company's versions |
| Quality downgrade | Firm size/network vs group complexity | Large multi-jurisdiction group, small firm = structural problem |
| Component-auditor coverage | "Other Matters", consolidated report | % of revenue/assets/profit **not** audited by principal auditor, unaudited or management-certified = how much nobody independent examined |
| Audit fee vs complexity | Remuneration note / proxy | Implausibly low fee = work not done |
| Non-audit ÷ total fees | DEF 14A / remuneration note | Independence compromised |
| Internal-control opinion | US SOX 404 material weakness; India s.143(3)(i) IFC opinion | Adverse = systems producing numbers unreliable; every ratio inherits that |
| Late filings | US NT 10-K/10-Q; India delayed results, exchange penalties | Late = unresolved disagreement |
| Restatement / regulatory history | US Big-R 8-K 4.02 vs little-r; SEC comment letters (UPLOAD/CORRESP), enforcement; India SEBI/NFRA orders, SFIO/MCA inspections | Prior restatement strongly predicts the next |
| India CARO 2020 | CARO report, every clause | Title deeds, inventory verification, benami, related-party loans/guarantees incl. fresh loans settling overdue (evergreening test), statutory dues arrears, lender defaults/wilful defaulter, end-use of term loans and IPO/preferential proceeds, cash losses current+preceding year, whistleblower complaints, fraud under s.143(12), outgoing-auditor issues |

Short-seller reports: read the primary document, not coverage. Adversarial, financially interested — every claim a hypothesis; note claims answered *specifically* vs with adjectives; attribute, do not adopt.

## §9 People signals

Track 5+ years: CFO, controller/chief accounting officer, treasurer, chief internal auditor, audit-committee chair; India also company secretary and independent directors. Flag: serial CFO turnover (three in five years is a finding); departures near reporting dates, audit sign-off or restatement; "personal reasons" with no successor and a long gap; audit-committee chair or independent directors resigning over governance/disagreement/information access (India: read the SEBI-mandated resignation letter, not the press release); internal-audit head departing, or internal audit reporting to CEO not audit committee; US Form 4 insider sales vs departure timeline and narrative peak. Correlate with the following four quarters — people closest to the numbers leave before the numbers are public. Board/promoter detail: `references/08-governance.md`.

## §10 Structural opacity and off-balance-sheet exposure

- **Map the group.** Subsidiaries, step-downs, associates, JVs, SPEs/VIEs and jurisdictions. India: AOC-1 + MCA/ROC. Global: 10-K Exhibit 21. Dozens of entities in Mauritius/Singapore/UAE/Cyprus/Caribbean behind a simple domestic business needs explaining.
- **Consolidated vs standalone (India).** Revenue, profit, debt, related-party balances on both bases; profit at standalone with subsidiary losses, or debt in subsidiaries while cash sits at parent, changes the risk picture. Never mix bases in one ratio.
- **Equity-method income vs dividends received.** Profit you cannot receive is not profit you own.
- **Guarantees, letters of comfort, commitments, contingent liabilities ÷ equity.** Indian infra/telecom/real estate routinely exceed net worth. Read in full — disputed tax and cross-guarantees live there.
- **Charges/security.** India MCA charge registry: secured borrowings and pledged assets, including at unlisted group entities consolidation may not reveal.
- **Leases/quasi-debt.** Post Ind-AS 116 / ASC 842 most leases are on balance sheet; check structuring to stay off, and sale-and-leaseback gains in profit.
- **Related parties/tunnelling.** RPT revenue ÷ total; RPT receivables/loans ÷ assets; guarantees to related entities ÷ equity; intercompany ÷ equity. Non-arm's-length asset transfers, management/brand-royalty fees to promoter entities, circular revenue. India: material RPTs need audit-committee and (above LODR threshold) majority-of-minority approval — check votes and sizing just under thresholds.
- **Promoter pledging (India).** % of promoter holding and of total equity, plus trend. Rising pledge = promoter-liquidity signal transmitting into governance.
- **VIE/contractual control.** China/some EM ADRs: does the listed entity own operating assets/profits or hold contractual claims via offshore shells? Enforceability, where cash/licences/IP reside, upstreaming mechanics and legality, PCAOB access/delisting risk. A profitable operator can leave foreign minorities with nothing.
- **Restructurings and segment aggregation.** Frequent resets of comparability; segment revenue/profit must sum to consolidated; "unallocated" must not be where losses live.

## §11 Tax anomalies

| Metric | Healthy | Why |
|---|---|---|
| Effective tax rate (expense ÷ PBT) | Near statutory, or fully reconciled | Persistent unexplained gap = book profit that does not exist for tax |
| Cash tax rate (cash taxes paid ÷ PBT) | Near ETR on 5y average | Book profit never generating cash tax is a strong flag |
| Book-tax gap | Small, explained | Widening precedes restatements |
| Deferred tax assets / valuation allowance | Stable | Allowance release manufactures an EPS beat |
| Uncertain tax positions | Stable (US FIN 48; India disputed demands in contingencies) | Aggressive structures = future liability |

Read the rate-reconciliation table yearly; a large "others" line is itself a disclosure failure. India: concessional regime (s.115BAA), MAT credit, SEZ/unit tax holidays with expiry — a low ETR with scheduled expiry is a dated earnings cliff, never carry it indefinitely in a DCF.
