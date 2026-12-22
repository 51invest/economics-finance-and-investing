---
lang: en
title: Natural Gas and Electricity Markets
slug: natural-gas-and-electricity-markets
summary: Natural gas is a storable, transportable commodity, while electricity is a secondary energy source that must be balanced in real time; their contracts, costs and risks differ.
---

## What the product is

Natural gas is mostly methane, measured in cubic feet or British thermal units and moved by pipeline or as liquefied natural gas. Electricity is a secondary energy source [4] delivered through the grid; it is hard to store at scale, so supply and demand must balance in real time. Gas trades at hubs such as Henry Hub; power trades in day-ahead, real-time, capacity and ancillary-service markets [5]; retail contracts bundle wholesale prices, network charges and retail costs.

## Rights, obligations and cash flows

| Method | What the holder owns | Cash flows and costs | Main counterparties |
| --- | --- | --- | --- |
| Pipeline gas contract | Gas by heating value, delivery point and daily quantity | Commodity, transport, balancing | Producer, pipeline, distributor |
| Henry Hub futures | Rights and obligations to deliver or close under exchange rules | Margin, mark-to-market, commissions | Exchange, clearinghouse, broker |
| Power supply contract | Power by load profile and time period | Energy, capacity, network charges | Generator, retailer, grid |

The table sets out the same arrangements as flows over time; the amount column uses expressions or document terms, not market data:

| Time or condition | Cash flow | Amount | Currency | Uncertainty |
| --- | --- | --- | --- | --- |
| Sign a pipeline gas contract | Pay by heat value, delivery point and daily quantity | Commodity charge + transportation charge | Contract currency | Daily-quantity variance and imbalance charges; maintenance interruptions |
| Store gas for peaking | Pay injection, storage and withdrawal charges | Per volume and season | Pricing currency | Seasonal spreads can narrow or invert |
| Buy LNG | Pay liquefaction, shipping and regasification | Per heat value and schedule | Trading currency | Route, schedule and regasification capacity constrain delivery; the delivered price differs from pipeline gas |
| Sign a retail power contract | Pay by load profile and period | Energy + capacity + network charges | Settlement currency | Day-ahead versus real-time divergence; supply and demand must balance in real time |
| Trade hub futures | Post margin and mark to market | Notional × margin rate; profit or loss = price change × multiplier | Contract settlement currency | Basis, seasonality and the delivery point |

## Supply chain and participants

Gas flows from wells through processing, pipelines, storage or LNG liquefaction plants to power plants, industry and cities. Power flows from generators through transmission and distribution to users, with a system operator balancing in real time. Cash flows include gas commodity, transport and storage charges, and power energy, capacity, ancillary and network charges. Participants include producers, pipelines, storage operators, generators, retailers, grid operators, users and exchanges. The EIA notes that U.S. regional transmission organizations also act as balancing authorities; a balancing authority keeps demand and supply precisely balanced, and imbalance can cause local or widespread blackouts [2].

## Trading, holding and exit

Henry Hub futures are 10,000 MMBtu, quoted in U.S. dollars per MMBtu, with a minimum tick of $0.001 per MMBtu for direct trades ($10 per contract), physical delivery at Henry Hub, Louisiana, and months covering the current year and the next 12 years[3]. Power forwards or futures vary by peak and off-peak period, node and settlement, and trade on exchanges or over the counter; retail contracts can be fixed, floating or hybrid. Physical gas is scheduled daily; financial contracts are closed or cash-settled before expiry.

## Seasonality and balancing

Gas supply and demand are uneven across the year: heating use concentrates in the cold season, gas-fired generation rises in the hot season with air-conditioning load, and industrial demand and pipeline maintenance cluster in the shoulder seasons, so the same pipeline faces different pressures at different times. Storage is the main buffer for that gap: dry gas can be sent into underground storage for later use [1] and withdrawn when needed. The injection and withdrawal rhythm is set by operators under contracts and operating conditions, and this article deliberately gives no month, inventory level or spread figure, because those differ every year; check public series rather than quoting the wording here.

The seasonal shape of prices is therefore a composite of storage cost, available pipeline capacity and expected demand. A near-versus-far spread is not automatically an expectation of higher prices; it can simply be the cost of holding gas and the return on the capital tied up (the article's own framing).

Cross-border and cross-region flows are seasonal too; the available capacity of liquefaction plants and conditions in destination markets change the opportunity cost of the same cargo [1][6].

On the electricity side, balancing is a continuous matter rather than a seasonal one. Regional transmission organizations also act as balancing authorities; a balancing authority ensures that supply and demand match precisely, and an imbalance may cause a local or widespread outage [2]. What seasons change is how hard balancing is: extreme cold or heat pushes load up and maintenance is usually scheduled away from peaks, so the same rules come under different pressure at different times of year (the article's own framing).

## Costs and risks

Costs include gas commodity, transport, storage, liquefaction and regasification [6], generator fuel and operations, transmission and distribution, capacity, ancillary services, balancing penalties and financing. Risks include weather, pipeline congestion and regional basis, storage levels, LNG shipping, plant outages, fuel prices, power price spikes and negative prices, regulation, counterparties and leverage. Power is hard to store, so short-term imbalance can push prices very high or negative; negative prices reflect local surplus, not free electricity.

## Terms and documents

Gas contracts cover heating value, delivery point, daily quantity, take-or-pay and credit; power contracts cover load profile, node, capacity responsibility and default; futures cover specifications, margin, last trading day and delivery. Convert units before comparing: 1 MWh corresponds to about 3.412 MMBtu of heat, but a gas plant's fuel input depends on its heat rate.

## Comparison and boundaries

| Product | Legal claim | Cash flows | Main risks |
| --- | --- | --- | --- |
| Pipeline gas | Contract lift or delivery | Commodity, transport | Weather, congestion, credit |
| Henry Hub futures | Standardized contract | Margin, mark-to-market | Leverage, basis, delivery |
| Power contract | Supply by load | Energy, capacity, network | Spikes, load, regulation |

Gas and power prices are related but not the same; fuel cost is only part of the power price. LNG links regional markets, but liquefaction, shipping and regasification costs keep prices from converging fully [6].

## Natural gas, LNG, coal, power and nuclear fuel: one energy family

Energy commodities are not one asset class. Natural gas can be stored underground, electricity must balance in real time, coal is priced on heat content, ash and sulfur, nuclear fuel must pass through conversion, enrichment and assembly, and LNG cools gas into a liquid for ocean transport. The five sections below put these objects on one map, not to memorize definitions but to see each one's pricing unit, logistics constraint and failure boundary.

### Natural gas: heat content, hubs and contracts

Natural gas is mostly methane and is measured in cubic feet or British thermal units. Heat content is not a constant: U.S. gas delivered to end users averages about 1,037 Btu per cubic foot, and residential and commercial appliances generally accept 950 to 1,100 Btu/cf. At 1,037 Btu/cf, 1,000 cubic feet (Mcf) equals about 1.037 MMBtu [7][8]. The Henry Hub futures contract is 10,000 MMBtu and is quoted in dollars per MMBtu [3]. A price per thousand cubic feet and a price per million Btu are therefore not the same number until heat content is applied.

Mechanically, gas leaves the wellhead, passes through a processing plant that removes water, carbon dioxide and natural gas liquids to meet pipeline quality, and enters a pipeline that receives it by heat content, delivery point and daily quantity. A buyer nominates daily volume, and a deviation from the nomination creates an imbalance charge. Long-term contracts often include take-or-pay: the buyer commits to a minimum quantity and pays for the shortfall, sometimes with a right to lift the unpaid volume later. Hub price plus basis is the delivered price, and basis reflects pipeline capacity, local storage and congestion.

Teaching example: assume Henry Hub at USD 3.00/MMBtu and a citygate basis of +USD 0.75. The delivered cost of 10,000 MMBtu is (3.00+0.75)×10,000 = USD 37,500. If the contract minimum is 10,000 MMBtu and the buyer only takes 9,000, a take-or-pay clause may still settle 10,000; the 1,000 MMBtu becomes a later lift right or a sunk cost. This is a teaching assumption; the actual terms govern.

Boundaries: heat content varies by basin and composition, so 1 Mcf is not always 1 MMBtu; a hub price is not a delivered price and basis can be positive or negative; the "global gas market" is not fully arbitraged because liquefaction, shipping and regasification separate regions. Pipeline quality, pressure, daily quantity and credit are contract terms, not details to ignore.

### LNG: liquefaction, shipping, regasification and netback

LNG is natural gas cooled to a liquid and carried by ship. The chain runs liquefaction, loading, ocean shipping, regasification at the receiving terminal and pipeline delivery; liquefaction shrinks the volume sharply, which is what makes ocean transport economic [6]. An LNG cargo is usually priced by netback: the destination benchmark minus the logistics cost of getting the gas there.

Mechanically, a seller delivers a cargo into Asia at JKM or Europe at TTF, deducts shipping, regasification, liquefaction fuel and capacity charges, and then subtracts feedgas cost. The residue is netback. U.S. exports often use Henry Hub as the feedgas benchmark and add a liquefaction tolling fee and freight; a long-term contract may charge a fixed capacity fee even when no cargo is loaded [6]. JKM, TTF and Henry Hub are three regional benchmarks, and their spread reflects transport and receiving capacity rather than three quotes for the same molecule [13].

Teaching example: assume JKM at USD 12.00/MMBtu, shipping USD 2.00, regasification USD 0.80, liquefaction USD 2.20 and feedgas USD 3.00. Netback is 12.00−2.00−0.80−2.20 = USD 7.00, and the margin after feedgas is USD 4.00/MMBtu. If JKM falls to USD 7.00, netback is only USD 2.00, below the USD 3.00 feedgas cost, so a spot or floating cargo may divert, defer or cancel under its contract; a long-term take-or-pay buyer may still owe the fixed fee. These are teaching assumptions.

Boundaries: LNG is not pipeline gas; heat content, composition, boiling point, boil-off and terminal compatibility all affect value. Scheduling, the Panama and Suez routes, weather and port congestion change delivered cost. Destination clauses, take-or-pay and cancellation rights in long-term contracts determine whether a buyer can simply buy less when the price falls. A JKM–Henry Hub spread is not by itself an arbitrage profit.

### Coal: heat content, ash, sulfur and transport

Coal is ranked as lignite, subbituminous, bituminous and anthracite, and heat content varies widely: EIA's fuel-value ranges put lignite at 10 to 14.5 MMBtu per ton, bituminous at 20 to 29 and anthracite at 22 to 28 [9]; another page gives subbituminous at about 8,300 to 13,000 Btu per pound and bituminous at about 10,500 to 15,500 Btu per pound [10]. Beyond heat content, ash, sulfur, moisture and volatile matter determine boiler suitability; low-sulfur coal can earn a premium under emission limits [10].

Mechanically, delivered coal cost equals mine price plus transport. EIA reports that in 2022 the average delivered coal price to U.S. power plants was USD 45.78 per short ton, of which transport was USD 18.69, about 41%; for long-distance shipments of Wyoming subbituminous coal to eastern plants, transport can exceed the mine price itself [10]. A price per ton must therefore be converted to a price per MMBtu and then loaded with transport and environmental cost.

Teaching example: assume subbituminous coal at 8,800 Btu/lb; one short ton contains 17.6 MMBtu, so a mine price of USD 20 and rail of USD 25 gives USD 45 per ton, or USD 2.56/MMBtu. Bituminous at 12,000 Btu/lb is 24 MMBtu per ton; mine USD 60 plus rail USD 20 gives USD 80 per ton, or USD 3.33/MMBtu. These are teaching assumptions.

Boundaries: heat content, ash and sulfur vary within a rank, so a national average is not a cargo specification; boiler design determines whether a plant can burn high-ash or high-sulfur coal; carbon costs, mercury rules and rail capacity change economics. Coal is not a homogeneous globally fungible commodity, and export coal and domestic coal have different quality and logistics chains.

### Power: marginal cost, nodes and ancillary services

Electricity is a secondary energy carrier and must balance in real time. U.S. regional transmission organizations (RTOs/ISOs) typically run a day-ahead energy market, a real-time energy market, a capacity market and ancillary-service markets: the day-ahead market schedules generation against next-day forecast load, the real-time market adjusts for deviations every 5 to 15 minutes, the capacity market pays for future availability, and ancillary markets procure regulation, reserves, voltage support and black start [11][12].

The core mechanism is the merit order: the RTO dispatches bids from lowest to highest until demand is met, and the last unit needed sets the clearing price. FERC's teaching example is explicit: Plant A is 600 MW at USD 50/MWh and Plant B is 300 MW at USD 100/MWh. At 500 MW demand only A runs and the clearing price is USD 50; at 825 MW both run and the clearing price is USD 100, so A's 600 MW is also paid USD 100 and earns USD 50/MWh of inframarginal rent [11]. Locational marginal prices also include transmission congestion and losses, so nodes can differ at the same instant.

Teaching example: assume a gas unit with a heat rate of 7,000 Btu/kWh, or 7 MMBtu/MWh, and gas at USD 3/MMBtu. Fuel marginal cost is USD 21/MWh; at a USD 30 clearing price the spark spread is USD 9/MWh before variable O&M, carbon and start-up. At USD 100 the unit earns a large inframarginal rent if it is dispatched, but that is true only when it sits inside the merit order. These are teaching assumptions.

Boundaries: power is hard to store at scale, and short-term imbalance can produce very high or negative prices; negative prices reflect local surplus or minimum-generation constraints, not free electricity. Capacity and energy are separate products, so a capacity payment must not be added to every MWh as if it were energy. Transmission and distribution charges are regulated, and a nodal price is not a retail price; RTO rules, bid units and settlement periods differ.

### Nuclear fuel and storage: conversion, enrichment, assemblies and spent fuel

The nuclear fuel cycle has a front end and a back end. The front end includes mining, milling into yellowcake U₃O₈, conversion into UF₆, enrichment from the roughly 0.7% U-235 in natural uranium to 3%–5%, and fabrication of UO₂ pellets into fuel rods and assemblies. The back end includes spent-fuel storage, recycling and final disposal [14][15]. NRC also lists depleted uranium deconversion and mixed-oxide fabrication, but the United States has no commercial reprocessing facility and spent fuel is in interim storage [15].

Mechanically, enrichment is not "purifying uranium"; it separates isotopes using the small mass difference between U-235 and U-238. Commercial plants mainly use gas centrifuges, producing low-enriched uranium (LEU) and a depleted tail stream. Enrichment is priced in separative work units (SWU) and contracted separately from uranium, conversion and fabrication; EIA's uranium marketing report tracks U₃O₈, SWU and assemblies separately, which shows that nuclear fuel cost is not a single "uranium price" [16]. A pressurized-water reactor typically holds 150–200 fuel assemblies, while a boiling-water reactor holds 370–800 [14].

Teaching example: assume 100 pounds of U₃O₈ at USD 50/lb, a uranium feedstock cost of USD 5,000. That covers the feedstock only, not conversion, SWU, assembly fabrication or transport. Treating the uranium price as total fuel cost understates enrichment and fabrication; conversely, a fall in uranium price does not cut generation cost by the same percentage. These are teaching assumptions, and contracts quote pounds U₃O₈, kilograms of uranium, SWU and assemblies separately.

Boundaries: nuclear fuel is not a homogeneous exchange-traded commodity; procurement, licensing, insurance and safeguards create long lead times. Spent fuel is cooled in pools and later moved to dry storage, and storage is not final disposal. Reprocessing policy differs by country: the United States does not reprocess commercially, while France, Japan and others take different paths [15]. Criticality safety, radiation protection and transport rules apply at every step, so a uranium price curve cannot be mapped directly onto assembly cost.

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-natural-gas-and-electricity-markets-title fig-natural-gas-and-electricity-markets-desc" viewBox="0 0 470 224" width="100%">
<title id="fig-natural-gas-and-electricity-markets-title">Natural Gas and Electricity Markets: concept comparison</title>
<desc id="fig-natural-gas-and-electricity-markets-desc">Natural gas: Storable and transportable; Pipeline and LNG capacity contracts; Weather, storage and transport constraints | Electricity: Must balance in real time; Hard to store at scale; Weather, fuel and grid congestion</desc>
<rect x="0.5" y="0.5" width="469" height="223" rx="12" fill="var(--surface)" stroke="var(--border)"/>
      <rect x="20" y="18" width="430" height="89" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="32" y="38" font-size="13" font-weight="650" fill="var(--accent)" font-family="inherit">Natural gas</text>
      <circle cx="32" cy="51" r="2.4" fill="var(--accent)"/><text x="42" y="54" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">Storable and transportable</tspan></text><circle cx="32" cy="66" r="2.4" fill="var(--accent)"/><text x="42" y="69" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">Pipeline and LNG capacity contracts</tspan></text><circle cx="32" cy="81" r="2.4" fill="var(--accent)"/><text x="42" y="84" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">Weather, storage and transport constraints</tspan></text>
      <rect x="20" y="117" width="430" height="89" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="32" y="137" font-size="13" font-weight="650" fill="var(--accent)" font-family="inherit">Electricity</text>
      <circle cx="32" cy="150" r="2.4" fill="var(--accent)"/><text x="42" y="153" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">Must balance in real time</tspan></text><circle cx="32" cy="165" r="2.4" fill="var(--accent)"/><text x="42" y="168" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">Hard to store at scale</tspan></text><circle cx="32" cy="180" r="2.4" fill="var(--accent)"/><text x="42" y="183" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">Weather, fuel and grid congestion</tspan></text>
</svg>
  <figcaption>Figure 1: Storability and real-time balancing in “Natural Gas and Electricity Markets”. The diagram is conceptual; the documents cited in the article govern the details.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

## Numerical boundary

Storage falls from 80% to 60% and spot rises from 2.6 to 5.0 USD/unit, about 92%; because power cannot be stored, balancing cost rises from 0.8 to 2.0. Gas can be stored, power must be balanced in real time; that is the root of contract design.

The boundary is weather, pipeline capacity and regional markets; the same storage level has different effects where export capacity differs. These are teaching assumptions.

## Related

- Required prerequisite: Crude Oil and Refined Products (MKT-013).
- Related reading: Crude Oil and Refined Products (MKT-013), Assets and Instruments (MKT-001).
- Background entry points: [17][18]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Natural Gas and Electricity Markets: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Natural Gas and Electricity Markets — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Natural Gas and Electricity Markets: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Natural gas is a</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">storable, transpo…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Natural gas is</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a storable,</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">transportable</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">commodity,</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">while electricit…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">What the product is</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">What the product</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">is: Natural gas…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">What the product</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> is: Natural</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">gas is mostly</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">methane, measure</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">d in cubic feet…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Costs and risks</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Costs include</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">gas commodity…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Costs include</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">gas commodity,</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">transport,</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">storage, liquefa</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ction and…</text>
    </g>
    <line x1="108" y1="144" x2="123" y2="144" stroke="var(--border)" stroke-width="1.1"/>
    <path d="M120 140 L125 144 L120 148" fill="none" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="217" y1="144" x2="232" y2="144" stroke="var(--border)" stroke-width="1.1"/>
    <path d="M229 140 L234 144 L229 148" fill="none" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="14" y1="250" x2="326" y2="250" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="266" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reading order: test the problem, then the mechanism, then whether the judgment overreaches.</text>
    <text x="14" y="280" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">If a middle step lacks evidence, later conclusions are hypotheses, not facts.</text>
    <text x="14" y="294" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Structural illustration, not a new data chart; sample is the article's own argument.</text>
  </svg>
  <figcaption>Figure 2: Natural Gas and Electricity Markets — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Natural Gas and Electricity Markets: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Natural Gas and Electricity Markets: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Costs include gas</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">commodity, transport,</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">storage, liquefaction and</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">regasification , generator…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| Product | Legal claim |</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Cash flows | Main risks | |</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">--- | --- | --- | --- | |</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Pipeline gas | Contract…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Natural Gas and Electricity Markets — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Natural Gas and Electricity Markets: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Natural Gas and Electricity Markets: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Natural gas is a</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">storable, transportab…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Costs include gas</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">commodity, transport…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| Product | Legal claim | Cash</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">flows | Main risks | | --- |…</text>
    </g>
    <g>
      <rect x="14" y="168" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="188" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Check</text>
      <text x="82" y="188" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Define first, then compare; never judge</text>
      <text x="82" y="204" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">labels only</text>
      <text x="200" y="188" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Correlation is not causation; a local case is not universal</text>
    </g>
    <text x="14" y="244" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Comparison illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 4: Natural Gas and Electricity Markets — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

The next two figures put the article's key numbers on axes to test the boundary; all numbers are teaching assumptions.

<figure>
  <svg role="img" aria-labelledby="fig-mkt-014-natural-gas-and-electricity-markets-en-5-title fig-mkt-014-natural-gas-and-electricity-markets-en-5-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-014-natural-gas-and-electricity-markets-en-5-title">Gas and power cost components (teaching assumption)</title>
    <desc id="fig-mkt-014-natural-gas-and-electricity-markets-en-5-desc">Gas and power cost components. Power adds real-time balancing; gas can be stored, electricity cannot. Numbers are teaching assumptions, not official statistics.</desc>
    <rect x="0.5" y="0.5" width="459" height="299" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <text x="22" y="27" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">Gas and power cost components</text>
    <text x="22" y="43" font-size="8.2" fill="var(--muted)" font-family="inherit">Wellhead, pipeline, storage, balancing, delivery</text>
    <text x="438" y="27" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">USD/unit</text>
    <line x1="54" y1="236" x2="430" y2="236" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92" x2="54" y2="236" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92.0" x2="430" y2="92.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="95.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">2</text>
<line x1="54" y1="139.5" x2="430" y2="139.5" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="142.5" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">1.34</text>
<line x1="54" y1="187.0" x2="430" y2="187.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="190.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">0.68</text>
<line x1="54" y1="236.0" x2="430" y2="236.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="239.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">0</text>
    <rect x="70.5" y="92.0" width="42.1" height="144.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="91.6" y="87.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">2</text><text x="91.6" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">Wellhead</text>
<rect x="145.7" y="164.0" width="42.1" height="72.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="166.8" y="159.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">1</text><text x="166.8" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">Pipeline</text>
<rect x="220.9" y="200.0" width="42.1" height="36.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="242.0" y="195.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">0.5</text><text x="242.0" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">Storage</text>
<rect x="296.1" y="178.4" width="42.1" height="57.6" rx="4" fill="var(--accent)" opacity=".82"/><text x="317.2" y="173.4" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">0.8</text><text x="317.2" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">Balancing</text>
<rect x="371.3" y="185.6" width="42.1" height="50.4" rx="4" fill="var(--accent)" opacity=".82"/><text x="392.4" y="180.6" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">0.7</text><text x="392.4" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">Delivery</text>
  </svg>
  <figcaption>Figure 5: Gas and power cost components (teaching assumption). Power adds real-time balancing; gas can be stored, electricity cannot; unit: USD/unit. Sample: teaching example in this article.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mkt-014-natural-gas-and-electricity-markets-en-6-title fig-mkt-014-natural-gas-and-electricity-markets-en-6-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-014-natural-gas-and-electricity-markets-en-6-title">Storage and spot price (teaching assumption)</title>
    <desc id="fig-mkt-014-natural-gas-and-electricity-markets-en-6-desc">Storage and spot price. Lower storage makes spot and balancing costs steeper; power spikes are more extreme than gas. Numbers are teaching assumptions, not official statistics.</desc>
    <rect x="0.5" y="0.5" width="459" height="299" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <text x="22" y="27" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">Storage and spot price</text>
    <text x="22" y="43" font-size="8.2" fill="var(--muted)" font-family="inherit">Storage from 60% to 95%</text>
    <text x="438" y="27" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">USD/unit</text>
    <line x1="54" y1="64" x2="72" y2="64" stroke="var(--accent)" stroke-width="2.2"/><text x="77" y="67" font-size="8" fill="var(--text)" font-family="inherit">Spot price</text>
<line x1="204" y1="64" x2="222" y2="64" stroke="var(--muted)" stroke-width="2.2"/><text x="227" y="67" font-size="8" fill="var(--text)" font-family="inherit">Balancing cost</text>
    <line x1="54" y1="230" x2="430" y2="230" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92" x2="54" y2="230" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92.0" x2="430" y2="92.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="95.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">5</text>
<line x1="54" y1="137.5" x2="430" y2="137.5" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="140.5" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">3.35</text>
<line x1="54" y1="183.1" x2="430" y2="183.1" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="186.1" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">1.7</text>
<line x1="54" y1="230.0" x2="430" y2="230.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="233.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">0</text>
    
    <path d="M54.0 92.0 L148.0 136.2 L242.0 158.2 L336.0 169.3 L430.0 174.8" fill="none" stroke="var(--accent)" stroke-width="2.2"/>
<circle cx="54.0" cy="92.0" r="3.2" fill="var(--accent)"/><text x="54.0" y="85.0" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">5</text>
<circle cx="148.0" cy="136.2" r="3.2" fill="var(--accent)"/><text x="148.0" y="129.2" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">3.4</text>
<circle cx="242.0" cy="158.2" r="3.2" fill="var(--accent)"/><text x="242.0" y="151.2" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">2.6</text>
<circle cx="336.0" cy="169.3" r="3.2" fill="var(--accent)"/><text x="336.0" y="162.3" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">2.2</text>
<circle cx="430.0" cy="174.8" r="3.2" fill="var(--accent)"/><text x="430.0" y="167.8" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">2</text>
<path d="M54.0 174.8 L148.0 191.4 L242.0 207.9 L336.0 216.2 L430.0 219.0" fill="none" stroke="var(--muted)" stroke-width="2.2"/>
<circle cx="54.0" cy="174.8" r="3.2" fill="var(--muted)"/><text x="54.0" y="167.8" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">2</text>
<circle cx="148.0" cy="191.4" r="3.2" fill="var(--muted)"/><text x="148.0" y="184.4" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">1.4</text>
<circle cx="242.0" cy="207.9" r="3.2" fill="var(--muted)"/><text x="242.0" y="200.9" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">0.8</text>
<circle cx="336.0" cy="216.2" r="3.2" fill="var(--muted)"/><text x="336.0" y="209.2" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">0.5</text>
<circle cx="430.0" cy="219.0" r="3.2" fill="var(--muted)"/><text x="430.0" y="212.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">0.4</text>
    <text x="54.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">60%</text>
<text x="148.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">70%</text>
<text x="242.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">80%</text>
<text x="336.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">90%</text>
<text x="430.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">95%</text>
  </svg>
  <figcaption>Figure 6: Storage and spot price (teaching assumption). Lower storage makes spot and balancing costs steeper; power spikes are more extreme than gas; unit: USD/unit. Sample: teaching example in this article.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="df-mkt-014-c7-7-en-t df-mkt-014-c7-7-en-d" viewBox="0 0 460 280" width="100%">
<title id="df-mkt-014-c7-7-en-t">World Bank commodity price: Natural gas, US (2000–2026)</title>
<desc id="df-mkt-014-c7-7-en-d">World Bank Pink Sheet monthly nominal USD price series from 2000-01 to 2026-09, 321 observations.</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,203.2 43.2,200.1 44.4,198.3 45.6,195.1 46.8,187.9 47.9,178.6 49.1,182.8 50.3,176.9 51.5,168.3 52.7,168.9 53.9,161.9 55.1,117.0 56.3,127.3 57.4,160.8 58.6,167.0 59.8,166.9 61.0,179.5 62.2,186.1 63.4,194.2 64.6,196.2 65.8,206.7 66.9,202.8 68.1,204.0 69.3,203.3 70.5,205.4 71.7,204.6 72.9,195.1 74.1,190.0 75.3,189.0 76.4,192.6 77.6,195.8 78.8,194.3 80.0,188.0 81.2,180.7 82.4,181.8 83.6,172.6 84.8,163.7 85.9,132.6 87.1,156.6 88.3,165.3 89.5,158.0 90.7,159.0 91.9,169.0 93.1,169.5 94.3,174.3 95.4,173.9 96.6,175.3 97.8,154.2 99.0,154.7 100.2,164.1 101.4,163.8 102.6,159.6 103.8,151.4 104.9,152.4 106.1,156.9 107.3,163.8 108.5,167.3 109.7,150.5 110.9,154.7 112.1,148.3 113.3,153.9 114.4,154.1 115.6,143.1 116.8,140.8 118.0,149.7 119.2,140.2 120.4,134.4 121.6,108.0 122.8,65.1 123.9,56.7 125.1,97.5 126.3,65.8 127.5,120.8 128.7,136.3 129.9,144.0 131.1,141.5 132.3,153.3 133.4,153.4 134.6,152.6 135.8,142.7 137.0,171.0 138.2,156.5 139.4,136.8 140.6,148.3 141.8,148.3 142.9,129.9 144.1,141.1 145.3,134.9 146.5,134.7 147.7,138.8 148.9,153.0 150.1,153.3 151.3,154.6 152.4,145.4 153.6,140.9 154.8,140.8 156.0,129.5 157.2,122.3 158.4,111.1 159.6,101.4 160.8,86.9 161.9,67.8 163.1,88.0 164.3,126.2 165.5,133.6 166.7,146.3 167.9,147.1 169.1,158.7 170.3,166.0 171.4,175.5 172.6,183.0 173.8,188.9 175.0,184.8 176.2,185.0 177.4,190.4 178.6,193.5 179.8,196.0 180.9,182.1 182.1,186.4 183.3,164.2 184.5,158.4 185.7,164.6 186.9,178.5 188.1,182.2 189.3,180.2 190.4,171.9 191.6,174.0 192.8,178.2 194.0,183.6 195.2,189.8 196.4,185.9 197.6,179.2 198.8,175.9 199.9,181.4 201.1,182.7 202.3,179.2 203.5,178.2 204.7,175.1 205.9,176.9 207.1,181.7 208.3,183.6 209.4,188.0 210.6,192.3 211.8,193.4 213.0,199.7 214.2,201.9 215.4,206.5 216.6,209.4 217.8,202.9 218.9,202.6 220.1,196.2 221.3,197.6 222.5,197.6 223.7,191.3 224.9,188.4 226.1,191.0 227.3,191.2 228.4,191.2 229.6,184.8 230.8,180.1 232.0,181.8 233.2,184.6 234.4,187.3 235.6,189.8 236.7,187.3 237.9,186.7 239.1,187.3 240.3,179.2 241.5,173.1 242.7,156.3 243.9,170.7 245.1,174.0 246.3,174.9 247.4,174.8 248.6,182.2 249.8,183.9 251.0,183.4 252.2,185.4 253.4,181.0 254.6,189.8 255.8,195.9 256.9,197.5 258.1,198.2 259.3,201.1 260.5,197.6 261.7,198.6 262.9,197.8 264.1,198.7 265.3,200.1 266.4,204.5 267.6,207.7 268.8,209.8 270.0,205.1 271.2,209.2 272.4,212.7 273.6,210.0 274.8,209.8 275.9,201.2 277.1,198.3 278.3,198.3 279.5,195.9 280.7,196.2 281.9,202.1 283.1,187.9 284.3,192.1 285.4,197.9 286.6,197.0 287.8,194.5 289.0,193.9 290.2,196.3 291.4,196.0 292.6,197.1 293.8,196.0 294.9,197.4 296.1,195.6 297.3,198.7 298.5,184.2 299.7,199.9 300.9,199.5 302.1,198.4 303.3,198.2 304.4,196.2 305.6,197.8 306.8,196.0 308.0,195.8 309.2,191.8 310.4,180.6 311.6,182.6 312.8,194.5 313.9,199.2 315.1,196.3 316.3,200.1 317.5,200.4 318.7,203.4 319.9,204.0 321.1,205.8 322.3,201.1 323.4,204.4 324.6,200.1 325.8,205.5 327.0,208.3 328.2,209.8 329.4,211.5 330.6,212.1 331.8,212.0 332.9,213.9 334.1,212.1 335.3,204.8 336.5,209.8 337.7,205.4 338.9,200.9 340.1,201.6 341.3,199.9 342.4,168.2 343.6,201.3 344.8,200.7 346.0,197.0 347.2,192.5 348.4,185.0 349.6,181.7 350.8,167.7 351.9,162.8 353.1,168.9 354.3,185.9 355.5,178.0 356.7,173.6 357.9,170.7 359.1,148.9 360.3,127.7 361.4,133.9 362.6,139.3 363.8,119.1 365.0,132.7 366.2,160.9 367.4,165.4 368.6,162.5 369.8,192.0 370.9,203.7 372.1,204.8 373.3,206.6 374.5,206.7 375.7,206.3 376.9,201.5 378.1,201.1 379.3,200.3 380.4,195.6 381.6,199.3 382.8,201.7 384.0,193.1 385.2,212.4 386.4,215.3 387.6,214.0 388.8,207.0 389.9,202.0 391.1,207.7 392.3,208.8 393.5,205.4 394.7,205.9 395.9,207.4 397.1,195.3 398.3,181.0 399.4,179.4 400.6,180.6 401.8,190.2 403.0,193.9 404.2,195.3 405.4,193.0 406.6,196.7 407.8,195.9 408.9,192.9 410.1,185.1 411.3,179.0 412.5,135.1 413.7,187.5 414.9,194.7 416.1,198.6 417.3,196.4 418.4,193.5 419.6,197.0 420.8,198.6 422.0,196.2"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">14.5 USD per million British thermal units</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">0.5 USD per million British thermal units</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2000</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2026</text>
</svg>
  <figcaption>Figure 7: World Bank commodity price — Natural gas, US. Unit: USD per million British thermal units; sample: monthly nominal USD prices from 2000-01 to 2026-09, 321 observations; Source: World Bank Commodity Price Data (The Pink Sheet), updated 2026-10-02, see source [19]; reproducible data table: docs/data-verification/wb-commodity-prices-2000-2026.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="df-mkt-014-c8-8-en-t df-mkt-014-c8-8-en-d" viewBox="0 0 460 280" width="100%">
<title id="df-mkt-014-c8-8-en-t">World Bank commodity price: Natural gas, Europe (2000–2026)</title>
<desc id="df-mkt-014-c8-8-en-d">World Bank Pink Sheet monthly nominal USD price series from 2000-01 to 2026-09, 321 observations.</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,211.2 43.2,211.0 44.4,210.8 45.6,210.4 46.8,210.7 47.9,210.6 49.1,209.8 50.3,209.7 51.5,209.6 52.7,209.0 53.9,208.8 55.1,208.7 56.3,208.2 57.4,208.3 58.6,208.4 59.8,208.6 61.0,208.9 62.2,208.9 63.4,210.3 64.6,210.2 65.8,210.2 66.9,210.8 68.1,211.0 69.3,211.1 70.5,211.9 71.7,212.0 72.9,212.1 74.1,212.5 75.3,212.4 76.4,212.3 77.6,212.1 78.8,212.0 80.0,211.8 81.2,211.4 82.4,211.2 83.6,211.2 84.8,210.6 85.9,210.5 87.1,210.3 88.3,209.6 89.5,209.6 90.7,209.6 91.9,209.6 93.1,209.7 94.3,209.8 95.4,210.0 96.6,209.9 97.8,209.8 99.0,210.0 100.2,210.0 101.4,210.0 102.6,209.9 103.8,209.8 104.9,209.7 106.1,209.1 107.3,208.9 108.5,208.8 109.7,207.8 110.9,207.5 112.1,207.4 113.3,206.3 114.4,206.3 115.6,206.2 116.8,205.4 118.0,205.3 119.2,205.3 120.4,204.1 121.6,203.8 122.8,203.7 123.9,202.1 125.1,201.7 126.3,201.6 127.5,200.5 128.7,200.6 129.9,200.5 131.1,199.9 132.3,199.8 133.4,199.8 134.6,199.1 135.8,198.8 137.0,198.7 138.2,198.2 139.4,198.1 140.6,198.3 141.8,199.1 142.9,199.1 144.1,199.6 145.3,200.4 146.5,200.5 147.7,200.4 148.9,200.1 150.1,199.6 151.3,199.2 152.4,197.7 153.6,197.0 154.8,197.0 156.0,194.2 157.2,193.9 158.4,193.4 159.6,190.7 160.8,190.3 161.9,189.7 163.1,185.7 164.3,185.1 165.5,184.6 166.7,182.1 167.9,182.3 169.1,183.1 170.3,186.8 171.4,193.4 172.6,193.7 173.8,199.3 175.0,200.2 176.2,200.6 177.4,203.5 178.6,202.9 179.8,202.5 180.9,201.4 182.1,200.9 183.3,200.4 184.5,198.6 185.7,198.6 186.9,198.3 188.1,201.5 189.3,202.1 190.4,201.0 191.6,200.3 192.8,199.4 194.0,199.8 195.2,199.8 196.4,199.1 197.6,198.7 198.8,196.7 199.9,197.3 201.1,197.3 202.3,195.0 203.5,195.1 204.7,195.2 205.9,193.5 207.1,193.9 208.3,193.8 209.4,192.5 210.6,192.7 211.8,192.3 213.0,192.4 214.2,193.2 215.4,191.2 216.6,192.5 217.8,192.0 218.9,192.3 220.1,193.2 221.3,193.1 222.5,193.3 223.7,192.1 224.9,191.6 226.1,191.7 227.3,191.5 228.4,191.7 229.6,191.5 230.8,189.1 232.0,190.5 233.2,191.4 234.4,192.1 235.6,192.0 236.7,192.9 237.9,192.6 239.1,192.5 240.3,192.2 241.5,192.1 242.7,192.8 243.9,193.8 245.1,194.1 246.3,195.3 247.4,196.3 248.6,197.5 249.8,197.8 251.0,197.6 252.2,196.3 253.4,198.4 254.6,196.2 255.8,197.5 256.9,199.8 258.1,199.8 259.3,203.3 260.5,203.5 261.7,203.5 262.9,203.5 264.1,204.3 265.3,204.4 266.4,205.0 267.6,206.2 268.8,207.2 270.0,208.8 271.2,209.8 272.4,209.9 273.6,209.8 274.8,208.9 275.9,207.9 277.1,208.2 278.3,209.6 279.5,209.1 280.7,206.6 281.9,205.8 283.1,206.4 284.3,204.7 285.4,205.0 286.6,207.4 287.8,207.4 289.0,207.2 290.2,207.6 291.4,207.4 292.6,206.3 293.8,205.2 294.9,204.7 296.1,203.5 297.3,202.4 298.5,203.5 299.7,203.4 300.9,203.4 302.1,202.9 303.3,201.6 304.4,201.7 305.6,201.4 306.8,200.2 308.0,196.9 309.2,198.6 310.4,199.8 311.6,200.5 312.8,202.1 313.9,205.0 315.1,207.0 316.3,207.6 317.5,208.9 318.7,210.7 319.9,210.6 321.1,210.4 322.3,209.2 323.4,207.2 324.6,207.0 325.8,208.3 327.0,210.6 328.2,212.2 329.4,212.7 330.6,214.1 331.8,215.3 332.9,214.9 334.1,214.8 335.3,212.3 336.5,209.8 337.7,207.6 338.9,207.8 340.1,205.4 341.3,202.1 342.4,204.7 343.6,204.8 344.8,202.4 346.0,198.3 347.2,195.1 348.4,190.0 349.6,183.2 350.8,166.1 351.9,147.0 353.1,155.0 354.3,130.9 355.5,153.5 356.7,155.9 357.9,120.8 359.1,144.4 360.3,151.4 361.4,141.2 362.6,100.0 363.8,56.7 365.0,82.0 366.2,128.6 367.4,136.2 368.6,135.5 369.8,172.2 370.9,180.6 372.1,187.0 373.3,187.6 374.5,195.5 375.7,195.0 376.9,196.8 378.1,193.0 379.3,192.2 380.4,185.2 381.6,185.4 382.8,192.3 384.0,196.8 385.2,200.1 386.4,199.2 387.6,197.9 388.8,195.5 389.9,193.8 391.1,195.0 392.3,190.3 393.5,191.7 394.7,189.0 395.9,186.7 397.1,186.9 398.3,185.0 399.4,183.4 400.6,188.3 401.8,192.1 403.0,192.0 404.2,190.3 405.4,192.0 406.6,193.1 407.8,193.2 408.9,193.7 410.1,194.8 411.3,197.0 412.5,191.7 413.7,192.9 414.9,177.5 416.1,183.3 417.3,181.5 418.4,183.8 419.6,177.1 420.8,170.1 422.0,160.1"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">75.5 USD per million British thermal units</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-3.9 USD per million British thermal units</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2000</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2026</text>
</svg>
  <figcaption>Figure 8: World Bank commodity price — Natural gas, Europe. Unit: USD per million British thermal units; sample: monthly nominal USD prices from 2000-01 to 2026-09, 321 observations; Source: World Bank Commodity Price Data (The Pink Sheet), updated 2026-10-02, see source [19]; reproducible data table: docs/data-verification/wb-commodity-prices-2000-2026.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="df-mkt-014-c9-9-en-t df-mkt-014-c9-9-en-d" viewBox="0 0 460 280" width="100%">
<title id="df-mkt-014-c9-9-en-t">World Bank commodity price: Liquefied natural gas, Japan (2000–2026)</title>
<desc id="df-mkt-014-c9-9-en-d">World Bank Pink Sheet monthly nominal USD price series from 2000-01 to 2026-09, 321 observations.</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,213.8 43.2,213.3 44.4,211.3 45.6,209.9 46.8,210.7 47.9,209.1 49.1,208.1 50.3,208.2 51.5,207.8 52.7,206.6 53.9,205.9 55.1,206.6 56.3,207.9 57.4,208.6 58.6,208.0 59.8,209.1 61.0,209.7 62.2,209.5 63.4,209.7 64.6,210.7 65.8,210.7 66.9,210.3 68.1,211.9 69.3,212.8 70.5,213.3 71.7,214.0 72.9,215.1 74.1,215.3 75.3,214.9 76.4,214.5 77.6,210.5 78.8,212.2 80.0,211.3 81.2,210.7 82.4,210.5 83.6,210.5 84.8,209.5 85.9,208.6 87.1,208.7 88.3,208.7 89.5,209.1 90.7,208.8 91.9,209.0 93.1,209.6 94.3,209.4 95.4,210.0 96.6,209.2 97.8,209.0 99.0,209.0 100.2,208.5 101.4,207.9 102.6,207.7 103.8,207.7 104.9,206.6 106.1,206.4 107.3,205.7 108.5,203.5 109.7,202.6 110.9,203.4 112.1,202.4 113.3,203.6 114.4,202.3 115.6,202.2 116.8,201.6 118.0,201.0 119.2,201.5 120.4,198.7 121.6,197.3 122.8,195.8 123.9,195.1 125.1,194.0 126.3,195.0 127.5,194.7 128.7,190.6 129.9,191.9 131.1,191.5 132.3,191.6 133.4,190.1 134.6,192.0 135.8,189.1 137.0,185.7 138.2,189.3 139.4,189.2 140.6,188.1 141.8,190.0 142.9,191.8 144.1,192.0 145.3,190.2 146.5,189.2 147.7,190.0 148.9,188.8 150.1,185.3 151.3,182.2 152.4,178.5 153.6,173.7 154.8,173.4 156.0,167.3 157.2,163.2 158.4,159.1 159.6,155.5 160.8,153.8 161.9,150.2 163.1,148.0 164.3,140.8 165.5,131.6 166.7,126.7 167.9,126.3 169.1,136.5 170.3,145.1 171.4,162.7 172.6,171.0 173.8,181.9 175.0,186.9 176.2,189.5 177.4,186.5 178.6,184.8 179.8,179.5 180.9,174.1 182.1,173.8 183.3,168.8 184.5,166.7 185.7,162.7 186.9,163.5 188.1,159.0 189.3,155.7 190.4,163.0 191.6,156.3 192.8,156.4 194.0,158.6 195.2,157.8 196.4,160.1 197.6,160.8 198.8,155.2 199.9,150.6 201.1,146.8 202.3,142.9 203.5,137.9 204.7,130.6 205.9,116.9 207.1,114.3 208.3,116.5 209.4,114.9 210.6,112.5 211.8,114.9 213.0,113.0 214.2,118.5 215.4,116.0 216.6,111.9 217.8,109.7 218.9,109.1 220.1,101.8 221.3,104.7 222.5,112.1 223.7,124.3 224.9,126.7 226.1,123.4 227.3,119.6 228.4,114.9 229.6,116.5 230.8,117.1 232.0,116.9 233.2,113.8 234.4,117.3 235.6,121.9 236.7,127.1 237.9,124.3 239.1,123.5 240.3,115.7 241.5,113.3 242.7,112.6 243.9,114.3 245.1,112.4 246.3,116.1 247.4,117.7 248.6,125.0 249.8,120.8 251.0,125.4 252.2,119.6 253.4,122.0 254.6,121.8 255.8,117.2 256.9,133.2 258.1,142.5 259.3,159.3 260.5,172.1 261.7,173.3 262.9,170.9 264.1,168.3 265.3,164.4 266.4,166.0 267.6,170.7 268.8,174.2 270.0,179.7 271.2,178.4 272.4,185.0 273.6,192.4 274.8,196.8 275.9,195.7 277.1,192.8 278.3,189.8 279.5,186.6 280.7,185.7 281.9,186.2 283.1,186.2 284.3,182.6 285.4,179.6 286.6,180.9 287.8,176.8 289.0,174.1 290.2,175.8 291.4,176.0 292.6,175.5 293.8,177.8 294.9,180.4 296.1,179.3 297.3,177.7 298.5,172.1 299.7,168.2 300.9,166.0 302.1,166.1 303.3,164.8 304.4,163.3 305.6,163.3 306.8,159.8 308.0,156.4 309.2,153.5 310.4,153.2 311.6,150.8 312.8,150.7 313.9,152.3 315.1,156.5 316.3,164.7 317.5,165.6 318.7,166.5 319.9,165.8 321.1,159.9 322.3,165.7 323.4,167.0 324.6,166.5 325.8,166.4 327.0,167.7 328.2,167.7 329.4,165.2 330.6,166.8 331.8,166.2 332.9,175.1 334.1,184.6 335.3,196.2 336.5,199.9 337.7,197.5 338.9,192.0 340.1,185.6 341.3,174.9 342.4,167.8 343.6,183.7 344.8,180.6 346.0,175.5 347.2,169.9 348.4,164.0 349.6,160.4 350.8,155.3 351.9,147.8 353.1,124.7 354.3,124.2 355.5,129.2 356.7,110.7 357.9,125.9 359.1,116.4 360.3,113.3 361.4,122.5 362.6,95.6 363.8,76.9 365.0,56.7 366.2,71.9 367.4,89.9 368.6,82.0 369.8,85.1 370.9,99.3 372.1,118.5 373.3,131.8 374.5,139.3 375.7,145.3 376.9,142.9 378.1,146.5 379.3,149.1 380.4,145.8 381.6,145.0 382.8,131.2 384.0,132.0 385.2,137.6 386.4,141.3 387.6,151.8 388.8,149.5 389.9,149.8 391.1,146.9 392.3,140.2 393.5,143.0 394.7,146.5 395.9,144.2 397.1,145.7 398.3,141.3 399.4,144.5 400.6,146.4 401.8,145.3 403.0,148.2 404.2,149.4 405.4,151.5 406.6,152.5 407.8,155.1 408.9,158.0 410.1,157.6 411.3,156.3 412.5,154.9 413.7,156.3 414.9,155.5 416.1,121.5 417.3,143.7 418.4,152.5 419.6,136.0 420.8,124.6 422.0,132.8"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">25.3 USD per million British thermal units</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">2.4 USD per million British thermal units</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2000</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2026</text>
</svg>
  <figcaption>Figure 9: World Bank commodity price — Liquefied natural gas, Japan. Unit: USD per million British thermal units; sample: monthly nominal USD prices from 2000-01 to 2026-09, 321 observations; Source: World Bank Commodity Price Data (The Pink Sheet), updated 2026-10-02, see source [19]; reproducible data table: docs/data-verification/wb-commodity-prices-2000-2026.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="df-mkt-014-c10-10-en-t df-mkt-014-c10-10-en-d" viewBox="0 0 460 280" width="100%">
<title id="df-mkt-014-c10-10-en-t">World Bank commodity price: Natural gas index (2000–2026)</title>
<desc id="df-mkt-014-c10-10-en-d">World Bank Pink Sheet monthly nominal USD price series from 2000-01 to 2026-09, 321 observations.</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,209.9 43.2,208.7 44.4,207.9 45.6,206.5 46.8,204.2 47.9,200.8 49.1,201.6 50.3,199.5 51.5,196.5 52.7,196.1 53.9,193.5 55.1,177.8 56.3,181.1 57.4,192.9 58.6,195.0 59.8,195.2 61.0,199.8 62.2,202.2 63.4,206.0 64.6,206.7 65.8,210.3 66.9,209.4 68.1,210.0 69.3,209.9 70.5,211.3 71.7,211.1 72.9,207.9 74.1,206.4 75.3,206.0 76.4,207.2 77.6,208.0 78.8,207.5 80.0,205.1 81.2,202.2 82.4,202.5 83.6,199.2 84.8,195.7 85.9,184.7 87.1,193.0 88.3,195.4 89.5,192.9 90.7,193.2 91.9,196.7 93.1,197.0 94.3,198.7 95.4,198.7 96.6,199.2 97.8,191.7 99.0,192.0 100.2,195.3 101.4,195.2 102.6,193.6 103.8,190.8 104.9,190.9 106.1,192.0 107.3,194.3 108.5,195.3 109.7,188.6 110.9,189.9 112.1,187.6 113.3,188.7 114.4,188.7 115.6,184.9 116.8,183.4 118.0,186.5 119.2,183.1 120.4,180.1 121.6,170.6 122.8,155.6 123.9,151.4 125.1,165.2 126.3,154.2 127.5,172.5 128.7,177.7 129.9,180.4 131.1,179.1 132.3,183.1 133.4,183.1 134.6,182.3 135.8,178.6 137.0,188.2 138.2,182.9 139.4,176.0 140.6,180.1 141.8,180.7 142.9,174.4 144.1,178.7 145.3,177.2 146.5,177.1 147.7,178.4 148.9,183.2 150.1,182.8 151.3,182.8 152.4,178.3 153.6,176.1 154.8,176.0 156.0,169.7 157.2,166.8 158.4,162.4 159.6,156.9 160.8,151.4 161.9,144.2 163.1,148.0 164.3,160.6 165.5,162.5 166.7,164.8 167.9,165.3 169.1,170.2 170.3,175.9 171.4,184.9 172.6,188.0 173.8,194.7 175.0,194.2 176.2,194.6 177.4,198.7 178.6,199.3 179.8,199.6 180.9,193.7 182.1,194.9 183.3,186.7 184.5,183.2 185.7,185.2 186.9,189.8 188.1,193.5 189.3,193.1 190.4,189.6 191.6,189.6 192.8,190.3 194.0,192.6 195.2,194.7 196.4,192.9 197.6,190.3 198.8,187.4 199.9,189.6 201.1,189.9 202.3,186.8 203.5,186.4 204.7,185.1 205.9,184.0 207.1,185.9 208.3,186.6 209.4,187.1 210.6,188.6 211.8,188.7 213.0,191.0 214.2,192.5 215.4,192.5 216.6,194.4 217.8,191.7 218.9,191.9 220.1,190.0 221.3,190.5 222.5,190.9 223.7,188.2 224.9,186.8 226.1,187.7 227.3,187.5 228.4,187.6 229.6,185.2 230.8,181.8 232.0,183.4 233.2,184.9 234.4,186.6 235.6,187.6 236.7,187.6 237.9,187.0 239.1,187.1 240.3,183.8 241.5,181.5 242.7,176.2 243.9,182.0 245.1,183.3 246.3,184.7 247.4,185.5 248.6,189.2 249.8,189.9 251.0,189.7 252.2,189.3 253.4,189.4 254.6,190.8 255.8,193.7 256.9,196.6 258.1,197.1 259.3,201.4 260.5,200.7 261.7,201.1 262.9,200.7 264.1,201.6 265.3,202.1 266.4,204.1 267.6,206.3 268.8,207.9 270.0,207.7 271.2,209.9 272.4,211.3 273.6,210.6 274.8,209.9 275.9,206.2 277.1,205.2 278.3,206.2 279.5,205.0 280.7,203.1 281.9,204.5 283.1,200.1 284.3,200.1 285.4,202.2 286.6,203.8 287.8,202.8 289.0,202.4 290.2,203.6 291.4,203.3 292.6,202.8 293.8,201.6 294.9,201.8 296.1,200.2 297.3,200.5 298.5,196.1 299.7,201.3 300.9,201.1 302.1,200.4 303.3,199.3 304.4,198.6 305.6,198.9 306.8,197.3 308.0,194.5 309.2,194.3 310.4,191.4 311.6,192.5 312.8,197.9 313.9,201.9 315.1,202.5 316.3,204.5 317.5,205.7 318.7,208.1 319.9,208.2 321.1,208.6 322.3,206.2 323.4,205.8 324.6,204.2 325.8,207.0 327.0,209.8 328.2,211.6 329.4,212.4 330.6,213.8 331.8,214.7 332.9,215.3 334.1,215.0 335.3,210.8 336.5,210.7 337.7,207.5 338.9,205.8 340.1,204.0 341.3,200.6 342.4,191.3 343.6,203.4 344.8,201.2 346.0,196.6 347.2,192.4 348.4,185.6 349.6,179.1 350.8,160.8 351.9,144.1 353.1,151.6 354.3,138.8 355.5,153.8 356.7,153.6 357.9,125.8 359.1,136.2 360.3,134.2 361.4,128.7 362.6,97.9 363.8,56.7 365.0,80.4 366.2,126.7 367.4,134.8 368.6,132.9 369.8,171.7 370.9,182.8 372.1,188.7 373.3,190.3 374.5,196.7 375.7,196.3 376.9,196.0 378.1,193.0 379.3,192.2 380.4,185.1 381.6,186.5 382.8,192.2 384.0,192.7 385.2,202.1 386.4,202.5 387.6,201.5 388.8,197.1 389.9,194.0 391.1,196.9 392.3,193.4 393.5,193.4 394.7,191.6 395.9,190.2 397.1,186.2 398.3,179.7 399.4,178.0 400.6,182.3 401.8,188.5 403.0,189.8 404.2,189.0 405.4,189.6 406.6,191.8 407.8,191.6 408.9,191.1 410.1,189.2 411.3,188.7 412.5,169.3 413.7,188.5 414.9,179.1 416.1,183.8 417.3,182.4 418.4,183.5 419.6,178.9 420.8,173.7 422.0,165.3"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">487.6 index points (2010=100)</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">0.4 index points (2010=100)</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2000</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2026</text>
</svg>
  <figcaption>Figure 10: World Bank commodity price — Natural gas index. Unit: index points (2010=100); sample: monthly nominal USD prices from 2000-01 to 2026-09, 321 observations; Source: World Bank Commodity Price Data (The Pink Sheet), updated 2026-10-02, see source [19]; reproducible data table: docs/data-verification/wb-commodity-prices-2000-2026.csv.</figcaption>
</figure>

## Exercises

1. **Unit conversion.** What is the heat equivalent of 1 MWh in MMBtu?
2. **Fuel cost.** Assume a gas plant heat rate of 7,000 Btu/kWh and gas at $3 per MMBtu. Calculate fuel cost per MWh.
3. **Negative prices.** Why can power prices be negative?
4. **Source check (advanced).** In "Natural Gas and Electricity Markets", which claim does registered core source [1] ("Natural gas explained") support? State the claim and give two checks for the source's currency and definition.
5. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Crude Oil and Refined Products (MKT-013). Using the core concepts of "Natural Gas and Electricity Markets", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
6. **Concept check.** In 2–3 sentences, explain the core concept of "Natural Gas and Electricity Markets" and state one assumption or boundary.
7. **Figure check.** Read Figure 1 of "Natural Gas and Electricity Markets": Natural Gas and Electricity Markets: concept comparison. Describe what it shows (object, unit or sample) and one relationship visible in it.
8. **Summary check (1).** In 2–3 sentences, restate the central question and conclusion of "Natural Gas and Electricity Markets", and note one limitation.
9. **Summary check (2).** In 2–3 sentences, restate the central question and conclusion of "Natural Gas and Electricity Markets", and note one limitation.
10. **Summary check (3).** In 2–3 sentences, restate the central question and conclusion of "Natural Gas and Electricity Markets", and note one limitation.
11. **Summary check (4).** In 2–3 sentences, restate the central question and conclusion of "Natural Gas and Electricity Markets", and note one limitation.

<details>
<summary>Suggested answers</summary>

**1.** About 3.412 MMBtu.

**2.** 7,000 Btu/kWh equals 7 MMBtu/MWh; 7 × 3 = $21 per MWh. Hypothetical, excluding operations and carbon costs.

**3.** Supply and demand must balance in real time and storage is limited; minimum output, start-up constraints and grid congestion can create local surplus, so a seller may pay a buyer to consume more or pay another generating unit to reduce output.

**4.** Reference answer: source [1] is U.S. Energy Information Administration, "Natural gas explained" (https://www.eia.gov/energyexplained/natural-gas/, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**5.** Reference answer: Required prerequisite: Crude Oil and Refined Products (MKT-013). In light of the article's core idea: Natural gas is a storable, transportable commodity, while electricity is a secondary energy source that must be balanced in real time; their contracts, costs and risks differ. Also state the boundary or counterexample: Natural gas is a storable, transportable commodity, while electricity is a secondary energy source that must be balanced in real time; their contracts, costs and risks differ. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**6.** Reference answer: Natural gas is a storable, transportable commodity, while electricity is a secondary energy source that must be balanced in real time; their contracts, costs and risks differ.

**7.** Reference answer — Figure 1, "Natural Gas and Electricity Markets: concept comparison". Caption: Figure 1: Storability and real-time balancing in “Natural Gas and Electricity Markets”. The diagram is conceptual; the documents cited in the article govern the details.; sample: the article’s own argument; units as stated in the text.

**8.** Reference answer: Natural gas is a storable, transportable commodity, while electricity is a secondary energy source that must be balanced in real time; their contracts, costs and risks differ.

**9.** Reference answer: Natural gas is a storable, transportable commodity, while electricity is a secondary energy source that must be balanced in real time; their contracts, costs and risks differ.

**10.** Reference answer: Natural gas is a storable, transportable commodity, while electricity is a secondary energy source that must be balanced in real time; their contracts, costs and risks differ.

**11.** Reference answer: Natural gas is a storable, transportable commodity, while electricity is a secondary energy source that must be balanced in real time; their contracts, costs and risks differ.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-MKT-014-01"></div>

<div data-photo="PH-MKT-014-02"></div>

<div data-photo="PH-MKT-014-03"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] EIA | Methane is the largest component of natural gas, which is used as fuel and to make materials and chemicals; it is measured in cubic feet or British thermal units, moves by pipeline or as liquefied natural gas, can be sent to underground storage, and is priced by supply, demand and other factors. |
| [2] U.S. Energy Information Administration | The electric power grid includes substations, transformers and power lines; regional transmission organizations in the United States also act as balancing authorities; a balancing authority ensures electricity demand and supply are precisely balanced, and imbalance can cause local or widespread blackouts. |
| [3] CME Group | The Henry Hub natural gas futures contract is 10,000 MMBtu, quoted in U.S. dollars per MMBtu, with a direct-trade minimum tick of $0.001 per MMBtu ($10 per contract), physical delivery at Henry Hub, Louisiana, and monthly contracts covering the current year and the next 12 years. |
| [4] U.S. Energy Information Administration | Electricity is a secondary energy source produced by converting primary sources such as coal, natural gas, nuclear energy, solar energy and wind energy; it is also called an energy carrier and can be converted into mechanical energy or heat. |
| [5] Federal Energy Regulatory Commission | U.S. ISOs and RTOs have energy and ancillary-services markets; CAISO markets include day-ahead and real-time energy, ancillary services and congestion revenue rights; PJM markets include day-ahead and real-time energy, capacity and ancillary services; ERCOT operates an energy-only market with real-time, day-ahead and ancillary-service markets. |
| [6] U.S. Energy Information Administration | LNG is natural gas cooled to about -260°F, with a liquid volume about 600 times smaller than its gaseous volume, for shipping and storage; export terminals liquefy, LNG carriers transport, and import terminals offload, store, regasify and send gas by pipeline; liquefaction consumes about 7%–15% of feed gas. |
| [7] U.S. Energy Information Administration | In 2025 U.S. natural gas delivered to end users averaged about 1,037 Btu per cubic foot; at that heat content, 1,000 cubic feet equals about 1.037 MMBtu or 10.37 therms; heat content varies by location, customer type and time. |
| [8] U.S. Energy Information Administration | Btu is used to compare heat content across fuels; methane has a heat content of about 1,010 Btu per cubic foot, while ethane and propane are higher; pipeline quality standards keep U.S. pipeline gas heat content relatively stable; coal heat content varies by rank and consumption mix, with anthracite and bituminous above lignite and subbituminous. |
| [9] U.S. Energy Information Administration | Coal is ranked as lignite, subbituminous, bituminous and anthracite; fuel-value ranges are 10 to 14.5 MMBtu per ton for lignite, 20 to 29 for bituminous and 22 to 28 for anthracite; transport modes include rail, truck, water and other. |
| [10] U.S. Energy Information Administration | Coal prices vary by rank, grade, mining method and transport; subbituminous coal has about 8,300 to 13,000 Btu per pound and bituminous about 10,500 to 15,500; in 2022 the average delivered coal price to U.S. power plants was USD 45.78 per short ton, with transport at USD 18.69, about 41%; low-sulfur coal can earn a premium under emission limits. |
| [11] Federal Energy Regulatory Commission | RTOs/ISOs typically run day-ahead energy, real-time energy, capacity and ancillary-service markets; the day-ahead market schedules against next-day forecast load, the real-time market adjusts every 5 to 15 minutes, and the capacity market pays for future availability; FERC uses Plant A at 600 MW and USD 50/MWh and Plant B at 300 MW and USD 100/MWh to show dispatch from lowest to highest bid with the last unit setting the clearing price. |
| [12] Federal Energy Regulatory Commission | Ancillary services include frequency regulation, operating reserves (spinning, non-spinning and supplemental), voltage support, black start and reactive power; they are priced in specialized markets by system scarcity and operational need, not by the energy price alone. |
| [13] U.S. Energy Information Administration | JKM is the East Asian LNG benchmark, TTF is the European gas benchmark and Henry Hub is the U.S. benchmark; they represent different regional markets, and their spreads reflect liquefaction, shipping, regasification capacity and inventories rather than three quotes for the same molecule. |
| [14] U.S. Department of Energy | The nuclear fuel cycle has a front end and a back end; the front end includes mining, milling, conversion, enrichment and fabrication, while the back end includes spent-fuel storage, recycling and disposal; most reactors need U-235 enriched to 3% to 5%; a pressurized-water reactor typically holds 150 to 200 fuel assemblies and a boiling-water reactor 370 to 800; spent fuel is stored in pools and later in dry casks. |
| [15] U.S. Nuclear Regulatory Commission | NRC lists uranium recovery, conversion, enrichment, depleted-uranium deconversion, fuel fabrication, reactor use, interim spent-fuel storage, reprocessing and final disposition; the United States currently has no commercial reprocessing facility and no federal high-level waste repository, so spent fuel is in interim storage. |
| [16] U.S. Energy Information Administration | EIA's uranium marketing report tracks U₃O₈ deliveries and weighted average price, enrichment SWU purchases and average price, and uranium loaded into reactors separately; U.S. civilian reactor operators bought 13 million SWU in 2025 at an average USD 108.70 per SWU; nuclear fuel cost is quoted at several stages, not as a single uranium price. |
| [17] CFTC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [18] EIA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [19] World Bank | Used for the monthly nominal USD international commodity price series from 1960 to 2026; teaching inferences are separated from source facts. |
| [20] World Bank | The World Bank World Development Indicators series “Access to electricity (% of population)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [21] World Bank | The World Bank Open Data indicator “Transport services (% of service imports, BoP)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [22] World Bank | The World Bank Open Data indicator “Transport services (% of service exports, BoP)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [23] World Bank | The World Bank Open Data indicator “Transport services (% of commercial service imports)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [24] World Bank | The World Bank Open Data indicator “Transport services (% of commercial service exports)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. U.S. Energy Information Administration. *Natural gas explained*. U.S. Energy Information Administration. <https://www.eia.gov/energyexplained/natural-gas/> (accessed 2026-10-30)
2. U.S. Energy Information Administration. *Electricity explained: Delivery to consumers*. U.S. Energy Information Administration. <https://www.eia.gov/energyexplained/electricity/delivery-to-consumers.php> (accessed 2026-10-30)
3. CME Group. *Henry Hub Natural Gas Futures *. CME Group. <https://www.cmegroup.cn/henryhub/> (accessed 2026-10-30)
4. U.S. Energy Information Administration. *Electricity explained*. U.S. Energy Information Administration. <https://www.eia.gov/energyexplained/electricity/> (accessed 2026-11-21)
5. Federal Energy Regulatory Commission. *Electric Power Markets*. Federal Energy Regulatory Commission. <https://ferc.gov/electric-power-markets> (accessed 2026-11-21)
6. U.S. Energy Information Administration. *Liquefied natural gas*. U.S. Energy Information Administration. <https://www.eia.gov/energyexplained/natural-gas/liquefied-natural-gas.php> (accessed 2026-11-21)
7. U.S. Energy Information Administration. *How do I convert natural gas prices in dollars per cubic feet to dollars per British thermal unit or therm?*. U.S. Energy Information Administration. <https://www.eia.gov/tools/faqs/faq.php?id=45> (accessed 2026-11-24)
8. U.S. Energy Information Administration. *EIA uses the heat content of fossil fuels to compare and aggregate energy sources*. U.S. Energy Information Administration. <https://www.eia.gov/todayinenergy/detail.php?id=40833> (accessed 2026-11-24)
9. U.S. Energy Information Administration. *Coal Data Browser: Filter Value Definitions*. U.S. Energy Information Administration. <https://www.eia.gov/coal/data/browser/data/termsAndDefs.php?rseAvailable=false&showFilterValues=true&showDetail=false&showTransportationMode=false&showPrimeMovers=false&showPlantFuelTypes=false&showMineType=false&showMineStatus=false&topic=33> (accessed 2026-11-24)
10. U.S. Energy Information Administration. *Coal prices and outlook*. U.S. Energy Information Administration. <https://www.eia.gov/energyexplained/coal/prices-and-outlook.php> (accessed 2026-11-24)
11. Federal Energy Regulatory Commission. *An Introductory Guide to Electricity Markets Regulated by the Federal Energy Regulatory Commission*. Federal Energy Regulatory Commission. <https://www.ferc.gov/introductory-guide-electricity-markets-regulated-federal-energy-regulatory-commission> (accessed 2026-11-24)
12. Federal Energy Regulatory Commission. *Ancillary Services*. Federal Energy Regulatory Commission. <https://www.ferc.gov/ancillary-services> (accessed 2026-11-24)
13. U.S. Energy Information Administration. *Global natural gas market may experience a tighter supply-demand balance this winter*. U.S. Energy Information Administration. <https://www.eia.gov/todayinenergy/detail.php?id=63804> (accessed 2026-11-24)
14. U.S. Department of Energy. *Nuclear Fuel Cycle*. U.S. Department of Energy. <https://www.energy.gov/ne/nuclear-fuel-cycle> (accessed 2026-11-24)
15. U.S. Nuclear Regulatory Commission. *Stages of the Nuclear Fuel Cycle*. U.S. Nuclear Regulatory Commission. <https://www.nrc.gov/facilities-safety/fuel-cycle-facilities/stages-of-the-nuclear-fuel-cycle> (accessed 2026-11-24)
16. U.S. Energy Information Administration. *Uranium Marketing Annual Report*. U.S. Energy Information Administration. <https://www.eia.gov/uranium/marketing/> (accessed 2026-11-24)
17. U.S. Commodity Futures Trading Commission. *Commitments of Traders reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm> (accessed 2026-11-25)
18. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/> (accessed 2026-11-25)
19. World Bank. *World Bank Commodity Price Data (The Pink Sheet), monthly prices in nominal US dollars*. World Bank. <https://www.worldbank.org/en/research/commodity-markets> (accessed 2026-12-19)
20. World Bank. *Access to electricity (% of population) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/EG.ELC.ACCS.ZS> (accessed 2026-12-19)
21. World Bank. *Transport services (% of service imports, BoP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/BM.GSR.TRAN.ZS> (accessed 2026-12-19)
22. World Bank. *Transport services (% of service exports, BoP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/BX.GSR.TRAN.ZS> (accessed 2026-12-19)
23. World Bank. *Transport services (% of commercial service imports) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/TM.VAL.TRAN.ZS.WT> (accessed 2026-12-19)
24. World Bank. *Transport services (% of commercial service exports) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/TX.VAL.TRAN.ZS.WT> (accessed 2026-12-19)
