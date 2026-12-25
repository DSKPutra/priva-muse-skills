# Exchanges and payments — valuation bands and peer construction

Detail for `exchanges-payments.md`. Open when setting multiples, building a sum-of-the-parts, or deciding which companies may share a peer table. Bands vary with rates, cycle and jurisdiction; use them as orientation, never as a target, and let the company's own history and closest sub-sector peers override them.

## Valuation method

**Default: core P/E and DCF, with a mix-aware sum-of-the-parts. Do not lead with EV/EBITDA and never with P/B.**

**Start from core earnings.** Core PAT is operating profit excluding other and treasury income, taxed at the effective rate. Value the investable corpus separately at, or slightly below, carrying value, excluding restricted funds — core SGF, investor protection fund and regulatory capital — entirely. For Indian market infrastructure institutions especially, a headline P/E on total PAT while a large unrestricted corpus sits inside market cap makes the business look far cheaper than it is.

**DCF works genuinely well here**, better than in most sectors, because volumes are forecastable over a cycle, margins are stable, capex is low and working capital is nil. Build it as **volume × take rate × flow-through margin**. The three assumptions that decide the answer are the terminal take rate (assume compression unless there is a specific reason not to), the mix shift toward recurring revenue, and the probability-weighted impact of an adverse regulatory pricing decision. Run the regulatory scenario as an explicit branch, not as a discount-rate bump.

**Sum-of-the-parts where the mix is genuinely different.** Do not apply one multiple to an entity containing a transaction business, an index and data business, and a technology-services business. Indicative relative levels: index and market-data franchises command the highest multiples (recurring, pricing power, near-zero marginal cost), clearing and depository annuities next, cash-equity transaction revenue lowest. Rating-agency groups with large analytics and research arms must be split the same way; the non-ratings segment often has different growth, margins and competitive dynamics from the ratings franchise.

## Indicative multiple bands

- **Global vertically integrated exchanges and index/data-heavy groups:** high-teens to low-30s P/E, 12–22x EV/EBITDA.
- **Card networks:** premium multiples, typically **25–35x earnings**, justified by roughly 50%+ net margins, near-zero capital intensity and duopoly economics. The question is never whether they are expensive but whether the take rate survives.
- **Merchant acquirers and processors:** structurally de-rated to low-to-mid-teens P/E and single-digit to low-teens EV/EBITDA on disintermediation and pricing fears. Use **net-revenue** multiples only.
- **Rating agencies:** **25–35x**, reflecting oligopoly and a regulatory mandate to be rated, discounted for issuance cyclicality.
- **Indian market infrastructure institutions:** a premium to global peers is common, driven by structural growth in demat accounts and derivative participation. The premium is only defensible if regulatory intervention in derivatives has been explicitly stress-tested.

## Cross-checks and multiples not to use

Useful cross-checks: market cap ÷ annual net revenue; EV ÷ annual contracts or ÷ annual payment volume, comparing like-for-like products only; and the implied terminal take rate embedded in the current price — solve for it and ask whether a regulator would tolerate it.

Do not use: P/B (book value is either negative from buybacks or inflated by client funds); EV/Sales on any gross-revenue reporter; ROE for a company with a bought-back balance sheet; consolidated ROCE without excluding client funds and the SGF; EV computed by netting restricted cash; EV/EBITDA compared across gross and net reporters; or peer-average multiples across sub-sectors with different recurring-revenue shares.

## Peer sets: never one table

These sub-sectors have different pricing power, different regulators and different failure modes.

**1. Vertically integrated derivative exchanges with captive clearing.** They own the matching engine and the CCP, so open interest and margin offsets are locked in. Near-monopoly share, stable take rates, highest multiples. Compare only with each other.

**2. Cash-equity and competitive-venue exchanges.** Where clearing is unbundled or interoperable and best-execution rules permit competing venues (US Reg NMS, EU MiFID/MiFIR), order flow is genuinely contestable and take rates fall every year. Off-exchange internalisation, dark venues and payment-for-order-flow arrangements take share of the addressable pool. Do not benchmark these against a vertically integrated derivatives franchise.

**3. Depositories, registrars and custody-adjacent infrastructure.** Annuity economics: annual issuer charges, per-account and per-debit fees, corporate-action and e-voting fees, KYC infrastructure. Far less volume-sensitive, more account-growth-sensitive, and priced by the regulator. A different beta from exchanges even in the same country.

**4. Clearing corporations and CCPs.** Where separately listed or separately disclosed, treat them as a distinct sub-sector: earnings are margin-float-driven and rate-sensitive, and they carry tail default risk no other sub-sector has.

**5. Index, market-data and analytics providers.** The highest-quality revenue in the sector: recurring licence fees, AUM-linked index royalties, contractual escalators. Comparable to information-services businesses, not to trading venues.

**6. Credit rating agencies.** Issuance-cyclical, regulated, oligopolistic, issuer-pays. Compare only with other rating agencies, and split out non-ratings analytics revenue before comparing margins.

**7. Card networks.** Four-party scheme operators that do **not** earn interchange (interchange goes to the issuer) and do not take credit risk. Revenue is service assessments, data-processing fees, cross-border fees and value-added services, less incentives.

**8. Issuers, acquirers, PSPs, payment aggregators and gateways.** These take credit risk (issuers), merchant and chargeback risk (acquirers), or neither but with thin economics (gateways). Their take rate, capital requirements and regulatory perimeter are entirely different from a network's. **Never place a network and an acquirer in the same peer table**, and never compare a gross-revenue reporter with a net-revenue reporter without restating.

## Cross-cutting splits that must be respected

- **Price-regulated vs price-free markets.** A market with capped interchange or a zero-MDR mandate is a structurally different business from an unregulated one, regardless of similar volumes.
- **Monopoly or duopoly by licence vs contestable markets.** The presence or absence of a realistic second venue determines whether take-rate compression is a certainty or an option.
- **Gross vs net revenue reporting**, restated before any comparison.
- **Currency, tax and transaction-tax regimes** — STT/CTT in India, Section 31 fees in the US, financial transaction taxes in parts of Europe — change both volumes and reported revenue.
