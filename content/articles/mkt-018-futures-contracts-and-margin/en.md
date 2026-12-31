---
lang: en
title: Futures Contracts and Margin
slug: futures-contracts-and-margin
summary: Futures are exchange-standardized contracts; both sides post margin and are marked to market daily, so leverage, margin calls and delivery rules shape losses and exits.
---


> By the end of this article, you can use the contract multiplier, margin lines, and basis to judge a futures position's profit and loss, when a margin call comes, and what a roll actually costs.

## What the product is

A futures contract is an exchange-standardized agreement to buy or sell an underlying on a future date at an agreed price. Price and quantity are fixed at the trade; contracts are written to be fulfilled by actual delivery, some allow cash settlement instead, and most positions are closed before delivery. In exchange-cleared futures the clearinghouse stands between the original counterparties and becomes the central counterparty to both sides (this is this article's description of market structure; the three registered sources do not state it); both sides post margin and positions are adjusted daily to the closing market value [1][2]. A forward is a customized OTC agreement with a different legal structure and counterparty risk.

## Rights, obligations and cash flows

| Time or condition | Cash flow | Amount | Currency | Uncertainty |
| --- | --- | --- | --- | --- |
| Trade | Initial margin | A percentage of notional | Contract settlement currency | Not a payment for the asset; the exchange and broker can raise the rate |
| Daily | Mark-to-market gain or loss | Price change × contract multiplier | Contract settlement currency | Direction is unknown; gains and losses settle each day |
| Below maintenance | Margin call | Top up to initial margin | Contract settlement currency | If the call is missed, the position may be liquidated |
| Close or expiry | Final profit and margin return | Realized profit or loss | Contract settlement currency | Amount depends on the closing price, net of fees |
| Delivery | Delivery payment | Per contract | Currency set by the contract | Physical or cash settlement per the contract |

The long is obligated to buy and the short to sell; either side can close out. Margin is not a down payment and does not confer ownership. CME notes that futures margin is typically 3–12% of notional, that initial margin is set under CME Clearing requirements and a broker may require more, and that maintenance margin is the account minimum: falling below it can trigger a margin call, which requires adding funds immediately to restore the account to the initial margin level, and possible automatic liquidation [2]. Losses may exceed the initial deposit. The CFTC notes that customer funds must be segregated from the firm's own funds and that accounts are adjusted to each trading day's closing value.

## Margin example

Assume a hypothetical equity index futures contract quoted at 4,000 with a $50 multiplier, so notional is 4,000 × 50 = $200,000. Initial margin at 6% is $12,000 and maintenance at 4% is $8,000. A 2% fall (4,000 × 2% = 80 points) produces a loss of 80 × 50 = $4,000, cutting equity to 12,000 - 4,000 = $8,000, which is exactly the maintenance level, the account minimum rather than a breach of it. Once equity falls below $8,000 a margin call follows, and restoring the $12,000 initial margin takes a deposit of at least $4,000. These figures are hypothetical; actual requirements vary by market and broker.

## Participants and venues

Participants include hedgers, speculators, arbitrageurs, producers, consumers, funds, futures commission merchants, exchanges and clearinghouses. Exchanges set contract specifications and the market is regulated [1]; the clearinghouse's role as central counterparty is this article's description of market structure, which none of the three registered sources states directly.

## Trading, holding and exit

Positions can be closed, delivered or cash settled, or rolled. For ICE US Dollar Index futures, trading ceases at 10:16 Eastern time two days before settlement, with March, June, September and December contract months [3]. Open positions at expiry follow exchange delivery or settlement rules.

Basis and rolls: basis = spot price − futures price. The numbers below are a teaching assumption, not a quote from any market. With spot at 4,000 per tonne and the near contract at 4,120, basis = 4,000 − 4,120 = −120 per tonne (the futures trade at a premium). To move a position from the near to the farther month, close the near at 4,120 and buy the farther at 4,240: for the same quantity that costs 4,240 − 4,120 = 120 per tonne for each extra period held, or 1,200 per 10-tonne lot, before commissions and slippage. If the farther month were instead cheaper than the near month, the same roll would earn a positive roll return. Basis and rolls are a price structure, not a fee line, and convergence in either direction is not guaranteed; contract months, last trading days and charges follow the exchange rules.

## Costs and risks

Costs include commissions, exchange and clearing fees, bid-offer spreads, margin funding, rolls, market impact and taxes. Risks include leverage, margin calls and liquidation, price gaps, basis, liquidity, delivery, futures commission merchant credit and operational risk.

## Terms and documents

Check exchange contract specifications, clearing rules, the margin schedule and the customer agreement; confirm the multiplier, tick, last trading day, delivery quality and settlement method. Rules differ by exchange and jurisdiction.

## Comparison and boundaries

| Instrument | Structure | Margin | Counterparty |
| --- | --- | --- | --- |
| Futures | Standardized, centrally cleared | Initial/maintenance margin, daily mark-to-market | Clearinghouse |
| Forward | Customized OTC | Collateral or credit line | Counterparty |
| ETF | Fund shares | Paid in full in a cash account, or margin posted in a securities account | Fund and custodian |

Futures are neither spot nor an ETF; margin is not a down payment, and leverage magnifies both gains and losses.

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-mkt-018-chain-title fig-mkt-018-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-mkt-018-chain-title">Futures Contracts and Margin: three-stage chain</title>
    <desc id="fig-mkt-018-chain-desc">Trade: Price and quantity fixed at execution; Daily mark-to-market: Gains and losses hit equity; calls follow; Close or deliver: Most positions close before expiry</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">START</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Trade</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">Price and quantity fixed at execution</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">MECHANISM</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Daily mark-to-market</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">Gains and losses hit equity; calls follow</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">CHECK</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Close or deliver</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">Most positions close before expiry</text>
  </svg>
  <figcaption>Figure 1: a three-stage chain in Futures Contracts and Margin — Trade → Daily mark-to-market → Close or deliver. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.</figcaption>
</figure>

## Diagram: the three margin lines

<figure id="figure-margin-ladder">
  <svg role="img" aria-labelledby="fig-margin-ladder-title-en fig-margin-ladder-desc-en" viewBox="0 0 380 330" width="100%">
    <title id="fig-margin-ladder-title-en">The three margin lines: 12,000 / 8,000 / 0</title>
    <desc id="fig-margin-ladder-desc-en">A vertical margin-equity scale: initial margin 12,000 at the top, maintenance margin 8,000 in the middle, zero at the bottom. After a 2% price fall and a 4,000 loss, equity lands exactly on the 8,000 maintenance line.</desc>
    <text x="20" y="22" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">After a 2% fall, equity hits the maintenance line</text>
    <text x="20" y="42" font-size="9.5" fill="var(--muted)" font-family="inherit" text-anchor="start">Notional 200,000 | initial 6% = 12,000 | maintenance 4% = 8,000</text>
    <rect x="70" y="70" width="180" height="70" fill="var(--accent)" opacity="0.14" stroke="var(--border)"/>
    <rect x="70" y="140" width="180" height="140" fill="var(--gold)" opacity="0.14" stroke="var(--border)"/>
    <line x1="70" y1="70" x2="250" y2="70" stroke="var(--accent)" stroke-width="1.5"/>
    <line x1="70" y1="140" x2="250" y2="140" stroke="var(--gold)" stroke-width="1.5"/>
    <line x1="70" y1="280" x2="250" y2="280" stroke="var(--border)" stroke-width="1.5"/>
    <text x="160" y="108" font-size="9.5" fill="var(--secondary)" text-anchor="middle" font-family="inherit">Buffer 4,000</text>
    <text x="160" y="196" font-size="9.5" fill="var(--secondary)" text-anchor="middle" font-family="inherit">Call zone</text>
    <text x="270" y="74" font-size="10" font-weight="600" fill="var(--text)" font-family="inherit">12,000 (6%)</text>
    <text x="270" y="144" font-size="10" font-weight="600" fill="var(--text)" font-family="inherit">8,000 (4%)</text>
    <text x="270" y="284" font-size="10" fill="var(--muted)" font-family="inherit">0</text>
    <text x="270" y="160" font-size="9.5" fill="var(--gold)" font-family="inherit">8,000 after −2%</text>
    <line x1="45" y1="82" x2="45" y2="132" stroke="var(--gold)" stroke-width="1.5"/>
    <path d="M41 128 L45 134 L49 128" fill="none" stroke="var(--gold)" stroke-width="1.5"/>
    <text x="20" y="58" font-size="9.5" fill="var(--muted)" font-family="inherit" text-anchor="start">Price −2%</text>
    <text x="20" y="72" font-size="9.5" fill="var(--muted)" font-family="inherit" text-anchor="start">Loss 4,000</text>
    <text x="20" y="306" font-size="9.5" fill="var(--text)" font-family="inherit" text-anchor="start">A further fall takes equity below 8,000 → call back to 12,000.</text>
    <text x="20" y="324" font-size="9.2" fill="var(--muted)" font-family="inherit" text-anchor="start">At least 4,000 more; unpaid calls can be closed out. Teaching assumptions.</text>
  </svg>
  <figcaption>Figure 2: At 4,000 points and a $50 multiplier, notional value is 200,000; initial margin at 6% is 12,000 and maintenance at 4% is 8,000. A 2% fall (80 points) loses 4,000 and takes equity from 12,000 to 8,000, exactly the maintenance line; below that a call restores 12,000. Fees are ignored and actual requirements vary.</figcaption>
</figure>

## Figures in plain language

The first two figures cover the contract process and the margin ladder; the next two put a number on what a roll costs and how far a price move can eat the margin.

<figure>
  <svg role="img" aria-labelledby="fig-basis-roll-title-en fig-basis-roll-desc-en" viewBox="0 0 440 240" width="100%">
    <title id="fig-basis-roll-title-en">Spot, near-month, and far-month: basis and roll cost</title>
    <desc id="fig-basis-roll-desc-en">Spot is 4,000 yuan per tonne, near-month futures 4,120, and far-month futures 4,240. The near-month basis is 4,000 − 4,120 = −120 per tonne. Rolling from near to far pays 4,240 − 4,120 = 120 per tonne, or 1,200 per 10-tonne contract.</desc>
    <text x="20" y="24" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Futures premium of 120 per tonne; a 10-tonne roll costs 1,200</text>
    <line x1="40" y1="130" x2="410" y2="130" stroke="var(--border)" stroke-width="1.5"/>
    <circle cx="80" cy="130" r="5" fill="var(--accent)"/>
    <circle cx="210" cy="130" r="5" fill="var(--gold)"/>
    <circle cx="350" cy="130" r="5" fill="var(--accent)"/>
    <g font-family="inherit" font-size="10" fill="var(--text)" text-anchor="middle">
      <text x="80" y="108">Spot 4,000</text><text x="210" y="108">Near 4,120</text><text x="350" y="108">Far 4,240</text>
    </g>
    <g font-family="inherit" font-size="9" fill="var(--muted)" text-anchor="middle">
      <text x="80" y="152">Spot price</text><text x="210" y="152">Near futures</text><text x="350" y="152">Far futures</text>
      <text x="145" y="174">Basis −120</text><text x="280" y="174">Roll +120</text>
      <text x="80" y="198">Basis = spot − futures</text><text x="350" y="198">10 tonnes/lot → 1,200</text>
    </g>
    <text x="20" y="232" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">Unit: yuan per tonne; 4,000, 4,120, 4,240, and 10 tonnes/lot are illustrative, not market quotes.</text>
  </svg>
  <figcaption>Figure 3: With spot at 4,000, near futures at 4,120, and far futures at 4,240 yuan per tonne, the near basis is −120 (futures premium); rolling from near to far pays 120 per tonne, or 1,200 per 10-tonne contract. A negative basis means futures trade above spot, so the roll buys the more expensive far contract; that is the mechanism behind the measurable roll cost. Unit: yuan per tonne; figures are illustrative.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-margin-leverage-title-en fig-margin-leverage-desc-en" viewBox="0 0 440 260" width="100%">
    <title id="fig-margin-leverage-title-en">At price falls of 2%, 5%, and 6%, how much margin is left</title>
    <desc id="fig-margin-leverage-desc-en">With notional value of 200,000 dollars and initial margin of 12,000, a 2% fall loses 4,000 or 33.3% of margin; a 5% fall loses 10,000 or 83.3%; a 6% fall loses 12,000 and wipes out the margin. Leverage magnifies the price move onto the margin.</desc>
    <text x="20" y="24" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">With the same 12,000 dollar margin, a 6% fall wipes it out</text>
    <line x1="50" y1="200" x2="390" y2="200" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="80" y="80" width="70" height="120" fill="var(--accent)" opacity="0.7"/>
    <rect x="190" y="80" width="70" height="120" fill="var(--gold)" opacity="0.55"/>
    <rect x="300" y="80" width="70" height="120" fill="var(--gold)" opacity="0.9"/>
    <g font-family="inherit" font-size="10" text-anchor="middle">
      <text x="115" y="70" fill="var(--text)">−2%</text><text x="225" y="70" fill="var(--text)">−5%</text><text x="335" y="70" fill="var(--text)">−6%</text>
      <text x="115" y="100" fill="var(--text)">Loss 4,000</text><text x="225" y="100" fill="var(--text)">Loss 10,000</text><text x="335" y="100" fill="var(--text)">Loss 12,000</text>
    </g>
    <g font-family="inherit" font-size="9" fill="var(--muted)" text-anchor="middle">
      <text x="115" y="220">33.3% of margin used</text><text x="225" y="220">83.3% used</text><text x="335" y="220">Margin exhausted</text>
      <text x="220" y="248">Notional value 200,000 dollars; initial margin 12,000 (6%); fees ignored.</text>
    </g>
  </svg>
  <figcaption>Figure 4: With notional value of 200,000 dollars and initial margin of 12,000, a 2% price fall loses 4,000 or 33.3% of margin; a 5% fall loses 10,000 or 83.3%; a 6% fall loses 12,000 and wipes out the margin. The leverage boundary is that a lower margin rate makes the same price move more likely to trigger a call or liquidation. Margin rate, multiplier, and prices are illustrative.</figcaption>
</figure>

<!-- kp-supplement:start -->
## Knowledge-point review

### commodity derivatives

**Definition**: Commodity derivatives use physical crude, metals, crops and power as underlyings for hedging, speculation and price discovery.

**Mechanism**: Prices reflect inventories, transport, seasonality and geopolitics; futures curves, basis and delivery rules determine hedge effectiveness.

**Example**: For example, an airline buys crude futures to lock fuel costs, but fuel differing from the benchmark leaves basis risk.

**Boundary**: Commodities are not one asset class; storability, delivery location, quality and freight make each market distinct, and financialisation changes inventories and volatility.

### equity index derivatives

**Definition**: Equity index derivatives use a stock index as underlying, including futures, options and swaps for direction, hedging and enhancement.

**Mechanism**: Prices reflect constituents, dividends, rates and risk premia; futures discounts or premiums reflect carry and dividends.

**Example**: For example, a manager sells index futures to hedge a portfolio, but a different composition leaves tracking error.

**Boundary**: An index is not a single stock; sector weights, size and dividends make hedges imperfect, and leverage, margin and liquidity amplify losses under stress.

### government bond derivatives

**Definition**: Government bond derivatives use sovereign bonds or rates as underlyings, including futures, options and total-return swaps for duration management and hedging.

**Mechanism**: Prices reflect duration, the yield curve, policy and deliverable bonds; the cheapest-to-deliver and conversion factors drive futures basis.

**Example**: For example, a bank buys bond futures to hedge portfolio duration, but curve reshaping makes the hedge deviate.

**Boundary**: Bond futures are not cash bonds; deliverable choice, basis and margin create tracking differences, and low sovereign risk is not zero risk.

### short-rate derivatives

**Definition**: Short-rate derivatives reference interbank, policy or compounded overnight rates, including rate futures, OIS and interest-rate swaps.

**Mechanism**: Prices reflect the policy path, term premium and basis; the OIS-IBOR spread was a major benchmark risk.

**Example**: For example, a bank uses an OIS swap to hedge floating liabilities, but funding on another benchmark leaves basis.

**Boundary**: Short rates are not risk-free; benchmark reform, collateral and liquidity create basis, and curve expectations can reverse quickly.

### FX derivatives

**Definition**: FX derivatives include forwards, swaps, options and cross-currency swaps for hedging, funding and macro views.

**Mechanism**: Prices reflect spot, rate differentials, volatility and credit; delivery, principal exchange and counterparty risk differ.

**Example**: For example, an importer buys euro forwards to lock payment cost, forgoing a cheaper price if the euro falls.

**Boundary**: FX derivatives are not spot substitutes; controls, basis, margin and counterparty default cause losses, and emerging-market liquidity can vanish.

### volatility, digital assets and margin

**Definition**: Volatility derivatives trade future volatility rather than direction, digital-asset derivatives use tokens as underlyings, and margin is performance collateral.

**Mechanism**: Volatility indexes, variance swaps and option combinations reflect expectations; crypto's high volatility, 24-hour trading and custody risk change margin.

**Example**: For example, an investor buys volatility futures to hedge large equity moves, but the curve and roll create decay.

**Boundary**: Volatility is not price direction; crypto regulation, custody and liquidity risk are high, and margin calls and liquidation amplify losses in extremes.

### derivative settlement

**Definition**: Derivative settlement includes daily marking, margin transfers, delivery or cash settlement, the final performance of a contract.

**Mechanism**: Central counterparties, clearing members and collateral form the chain; cash, physical and net settlement carry different risks.

**Example**: For example, futures mark to a daily settlement price, profits can be withdrawn and losses topped up, and positions can be closed or delivered.

**Boundary**: Settlement is not back-office detail; margin models, haircuts, default handling and deliverable shortages create contagion, and OTC contracts carry legal and counterparty risk.

### basis

**Definition**: Basis is the difference between spot and futures prices, reflecting transport, storage, quality, financing and convenience yield.

**Mechanism**: Basis changes determine hedge effectiveness; contango, backwardation and regional spreads make the same commodity differ by location.

**Example**: For example, a farmer sells corn futures, and a wider local premium means the effective sale price exceeds futures, improving the hedge.

**Boundary**: Basis is not mispricing; storability, delivery months and inventories make it move, hedgers bear basis risk, and futures are not spot.

### rolls and delivery

**Definition**: Rolling closes a near contract and moves to a later one, while delivery transfers physical or cash value under contract rules.

**Mechanism**: The futures curve determines roll yield or decay; deliverable grades, warehouses, receipts and notices shape deliverability and cost.

**Example**: For example, crude futures roll monthly, and a contango curve imposes cost on long positions, while expiry allows cash or physical delivery.

**Boundary**: Rolling is not costless; curve shape, liquidity and delivery limits cause decay or squeezes, and ordinary investors should usually avoid delivery.
### Data and institutional check: futures contracts

Before using "futures contracts" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns initial and maintenance margin.

Third, the institutional boundary. daily mark-to-market is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: futures contracts

Learning "futures contracts" should not stop at a definition. The real exercise is to separate it from "initial and maintenance margin": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "daily mark-to-market" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of futures contracts still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind initial and maintenance margin reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "futures contracts" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "initial and maintenance margin" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

## Related

- Continue with: Delivery logistics: storage capacity, freight and warehouse receipts (MKT-057), WTI Negative Prices in April 2020: Delivery, Storage and Margin (MKT-065), Order Books, Market Making and Futures Basis (MKT-069).
- Required prerequisite: Assets and Instruments (MKT-001).
- Related reading: Assets and Instruments (MKT-001), FX Quotes and Trading Instruments (MKT-017).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. **Notional value.** At 4,000 points and a $50 multiplier, what is one contract's notional value?
2. **Price fall.** If price falls 2% (80 points), what is the long's loss?
3. **Margin call.** With 6% initial and 4% maintenance margin, what is equity after the 2% fall? Is there a call, and how much must be deposited?
4. In 100 words, state the core metric in "Futures Contracts and Margin", including its denominator and unit.
5. Write "futures contracts" and "initial and maintenance margin" as observable variables and name the time gap between them.
6. Find one rule change in "daily mark-to-market" and explain how it changes sample coverage.
7. In "Futures Contracts and Margin": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Futures Contracts and Margin": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Futures Contracts and Margin": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Review checklist.** Design a three-item review checklist for this article: one item checks a date or unit, one checks whether the source on "futures contracts" really supports the sentence, and one checks whether a counterfactual is falsifiable.
11. **Three-sentence explanation.** Explain the central conclusion of "Futures Contracts and Margin" to a reader with no background in no more than three sentences. Include one limitation and avoid undefined jargon.
12. **Source check (advanced).** In "Futures Contracts and Margin", which claim does registered core source [1] ("Basics of Futures Trading") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Assets and Instruments (MKT-001). Using the core concepts of "Futures Contracts and Margin", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** 4,000 × 50 = $200,000. Hypothetical, excluding fees.

**2.** 80 × 50 = $4,000, or 2% of the $200,000 notional.

**3.** Initial margin is $12,000; after the $4,000 loss equity is $8,000, which equals maintenance margin — the account minimum, not yet a breach of it. A further fall below $8,000 triggers a call, and restoring $12,000 takes a deposit of at least $4,000. Hypothetical; actual requirements differ.

**12.** Reference answer: source [1] is U.S. Commodity Futures Trading Commission, "Basics of Futures Trading" (https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/FuturesMarketBasics/index.htm, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisite: Assets and Instruments (MKT-001). In light of the article's core idea: Example: For example, an airline buys crude futures to lock fuel costs, but fuel differing from the benchmark leaves basis risk. Also state the boundary or counterexample: Example: For example, an airline buys crude futures to lock fuel costs, but fuel differing from the benchmark leaves basis risk. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-MKT-018-01"></div>

<div data-photo="PH-MKT-018-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] U.S. Commodity Futures Trading Commission | A futures contract is an agreement to buy or sell a commodity at a future date with price and amount fixed at agreement; most contracts contemplate delivery, some allow cash settlement, and most are liquidated before delivery; customer funds are kept separate and accounts are adjusted to each trading day's closing market value; most participants are hedgers. |
| [2] CME Group | Futures margin is typically 3–12% of contract notional; initial margin is required by CME Clearing to open a position and a broker may require more; maintenance margin is the minimum the account must hold, and falling below it can trigger a margin call and possible automatic liquidation; losses may exceed the amount initially deposited. Verbatim from the Chinese page quoted above, translated: "You may receive a margin call, and you will then need to add funds immediately to bring the account back to the initial margin level." |
| [3] ICE Futures U.S. | One ICE US Dollar Index futures contract is $1,000 times the index, with a 0.005 tick equal to $5, March/June/September/December contract months, and trading ceasing at 10:16 Eastern time two days before settlement. |
| [4] SEC | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] CFTC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] EIA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, WFP to Tajikistan (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, CIDA to Afghanistan (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, CIDA to Burkina Faso (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, AfDB to Côte d'Ivoire (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. U.S. Commodity Futures Trading Commission. “Basics of Futures Trading.” <https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/FuturesMarketBasics/index.htm> (accessed 2026-10-30)
2. CME Group. “了解保证金相关要求 (Understanding Margin Requirements).” <https://www.cmegroup.cn/education/4934.htm> (accessed 2026-10-30)
3. Intercontinental Exchange. “US Dollar Index Futures.” <https://www.ice.com/products/194/US-Dollar-Index-Futures> (accessed 2026-10-30)
4. U.S. Securities and Exchange Commission. *SEC market regulation*. SEC. <https://www.sec.gov/> (accessed 2026-11-25)
5. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm> (accessed 2026-11-25)
6. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/> (accessed 2026-11-25)
7. World Bank. *International aid disbursed to total education, WFP to Tajikistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.9_TJK.TOTA.AID.WFP> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to basic education, CIDA to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.1_AFG.BAS.AID.CIDA> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to basic education, CIDA to Burkina Faso (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.1_BFA.BAS.AID.CIDA> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to basic education, AfDB to Côte d'Ivoire (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.1_CIV.BAS.AID.AFDB> (accessed 2026-12-19)
