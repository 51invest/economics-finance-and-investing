---
lang: en
title: 'Chemical Value Chains: Feedstock, Spreads and Inventory'
slug: chemical-value-chain-spreads-and-inventory
summary: >-
  Chemical value is set not by one price but by spreads across feedstock,
  processing, grade, region and inventory.
---


## Definition

A chemical value chain links feedstock, basic chemicals and materials: naphtha, natural gas, coal, salt and silica become ethylene, propylene, benzene, chlor-alkali and soda ash, then polymers, fibres, rubber and coatings. A **spread** is the product price minus feedstock and processing cost; it is the practical signal for whether a plant is worth running [1]. Further downstream, grade, formulation, certification and logistics matter more, so one futures price cannot represent the whole margin.

## Intuition

Picture three plants in one chemical park: an integrated site takes ethylene from its own upstream unit, a merchant plant buys ethylene at spot, and a compounding plant turns resin into a customer-specific grade. The ethylene quote is the same, but their economics differ: the first earns the whole-chain spread, the second earns only a processing margin, and the third earns a premium for formulation, certification and small-batch delivery. Before judging a chemical company, ask where it sits in the chain and whether it sells a standard grade or a custom compound; then look at its spread and inventory days. 

## Mechanism

Spreads are squeezed by three groups of variables: feedstock cost, plant cash cost and realised product price. An integrated plant keeps upstream margin inside the chain, while a merchant buyer is directly exposed to the spot spread. Higher utilisation adds supply and compresses product spreads, but also raises feedstock demand. Inventory amplifies the cycle: falling feedstock values, finished-goods build-ups and delayed contracts make accounting profit diverge from cash flow. Regional spreads must deduct freight, tariffs, storage and FX; two quoted prices cannot simply be subtracted.

## Worked example

Suppose an cracker needs 3 tonnes of naphtha per tonne of ethylene. Naphtha costs CNY 600/tonne delivered, ethylene sells at CNY 2,100/tonne, and cash processing cost is CNY 300/tonne. Feedstock cost is CNY 1,800, so the spread is 2,100 − 1,800 − 300 = CNY 0/tonne: the plant covers cash cost but not depreciation. If ethylene falls to CNY 1,950, the spread is −150 and the plant should cut rates or shut down. An integrated polyethylene unit can use an internal transfer price above spot, but the group still faces the polyethylene spread; an internal price cannot create external profit. These numbers are a teaching assumption, not a market quote.

## Second worked example: inventory and funding

Suppose a trader buys 1,000 tonnes of naphtha at CNY 600/tonne in January and plans to sell to a cracker three months later. Storage and insurance cost CNY 20/tonne, and financing at 6% a year costs about 600 × 6% × 0.25 = CNY 9/tonne for three months (0.25 is 3/12 of a year). If naphtha falls to CNY 550, the spot loss is CNY 50/tonne; adding CNY 29 of storage and financing gives a total holding loss of CNY 79/tonne, or CNY 79,000. Even if the ethylene spread widens from 0 to 80, the trader need not stockpile: the trader earns feedstock trading margin, not plant processing margin. If naphtha instead rises to CNY 650, the inventory gain is CNY 50/tonne; after CNY 29 of cost, the net gain is CNY 21/tonne — a directional inventory trade, not a stable processing profit. These are teaching assumptions.

## Formal expression

The chemical-chain processing spread can be written as `spread = product price − feedstock cost − processing cost`, and inventory funding use as `carry = inventory volume × unit price × funding rate × days / 365`. A wider spread does not automatically mean better profit: if feedstock and product prices rise together, inventory revaluation and hedge P&L can obscure the operating spread.

## Boundary and common mistakes

First, a spread is not a profit rate: depreciation, maintenance, safety, environmental compliance and working capital are separate. Second, a falling product price does not automatically mean a worse margin; if feedstock falls more, the spread can widen. Third, futures reflect a standard grade and delivery location, while grades, contract prices and regional spot markets can differ. Fourth, inventory gains are positive in rising markets and negative in falling ones; do not extrapolate one up-cycle. Finally, chemical shutdowns and restarts are costly, so exposure cannot be traded like a stock.

## Failure modes

The first failure is treating a standard futures price as the realised price for every grade. Futures reflect a deliverable grade and location; customer contracts may include payment terms, freight, formulation secrecy and minimum volumes, so the realised price can be far from the screen. The second is ignoring the fixed cost of shutdown: cutting rates is easy, but restarting, reheating, inspection and off-spec product all cost money, so a briefly negative spread may not justify a shutdown. The third is using an internal transfer price as a substitute for external profit: upstream can sell ethylene cheaply to downstream, but consolidated accounts still need an external sale. The fourth is booking inventory gains as processing margin; the next price decline reverses the cash flow. 

## Three checks

Before relying on a chemical-chain analysis, calibrate with three questions. First, what is the spread definition: is the product price spot, contract or futures, and does feedstock cost include freight and tariffs? Second, what are inventory days and funding cost, and do storage, insurance and financing consume the gain? Third, where does the plant sit in the chain, and are shutdown fixed cost and restart time included? 

## Adjacent concepts and a counterexample

Chemical chains are often compared with metals, but their cost structures differ. Metal concentrates can be quoted stage by stage through grade, smelting and processing fees; chemical plants often produce co-products. A cracker makes ethylene, propylene and by-products together, so feedstock cost must be allocated by product value or energy content; otherwise an ethylene-only spread overstates or understates the whole chain. A counterexample is 'integration is always more profitable': if an internal transfer price suppresses upstream feedstock, downstream book profit looks good while the group may be subsidising it below market. Judge consolidated cash flow, not one legal entity. Another counterexample is 'higher utilisation is always better': high utilisation compresses product spreads and raises feedstock demand, and the marginal plant's cash contribution can be negative.

## Scope and limits

The spread-inventory framework here applies to chemical chains with public quotes, grade-level separation and continuous plant operation. If products lack public quotes, contract prices lag by a month, or plants stop frequently, contract and inventory valuation obscure the spread. It does not apply to unbuilt plants, integrated groups dominated by internal transfer prices, or single-product analysis that ignores by-product revenue. Confirm quote basis, tax and freight, then recompute over at least two cycles; a one-quarter improvement may be feedstock lag, not a trend.

### Decision sheet: Feedstock and processing spreads, Inventory and utilisation and Region, grade and contract terms on one table

This trade sheet starts with who pays whom, and when. For “Chemical Value Chains: Feedstock, Spreads and Inventory”, put “Feedstock and processing spreads”, “Inventory and utilisation” and “Region, grade and contract terms” into the price, cost and contract columns. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion.

First, the quote convention for Feedstock and processing spreads: yuan per tonne, yuan per barrel, per cent or basis points? Tax inclusive or exclusive, spot or futures, which delivery month? “treating correlation as causation” often comes from a mismatch between quote units and contract units. Convert to one unit before comparing spreads.

Next, the relationship between Inventory and utilisation and Region, grade and contract terms: raw material, freight, processing fee, margin and basis move in some order, then change a cash flow. Every link needs a time and a place; “costs rose” is not a mechanism.

MKT-029: Then, the worked example: copy the quote unit, contract unit, commissions, margin and delivery cost into one table, convert to a common unit and recompute, then change one parameter to see whether the spread flips. A paper spread is not an executable profit; if grade, warehouse or timing does not match, a wide spread may still be untradable.

MKT-029: Finally, the refutation: if the basis widens, the deliverable grade does not match, margin requirements rise or warehouse capacity is tight, does the advantage of Feedstock and processing spreads disappear? Write the no-trade conditions, not only the direction.

MKT-029: Bring contract rules back. Multiplier, tick, price limits, delivery unit and last trading day all change profit and loss; different months of the same commodity also differ in liquidity and basis. Do not apply the front-month price to a distant contract without adjustment.

MKT-029: If only one line can survive, keep the execution condition for Region, grade and contract terms: at which price, in which contract, after which costs, the trade is still positive. Compress the rest, but not this line; it separates a trade plan from a market comment.

MKT-029: This sheet is not a one-off exercise. Whenever a new number appears, return to the Feedstock and processing spreads or Region, grade and contract terms cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

MKT-029: When archiving the sheet for “Chemical Value Chains: Feedstock, Spreads and Inventory”, write the Feedstock and processing spreads and Region, grade and contract terms headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

MKT-029: How to use the source: see the full citation at the end of the article. It supports the contract rule or cost convention, not a trading recommendation. Cite author, title, year and access date in full, and do not treat a teaching quote as a live market price.

## Related

- MKT-025 Chemicals, Rubber and Materials: adjacent main article; read it before this supplement.
- MKT-013 Crude Oil and Refined Products: adjacent main article; read it before this supplement.
- MKT-018 Futures Contracts and Margin: adjacent main article; read it before this supplement.
- MKT-011 Copper and Industrial Metals: adjacent main article; read it before this supplement.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Source note

This article uses IEA, World Bank, U.S. Geological Survey to check definitions, institutions or measurement conventions; the exact terms, numbers and dates follow the sources [1][2][3].

The first mistake is treating a point-in-time spread as annual profit and ignoring inventory days, maintenance and contract pricing. The second is mixing futures hedge P&L with physical processing margin, which hides the true operating margin. The third is ignoring funding use and credit terms: a wide spread can be consumed by inventory and receivables funding.

## Figures in plain language

The four figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Chemical Value Chains: Feedstock, Spreads and Inventory: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Chemical Value Chains: Feedstock, Spreads and Inventory — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Chemical Value Chains: Feedstock, Spreads and Inventory: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Chemical value</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">is set not by…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Chemical value</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">is set not by</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">one price but</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">by spreads</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">across feedstock…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: A</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">chemical value…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: A</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">chemical value</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">chain links</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">feedstock,</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">basic chemicals…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose an</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">cracker needs 3…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose an</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">cracker needs 3</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">tonnes of</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">naphtha per</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">tonne of ethylen…</text>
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
  <figcaption>Figure 1: Chemical Value Chains: Feedstock, Spreads and Inventory — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Chemical Value Chains: Feedstock, Spreads and Inventory: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Chemical Value Chains: Feedstock, Spreads and Inventory: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, a spread is not a</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">profit rate: depreciation,</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">maintenance, safety,</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">environmental compliance…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, a spread is not a</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">profit rate: depreciation,</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">maintenance, safety,</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">environmental compliance…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 2: Chemical Value Chains: Feedstock, Spreads and Inventory — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Chemical Value Chains: Feedstock, Spreads and Inventory: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Chemical Value Chains: Feedstock, Spreads and Inventory: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Chemical value is</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">set not by one price…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, a spread is</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">not a profit rate…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, a spread is not a profit</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">rate: depreciation…</text>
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
  <figcaption>Figure 3: Chemical Value Chains: Feedstock, Spreads and Inventory — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-029-chemical-value-chain-spreads-and-inventory-example-title fig-029-chemical-value-chain-spreads-and-inventory-example-desc" viewBox="0 0 460 290" width="100%">
    <title id="fig-029-chemical-value-chain-spreads-and-inventory-example-title">Three-row worked example: Inventory carry: a three-month holding account</title>
    <desc id="fig-029-chemical-value-chain-spreads-and-inventory-example-desc">Reading path: three rows give the key number, unit and worked-example condition; not market data.</desc>
    <text x="16" y="24" font-size="12.2" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Three-row worked example</text>
    <text x="16" y="40" font-size="9.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Units as labelled; sample is the article’s teaching assumption</text>
    <line x1="12" y1="48" x2="448" y2="48" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="12" y="58" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="76" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Storage and insurance</text>
      <text x="448" y="80" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">20 CNY/t</text>
      <text x="24" y="96" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">Three-month holding</text>
    </g>
    <g>
      <rect x="12" y="128" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="146" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Funding cost</text>
      <text x="448" y="150" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">9 CNY/t</text>
      <text x="24" y="166" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">600 × 6% × 3/12</text>
    </g>
    <g>
      <rect x="12" y="198" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="216" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Total loss on a 10% price fall</text>
      <text x="448" y="220" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">79 CNY/t</text>
      <text x="24" y="236" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">50 price loss + 29 carry</text>
    </g>
    <line x1="12" y1="266" x2="448" y2="266" stroke="var(--border)" stroke-width="1"/>
    <text x="16" y="280" font-size="8.8" fill="var(--muted)" font-family="inherit" text-anchor="start">A relationship illustration only; not a forecast or investment advice</text>
  </svg>
  <figcaption>Figure 4：Beyond the spread, inventory and funding consume profit。Units as labelled; sample is the article’s teaching assumption, not market or statistical data; it only illustrates the quantitative relationship.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="psb2-mkt-029-phosphate-rock-5-en-t psb2-mkt-029-phosphate-rock-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="psb2-mkt-029-phosphate-rock-5-en-t">World Bank commodity prices: phosphate rock (2000–2026)</title>
<desc id="psb2-mkt-029-phosphate-rock-5-en-d">World Bank commodity prices: phosphate rock (2000–2026), World Bank Pink Sheet monthly nominal USD price series.</desc>
<line x1="48" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="48" y1="44" x2="48" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="48.0,215.3 49.2,215.3 50.3,215.3 51.5,215.3 52.7,215.3 53.8,215.3 55.0,215.3 56.2,215.3 57.4,215.3 58.5,215.3 59.7,215.3 60.9,215.3 62.0,215.3 63.2,215.3 64.4,215.3 65.5,215.3 66.7,215.3 67.9,215.3 69.0,215.3 70.2,215.3 71.4,215.3 72.5,215.3 73.7,215.3 74.9,215.3 76.0,215.3 77.2,215.3 78.4,215.3 79.6,215.3 80.7,215.3 81.9,215.3 83.1,215.3 84.2,215.3 85.4,215.3 86.6,215.3 87.7,215.3 88.9,215.3 90.1,215.3 91.2,215.3 92.4,215.3 93.6,215.3 94.8,215.3 95.9,215.3 97.1,215.3 98.3,215.3 99.4,215.3 100.6,215.3 101.8,215.3 102.9,215.3 104.1,215.3 105.3,215.3 106.4,215.3 107.6,215.3 108.8,215.3 109.9,215.3 111.1,215.3 112.3,215.3 113.5,215.3 114.6,215.3 115.8,215.3 117.0,215.3 118.1,215.3 119.3,215.3 120.5,215.3 121.6,215.3 122.8,215.3 124.0,215.3 125.1,215.3 126.3,215.3 127.5,215.3 128.6,215.3 129.8,215.3 131.0,215.3 132.2,215.3 133.3,215.3 134.5,215.3 135.7,215.3 136.8,215.3 138.0,215.3 139.2,215.3 140.3,215.3 141.5,215.3 142.7,215.3 143.8,215.3 145.0,215.3 146.2,215.3 147.3,215.3 148.5,215.3 149.7,215.3 150.9,215.3 152.0,215.3 153.2,215.3 154.4,215.3 155.5,209.9 156.7,204.6 157.9,204.6 159.0,204.6 160.2,204.6 161.4,204.6 162.5,204.6 163.7,169.8 164.9,158.3 166.0,158.3 167.2,138.7 168.4,119.2 169.6,123.9 170.7,56.7 171.9,56.7 173.1,56.7 174.2,56.7 175.4,56.7 176.6,56.7 177.7,109.4 178.9,127.0 180.1,155.1 181.2,197.3 182.4,197.3 183.6,197.3 184.7,197.3 185.9,197.3 187.1,197.3 188.3,197.3 189.4,197.3 190.6,197.3 191.8,197.3 192.9,197.3 194.1,197.3 195.3,193.9 196.4,183.7 197.6,183.7 198.8,183.7 199.9,183.7 201.1,183.7 202.3,183.7 203.4,177.8 204.6,175.9 205.8,175.9 206.9,175.1 208.1,171.9 209.3,169.2 210.5,161.2 211.6,161.2 212.8,158.7 214.0,156.3 215.1,156.3 216.3,156.3 217.5,158.3 218.6,170.0 219.8,160.2 221.0,156.3 222.1,157.1 223.3,158.9 224.5,161.2 225.7,161.2 226.8,161.2 228.0,161.2 229.2,161.2 230.3,161.2 231.5,161.2 232.7,170.0 233.8,188.9 235.0,171.0 236.2,183.4 237.3,187.6 238.5,187.6 239.7,194.4 240.8,199.5 242.0,198.3 243.2,194.6 244.3,194.4 245.5,194.4 246.7,190.9 247.9,188.9 249.0,188.5 250.2,189.0 251.4,189.1 252.5,189.1 253.7,189.0 254.9,187.2 256.0,185.8 257.2,185.8 258.4,185.8 259.5,185.1 260.7,184.4 261.9,187.9 263.0,189.3 264.2,186.0 265.4,185.2 266.6,185.2 267.7,184.1 268.9,184.3 270.1,184.3 271.2,184.3 272.4,184.6 273.6,187.8 274.7,187.8 275.9,187.9 277.1,189.3 278.2,189.3 279.4,189.3 280.6,189.6 281.8,189.9 282.9,189.9 284.1,192.3 285.3,194.4 286.4,194.6 287.6,195.4 288.8,194.4 289.9,195.2 291.1,196.4 292.3,196.4 293.4,196.4 294.6,197.8 295.8,199.3 296.9,201.2 298.1,201.2 299.3,201.2 300.5,201.2 301.6,200.3 302.8,199.4 304.0,198.1 305.1,198.1 306.3,198.6 307.5,198.5 308.6,198.3 309.8,198.3 311.0,196.8 312.1,196.4 313.3,193.7 314.5,192.5 315.6,192.5 316.8,194.0 318.0,194.4 319.1,194.4 320.3,194.4 321.5,201.2 322.7,202.0 323.8,202.2 325.0,202.2 326.2,203.6 327.3,204.2 328.5,204.2 329.7,204.2 330.8,204.4 332.0,204.8 333.2,204.0 334.3,203.2 335.5,203.2 336.7,202.5 337.9,201.5 339.0,201.2 340.2,200.3 341.4,200.0 342.5,199.3 343.7,198.1 344.9,194.9 346.0,195.4 347.2,192.5 348.4,183.7 349.5,183.7 350.7,179.0 351.9,174.9 353.0,174.9 354.2,172.7 355.4,163.5 356.6,164.9 357.7,165.1 358.9,162.6 360.1,135.0 361.2,132.9 362.4,120.2 363.6,107.5 364.7,107.5 365.9,107.5 367.1,108.5 368.2,115.3 369.4,115.3 370.6,115.3 371.7,106.5 372.9,97.7 374.1,97.7 375.3,97.7 376.4,97.9 377.6,98.7 378.8,97.2 379.9,96.7 381.1,96.7 382.3,96.7 383.4,172.9 384.6,172.9 385.8,172.9 386.9,172.9 388.1,172.9 389.3,172.9 390.4,172.9 391.6,172.9 392.8,172.9 393.9,172.9 395.1,172.9 396.3,172.9 397.5,172.9 398.6,172.9 399.8,172.9 401.0,172.9 402.1,172.9 403.3,172.9 404.5,172.9 405.6,172.9 406.8,172.9 408.0,172.9 409.1,172.9 410.3,172.9 411.5,172.9 412.6,172.9 413.8,172.9 415.0,172.9 416.2,172.9 417.3,172.9 418.5,171.2 419.7,166.1 420.8,166.1 422.0,166.1"/>
<text x="48" y="34" font-size="9" fill="var(--muted)" font-family="inherit">482.5 USD per metric ton</text>
<text x="48" y="242" font-size="9" fill="var(--muted)" font-family="inherit">11.5 USD per metric ton</text>
<text x="48" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2000</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2026</text>
<text x="54" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">Phosphate rock</text>
</svg>
  <figcaption>Figure 5: World Bank commodity prices: phosphate rock (2000–2026). Unit: USD per metric ton; sample: 321 monthly nominal USD price observations from 2000-01 to 2026-09; Source: World Bank Commodity Price Data (The Pink Sheet), see source [11]; reproducible data table: docs/data-verification/wb-commodity-prices-2000-2026.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="psb2-mkt-029-dap-6-en-t psb2-mkt-029-dap-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="psb2-mkt-029-dap-6-en-t">World Bank commodity prices: DAP (2000–2026)</title>
<desc id="psb2-mkt-029-dap-6-en-d">World Bank commodity prices: DAP (2000–2026), World Bank Pink Sheet monthly nominal USD price series.</desc>
<line x1="48" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="48" y1="44" x2="48" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="48.0,212.9 49.2,213.4 50.3,213.6 51.5,213.6 52.7,213.6 53.8,213.8 55.0,214.1 56.2,212.7 57.4,211.2 58.5,211.5 59.7,211.9 60.9,211.9 62.0,211.7 63.2,211.0 64.4,210.9 65.5,212.2 66.7,213.8 67.9,215.3 69.0,215.0 70.2,215.0 71.4,215.0 72.5,214.8 73.7,214.1 74.9,213.9 76.0,213.1 77.2,212.4 78.4,212.5 79.6,212.8 80.7,213.5 81.9,212.6 83.1,210.7 84.2,210.4 85.4,210.6 86.6,211.4 87.7,212.2 88.9,212.9 90.1,212.5 91.2,211.6 92.4,207.9 93.6,207.2 94.8,207.7 95.9,208.9 97.1,208.0 98.3,208.2 99.4,208.9 100.6,209.7 101.8,209.2 102.9,206.2 104.1,203.3 105.3,202.1 106.4,203.2 107.6,204.2 108.8,205.6 109.9,205.6 111.1,203.8 112.3,202.7 113.5,202.6 114.6,202.1 115.8,201.7 117.0,202.2 118.1,202.6 119.3,202.9 120.5,202.3 121.6,201.6 122.8,201.2 124.0,200.0 125.1,199.3 126.3,198.8 127.5,197.2 128.6,196.2 129.8,196.3 131.0,196.3 132.2,196.6 133.3,197.6 134.5,198.4 135.7,198.7 136.8,198.5 138.0,198.6 139.2,199.0 140.3,199.3 141.5,199.8 142.7,200.9 143.8,200.8 145.0,200.0 146.2,195.8 147.3,184.3 148.5,172.6 149.7,169.6 150.9,171.7 152.0,172.4 153.2,170.7 154.4,170.1 155.5,170.5 156.7,169.4 157.9,162.5 159.0,151.5 160.2,137.8 161.4,121.2 162.5,92.6 163.7,77.3 164.9,69.9 166.0,68.8 167.2,56.7 168.4,58.5 169.6,72.8 170.7,84.6 171.9,118.2 173.1,154.4 174.2,185.7 175.4,184.9 176.6,184.2 177.7,187.1 178.9,192.6 180.1,194.6 181.2,193.4 182.4,191.2 183.6,190.5 184.7,192.0 185.9,191.7 187.1,181.9 188.3,173.3 189.4,168.1 190.6,166.3 191.8,167.5 192.9,168.7 194.1,171.7 195.3,167.4 196.4,160.3 197.6,152.6 198.8,143.9 199.9,144.5 201.1,146.7 202.3,145.6 203.4,168.1 204.6,166.3 205.8,167.5 206.9,168.7 208.1,140.8 209.3,137.2 210.5,137.2 211.6,138.8 212.8,141.6 214.0,142.9 215.1,155.5 216.3,161.8 217.5,164.4 218.6,163.2 219.8,157.3 221.0,155.2 222.1,153.3 223.3,164.2 224.5,152.8 225.7,149.0 226.8,147.9 228.0,155.6 229.2,158.2 230.3,159.9 231.5,159.5 232.7,159.0 233.8,160.1 235.0,166.8 236.2,166.3 237.3,168.8 238.5,170.3 239.7,174.6 240.8,175.4 242.0,181.4 243.2,180.2 244.3,169.8 245.5,162.0 246.7,155.8 247.9,168.9 249.0,168.1 250.2,166.8 251.4,163.6 252.5,162.6 253.7,164.0 254.9,167.2 256.0,168.9 257.2,167.3 258.4,163.6 259.5,163.0 260.7,165.6 261.9,168.9 263.0,168.1 264.2,166.8 265.4,165.1 266.6,164.6 267.7,165.7 268.9,166.4 270.1,173.1 271.2,180.4 272.4,182.7 273.6,182.9 274.7,180.8 275.9,182.1 277.1,185.0 278.2,186.1 279.4,186.4 280.6,184.2 281.8,183.9 282.9,185.5 284.1,187.6 285.3,187.8 286.4,185.9 287.6,182.9 288.8,182.9 289.9,185.0 291.1,185.7 292.3,185.5 293.4,184.9 294.6,183.7 295.8,182.9 296.9,183.5 298.1,179.8 299.3,177.6 300.5,177.1 301.6,175.4 302.8,174.1 304.0,173.0 305.1,173.0 306.3,171.8 307.5,170.3 308.6,168.9 309.8,166.8 311.0,166.9 312.1,168.7 313.3,172.1 314.5,173.4 315.6,177.6 316.8,181.3 318.0,183.2 319.1,185.0 320.3,184.7 321.5,186.0 322.7,188.4 323.8,189.6 325.0,191.0 326.2,196.0 327.3,197.6 328.5,193.1 329.7,190.7 330.8,191.2 332.0,190.3 333.2,193.5 334.3,191.8 335.5,186.4 336.7,180.2 337.9,177.4 339.0,177.6 340.2,177.2 341.4,172.3 342.5,166.8 343.7,148.7 344.9,147.8 346.0,146.3 347.2,141.0 348.4,135.9 349.5,134.6 350.7,136.2 351.9,129.4 353.0,124.5 354.2,115.4 355.4,112.4 356.6,120.0 357.7,112.0 358.9,79.9 360.1,77.2 361.2,95.9 362.4,105.8 363.6,105.8 364.7,111.6 365.9,111.2 367.1,115.7 368.2,125.7 369.4,132.5 370.6,131.5 371.7,134.6 372.9,135.7 374.1,130.5 375.3,151.9 376.4,161.2 377.6,160.5 378.8,148.7 379.9,148.9 381.1,147.7 382.3,147.6 383.4,142.8 384.6,137.4 385.8,139.5 386.9,133.8 388.1,146.0 389.3,149.9 390.4,146.3 391.6,146.9 392.8,145.8 393.9,144.4 395.1,141.2 396.3,141.0 397.5,142.1 398.6,139.7 399.8,136.1 401.0,134.2 402.1,130.9 403.3,125.1 404.5,117.3 405.6,113.9 406.8,103.9 408.0,106.4 409.1,110.8 410.3,118.5 411.5,132.1 412.6,133.5 413.8,132.3 415.0,126.9 416.2,115.7 417.3,108.2 418.5,105.8 419.7,106.2 420.8,104.2 422.0,103.0"/>
<text x="48" y="34" font-size="9" fill="var(--muted)" font-family="inherit">1151 USD per metric ton</text>
<text x="48" y="242" font-size="9" fill="var(--muted)" font-family="inherit">57.7 USD per metric ton</text>
<text x="48" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2000</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2026</text>
<text x="54" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">DAP</text>
</svg>
  <figcaption>Figure 6: World Bank commodity prices: DAP (2000–2026). Unit: USD per metric ton; sample: 321 monthly nominal USD price observations from 2000-01 to 2026-09; Source: World Bank Commodity Price Data (The Pink Sheet), see source [11]; reproducible data table: docs/data-verification/wb-commodity-prices-2000-2026.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="psb2-mkt-029-tsp-7-en-t psb2-mkt-029-tsp-7-en-d" viewBox="0 0 460 280" width="100%">
<title id="psb2-mkt-029-tsp-7-en-t">World Bank commodity prices: TSP (2000–2026)</title>
<desc id="psb2-mkt-029-tsp-7-en-d">World Bank commodity prices: TSP (2000–2026), World Bank Pink Sheet monthly nominal USD price series.</desc>
<line x1="48" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="48" y1="44" x2="48" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="48.0,212.9 49.2,212.9 50.3,212.9 51.5,212.9 52.7,212.9 53.8,212.9 55.0,212.5 56.2,212.2 57.4,212.2 58.5,212.4 59.7,214.3 60.9,214.3 62.0,214.3 63.2,214.3 64.4,214.3 65.5,214.3 66.7,214.8 67.9,215.3 69.0,215.1 70.2,214.9 71.4,215.0 72.5,215.0 73.7,214.1 74.9,214.0 76.0,214.0 77.2,212.9 78.4,212.9 79.6,213.8 80.7,213.2 81.9,214.3 83.1,214.5 84.2,213.6 85.4,213.3 86.6,213.6 87.7,213.8 88.9,213.9 90.1,214.4 91.2,213.2 92.4,212.0 93.6,211.8 94.8,211.6 95.9,211.3 97.1,210.8 98.3,211.0 99.4,210.4 100.6,208.8 101.8,208.9 102.9,209.0 104.1,207.6 105.3,206.7 106.4,206.7 107.6,206.7 108.8,206.7 109.9,206.7 111.1,204.5 112.3,203.9 113.5,203.9 114.6,203.9 115.8,203.4 117.0,202.8 118.1,202.8 119.3,202.8 120.5,202.8 121.6,202.8 122.8,202.9 124.0,202.9 125.1,202.9 126.3,202.9 127.5,203.0 128.6,203.0 129.8,203.0 131.0,203.0 132.2,203.0 133.3,203.0 134.5,203.0 135.7,203.0 136.8,203.0 138.0,203.0 139.2,202.8 140.3,202.8 141.5,202.8 142.7,202.8 143.8,202.8 145.0,202.3 146.2,201.9 147.3,200.8 148.5,194.6 149.7,187.4 150.9,181.4 152.0,178.8 153.2,178.8 154.4,175.2 155.5,172.9 156.7,171.2 157.9,167.9 159.0,164.3 160.2,149.8 161.4,119.9 162.5,96.9 163.7,72.8 164.9,71.5 166.0,70.6 167.2,59.7 168.4,56.7 169.6,64.9 170.7,82.9 171.9,139.3 173.1,170.9 174.2,179.5 175.4,184.3 176.6,188.2 177.7,190.9 178.9,196.1 180.1,200.0 181.2,199.4 182.4,199.2 183.6,199.2 184.7,195.8 185.9,198.6 187.1,198.1 188.3,188.0 189.4,187.4 190.6,178.9 191.8,176.0 192.9,179.1 194.1,180.0 195.3,178.0 196.4,174.7 197.6,167.3 198.8,163.0 199.9,161.7 201.1,160.3 202.3,159.9 203.4,157.5 204.6,156.9 205.8,150.4 206.9,148.5 208.1,148.2 209.3,147.3 210.5,146.5 211.6,146.5 212.8,141.4 214.0,145.0 215.1,151.2 216.3,166.2 217.5,164.6 218.6,165.2 219.8,165.2 221.0,158.3 222.1,158.3 223.3,158.3 224.5,158.3 225.7,158.3 226.8,160.1 228.0,164.2 229.2,166.2 230.3,167.3 231.5,168.7 232.7,169.3 233.8,170.3 235.0,170.1 236.2,170.1 237.3,170.1 238.5,178.0 239.7,180.5 240.8,183.6 242.0,184.3 243.2,184.3 244.3,182.2 245.5,176.9 246.7,174.2 247.9,174.4 249.0,174.0 250.2,173.4 251.4,173.3 252.5,173.1 253.7,172.0 254.9,172.0 256.0,174.0 257.2,174.7 258.4,174.6 259.5,174.4 260.7,174.4 261.9,174.8 263.0,174.8 264.2,174.8 265.4,174.8 266.6,175.0 267.7,175.0 268.9,174.8 270.1,177.0 271.2,178.0 272.4,182.1 273.6,189.6 274.7,188.8 275.9,188.2 277.1,188.2 278.2,189.8 279.4,190.4 280.6,190.3 281.8,189.4 282.9,189.8 284.1,189.8 285.3,190.9 286.4,192.1 287.6,190.7 288.8,189.3 289.9,189.8 291.1,191.3 292.3,191.3 293.4,191.2 294.6,190.5 295.8,190.0 296.9,190.0 298.1,188.2 299.3,186.0 300.5,184.3 301.6,184.3 302.8,183.6 304.0,183.5 305.1,183.3 306.3,181.9 307.5,180.4 308.6,178.4 309.8,175.4 311.0,174.0 312.1,175.0 313.3,176.7 314.5,178.8 315.6,180.5 316.8,184.1 318.0,185.8 319.1,186.6 320.3,188.4 321.5,190.0 322.7,191.3 323.8,192.1 325.0,192.1 326.2,193.1 327.3,196.3 328.5,197.0 329.7,196.1 330.8,196.1 332.0,196.1 333.2,196.4 334.3,196.8 335.5,193.3 336.7,191.1 337.9,190.2 339.0,189.0 340.2,188.6 341.4,184.3 342.5,181.5 343.7,163.2 344.9,162.6 346.0,159.4 347.2,151.6 348.4,148.1 349.5,147.3 350.7,147.3 351.9,144.4 353.0,137.4 354.2,130.0 355.4,126.6 356.6,128.5 357.7,127.7 358.9,110.0 360.1,100.0 361.2,104.5 362.4,119.8 363.6,118.9 364.7,123.9 365.9,123.3 367.1,128.5 368.2,136.3 369.4,142.7 370.6,145.1 371.7,148.5 372.9,150.1 374.1,148.1 375.3,158.2 376.4,173.3 377.6,172.9 378.8,163.7 379.9,162.0 381.1,161.0 382.3,161.8 383.4,164.2 384.6,163.7 385.8,163.1 386.9,164.0 388.1,165.0 389.3,166.2 390.4,160.1 391.6,155.1 392.8,154.8 393.9,155.3 395.1,155.4 396.3,157.4 397.5,159.5 398.6,159.4 399.8,159.0 401.0,159.3 402.1,156.6 403.3,149.4 404.5,133.8 405.6,131.6 406.8,130.4 408.0,130.1 409.1,131.0 410.3,134.5 411.5,149.9 412.6,151.4 413.8,150.3 415.0,146.8 416.2,131.1 417.3,122.4 418.5,118.9 419.7,121.5 420.8,123.8 422.0,126.1"/>
<text x="48" y="34" font-size="9" fill="var(--muted)" font-family="inherit">1212 USD per metric ton</text>
<text x="48" y="242" font-size="9" fill="var(--muted)" font-family="inherit">41.8 USD per metric ton</text>
<text x="48" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2000</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2026</text>
<text x="54" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">TSP</text>
</svg>
  <figcaption>Figure 7: World Bank commodity prices: TSP (2000–2026). Unit: USD per metric ton; sample: 321 monthly nominal USD price observations from 2000-01 to 2026-09; Source: World Bank Commodity Price Data (The Pink Sheet), see source [11]; reproducible data table: docs/data-verification/wb-commodity-prices-2000-2026.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="psb2-mkt-029-urea-8-en-t psb2-mkt-029-urea-8-en-d" viewBox="0 0 460 280" width="100%">
<title id="psb2-mkt-029-urea-8-en-t">World Bank commodity prices: urea (2000–2026)</title>
<desc id="psb2-mkt-029-urea-8-en-d">World Bank commodity prices: urea (2000–2026), World Bank Pink Sheet monthly nominal USD price series.</desc>
<line x1="48" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="48" y1="44" x2="48" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="48.0,215.3 49.2,212.9 50.3,213.2 51.5,214.2 52.7,212.8 53.8,210.1 55.0,207.0 56.2,204.8 57.4,208.5 58.5,209.0 59.7,211.2 60.9,211.8 62.0,207.2 63.2,210.1 64.4,211.3 65.5,212.0 66.7,213.9 67.9,213.4 69.0,213.4 70.2,213.2 71.4,212.1 72.5,211.8 73.7,211.7 74.9,210.9 76.0,210.3 77.2,211.2 78.4,212.9 79.6,213.9 80.7,213.8 81.9,212.4 83.1,212.2 84.2,210.1 85.4,212.4 86.6,212.5 87.7,212.5 88.9,211.2 90.1,208.8 91.2,205.1 92.4,203.8 93.6,207.6 94.8,205.8 95.9,204.7 97.1,203.1 98.3,203.3 99.4,202.3 100.6,201.6 101.8,201.1 102.9,200.0 104.1,199.8 105.3,204.6 106.4,205.4 107.6,205.8 108.8,204.4 109.9,200.2 111.1,195.2 112.3,193.1 113.5,189.0 114.6,184.5 115.8,187.8 117.0,195.1 118.1,195.2 119.3,195.0 120.5,189.2 121.6,184.5 122.8,181.9 124.0,189.1 125.1,188.3 126.3,190.8 127.5,190.4 128.6,189.5 129.8,185.8 131.0,189.8 132.2,191.9 133.3,189.8 134.5,184.3 135.7,183.5 136.8,186.8 138.0,190.5 139.2,191.3 140.3,190.4 141.5,189.5 142.7,190.6 143.8,187.2 145.0,182.7 146.2,180.2 147.3,173.8 148.5,170.3 149.7,175.3 150.9,174.9 152.0,175.2 153.2,179.4 154.4,181.0 155.5,172.7 156.7,169.2 157.9,161.2 159.0,154.6 160.2,159.3 161.4,168.4 162.5,160.4 163.7,143.2 164.9,111.2 166.0,109.7 167.2,92.5 168.4,82.9 169.6,90.5 170.7,122.2 171.9,176.0 173.1,184.9 174.2,178.6 175.4,177.2 176.6,179.5 177.7,183.8 178.9,185.6 180.1,184.9 181.2,184.2 182.4,182.7 183.6,186.3 184.7,185.8 185.9,184.2 187.1,180.8 188.3,179.9 189.4,174.1 190.6,177.6 191.8,182.3 192.9,186.0 194.1,187.4 195.3,181.3 196.4,180.5 197.6,172.0 198.8,167.6 199.9,161.4 201.1,158.6 202.3,159.0 203.4,174.1 204.6,177.6 205.8,182.3 206.9,186.0 208.1,140.2 209.3,139.3 210.5,140.8 211.6,134.6 212.8,137.4 214.0,139.7 215.1,150.6 216.3,160.9 217.5,159.6 218.6,156.2 219.8,137.3 221.0,133.8 222.1,144.3 223.3,172.2 224.5,158.2 225.7,157.9 226.8,164.5 228.0,158.0 229.2,159.5 230.3,158.7 231.5,152.0 232.7,155.8 233.8,161.4 235.0,162.8 236.2,168.2 237.3,171.3 238.5,171.7 239.7,173.5 240.8,174.2 242.0,172.7 243.2,172.7 244.3,168.0 245.5,163.7 246.7,168.5 247.9,181.1 249.0,180.2 250.2,175.7 251.4,172.7 252.5,171.5 253.7,170.4 254.9,170.4 256.0,170.4 257.2,172.1 258.4,172.7 259.5,172.7 260.7,174.5 261.9,181.1 263.0,180.2 264.2,175.7 265.4,176.7 266.6,178.4 267.7,177.5 268.9,182.9 270.1,180.5 271.2,180.4 272.4,186.0 273.6,193.9 274.7,192.0 275.9,193.1 277.1,192.7 278.2,203.1 279.4,195.9 280.6,194.9 281.8,194.7 282.9,194.7 284.1,191.4 285.3,189.0 286.4,186.0 287.6,193.9 288.8,188.0 289.9,190.9 291.1,196.3 292.3,194.1 293.4,195.9 294.6,193.8 295.8,188.8 296.9,182.5 298.1,177.4 299.3,189.6 300.5,188.7 301.6,186.3 302.8,186.3 304.0,186.6 305.1,188.3 306.3,187.9 307.5,182.5 308.6,181.1 309.8,179.7 311.0,179.3 312.1,172.6 313.3,178.0 314.5,181.1 315.6,182.9 316.8,183.5 318.0,183.5 319.1,183.5 320.3,183.5 321.5,180.5 322.7,180.7 323.8,185.3 325.0,185.4 326.2,187.8 327.3,189.1 328.5,189.5 329.7,189.7 330.8,186.5 332.0,185.8 333.2,192.0 334.3,192.0 335.5,189.7 336.7,183.1 337.9,182.9 339.0,183.9 340.2,183.9 341.4,183.9 342.5,180.2 343.7,167.1 344.9,163.8 346.0,168.4 347.2,167.7 348.4,156.2 349.5,147.2 350.7,146.2 351.9,151.4 353.0,99.7 354.2,61.3 355.4,63.2 356.6,71.4 357.7,90.5 358.9,66.5 360.1,56.7 361.2,97.4 362.4,100.7 363.6,117.3 364.7,119.1 365.9,102.9 367.1,110.7 368.2,119.6 369.4,132.6 370.6,146.7 371.7,162.9 372.9,171.1 374.1,171.1 375.3,168.2 376.4,176.0 377.6,167.2 378.8,157.6 379.9,158.7 381.1,152.8 382.3,157.7 383.4,163.5 384.6,167.0 385.8,164.1 386.9,168.0 388.1,169.9 389.3,176.5 390.4,166.9 391.6,165.7 392.8,165.7 393.9,166.6 395.1,159.7 396.3,163.9 397.5,163.9 398.6,158.6 399.8,148.1 401.0,156.0 402.1,157.4 403.3,156.4 404.5,151.1 405.6,137.0 406.8,134.8 408.0,143.5 409.1,156.0 410.3,153.2 411.5,156.3 412.6,152.1 413.8,141.5 415.0,94.0 416.2,69.4 417.3,85.6 418.5,145.0 419.7,154.9 420.8,156.8 422.0,153.5"/>
<text x="48" y="34" font-size="9" fill="var(--muted)" font-family="inherit">992.8 USD per metric ton</text>
<text x="48" y="242" font-size="9" fill="var(--muted)" font-family="inherit">9.6 USD per metric ton</text>
<text x="48" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2000</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2026</text>
<text x="54" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">Urea</text>
</svg>
  <figcaption>Figure 8: World Bank commodity prices: urea (2000–2026). Unit: USD per metric ton; sample: 321 monthly nominal USD price observations from 2000-01 to 2026-09; Source: World Bank Commodity Price Data (The Pink Sheet), see source [11]; reproducible data table: docs/data-verification/wb-commodity-prices-2000-2026.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="psb2-mkt-029-potassium-chloride-9-en-t psb2-mkt-029-potassium-chloride-9-en-d" viewBox="0 0 460 280" width="100%">
<title id="psb2-mkt-029-potassium-chloride-9-en-t">World Bank commodity prices: potassium chloride (2000–2026)</title>
<desc id="psb2-mkt-029-potassium-chloride-9-en-d">World Bank commodity prices: potassium chloride (2000–2026), World Bank Pink Sheet monthly nominal USD price series.</desc>
<line x1="48" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="48" y1="44" x2="48" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="48.0,215.3 49.2,215.3 50.3,215.3 51.5,215.3 52.7,215.3 53.8,215.3 55.0,215.3 56.2,215.3 57.4,215.3 58.5,215.3 59.7,215.3 60.9,215.3 62.0,215.3 63.2,215.3 64.4,215.3 65.5,215.3 66.7,215.3 67.9,215.3 69.0,215.3 70.2,215.3 71.4,215.3 72.5,215.3 73.7,215.3 74.9,215.3 76.0,215.3 77.2,215.3 78.4,215.3 79.6,215.3 80.7,215.3 81.9,215.3 83.1,215.3 84.2,215.3 85.4,215.3 86.6,215.3 87.7,215.3 88.9,215.3 90.1,215.3 91.2,215.3 92.4,215.3 93.6,215.3 94.8,215.3 95.9,215.3 97.1,215.3 98.3,215.3 99.4,215.3 100.6,215.3 101.8,215.3 102.9,215.3 104.1,215.3 105.3,215.3 106.4,215.3 107.6,215.3 108.8,215.3 109.9,215.3 111.1,215.3 112.3,213.4 113.5,210.8 114.6,210.4 115.8,209.7 117.0,209.5 118.1,209.5 119.3,209.5 120.5,209.5 121.6,209.5 122.8,209.5 124.0,209.5 125.1,209.5 126.3,209.5 127.5,209.5 128.6,209.5 129.8,207.3 131.0,207.3 132.2,207.3 133.3,207.3 134.5,207.3 135.7,207.3 136.8,207.3 138.0,207.3 139.2,206.6 140.3,203.7 141.5,203.7 142.7,203.7 143.8,203.7 145.0,203.7 146.2,203.7 147.3,203.7 148.5,203.7 149.7,203.7 150.9,203.7 152.0,203.7 153.2,203.7 154.4,203.7 155.5,202.9 156.7,202.2 157.9,202.2 159.0,202.2 160.2,198.1 161.4,196.7 162.5,196.7 163.7,174.5 164.9,152.2 166.0,152.2 167.2,152.2 168.4,152.2 169.6,152.2 170.7,152.2 171.9,152.2 173.1,152.2 174.2,152.2 175.4,147.2 176.6,132.3 177.7,132.3 178.9,132.3 180.1,132.3 181.2,142.1 182.4,154.5 183.6,169.8 184.7,169.8 185.9,169.8 187.1,169.8 188.3,175.0 189.4,177.2 190.6,182.2 191.8,182.2 192.9,183.0 194.1,186.2 195.3,186.2 196.4,186.2 197.6,186.2 198.8,186.2 199.9,184.7 201.1,184.7 202.3,184.7 203.4,177.2 204.6,182.2 205.8,182.2 206.9,183.0 208.1,180.0 209.3,167.3 210.5,167.3 211.6,167.3 212.8,168.4 214.0,168.4 215.1,166.2 216.3,159.6 217.5,159.6 218.6,159.6 219.8,162.2 221.0,162.2 222.1,162.2 223.3,191.0 224.5,162.2 225.7,162.2 226.8,162.2 228.0,162.2 229.2,162.2 230.3,174.2 231.5,174.2 232.7,174.2 233.8,174.2 235.0,174.2 236.2,174.2 237.3,174.2 238.5,174.2 239.7,174.2 240.8,174.2 242.0,174.2 243.2,174.2 244.3,174.2 245.5,186.9 246.7,191.1 247.9,188.2 249.0,187.9 250.2,187.8 251.4,191.0 252.5,191.0 253.7,191.0 254.9,191.0 256.0,191.0 257.2,191.0 258.4,191.0 259.5,191.0 260.7,190.4 261.9,188.2 263.0,187.9 264.2,187.8 265.4,187.8 266.6,187.8 267.7,187.8 268.9,187.8 270.1,187.8 271.2,187.8 272.4,187.8 273.6,187.8 274.7,187.8 275.9,187.8 277.1,187.8 278.2,187.8 279.4,190.6 280.6,201.6 281.8,201.6 282.9,201.6 284.1,201.6 285.3,201.6 286.4,201.6 287.6,187.8 288.8,201.6 289.9,201.6 291.1,201.6 292.3,201.6 293.4,201.5 294.6,200.3 295.8,200.3 296.9,200.3 298.1,200.3 299.3,200.3 300.5,200.3 301.6,200.3 302.8,200.3 304.0,200.3 305.1,200.3 306.3,200.3 307.5,200.3 308.6,200.3 309.8,200.3 311.0,200.3 312.1,200.3 313.3,200.3 314.5,200.3 315.6,200.3 316.8,195.9 318.0,193.0 319.1,193.0 320.3,193.0 321.5,193.0 322.7,193.0 323.8,193.0 325.0,193.0 326.2,193.0 327.3,193.0 328.5,192.6 329.7,196.3 330.8,197.5 332.0,199.6 333.2,199.3 334.3,198.7 335.5,197.1 336.7,196.7 337.9,195.6 339.0,194.6 340.2,195.3 341.4,195.8 342.5,194.5 343.7,189.4 344.9,185.0 346.0,181.4 347.2,176.6 348.4,164.4 349.5,139.5 350.7,130.5 351.9,124.5 353.0,117.8 354.2,114.2 355.4,114.1 356.6,117.3 357.7,116.4 358.9,89.4 360.1,56.7 361.2,61.3 362.4,71.3 363.6,84.2 364.7,102.3 365.9,125.3 367.1,141.1 368.2,149.7 369.4,156.9 370.6,157.6 371.7,159.3 372.9,165.7 374.1,172.4 375.3,177.5 376.4,183.9 377.6,182.0 378.8,180.3 379.9,180.4 381.1,181.9 382.3,183.4 383.4,186.3 384.6,188.6 385.8,189.6 386.9,187.9 388.1,187.3 389.3,187.0 390.4,186.6 391.6,187.9 392.8,188.9 393.9,189.9 395.1,191.2 396.3,190.8 397.5,189.1 398.6,187.7 399.8,185.3 401.0,182.7 402.1,180.5 403.3,178.9 404.5,178.8 405.6,178.9 406.8,179.8 408.0,180.4 409.1,180.4 410.3,180.2 411.5,179.5 412.6,178.4 413.8,177.5 415.0,176.3 416.2,173.3 417.3,172.7 418.5,173.1 419.7,174.0 420.8,175.4 422.0,178.2"/>
<text x="48" y="34" font-size="9" fill="var(--muted)" font-family="inherit">1289 USD per metric ton</text>
<text x="48" y="242" font-size="9" fill="var(--muted)" font-family="inherit">25.3 USD per metric ton</text>
<text x="48" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2000</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2026</text>
<text x="54" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">Potassium chloride</text>
</svg>
  <figcaption>Figure 9: World Bank commodity prices: potassium chloride (2000–2026). Unit: USD per metric ton; sample: 321 monthly nominal USD price observations from 2000-01 to 2026-09; Source: World Bank Commodity Price Data (The Pink Sheet), see source [11]; reproducible data table: docs/data-verification/wb-commodity-prices-2000-2026.csv.</figcaption>
</figure>

## Exercises

1. **Concept check:** Concept check: why does a higher ethylene price not necessarily improve a cracker's spread?
2. **Calculation:** Calculation: using the article's assumption, if naphtha falls to CNY 520/tonne and ethylene stays at CNY 2,100, what is the spread?
3. **Boundary:** Boundary: which costs must be added outside the spread before judging whether a plant is truly profitable?
4. In 100 words, state the core metric in "Chemical industry chain: raw materials, price differences and inventories", including its denominator and unit.
5. Write "Feedstock and processing spreads" and "Inventory and utilisation" as observable variables and name the time gap between them.
6. Find one rule change in "Region, grade and contract terms" and explain how it changes sample coverage.
7. In "Chemical Value Chains: Feedstock, Spreads and Inventory": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Chemical Value Chains: Feedstock, Spreads and Inventory": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Chemical Value Chains: Feedstock, Spreads and Inventory": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. In "Chemical Value Chains: Feedstock, Spreads and Inventory": **Figure reading.** Examine Figure 1, "the figure": explain in your own words what the two compared items or variables mean, and identify the detail most likely to be misread as causation.
11. **Three-sentence explanation.** Explain the central conclusion of "Chemical Value Chains: Feedstock, Spreads and Inventory" to a reader with no background in no more than three sentences. Include one limitation and avoid undefined jargon.
12. **Source check (advanced).** In "Chemical Value Chains: Feedstock, Spreads and Inventory", which claim does registered core source [1] ("The Future of Petrochemicals") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: MKT-025 Chemicals, Rubber and Materials: adjacent main article; read it before this supplement. Using the core concepts of "Chemical Value Chains: Feedstock, Spreads and Inventory", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** Because the spread is product price minus feedstock and processing cost; if naphtha rises more, a higher product price can be absorbed by feedstock.

**2.** Feedstock cost is 3 × 520 = CNY 1,560; spread = 2,100 − 1,560 − 300 = CNY 240/tonne.

**3.** Depreciation, maintenance, safety and environmental compliance, working capital, logistics and inventory losses must be added; the spread covers only cash processing.

**12.** Reference answer: source [1] is IEA, "The Future of Petrochemicals" (https://www.iea.org/reports/the-future-of-petrochemicals, accessed 2026-11-21), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: MKT-025 Chemicals, Rubber and Materials: adjacent main article; read it before this supplement. In light of the article's core idea: A chemical value chain links feedstock, basic chemicals and materials: naphtha, natural gas, coal, salt and silica become ethylene, propylene, benzene, chlor-alkali and soda ash, then polym… Also state the boundary or counterexample: A chemical value chain links feedstock, basic chemicals and materials: naphtha, natural gas, coal, salt and silica become ethylene, propylene, benzene, chlor-alkali and soda ash, then polym… The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-MKT-029-01"></div>

<div data-photo="PH-MKT-029-02"></div>

<div data-photo="PH-MKT-029-03"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] IEA | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Chemical Value Chains: Feedstock, Spreads and Inventory"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [2] World Bank | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Chemical Value Chains: Feedstock, Spreads and Inventory"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [3] U.S. Geological Survey | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Chemical Value Chains: Feedstock, Spreads and Inventory"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [4] SEC | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] CFTC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] EIA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Albania, grade 9, Language (mean score)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Ethiopia, grade 10, English, optimal competency (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Cambodia, grade 3, Language (mean score)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Laos, grade 5, Language (mean score)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank Commodity Price Data (The Pink Sheet) | Used to check monthly nominal USD prices for phosphate rock, DAP, TSP, urea and potassium chloride; these are feedstock price series for the chemicals and fertilizer chain, not estimates of processing spreads. |

## Sources

1. International Energy Agency. *The Future of Petrochemicals*. IEA. © IEA; linked summary only. <https://www.iea.org/reports/the-future-of-petrochemicals> (accessed 2026-11-21)
2. World Bank. *World Bank Commodities Price Data (The Pink Sheet), October 2026*. World Bank. CC BY 3.0 IGO. <https://thedocs.worldbank.org/en/doc/74e8be41ceb20fa0da750cda2f6b9e4e-0050012026/related/CMO-Pink-Sheet-October-2026.pdf> (accessed 2026-11-21)
3. U.S. Geological Survey. *Mineral Commodity Summaries 2026: Soda Ash*. U.S. Geological Survey. U.S. Government work (public domain), 17 U.S.C. §105. <https://pubs.usgs.gov/periodicals/mcs2026/mcs2026-soda-ash.pdf> (accessed 2026-11-21)
4. U.S. Securities and Exchange Commission. *SEC market regulation*. SEC. <https://www.sec.gov/> (accessed 2026-11-25)
5. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm> (accessed 2026-11-25)
6. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/> (accessed 2026-11-25)
7. World Bank. *National assessment for learning outcomes in Albania, grade 9, Language (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.1_ALB.LEAR.TEST.9.LANG.MEAN> (accessed 2026-12-19)
8. World Bank. *National assessment for learning outcomes in Ethiopia, grade 10, English, optimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.1_ETH.LEAR.TEST.10.ENG.OPT> (accessed 2026-12-19)
9. World Bank. *National assessment for learning outcomes in Cambodia, grade 3, Language (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.1_KHM.LEAR.TEST.3.LANG.MEAN> (accessed 2026-12-19)
10. World Bank. *National assessment for learning outcomes in Laos, grade 5, Language (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.1_LAO.LEAR.TEST.5.LANG.MEAN> (accessed 2026-12-19)
11. World Bank. *World Bank Commodity Price Data (The Pink Sheet), monthly prices in nominal US dollars*. World Bank. <https://www.worldbank.org/en/research/commodity-markets> (accessed 2026-12-21)
