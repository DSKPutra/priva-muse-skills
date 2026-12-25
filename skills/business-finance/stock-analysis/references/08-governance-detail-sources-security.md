# Governance Detail — Sources and What the Security Confers

Detail for `references/08-governance.md` §0–§1. Open when locating a filing or analysing share class, DVR, ADR/GDR or VIE/contractual control. Indicative ranges vary by market, cycle and period; peer and own-history comparison override every absolute band.

## Where to look

| Item | India (NSE/BSE, Companies Act 2013, SEBI LODR) | US / global (SEC EDGAR) |
|---|---|---|
| Ownership and its trend | Shareholding pattern filed quarterly under LODR Reg 31 (within 21 days of quarter-end); BSE/NSE corporate-announcements pages | DEF 14A beneficial-ownership table; SC 13D/13G and their amendments |
| Insider trades | SEBI PIT Reg 7(2) disclosures (trades above ₹10 lakh in a quarter, filed within 2 trading days); SAST Reg 29 for substantial acquisitions | Forms 3, 4 (within 2 business days) and 5 |
| Pledges | SAST Reg 31 encumbrance disclosures; shareholding-pattern pledge table | Rarely disclosed; look in 13D Item 6, margin-loan disclosures and proxy pledging policy |
| Related parties | Notes to accounts (Ind-AS 24); LODR Reg 23 RPT policy; half-yearly RPT disclosures to exchanges | Notes (ASC 850 / IAS 24); proxy "Certain Relationships and Related Transactions" |
| Board and pay | Corporate Governance Report in the annual report; Reg 27 quarterly CG report; MGT-7 | DEF 14A in full, including CD&A, pay ratio, pay-versus-performance table |
| Auditor | Auditor's report, CARO 2020 annexure, ICFR opinion under s.143(3)(i), Form ADT-3 on resignation, NFRA orders | Audit report, Item 9A (ICFR), 8-K Items 4.01 (auditor change) and 4.02 (non-reliance), PCAOB Form AP and inspection reports |
| Track record | 10 years of annual reports, MD&A, concall transcripts (LODR Reg 46 requires transcripts within 5 working days), analyst-meet decks | 10-K MD&A, earnings-call transcripts, investor-day decks, 8-K guidance releases |
| Integrity record | SEBI orders and adjudications, NCLT/NCLAT, SFIO, income-tax search reports, IiAS / SES / InGovern proxy notes | SEC litigation releases and AAERs, DOJ, class-action dockets, ISS / Glass Lewis reports |

For foreign private issuers filing 20-F, note that the proxy rules do not apply, there is no DEF 14A, compensation may be disclosed only in aggregate, and the company may elect home-country governance practice in place of NYSE/Nasdaq standards (disclosed in Item 16G). The absence of disclosure is not the absence of a problem — say so explicitly rather than scoring the gap as neutral.

---

## 1. What does the security actually confer? Share class, DVR, ADR/GDR, VIE

Do this first, before any other governance work, because it can change the identity of the thing you are analysing. Establish, in one paragraph: which legal entity you would own a claim on, what fraction of votes and of economics that claim carries, and by what legal mechanism the operating profits reach it.

**Dual-class and superior voting rights.** Compute the wedge: voting share minus economic share. A founder holding 12% of economics and 60% of votes has a 48-point wedge, and every minority-protection mechanism downstream (say-on-pay, director elections, majority-of-minority votes) is decorative. Check for a sunset provision — time-based, ownership-based, or transfer/death-triggered — and its date. India: SEBI's 2019 framework permits superior-voting-rights (SR) shares for founders of intensive-technology companies at IPO, with a sunset (5 years, extendable once by shareholder resolution) and coat-tail provisions that collapse SR to ordinary voting on specified resolutions. US: no sunset is required by law, so read the charter.

**DVR (India).** Differential-voting-rights shares in India have historically carried *fewer* votes plus a higher dividend, and they have persistently traded at a large discount to the ordinary share — a discount driven by low liquidity and index exclusion as much as by the voting differential. If you are analysing a DVR line, value it separately: apply the company analysis to the business but the pricing to the specific security, and state the historical discount range and whether any conversion or cancellation scheme is pending. Never quote the ordinary-share multiple as though it applied to the DVR.

**ADR / GDR.** Determine sponsored versus unsponsored; the ratio of ADS to underlying share; the depositary's fees (custody pass-through, typically deducted from dividends); whether the ADR holder can vote and by what instruction mechanism (many depositaries vote uninstructed shares with management); fungibility and whether the ADR can be converted to local shares; and the withholding-tax treatment of the dividend. An ADR premium or discount to the local line, adjusted for the ratio and FX, is a real fact about capital-flow restrictions, not an arbitrage you can assume away.

**VIE and contractual control.** For China-domiciled ADRs and structurally similar EM listings, the listed Cayman holdco frequently does *not* own the operating company. It owns a wholly foreign-owned enterprise (WFOE) that holds a bundle of contracts — exclusive service agreements, equity pledges, powers of attorney — over an onshore entity owned by founders, engineered to satisfy foreign-ownership restrictions in licensed sectors. Establish: whether the operating licences, IP and cash sit inside or outside the consolidated legal perimeter; whether those contracts have ever been tested and enforced in the local courts; the legal route by which onshore cash is upstreamed as dividends and whether capital controls or tax gross-ups impede it; and audit-inspection access (PCAOB inspection status and HFCAA delisting exposure). If the answer is "profitable operating company, contractual claim only, unenforced in court, restricted upstreaming," you are not buying the earnings — you are buying a promise to route the earnings, and that belongs at the top of the risk section, not in a footnote. The same test applies in miniature anywhere the listed entity is a thin holdco whose value resides in entities it does not fully control (§8).

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| Voting/economic wedge | Insider voting % − insider economic % | 0; any wedge above ~10pts needs explicit justification | Measures how much control has been bought without proportionate capital at risk |
| Sunset horizon | Years until superior votes collapse to one-share-one-vote | Defined and dated | An undated wedge is permanent entrenchment |
| DVR discount (India) | (Ordinary price − DVR price) ÷ ordinary price, vs its own 5-year range | Judge against own history only | Establishes whether the discount is normal or a signal |
| ADR ratio and fees | ADS-to-share ratio; depositary fee per ADS per year | Fees small relative to yield | Silently reduces realised income and distorts naive per-share comparisons |
| Consolidated-perimeter test | % of revenue/profit consolidated via contracts rather than equity | 0% for a straightforward company | Contractual consolidation means legal title to earnings is untested |


