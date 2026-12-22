---
lang: en
title: Exchange-Rate Regimes and the Open Economy
slug: exchange-rate-regimes
summary: >-
  An exchange-rate regime determines whether the nominal rate is set by the
  market, a rule, or official intervention; the core tradeoff is between
  exchange-rate stability and monetary policy independence.
---

## Definition

**An exchange-rate regime** is a set of arrangements through which a monetary authority determines, adjusts, and intervenes in the exchange rate. The nominal exchange rate E is the number of domestic currency units per unit of foreign currency, that is, the price of one currency in units of another [1]; the real exchange rate q adjusts for price levels and measures the relative competitiveness of domestic goods.

## Intuition

Suppose a good sells for 100 yuan at home and 10 foreign currency units abroad. If E = 7.20 yuan per foreign unit, the foreign good costs 72 yuan and is cheaper, so imports are attractive. A fixed rate works like a price peg: the nominal rate stays stable, but holding it often requires intervention. A floating rate moves with supply and demand, absorbing shocks but sometimes swinging widely.

This section is about direction; the index convention later is about a computable quantity. The intuition that the currency is worth more or less is a movement in the nominal rate E [1], while the real rate folds in both price levels, which is why the table below computes q = E × P* ÷ P line by line. Separating the two shows that saying “the currency depreciated” can name three different things on three layers: E rises; whether q rises depends on the relative change of P and P*; whether trade volumes change depends on elasticities and the invoicing currency (this layering is the article’s own framing, with no new number and no empirical claim here). When reading the table below, first decide which layer it is being read on.

## Formal expression

`q = E × P* / P`, where E is in domestic currency units per unit of foreign currency (the example below uses yuan per foreign unit), P* is the foreign price index and P is the domestic price index; the indices carry no currency, and q has the same unit as E. A rise in q means domestic goods are relatively cheap, a real depreciation; a fall is a real appreciation. A nominal appreciation means E falls; a nominal depreciation means E rises [1]. A nominal effective exchange rate is a trade-weighted geometric average of bilateral rates; a real effective rate adjusts it for relative consumer prices and serves as a gauge of international competitiveness [3].

The regime spectrum:

- **Floating.** The market determines the rate; the central bank may intervene but does not commit to a level. Monetary policy is more independent, and the rate is more volatile [2].
- **Soft peg.** The market mostly sets the rate, but the central bank intervenes to prevent large swings. Monetary policy is constrained [2].
- **Hard peg.** A legal fixed parity or a currency board. Interest rates must follow the anchor currency, and independent monetary policy largely disappears [2]. A shared currency is a separate arrangement with an effect similar to a hard peg, but it merges monetary sovereignty [2]. In the IMF's ten-category scheme, hard pegs include an exchange arrangement with no separate legal tender and a currency board. The former means another currency is sole legal tender or the country belongs to a currency union; the latter is a legislative commitment to exchange the domestic currency for an anchor at a fixed rate, with issuance restrictions [4].

## When it applies

1. **The trilemma.** A fixed rate, free capital movement, and independent monetary policy cannot all be fully achieved; under a hard peg, policy serves the rate [2].
2. **Reserves and credibility.** Defending a parity requires reserves, controls, or austerity; expectations can trigger speculative attacks.
3. **Nominal versus real.** A nominal depreciation need not be real; higher import prices can feed inflation.
4. **Floating is not zero intervention.** Central banks may still smooth swings and manage reserves.
5. **Data definitions.** Official, market, and parallel rates, period averages versus end-of-period values, and bilateral versus effective rates are not interchangeable.

Scope note: the definition q = E × P*/P, the capital-flow term in the "impossible trinity", the J-curve and its dependence on demand elasticities, the mechanism of a speculative attack, and the notion of parallel exchange rates all lie outside the supports of the registered sources. This article presents them as textbook convention and model assumptions: a methodological statement, not a conclusion quoted from the registered sources.

## Worked example

Let E = 7.20 yuan per foreign unit, P = 100, and P* = 100 (price indices, which carry no currency and both start at 100 here), so `q = 7.20 × 100 / 100 = 7.20` yuan per foreign unit. If domestic prices rise 5% to P = 105 while E is unchanged, `q = 7.20 × 100 / 105 ≈ 6.857` yuan per foreign unit (shown as 6.86 in the table), so q falls by `1 - 100 / 105 ≈ 4.8%`: a real appreciation. To restore q = 7.20 yuan per foreign unit, E must rise to 7.56, a nominal depreciation of `(7.56 - 7.20) / 7.20 = 5%`. Under a hard peg at 7.20 yuan per foreign unit, the authorities cannot adjust E, so competitiveness can only recover through lower domestic costs. All figures are assumptions.

| Case | E (yuan per foreign unit) | P (index) | P* (index) | q (yuan per foreign unit) |
| --- | ---: | ---: | ---: | ---: |
| Initial | 7.20 | 100 | 100 | 7.20 |
| Domestic prices +5% | 7.20 | 105 | 100 | 6.86 |
| Nominal depreciation 5% | 7.56 | 105 | 100 | 7.20 |

## Reading and review

Exchange-rate regime choice is not fixed versus floating in the abstract; it is where shocks come from and whether reserves and capital controls can absorb them. A peg reduces trade pricing uncertainty but ties monetary policy to the anchor; a float preserves policy space but leaves firms and households exposed to currency risk. The real rate also moves with inflation, productivity and terms of trade; a stable nominal rate does not mean stable competitiveness. Judge the regime by shock type, reserves, external debt currency and financial resilience.


## Figure

<figure>
  <svg role="img" aria-labelledby="fig-regime-title fig-regime-desc" viewBox="0 0 460 190" width="100%">
    <title id="fig-regime-title">The exchange-rate regime spectrum</title>
    <desc id="fig-regime-desc">From left to right: floating, soft peg, hard peg; the left side is more flexible with more independent monetary policy, the right side is more stable with constrained monetary policy.</desc>
    <defs>
      <marker id="regime-arrow" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto">
        <path d="M0,0 L6,3 L0,6 Z" fill="var(--muted)"></path>
      </marker>
    </defs>
    <g fill="var(--muted)" font-size="10" font-family="inherit" text-anchor="middle">
      <text x="80" y="28">more flexible</text>
      <text x="80" y="43">more policy independence</text>
      <text x="380" y="28">more stable</text>
      <text x="380" y="43">more policy constraint</text>
    </g>
    <g fill="var(--surface)" stroke="var(--border)" stroke-width="1.2">
      <rect x="20" y="66" width="120" height="66" rx="6"></rect>
      <rect x="170" y="66" width="120" height="66" rx="6"></rect>
      <rect x="320" y="66" width="120" height="66" rx="6"></rect>
    </g>
    <g fill="none" stroke="var(--muted)" stroke-width="1.6" marker-end="url(#regime-arrow)">
      <line x1="142" y1="99" x2="166" y2="99"></line>
      <line x1="292" y1="99" x2="316" y2="99"></line>
    </g>
    <g fill="var(--text)" font-size="13" font-family="inherit" text-anchor="middle">
      <text x="80" y="92" font-weight="600">floating</text>
      <text x="80" y="114" fill="var(--muted)" font-size="11">market-set</text>
      <text x="230" y="92" font-weight="600">soft peg</text>
      <text x="230" y="114" fill="var(--muted)" font-size="11">intervention</text>
      <text x="380" y="92" font-weight="600">hard peg</text>
      <text x="380" y="114" fill="var(--muted)" font-size="11">fixed parity</text>
      <text x="230" y="166" fill="var(--muted)" font-size="11">teaching schematic, not an official classification</text>
    </g>
  </svg>
  <figcaption>Figure 1: moving left to right, exchange-rate stability rises and monetary policy independence falls. A teaching schematic, not an official classification.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

## Common mistakes

**A fixed rate is always better.** Nominal stability may sacrifice monetary policy, and the real rate can become misaligned.

**Floating means no intervention.** Most central banks still intervene.

**Depreciation always improves the trade balance.** The J-curve, import content, and demand elasticities also matter.

**The nominal rate equals the real rate.** Price differences offset nominal changes.

## Decision sheet: identify the regime before computing the real rate

Start with three facts, not a conclusion: who sets the nominal exchange rate, what limits capital flows, and who adjusts prices and wages. Under a hard peg E is not a policy variable; under a soft peg E can move a little; under a float E absorbs most of the price gap. Each regime needs a different evidence set.

Then compute the real rate q=E×P*/P. With E=7.20 and P=P*=100, q=7.20. If domestic prices rise 5% and E stays fixed, q≈6.86, a real appreciation of about 4.8%. If exporters pass only half of the cost increase into prices, q falls only to about 7.02 and the shock is halved. Put these three numbers on one line and keep the same convention for every later judgement.

Next ask who carries the adjustment. A hard peg cannot move E, so wages, productivity or fiscal transfers must do the work. A float can let E absorb part of the inflation gap, but import prices and dollar debt are revalued. When reading the news, separate what moved: E, P or P*. Mixing the three turns an accounting conversion into a false competitiveness story.

Finally write the refutation: if the inflation gap persists, E does not move and q keeps falling while reserves decline or forward points widen, pressure on the fixed arrangement is building. If wages and productivity adjust together and q returns to its starting point, the original claim must be revised. The residual risk is the relative price of tradables and non-tradables, which q alone does not show.

Check at least three data sets: spot and forward rates, foreign-exchange reserves, and import-export prices. If spot is unchanged while forward points widen, the market is already pricing future adjustment. If reserves fall while q stays high, intervention is using up the buffer. Put the three on one sheet to separate temporary stability from accumulating pressure.

Looking only at the nominal rate can mistake an inflation gap for a loss of export competitiveness; looking only at q can mistake a change in tradable prices for an exchange-rate change. Record the source and base period of E, P and P* separately, then state which variable moved. Do not turn an accounting identity into a causal claim.

## Boundary case: A fixed nominal rate can still appreciate in real terms

Start with E = 7.20 yuan per foreign currency and P = P* = 100, so q = 7.20. If domestic prices rise 5% and E is unchanged, q = 7.20 × 100 ÷ 105 ≈ 6.86, a real appreciation of about 4.8%. To restore q = 7.20, E must rise to 7.56, a 5% nominal depreciation. If exporters pass only half of the cost increase into prices, export prices rise 2.5%, q falls only to about 7.02, and the competitiveness hit from the same inflation is halved.

The conclusion reverses when the regime permits adjustment: under a hard peg, E cannot move, so wages, productivity and fiscal policy must adjust; under a float or managed float, E can absorb part of the price gap. The boundary is that a stable nominal rate is not a stable real rate. Judging export competitiveness by the nominal rate misses inflation, unit labour costs and relative traded-goods prices.

All numbers are teaching assumptions; the exchange rate is only an arithmetic example.

The real exchange rate also depends on relative prices of tradables and non-tradables. A nominal adjustment changes only the conversion; if wages, rents and public-service prices rise together, the internal real rate offsets part of the external adjustment. Competitiveness analysis should include unit labour costs, productivity and inflation differentials.

## Related

- Prerequisite: the balance of payments (ECO-021).
- Related: monetary policy transmission (ECO-019); nominal and real values (ECO-012); comparative advantage and trade (ECO-023).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Exchange-Rate Regimes and the Open Economy: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Exchange-Rate Regimes and the Open Economy — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Exchange-Rate Regimes and the Open Economy: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">An exchange-rate</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">regime determines…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">An exchange-rate</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> regime determin</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">es if the</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">nominal rate is</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">set by the…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: An</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">exchange-rate…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: An</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">exchange-rate</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">regime is a set</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">of arrangements</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">through which a…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Let E = 7.20</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">yuan per foreign…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Let E = 7.20</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">yuan per foreign</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> unit, P = 100,</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and P* = 100</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">(price indices…</text>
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
  <figcaption>Figure 2: Exchange-Rate Regimes and the Open Economy — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Exchange-Rate Regimes and the Open Economy: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Exchange-Rate Regimes and the Open Economy: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">An exchange-rate regime is</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a set of arrangements</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">through which a monetary</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">authority determines…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A fixed rate is always</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">better.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Exchange-Rate Regimes and the Open Economy — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Exchange-Rate Regimes and the Open Economy: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Exchange-Rate Regimes and the Open Economy: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">An exchange-rate</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">regime determines if…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">An exchange-rate</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">regime is a set of…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A fixed rate is always better.</text>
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
  <figcaption>Figure 4: Exchange-Rate Regimes and the Open Economy — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="p7-eco-022-title p7-eco-022-desc" viewBox="0 0 460 300" width="100%">
    <title id="p7-eco-022-title">Four real-exchange-rate cases</title>
    <desc id="p7-eco-022-desc">E=7.20, a 5% price rise, half pass-through and restoring q; teaching assumptions.</desc>
    <text x="18" y="26" fill="var(--muted)" font-size="10.5" font-family="inherit">CNY per unit of FX</text>
    <line x1="180.0" y1="44" x2="180.0" y2="258" stroke="var(--border)" stroke-width="1.2"></line>
    <g>
      <text x="18" y="76" fill="var(--text)" font-size="11.5" font-family="inherit">Initial q</text>
      <rect x="180.0" y="60" width="200.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="388.0" y="76" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">7.2</text>
    </g>
    <g>
      <text x="18" y="130" fill="var(--text)" font-size="11.5" font-family="inherit">Prices +5%</text>
      <rect x="180.0" y="114" width="190.6" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="378.6" y="130" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">6.86</text>
    </g>
    <g>
      <text x="18" y="184" fill="var(--text)" font-size="11.5" font-family="inherit">Half pass-through</text>
      <rect x="180.0" y="168" width="195.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="383.0" y="184" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">7.02</text>
    </g>
    <g>
      <text x="18" y="238" fill="var(--text)" font-size="11.5" font-family="inherit">Restore q</text>
      <rect x="180.0" y="222" width="210.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="398.0" y="238" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">7.56</text>
    </g>
    <text x="180.0" y="278" fill="var(--muted)" font-size="10" font-family="inherit" text-anchor="middle">0</text>
  </svg>
  <figcaption>Figure 5: four real-exchange-rate cases. E=7.20, a 5% price rise, half pass-through and restoring q; teaching example, not an official statistic.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-022-reer-6-en-t wbf-eco-022-reer-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-022-reer-6-en-t">Real effective exchange rate index (2010 = 100): five countries (1990–2021)</title>
<desc id="wbf-eco-022-reer-6-en-d">World Bank real effective exchange rate index (2010 = 100); complete annual observations for five countries from 1990 to 2021 (32 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,154.5 54.3,157.0 66.5,161.3 78.8,156.3 91.0,157.3 103.3,163.0 115.5,158.0 127.8,149.5 140.1,136.3 152.3,138.3 164.6,131.8 176.8,120.5 189.1,121.0 201.4,134.2 213.6,143.6 225.9,146.2 238.1,147.7 250.4,156.1 262.6,163.5 274.9,156.4 287.2,164.3 299.4,172.6 311.7,168.7 323.9,168.3 336.2,165.6 348.5,147.7 360.7,139.9 373.0,140.2 385.2,142.1 397.5,136.8 409.7,134.1 422.0,138.2"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,151.2 54.3,154.3 66.5,146.0 78.8,138.8 91.0,137.5 103.3,128.8 115.5,136.1 127.8,147.2 140.1,146.9 152.3,152.7 164.6,164.8 176.8,164.7 189.1,162.9 201.4,154.0 213.6,151.5 225.9,155.6 238.1,157.2 250.4,154.6 262.6,154.4 274.9,153.5 287.2,164.3 299.4,166.1 311.7,172.2 323.9,168.3 336.2,167.2 348.5,176.8 360.7,174.1 373.0,172.7 385.2,169.1 397.5,171.7 409.7,170.3 422.0,168.9"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,168.7 54.3,157.7 66.5,152.5 78.8,122.0 91.0,108.8 103.3,105.2 115.5,141.4 127.8,152.6 140.1,152.6 152.3,132.7 164.6,121.7 176.8,144.6 189.1,157.3 201.4,155.8 213.6,154.1 225.9,165.2 238.1,180.9 250.4,193.5 262.6,183.3 274.9,165.0 287.2,164.3 299.4,162.4 311.7,164.5 323.9,198.3 336.2,206.7 348.5,215.3 360.7,199.4 373.0,205.7 385.2,206.8 397.5,203.3 409.7,202.2 422.0,213.2"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,109.6 54.3,96.1 66.5,111.7 78.8,111.8 91.0,103.7 103.3,76.2 115.5,56.7 127.8,86.4 140.1,167.8 152.3,165.5 164.6,156.4 176.8,166.8 189.1,156.8 201.4,159.1 213.6,152.2 225.9,119.2 238.1,104.0 250.4,102.2 262.6,150.7 274.9,178.3 287.2,164.3 299.4,168.5 311.7,155.7 323.9,132.5 336.2,106.6 348.5,94.1 360.7,99.0 373.0,92.3 385.2,75.8 397.5,84.8 409.7,102.5 422.0,99.2"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,163.3 54.3,183.7 66.5,190.0 78.8,180.9 91.0,213.4 103.3,199.9 115.5,187.0 127.8,175.9 140.1,167.6 152.3,176.5 164.6,176.3 176.8,169.6 189.1,173.3 201.4,183.6 213.6,187.9 225.9,189.4 238.1,187.2 250.4,182.1 262.6,169.2 274.9,162.4 287.2,164.3 299.4,159.8 311.7,150.0 323.9,140.4 336.2,134.8 348.5,115.5 360.7,125.8 373.0,131.8 385.2,129.2 397.5,130.7 409.7,126.6 422.0,120.5"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">172.0 index (2010 = 100)</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">61.8 index (2010 = 100)</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2021</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">United States</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">Germany</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">South Korea</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">China</text>
</svg>
  <figcaption>Figure 6: Real effective exchange rate index (2010 = 100): five countries (1990–2021). Unit: index (2010 = 100); sample: 5 countries, complete annual series from 1990 to 2021, 32 annual observations (United States, Germany, Japan, South Korea, China); Source: World Bank Open Data (PX.REX.REER), see source [8]; reproducible data table: docs/data-verification/wb-eco-022-reer.csv.</figcaption>
</figure>



## Exercises

1. **Concept check.** Which regime most constrains independent monetary policy? A. Free floating; B. Soft peg; C. Hard peg; D. Floating with inflation targeting.
2. **Calculation.** If E = 6.90 yuan per foreign unit, P = 100, and P* = 100 (price indices starting at 100), what is q when P rises to 110? What E restores the original q?
3. **Conditions.** Why might a hard-peg economy fall into recession when the anchor currency raises rates?
4. Explain the causal chain between “exchange-rate regime” and “fixed exchange rate” with the article's framework, and name one observable indicator.
5. In "Exchange-Rate Regimes and the Open Economy": Change the base-case number to another value, recompute once, and explain the direction and size of the result.
6. **Figure reading.** Examine Figure 1, "the figure": explain in your own words what the two compared items or variables mean, and identify the detail most likely to be misread as causation.
7. **Transfer.** Apply the mechanism of "exchange-rate regime" from "Exchange-Rate Regimes and the Open Economy" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
8. **Source check (advanced).** In "Exchange-Rate Regimes and the Open Economy", which claim does registered core source [1] ("Principles of Economics 3e, 29.1 How the Foreign Exchange Market Works") support? State the claim and give two checks for the source's currency and definition.
9. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite: the balance of payments (ECO-021). Using the core concepts of "Exchange-Rate Regimes and the Open Economy", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
10. **Concept check.** In 2–3 sentences, explain the core concept of "Exchange-Rate Regimes and the Open Economy" and state one assumption or boundary.
11. **Condition check.** Condition 1 in the "when it applies" section of "Exchange-Rate Regimes and the Open Economy" is: The trilemma. A fixed rate, free capital movement, and independent monetary policy cannot all be fully achieved; under a hard peg, policy serves the r Explain why it is necessary and give a counterexample or consequence when it fails.

<details>
<summary>Suggested answers</summary>

**1.** C. A hard peg requires interest rates to follow the anchor, so independent monetary policy largely disappears.

**2.** `q = 6.90 × 100 / 110 ≈ 6.27` yuan per foreign unit; `E = 6.90 × 110 / 100 = 7.59` yuan per foreign unit, and at that rate `q = 7.59 × 100 / 110 = 6.90`, back to the original value.

**3.** Defending the parity requires matching the rate increase, which contracts domestic demand and rules out independent easing; if markets doubt the parity, reserve losses add pressure.

**8.** Reference answer: source [1] is OpenStax, "Principles of Economics 3e, 29.1 How the Foreign Exchange Market Works" (https://openstax.org/books/principles-economics-3e/pages/29-1-how-the-foreign-exchange-market-works, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**9.** Reference answer: Prerequisite: the balance of payments (ECO-021). In light of the article's core idea: An exchange-rate regime is a set of arrangements through which a monetary authority determines, adjusts, and intervenes in the exchange rate.  Also state the boundary or counterexample: Scope note: the definition q = E × P*/P, the capital-flow term in the "impossible trinity", the J-curve and its dependence on demand elasticities, the mechanism of a speculative attack, and… The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**10.** Reference answer: An exchange-rate regime is a set of arrangements through which a monetary authority determines, adjusts, and intervenes in the exchange rate.  Boundary or assumption: Scope note: the definition q = E × P*/P, the capital-flow term in the "impossible trinity", the J-curve and its dependence on demand elasticities, the mechanism of a speculative attack, and…

**11.** Reference answer: The trilemma. A fixed rate, free capital movement, and independent monetary policy cannot all be fully achieved; under a hard peg, policy serves the rate [2]. Explain further that when this condition fails the conclusion's scope narrows or must be restated; support it with the article's boundary example or counterexample.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-022-01"></div>

<div data-photo="PH-ECO-022-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | The foreign exchange market is where one currency is used to buy another; the exchange rate is the price of one currency in units of another; appreciation means a currency buys more of other currencies, depreciation means it buys less. |
| [2] OpenStax | Floating rates are market-determined; soft pegs let the market mostly set the rate while the central bank intervenes to prevent large swings; hard pegs fix the rate; merged currencies share monetary sovereignty; under a hard peg domestic monetary policy serves only to maintain the exchange rate. |
| [3] Bank for International Settlements | The nominal effective exchange rate is a geometric trade-weighted average of bilateral exchange rates; the real effective rate adjusts it for relative consumer prices and serves as a measure of international competitiveness. |
| [4] International Monetary Fund | The IMF 2009 revised classification groups arrangements into hard pegs, soft pegs, floating, and a residual category, with ten categories; hard pegs include an exchange arrangement with no separate legal tender and a currency board. The former means another currency is sole legal tender (subsidiary coins may be issued) or the country belongs to a currency union; the latter is a legislative commitment to exchange the domestic currency for an anchor at a fixed rate, with issuance restrictions. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Claims on other sectors of the domestic economy (% of GDP)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Real effective exchange rate index (2010 = 100)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, Open Society Foundations to Tajikistan (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, Open Society Foundations to Tajikistan (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Fixed telephone subscriptions” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Fixed broadband subscriptions” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

The bracketed numbers in the text refer to the sources below.

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "29.1 How the Foreign Exchange Market Works." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/29-1-how-the-foreign-exchange-market-works> (accessed 2026-10-30)
2. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "29.4 Exchange Rate Policies." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/29-4-exchange-rate-policies> (accessed 2026-10-30)
3. Bank for International Settlements. "Effective exchange rates." <https://data.bis.org/topics/EER> (accessed 2026-10-30)
4. Habermeier, Karl, Annamaria Kokenyne, Romain Veyrune, and Harald Anderson. "Revised System for the Classification of Exchange Rate Arrangements." IMF Working Paper 09/211, 2009. <https://www.imf.org/external/pubs/ft/wp/2009/wp09211.pdf> (accessed 2026-11-21)
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/> (accessed 2026-11-25)
7. World Bank. *Claims on other sectors of the domestic economy (% of GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FS.AST.DOMO.GD.ZS> (accessed 2026-12-19)
8. World Bank. *Real effective exchange rate index (2010 = 100) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/PX.REX.REER> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to total education, Open Society Foundations to Tajikistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.3_TJK.TOTA.AID.OPENS> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to basic education, Open Society Foundations to Tajikistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.2_TJK.BAS.AID.OPENS> (accessed 2026-12-19)
11. World Bank. *Fixed telephone subscriptions — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IT.MLT.MAIN> (accessed 2026-12-19)
12. World Bank. *Fixed broadband subscriptions — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IT.NET.BBND> (accessed 2026-12-19)
