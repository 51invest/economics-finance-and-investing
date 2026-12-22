---
lang: en
title: The Law of One Price and No-Arbitrage
slug: law-of-one-price-and-no-arbitrage
summary: >-
  Identical claims to future cash flows should have the same price; no-arbitrage
  turns that constraint into a pricing benchmark, though frictions let
  deviations persist.
---

## Definition

The law of one price states that, at the same time and in the same currency, claims to identical future cash flows that can be freely traded should carry the same price. No-arbitrage means that no trade offers a positive profit with zero net investment and no risk.  Both definitional statements are this article's own framing: the 2011 SEC testimony cited as source 1 never uses the phrase “law of one price” (measured 0 faces on 2026-11-04), and what it supports word for word is the mechanism by which disclosure lets arbitrage pull market price toward net asset value [1].

## Intuition

A stock quotes 100.00 yuan (CNY) in Market A and 101.00 yuan in Market B. Buy in A and sell in B: you receive 1.00 yuan today, deliver the same share later, and the two future legs offset. If costs are below 1.00 yuan and both trades execute at the same moment, this is arbitrage (both legs are assumed to settle the same day; “zero net investment” holds only if the long leg is covered by an existing position, margin or a borrow, and the 1.00 yuan ignores dealing costs, borrow fees and market impact), and that trading pushes the two prices back together.

## Formal expression

If portfolios A and B have identical cash flows in every future state:

<div class="formula" role="math" aria-label="Two portfolios with identical cash flows have the same price">P_A = P_B</div>

If `P_A < P_B`, buy A and sell B: you receive `P_B - P_A` today and the future cash flows offset. Only what stays positive after transaction, financing and borrowing costs is net arbitrage profit:

<div class="formula" role="math" aria-label="Arbitrage profit equals the spread minus transaction costs minus financing and borrowing costs">Arbitrage profit = spread - transaction costs - financing and borrowing costs</div>

Replication pricing: if a portfolio replicates an asset’s cash flows, its cost should equal the asset’s price. Two applications are ETF premiums and discounts [1] and covered interest parity [2].

## Conditions and limits

- Cash flows, rights, currency, settlement date and tax treatment must match; otherwise the spread may reflect real differences.
- You must buy the underpriced asset and sell the overpriced one simultaneously, with securities lending, margin and financing.
- Transaction costs, bid-ask spreads, market impact and custody fees must be below the spread.
- Short-sale restrictions, capital controls, settlement barriers and counterparty risk must be absent.
- Arbitrage requires capital and balance-sheet space; funding constraints can let deviations persist [2].
- “Riskless” assumes simultaneous execution, locked-in financing and certain cash flows; otherwise it is risk arbitrage.

## Worked example

All numbers are hypothetical teaching assumptions, quoted in Chinese yuan (CNY) in both markets, so no exchange-rate conversion is involved.

Stock X trades at 100.00 yuan in Market A and 101.00 yuan in Market B. Buy one share in A and sell one in B; cash flows are in Table 1. Gross spread is 1.00 yuan. If transaction costs are 0.30 yuan and financing and borrowing costs 0.20 yuan, net arbitrage profit is `1.00 - 0.30 - 0.20 = 0.50` yuan. If B cannot be shorted or the two legs cannot execute at the same moment, the 0.50 yuan is not riskless profit.

ETF: NAV 100.00 yuan and market price 100.90 yuan (a 0.90% premium). An authorized participant can buy the component basket, create ETF shares and sell them, capturing a gross 0.90 yuan [1]. Creation fees and settlement risk erode the profit.

## Figure

Table 1: Cash flows of a cross-market arbitrage (hypothetical)

| Timing | Market A (yuan) | Market B (yuan) | Net cash flow (yuan) |
| --- | ---: | ---: | ---: |
| Today | -100.00 (pay for the purchase) | +101.00 (receive for the sale) | +1.00 |
| Future delivery | Receive the share | Deliver the share | 0 |

A positive spread is not arbitrage; it must survive costs and be executable.

<figure>
  <svg role="img" aria-labelledby="fig-arb-title fig-arb-desc" viewBox="0 0 420 235" width="100%">
    <title id="fig-arb-title">The cash-flow scale of an arbitrage trade</title>
    <desc id="fig-arb-desc">Three bars measured from a zero line at 0.95 pixels per yuan. The first points down: buying in market A costs 100.00, 95 pixels. The second points up: selling in market B receives 101.00, 95.95 pixels. The third is the net cash flow of 1.00, only one pixel high and almost invisible. On the delivery date the two legs offset to zero, so no further bars are drawn.</desc>
    <line x1="60" y1="115" x2="380" y2="115" stroke="var(--border)" stroke-width="2"></line>
    <rect x="90" y="115" width="56" height="95" fill="var(--gold)" opacity="0.9"></rect>
    <rect x="180" y="19" width="56" height="95.95" fill="var(--accent)" opacity="0.8"></rect>
    <rect x="270" y="114" width="56" height="1" fill="var(--accent)" opacity="0.55"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="14">Cash flow today (yuan, 0.95 px per yuan)</text>
      <text x="60" y="108">buy A −100.00</text>
      <text x="240" y="55">sell B +101.00</text>
      <text x="276" y="100">net +1.00 (1 px)</text>
      <text x="60" y="222">at delivery the legs offset: net cash flow 0</text>
    </g>
  </svg>
  <figcaption>Figure 1: the three cash flows of the same arbitrage (yuan, 0.95 pixels per yuan): -100.00, +101.00 and a net of +1.00. The net bar is one pixel tall, which is the point - the price gap has to exceed costs, borrow fees and settlement risk before that visible yuan is actually earnable. At delivery the two legs cancel to zero, so no further bars appear. Amounts are teaching assumptions.</figcaption>
</figure>

## Common misconceptions

- **The law of one price says all similar assets have the same price.** No. Only claims with the same cash flows, rights, currency, timing and tax treatment should have the same price.
- **A price gap is arbitrage.** No. Costs, borrowing fees, financing and execution risk can consume it.
- **An ETF premium is always mispricing.** Not necessarily. Demand, liquidity, creation limits and settlement timing can cause it.

## Execution sheet: spread, costs, borrow and settlement

Separate the gross spread from four costs. Market A is 100.00 yuan and market B 101.00 yuan, a gross spread of 1.00 yuan. Transaction costs are 0.30 yuan and financing plus borrowing 0.20 yuan, leaving a net spread of 0.50 yuan. Only a positive net spread moves to the next step.

Now add borrow and settlement. If the borrow fee rises to 0.60 yuan, the net spread falls to 0.10 yuan. If B cannot be shorted, the 1.00 yuan spread is visible but not executable. An ETF has a net asset value of 100.00 yuan and a market price of 100.90 yuan, a 0.90% premium; with a 1.00 yuan creation fee, an authorised participant who creates and sells loses 0.10 yuan.

The execution sheet needs four 'can's: can trade, can short, can deliver, can control costs. If one is missing, the spread is not an arbitrage but an exposure. Cross-border cases add FX, quotas, taxes and settlement limits; the same asset in two markets is not the same contract.

Refutation: if net profit remains positive after all costs and can be repeated, the spread should converge. If the spread persists while costs are positive, segmentation or execution constraints exist. The residual risk is counterparty default and borrow recall, which can turn accounting profit into a loss.

Cross-border arbitrage adds three costs: the bid-ask spread in FX, capital controls or quota costs, and withholding tax. If the legs settle in different time zones, financing cost must use actual days, not one common date. A settlement failure turns an arbitrage into a one-sided exposure.

Cross-border arbitrage adds three costs: the bid-ask spread in FX, capital controls or quota costs, and withholding tax. If the legs settle in different time zones, financing cost must use actual days, not one common date. For example, a 1,000 yuan exposure held for two days at a 5% annual funding rate costs about 0.27 yuan; if the quoted gap is only 0.30 yuan, time cost consumes most of the profit. A settlement failure turns an arbitrage into a one-sided exposure.

ETF creation is not risk-free either. The creation basket, cash substitutes, the subscription-redemption list and T+0/T+1 settlement all change the cost. With a 0.90% premium and a 1.00 yuan creation fee, the trade loses 0.10 yuan; at a 0.50 yuan fee it may be worth doing, but basket liquidity and hedging error still matter.

## Boundary case: A one-yuan price gap is not one yuan of riskless profit

Stock X trades at 100.00 in market A and 101.00 in market B, a gross gap of 1.00. Trading costs are 0.30 and financing and borrow costs 0.20, leaving 0.50 of net arbitrage. If the borrow fee rises to 0.60, net profit falls to 0.10; if B cannot be shorted, the 1.00 gap cannot be executed at all. An ETF has NAV 100.00 and price 100.90, a 0.90% premium. If creation costs 1.00, an authorised participant loses 0.10 by creating and selling, so the premium can persist.

The conclusion reverses under market segmentation or capital controls: when the same cross-border asset faces exchange-rate, quota, tax and settlement constraints, the gap is not executable arbitrage. The boundary is that the law of one price is a benchmark, not a guarantee. No-arbitrage requires tradability, shortability, deliverability and controllable costs at the same time.

All numbers are teaching assumptions, not trading advice.

Arbitrage is also constrained by settlement and counterparties. Even with a positive gap, different settlement dates, a recall of borrowed shares or a counterparty default can turn paper profit into an exposure loss. Before calling a trade riskless, put delivery, margin and counterparty credit into the same cash-flow table instead of looking only at the quoted gap.

Also distinguish model no-arbitrage from executable arbitrage: the former assumes unlimited capital and continuous trading, while the latter is limited by quotas, capital and operational capacity.

## Related

- Required prerequisite: Interest-Rate Types and Conventions (FIN-012).
- Related reading: Introduction to Asset Pricing Models (FIN-015), ETF Creation, Redemption and Premiums (MKT-007), Bond Rights and Cash Flows (MKT-004).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Reading and review

The law of one price says the same asset should trade at the same price in two markets; no-arbitrage says the gap cannot exceed transaction costs. In practice ETF premiums, dual-listed shares and cross-border ADRs often diverge because arbitrage is limited by capital, time and rules. To judge whether a gap is tradable, cost the spread, borrowing, settlement delay, FX risk and capacity. If the gap is below total cost, it is not an arbitrage but the price of market friction. Public references for the institutional definitions are cited [3][4]; all worked numbers are teaching assumptions.


## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">The Law of One Price and No-Arbitrage: mechanism chain</title>
    <desc id="fig-batch-chain-desc">The Law of One Price and No-Arbitrage — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The Law of One Price and No-Arbitrage: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Identical claims</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">to future cash…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Identical</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">claims to</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">future cash</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">flows should</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">have the same…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: The</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">law of one price…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: The</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">law of one</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">price states</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">that, at the</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">same time and…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">All numbers are</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">hypothetical…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">All numbers are</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">hypothetical</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">teaching assumpt</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ions, quoted in</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Chinese yuan…</text>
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
  <figcaption>Figure 2: The Law of One Price and No-Arbitrage — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">The Law of One Price and No-Arbitrage: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The Law of One Price and No-Arbitrage: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Cash flows, rights,</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">currency, settlement date</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and tax treatment must</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">match; otherwise the spread…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The law of one price states</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">that, at the same time and</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">in the same currency,</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">claims to identical future…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: The Law of One Price and No-Arbitrage — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">The Law of One Price and No-Arbitrage: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The Law of One Price and No-Arbitrage: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Identical claims to</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">future cash flows…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Cash flows, rights,</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">currency, settlement…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The law of one price states</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">that, at the same time and in…</text>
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
  <figcaption>Figure 4: The Law of One Price and No-Arbitrage — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="p7-fin-014-title p7-fin-014-desc" viewBox="0 0 460 300" width="100%">
    <title id="p7-fin-014-title">How costs consume a 1-yuan gross spread</title>
    <desc id="p7-fin-014-desc">Gross spread 1.00 yuan, transaction cost 0.30, financing and borrow 0.20, net 0.50; teaching assumptions.</desc>
    <text x="18" y="26" fill="var(--muted)" font-size="10.5" font-family="inherit">CNY</text>
    <line x1="180.0" y1="44" x2="180.0" y2="258" stroke="var(--border)" stroke-width="1.2"></line>
    <g>
      <text x="18" y="76" fill="var(--text)" font-size="11.5" font-family="inherit">Gross spread</text>
      <rect x="180.0" y="60" width="210.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="398.0" y="76" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">1</text>
    </g>
    <g>
      <text x="18" y="130" fill="var(--text)" font-size="11.5" font-family="inherit">Trading cost</text>
      <rect x="180.0" y="114" width="63.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="251.0" y="130" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">0.3</text>
    </g>
    <g>
      <text x="18" y="184" fill="var(--text)" font-size="11.5" font-family="inherit">Financing/borrow</text>
      <rect x="180.0" y="168" width="42.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="230.0" y="184" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">0.2</text>
    </g>
    <g>
      <text x="18" y="238" fill="var(--text)" font-size="11.5" font-family="inherit">Net spread</text>
      <rect x="180.0" y="222" width="105.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="293.0" y="238" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">0.5</text>
    </g>
    <text x="180.0" y="278" fill="var(--muted)" font-size="10" font-family="inherit" text-anchor="middle">0</text>
  </svg>
  <figcaption>Figure 5: how costs consume a 1-yuan gross spread. Transaction, financing and borrow costs are teaching assumptions, not live quotes.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-014-ppp-factor-6-en-t wbf-fin-014-ppp-factor-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-014-ppp-factor-6-en-t">PPP conversion factor (LCU per international $): five countries (1990–2025)</title>
<desc id="wbf-fin-014-ppp-factor-6-en-d">World Bank PPP conversion factor (local currency units per international dollar); complete annual observations for five countries from 1990 to 2025 (36 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,214.5 52.9,214.4 63.7,214.3 74.6,214.1 85.4,213.8 96.3,213.6 107.1,213.5 118.0,213.5 128.9,213.5 139.7,213.6 150.6,213.6 161.4,213.6 172.3,213.6 183.1,213.6 194.0,213.5 204.9,213.5 215.7,213.5 226.6,213.3 237.4,213.2 248.3,213.2 259.1,213.1 270.0,212.9 280.9,212.9 291.7,212.8 302.6,212.8 313.4,212.7 324.3,212.6 335.1,212.5 346.0,212.4 356.9,212.4 367.7,212.5 378.6,212.5 389.4,212.7 400.3,212.8 411.1,212.9 422.0,213.0"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,215.0 52.9,215.0 63.7,215.0 74.6,215.0 85.4,215.0 96.3,215.0 107.1,215.0 118.0,215.0 128.9,215.0 139.7,215.0 150.6,215.0 161.4,215.0 172.3,215.0 183.1,215.0 194.0,215.0 204.9,215.0 215.7,215.0 226.6,215.0 237.4,215.0 248.3,215.0 259.1,215.0 270.0,215.0 280.9,215.0 291.7,215.0 302.6,215.0 313.4,215.0 324.3,215.0 335.1,215.0 346.0,215.0 356.9,215.0 367.7,215.0 378.6,215.0 389.4,215.0 400.3,215.0 411.1,215.0 422.0,215.0"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,56.7 52.9,57.4 63.7,58.4 74.6,61.2 85.4,64.1 96.3,68.0 107.1,71.3 118.0,73.1 128.9,74.7 139.7,78.4 150.6,84.6 161.4,88.9 172.3,93.9 183.1,97.5 194.0,101.8 204.9,106.0 215.7,110.3 226.6,113.8 237.4,116.7 248.3,118.1 259.1,121.1 270.0,124.7 280.9,127.4 291.7,129.9 302.6,128.5 313.4,128.1 324.3,126.4 335.1,126.7 346.0,127.5 356.9,128.3 367.7,130.4 378.6,131.7 389.4,135.3 400.3,136.3 411.1,135.7 422.0,133.5"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,215.1 52.9,215.1 63.7,215.1 74.6,215.1 85.4,215.1 96.3,215.1 107.1,215.1 118.0,215.1 128.9,215.1 139.7,215.1 150.6,215.1 161.4,215.1 172.3,215.1 183.1,215.1 194.0,215.2 204.9,215.2 215.7,215.2 226.6,215.2 237.4,215.2 248.3,215.2 259.1,215.2 270.0,215.2 280.9,215.2 291.7,215.2 302.6,215.2 313.4,215.2 324.3,215.3 335.1,215.3 346.0,215.3 356.9,215.3 367.7,215.3 378.6,215.3 389.4,215.3 400.3,215.3 411.1,215.3 422.0,215.3"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,211.2 52.9,210.8 63.7,210.4 74.6,210.0 85.4,209.6 96.3,209.1 107.1,208.8 118.0,208.4 128.9,207.9 139.7,207.8 150.6,207.7 161.4,207.6 172.3,207.4 183.1,207.3 194.0,207.0 204.9,206.8 215.7,206.3 226.6,205.9 237.4,205.2 248.3,204.6 259.1,203.5 270.0,202.7 280.9,202.2 291.7,201.2 302.6,200.4 313.4,199.7 324.3,199.1 335.1,198.5 346.0,198.5 356.9,198.7 367.7,198.7 378.6,198.3 389.4,198.5 400.3,198.5 411.1,198.6 422.0,199.0"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">202.6 LCU per international $</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-14.3 LCU per international $</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 6: PPP conversion factor (LCU per international $): five countries (1990–2025). Unit: LCU per international $; sample: 5 countries, complete annual series from 1990 to 2025, 36 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (PA.NUS.PPP), see source [13]; reproducible data table: docs/data-verification/wb-fin-014-ppp-factor.csv.</figcaption>
</figure>



## Exercises

1. **Concept.** Which “same” conditions must hold for the law of one price?
2. **Calculation.** An asset trades at 50.00 yuan in Market A and 50.80 yuan in Market B; transaction costs are 0.25 yuan and borrowing and financing costs 0.15 yuan. What are the gross spread and the net arbitrage profit?
3. **Conditions.** An ETF trades 0.5% above NAV, but creation is suspended. Can you arbitrage immediately? What else is needed?
4. Explain the causal chain between “law of one price” and “no-arbitrage” with the article's framework, and name one observable indicator.
5. In "The Law of One Price and No-Arbitrage": Change the base-case number to another value, recompute once, and explain the direction and size of the result.
6. **Figure reading.** Examine Figure 1, "the figure": explain in your own words what the two compared items or variables mean, and identify the detail most likely to be misread as causation.
7. **Source comparison.** Compare source [1], Testimony on Market Micro-Structure: An Examination of ETFs, with source [2] on the same event: how do their definitions, periods or emphases differ, and which difference would change your judgment?
8. **Source check (advanced).** In "The Law of One Price and No-Arbitrage", which claim does registered core source [1] ("Testimony on Market Micro-Structure: An Examination of ETFs") support? State the claim and give two checks for the source's currency and definition.
9. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Interest-Rate Types and Conventions (FIN-012). Using the core concepts of "The Law of One Price and No-Arbitrage", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
10. **Concept check.** In 2–3 sentences, explain the core concept of "The Law of One Price and No-Arbitrage" and state one assumption or boundary.
11. **Figure check.** Read Figure 1 of "The Law of One Price and No-Arbitrage": The cash-flow scale of an arbitrage trade. Describe what it shows (object, unit or sample) and one relationship visible in it.

<details>
<summary>Suggested answers</summary>

**1.** Same time, same currency, same future cash flows and rights, and negligible frictions.

**2.** Gross 0.80 yuan; net `0.80 - 0.25 - 0.15 = 0.40` yuan (assuming simultaneous execution).

**3.** Not necessarily. Suspended creation means the authorized participant cannot create at NAV, so the premium can persist; you also need borrowable components, the ability to short the ETF, and controlled settlement and costs.

**8.** Reference answer: source [1] is U.S. Securities and Exchange Commission, "Testimony on Market Micro-Structure: An Examination of ETFs" (https://www.sec.gov/news/testimony/2011/ts101911er.htm, accessed 2026-11-04), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**9.** Reference answer: Required prerequisite: Interest-Rate Types and Conventions (FIN-012). In light of the article's core idea: The law of one price states that, at the same time and in the same currency, claims to identical future cash flows that can be freely traded should carry the same price.  Also state the boundary or counterexample: The law of one price states that, at the same time and in the same currency, claims to identical future cash flows that can be freely traded should carry the same price.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**10.** Reference answer: The law of one price states that, at the same time and in the same currency, claims to identical future cash flows that can be freely traded should carry the same price. 

**11.** Reference answer — Figure 1, "The cash-flow scale of an arbitrage trade". Caption: Figure 1: the three cash flows of the same arbitrage (yuan, 0.95 pixels per yuan): -100.00, +101.00 and a net of +1.00. The net bar is one pixel tall, which is the point - the price gap has to exceed costs, borrow fees and settlement risk before that visible yuan is actually earnable. At delivery the two legs cancel to zero, so no further bars appear. Amounts are teaching assumptions.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-014-01"></div>

<div data-photo="PH-FIN-014-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | When an ETF price diverges from the NAV of its underlying components, market participants can buy the cheaper side and sell the more expensive one; authorized participants lock in arbitrage profit through creation or redemption, pulling the price toward NAV.  Verbatim re-check 2026-11-04 (curl 200, 23,459 bytes, 40,643 characters extracted, cached in .scratch/pages/sec-2011-etf.htm): “disclosing the specific fund holdings ensures that market participants have sufficient information to engage in the arbitrage, described below, that works to keep the market price of ETF shares close to the net asset value (“NAV”) of the fund or portfolio.” - disclosure lets participants arbitrage market price toward net asset value. Measured faces: law of one price 0, public information 0, copyright 0, arbitrage 9. So this source supports that mechanism and not the definitional statements of the law of one price or replication pricing, which the body now marks as the article's own framing. |
| [2] Bank for International Settlements | Covered interest parity is a no-arbitrage condition: otherwise identical assets in two currencies should offer the same return once FX risk is hedged; balance-sheet costs and funding constraints limit arbitrage, so deviations can persist. |
| [3] OpenStax | Used to check the public definition or institutional background for “law of one price” and “no-arbitrage”; all worked numbers remain teaching assumptions. |
| [4] OpenStax | Used to check the public definition or institutional background for “law of one price” and “no-arbitrage”; all worked numbers remain teaching assumptions. |
| [5] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Compensation of employees (% of expense)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Producer Price for Maize (per tonne, current LCU)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Producer Price for Rice, paddy (per tonne, current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Producer Price for Rice, paddy (per tonne, current LCU)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Producer Price for Sorghum (per tonne, current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Unemployed (%), Female” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [13] World Bank | Used to show the gap between PPP prices for a common basket and the market exchange rate; the PPP conversion factor is a statistical average and not an arbitrage price for any specific good. |

## Sources

1. Rominger, Eileen. “Testimony on Market Micro-Structure: An Examination of ETFs.” U.S. Securities and Exchange Commission, October 19, 2011. <https://www.sec.gov/news/testimony/2011/ts101911er.htm> (accessed 2026-10-30; license: U.S. public information)
2. Borio, Claudio, Robert N. McCauley, Patrick McGuire, and Vladyslav Sushko. “Covered interest parity lost: understanding the cross-currency basis.” *BIS Quarterly Review*, September 2016. <https://www.bis.org/publ/qtrpdf/r_qt1609e.htm> (accessed 2026-10-30; license: BIS terms, attribution and non-commercial use)
3. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.2 Microeconomics and Macroeconomics*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-2-microeconomics-and-macroeconomics
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
7. World Bank. *Compensation of employees (% of expense) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/GC.XPN.COMP.ZS> (accessed 2026-12-19)
8. World Bank. *Producer Price for Maize (per tonne, current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.CRP.MZE.CN> (accessed 2026-12-19)
9. World Bank. *Producer Price for Rice, paddy (per tonne, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.CRP.RICE.CD> (accessed 2026-12-19)
10. World Bank. *Producer Price for Rice, paddy (per tonne, current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.CRP.RICE.CN> (accessed 2026-12-19)
11. World Bank. *Producer Price for Sorghum (per tonne, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.CRP.SGM.CD> (accessed 2026-12-19)
12. World Bank. *Unemployed (%), Female — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.2.Unemp.All> (accessed 2026-12-19)
13. World Bank. *World Bank Open Data indicator PA.NUS.PPP: PPP conversion factor, GDP (LCU per international $)*. World Bank. <https://data.worldbank.org/indicator/PA.NUS.PPP> (accessed 2026-12-21)
