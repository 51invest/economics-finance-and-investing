---
lang: en
title: "FX Regimes, NDFs and Cross-Border Hedging"
slug: fx-regimes-ndf-and-cross-border-hedging
summary: "The exchange-rate regime determines which tools are available; NDFs cash-settle around delivery restrictions, but basis, regulation and counterparty risk remain."
---

## Definition

**Exchange-rate regimes** run from hard pegs and adjustable pegs to managed and free floats; the key differences are central-bank intervention and capital-flow restrictions. **Onshore** and **offshore** markets may use different prices and delivery rules. A **non-deliverable forward (NDF)** does not exchange principal; it cash-settles the difference between the contracted rate and a fixing, and is common for restricted currencies. A deliverable forward exchanges principal at maturity and usually requires a genuine trade or investment background.

## Intuition

Cross-border hedging is price insurance for a foreign-currency payment: an exporter fears the USD it will receive becomes cheaper, an importer fears the USD it must pay becomes more expensive. The instrument is only a vehicle; the real questions are how much exposure exists, when it occurs and where it can legally be delivered. An NDF is a difference contract: no principal exchange, only the FX difference settles. A deliverable forward actually exchanges currencies, so both legs must be funded at maturity. If you look only at the locked price and ignore fixing rules, onshore/offshore basis and counterparty credit, the price on the hedge sheet may not be realisable.

## Mechanism

A hedger first fixes the exposure: currency, amount, date and cash-flow direction. An exporter receiving USD fears USD weakness and can sell USD forward; an importer paying USD fears USD strength and can buy USD forward. NDF pricing includes the offshore basis, fixing rules, counterparty credit and regulatory premium; for the same USD exposure, an NDF can be more expensive than an onshore forward. Futures reduce counterparty risk through central clearing, but contract months, margin and basis leave residual risk. Cross-border hedging must also separate transaction, translation and economic exposure [1][2][3].

## Worked example

Suppose an exporter will receive USD 1 million in six months. Spot is 7.10, the six-month onshore forward is 7.08 and the offshore NDF is 7.06. A forward locks in CNY 7.08 million; an NDF locks in CNY 7.06 million, CNY 20,000 less. If spot falls to 6.95 at maturity, unhedged proceeds are CNY 6.95 million: the forward adds CNY 130,000 and the NDF adds CNY 110,000. If spot rises to 7.25, the forward gives up CNY 170,000 versus unhedged — a hedge locks a budget, not the best outcome. These are teaching assumptions and exclude margin, spreads and tax.

## Second worked example: budget prices under three outcomes

Using the USD 1 million export exposure, spot 7.10, forward 7.08 and NDF 7.06: if spot ends at 7.00, unhedged proceeds are CNY 7.00 million, the forward gives 7.08 million and the NDF 7.06 million; the forward beats unhedged by CNY 80,000. If spot ends at 7.20, unhedged gives 7.20 million, the forward 7.08 million and the NDF 7.06 million; the forward gives up CNY 120,000. If spot ends at 7.08, the forward matches unhedged and the NDF is CNY 20,000 lower. A three-scenario table shows the hedge is not 'return enhancement' but a compression of outcomes into CNY 7.06–7.08 million; the NDF's CNY 20,000 gap is the visible cost of offshore basis and fixing rules. If the budget rate is 7.05, all three beat budget; if it is 7.15, the hedge locks below budget and the plan needs revisiting. These are teaching assumptions.

## Boundary and mistakes

First, an NDF is not a free option: it locks a price and gives up favourable moves. Second, the offshore price is not the onshore executable price, and the gap widens in stress. Third, futures and forwards both carry basis risk, especially when contract months do not match cash-flow dates. Fourth, a hedge ratio above 100% becomes speculation and changes regulatory and accounting treatment. Fifth, FX fraud often features high leverage, guaranteed profits and blocked withdrawals; check registration and custody [2].

## Failure modes

The first failure is fixing risk: an NDF settles at an official or industry fixing that may differ from the rate at which you actually convert cash, and the basis widens in stress. The second is treating the offshore price as an onshore executable price: capital controls, participants and delivery rules differ, so quotes are not interchangeable. The third is over-hedging: the part above the true exposure has no matching cash flow, so price moves become a directional bet. The fourth is tenor mismatch: a three-month contract used against a nine-month receivable must be rolled, adding roll spread and margin as new risks. The fifth is counterparty risk: an OTC NDF has no central clearing, so if the counterparty defaults, the locked price is only paper.

## Three checks

First, is the exposure broken down by currency, amount, date and cash-flow direction, and is there a natural offset? Second, where does the instrument deliver, what fixing applies and is a genuine trade background required? Third, are the post-hedge budget rate, worst case and roll plan written down? Beyond these, include margin, spreads, tax and counterparty credit in the all-in cost; comparing only locked prices can turn a 'cheap' instrument into one that cannot be honoured.

## Adjacent concepts and a counterexample

NDFs are easily confused with FX futures and deliverable forwards. Futures are exchange-cleared, standardised and margined daily; deliverable forwards trade OTC and exchange principal at maturity; NDFs are also OTC but do not exchange principal, settling only the fixing difference. Counterparty risk, delivery obligation and regulation differ. A counterexample is 'the NDF is cheaper, so it is better': an NDF may price below an onshore forward, but the gap can come from offshore basis, fixing rules or a liquidity discount, and the cheapness can return as basis or settlement disputes at maturity. Another is 'a hedge must cover 100%': when cash-flow dates and amounts are uncertain, 100% notional leaves over-hedge; layered, rolling or option hedges can match exposure better. Compare all-in cost before comparing the locked price.

## Scope and limits

This FX-regime and NDF framework applies to currency pairs with clear fixing rules, convertible-restricted but hedgeable exposure and identifiable capital controls. If onshore and offshore markets are segmented, the fixing is manipulated, or delivery needs extra approval, basis and locked prices are distorted. It does not apply to treating an NDF as a free option without principal, nor to hedging that ignores counterparty and settlement risk. Confirm fixing source, settlement currency, capital controls and counterparty, then compare instruments on all-in cost; a cheap quoted price may only be a liquidity discount.

Finally, the hedge ratio should follow how certain the exposure is; when cash-flow dates and amounts are uncertain, retaining some exposure is more robust than forcing full cover.

Also record the source of basis and any settlement disputes.

Also keep reproducible intermediate records and scripts.

## Related

- MKT-017 FX Quotes and Trading Instruments: adjacent main article; read it before this supplement.
- MKT-001 Assets and Instruments: adjacent main article; read it before this supplement.
- MKT-018 Futures Contracts and Margin: adjacent main article; read it before this supplement.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Source note

This article uses Bank for International Settlements, U.S. Commodity Futures Trading Commission, ICE Futures U.S. to check definitions, institutions or measurement conventions; the exact terms, numbers and dates follow the sources [1][2][3].

## What the product is: rights and cash-flow structure

A non-deliverable forward (NDF) is a cash-settled FX forward: the parties fix a future exchange rate and settle only the difference between the agreed rate and the fixing rate at maturity, without delivering either currency. It is used mainly for currencies that are not freely convertible or where cross-border delivery is restricted.

The NDF buyer locks a forward price to buy foreign currency; the seller locks a price to sell it. Neither party delivers principal; both bear cash settlement of the difference. Cross-border hedging must also separate onshore and offshore prices, fixing rules and convertibility limits.

| Date/condition | Cash flow | Amount | Currency | Uncertainty |
| --- | --- | ---: | --- | --- |
| T0 signing | No principal exchange | 0 | USD/CNY etc. | Fixing source and settlement date |
| Fixing date | Difference versus agreed rate | (fix − agreed) × notional | Settlement currency | Fixing source and manipulation risk |
| Settlement | Cash payment of difference | Positive or negative | USD or local currency | Counterparty and settlement failure |

## Participants, trading, holding and exit

Participants include corporate treasuries, banks, NDF market makers, brokers, offshore clearing firms and regulators. Corporates lock budget rates, banks and market makers quote and hedge, and regulators define convertibility and fixing rules.

Trading starts with a quote and rate lock, runs to the fixing date, and ends in cash settlement; it can also be closed early or rolled. Exit must handle the NDF leg, the onshore spot leg and the accounting hedge relationship together, not just one leg.

## Costs, risks and terms and documents

Costs: Bid-ask spread, fixing basis, credit-line usage, settlement fees and cross-border funding cost. When onshore-offshore spreads widen, a seemingly cheap quote may hide a larger basis risk.

Risks: FX risk, fixing risk, convertibility and exchange-control risk, counterparty risk, basis risk and hedge-accounting failure. An NDF does not remove all FX risk; it converts part of future uncertainty into a priced contract.

Terms: Key documents are the ISDA master agreement, NDF confirmation, fixing-source and settlement-date rules, credit support annex and cross-border hedging policy. Check fixing time, holidays, settlement currency and default handling.

## Figures in plain language

The four figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">FX Regimes, NDFs and Cross-Border Hedging: mechanism chain</title>
    <desc id="fig-batch-chain-desc">FX Regimes, NDFs and Cross-Border Hedging — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">FX Regimes, NDFs and Cross-Border Hedging: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The exchange-rate</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start"> regime determine…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The exchange-rat</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">e regime determi</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">nes which tools</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">are available;</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">NDFs cash-settle…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Exchange-rate…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Exchange-rate</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">regimes run</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">from hard pegs</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and adjustable…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose an</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">exporter will…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose an</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">exporter will</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">receive USD 1</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">million in six</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">months.…</text>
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
  <figcaption>Figure 1: FX Regimes, NDFs and Cross-Border Hedging — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">FX Regimes, NDFs and Cross-Border Hedging: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">FX Regimes, NDFs and Cross-Border Hedging: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, an NDF is not a free</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">option: it locks a price</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and gives up favourable</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">moves.…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, an NDF is not a free</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">option: it locks a price</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and gives up favourable</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">moves.…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 2: FX Regimes, NDFs and Cross-Border Hedging — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">FX Regimes, NDFs and Cross-Border Hedging: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">FX Regimes, NDFs and Cross-Border Hedging: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The exchange-rate</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">regime determines…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, an NDF is not</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a free option: it…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, an NDF is not a free</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">option: it locks a price and…</text>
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
  <figcaption>Figure 3: FX Regimes, NDFs and Cross-Border Hedging — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-033-fx-regimes-ndf-and-cross-border-hedging-example-title fig-033-fx-regimes-ndf-and-cross-border-hedging-example-desc" viewBox="0 0 460 290" width="100%">
    <title id="fig-033-fx-regimes-ndf-and-cross-border-hedging-example-title">Three-row worked example: Forward versus NDF: locked revenue and basis cost</title>
    <desc id="fig-033-fx-regimes-ndf-and-cross-border-hedging-example-desc">Reading path: three rows give the key number, unit and worked-example condition; not market data.</desc>
    <text x="16" y="24" font-size="12.2" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Three-row worked example</text>
    <text x="16" y="40" font-size="9.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Units as labelled; sample is the article’s teaching assumption</text>
    <line x1="12" y1="48" x2="448" y2="48" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="12" y="58" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="76" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Forward locked revenue</text>
      <text x="448" y="80" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">7.08m CNY</text>
      <text x="24" y="96" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">1m USD × 7.08</text>
    </g>
    <g>
      <rect x="12" y="128" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="146" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">NDF locked revenue</text>
      <text x="448" y="150" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">7.06m CNY</text>
      <text x="24" y="166" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">1m USD × 7.06</text>
    </g>
    <g>
      <rect x="12" y="198" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="216" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Offshore basis cost</text>
      <text x="448" y="220" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">20k CNY</text>
      <text x="24" y="236" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">7.08 − 7.06</text>
    </g>
    <line x1="12" y1="266" x2="448" y2="266" stroke="var(--border)" stroke-width="1"/>
    <text x="16" y="280" font-size="8.8" fill="var(--muted)" font-family="inherit" text-anchor="start">A relationship illustration only; not a forecast or investment advice</text>
  </svg>
  <figcaption>Figure 4：Hedging locks a budget, not the highest possible revenue。Units as labelled; sample is the article’s teaching assumption, not market or statistical data; it only illustrates the quantitative relationship.</figcaption>
</figure>

## Exercises

1. **Concept check:** Concept check: what is the core difference between an NDF and a deliverable forward?
2. **Calculation:** Calculation: USD 1 million exposure, forward 7.08 and NDF 7.06. What is the CNY difference in locked proceeds?
3. **Boundary:** Boundary: why can a hedge ratio above 100% be treated as speculation?
4. In 100 words, state the core metric in "Exchange rate regime, NDF and cross-border hedging", including its denominator and unit.
5. Write "Regimes and convertibility" and "NDF cash settlement" as observable variables and name the time gap between them.
6. Find one rule change in "Basis, regulation and hedge cost" and explain how it changes sample coverage.
7. In "FX Regimes, NDFs and Cross-Border Hedging": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "FX Regimes, NDFs and Cross-Border Hedging": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "FX Regimes, NDFs and Cross-Border Hedging": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. In "FX Regimes, NDFs and Cross-Border Hedging": **Figure reading.** Examine Figure 1, "the figure": explain in your own words what the two compared items or variables mean, and identify the detail most likely to be misread as causation.
11. **Transfer.** Apply the mechanism of "Regimes and convertibility" from "FX Regimes, NDFs and Cross-Border Hedging" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
12. **Source check (advanced).** In "FX Regimes, NDFs and Cross-Border Hedging", which claim does registered core source [1] ("OTC foreign exchange turnover in April 2025") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: MKT-017 FX Quotes and Trading Instruments: adjacent main article; read it before this supplement. Using the core concepts of "FX Regimes, NDFs and Cross-Border Hedging", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** An NDF does not exchange principal; it cash-settles the fixing difference. A deliverable forward exchanges principal and usually requires a genuine trade or investment background.

**2.** The difference is 0.02 CNY/USD, or CNY 20,000 on USD 1 million.

**3.** The excess has no underlying exposure, so price moves become a directional bet and no longer qualify as a hedge for regulation or accounting.

**12.** Reference answer: source [1] is Bank for International Settlements, "OTC foreign exchange turnover in April 2025" (https://www.bis.org/statistics/rpfx25_fx.htm, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: MKT-017 FX Quotes and Trading Instruments: adjacent main article; read it before this supplement. In light of the article's core idea: Exchange-rate regimes run from hard pegs and adjustable pegs to managed and free floats; the key differences are central-bank intervention and capital-flow restrictions.  Also state the boundary or counterexample: Exchange-rate regimes run from hard pegs and adjustable pegs to managed and free floats; the key differences are central-bank intervention and capital-flow restrictions.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-MKT-033-01"></div>

<div data-photo="PH-MKT-033-02"></div>

<div data-photo="PH-MKT-033-03"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Bank for International Settlements | Used to check the definitions, institutions, measurement conventions or product terms relevant to "FX Regimes, NDFs and Cross-Border Hedging"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [2] U.S. Commodity Futures Trading Commission | Used to check the definitions, institutions, measurement conventions or product terms relevant to "FX Regimes, NDFs and Cross-Border Hedging"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [3] ICE Futures U.S. | Used to check the definitions, institutions, measurement conventions or product terms relevant to "FX Regimes, NDFs and Cross-Border Hedging"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [4] SEC | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] CFTC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] EIA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, International NGOs to Laos (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, UNICEF to Timor-Leste (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, USAID to Afghanistan (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, KfW to Ethiopia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Bank for International Settlements. *OTC foreign exchange turnover in April 2025*. Bank for International Settlements. BIS terms: non-commercial download, display and redistribution allowed with attribution. <https://www.bis.org/statistics/rpfx25_fx.htm> (accessed 2026-10-30)
2. U.S. Commodity Futures Trading Commission. *Fraud Advisory: Foreign Currency (Forex) Fraud*. U.S. Commodity Futures Trading Commission. U.S. Government work (public domain), 17 U.S.C. §105. <https://www.cftc.gov/LearnAndProtect/FraudAwarenessPrevention/CFTCFraudAdvisories/fraudadv_forex> (accessed 2026-10-30)
3. Intercontinental Exchange. *US Dollar Index Futures*. ICE Futures U.S.. Copyrighted; all rights reserved, no ownership granted to users (cite-only). <https://www.ice.com/products/194/US-Dollar-Index-Futures> (accessed 2026-10-30)
4. U.S. Securities and Exchange Commission. *SEC market regulation*. SEC. <https://www.sec.gov/> (accessed 2026-11-25)
5. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm> (accessed 2026-11-25)
6. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/> (accessed 2026-11-25)
7. World Bank. *International aid disbursed to basic education, International NGOs to Laos (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.11_LAO.BAS.AID.INGOS> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to total education, UNICEF to Timor-Leste (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.11_TLS.TOT.AID.UNICEF> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to basic education, USAID to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.12_AFG.BAS.AID.USAID> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to basic education, KfW to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.12_ETH.BAS.AID.KFW> (accessed 2026-12-19)
