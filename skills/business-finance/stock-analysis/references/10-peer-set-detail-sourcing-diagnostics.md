# Peer Set — Detail: Sourcing Candidates and Quality Diagnostics

Supplementary detail for §§3 and 5 of `10-peer-set.md`. The main file carries the rules and thresholds; this file carries the ranked source list and diagnostic definitions.

## 3. Sourcing the candidate list

Never build the list from memory or from a single screener tab. Triangulate — each source has a distinct bias, and the intersection is far more reliable than any one of them.

**Universal sources (best first):**

1. **The company's own competitive disclosure.** US: 10-K Item 1 "Competition" often names rivals directly. India: the annual report's *Management Discussion & Analysis* / "Industry Structure and Developments" section, plus the **earnings concall** — management naming a competitor unprompted in Q&A is the highest-signal peer identification available, because it reveals who they actually lose deals to.
2. **Customer-side and channel evidence.** Who else bids for the same tenders, sits on the same distributor's shelf, appears on the same approved-vendor list, or shows up in the same RFP. This is the ground truth the tags approximate.
3. **Credit rating agency reports** (CRISIL / ICRA / CARE / India Ratings; Moody's / S&P / Fitch). Rating rationales usually contain an explicit peer comparison table with the agency's own reasoning for the set. Free, and built by someone with a different incentive than the equity market.
4. **Regulatory market definitions.** Competition Commission of India (CCI) merger orders, and US DOJ/FTC filings, define the "relevant market" with evidence. Where they exist for your sector, they are the most rigorously argued peer sets you will find.
5. **Sell-side initiation notes and screener peer tabs** (screener.in, Trendlyne, Tijori for India; Bloomberg/CapIQ/FinViz/stockanalysis.com globally) — as a *starting candidate pool only*, never as the final set. These are tag-driven and inherit every classification error in Section 9.
6. **Index and classification codes** — GICS sub-industry, NAICS/SIC (US, in the EDGAR header), NIC codes and the NSE/BSE industry indices (India). Use them to *generate* candidates and to check you have not missed anyone. Never to *validate* the set.
7. **IPO documents.** India: the DRHP/RHP section "Basis for Offer Price" lists peers with their multiples — chosen by the issuer, so treat as a flattery-biased but informative list. US: the S-1 equivalent.
8. **Proxy / compensation peer groups.** US: DEF 14A compensation committee peer group. India: the remuneration section of the Board's Report. Useful and rarely used — but note the bias: comp peers are systematically chosen to be *larger*, because that justifies higher pay. Mine them for names, discard the framing.
9. **EDGAR full-text search** (efts.sec.gov) for the subject's own name: competitors frequently name the subject in their risk factors. India equivalent: full-text search of exchange filings and rating rationales.

**India-specific note.** Many genuine competitors are unlisted (family-owned, MNC subsidiaries). Their financials are filed with the MCA/ROC and are purchasable cheaply; industry-association data (e.g. sectoral bodies publishing volume/capacity shares) often covers them too. Excluding them because they are unlisted systematically biases the peer set toward whoever chose to list — usually the larger and more governance-conscious operators. At minimum, note the unlisted share of the market so the reader knows how much of the competitive field the comp table omits.

**Survivorship.** When you compare against peer *history*, include companies that were acquired, delisted or went bankrupt during the window. A five-year sector margin history built only from today's survivors overstates the sector's stability and its returns — the failures are exactly the observations that tell you what the downside looks like.

## 5. Peer-set quality diagnostics

Run these on the assembled set *before* drawing conclusions from it. They are cheap, and they catch most contamination. Ranges are indicative only — they vary by market, sector concentration and period, and a well-argued exception beats the band.

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| **Core peer count** | Number of Core peers with usable normalised data | 5–10 | Below 4, percentiles are noise; above 12, the set has drifted to the sector tag. |
| **Size dispersion** | Largest core peer revenue ÷ smallest | ≤ 10x (≤ 5x preferred) | Scale advantages (procurement, fixed-cost absorption, cost of capital) are structural, not managerial. Wide dispersion turns a size effect into a false quality signal. |
| **Revenue-mix overlap** | % of the subject's revenue falling in segments the peer also serves (use segment notes / Ind-AS 108 / ASC 280) | ≥ 60% for core | Below this you are comparing two different companies that happen to share a label. |
| **Capital-intensity spread** | max ÷ min of (gross block / revenue) or (capex / revenue, 5-yr avg) across the set | ≤ 2–3x | Beyond this, margin comparisons are invalid and only ROCE/ROIC comparisons carry meaning. |
| **Framework homogeneity** | % of core peers on the same reporting framework, or restated onto one | 100% after normalisation; flag if <70% before | Mixed frameworks mean the ranking partly measures accounting policy. See Section 6. |
| **Period alignment** | Max offset between peer TTM windows | ≤ 1 quarter | A one-quarter offset can place two peers on opposite sides of a commodity move or rate turn. |
| **Gross-margin dispersion (CV)** | Standard deviation ÷ mean of gross margin across the set | < 0.30–0.40 | High dispersion in a genuinely homogeneous set almost always means *cost-classification* differences (depreciation/freight in COGS vs SG&A), not real margin differences. Treat a high CV as a data alarm, not a finding. |
| **Median stability** | Recompute the peer median with each single peer removed in turn (leave-one-out) | No single removal should move the median more than ~10–15% relative | If dropping one name moves the median materially, your conclusion is a statement about that one company, not about the sector. |
