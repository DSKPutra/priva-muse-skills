# Primary-Document Diligence — MD&A, Notes, Contingencies, RPTs, Segments (detail)

Full §§3–7 for `references/15-document-diligence.md`; section numbers (§) refer to that document unless the section is in this file. Open when extracting MD&A, accounting policies/estimates, contingent liabilities, related-party transactions or segment economics.

---

## 3. MD&A / Management Discussion and Analysis

India: a standalone MD&A section in the annual report, mandated by SEBI LODR Schedule V. US: Item 7 of the 10-K, plus Item 1A Risk Factors and Item 3 Legal Proceedings. Foreign private issuers: Item 5 of the 20-F.

**Read 3–5 consecutive years side by side, not one year alone.** A single MD&A is a press release. Five stacked MD&As are a track record.

**Extract:**
- Management's own decomposition of growth into **volume versus realisation/price versus mix** — and check it against the segment note and any volume data disclosed elsewhere.
- Capacity, capacity utilisation, and planned capex with timing and funding source.
- Order book / backlog, book-to-bill, and stated execution period.
- Segment-wise outlook statements, verbatim, with the year attached.
- The risk-factor list, verbatim, year by year.
- Ratio disclosures (India requires key financial ratios with explanation of any change over 25%).

**What a problem looks like:**
- **Recycled promises.** "Demand recovery expected in H2" appearing three years running. Build a two-column table: *what was promised in year N* | *what was delivered in year N+1*. Management that never acknowledges a miss is telling you how it will handle the next one.
- **Narrative-to-numbers divergence.** MD&A attributes growth to a premium segment; the segment note shows that segment shrinking. The segment note is the higher tier.
- **A risk silently dropped.** Compare risk lists year to year. A customer-concentration risk that disappears without the concentration disappearing is a disclosure decision, not a business change.
- **Boilerplate expansion.** MD&A that grows in length while shedding specifics (numbers replaced by adjectives) is a deliberate reduction in falsifiability.
- **US-specific:** watch for new risk factors added quietly (10-K Item 1A must flag material changes; 10-Q Item 1A carries updates), and for legal proceedings moving from Item 3 into a note or vice versa.

**Why:** MD&A is the only management-owned, management-signed narrative sitting inside an audited document. It is unaudited, so it is where optimism lives — which makes the drift between it and the audited statements a direct measurement of that optimism.

---

## 4. Notes to accounts: policies, estimates and changes therein

Read the **significant accounting policies** note and the **critical estimates and judgements** note in full. These two notes determine what "profit" means for this company. Cross-read with `references/14-accounting-comparability.md` for Ind-AS/IFRS/GAAP differences.

**Extract, and compare against 2–3 sector peers — never against an absolute standard:**

| Policy area | What to extract | What a problem looks like |
|---|---|---|
| Revenue recognition | Point-in-time vs over-time; percentage-of-completion inputs; principal vs agent (gross vs net); variable consideration and rebate estimates | Over-time recognition with milestone estimates management controls; a switch from net to gross that inflates revenue with zero profit impact |
| Inventory | Valuation basis (FIFO/weighted average), overhead absorption, obsolescence provisioning policy | Provisioning rate falling while inventory days rise |
| Depreciation | Method and **useful lives per asset class**, residual values | Useful life extended (e.g. plant from 15 to 25 years) — flows straight to profit with no cash effect. Quantify the disclosed P&L impact. |
| Capitalisation | Borrowing costs capitalised, development costs capitalised, CWIP ageing | Capitalised development cost rising as a share of R&D; CWIP sitting >2–3 years without transfer to fixed assets |
| Expected credit loss (ECL) | Staging methodology, loss rates by bucket, forward-looking overlays | ECL coverage falling while receivable ageing worsens |
| Impairment | Goodwill/CGU allocation, discount rate, terminal growth, headroom and sensitivity disclosure | Terminal growth near or above the discount rate; headroom disclosed as "sufficient" without numbers; the same CGU tested with a friendlier rate each year |
| Leases | Discount rate on Ind-AS 116/IFRS 16 liabilities; short-term and low-value exemptions used | A high incremental borrowing rate that shrinks the recognised liability |
| Deferred tax | Recognition of DTA on carried-forward losses and the profitability forecast supporting it | A large DTA recognised by a loss-making entity — an assertion about future profits, booked as an asset today |

*Indicative comparisons vary by market, cycle and period; peer and own-history comparison overrides any absolute band.*

**Always do this:** list every change in policy, estimate or useful life, quantify the disclosed P&L impact, and **restate the affected years yourself** so the trend you analyse is on a consistent basis. If the impact is not quantified, say the trend is not comparable.

**Why:** policy and estimate changes are the most common *legal* way to manufacture earnings. Because acceptable ranges are entirely sector-specific — a 25-year life is normal for a cement kiln and absurd for a server — only a peer-relative reading tells you whether the company sits at the aggressive end.

---

## 5. Contingent liabilities and commitments

Tabulate by category for five years: disputed direct tax, disputed indirect tax (GST/excise/service tax/customs), guarantees given (split: to subsidiaries, JVs, promoter/group entities, third parties), claims not acknowledged as debts, letters of credit and bills discounted, and pending litigation.

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| Contingent liabilities / net worth | Total contingent liabilities ÷ shareholders' equity | Typically <25–30% for a consumer or services business; 50%+ is normal for EPC/infra where performance guarantees are the business | Sizes the claim against equity if matters go against the company |
| Contingent liabilities / market cap | Same numerator ÷ market cap | Small enough that full crystallisation is survivable | Converts a footnote into a valuation input |
| Growth rate vs net worth growth | 5y CAGR of contingent liabilities vs 5y CAGR of net worth | Contingent growth ≤ net-worth growth | Faster growth means the off-balance-sheet claim is compounding against a shrinking cushion |
| Guarantees to group entities / net worth | Guarantees issued for subsidiaries, JVs and promoter entities ÷ net worth | As low as possible; any material figure needs an explanation | The classic channel for pushing leverage off the listed entity while keeping the risk |
| Capital commitments not provided for | "Estimated amount of contracts remaining to be executed on capital account" | Consistent with stated capex plans and funding capacity | Committed future cash outflow the balance sheet does not show |

*Ranges are indicative only and vary by sector, market and cycle; the company's own history and its closest peers override any absolute band.*

**What a problem looks like:** contingent liabilities exceeding net worth; a disputed tax demand that keeps growing with no resolution and no provision; guarantees to entities that are not consolidated subsidiaries; management's non-provisioning rationale being a single boilerplate line ("the company expects a favourable outcome") with no legal basis stated; the largest item also appearing as a KAM (that is the auditor agreeing with your concern).

**Cross-check** the biggest items against the KAM section, the litigation schedule in any DRHP, and exchange filings on adverse orders. In India also check whether disputed amounts are at the Commissioner (Appeals), ITAT, High Court or Supreme Court stage — later stages mean longer duration but usually more crystallised risk.

**Why:** these are off-balance-sheet claims that convert into real cash. A number that dwarfs net worth is a solvency question, not a footnote.

---

## 6. Related-party transactions note

List every related party and every transaction type: sales, purchases, job work, loans and advances given and taken, guarantees, rent, royalty and brand fees, technical/management fees, managerial remuneration, and **year-end outstanding balances** (which the transaction table alone will not show).

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| RPT sales share | Sales to related parties ÷ total revenue | Low and stable unless the group structure genuinely requires it | High or rising share means reported revenue is not arm's-length-validated |
| RPT purchase share | Purchases from related parties ÷ total purchases/COGS | Low and stable | The main route for margin to be routed out of the listed entity |
| Royalty / brand fee intensity | Royalty paid to promoter entity ÷ revenue, and its growth vs revenue growth | Flat as % of revenue if genuinely usage-based | A royalty growing faster than revenue is a rising tax on minority shareholders |
| Promoter remuneration | Total promoter-family pay ÷ PAT (India: statutory ceiling 11% of net profits, 5%/10% for individual MD/WTD under s.197) | Small share of PAT; falls when profits fall | Pay that rises while profit falls is the cleanest evidence of a board that does not constrain the promoter |
| Related-party receivables | Loans/advances/receivables due from related parties ÷ net worth, and ageing | Minimal, and recovered on stated terms | Interest-free advances that never return are, economically, a dividend paid only to the promoter |

*Indicative only; sector and group structure change what is normal — peer and own-history comparison governs.*

**What a problem looks like:** interest-free or below-market loans to related parties; advances perpetually rolled over rather than repaid; a related-party balance that grows every year regardless of business performance; sales to a related party at a margin implausibly different from third-party sales; a new related party appearing with a large transaction in its first year; "loans to bodies corporate" in the balance sheet that exceed the amounts disclosed as related-party in the note (check the s.186 disclosure in the Directors' Report against the RPT note).

**Governance trail — verify each step, don't assume it:** audit-committee approval; where material, a shareholder special resolution with **related parties abstaining** (India: SEBI LODR Reg 23, materiality threshold ₹1,000 crore or 10% of consolidated turnover, whichever lower; half-yearly RPT disclosures to exchanges); then read the AGM voting results for institutional dissent on that specific resolution. US: related-party transactions appear in the DEF 14A under Item 404 of Reg S-K, and the audit committee charter governs approval.

**Why:** RPTs are the primary mechanism of minority-value leakage in promoter- or founder-controlled companies. No accounting rule needs to be broken for profit to be routed out.

---

## 7. Segment note

Extract, for each reported segment across five years: segment revenue, inter-segment revenue, segment result/EBIT, segment assets, segment liabilities, capital employed, and capex. Then compute **segment margin and segment ROCE** yourself.

**What to look for:**
- **One segment subsidising another.** A high-return cash cow funding a structurally loss-making segment that absorbs most of the capex. Consolidated margin hides this completely; segment ROCE reveals it. This is the single most common surprise in the entire annual report.
- **Segment redefinition.** Segments merged, renamed, split, or re-mapped between years. Ask what became invisible. A deteriorating business folded into a healthy one is the standard way it stops being discussed. When it happens, request or reconstruct the restated prior-year segment data; if it is not available, state that the segment trend is broken.
- **A swelling "unallocated" or "others" bucket.** Unallocated corporate expense and unallocable assets growing faster than the business are where inconvenient items go to be un-analysed.
- **Segment set versus management's own language.** If the concall discusses five businesses and the note reports two, management has chosen to report at a level that prevents you from checking the story.
- **Geography split** alongside the business split — matters for FX, tax rate and political risk.

**Standards note:** Ind-AS 108 and IFRS 8 / ASC 280 all use the "management approach" — segments are what the chief operating decision maker reviews. That makes the segment note a *disclosure choice*, which is exactly why changes to it are informative. Also check the major-customer disclosure (required where a customer exceeds 10% of revenue).

**Why:** consolidated economics are an average. Capital allocation happens at segment level, and so does destruction of value.

