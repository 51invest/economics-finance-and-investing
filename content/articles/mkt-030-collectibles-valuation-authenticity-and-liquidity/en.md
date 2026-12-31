---
lang: en
title: 'Collectibles: Valuation, Authenticity and Liquidity'
slug: collectibles-valuation-authenticity-and-liquidity
summary: >-
  Collectible prices reflect scarcity, provenance and demand, but authenticity,
  transaction costs and exit liquidity determine what a buyer actually gets.
---


## Definition

A collectible is a non-productive asset: it pays no interest or operating cash flow, and holding it costs storage, insurance and authentication. Its price reflects scarcity, provenance, condition, the artist's reputation and buyers' identity demand. A **provenance chain** is the verifiable record from creation through first sale, exhibition, auction and current ownership; **liquidity** is the ability to sell near appraised value within a reasonable time. An auction record is one transaction, not a standing bid.

## Intuition

Think of a collectible as a room with one door: the buyer pays to enter, pays again to leave, and pays storage, insurance and authentication every year in between. A gallery label is an entry price, not the price in hand; an auction hammer is a reference before exit, not what the seller receives. What determines profit is total acquisition cost, cash outflows while holding and net proceeds at exit. 

## Mechanism

Valuation usually starts from comparable sales: same artist, period, size and condition, then adjusts for date, condition, provenance and buyer's premium. Authenticity risk lowers the price because the buyer bears failed authentication and resale risk. Liquidity discounts are larger for obscure artists, oversized works and items subject to export permits. Legal rights are separate: buying a painting does not transfer copyright, which may remain with the artist or heirs; patents, trademarks and physical title are also distinct [2][3]. Anti-money-laundering rules require auction houses and dealers to identify clients and source of funds [1].

## Worked example

Suppose a work hammers at CNY 1.0 million, buyer's premium is 20%, seller's commission is 10%, and storage plus insurance costs 1% of value per year for five years. The buyer pays CNY 1.2 million; holding cost is about CNY 50,000 (simplified on the hammer price); on sale the seller receives CNY 900,000, or CNY 850,000 after holding cost. Even with an unchanged hammer price, the buyer loses CNY 350,000. The hammer must rise about 41% to break even (CNY 1.2 million to CNY 1.7 million, then less 10% commission and CNY 50,000 cost). This is a teaching assumption and excludes tax, FX and financing.

## Second worked example: authenticity probability and expected value

Suppose two visually identical works; the market values a confirmed genuine piece at CNY 2 million. Work A has a complete provenance chain and consistent authentication, so buyers assign a 98% chance it is genuine; work B lacks early records and buyers assign only 80%. If a forgery is worth zero, A's expected value is CNY 1.96 million and B's is CNY 1.60 million. Even at a CNY 1.70 million hammer, B may be expensive on an expected-value basis. In practice a forgery may retain decorative value or a partial refund, but the logic holds: authenticity uncertainty must be discounted with probabilities and downside value, not waved away with 'clean provenance'. If authentication and re-examination cost CNY 30,000, B's acceptable price falls by another CNY 30,000. These are teaching assumptions.

## Formal expression

The expected value of a collectible can be written as `EV = p × V_genuine + (1 − p) × V_salvage − C_verify`, where `p` is the probability of authenticity, `V_genuine` is genuine market value, `V_salvage` is the fake or salvage value, and `C_verify` is verification cost. The liquidity discount can be written as `(P_market − P_quick) / P_market`, where `P_quick` is the quick-sale price.

## Boundary and common mistakes

First, scarcity is not investability: supply may be fixed while demand disappears, and liquidity can be scarcer than supply. Second, an auction estimate is not a guaranteed price; the result also depends on the bidders present and the mood. Third, clean provenance does not prove authenticity; authentication opinions can have conflicts and errors. Fourth, copyright, title, exhibition rights and export permits are separate, and cross-border deals face source-country law. Fifth, when adding collectibles to a portfolio, treat storage, insurance, authentication and time-to-exit as costs, not footnotes.

## Failure modes

The first failure is treating an auction record as an index. A single work's price depends on size, condition, provenance, the bidder pool and the mood of the day; it cannot represent the whole market like an equity index. The second is treating 'clean provenance' as 'proven genuine': provenance proves a chain of transfers, not authorship, and authenticators can have conflicts. The third is ignoring exit friction: oversized works, export licences, stolen-art registries and copyright disputes all lengthen time-to-sale while storage and insurance keep burning cash. The fourth is confusing physical title with copyright: buying the object does not grant reproduction, exhibition or derivative rights. 

## Three checks

First, ask what the price in hand is: hammer plus buyer's premium, tax, shipping and authentication is the acquisition cost. Second, ask how much cash the position burns each year: storage, insurance, maintenance and financing belong in the holding period. Third, ask who the next buyer is and how long a sale takes: the buyer pool, export limits and copyright status must support your intended exit. Each answer should be a number or a range; 'long-term bullish' does not cover a collectible's illiquidity.

## Adjacent concepts and a counterexample

Collectibles are often called 'real assets' or 'alternatives', but their key differences from property and equities are cash flow and valuation frequency. Property has rent and equities have dividends; a collectible has only holding costs and an exit price. Property can be appraised frequently from comparables; a collectible may have no public sale for years. A counterexample is 'an auction record is the market price': if the record came from a sale with only two bidders and undisclosed buyer's premium, tax and financing, it cannot be used directly for another work. Another is 'scarcity preserves value': scarcity constrains supply, not demand; if the next generation's taste or compliance preferences change, supply stays fixed while demand disappears and the price still falls. When comparing a collectible with a financial asset, list liquidity discount, authentication risk and holding cost separately.

## Scope and limits

This collectible valuation framework applies to categories with traceable sales, authenticatable works and identifiable buyer pools. If a work lacks catalogued provenance, has a broken ownership chain, or trades mainly privately, comparable sales and liquidity discounts are hard to estimate. It does not apply to collateral lending valuations or to objects that cannot be legally traded. Check authenticity and title first, then recompute with at least three comparables and holding costs; the top price at one auction is not the market price for the whole category.

### Decision sheet: Authenticity and provenance, Comparable sales and condition and Liquidity, costs and legal rights on one table

This trade sheet starts with who pays whom, and when. For “Collectibles: Valuation, Authenticity and Liquidity”, put “Authenticity and provenance”, “Comparable sales and condition” and “Liquidity, costs and legal rights” into the price, cost and contract columns. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion.

First, the quote convention for Authenticity and provenance: yuan per tonne, yuan per barrel, per cent or basis points? Tax inclusive or exclusive, spot or futures, which delivery month? “treating correlation as causation” often comes from a mismatch between quote units and contract units. Convert to one unit before comparing spreads.

Next, the relationship between Comparable sales and condition and Liquidity, costs and legal rights: raw material, freight, processing fee, margin and basis move in some order, then change a cash flow. Every link needs a time and a place; “costs rose” is not a mechanism.

MKT-030: Then, the worked example: copy the quote unit, contract unit, commissions, margin and delivery cost into one table, convert to a common unit and recompute, then change one parameter to see whether the spread flips. A paper spread is not an executable profit; if grade, warehouse or timing does not match, a wide spread may still be untradable.

MKT-030: Finally, the refutation: if the basis widens, the deliverable grade does not match, margin requirements rise or warehouse capacity is tight, does the advantage of Authenticity and provenance disappear? Write the no-trade conditions, not only the direction.

MKT-030: Bring contract rules back. Multiplier, tick, price limits, delivery unit and last trading day all change profit and loss; different months of the same commodity also differ in liquidity and basis. Do not apply the front-month price to a distant contract without adjustment.

MKT-030: If only one line can survive, keep the execution condition for Liquidity, costs and legal rights: at which price, in which contract, after which costs, the trade is still positive. Compress the rest, but not this line; it separates a trade plan from a market comment.

MKT-030: This sheet is not a one-off exercise. Whenever a new number appears, return to the Authenticity and provenance or Liquidity, costs and legal rights cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

MKT-030: When archiving the sheet for “Collectibles: Valuation, Authenticity and Liquidity”, write the Authenticity and provenance and Liquidity, costs and legal rights headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

MKT-030: How to use the source: see the full citation at the end of the article. It supports the contract rule or cost convention, not a trading recommendation. Cite author, title, year and access date in full, and do not treat a teaching quote as a live market price.

## Related

- Continue with: Collectibles Price Index: Repeat Transactions, Survivorship Bias, and Authenticity (MKT-064), Art and Collectibles Pricing: Auction Records, Transaction Costs and Price Indices (MKT-097), Wine, Watches and Scarcity Assets: Storage, Authenticity and Liquidity Discounts (MKT-098).
- MKT-028 Collectibles and Other Alternatives: adjacent main article; read it before this supplement.
- MKT-021 Real Estate and REITs: adjacent main article; read it before this supplement.
- MKT-022 Private Equity, Private Credit and Hedge Funds: adjacent main article; read it before this supplement.
- MKT-009 Comparing Ways to Hold Gold: adjacent main article; read it before this supplement.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Source note

This article uses FATF, WIPO, USPTO to check definitions, institutions or measurement conventions; the exact terms, numbers and dates follow the sources [1][2][3].

The first mistake is looking only at the auction hammer price and ignoring buyer’s premium, seller’s commission, insurance and shipping; net proceeds can be far below the headline. The second is treating “a certificate exists” as “it must be genuine” and ignoring conflicts of interest and forgery. The third is ignoring liquidity: a 1 million valuation is not 1 million of cash within a reasonable holding period.

## Figures in plain language

The four figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Collectibles: Valuation, Authenticity and Liquidity: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Collectibles: Valuation, Authenticity and Liquidity — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Collectibles: Valuation, Authenticity and Liquidity: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Collectible</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">prices reflect…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Collectible</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">prices reflect</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">scarcity,</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">provenance and</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">demand, but…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: A</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">collectible is a…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: A</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">collectible is</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a non-productive</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> asset: it pays</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">no interest or…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose a work</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">hammers at CNY…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose a work</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">hammers at CNY</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">1.0 million,</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">buyer's premium</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">is 20%, seller's…</text>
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
  <figcaption>Figure 1: Collectibles: Valuation, Authenticity and Liquidity — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Collectibles: Valuation, Authenticity and Liquidity: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Collectibles: Valuation, Authenticity and Liquidity: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, scarcity is not</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">investability: supply may</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">be fixed while demand</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">disappears, and liquidity…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, scarcity is not</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">investability: supply may</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">be fixed while demand</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">disappears, and liquidity…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 2: Collectibles: Valuation, Authenticity and Liquidity — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Collectibles: Valuation, Authenticity and Liquidity: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Collectibles: Valuation, Authenticity and Liquidity: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Collectible prices</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">reflect scarcity…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, scarcity is</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">not investability…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, scarcity is not</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">investability: supply may be…</text>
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
  <figcaption>Figure 3: Collectibles: Valuation, Authenticity and Liquidity — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-030-collectibles-valuation-authenticity-and-liquidity-example-title fig-030-collectibles-valuation-authenticity-and-liquidity-example-desc" viewBox="0 0 460 290" width="100%">
    <title id="fig-030-collectibles-valuation-authenticity-and-liquidity-example-title">Three-row worked example: Collectibles: hammer price, all-in cost and exit</title>
    <desc id="fig-030-collectibles-valuation-authenticity-and-liquidity-example-desc">Reading path: three rows give the key number, unit and worked-example condition; not market data.</desc>
    <text x="16" y="24" font-size="12.2" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Three-row worked example</text>
    <text x="16" y="40" font-size="9.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Units as labelled; sample is the article’s teaching assumption</text>
    <line x1="12" y1="48" x2="448" y2="48" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="12" y="58" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="76" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Hammer price</text>
      <text x="448" y="80" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">1.0m CNY</text>
      <text x="24" y="96" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">Auction sale price</text>
    </g>
    <g>
      <rect x="12" y="128" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="146" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Buyer all-in</text>
      <text x="448" y="150" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">1.2m CNY</text>
      <text x="24" y="166" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">Includes 20% buyer premium</text>
    </g>
    <g>
      <rect x="12" y="198" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="216" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Net proceeds after five years</text>
      <text x="448" y="220" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">850k CNY</text>
      <text x="24" y="236" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">900k sale minus 50k carry</text>
    </g>
    <line x1="12" y1="266" x2="448" y2="266" stroke="var(--border)" stroke-width="1"/>
    <text x="16" y="280" font-size="8.8" fill="var(--muted)" font-family="inherit" text-anchor="start">A relationship illustration only; not a forecast or investment advice</text>
  </svg>
  <figcaption>Figure 4：The hammer price is not the net proceeds; exit costs matter。Units as labelled; sample is the article’s teaching assumption, not market or statistical data; it only illustrates the quantitative relationship.</figcaption>
</figure>

## Exercises

1. **Concept check:** Concept check: why is a rising auction price not a collectible's annual return?
2. **Calculation:** Calculation: hammer price CNY 1.0 million, 10% buyer's and seller's commission, CNY 30,000 storage and insurance over three years, ignoring tax and financing. What hammer price is roughly needed to break even?
3. **Boundary:** Boundary: which rights do not automatically travel with the physical object after purchase?
4. In 100 words, state the core metric in "Collectible Valuation: Authenticity, Provenance and Liquidity", including its denominator and unit.
5. Write "Authenticity and provenance" and "Comparable sales and condition" as observable variables and name the time gap between them.
6. Find one rule change in "Liquidity, costs and legal rights" and explain how it changes sample coverage.
7. In "Collectibles: Valuation, Authenticity and Liquidity": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Collectibles: Valuation, Authenticity and Liquidity": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Collectibles: Valuation, Authenticity and Liquidity": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Transfer.** Apply the mechanism of "Authenticity and provenance" from "Collectibles: Valuation, Authenticity and Liquidity" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
11. **Counterfactual arithmetic.** Choose one key parameter in "Collectibles: Valuation, Authenticity and Liquidity", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
12. **Source check (advanced).** In "Collectibles: Valuation, Authenticity and Liquidity", which claim does registered core source [1] ("Money Laundering and Terrorist Financing in the Art and Antiquities Market") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: MKT-028 Collectibles and Other Alternatives: adjacent main article; read it before this supplement. Using the core concepts of "Collectibles: Valuation, Authenticity and Liquidity", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** An auction price is one transaction and excludes buyer's premium, seller's commission, storage, insurance, authentication and tax; different works are not directly comparable.

**2.** The buyer pays CNY 1.1 million; net sale proceeds must be CNY 1.13 million including CNY 30,000 holding cost, so the hammer must be about CNY 1.256 million (1.13/0.9).

**3.** Copyright, trademarks, patents, exhibition licences and export permits are separate and do not automatically follow physical title.

**12.** Reference answer: source [1] is FATF, "Money Laundering and Terrorist Financing in the Art and Antiquities Market" (https://www.fatf-gafi.org/en/publications/Methodsandtrends/Money-Laundering-Terrorist-Financing-Art-Antiquities-Market.html, accessed 2026-11-21), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: MKT-028 Collectibles and Other Alternatives: adjacent main article; read it before this supplement. In light of the article's core idea: A collectible is a non-productive asset: it pays no interest or operating cash flow, and holding it costs storage, insurance and authentication.  Also state the boundary or counterexample: A collectible is a non-productive asset: it pays no interest or operating cash flow, and holding it costs storage, insurance and authentication.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-MKT-030-01"></div>

<div data-photo="PH-MKT-030-02"></div>

<div data-photo="PH-MKT-030-03"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] FATF | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Collectibles: Valuation, Authenticity and Liquidity"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [2] WIPO | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Collectibles: Valuation, Authenticity and Liquidity"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [3] USPTO | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Collectibles: Valuation, Authenticity and Liquidity"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [4] SEC | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] CFTC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] EIA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, CIDA to Vietnam (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, Denmark to Zambia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, Sida to Afghanistan (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, Japan Government to Ethiopia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Financial Action Task Force. *Money Laundering and Terrorist Financing in the Art and Antiquities Market*. FATF. © FATF/OECD; linked summary only. <https://www.fatf-gafi.org/en/publications/Methodsandtrends/Money-Laundering-Terrorist-Financing-Art-Antiquities-Market.html> (accessed 2026-11-21)
2. World Intellectual Property Organization. *Frequently Asked Questions: Copyright*. WIPO. © WIPO; linked summary only. <https://www.wipo.int/en/web/copyright/faq-copyright> (accessed 2026-11-21)
3. U.S. Patent and Trademark Office. *Managing a patent: Nature of rights*. USPTO. U.S. Government work (public domain), 17 U.S.C. §105. <https://www.uspto.gov/patents/basics/manage> (accessed 2026-11-21)
4. U.S. Securities and Exchange Commission. *SEC market regulation*. SEC. <https://www.sec.gov/> (accessed 2026-11-25)
5. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm> (accessed 2026-11-25)
6. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/> (accessed 2026-11-25)
7. World Bank. *International aid disbursed to basic education, CIDA to Vietnam (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.1_VNM.BAS.AID.CIDA> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to basic education, Denmark to Zambia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.1_ZMB.BAS.AID.DNK> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to basic education, Sida to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.10_AFG.BAS.AID.SIDA> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to basic education, Japan Government to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.10_ETH.BAS.AID.JPN> (accessed 2026-12-19)
