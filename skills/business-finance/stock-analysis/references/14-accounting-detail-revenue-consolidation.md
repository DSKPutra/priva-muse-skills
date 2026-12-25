# Revenue, cost classification, consolidation and goodwill — detail

Full detail behind main §§7–11 of `14-accounting-comparability.md`. Open from there when that difference is live for the peer set. Ranges indicative only; peer median and own history override absolute bands.

---

## 7. Revenue recognition — gross vs net (principal vs agent)

**What to do.** Read the revenue note (IFRS 15 / ASC 606 / Ind-AS 115) and answer one question: does the company book gross transaction value or only its commission? Then triangulate — disclosed take rate × GMV should reconcile to net revenue; revenue per employee, receivable days and gross margin should look like the business model you think it is.

High-risk models: marketplaces and aggregators, travel, ticketing, distributors and stockists, telecom handset bundles, ad-tech and media resellers, EPC contractors with pass-through equipment, pharma CDMO with customer-supplied materials, and commodity traders.

**Why.** Two identical marketplaces can report revenue differing by an order of magnitude. Every P/S, EV/Sales, revenue-growth, revenue-per-employee and gross-margin comparison collapses if one books gross and the other net. A **change** in presentation between years is worse: it manufactures apparent revenue growth or margin expansion with zero economic change, and screeners rarely flag it.

**Tell-tale signs to search for:** "principal versus agent", "gross versus net", "reclassification of revenue", a gross margin that jumps by many points with no cost story, or revenue growth wildly out of line with volume/GMV disclosures.

**India note.** The introduction of GST in July 2017, combined with Ind-AS 115, removed excise duty from reported revenue for manufacturers. Reported revenue for affected companies fell by a high single-digit to low double-digit percentage with **no economic change**, and margins on revenue rose correspondingly. Any Indian revenue series or margin chart spanning FY2017–FY2018 must be flagged; never compute a CAGR straight across it without restating the earlier years net of excise.

---
---

## 8. Percentage-of-completion, contract assets and variable consideration

For construction, EPC, defence, capital goods, shipbuilding and long-cycle software, revenue is an estimate, not an event.

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| Unbilled revenue ÷ revenue | Contract assets ÷ trailing revenue | Stable; a rising multi-year trend is the signal | Rising unbilled means revenue recognised ahead of the customer's agreement to pay |
| Contract liabilities ÷ revenue | Advances and deferred revenue ÷ revenue | Healthy when high and rising in advance-funded models | Customer-funded working capital; a fall can precede an order drought |
| (Receivables + unbilled) days | (Trade receivables + contract assets) ÷ revenue × 365 | Compare to peers and own history only | The honest working-capital number in POC businesses |
| Cost-to-complete revisions | Disclosed changes in estimates ÷ segment EBIT | Small and two-sided | Recurring favourable revisions are a margin-smoothing footprint |

*Indicative ranges vary by market, cycle and period; peer median and the company's own history override any absolute band.*

**What to read:** the method of measuring progress (input/cost-to-cost vs output/milestone), disclosures on variable consideration, claims and incentives and the constraint applied to them, onerous-contract provisions, and the order-book-to-revenue conversion commentary.

**Why.** A rising unbilled-to-revenue ratio is a leading indicator of optimistic cost-to-complete assumptions and future write-backs. It also makes revenue non-comparable against a peer recognising on delivery or milestones. **India:** real-estate developers moved from percentage-of-completion to completed-contract on Ind-AS 115 adoption; developer revenue and profit series are not continuous across that transition, and lumpy project completions dominate any single year.

---
---

## 9. Cost classification — COGS vs SG&A vs other income

**Gross margin is among the least comparable metrics in existence.** A company that puts depreciation, inbound freight, warehousing and direct labour in COGS will show a gross margin many points below an economically identical peer that puts them in SG&A. Ranking a sector on gross margin without checking classification produces a spurious ordering — exactly the single-metric failure this skill exists to prevent.

**What to do:**

1. Determine whether the P&L is presented **by nature** (material cost, employee benefits, other expenses — the IFRS/Schedule III convention) or **by function** (COGS, SG&A, R&D — the US convention). They are not mechanically convertible from the face of the statement.
2. For each company, locate: depreciation, freight and distribution, R&D, share-based compensation, warranty, warehousing, and royalty. Note which line each sits in.
3. Rebuild the comparison at **EBITDA and EBIT**, where most classification differences wash out. If you must use gross margin, define it yourself identically for every peer and say what you included.
4. Check "other income": is it treasury income, scrap sales, government incentives, forex, or genuine operating income? Indian filers routinely park operating items there.

**India specifics.** Schedule III has **no gross profit line** — construct it as revenue from operations less (cost of materials consumed + purchases of stock-in-trade + changes in inventories), and apply that identical definition to every peer. "OPM" in Indian screeners and concalls means **EBITDA margin excluding other income**; a US "operating margin" means EBIT margin. Government incentives (PLI and state subsidies) may appear as other operating revenue for one company and as a credit netted against cost for another — same economics, different margin. See `03-earnings-quality.md` §1 and §3.

---
---

## 10. Consolidation scope, minorities and associates

**What to check.** For each material subsidiary and JV: fully consolidated, equity-accounted, or (in older data and some JV-heavy sectors) proportionately consolidated. Reconcile net income attributable to owners against total net income and compute the minority share. Look for structured entities, ESOP trusts, SPVs in infrastructure, and off-balance-sheet JVs.

**Why.** A company with 60%-owned operating subsidiaries consolidates **100%** of revenue and EBITDA but owns **60%** of the earnings. If EV is not grossed up for minority interest, EV/EBITDA looks artificially cheap — a systematic distortion in Indian infrastructure, hospitals, cement and telecom-tower structures, and in Korean and Japanese group companies. Conversely, a peer running the identical business through equity-accounted JVs reports almost no revenue at all and looks tiny on EV/Sales.

**Consistency rules for the EV bridge (apply to every peer identically):**

- Add minority interest to EV — at market value where the sub is separately listed, otherwise at an implied multiple, not book value, and say which.
- Subtract the value of equity-accounted investments from EV **only if** their earnings are excluded from the EBITDA denominator. Never subtract the investment *and* keep the associate profit in the numerator metric.
- Where a listed subsidiary or holding structure dominates, switch to the sum-of-the-parts and holdco approach in `13-situations.md` rather than forcing a multiple.
- Check whether the peer's consolidation scope changed mid-year (acquisition/divestment): part-year consolidation makes growth and margin non-comparable until the anniversary.

---
---

## 11. Goodwill, PPA and acquired-intangible amortisation

**What to check.** Whether goodwill is amortised (some local GAAPs; the US private-company alternative) or impairment-tested only (IFRS, Ind-AS, US GAAP public). For recent acquisitions, pull the **purchase price allocation**: how much went to goodwill versus amortisable intangibles (customer relationships, brands, technology), and the useful lives assigned. Then compute acquired-intangible amortisation as a share of EBIT, and ROIC both including and excluding goodwill.

**Why.** An acquisitive company carries a PPA amortisation drag that an organic peer does not, while goodwill inflates its capital base and depresses ROCE. Unadjusted EBIT comparisons therefore penalise acquirers and flatter organic peers arbitrarily — and adding back all intangible amortisation (the standard non-GAAP move) flatters acquirers just as arbitrarily, because the acquired customer relationships genuinely do decay. The defensible treatment: report both, and judge whether maintenance spend on the acquired asset is already inside opex (if yes, the add-back is more justifiable; if no, it is not).

**Red flags:** an allocation overwhelmingly to goodwill (defers all cost recognition), useful lives far above the peer norm, goodwill never impaired through a demonstrable downturn, or a single cash-generating-unit structure that lets a strong business shelter a failing acquisition from impairment testing. Cross-reference `07-forensic-red-flags.md` for the serial-acquirer pattern.

---
