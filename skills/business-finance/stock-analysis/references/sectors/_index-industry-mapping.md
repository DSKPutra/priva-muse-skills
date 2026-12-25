# Complete industry mapping — sector router detail

Detail for `_index.md` Step 2: open when a stated industry label needs its mapped playbook or a conditional row's note. Every Yahoo Finance / Morningstar industry below maps to exactly one playbook, as a starting point only — Step 1 of `_index.md` (profit driver) overrules it, and Step 2a there lists the labels that mislead. Rows marked **(added)** are standard industries easy to omit from a screener export. A blank note means the mapping is what it looks like; notes appear only where routing is non-obvious, a sub-case routes elsewhere, or a particular metric set applies.

| Industry | Playbook | Note |
|---|---|---|
| Advertising Agencies | `people-businesses.md` | Billings are the client's money, not revenue. Work on net revenue / gross profit and the conversion ratio. Not `telecom-media.md`. |
| Aerospace & Defense | `infra-capitalgoods.md` | Multi-year programme order book, milestone recognition, and a single government customer that also sets the price. |
| Agricultural Inputs | `chemicals-cement.md` | Fertilisers and agrochemicals: process manufacturing on a subsidised or regulated realisation with a raw-material spread. |
| Airlines | `aviation-hotels.md` | |
| Airports & Air Services | `aviation-hotels.md` | Where the asset is a fixed-term concession with a regulated tariff on an approved asset base, the value is a defined-life annuity — use `infra-capitalgoods.md`. |
| Aluminum | `metals-mining.md` | Power cost is the swing variable; captive power and bauxite integration decide who survives the trough. |
| Apparel Manufacturing | `fmcg-consumer.md` | Only where a brand sets the price. A private-label or contract garment maker has no pricing power — customer concentration and utilisation govern it, as in `Textile Manufacturing`. |
| Apparel Retail | `retail-ecommerce.md` | |
| Asset Management | `holdco-assetmgr.md` | A fee on other people's money: AUM × yield, flows and mix, with performance fees as the low-quality line. A BDC, listed credit fund or CLO vehicle deploying **its own** balance sheet is not a fee business — use `mortgage-reit-specialty-finance.md`. |
| Auto & Truck Dealerships | `auto.md` | Retail economics, not manufacturing: inventory turns, F&I attach, service absorption. Floorplan debt is inventory finance — strip it before computing leverage. |
| Auto Manufacturers | `auto.md` | Separate any captive finance arm and run it through `nbfc.md`; consolidated leverage and ROCE describe neither business. |
| Auto Parts | `auto.md` | Check OEM concentration and whether content per vehicle is rising — that, not industry volume, is the growth. |
| Banks - Diversified | `banks.md` | |
| Banks - Regional | `banks.md` | Deposit franchise quality and geographic loan concentration decide it; a regional bank is a bet on one local economy. |
| Beverages - Brewers | `fmcg-consumer.md` | |
| Beverages - Non-Alcoholic | `fmcg-consumer.md` | |
| Beverages - Wineries & Distilleries | `fmcg-consumer.md` | Maturing stock is a multi-year asset, so structurally high inventory days are the business model, not a warning. |
| Biotechnology | `biotech-clinical.md` | Pre-revenue only. Once an approved product is selling for the company's own account — or for any biosimilar, generic, API, CDMO or CRO business — use `pharma-healthcare.md`. See `_index.md` Step 2a. |
| Broadcasting | `telecom-media.md` | |
| Building Materials | `chemicals-cement.md` | Cement, lime, aggregates: regional realisation per tonne, freight radius and capacity utilisation. |
| Building Products & Equipment | `chemicals-cement.md` | Process manufacture of a construction input — boards, glass, insulation, pipes, tiles, sanitaryware. Where the product is engineered equipment sold on specification (HVAC, elevators, building automation), use `infra-capitalgoods.md`. |
| Business Equipment & Supplies **(added)** | `fmcg-consumer.md` | Branded product through a B2B dealer channel. Demand is corporate office and print spend, several categories of which are in secular decline — establish that before extrapolating volume. |
| Capital Markets | `exchanges-payments.md` | Brokers, investment banks and wealth platforms. Where the firm runs a large trading book, margin lending or prime brokerage, add `banks.md` for funding, capital adequacy and liquidity. |
| Chemicals | `chemicals-cement.md` | |
| Coking Coal | `metals-mining.md` | A steel input, so the cycle is steel's, not power's. Never pool with thermal coal. |
| Communication Equipment | `infra-capitalgoods.md` | Sells to operators, is not one — the driver is their capex budget and tender wins. Cross-read `semiconductors.md` where the value sits in silicon or optics. |
| Computer Hardware | `semiconductors.md` | The component and product cycle sets margin. For a box assembler reselling others' silicon, gross margin is thin and the real analysis is component pass-through and inventory. |
| Confectioners | `fmcg-consumer.md` | |
| Conglomerates | `holdco-assetmgr.md` | Sum-of-the-parts always, each subsidiary through its own playbook. Never a single consolidated multiple. |
| Consulting Services | `people-businesses.md` | |
| Consumer Electronics | `fmcg-consumer.md` | Branded durables: gross margin × velocity, channel inventory, replacement cycle. They buy silicon, they do not make it. |
| Copper | `metals-mining.md` | |
| Credit Services | `nbfc.md` | Only where the company carries the receivable. Networks, acquirers, processors and bureaus take no credit risk — use `exchanges-payments.md`. |
| Department Stores | `retail-ecommerce.md` | |
| Diagnostics & Research | `pharma-healthcare.md` | Labs and CROs on test and study volume × price; life-science tools on installed base and consumable pull-through. Neither has a patent cliff. |
| Discount Stores | `retail-ecommerce.md` | |
| Drug Manufacturers - General | `pharma-healthcare.md` | |
| Drug Manufacturers - Specialty & Generic | `pharma-healthcare.md` | Price erosion, not volume, is the default assumption; check plant inspection history before anything else. |
| Education & Training Services | `people-businesses.md` | Delivered by teachers: seats filled, fee per student, faculty cost and attrition. A self-serve online platform with no delivery headcount is `it-saas.md`. |
| Electrical Equipment & Parts | `infra-capitalgoods.md` | |
| Electronic Components | `semiconductors.md` | Passives, connectors, PCBs — the lead-time and channel-inventory cycle is the semiconductor cycle. |
| Electronic Gaming & Multimedia | `telecom-media.md` | Hit-driven slates carry content risk and capitalised development amortisation. A live-service or subscription game is recurring revenue — bookings, deferred revenue, DAU/MAU, ARPDAU — use `it-saas.md`. |
| Electronics & Computer Distribution | `retail-ecommerce.md` | Distribution, not technology: thin margin on throughput, inventory turns, vendor rebates and working capital. |
| Engineering & Construction | `infra-capitalgoods.md` | |
| Entertainment | `telecom-media.md` | Content amortisation policy decides reported profit; check it before comparing any margin. |
| Farm & Heavy Construction Machinery | `infra-capitalgoods.md` | Dealer channel inventory leads the cycle. Separate the captive finance arm (`nbfc.md`) before any leverage or return figure. |
| Farm Products | `fmcg-consumer.md` | Only for branded packaged players. Unbranded processors — sugar, edible oil, poultry, aquaculture — are price-takers on both sides; read the spread-and-utilisation logic in `chemicals-cement.md`. |
| Financial Conglomerates | `holdco-assetmgr.md` | Sum-of-the-parts, then `banks.md` / `insurance.md` / `nbfc.md` on each regulated subsidiary. Group leverage and group ROE describe nothing. |
| Financial Data & Stock Exchanges | `exchanges-payments.md` | |
| Food Distribution | `retail-ecommerce.md` | Drop size and route density on a low-single-digit margin; the customer is a restaurant or a retailer, not a consumer. |
| Footwear & Accessories | `fmcg-consumer.md` | Where own-channel DTC dominates the mix, add the store and cohort economics from `retail-ecommerce.md`. |
| Furnishings, Fixtures & Appliances | `fmcg-consumer.md` | Consumer durables: the cycle follows housing transactions and credit availability, not consumption. |
| Gambling | `aviation-hotels.md` | Land-based casinos and integrated resorts. An online-only sportsbook or iGaming operator owns no property and earns a hold rate on handle — use `exchanges-payments.md` for volume × take rate, and treat customer acquisition cost as the real cost line. |
| Gold | `metals-mining.md` | All-in sustaining cost per ounce, reserve grade and mine life. The gold price is a macro input, not a company variable. |
| Grocery Stores | `retail-ecommerce.md` | |
| Health Information Services | `it-saas.md` | Healthcare customer, software economics. Patent life, approval risk and clinical throughput have no referent. |
| Healthcare Plans | `insurance.md` | Managed-care metric set only: medical loss ratio, membership by line, premium per member per month, star ratings, risk adjustment. Not the P&C or life set. See `_index.md` Step 2a. |
| Home Improvement Retail | `retail-ecommerce.md` | |
| Household & Personal Products | `fmcg-consumer.md` | |
| Industrial Distribution | `retail-ecommerce.md` | A distributor, not a manufacturer: branch and DC economics, inventory turns, private-label mix, vendor rebates. |
| Information Technology Services | `it-saas.md` | Where the firm owns the delivery outcome. A resource-augmentation model billing a markup on a head with no delivery obligation is `people-businesses.md`. |
| Infrastructure Operations | `infra-capitalgoods.md` | Toll roads, annuity and BOT/HAM concessions: a defined-life cash-flow stream, so DCF over the concession term, never a perpetuity multiple. |
| Insurance - Diversified | `insurance.md` | Split the life and non-life books before valuing — they use different frameworks (EV and VNB versus combined ratio). |
| Insurance - Life | `insurance.md` | |
| Insurance - Property & Casualty | `insurance.md` | |
| Insurance - Reinsurance | `insurance.md` | Catastrophe exposure and reserve development dominate; one year's combined ratio is not information. |
| Insurance - Specialty | `insurance.md` | Genuine underwriters — title, mortgage, credit, warranty. An MGA, MGU or coverholder binding on someone else's paper holds no risk capital — use `insurance-brokers-services.md`. |
| Insurance Brokers | `insurance-brokers-services.md` | No underwriting risk, no float, no combined ratio, no solvency ratio, no meaningful book value. Never `insurance.md`. See `_index.md` Step 2a. |
| Integrated Freight & Logistics | `shipping-logistics.md` | Separate asset-heavy operations from asset-light forwarding; they carry different margins on different revenue bases and must not be blended. |
| Internet Content & Information | `it-saas.md` | Asset-light platform economics. Where revenue is advertising, the demand cycle is the ad cycle — cross-read `telecom-media.md`. |
| Internet Retail | `retail-ecommerce.md` | Establish first whether it is a first-party retailer (gross revenue, owned inventory) or a marketplace (GMV × take rate). The two are not comparable on any margin. |
| Leisure | `fmcg-consumer.md` | Branded discretionary durables — toys, boats, powersports, fitness equipment. Where the company operates venues, capacity is perishable — use `aviation-hotels.md`. |
| Lodging | `aviation-hotels.md` | Distinguish the owner (property NAV, cross-read `realestate-reit.md`) from the asset-light franchisor or manager, which is a royalty on system-wide RevPAR. |
| Lumber & Wood Production | `chemicals-cement.md` | Commodity conversion at a mill, driven by housing starts. A timberland owner is a land-NAV business — `realestate-reit.md`. |
| Luxury Goods | `fmcg-consumer.md` | Pricing power and brand heat are the whole thesis; volume growth without price growth is dilution of the brand. |
| Marine Shipping | `shipping-logistics.md` | |
| Medical Care Facilities | `pharma-healthcare.md` | Hospitals: occupancy, ARPOB, payer mix, case mix and doctor retention. |
| Medical Devices | `pharma-healthcare.md` | Approval pathway and reimbursement coding decide the market; the razor-and-blade consumable stream carries the margin. |
| Medical Distribution | `retail-ecommerce.md` | Fractions of a percent of gross margin on enormous revenue; the analysis is working capital and buy-side scale. No patent, no approval, no pricing power — not `pharma-healthcare.md`. |
| Medical Instruments & Supplies | `pharma-healthcare.md` | |
| Metal Fabrication | `metals-mining.md` | A converter, not a miner: margin is the conversion spread and the metal-cost pass-through lag, so a price spike temporarily inflates both revenue and margin. Where product is engineered to order against a backlog, add `infra-capitalgoods.md`. |
| Mortgage Finance **(added)** | `nbfc.md` | Originator-servicers: gain-on-sale margin, origination volume against the rate cycle, and mortgage servicing rights whose fair-value marks move opposite to origination. Earnings are hedged marks — anchor on book value, not EPS. |
| Oil & Gas Drilling | `oil-gas.md` | Day rates and rig utilisation, running roughly one cycle behind the crude price. |
| Oil & Gas Equipment & Services | `oil-gas.md` | |
| Oil & Gas Exploration & Production | `oil-gas.md` | Reserve life, finding and development cost and decline rate; production growth funded by outspending cash flow is not growth. |
| Oil & Gas Integrated | `oil-gas.md` | Segment-split before anything else — upstream and downstream move in opposite directions on the same crude move. |
| Oil & Gas Midstream | `oil-gas.md` | Fee-based contracted throughput is closer to a regulated utility than to E&P. Quantify the commodity-exposed share of margin, then read `utilities-power.md` for the contracted part. |
| Oil & Gas Refining & Marketing | `oil-gas.md` | |
| Other Industrial Metals & Mining | `metals-mining.md` | |
| Other Precious Metals & Mining | `metals-mining.md` | |
| Packaged Foods | `fmcg-consumer.md` | |
| Packaging & Containers | `chemicals-cement.md` | Process manufacture with resin or board input pass-through; the contract structure decides who bears the input move and with what lag. |
| Paper & Paper Products | `chemicals-cement.md` | |
| Personal Services | `people-businesses.md` | Labour-delivered services. Where delivery runs through owned outlets, add the unit economics from `retail-ecommerce.md`; where franchised, it is a royalty stream. |
| Pharmaceutical Retailers | `retail-ecommerce.md` | Pharmacy chains live on footfall, store throughput, prescription volume and front-of-store mix. Not `pharma-healthcare.md`. |
| Pollution & Treatment Controls | `infra-capitalgoods.md` | Equipment makers — scrubbers, ESPs, membranes, ZLD systems. Order book and customer capex, not route density. Not `waste-environmental.md`. |
| Publishing | `telecom-media.md` | |
| Railroads | `rail-freight.md` | Operating ratio (lower is better), maintenance-of-way capex and network fluidity. Never `shipping-logistics.md`. See `_index.md` Step 2a. |
| Real Estate - Development | `realestate-reit.md` | Revenue recognition on completion makes reported growth lumpy and largely uninformative; pre-sales, collections and the land bank are the real series. |
| Real Estate - Diversified | `realestate-reit.md` | Split rental (recurring, NOI and cap rate) from development (lumpy, completion-based) before valuing either. |
| Real Estate Services | `people-businesses.md` | Brokers, agency, valuation and property managers own no property — commission on transaction volume and fees on managed area. Cap rate, NAV, FFO and occupancy are undefined for them. See `_index.md` Step 2a. |
| Recreational Vehicles | `auto.md` | Dealer floorplan inventory is the leading indicator; channel stuffing precedes every downturn in this category. |
| REIT - Diversified | `realestate-reit.md` | |
| REIT - Healthcare Facilities | `realestate-reit.md` | Landlord to operators, so the risk is operator rent coverage (EBITDAR to rent), not patient volumes. Under a RIDEA structure the REIT takes the operating result instead — check the structure first. |
| REIT - Hotel & Motel | `realestate-reit.md` | It takes the hotel's operating result, not contractual rent, so WALE and lease-expiry schedules are undefined. Read RevPAR, ADR and hotel EBITDA from `aviation-hotels.md`. |
| REIT - Industrial | `realestate-reit.md` | |
| REIT - Mortgage | `mortgage-reit-specialty-finance.md` | Owns no buildings. Occupancy, WALE, same-store NOI, cap-rate spread, FFO and AFFO are undefined. Never `realestate-reit.md`. See `_index.md` Step 2a. |
| REIT - Office | `realestate-reit.md` | Lease expiry schedule and releasing spreads carry the thesis; mark leases to current market rent before accepting reported NOI as durable. |
| REIT - Residential | `realestate-reit.md` | |
| REIT - Retail | `realestate-reit.md` | |
| REIT - Specialty | `realestate-reit.md` | A wrapper, not a business. Route by what the tenant pays for: towers and fibre to `telecom-media.md`; data centres selling power-backed capacity to `utilities-power.md`; timberland as land NAV; net-lease gaming as single-operator rent coverage. |
| Rental & Leasing Services | `mortgage-reit-specialty-finance.md` | Lessor section. Fleet utilisation, lease yield, residual-value risk and funding ladder — a financial business, not an industrial one. See `_index.md` Step 2a. |
| Residential Construction | `realestate-reit.md` | Homebuilders: inventory is land and unsold units, and the land bank is where the balance-sheet risk lives. |
| Resorts & Casinos | `aviation-hotels.md` | |
| Restaurants | `aviation-hotels.md` | Same-store sales, covers and perishable capacity. An asset-light franchisor earning royalties on system sales is a brand annuity — cross-read `fmcg-consumer.md`. |
| Scientific & Technical Instruments | `infra-capitalgoods.md` | Precision instruments sold into R&D and industrial capex; the service and consumable attach carries the margin. Where the customer is a fab, the driving cycle is semi capex — `semiconductors.md`. |
| Security & Protection Services | `people-businesses.md` | Manned guarding and facilities services are labour arbitrage: wage pass-through, attrition and contract renewals. Electronic-security equipment makers are `infra-capitalgoods.md`. |
| Semiconductor Equipment & Materials | `semiconductors.md` | Demand is customer capex, so it leads the chip cycle on the way in and lags it on the way out. |
| Semiconductors **(added)** | `semiconductors.md` | Establish the model first — fabless, foundry, IDM or memory — because gross margin, capital intensity and cycle exposure differ completely between them. |
| Shell Companies | `references/13-situations.md` §15 | Not a sector playbook. There is no business: trust value per share, sponsor promote, warrants, redemption deadline and the fully diluted count are the analysis. Route to a sector playbook only after a merger closes. See `_index.md` Step 2a. |
| Silver | `metals-mining.md` | Frequently a by-product of base-metal mining — check whether silver is primary revenue or a credit against another metal's cost. |
| Software - Application | `it-saas.md` | |
| Software - Infrastructure | `it-saas.md` | |
| Solar | `semiconductors.md` | Cell, wafer, module, inverter and tracker manufacture: utilisation, ASP deflation, inventory write-downs. Polysilicon, glass and encapsulants go to `chemicals-cement.md`; a developer or IPP selling power under a PPA goes to `utilities-power.md`. See `_index.md` Step 2a. |
| Specialty Business Services | `people-businesses.md` | Facilities management, testing/inspection/certification, contact centres — outsourced labour with a contract book. |
| Specialty Chemicals | `chemicals-cement.md` | Test the "specialty" claim against margin stability and customer stickiness; much of what is labelled specialty is a commodity with a longer contract. |
| Specialty Industrial Machinery | `infra-capitalgoods.md` | |
| Specialty Retail | `retail-ecommerce.md` | |
| Staffing & Employment Services | `people-businesses.md` | Gross profit, not revenue, is the top line, and the margin metric is the conversion ratio, not OPM. |
| Steel | `metals-mining.md` | |
| Telecom Services | `telecom-media.md` | |
| Textile Manufacturing | `chemicals-cement.md` | Spinning, weaving and man-made fibre are commodity conversion — the cotton- or polyester-to-yarn spread at a given utilisation. A branded apparel business is `fmcg-consumer.md`. |
| Thermal Coal | `metals-mining.md` | Demand is power generation, so the cycle is the utility cycle. Check whether output moves under long-term linkage and fuel supply agreements or at spot — the earnings volatility differs entirely. |
| Tobacco | `fmcg-consumer.md` | Volume declines structurally and price carries everything; excise and litigation are the real risk register. |
| Tools & Accessories | `fmcg-consumer.md` | Branded durables through retail and pro distribution; channel inventory leads reported sales. Separate any captive dealer-finance book into `nbfc.md`. |
| Travel Services | `aviation-hotels.md` | Distinguish the principal (owns the inventory and the risk) from the agent. For an OTA the driver is take rate on gross bookings, not reported revenue growth. |
| Trucking | `shipping-logistics.md` | Spot-rate cyclical with no network moat. Never `rail-freight.md`. See `_index.md` Step 2a. |
| Uranium | `metals-mining.md` | Sold to utilities on long-term contracts, so the realised price is the contract book rather than spot. Conversion and enrichment are separate process businesses. |
| Utilities - Diversified | `utilities-power.md` | Split regulated from merchant before anything else — one earns an allowed return on a rate base, the other takes price risk. |
| Utilities - Independent Power Producers | `utilities-power.md` | PPA-contracted and merchant capacity are different businesses. Offtaker credit quality and receivable days decide whether the contracted cash flow is real. |
| Utilities - Regulated Electric | `utilities-power.md` | A utility earning its allowed RoE is performing correctly, not poorly; the analysis is rate-base growth and the regulatory relationship. |
| Utilities - Regulated Gas | `utilities-power.md` | Rate-base utilities only. A city gas distributor earning a spread on sourced gas rather than a return on an approved asset base belongs in `oil-gas.md`. |
| Utilities - Regulated Water | `utilities-power.md` | Rate base and allowed return, same frame as electric. A contract operator of municipal water and wastewater with no rate base is a services business — `waste-environmental.md`. |
| Utilities - Renewable | `utilities-power.md` | Selling power under a PPA or feed-in tariff. Manufacturing cells or modules is not a utility — see `Solar` and Step 2a. |
| Waste Management | `waste-environmental.md` | Landfill airspace, internalisation rate and closure and post-closure liabilities — which are debt, and sit outside reported borrowings. |
