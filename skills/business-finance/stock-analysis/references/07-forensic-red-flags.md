# Forensic Accounting and Red Flags

Use this when: running the Stage 3 kill-criteria screen or Stage 4 forensic pass, or whenever reported profit, growth or asset values look better than the observable business economics.

Forensic work is not proving fraud; it is deciding how much weight reported numbers can carry — every downstream figure (margin, ROCE, EV/EBITDA, FCF yield) is only as good as the policy management chose. Locate the discretion, quantify dependence on it. A flag is meaningless without sector and own history: rising receivables are normal in EPC, alarming in FMCG; negative CFO flags a distributor, not a growing lender. Ranges below are indicative; peer/own-history comparison overrides them.

## 0. How frauds are actually caught

**Every major accounting fraud reconciled internally.** Satyam, Enron, Parmalat, Wirecard, Luckin, NMC Health, Sino-Forest, Carillion — balance sheet balanced, cash flow tied, ratios computable. Fabricated financials are internally consistent by construction.

1. **Filings-based forensics detects distortion, not fabrication.** It reliably catches aggressive accounting (pulled-forward revenue, deferred costs, cookie-jar reserves, over-capitalisation); it is weak against a business that does not exist.
2. **Decisive evidence is almost always non-company evidence** — bank confirmations, customs/shipping records, satellite imagery, operating-jurisdiction registries, employee/customer contact, alternative data. §13 is not an optional extra; where the fraud hypothesis is live, it *is* the analysis.

Run quantitative tests to **generate hypotheses about which line item is doing the work**, then attack that line with outside evidence. Never conclude "the accounts reconcile, therefore they are real."

**Triage** (under an hour, catches most distortion): 5y cash conversion → interest-income reconciliation → DSO/receivables-vs-sales → capex vs depreciation → audit opinion/KAMs/changes → related parties/pledge. Rest is depth where those point.

## 1. Cash flow vs earnings: the accruals tests

Build five-plus years — PAT, CFO, capex, FCF, Δworking capital, D&A, non-cash items — and answer: **if profit did not become cash, which asset did it become?** Receivables, inventory, CWIP, intangibles, related-party loans, "other current assets"; each routes to a different section. Key measures (detail file): cumulative CFO ÷ PAT 3–5y (≥0.8–1.0 mature, ≥1.0 asset-light); ΣCFO−ΣPAT gap; Sloan accrual (ΔNOA ÷ avg NOA or (PAT−CFO−CFI) ÷ avg NOA; <~10%, sustained >15–20% flags); cumulative (CFO−capex) ÷ PAT; EBITDA-to-FCF gap % (widening = costs migrating to investing).

Innocent explanation first: fast-growing working-capital-intensive businesses (distribution, EPC, capital goods) legitimately show CFO below PAT. Test working capital **as % of sales** — stable = growth; climbing = growth bought. Also tie CFS working capital to balance-sheet deltas (bridge must be explainable); re-derive CFO on a common basis before comparing (Ind-AS/IFRS interest-paid classification varies, US GAAP fixed — state convention); add factored receivables back for DSO; watch supply-chain finance in payables (Carillion/Abengoa). Reconcile quarters to the audited year — India Q4 is a balancing figure, so a Q4 margin/other-income/tax rate unlike 9M shows where discretion was exercised.

## 2. Proof of cash: does the cash exist and is it yours?

Fake, pledged or unrepatriable cash is the commonest feature of the largest frauds. Cash requires an existence test; do not net it against debt and move on.

**Interest-income reconciliation** — cheapest high-severity test, every large balance. Average cash/liquid investments ((opening+closing)/2, quarterly preferred; other-income note); isolate investment income from FX, subsidiary dividends, grants, asset-sale profits; implied yield vs short deposit/money-market rates (India FD/liquid funds; US T-bills). Far below risk-free = absent, pledged/restricted, non-interest-bearing, or low-rate jurisdiction — all change net-debt maths. False positives: Ind-AS 109 liquid-fund returns are fair-value gains, not interest (sum the whole block); late raises earn ~nothing; float; netted interest; capital-controlled subsidiary cash.

Then: gross cash with gross debt and cost of carry (9% borrowing vs 4% cash needs a specific answer); restricted/pledged excluded from net debt; bank names/jurisdiction; repatriability; cash KAM/confirmations; dividends+buybacks ÷ PAT (5y) — payout is the hardest proof cash existed; a decade of profits, no payout/deleveraging, repeated raises asserts undemonstrated cash. India CARO: end-use, short-term funds used long-term.

## 3. Revenue-side manipulation

Read the recognition policy in full (Ind-AS 115 / IFRS 15 / ASC 606) and critical estimates. Tests: DSO vs peers; receivables growth ÷ revenue growth (≈1.0; >1.3–1.5 persistently = bought or invented); unbilled/contract assets ÷ revenue (softest revenue); ECL allowance vs ageing book; India >6m/>1y ageing; "other current assets" share; deferred vs revenue growth; revenue/gross profit per employee. Mechanisms by name: channel stuffing, bill-and-hold, gross-vs-net (GMV vs commission — restate net→gross switches before multiples), percentage-of-completion, round-tripping, vendor/customer financing, policy/estimate changes (quantify). India: GST, e-way, DGFT/customs reconciliation; revenue only in unlisted/offshore subsidiaries. Detail file has definitions/tells.

## 4. Working-capital manipulation and window dressing

The balance sheet is a snapshot on a day management knows. Track DIO, finished-goods share, inventory provision, DPO (a spike manufactures one year of CFO), cash conversion cycle (DSO+DIO−DPO) vs peers, period-end vs intra-period average balances, and implied average debt (interest expense ÷ average rate vs year-end debt — interest implying far more debt means year-end is unrepresentative). Patterns: margin expanding while DIO expands; payables stretching in the year CFO needed help then reversing; receivables factored just before period end; borrowings repaid on the last day, redrawn on the first.

India CARO: inventory-verification discrepancies ≥10%, and for working-capital limits above ₹5 crore against current assets, whether quarterly bank statements **agree with the books** — an auditor-attested reconciliation of receivables/inventory to what lenders were told, among the most concrete red flags available anywhere.

## 5. Cost capitalisation and expense deferral

Capitalising opex inflates profit/EBITDA and flatters CFO (WorldCom, milder forms). Test capex ÷ depreciation (≈1.0–1.5 steady), implied useful life (lengthening raises profit silently), capitalised development ÷ revenue (IFRS/Ind-AS vs US GAAP), CWIP ageing (little >2y; never-converting hides impairments), life changes, intangibles/"other assets" vs revenue. Also capitalised borrowing costs (coverage on interest *incurred*), contract costs, labour, capital advances to suppliers (India related-party route).

Composite tell: **strong EBITDA with weak/negative FCF sustained across years.** If EBITDA growth is invisible in FCF after a full capex cycle, costs did not disappear — they moved.

## 6. Acquisition accounting and serial acquirers

More than one deal a year: use this section. Separate organic growth (ex-deals <12 months) first; if disclosure prevents it, headline growth is unverified. **What is growth when M&A pauses?** Often negative — why it never pauses. Inspect step-up add-backs, acquisition reserves released to earnings, PPA skewed to goodwill/indefinite-lived intangibles, earnout gains on underperformance, bargain gains, annually recurring "integration" costs (= opex), acquired businesses shrinking under pro-forma presentation. Goodwill ÷ assets; (goodwill+intangibles) ÷ equity (>100% = negative tangible equity); impairment assumptions (terminal growth above nominal GDP is not passing); market cap below book with no impairment — market usually right first. Pair with `references/13-situations.md`.

## 7. Disclosure and metric games

**Non-GAAP:** tally "exceptional/one-off/restructuring/impairment" over five years — annual items are recurring and belong in normalised earnings. Track GAAP-to-adjusted gap % of profit; quantify share-based compensation (real cost in dilution); big-bath charges at CEO/CFO transitions released later. US: read the Reg G reconciliation, not the headline.

**Bespoke KPIs** (ARR, bookings, GMV, MAU, "cash EBITDA"): catalogue exact definitions; does it reconcile to audited numbers, has it changed, is attention steered because audited numbers rolled over? Record definition with every use; never value on a moved definition.

**Year-over-year redline:** diff consecutive reports for risk factors, policy/estimate language, segments, useful lives, KPI definitions, MD&A tone, concentration. **The highest-signal finding is a deletion** — a volume disclosure, KPI, named customer or segment quietly gone (segment merged into "others" resets comparability when it would damage). India: also related-party entity list, contingent liabilities, CARO, concall questions/analysts dropped.

## 8. Auditor signals

Among the strongest empirical predictors of restatement and fraud. Anything but an unqualified opinion is first-order; going-concern emphasis likewise. KAMs/CAMs name the hardest-to-audit numbers — start there. Mid-cycle resignation/dismissal (US 8-K 4.01; India LODR Reg 30 letter) is highest-severity — read both versions. Also: auditor quality vs group complexity; **component-auditor coverage** (% of consolidated revenue/assets/profit not audited by the principal auditor, unaudited or management-certified); fee vs complexity and non-audit fee share; adverse IFC (India s.143(3)(i)) / SOX 404 opinion (systems unreliable — every ratio inherits it); late filings; restatement and enforcement history (US Big-R vs little-r, SEC letters; India SEBI/NFRA/SFIO/MCA); every CARO 2020 clause. Short-seller reports: read the primary document, treat claims as hypotheses, note specific vs adjectival answers, attribute rather than adopt. Full table: detail file.

## 9. People signals: CFO and audit-committee turnover

Serial finance-leadership churn is among the most reliable pre-restatement tells, observable years early. Track 5+ years: CFO, controller/CAO, treasurer, internal-audit head, audit-committee chair (India: company secretary, independent directors). Three CFOs in five years is a finding. Flag departures near reporting/audit/restatement dates, "personal reasons" with no successor, audit-committee chair or independent directors resigning over governance or information access (India: read the resignation letter), internal audit reporting to CEO not audit committee, US Form 4 sales against the departure timeline. Correlate with the next four quarters. Board/promoter detail: `references/08-governance.md`.

## 10. Structural opacity and off-balance-sheet exposure

Map the group (subsidiaries, JVs, SPEs/VIEs, jurisdictions; India AOC-1/MCA, Exhibit 21) — dozens of offshore entities behind a simple domestic business needs explaining. Consolidated vs standalone (India); never mix bases in one ratio. Equity income vs dividends received. Guarantees/contingencies ÷ equity (Indian infra/telecom/real estate routinely exceed net worth). MCA charges at unlisted entities. Off-balance-sheet leases, sale-and-leaseback gains. Related-party revenue/receivables/loans/guarantees; non-arm's-length transfers, promoter fees, circular flows, sizing under LODR thresholds. Promoter pledge % and trend. VIEs: ownership vs contractual claims, where cash/licences/IP reside, upstreaming, PCAOB/delisting — a profitable operator can leave minorities with nothing. Segments must sum to consolidated; "unallocated" must not hold losses.

## 11. Tax anomalies

The tax authority has opposing incentives, making tax an independent check. Effective rate vs statutory (fully reconciled, or flag), cash tax rate vs ETR over five years (book profit never generating cash tax is a strong flag), book-tax gap, deferred-tax valuation-allowance releases manufacturing EPS beats, uncertain tax positions (US FIN 48; India disputed demands). Read the reconciliation yearly; a large "others" line is a disclosure failure. India: s.115BAA election, MAT credit, SEZ/unit holidays — a low ETR with scheduled expiry is a dated earnings cliff, never perpetuated in a DCF.

## 12. India: mandatory disclosures that do forensic work

Schedule III (Division II)/CARO 2020 force what a manipulating company would omit — read before ratios: ageing tables; demand/no-terms promoter/KMP/related-party loans; bank returns vs books; wilful-defaulter/default; struck-off companies; title deeds not in company name; revaluations/valuer; fund/share-premium beneficiaries; undisclosed income surrendered; layers/charges; Schedule III ratios with >25% explanations; CARO cash losses, liability uncertainty, outgoing auditor, whistleblowers, s.143(12) fraud. US analogue: detail file.

## 13. Independent verification

Everything above derives from company documents; this does not, which is why frauds are caught here. Corroborate outside filings: imagery/permits/power for plants/stores; customers' filings, channel contact; customs/shipping/DGFT/e-way for goods; MCA AOC-4/foreign registries for subsidiaries; auditor/banker/supplier capacity; LinkedIn/EPFO/BRSR headcount. Alternative data: **divergence, not level** — reported growth accelerating while proxies flatten. Scuttlebutt (product, reviews, customers/distributors/ex-employees where permissible); screen idea origin for paid promotion. State unverified items explicitly: *"the [x] asset base and [y] customer relationships could not be independently corroborated; this rests on management representations"* — it changes position sizing. Source table: detail file.

## 14. Composite scores and statistical tests

Screens directing attention, never verdicts; each calibrated on a specific population. Beneish M-Score (>−1.78 flags; US manufacturers, false positives for growers/acquirers, **undefined for banks/NBFCs/insurers/REITs** — six of eight inputs are tests already run here), Dechow F-Score (>1.0), Montier C-Score (/6, blunt), Altman Z (distress not fraud; meaningless for financials), Piotroski F (quality, not fraud), Benford (only large transaction-level data; never annual-report figures as evidence). Report inputs and population caveat with any score.

Non-model tells: earnings/margins far smoother than the industry, margins above best-in-class with no moat, beating consensus by exactly a cent repeatedly, near-zero volatility in a cyclical sector, growth uncorrelated with cash. Real businesses are lumpy.

## 15. Sector translation

Do not run the generic battery where it was not built; consult `references/sectors/`. **Banks/NBFCs:** DSO/DIO/DPO/CCC/accruals meaningless, CFO negative for a healthy growing lender — vector is credit-loss recognition (GNPA/NNPA, provision coverage, restructured/SMA, evergreening, ARC sales, accrued-not-received interest, unseasoned single-product growth; India RBI divergence yearly). **Insurers:** reserve triangles, prior-year releases, life assumption changes, EV movement. **REITs/InvITs/developers:** FFO/AFFO, NAV, fair-value gains in P&L, capitalised interest. **Miners/oil & gas:** depletion, reserves, exploration capitalisation; judge mid-cycle. **Utilities:** regulatory assets and actual recovery orders. **Project businesses:** percentage-of-completion, unbilled, retention, claims are the question. **Early-stage/platform:** bespoke KPIs (§7) are the primary analysis.

## 16. Calibration: reporting a red flag

Label three severities. **(1) Aggressive but disclosed and legal** — adjust the numbers, note it, move on. **(2) Unexplained anomaly** — state the anomaly, the innocent explanation, evidence that would distinguish them, raise required margin of safety. **(3) Structural integrity risk** — auditor resignation, adverse IFC/SOX, cash-existence KAM, large unaudited share of group, Big-R restatement, enforcement, related-party tunnelling: belongs in the opening verdict, can alone stop the analysis; several are kill criteria.

**Require a cluster.** Several independent flags on one line item (rising DSO + shrinking allowance + Q4 revenue + related-party customer) is a finding; one flag is a question. **Always state the innocent explanation** and distinguishing evidence — it makes unwithdrawn flags credible.

**Language discipline:** do not assert fraud. *"Reported cash of X earns an implied yield of ~1% against short rates of ~6%, which the filings do not explain; possible readings are non-interest-bearing float, restricted balances, or an overstated balance — the deposits note and any bank-confirmation KAM would distinguish these"* is rigorous; "the cash is fake" is neither. Same for short-seller allegations: attribute, do not adopt.

**Quantify the dependency, carry it downstream:** *"roughly X% of reported EBITDA over three years depends on capitalisation and one-off treatments peers do not use; peer-consistent EBITDA ≈ Y."* Derive from disclosed items and show working, or state it cannot be derived. Adjusted figures feed `references/05-returns-and-dupont.md` and `references/06-valuation.md`; a finding that changes no downstream number is unfinished.

## Checklist

- [ ] 5y PAT/CFO/capex/FCF; cumulative CFO÷PAT; gap tied to named asset; WC % sales; accrual ratio; CFO common-basis; CFS↔balance-sheet tie; quarters↔audited year (India Q4 vs 9M).
- [ ] Implied cash yield vs short rates; gross cash/debt carry; restricted/pledged/non-repatriable excluded from net debt.
- [ ] DSO/DIO/DPO/CCC vs peers; receivables vs revenue growth; provisions vs ageing; revenue policy, gross-vs-net, unbilled; period-end vs average; implied average debt.
- [ ] Capex÷depreciation, useful life, capitalised development, CWIP ageing; EBITDA-to-FCF gap.
- [ ] One-offs tallied 5y, SBC quantified; organic vs acquired; purchase-accounting levers; goodwill/intangibles vs equity, impairment assumptions.
- [ ] KPI definitions catalogued/compared; redline done, deletions listed.
- [ ] Opinion/KAMs/IFC-SOX/auditor changes/fees; component coverage; restatement/enforcement/litigation; short reports primary; finance-leadership turnover 5y+, resignation letters.
- [ ] Group, equity income vs dividends, guarantees vs equity, standalone vs consolidated, related parties, pledge; ETR/cash tax, holiday expiry; India CARO/Schedule III in full.
- [ ] Non-company corroboration attempted, unverified stated; scores with caveats, never financials; sector translation.
- [ ] Flags severity-labelled with innocent explanation; no fraud assertion; dependency quantified into returns/valuation.

## Detail Files

- `references/07-forensic-detail-cash-revenue-working-capital.md` — §1–§5 metric tables, CFO classification traps, cash tests, revenue mechanisms, India revenue cross-checks, working-capital patterns, capitalisation metrics. Open with `muse.read` when computing accruals/DSO/CCC/capex tests or naming a revenue mechanism.
- `references/07-forensic-detail-acquisitions-disclosure-structure.md` — §6–§11 purchase-accounting levers, non-GAAP/KPI/redline method, auditor-signal table, people/structure/tax detail. Open with `muse.read` for serial acquirers, auditor or CFO events, group/RPT/VIE mapping, or tax reconciliation.
- `references/07-forensic-detail-india-verification-scores-sectors.md` — §12 Schedule III/CARO disclosure table, §13 independent-source table, §14 score thresholds and limits, §15 sector vectors. Open with `muse.read` for Indian issuers, verification planning, composite scores, or financials/REIT/miner translation.
