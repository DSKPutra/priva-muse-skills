# Primary-Document Diligence — Auditor's Report and Consolidation (detail)

Full §§8–9 for `references/15-document-diligence.md`, including the clause-by-clause CARO table. Open for any opinion, KAM/CAM, EOM/Other Matter, CARO, IFC/ICFR, auditor-change, AOC-1 or consolidated-vs-standalone work.

---

## 8. The auditor's report — read this in full, every year

This is the highest-yield section of the annual report per minute spent, and the one most often skipped. Read the **standalone and the consolidated audit reports separately — they can and do differ.**

### 8.1 Opinion type

Find it on the first page, in the paragraph headed "Opinion".

| Opinion | Meaning | What you do |
|---|---|---|
| **Unmodified / unqualified ("clean")** | Statements give a true and fair view | Proceed — but a clean opinion is a floor, not a positive |
| **Qualified** ("except for…") | A specific, named item is wrong or unverifiable; the rest is fine | Stop and quantify. Read "Basis for Qualified Opinion", extract exactly what the auditor could not verify or disagreed with, take the quantified impact if given, and **restate the financials yourself** before computing any ratio |
| **Adverse** | The statements as a whole do not give a true and fair view | The accounts are not usable. Do not produce a valuation from them |
| **Disclaimer of opinion** | The auditor could not obtain sufficient evidence to form any opinion | Effectively no audit happened. Treat the financials as unaudited management assertions |

Track opinion type across five years and flag **any new modification**. In India, SEBI additionally requires a **Statement on Impact of Audit Qualifications** filed with annual audited results — it forces management to quantify the qualification or explain why it cannot; read management's number and the auditor's comment on it side by side.

### 8.2 Basis for opinion and going concern

Beyond the modification paragraph, look for a **"Material Uncertainty Related to Going Concern"** section. This is not a qualification and is easy to miss, but it is the auditor stating that the entity's ability to continue operating depends on events outside its control (refinancing, a court outcome, promoter support). Extract the specific dependency and its date. In the US, going-concern doubt also drives disclosure under ASC 205-40 and is usually echoed in the risk factors.

### 8.3 Key Audit Matters (KAM) / Critical Audit Matters (CAM)

India and IFRS jurisdictions: KAMs under SA 701 / ISA 701, required for listed entities, typically 2–6 per report. US: **Critical Audit Matters** under PCAOB AS 3101, generally fewer (often 1–2) and narrower.

For each KAM extract three things: **(a)** the balance or judgement involved, **(b)** why the auditor considered it high risk, **(c)** the specific procedures performed — and whether those procedures actually address the risk (a KAM on inventory existence "addressed" only by reviewing management's reconciliation is weaker assurance than physical attendance).

Then **track KAMs across years.** A newly added or persistently repeated KAM is the auditor pointing at the line item most likely to be restated or impaired later. The highest-signal recurring KAMs:
- Recoverability of trade receivables / expected credit loss
- Revenue recognition on long-term or over-time contracts
- Impairment of goodwill or of investment in a named subsidiary
- Recoverability of loans and advances to related parties
- Capitalisation of development costs or CWIP
- Litigation and tax provisions
- Inventory existence and valuation, especially at third-party locations

Map each KAM to the corresponding note and check the disclosed sensitivity of the assumptions. Compare the KAM list with the company's peers audited by the same firm — a KAM that everyone in the sector carries is a sector characteristic, not a company flag. This is the governing principle applied to auditor language.

### 8.4 Emphasis of Matter (EOM) and Other Matter

**Emphasis of Matter** is not a qualification — the auditor is drawing attention to something already disclosed. That framing makes it easy to skip, which is precisely why serious things live there: going-concern uncertainty, a court-approved **scheme of arrangement** whose accounting overrides normal standards (a recurring device for routing write-offs through reserves instead of the P&L), regulatory forbearance, a pending investigation, or the effects of a material subsequent event. Read every EOM and follow it to the underlying note.

**Other Matter** is where the auditor discloses what they did *not* audit. In a consolidated report, quantify from this paragraph:
- % of consolidated **total assets, revenue and profit** audited by **other (component) auditors**
- % based on **unaudited, management-certified** subsidiary accounts

If 40% of consolidated profit comes from components the principal auditor never touched — or from entities that are unaudited — the word "audited" on the consolidated statements carries far less assurance than it appears to. State this percentage explicitly in your data-quality note.

### 8.5 CARO annexure — India-specific, read clause by clause

The Companies (Auditor's Report) Order 2020 forces the auditor to answer specific factual questions. Read the annexure itself, not the summary; a "no exceptions noted" clause takes seconds, and the exceptions are where the information is. Highest-signal clauses:

| Clause | What it answers | What a problem looks like |
|---|---|---|
| 3(i)(c) | Title deeds of immovable property held in the company's name | Properties on the balance sheet whose title is not with the company |
| 3(i)(d)–(e) | Revaluation of PPE; benami property proceedings | A revaluation gain propping up net worth; any benami proceeding at all |
| 3(ii)(a) | Physical verification of inventory and discrepancies | Discrepancies >10% in any class — the auditor must report them |
| **3(ii)(b)** | Where working-capital limits exceed ₹5 crore: whether **quarterly returns filed with banks agree with the books** | Divergence between what the banks were told and what was booked. Extremely high signal; banks see stock statements monthly |
| 3(iii) | Loans/advances/guarantees given: overdue amounts, terms, **renewals or fresh loans used to settle existing overdues (evergreening)**, loans repayable on demand with no stated terms | Evergreening; interest-free demand loans to group entities |
| 3(iv) | Compliance with s.185/186 on loans and investments | Non-compliance means the transaction itself was unlawful |
| 3(vii) | Statutory dues (GST, PF, ESI, TDS, income tax, customs) — undisputed dues **unpaid beyond six months**; and a list of disputed dues with forum | Unpaid statutory dues are hard evidence of a liquidity squeeze months before ratios show it — companies pay taxes last |
| **3(viii)** | Transactions **not recorded in the books but surrendered/disclosed as income in income-tax assessments** | Direct evidence of unrecorded transactions. Treat any positive answer as a full stop |
| 3(ix)(a)–(f) | Default in repayment to lenders (with amounts and dates); declared **wilful defaulter**; term loans applied for the stated purpose; **short-term funds used for long-term purposes**; funds raised on pledge of subsidiary shares; obligations of subsidiaries/JVs met from group funds | Short-term funds funding long-term assets is a classic pre-crisis asset-liability mismatch. Wilful-defaulter status is disqualifying |
| 3(x) | End-use of IPO/FPO/preferential allotment/private placement proceeds | Money raised for capex deployed into loans to group entities |
| **3(xi)** | Any **fraud** on or by the company; auditor's ADT-4 report to the Central Government; **whistle-blower complaints** considered | The single highest-signal paragraph in the annual report |
| 3(xiii) | Compliance with s.177/188 on related-party transactions and their disclosure | Procedural failure on RPTs, which is usually where substantive failure begins |
| 3(xiv) | Existence and adequacy of internal audit, and whether the auditor considered its reports | No internal audit function in a company of scale |
| 3(xv) | Non-cash transactions with directors (s.192) | Directors acquiring assets from the company without cash |
| 3(xvi) | NBFC/CIC registration where required; unregistered lending activity; number of CICs in the group | A group operating a finance business without registration, or an unexpectedly large CIC count signalling structural complexity |
| 3(xvii) | **Cash losses** in the current and immediately preceding financial year | Cash losses two years running |
| **3(xviii)** | **Resignation of the statutory auditors during the year** and whether the auditor considered the issues raised by the outgoing firm | See §8.7 — this is the strongest routinely available negative signal |
| 3(xix) | Whether, based on ratios, ageing and expected dates of realisation, any **material uncertainty exists about meeting liabilities falling due within one year** | An auditor-endorsed liquidity warning, stated in plain language |
| 3(xx) | Transfer of unspent CSR amounts | Small money, but non-compliance with an easy statutory obligation predicts non-compliance elsewhere |
| 3(xxi) | Qualifications or adverse remarks in the CARO reports of **companies included in the consolidation** | Problems at subsidiaries that the parent's own CARO would not show |

**US analogue:** there is no CARO. The nearest equivalents are Item 9A (Controls and Procedures), Item 3 (Legal Proceedings), Item 4 (Mine Safety, where relevant), the ICFR attestation, and 8-K Items 4.01/4.02. The factual granularity of CARO simply does not exist in the US regime — which means for a US issuer you compensate with more weight on Item 9A, the auditor-change 8-Ks and the PCAOB inspection record.

### 8.6 Internal financial controls (IFC/ICFR)

**India:** a separate opinion under s.143(3)(i) on the adequacy and **operating effectiveness** of internal financial controls over financial reporting, appearing as an annexure to the audit report.
**US:** management's assessment under SOX 404(a) in Item 9A, plus the **auditor's attestation under 404(b) — required only for accelerated and large accelerated filers.** Non-accelerated filers, smaller reporting companies and recent IPOs (which get a transition exemption) have *no* auditor opinion on controls. Note that gap explicitly; it is common in small caps and in newly listed companies. Also read the SOX 302 certifications signed by the CEO and CFO.

Determine whether the opinion is clean or identifies a **material weakness**, and read its description: revenue cut-off, vendor master data, inventory at third-party locations, segregation of duties, IT general controls and access rights, period-end financial reporting process. Distinguish a *material weakness* (reasonable possibility that a material misstatement would not be prevented or detected) from a *significant deficiency* (less severe). Then check whether a weakness reported last year was **remediated or repeated**.

**Why:** a material weakness means the machinery producing the numbers cannot be relied upon to catch a material error. It undermines every ratio you compute downstream. A repeated, unremediated weakness signals either management indifference or deliberate tolerance.

### 8.7 Auditor identity, tenure, rotation, fees and resignation

| What to extract | Where | What a problem looks like |
|---|---|---|
| Audit firm name, appointment year, engagement partner | Audit report signature block; India: firm registration no. and partner membership no.; US: PCAOB Form AP names the engagement partner | A firm with no other listed clients of comparable size; the same small firm auditing multiple group entities |
| Rotation status | India: s.139(2) — individual auditor 5 years, firm 10 years (two terms of five), 5-year cooling off, applicable to listed and prescribed companies | Rotation due but a "new" firm staffed by the same partners, or an affiliate/network firm of the outgoing one |
| **Audit fee vs non-audit fee** | Notes to accounts ("Payment to auditors"); US: DEF 14A audit fee table (audit / audit-related / tax / all other) | Non-audit fees approaching or exceeding audit fees — a direct independence problem. India: s.144 prohibits specified non-audit services outright |
| Fee level vs size | Audit fee vs revenue and vs peer fees | An implausibly low fee for a complex multi-subsidiary group means the work was not done |
| **Auditor change or resignation** | India: exchange filing plus the resignation letter, which must state reasons (SEBI requires detailed reasons and the auditor must comment on unresolved issues); US: **8-K Item 4.01**, which must disclose disagreements and reportable events, with a Letter from the former accountant as Exhibit 16 | Any mid-term resignation. Cited reasons of "pre-occupation" or "other commitments" in a company under stress should be treated as a euphemism |
| **Non-reliance on previously issued financials** | US: **8-K Item 4.02**; India: restatement or revision under s.130/131 | The company formally telling you its old numbers were wrong |
| Late filing | US: NT 10-K / NT 10-Q; India: delayed results filing and exchange penalties | An issuer that cannot close its books on time |
| Auditor quality signals | PCAOB inspection reports for the firm; regulatory bans (India: NFRA/ICAI orders, SEBI debarments) | An auditor under regulatory action, or one whose inspection reports show high deficiency rates |

**Why:** auditors rarely walk away from fees without cause, which makes mid-term resignation arguably the strongest single negative signal in public disclosure. A downgrade in auditor quality, or heavy non-audit fees, weakens the assurance behind every number you are about to use. Read this section together with §9 of `references/07-forensic-red-flags.md` on CFO and audit-committee turnover — auditor and CFO exits often cluster.

---

## 9. Consolidated vs standalone, AOC-1 and the subsidiary map

**Analyse consolidated as the primary basis** for business economics and valuation, then reconcile against standalone. Never mix them within one ratio, and always label which basis each figure came from. Aggregators and screeners routinely show one and label it the other.

| Reconciliation | How to compute | Why it matters |
|---|---|---|
| Revenue, EBITDA, PAT gap | Consolidated minus standalone, per year | Locates where the business actually is — parent or subsidiaries |
| **Debt location** | Borrowings: consolidated vs standalone | Debt sitting in subsidiaries with profit in the parent looks healthy on one basis and stressed on the other |
| **Cash location** | Cash and investments: consolidated vs standalone; then by entity from AOC-1 | Cash in a 51%-owned or overseas subsidiary may be **trapped** — unavailable for dividends, buybacks or parent debt service without tax leakage or minority consent |
| Dividend capacity | Standalone free reserves and standalone cash flow vs dividend paid | A dividend not funded by parent-level cash flow is being funded by borrowing or by upstreaming that may not repeat |
| **PAT attributable to owners vs NCI** | Consolidated PAT split into owners' share and non-controlling interest | Headline consolidated PAT includes profit that is not yours. **Always value on the owners' share**, and use owners' equity for ROE |

**The AOC-1 statement (India)** — the "salient features of the financial statement of subsidiaries/associates/joint ventures", filed as an annexure to the Board's Report. This is the single most underused page in an Indian annual report. It lists **every** subsidiary, associate and JV with shareholding %, turnover, PAT, net worth and investments. US equivalents: **Exhibit 21.1** (list of subsidiaries, but no financials), Reg S-X **Rule 4-08(g)** summarised financial information, and **Rule 3-09** separate audited financial statements for significant equity investees.

**From the AOC-1, extract:**
- Every loss-making subsidiary, **and how many consecutive years** it has been loss-making.
- Whether the parent keeps funding those entities through equity infusion, loans, or guarantees (cross-check the RPT note and CARO 3(iii)).
- Subsidiaries with negative net worth — these are contingent claims on the parent regardless of legal separation.
- Entities with large turnover and negligible profit (possible pass-through or round-tripping structures), and entities with negligible turnover and large assets.
- Newly incorporated, newly acquired, **newly deconsolidated** or struck-off entities. A subsidiary that disappears between two annual reports needs an explanation; deconsolidation is a legitimate route to removing losses and debt from view.
- Overseas subsidiaries in jurisdictions with no operational rationale.

**Consolidation method matters enormously:**
- **Subsidiaries** — line-by-line; their debt and losses are visible.
- **Associates and JVs** — equity method; only the net share of profit appears, and **their debt is entirely invisible on your balance sheet**. A group can carry very large leverage inside 49%-owned entities while showing modest consolidated debt. Read the Ind-AS 112 / IFRS 12 disclosure of interests in other entities, which gives summarised financials for material associates and JVs, and add back your share of their debt when assessing group leverage.
- **Structured entities / SPVs** — check the control assessment. Off-balance-sheet vehicles are disclosed under Ind-AS 112 / IFRS 12; read that note in any infrastructure, real estate or financial company.

**Why:** consolidated shows the economic group; standalone shows what the listed entity actually controls and can pay dividends from. Both are true, and the difference between them is often the whole story.

