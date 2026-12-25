# Market Mechanics, Corporate Actions and Taxation

Use this when you have a thesis you like and need to know whether it can actually be owned, exited and kept after tax. Run the tradeability gate early, before deep fundamental work on any smallcap, and the supply-calendar and tax layers before sizing or recommending.

Upstream analysis estimates *intrinsic* value; this file governs *realised* return, which differs by whether the market lets you transact at the screen price, whether the share count you divided by is the one you end up with, and how much tax and the transaction stack keep. A correct 30% IRR thesis on a stock in a weekly call auction with a 40% lock-in expiry due and a 20% short-term tax rate is not a 30% IRR. Impact cost, delivery %, float and dilution mean nothing absolutely — read them against sector, size bucket and the stock's own history. Banks, REITs/InvITs and PSUs invert the usual dilution/distribution logic (Sector translation, below).

**Tax warning.** Every rate, threshold, holding period and form here and in the detail files is *indicative and dated*, and depends on jurisdiction, residency, entity type and wrapper; India changed capital-gains and buyback taxation within a single recent financial year. Never quote a rate from memory: verify against the current Finance Act / IRS publication / exchange circular, state the rule's date, split calculations straddling a change by transaction date, and say "rate to be confirmed" where unverified.

This file keeps the method, decision rules and sizing numbers. Full detail for §§1–22 is in the three detail files at the end — open the relevant one before acting on a live surveillance stage, corporate action or tax position.

## 0. The method: gate, calendar, net-of-cost

**Pass 1 — Tradeability gate (10 minutes, first for any sub-largecap).** Surveillance status, price band, median daily traded value, impact cost, delivery %, free float. A punitive surveillance stage, or a position larger than the tape can absorb in a reasonable number of days, ends the work — no fundamental edge survives an inability to exit. Record the result even when it passes; it caps position size downstream.

**Pass 2 — Supply calendar.** One table, forward 24 months, in shares and days of average daily traded value (ADV): lock-in expiries, warrant windows, convertible dates, unused enabling resolutions, ESOP cliffs, promoter/PSU divestment intent, index reviews. Supply is the most predictable source of drawdown and the most routinely ignored.

**Pass 3 — Net-of-cost return.** Subtract round-trip cost stack × expected turnover, dividend tax at the marginal rate, and capital-gains tax at the rate implied by the stated holding period. Report gross and net; a thesis that only works gross does not work. Summarise in three lines: *"Position capped at X on liquidity; Y% of shares released in month Z = N days of ADV; gross 18% IRR becomes ~14% net at a 3-year hold."*

## Tradeability (§§1–6)

**Surveillance (India ASM/GSM/ESM).** Pull current NSE/BSE lists before anything else on a small/microcap; record stage, date applied, consequences, next review. Escalation typically brings 50–100% margin, trade-for-trade (100% delivery, no intraday), bands cut to 5%/2%, periodic call auction (weekly at worst — no continuous market), no pledging or derivatives. Verify the framework; it is revised repeatedly. Screeners miss this silent liquidity killer, and placement signals abnormal price/volume that precedes regulatory action or collapse more often than recovery — a GSM Stage IV name may be unsellable for months. US analogue: SEC suspensions, OTC "caveat emptor", Nasdaq/NYSE deficiency notices, Reg SHO threshold list; OTC names without current information fail automatically.

**Circuits.** India cash bands 20/10/5/2%; F&O stocks have a dynamic band (commonly 10%); T2T/BE bans intraday. US Limit Up–Limit Down gives 5-minute pauses; the Short Sale Restriction follows a 10% intraday fall into the next session. Count *locked* circuits (no counterparty, no exit) separately from circuits touched with volume, over 3–6 months. A locked 5% lower circuit makes −50% take ~14 sessions you cannot sell into; repeated locked upper circuits on a small float indicate operator movement, not demand. Size against the band, not beta.

**Delivery volume (India).** Delivery % from the bhavcopy (30/90/250-day): broadly 25–50% for liquid mid/large caps, higher for illiquid quality compounders, <20% is churn. Rising delivery quantity with price is accumulation; volume spiking while delivery % collapses below its own 250-day norm is churn/operator signature. Benchmark vs sector and own history (index heavyweights structurally run lower). A rally at 15% delivery typically reverses; at 60–70% it is accumulation. Low delivery + rising price + small float is the manipulation fingerprint. US substitute: short interest/days-to-cover, dark volume share, 13F/13D-G.

**Liquidity.** Compute in value, not shares: median daily traded value over 6 months. Days to exit = position ÷ (ADV × 10–20% participation) — ≤5 days core, >20 research-only. Impact cost (NSE publishes for Rs 1 lakh orders) is low bps when liquid, >1% is a red flag, and as an index/F&O eligibility gate it forecasts inclusion. Spread is a few bps liquid, tens of bps smallcap, charged twice; check derivatives exist if you need a hedge. Size is set by exit liquidity, not conviction (Rs 2 crore/day cannot absorb Rs 5 crore without a double-digit move), and liquidity evaporates in drawdowns — stress ADV at 30–50%.

**Halts.** Check suspension history (listing non-compliance, delayed results, auditor resignation, scheme freezes) and compulsory-delisting watchlists; suspension freezes capital indefinitely and can leave an unlisted security. Market-wide breakers at 10/15/20% halt 45 minutes to the rest of the session by time of day. Stops do not execute in halts and gaps print through them — leveraged sizing must survive a full session unable to act, then a 15% lower reopen.

**Free float.** True float = outstanding − promoter/insider − locked-in − strategic/parent/government − pledged. Track promoter, institutional and small-retail buckets and shareholder count quarterly; in India check FPI ceilings/foreign room, since MSCI/FTSE inclusion factors can halve index weight. Float is the denominator for every supply event: 12% float makes a 5% promoter sale enormous, 70% absorbs it. Rising retail count with falling institutional holding is distribution into weak hands; shrinking float + rising price + low delivery is manipulation, not scarcity.

## Dilution and corporate actions (§§7–15)

**Dilution map, in shares:** unused enabling resolutions (~1-year validity; contingent overhang), QIP/follow-on/shelf/ATM, preferential allotments, warrants (25% upfront, 18-month window, lapse history), convertibles FCCB/CCD/OCD/CCPS (price, ratio, reset, maturity), ESOPs (outstanding, vested, exercise price, grant rate), rights, bonus/splits. Use fully diluted share count (all in-the-money instruments convert) and 5–7-year dilution CAGR; restate EPS, P/E and market cap diluted. Basic-share valuation with an in-the-money convertible in the notes is simply wrong.

**Raises and warrants.** An unused authorisation is the company's option to sell discounted shares to others and caps the stock near the floor price — price the overhang now. QIP: size, SEBI floor (two-week VWAP), discount, allottees, use of proceeds, 6-month lock-in, gap rule. Allottee identity is the signal: marquee long-only validates; unknown/promoter-related near the floor is a governance flag. Preferential/warrant lock-ins depend on allottee: commonly 18 months, up to 3 years for promoter minimum contribution (verify ICDR). Promoters exercising warrants far below market transfers wealth from minorities; promoters letting warrants lapse, forfeiting 25%, judged the stock overvalued with their own money — a clean negative signal. US: active ATM on a cash-burner is continuous supply; read PIPE/SPAC warrant terms.

**Convertibles.** Downward-repricing ratchets create death spirals — treat floating conversion prices as a solvency issue. Out-of-the-money convertibles near maturity (especially FCCBs) become hard, often foreign-currency, cash redemption in the debt ladder, not equity. Restate basic EPS.

**Rights.** TERP = (existing × cum-price + new × issue price) ÷ total after issue. India REs trade briefly in demat then lapse worthless; dilution hits only holders who neither subscribe nor sell REs, and retail lapses are a pure 100% entitlement loss. Promoter renouncing signals their view of price or their own liquidity; check whether proceeds fund growth or re-repair the balance sheet. Verify price history is adjusted.

**Bonus/splits.** Zero economic value; verify all price/per-share/screen data is adjusted or backtests lie. Check bonus funding and announcing into strength. Reverse splits are usually cosmetic escapes from minimum-price/surveillance/listing rules on impaired businesses. Retail buying on the announcement is an insider distribution window — ask who is selling.

**Buybacks.** Tender = binding at a fixed premium (India: 15% reserved for holders ≤Rs 2 lakh at record date, often very high acceptance — estimate it); open market = non-binding ceiling, assume partial completion. Check funding source, promoter tendering, and price vs own historical multiple (peak buybacks destroy value like trough issuance). Tax inverts conclusions: Indian buybacks after October 2024 are taxed to the shareholder as dividend at slab rate with share cost as a capital loss; US has a 1% excise on net repurchases and shareholder capital gains. The after-tax answer is the answer.

**Lock-ins.** Size tranches in shares, % of float and days of ADV — the last predicts impact. India typical (verify offer document/ICDR): anchors 50% ~30 days, rest ~90 days; pre-IPO/PE-VC ~6 months, price-insensitive on 10x bases; promoter minimum 18 months–3 years; QIP 6 months; preferential 6–18 months, related parties often sell on release; ESOP cliffs recur. US: 180-day lock-ups with early release, Rule 144, Form 144. The market front-runs these dates; early holders crystallise returns at any price above cost.

**Index flows.** Track eligibility/reviews, not just membership: Nifty/Sensex, AMFI semi-annual reclassification (forces active mid/small funds too), F&O inclusion, MSCI/FTSE float and foreign-room adjustments, S&P additions, Russell reconstitution. Passive demand = weight × tracking AUM in days of ADV; separate announcement from effective date — the move happens between them and partly reverses, so buying post-announcement inclusions is usually buying the top. Timing tool, never a thesis.

**Open offers, delisting, schemes** replace your valuation with a formula price. India: crossing 25% (or creeping limits) triggers an open offer for a further 26%. Voluntary delisting: reverse book building, 90% threshold, limited exit window (US: Rule 13e-3). Demergers: swap ratio, listing gap holding an untradeable entitlement, and cost-basis apportionment — brokers showing the new entity at zero cost overstate gains by the whole sale value. Missing a tender deadline can leave an unlisted share.

## Tax, costs, custody, settlement (§§16–22)

**Capital gains.** India indicative: listed equity/equity funds long-term at 12 months (most other assets 24); post-23 July 2024 STCG s.111A 20%, LTCG s.112A 12.5% with Rs 1.25 lakh annual exemption, no indexation; pre-31 Jan 2018 grandfathering; FIFO matching, reconcile AIS/26AS. US indicative: >1 year long-term at 0/15/20% plus NIIT at higher incomes, short-term ordinary, no annual exemption. Selling a day before the threshold can cost points of tax on the entire gain — check the clock before any exit, split across rule changes. Deferred tax is an interest-free compounding loan; annual turnover pays yearly on a shrinking base, a 10-year hold pays once.

**Dividends.** India: no company distribution tax since 2020; slab rate in shareholder's hands, TDS commonly 10% above a per-company threshold, 15G/15H where eligible; reconcile AIS and claim credit. US: qualified rates need the ex-date holding period; REIT distributions largely non-qualified. Compare after-tax yield at the marginal rate (6% ≈ 4.2% at 30%) — rankings invert. Price falls ~the dividend on ex-date; buying for the dividend only converts capital into taxable income.

**Cost stack.** Round-trip % × turnover. India: STT (rates differ by delivery/intraday/futures/options), exchange and SEBI charges, stamp duty, GST, flat DP charge per sell, brokerage. US: SEC 31, FINRA TAF, payment-for-order-flow in execution, ADR fees, FX spreads. Explicit cost is tens of bps on Indian delivery; implicit half-spread + impact often exceeds it in smallcaps; 4x turnover can drag 1.5–3%/yr pre-tax, more than the alpha. STT taxes turnover, not profit, including losing years; options to expiry have attracted STT far above premium. State friction for any frequent-rebalancing advice.

**Cross-border** holds the largest avoidable losses. Treaty relief needs forms in advance (W-8BEN for US income) and credit claimed at home (India Form 67 by deadline); Indian holders of US equities typically get the DTAA rate only with paperwork done. **PFIC:** US-taxable holders should generally avoid non-US pooled vehicles — s.1291 excess-distribution tax at the highest ordinary rate plus compounding interest and annual Form 8621; screen cash-heavy foreign companies too. **Situs estate tax:** directly held US shares expose a non-resident non-citizen's estate above a very low exemption at up to 40%, with no India–US estate treaty; UK assets carry analogous IHT. Flag exposure and size on any large foreign allocation and refer wrapper structuring to a professional. India outbound: LRS limit and TCS above a threshold (verify); Schedule FA disclosure of all foreign assets/income even at a loss — black-money penalties can dwarf the investment. NRIs in India: TDS on gains at source, PIS/non-PIS, NRE vs NRO repatriability.

**Losses.** India: short-term loss offsets STCG and LTCG, long-term only LTCG; 8-year carry-forward only if filed by the due date; speculative losses only vs speculative gains, 4 years; no wash-sale rule (weigh GAAR and costs). Harvest gains to the annual LTCG exemption for free basis step-up. US: 30-day wash-sale disallowance — the opposite of India and the commonest cross-border mistake; indefinite carry-forward, limited ordinary offset. Plan before year-end (31 Mar India, 31 Dec US).

**Custody.** Reconcile the depository statement (CDSL/NSDL CAS) to the broker ledger — the only independent proof of ownership. Nomination on every demat/trading/fund folio; no pooled/margin re-pledgeable holdings; know POA vs narrower DDPI and margin-pledge vs title transfer; current KYC/bank/contact details. IEPF takes dividends unclaimed 7 years *and the shares* — check inherited/dormant holdings.

**Settlement and deadlines.** India T+1 (optional T+0 for specified stocks), US T+1, others T+2 migrating — verify. You must be settled on the register by record date: under T+1 trade at least one trading day before it (ex-date = record date). Buying on the record date gets only the ex-date price drop. List every response obligation with deadline: subscribe/sell REs, tender into buybacks/open offers/delisting, track scheme listings and apportion cost. Know peak-margin, short-delivery auction and penalty mechanics.

## 23. Sector translation: where this lens inverts

Apply this before concluding on §§7–14; "dilution is bad, high payout is good" breaks in specific sectors.

- **Banks/NBFCs:** issuance is raw material, not weakness. Judge price vs book value per share — above 1x P/B accretive, below destructive — not dilution %. RBI capital/promoter-dilution mandates are timing-forced.
- **Insurers:** solvency-ratio logic; new business consumes capital before earnings.
- **REITs/InvITs:** distributions split into interest/dividend/rental/return-of-capital, taxed differently, return of capital reducing basis — use the trust's breakup, not headline yield. Near-total payout means continuous unit issuance; judge NAV accretion.
- **Miners:** development issuance is normal, pre-producers dilute relentlessly — dilution per unit of reserve added. Commodity ETF/index flows can dominate the tape.
- **PSUs (India):** government holding is standing supply — OFS/disinvestment/buyback are dated policy events; keep divestment permanently on the supply calendar.
- **Smallcap/SME (India):** every mechanic binds hardest, including lot sizes; the gate is a kill criterion, not a caveat.
- **Recent listings:** lock-in calendar dominates fundamentals for 12–18 months; never compare the chart with a seasoned peer's without it.

## Checklist

- [ ] Gate: surveillance stage/date/review, band and locked-circuit days, median ADV, impact cost, delivery % vs sector/own history, true float; days-to-exit stressed at 30–50% ADV; suspension history.
- [ ] Dilution map in shares incl. unused resolutions and warrant lapse history; fully diluted EPS/P/E/market cap and dilution CAGR; convertibles checked for ratchets and cash-redemption maturities.
- [ ] Raises judged by allottee and price vs floor (banks: vs book); rights TERP/RE deadline and promoter take-up; adjusted price history; buyback route, acceptance, funding, after-tax result.
- [ ] 24-month supply calendar in shares/% float/days ADV; index flow in days ADV, announcement vs effective; open offers/delisting/schemes at formula price with cost apportionment.
- [ ] Tax verified with rule date: holding-period clock, straddling changes split, after-tax yield, cost stack × turnover, gross and net return.
- [ ] Cross-border forms, PFIC screen, situs estate exposure, Schedule FA/LRS; loss set-off order and filing deadlines; gain harvesting.
- [ ] Depository reconciled, nomination/KYC/DDPI/IEPF checked; cum-date derived from settlement cycle; response deadlines listed.
- [ ] Sector translation applied before concluding on dilution or payout.

## Detail Files

- `references/16-market-detail-tradeability-float.md` — §§1–6 in full: surveillance consequences, circuits, delivery, liquidity/impact metrics, halts, float. Open with `muse.read` when running the gate or sizing against liquidity.
- `references/16-market-detail-dilution-corporate-actions.md` — §§7–15 in full: dilution-map table, QIP/preferential/warrants, convertibles, rights, bonus/splits, buybacks, lock-in tranches, index flows, open offers/delisting/schemes. Open with `muse.read` when building the dilution map or supply calendar, or any such action is live or authorised.
- `references/16-market-detail-tax-costs-settlement.md` — §§16–22 in full: capital gains, dividends, cost stack, cross-border/PFIC/estate, losses, custody, settlement and response obligations. Open with `muse.read` before sizing or recommending, or whenever tax, friction, custody or a record date could change the answer.
