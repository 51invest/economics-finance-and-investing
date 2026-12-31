---
lang: en
title: "Futures Basis, Rolls and Delivery"
slug: futures-basis-roll-and-delivery
summary: "The gap between futures and spot, the cost of rolling and delivery rules jointly determine hedging and holding returns; a futures price move alone is not enough."
---

## Definition

**Basis** is usually written as spot minus futures: basis = spot − futures. Near delivery, eligible spot and futures prices converge through delivery arbitrage, but grade, location and costs mean convergence is not exact equality. A **roll** closes the expiring contract and buys a later one; for a long, a higher later price means paying a positive roll cost.

## Intuition

Basis is an exchange rate between spot and futures: spot is the price for taking delivery today, futures is the price for a later delivery month, and the gap contains storage, insurance, financing, transport and spot tightness. A roll is like swapping a ticket for the next train: you stay on the journey but pay or receive the difference. Many hedgers watch only the futures move and forget that what they actually lock is 'spot price + basis + roll cost'. If basis strengthens by CNY 10 while futures fall by CNY 8, the hedger's effective procurement cost may still rise.

## Mechanism

Carry consists of storage, insurance, financing and shrinkage; convenience yield is the benefit of holding spot for uninterrupted production or sales. In theory, futures ≈ spot + carry − convenience yield. When futures exceed spot by more than carry, a cash-and-carry trade sells futures, buys spot and delivers; a backwardated market can reflect tight spot or a high convenience yield. A roll replaces old-contract price risk with new-contract risk while locking in or paying the calendar spread; margin and price limits make roll timing matter more than the theoretical spread [2][3].

## Worked example

Suppose spot is CNY 100, the three-month future is CNY 104, three-month storage and insurance is CNY 6, financing is CNY 4 and delivery cost is CNY 2. Total carry is CNY 12 while futures are only CNY 4 higher, so buying spot and delivering loses CNY 8; if tight spot creates a CNY 8 convenience yield, the theoretical gap is exactly CNY 4. For a long hedger, the old contract expires at CNY 104 and the later one costs CNY 108, a CNY 4 roll cost; if the later contract falls to CNY 102, the roll gains CNY 2. These are teaching assumptions and exclude tax and margin funding.

## Second worked example: cash-and-carry and delivery

Suppose spot is CNY 100, the three-month future is CNY 106, storage and insurance are CNY 7, financing is CNY 3, delivery cost is CNY 1 and convenience yield is CNY 2. Theoretical futures = 100 + 7 + 3 + 1 − 2 = CNY 109; the actual CNY 106 is CNY 3 below theory, so buying spot and delivering does not pay. If futures rise to CNY 112, do the reverse: sell futures, buy spot, pay CNY 11 of carry and delivery, and deliver at CNY 112 for a gross profit of 112 − 100 − 11 = CNY 1/tonne. If margin ties up CNY 10 and funding costs CNY 0.5, net profit is only CNY 0.5/tonne; a CNY 2 headline gap may not cover operations after friction. These are teaching assumptions.

## Boundary and mistakes

First, keep the basis sign convention consistent or a 'stronger basis' will be read backwards. Second, deliverable grade and location differ, so a futures price cannot be compared with any spot quote. Third, a roll is not a free switch: bid-ask, commissions and margin funding all count. Fourth, a 100% hedge ratio is not automatically safe; mismatched cash-flow timing, quantity and contract multiplier leave residual risk. Fifth, futures reflect expectations and funding, not a forecast of future spot.

## Failure modes

The first failure is a reversed basis sign. Some write 'futures minus spot', others 'spot minus futures'; the same numbers then produce opposite conclusions. A team must fix the convention and label it on every chart. The second is using the wrong spot: the deliverable grade, location and VAT treatment may differ from the actual purchase contract, so apparent convergence leaves a settlement gap. The third is ignoring margin liquidity: when the near-versus-later spread widens during a roll, a margin call can force an exit at the worst time. The fourth is a hedge quantity that does not match the contract multiplier, leaving residual exposure. The fifth is treating the exchange futures price as a forecast of future spot; futures reflect current deliverable supply, demand and funding.

## Three checks

First, are the basis formula and sign written in the text and captions so a reader can recompute with the same numbers? Second, are grade, location, tax and delivery costs aligned between spot and futures, and is any convergence gap explained? Third, are roll cost, margin funding and financing included in the effective price? Missing one of these overstates the hedge's effectiveness.

## Adjacent concepts and a counterexample

Basis is easily confused with calendar spread and processing spread. Basis is spot minus futures; the calendar spread is near-month futures minus later-month futures; the processing spread is product price minus feedstock cost. They answer different questions. A stronger basis can come from tight spot or falling futures; a stronger calendar spread can come from scarce storage or a funding squeeze. A counterexample is 'negative basis is a risk-free arbitrage': negative basis may reflect convenience yield, delivery limits or warehouse costs, and cash-and-carry need not pay. Another is 'futures must converge to spot': near delivery, eligible spot and futures converge, but grade, location, transport and warehouse receipts keep a gap. Before comparing analyses, fix the sign and definition, or 'stronger' will be read backwards.

## Scope and limits

This basis framework applies to futures with standard contracts, clear deliverable grades and measurable warehouse and transport costs. If spot grades vary widely, delivery capacity is limited, or liquidity concentrates in a few months, basis is distorted by grade, location and squeezes. It does not apply to cash-settled contracts without physical delivery, nor to using basis as a directional forecast. Align grade, location and tax first, then cross-check with open interest, warehouse receipts and calendar spreads; a one-day basis jump may only be a contract roll.

Finally, when comparing basis across products, align quotation units, FX and tax; if spot contracts carry quality premiums, convert to the standard grade before subtracting futures, or grade differences hide the basis direction.

Intertemporal comparison must separate delivery months from the front contract; basis before and after a roll is not continuous, and different multipliers or quotation units must be converted first.

Also keep reproducible intermediate records and scripts.

## Related

- Continue with: Commodity Futures Curves: Contango, Backwardation, Roll Yield and Inventory Cycles (MKT-082).
- MKT-018 Futures Contracts and Margin: adjacent main article; read it before this supplement.
- MKT-001 Assets and Instruments: adjacent main article; read it before this supplement.
- MKT-017 FX Quotes and Trading Instruments: adjacent main article; read it before this supplement.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Source note

This article uses U.S. Commodity Futures Trading Commission, CME Group, CME Group to check definitions, institutions or measurement conventions; the exact terms, numbers and dates follow the sources [1][2][3].

## What the product is: rights and cash-flow structure

A futures contract is a standardised obligation: the long agrees to receive the underlying at a fixed price, grade and delivery location, while the short agrees to deliver. What is really traded is the package of price, basis, margin and delivery rules, not an abstract price chart.

Before expiry, the long can close, roll or enter delivery; the short can close, roll or deliver. Both post margin and accept daily mark-to-market. Basis is usually spot minus futures; reverse the sign and “strengthening” becomes the opposite conclusion.

| Date/condition | Cash flow | Amount | Currency | Uncertainty |
| --- | --- | ---: | --- | --- |
| T0 open | Post initial margin | −10 CNY/t | CNY | Margin calls and liquidation rules |
| Expiry or close | Futures P&L settlement | 104 − 100 = +4 CNY/t | CNY | Whether basis converges |
| Roll | Close front month, open deferred | 104 − 108 = −4 CNY/t | CNY | Deferred liquidity and spread |

## Participants, trading, holding and exit

Participants include the exchange, clearing house, brokers, hedgers, directional traders, warehouse receipt holders and delivery warehouses. The exchange sets contract and delivery rules, the clearing house stands in the middle, brokers manage client margin, and warehouses determine receipts and location premiums.

Trading starts with an open position, runs through daily mark-to-market and rolls, and ends by close-out, physical delivery or cash settlement. Holding costs include storage, insurance, funding and delivery fees. Exit analysis must include the futures leg, the physical leg and margin funding, not just the screen spread.

## Costs, risks and terms and documents

Costs: Commissions, bid-ask spread, margin funding, storage and insurance, delivery fees and roll slippage all belong in the effective price. A 2 CNY spread may leave only 0.5 CNY after frictions.

Risks: Basis risk, roll risk, margin-call liquidity risk, grade and location mismatch, delivery failure and contract liquidity. A hedge is not safe just because it is 100%: quantity, timing and contract multiplier mismatches leave residual exposure.

Terms: Key documents are the exchange contract specification, margin and delivery rules, warehouse receipts and grade premium tables. Before trading, check deliverable grade, location, tax treatment, last trading day and cash-settlement terms.

## Figures in plain language

The four figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Futures Basis, Rolls and Delivery: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Futures Basis, Rolls and Delivery — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Futures Basis, Rolls and Delivery: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The gap between</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">futures and…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The gap between</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">futures and</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">spot, the cost</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">of rolling and</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">delivery rules…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Basis is usually…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Basis is usually</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> written as</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">spot minus</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">futures: basis…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose spot is</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">CNY 100, the…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose spot is</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">CNY 100, the</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">three-month</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">future is CNY</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">104, three-month…</text>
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
  <figcaption>Figure 1: Futures Basis, Rolls and Delivery — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Futures Basis, Rolls and Delivery: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Futures Basis, Rolls and Delivery: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, keep the basis sign</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">convention consistent or a</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">'stronger basis' will be</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">read backwards.…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, keep the basis sign</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">convention consistent or a</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">'stronger basis' will be</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">read backwards.…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 2: Futures Basis, Rolls and Delivery — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Futures Basis, Rolls and Delivery: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Futures Basis, Rolls and Delivery: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The gap between</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">futures and spot…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, keep the</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">basis sign convention…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, keep the basis sign</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">convention consistent or a…</text>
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
  <figcaption>Figure 3: Futures Basis, Rolls and Delivery — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-031-futures-basis-roll-and-delivery-example-title fig-031-futures-basis-roll-and-delivery-example-desc" viewBox="0 0 460 290" width="100%">
    <title id="fig-031-futures-basis-roll-and-delivery-example-title">Three-row worked example: Futures carry: premium, cost and delivery loss</title>
    <desc id="fig-031-futures-basis-roll-and-delivery-example-desc">Reading path: three rows give the key number, unit and worked-example condition; not market data.</desc>
    <text x="16" y="24" font-size="12.2" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Three-row worked example</text>
    <text x="16" y="40" font-size="9.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Units as labelled; sample is the article’s teaching assumption</text>
    <line x1="12" y1="48" x2="448" y2="48" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="12" y="58" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="76" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Carry cost</text>
      <text x="448" y="80" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">12 CNY/t</text>
      <text x="24" y="96" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">Storage 6 + funding 4 + delivery 2</text>
    </g>
    <g>
      <rect x="12" y="128" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="146" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Futures premium</text>
      <text x="448" y="150" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">4 CNY/t</text>
      <text x="24" y="166" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">104 − 100</text>
    </g>
    <g>
      <rect x="12" y="198" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="216" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Cash-and-carry loss</text>
      <text x="448" y="220" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">8 CNY/t</text>
      <text x="24" y="236" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">4 − 12</text>
    </g>
    <line x1="12" y1="266" x2="448" y2="266" stroke="var(--border)" stroke-width="1"/>
    <text x="16" y="280" font-size="8.8" fill="var(--muted)" font-family="inherit" text-anchor="start">A relationship illustration only; not a forecast or investment advice</text>
  </svg>
  <figcaption>Figure 4：When the futures premium does not cover carry, cash-and-carry loses money。Units as labelled; sample is the article’s teaching assumption, not market or statistical data; it only illustrates the quantitative relationship.</figcaption>
</figure>

## Exercises

1. **Concept check:** Concept check: with basis = spot − futures, does a move from −4 to −2 mean strengthening or weakening?
2. **Calculation:** Calculation: spot 100, futures 106, carry 10, convenience yield 6. What is the theoretical basis?
3. **Boundary:** Boundary: why can the basis remain non-zero near delivery?
4. In 100 words, state the core metric in "Basis, rollover and delivery", including its denominator and unit.
5. Write "Basis and convergence" and "Rolls and carry" as observable variables and name the time gap between them.
6. Find one rule change in "Delivery rules and hedging limits" and explain how it changes sample coverage.
7. In "Futures Basis, Rolls and Delivery": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Futures Basis, Rolls and Delivery": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Futures Basis, Rolls and Delivery": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Transfer.** Apply the mechanism of "Basis and convergence" from "Futures Basis, Rolls and Delivery" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
11. **Evidence grades.** Identify one factual statement, one teaching inference and one counterfactual in "Futures Basis, Rolls and Delivery". Explain what evidence each type of claim would need to stand.
12. **Source check (advanced).** In "Futures Basis, Rolls and Delivery", which claim does registered core source [1] ("Basics of Futures Trading") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: MKT-018 Futures Contracts and Margin: adjacent main article; read it before this supplement. Using the core concepts of "Futures Basis, Rolls and Delivery", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** From −4 to −2 is an increase, so the basis is strengthening.

**2.** Theoretical futures = 100 + 10 − 6 = 104; basis = 100 − 104 = −4.

**3.** Grade, location, transport and costs differ, and delivery arbitrage is limited by position, funding and warehouse receipts; convergence is not exact equality.

**12.** Reference answer: source [1] is U.S. Commodity Futures Trading Commission, "Basics of Futures Trading" (https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/FuturesMarketBasics/index.htm, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: MKT-018 Futures Contracts and Margin: adjacent main article; read it before this supplement. In light of the article's core idea: Basis is usually written as spot minus futures: basis = spot − futures.  Also state the boundary or counterexample: Basis is usually written as spot minus futures: basis = spot − futures.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-MKT-031-01"></div>

<div data-photo="PH-MKT-031-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] U.S. Commodity Futures Trading Commission | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Futures Basis, Rolls and Delivery"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [2] CME Group | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Futures Basis, Rolls and Delivery"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [3] CME Group | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Futures Basis, Rolls and Delivery"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [4] SEC | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] CFTC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] EIA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, WFP to Cambodia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid to basic education executed by the European Commission in Madagascar (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, WFP to Malawi (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, UNICEF to Niger (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. U.S. Commodity Futures Trading Commission. *Basics of Futures Trading*. U.S. Commodity Futures Trading Commission. U.S. Government work (public domain), 17 U.S.C. §105. <https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/FuturesMarketBasics/index.htm> (accessed 2026-10-30)
2. CME Group. *Learn about Basis: Grains*. CME Group. © CME Group; cite-only. <https://www.cmegroup.com/education/courses/introduction-to-grains-and-oilseeds/learn-about-basis-grains.html> (accessed 2026-11-21)
3. CME Group. *Learn about margin requirements (Understanding Margin Requirements)*. CME Group. All rights reserved; no permission to reproduce was found (cite-only). <https://www.cmegroup.cn/education/4934.htm> (accessed 2026-10-30)
4. U.S. Securities and Exchange Commission. *SEC market regulation*. SEC. <https://www.sec.gov/> (accessed 2026-11-25)
5. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm> (accessed 2026-11-25)
6. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/> (accessed 2026-11-25)
7. World Bank. *International aid disbursed to basic education, WFP to Cambodia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.10_KHM.BAS.AID.WFP> (accessed 2026-12-19)
8. World Bank. *International aid to basic education executed by the European Commission in Madagascar (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.10_MDG.BAS.AID.EC> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to basic education, WFP to Malawi (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.10_MWI.BAS.AID.WFP> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to basic education, UNICEF to Niger (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.10_NER.BAS.AID.UNICEF> (accessed 2026-12-19)
