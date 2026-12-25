# Market Mechanics Detail — Tax, Costs, Custody and Settlement

Detail for `16-market-mechanics-and-tax.md` §§16–22. Open before sizing or recommending, and whenever holding period, dividend or buyback tax, transaction friction, cross-border withholding/PFIC/estate exposure, loss harvesting, custody or a record-date deadline could change the answer. Every rate, threshold, period and form here is indicative and dated — verify against the current Finance Act / IRS publication / exchange circular, state the date of the rule applied, and split calculations that straddle a rule change by transaction date.

## 16. Capital gains: holding period is a position decision

Confirm the holding-period threshold and rate for the asset class, in the holder's jurisdiction, as of the transaction date.

**India (indicative; verify against current Finance Act).** Listed equity and equity mutual funds: 12 months separates short from long term (24 months for most other assets). Post-23 July 2024, STCG on listed equity under section 111A is **20%**, and LTCG under 112A is **12.5%** with an annual exemption of **Rs 1.25 lakh** and no indexation. Pre-31 January 2018 purchases are grandfathered — cost is stepped up to the higher of actual cost and the 31-Jan-2018 fair market value. Broker tax reports use FIFO matching; reconcile against the AIS / Form 26AS.

**US (indicative; verify).** Long-term treatment requires a holding period exceeding one year; long-term rates are tiered (0/15/20%) with a net investment income tax on top for higher incomes, while short-term gains are taxed as ordinary income. There is no annual capital-gains exemption equivalent to India's.

**Why it matters, in decision terms:**
- A sale one day before the 12-month mark can cost several percentage points of tax **on the entire gain** — money no stock-picking edge recovers. Always check the holding-period clock before recommending an exit.
- Rates changed mid-year in India in 2024, so any multi-period calculation must be **split by transaction date**. Do not apply one rate across a straddling year.
- Deferred capital-gains tax is an interest-free loan from the state that compounds with the position. A strategy that turns over annually pays tax every year on a smaller and smaller base; a 10-year hold pays once. This is a real, quantifiable argument for lower turnover, and it belongs in the recommendation.
- Mismatches between broker P&L and the AIS are a common trigger for tax notices in India.


## 17. Dividend taxation and withholding

**India (indicative; verify).** Post-2020 there is no dividend distribution tax at the company level; dividends are taxed in the shareholder's hands at slab rate as income from other sources. TDS applies (commonly 10%) above an annual per-company threshold; Forms 15G/15H may apply for those eligible. Reconcile dividends received against the AIS and claim the TDS credit — unreconciled credits are simply money lost.

**US (indicative; verify).** Qualified dividends receive long-term capital-gains rates but only if a minimum holding period around the ex-date is satisfied; non-qualified dividends are ordinary income. REIT distributions are largely non-qualified.

Two mechanical points that change conclusions:

1. **Compute after-tax yield at the holder's marginal rate before comparing.** A 6% headline yield is roughly 4.2% after tax at a 30% marginal rate — which can invert a ranking against a lower-yielding grower or a buyback-returning company. Comparing pre-tax dividend yield against post-tax total return is exactly the kind of like-for-unlike comparison this skill exists to prevent.
2. **The price drops by approximately the dividend on the ex-date.** "Buying for the dividend" converts capital into taxable income and nothing else. Note ex-date versus record date carefully (Section 22).

---

## 18. The transaction cost stack: STT, stamp duty, round trip

Model the **full stack for the actual strategy**, then express it as a round-trip percentage and multiply by expected annual turnover.

**India components (rates change; verify each):** Securities Transaction Tax — different rates for delivery buy and sell, intraday sell, futures sell, options premium and options exercise; exchange transaction charges; SEBI turnover fee; stamp duty on the buy side; GST on brokerage and on charges; DP charges levied per sell instruction (a flat fee, so brutal on small sells); brokerage itself.

**US components:** SEC Section 31 fee on sales, FINRA TAF, commissions (often zero at retail, but payment-for-order-flow shows up as worse execution), ADR custody/pass-through fees on foreign holdings, and currency conversion spreads on any cross-border trade.

| Cost concept | How to compute | Indicative magnitude | Why it matters |
|---|---|---|---|
| Round-trip explicit cost | Sum of all statutory + broker charges, buy + sell | Tens of bps for Indian delivery equity | Charged on turnover regardless of profit |
| Round-trip implicit cost | Half-spread × 2 + market impact at your size | Often larger than explicit cost in smallcaps | The cost nobody invoices you for |
| Annual friction drag | Round-trip cost × portfolio turnover | A 4x-turnover strategy can lose 1.5–3% a year before tax | Frequently exceeds the alpha being chased |

**Why it matters.** STT is levied on turnover, not profit — it is a guaranteed drag that scales linearly with churn and is paid in losing years too. The derivative structures deserve specific attention: options held to expiry have historically been charged STT on a basis far larger than the premium, which can make a strategy that looks profitable on the P&L unprofitable in reality. Any recommendation implying frequent rebalancing must state the friction cost explicitly.

---

## 19. Cross-border: withholding, treaty relief, PFIC, estate tax

This is where the largest avoidable losses occur, and none of it appears in any financial statement.

**Dividend withholding and treaty relief.** Foreign dividends are withheld at source. Treaty relief is not automatic — it requires the right form filed *in advance* (a W-8BEN for a non-US person receiving US income, for example), and the foreign tax credit requires the right form filed with the home return (India: Form 67, filed within the prescribed deadline). Indian residents holding US equities are typically withheld at the treaty rate under the India–US DTAA rather than the statutory non-resident rate, and can claim credit — but only if the paperwork was done. **Verify current rates and deadlines.** People routinely surrender double-digit percentages of their dividend income to a missing form.

**PFIC (US persons only, and it is punitive).** A non-US pooled investment — a foreign mutual fund, a UCITS ETF, many foreign holding and investment companies — is generally a Passive Foreign Investment Company for a US taxpayer. The default section 1291 regime taxes "excess distributions" at the highest ordinary rate with a compounding interest charge on deferred amounts, and requires annual Form 8621 filing. QEF and mark-to-market elections can mitigate this but require information the fund may not provide. Practical consequence for this skill: **a US-taxable holder should generally not be steered into non-US pooled vehicles**, and even foreign operating companies must be screened for the income and asset tests if they hold large passive/cash balances. Ordinary foreign operating businesses are usually not PFICs — cash-heavy shells and post-IPO companies sitting on large raises can be.

**Situs-based estate tax (frequently overlooked and potentially catastrophic).** Estate tax can be levied by the country where the *asset* is situated, regardless of where the owner lives or whether their home country has an estate tax. US-situs assets — including directly held US shares — expose a non-resident non-citizen's estate to US estate tax above a very low exemption threshold (far below the domestic exemption), at rates rising to 40%, and India has no estate-tax treaty with the US to relieve it. UK-situs assets carry an analogous inheritance-tax exposure. **This is a structural reason a large direct US-stock holding may be better held through a non-US-situs wrapper** — but that is a legal and tax-planning decision for a qualified professional, and this file's job is to flag the exposure and its size, not to design the structure. Never present a large foreign-equity allocation without naming this.

**India-specific outbound and NRI items.** Remittances abroad fall under the LRS annual limit with TCS on outward remittance above a threshold (verify current rate and threshold). Foreign assets and foreign income must be disclosed in **Schedule FA** of the Indian ITR — non-disclosure carries penalties under black-money legislation that can dwarf the investment itself, and applies even to loss-making or nil-income holdings. For NRIs investing in India: TDS is deducted on capital gains at source (often on gross gains, locking up capital until a refund a year later), PIS/non-PIS account rules apply, and NRE versus NRO determines repatriability.

---

## 20. Loss set-off, carry-forward and harvesting

Know the hierarchy before recommending any realisation.

**India (indicative; verify).**
- Short-term capital loss sets off against **both** STCG and LTCG.
- Long-term capital loss sets off **only** against LTCG.
- Unabsorbed losses carry forward eight assessment years — **but only if the return is filed by the due date.**
- Speculative (intraday) losses set off only against speculative gains and carry forward four years.
- There is **no wash-sale rule**, so an immediate repurchase is permitted — but weigh it against GAAR and against the round-trip STT/brokerage cost of the manoeuvre.
- Harvest **gains** as well as losses: realise gains up to the annual LTCG exemption each year to step up cost basis for free.

**US (indicative; verify).** The **wash-sale rule** disallows a loss if a substantially identical security is bought within 30 days before or after the sale — the opposite of India's position, and the single most common cross-jurisdiction mistake. Capital losses carry forward indefinitely, with a limited annual offset against ordinary income.

**Why it matters.** Filing one day late in India permanently forfeits that year's loss carry-forward — a pure paperwork destruction of real value. Getting the set-off order wrong wastes short-term losses (which could have sheltered gains taxed at the higher short-term rate) against long-term gains taxed at the lower one. And harvesting gains up to an annual exemption is free basis step-up that most investors never claim. Plan before the tax-year end (31 March in India, 31 December in the US), not after.

---

## 21. Custody, demat and account hygiene

Custody failures, not stock selection, cause a large share of permanent retail losses. Check:

- **Reconcile the depository, not the broker.** India: pull the Consolidated Account Statement from CDSL/NSDL and match it to the broker ledger. This is the only independent verification that the shares you think you own exist in your name.
- **Nomination** registered on every demat account, trading account and mutual fund folio. Estates regularly cannot claim holdings without it.
- **Account type:** confirm holdings are not in a pooled or margin-funded account where they can be re-pledged.
- **POA versus DDPI (India):** a broad Power of Attorney historically allowed brokers wide latitude over client securities; the Demat Debit and Pledge Instruction narrows it to specific purposes. Know which you signed. Confirm the margin-pledge flow is used rather than title transfer.
- **KYC, bank mandate and contact details current.** Lapsed KYC freezes accounts; a stale address breaks corporate-action notices.
- **IEPF (India):** dividends unclaimed for seven consecutive years — and **the underlying shares with them** — are transferred to the Investor Education and Protection Fund. Recovery is possible but slow. Check for any unclaimed-dividend history on inherited or long-dormant holdings.

---

## 22. Settlement, record dates and response obligations

**Settlement cycle (verify current):** India operates on T+1 with an optional same-day (T+0) segment for a specified set of stocks; the US moved to T+1; several other markets remain T+2 and are migrating. The cycle directly determines corporate-action eligibility.

**Derive the cum-date rather than memorising it.** To receive an entitlement you must be on the register on the record date, which means your purchase must have *settled* by then. Under a T+1 cycle, a trade must therefore be executed no later than one trading day before the record date — so the ex-date falls on the record date itself, whereas under T+2 it fell a day earlier. Confirm against the specific corporate-action circular for every event, because this convention shifted when settlement cycles changed and stale guidance is everywhere.

**The error to prevent:** buying *on* the record date gets you nothing except the ex-date price drop. This is one of the most common and most entirely avoidable retail mistakes, and it is expensive around rights entitlements and buyback record dates where the entitlement value is material.

**Response obligations — corporate actions that require you to act, with deadlines:**

| Event | Required action | Consequence of inaction |
|---|---|---|
| Rights issue | Subscribe, or sell the REs before the window closes | REs lapse worthless — total loss of entitlement value |
| Tender buyback | Submit the tender through the broker before close | Forgo the premium and the small-shareholder acceptance edge |
| Open offer | Tender by the deadline | May be left holding a stub in a controlled or delisting company |
| Voluntary delisting | Tender in reverse book building or in the exit window | Left holding an unlisted, largely unsaleable security |
| Scheme of arrangement | Usually automatic, but track listing of the resulting entity and apportion cost basis | Overstated capital gain when the broker shows zero cost |

**Margin and settlement penalties.** Understand upfront/peak margin requirements, short-delivery auction mechanics and the auction settlement price. Short delivery pushes your sale into an auction where the settlement price can be far worse than your intended exit, and peak-margin shortfalls attract penalties that compound within a single day.

