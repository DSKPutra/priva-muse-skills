# Governance Detail — Pledging, Insider Trades, Related Parties and Group Structure

Detail for `references/08-governance.md` §5–§8. Open for Indian pledging/encumbrance, transaction-level insider analysis, the full RPT schedule, or mapping a group/holdco tree. Indicative ranges vary by market, cycle and period; peer and own-history comparison override every absolute band.

## 5. Share pledging and encumbrance (India-critical)

This is the highest-yield India-specific governance check and has no close US equivalent, so run it on every Indian company and do not assume its absence elsewhere means it is irrelevant.

**What it is.** Promoters borrow personally against their shareholding. The pledge sits outside the company's balance sheet, so the company can look conservatively financed while the controlling family is highly levered against the same equity you are buying. Disclosure comes via SAST Reg 31 encumbrance filings and the pledge column of the quarterly shareholding pattern. "Encumbrance" is defined broadly in SEBI's framework and includes non-disposal undertakings and similar arrangements, not just formal pledges — read the encumbrance number, not only the pledge number.

**Why it is dangerous.** The exposure is reflexive. A price fall breaches the lender's loan-to-value threshold, triggering a margin call; if the promoter cannot post collateral, the lender invokes the pledge and sells into a falling market, which lowers the price, which triggers further calls. In the tail, the promoter loses control at the worst possible moment and the company acquires a distressed, motivated seller of its own stock. Before that point, a cash-strapped promoter has an acute incentive to move company cash toward personal obligations — which is why high pledging and rising related-party loans in the same year is one of the most reliable tunnelling signatures available (§7).

**How to run it.** Pull the pledge percentage for 8 quarters. Express it two ways — as a share of promoter holding and as a share of total shares outstanding, because the second is the actual float-supply risk. Overlay the share price. Rising pledge percentage into a falling price means either fresh borrowing or an invocation already under way, and both are urgent. Read the disclosed purpose; "for business purposes of the company" is materially different from an undisclosed personal use. Identify the lender: NBFCs and promoter-affiliated lenders extend against collateral that a bank would refuse, and a pledge financed by a related entity may be circular funding rather than a genuine external loan.

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| Pledged % of promoter holding | Pledged shares ÷ promoter shares | 0 is clean; sustained >25% warrants a discount; >50% is severe | Direct measure of promoter financial stress and forced-sale risk |
| Pledged % of shares outstanding | Pledged shares ÷ total shares | Low relative to average daily volume | Converts pledge risk into the float that could hit the market |
| Trend over 8 quarters | Percentage-point change | Falling | Rising pledges into a falling stock is the pre-invocation pattern |
| Implied LTV | Pledged value at current price ÷ disclosed loan, where available | Comfortable headroom | Estimates how far the price can fall before a call |
| Encumbrance minus pledge | Disclosed encumbrance % less formal pledge % | Zero or explained | Captures non-disposal undertakings and side arrangements |
| Invocation events | Count in last 3 years | Zero | An invocation already occurred means the cascade has started |

---

## 6. Insider transactions: read them one trade at a time

Aggregate net insider buying is a weak signal because it mixes signal with mechanics. Go to the transaction level.

**US — Form 4 transaction codes.** The code determines whether the trade carries any information at all:
- **P** — open-market purchase. The only strongly informative code. Real money, real decision.
- **S** — open-market sale. Informative only after you strip out pre-planned and mechanical sales.
- **A** — grant or award. No signal; it is compensation.
- **M** — option exercise. **F** — shares withheld for tax. A same-day M followed by S or F is a compensation event, not a view on value. Analysts who count these as "insider selling" manufacture false signals constantly.
- **G** — gift. **C** — conversion. Usually estate planning or instrument mechanics.

Check the footnotes for 10b5-1 plan status. Since the 2023 amendments, officer and director plans carry a cooling-off period (the later of 90 days or two business days after the next periodic report, capped at 120 days), overlapping plans are restricted, single-trade plans are limited to one per 12 months, and adoption/termination must be disclosed quarterly (Item 408 of Reg S-K). That gives you two things: a genuine distinction between mechanical and discretionary sales, and a new signal — a plan *adopted or terminated* at a suspicious moment. Also check Item 402(x) disclosure on option-grant timing relative to material non-public information; award dates clustering just before good news or just after bad news is a live governance flag.

**India — PIT and SAST.** SEBI (Prohibition of Insider Trading) Regulations require designated persons, promoters and directors to disclose trades exceeding ₹10 lakh in value in a calendar quarter within two trading days; these appear on the exchange websites. SAST Reg 29 requires disclosure on crossing 5% and on every 2% change thereafter. Additional India-specific checks: the trading-window closure around results (trades near the window edges deserve scrutiny), the contra-trade restriction (a designated person may not take an opposite trade within six months), the maintenance of a structured digital database of unpublished price-sensitive information, and whether the company has ever been the subject of a SEBI insider-trading proceeding.

**What actually carries information.**

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| Cluster score | Number of distinct insiders making open-market purchases within a 90-day window | 3+ buyers is a meaningful cluster | Independent decisions by several insiders is far stronger than one large trade |
| Trade size vs holding | Value of purchase ÷ insider's existing holding, and ÷ annual cash compensation | Material (>10–20% of holding, or >1× salary) | A token purchase is a press release; a large one is a decision |
| Discretionary sale share | Sales not under a pre-set plan ÷ total sales | Low | Isolates the informative subset from mechanical liquidation |
| Trade-to-news gap | Days between trade and the next material disclosure | Long | Systematically short gaps suggest information asymmetry or worse |
| Company-buys-insiders-sell | Overlap of buyback windows with insider sales | No overlap | Company capital supporting insider exits is a direct conflict |
| Silence signal | No insider buying despite a large price decline and public management optimism | Buying present | The cheapest possible confirmation of stated conviction, and its absence is informative |

---

## 7. Related-party transactions and tunnelling

RPTs are the primary channel through which controllers extract value from minorities. Read the full RPT schedule in the notes — every year, in full — and build a map of counterparties before you interpret any number.

**What to quantify.** Sales to and purchases from related parties; loans, advances and deposits given; corporate guarantees issued; royalty, brand, trademark and technical-fee payments; management and consultancy fees; rent and property leases; asset purchases and sales; and remuneration to relatives of directors. Express each as a percentage of revenue, of PBT and of net worth, and plot the trend. A single year's RPT table tells you almost nothing; the five-year trajectory tells you whether extraction is intensifying.

**The patterns that matter.**
- **Royalty and brand fees to a parent or promoter entity.** Classic in Indian subsidiaries of multinationals and in family groups. A royalty that rises as a percentage of sales while margins do not improve is a transfer, not a service. India: LODR Reg 23 requires majority-of-minority approval for royalty or brand payments to a related party exceeding 5% of annual consolidated turnover — check whether that threshold was approached, and whether the payment was structured to stay just below it.
- **Loans and advances to promoter entities**, especially interest-free or below-market, unsecured, or repeatedly rolled over. Then check whether they are being written off in "exceptional items."
- **Guarantees for unrelated promoter businesses.** Off-balance-sheet until they crystallise; size them against net worth.
- **Purchases through a single promoter-owned intermediary.** A captive distributor, logistics arm or raw-material supplier is a margin siphon that shows up as unexplained gross-margin underperformance versus peers.
- **Asset transfers near reporting dates** and at valuations supported only by a related valuer.
- **Related-party receivables ageing more slowly than third-party receivables** — the cleanest quantitative tunnelling test available, because it requires no judgement about pricing.

**Approval quality (India).** Under LODR Reg 23 and s.188 of the Companies Act, RPTs require audit-committee approval by disinterested members, and material RPTs — above ₹1,000 crore or 10% of consolidated turnover, whichever is lower — require shareholder approval with related parties abstaining. Verify that this actually happened, and read the dissent. A high against-vote on an RPT resolution that passed only because the promoter group was arithmetically excluded but the institutions still lost is a strong signal about how minorities see the controller.

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| Total RPT value / revenue | Sum of RPT flows ÷ revenue | Low and stable; high is acceptable only where structurally necessary and priced transparently | Sizes the channel through which value can leave |
| Royalty + brand + management fees / PBT | From RPT note ÷ PBT, 5-year trend | Flat or falling as % of sales | Rising fees against flat margins is a transfer to the controller |
| Loans and advances to related parties / net worth | From RPT note and balance sheet | Near zero for an operating company | Company balance sheet financing the promoter |
| Guarantees to related parties / net worth | Contingent-liability note | Near zero | Off-balance-sheet exposure to entities you cannot analyse |
| RP receivable days vs third-party receivable days | Compute both separately | Similar or shorter for RPs | Divergence is tunnelling that needs no pricing judgement |
| Material RPTs approved by majority of minority | Count and against-vote % | All material RPTs approved; low dissent | Tests whether the approval architecture actually functions |

---

## 8. Group structure complexity and holdco opacity

Map the corporate tree before you interpret consolidated numbers. List subsidiaries, step-down subsidiaries, JVs, associates, trusts and offshore SPVs, with ownership percentages and jurisdictions. For India, the annual report's subsidiary list plus Form AOC-1 gives you the financial summary of each; MCA21 filings give you the group entities that are *not* subsidiaries but sit in the promoter group.

Then answer four questions. **Where does the cash sit** relative to where the debt sits? A cash-rich subsidiary under a debt-laden listed parent means dividends must be upstreamed to service the debt, and minority interests in the subsidiary get paid first. **Are you structurally subordinated?** Debt at the operating company ranks ahead of the holdco's equity claim on that company. **Where is the value you are buying?** If the listed entity is a thin holdco whose assets are minority stakes in operating entities, you are buying a holdco discount that may never close, and you must value it sum-of-the-parts — route to `references/sectors/holdco-assetmgr.md`. **Why is it this complicated?** Complexity has legitimate causes (regulatory ring-fencing, JV partners, tax treaties, project finance at the SPV level). It also has illegitimate ones. Ask management for the rationale and judge whether the answer covers all the entities.

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| Subsidiary count and consolidation depth | Count entities and layers | Proportionate to the business | Proliferating entities with no disclosed activity is a hiding place |
| Intercompany loans + guarantees / net worth | From notes | Low | Measures how much of group solvency is internal circulation |
| Holdco vs opco debt split | Debt at listed entity vs at operating subsidiaries | Understood and stated | Determines structural subordination and dividend dependency |
| Entities in opaque jurisdictions | Count and % of assets | Zero or fully explained | Secrecy jurisdictions defeat verification |
| Holdco discount | Market cap ÷ sum-of-parts value of stakes | Judge against own history and peer holdcos | Persistent discounts are structural, not a mispricing you can assume closes |

