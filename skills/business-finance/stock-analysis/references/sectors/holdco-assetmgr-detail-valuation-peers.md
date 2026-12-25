# Holding companies and asset managers — valuation build and peer sets

Detail for `holdco-assetmgr.md`. Open when building a SOTP/NAV, valuing a traditional or alternative manager, or constructing a peer set.

## How to value companies in this sector

**Default method: sum-of-the-parts NAV. Consolidated multiples are sanity checks only.**

### Holding companies and conglomerates — the SOTP build

1. **Listed stakes at market price.** Apply a block/illiquidity discount (10–20%) where the stake exceeds several months of trading volume or is strategically unsellable.
2. **Unlisted operating subsidiaries at segment-appropriate multiples.** EV/EBITDA for capital-intensive assets (cement, power, telecom infra: roughly 7–12x); EV/EBIT or P/E for asset-light services; **P/B calibrated to ROE** for lending and insurance arms (high-quality Indian NBFCs 2–4x P/B, banks 1.5–3x; insurers on embedded value); EV/Sales or GMV multiples only for genuinely early-stage assets. Never one blended multiple across dissimilar segments.
3. **Real estate, land banks and treasury at appraised or market value**, not book.
4. **Deduct holdco standalone net debt** (never consolidated net debt), pension deficits and group guarantees likely to be called.
5. **Deduct the capitalised PV of holdco running costs** (annual cost ÷ discount rate).
6. **Deduct latent tax on unrealised gains.** In India, LTCG on listed equity plus surcharge, and the full corporate rate on unlisted asset sales. Ignoring this is the single most common overstatement of holdco NAV.
7. **Apply a holding-company discount** to the resulting NAV. Calibrate from the company's own 5–10 year discount band and from peers with similar liquidity, governance and upstreaming — not from a textbook number.

**What widens the discount:** illiquid or unlisted-heavy portfolio, no buyback, thin free float, tax leakage on any monetisation, high running costs, poor NAV compounding, promoter entrenchment, complex multi-layer structures.
**What narrows it:** buybacks below NAV, a generous pass-through dividend policy, a listed and liquid portfolio, demonstrated NAV outperformance, simplification or a stated monetisation path.

**Model the catalyst, not just the gap.** Buyback authorisation, demerger or scheme of arrangement, listing of an unlisted sub, delisting or open offer, change in regulatory status (e.g. RBI CIC classification), promoter succession, or index inclusion. Absent a credible catalyst, assume the discount is permanent and underwrite only the NAV compounding plus dividend yield. This is the discipline that separates a genuine holdco idea from a decade-long value trap.

**Operating conglomerates of the Berkshire type** are better valued two-column: investments per share **plus** a capitalised multiple (roughly 9–12x pre-tax) on operating earnings, or on adjusted P/B (~1.2–1.6x). For diversified conglomerates, build segment EV with segment-specific multiples, allocate net debt to the segments that carry it, then apply a **conglomerate discount of 10–25%** where there is real cross-subsidy or capital misallocation — or a **premium** where the parent demonstrably allocates capital better than the market would.

### Traditional asset managers (AMCs, wealth, PMS)

- **P/E on core earnings** — PAT excluding other/treasury income — cross-checked against **EV/AUM** and **market cap / AUM**.
- Indian AMCs are conventionally quoted as a **percentage of QAAUM**: roughly 3–7% of AUM depending on equity mix and growth, with 25–40x P/E for franchise leaders and 12–20x for subscale players. Developed-market traditional managers trade at 8–15x P/E and 1–3% of AUM, reflecting terminal-decline fears from passives.
- **Always strip net cash and the investment book out of market cap** before computing the operating P/E. Indian AMCs typically carry 15–25% of market cap in liquid investments; including it makes the franchise look more expensive than it is.
- A DCF on fee streams is legitimate but must model **yield compression explicitly** — assume 2–4% annual blended yield decline unless mix is genuinely shifting toward equity and alternatives.

### Alternative asset managers

Strict SOTP:
- **(a) FRE capitalised at 18–30x after tax**, with the multiple set by permanent-capital share, flow durability and FRE margin.
- **(b) Net accrued carried interest at a 25–40% haircut** for realisation, timing and clawback risk.
- **(c) Expected future carry** as a separate low-multiple DCF — never bundled into the FRE multiple.
- **(d) Balance-sheet / principal investments at or below carrying value.**
- Cross-check with **P/DE of 15–25x**. Ignore GAAP P/E entirely, and **de-consolidate funds, CLOs and VIEs** before any leverage analysis.
- For hybrids with insurance balance sheets, value **spread-related earnings separately at a much lower multiple (8–12x)** than fee-related earnings — the market is paying for an annuity book, not a fee franchise.

### What NOT to use

Consolidated EV/EBITDA for any group containing a financial subsidiary; consolidated P/E for holdcos; consolidated ROCE; consolidated net debt in a holdco solvency assessment; GAAP P/E for alternative managers; peer-average multiples across conglomerates with different segment mixes; and P/B compared across holdcos without normalising the carrying basis of investments.

## Peer set construction

Do not put these in one peer table. The sub-sectors below have different value drivers, different multiples and different failure modes.

**1. Pure investment holdcos / promoter vehicles.** Compare only against holdcos with (a) similar portfolio liquidity — listed-heavy vs unlisted-heavy, (b) similar governance and free float, (c) similar tax leakage on monetisation, and (d) similar holdco leverage. An Indian family investment company holding decades-old listed stakes at cost is not comparable to a European family holdco that fair-values, buys back stock and publishes NAV monthly, even if both are "holdcos". The comparable statistic is the **discount band**, not P/E or P/B.

**2. Operating conglomerates.** Comparability requires similar **segment mix and similar capital intensity**. Never compare an industrial-plus-financial-services conglomerate to a pure-industrial one; the financial sub makes consolidated EV, D/E and EBITDA incomparable by construction. Where mix differs, do not compare multiples at all — compare segment-level ROCE and incremental ROIC, and compare the SOTP-implied conglomerate discount.

**3. Traditional AMCs.** Split by (a) equity/hybrid share of AUM — a liquid-heavy AMC is a different business at 8–15 bps than an equity-heavy one at 60–75 bps; (b) distribution model — captive bank/parent channel vs open-architecture vs direct/digital; (c) scale — top-5 by AUM enjoy real operating leverage that mid-table players do not; (d) regulatory regime, since TER caps are jurisdiction-specific. Never mix an Indian AMC (SEBI TER slabs, SIP-driven retail annuity) with a US traditional manager facing structural passive outflows.

**4. Alternative managers.** Split by (a) strategy mix — PE vs credit vs real assets vs infra have different fee rates, hurdle structures and duration; (b) permanent vs finite-life capital; (c) FRE-driven vs carry-driven earnings; (d) whether an insurance/annuity balance sheet is attached. A credit manager with 90% permanent capital and 65% FRE/DE is a different security from an opportunistic PE firm whose earnings are carry.

**5. Wealth managers, brokers and platforms** are a separate set again — they earn on client assets without taking manufacturing risk, have different regulatory capital, and should not be benchmarked on AMC bps.

Cross-cutting rule: never build a peer set on market cap or index membership alone. In this sector the accounting treatment of stakes, the liquidity of the portfolio and the fee-earning mix determine comparability — nothing else does.
