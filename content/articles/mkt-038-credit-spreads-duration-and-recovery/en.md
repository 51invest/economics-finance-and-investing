---
lang: en
title: "Credit Spreads, Duration and Recovery"
slug: credit-spreads-duration-and-recovery
summary: "Credit bonds yield more than risk-free rates to compensate default, uncertain recovery, liquidity and terms; duration amplifies rate and spread moves."
---

## Definition

A **credit spread** is a credit bond's yield to maturity minus the risk-free rate of the same maturity, usually decomposed into expected default loss, liquidity premium, tax and term compensation. **Modified duration** measures the percentage price fall for a one-percentage-point rise in yield; **convexity** describes the curvature of the price-yield curve, so duration understates the price recovery for large moves. **Recovery** is what creditors actually recover after default, depending on collateral, seniority and insolvency process.

## Intuition

A credit spread is a risk surcharge on a loan: lending to a company requires compensation beyond the risk-free rate for default probability, uncertain recovery, illiquidity and tax. Duration is price sensitivity to rate changes: for the same spread move, longer duration means a larger price fall. Recovery is what a bond returns if the issuer fails: secured, senior debt with realisable assets recovers more; unsecured, subordinated debt with hard-to-sell assets recovers less. Separating spread, duration and recovery shows whether a credit bond's yield compensates risk or undercompensates it.

## Mechanism

If the one-year default probability is p and loss given default is LGD, expected credit loss is about p × LGD; the spread must at least cover that plus liquidity, tax and risk premia. Deterioration raises spreads and lowers expected recovery at the same time, so price can fall before default. Higher rates hit long-duration bonds harder; wider credit spreads compress prices even if risk-free rates are unchanged. Seniority determines recovery: secured, senior, subordinated and equity absorb losses in order. Covenants such as cross-default, change of control and put rights change cash-flow timing [1][2][3].

## Worked example

Suppose a five-year bond pays a 5% coupon, has a CNY 100 face value and trades at 95, for a yield to maturity near 6.2%; the five-year government yield is 4.0%, so the credit spread is about 220 bp. If the annual default probability is 2% and LGD is 60%, expected loss is about 1.2%, leaving roughly 100 bp for liquidity and risk premium. With modified duration 4.5, a 100 bp rise in the risk-free rate cuts the price about 4.5%, from 95 to 90.7; another 100 bp spread widening cuts it about 4.5% again. If recovery is 40%, creditors recover CNY 40 per CNY 100 and lose CNY 60. These are teaching assumptions and exclude tax and accrued interest.

## Second worked example: spread widening and expected loss

Suppose a five-year bond has CNY 100 face value, a 5% coupon, a 7% yield to maturity and modified duration of about 4.3. If the credit spread widens 100 basis points while the risk-free rate is unchanged, the price falls about 4.3%, from around CNY 100 to about CNY 95.7. If the issuer's five-year default probability is 20% and recovery after default is 40%, the loss given default is 60%, so expected credit loss = 20% × 60% = CNY 12 per CNY 100 of face value. Spread over five years, that is about CNY 2.4 a year, or a 2.4% spread needed to cover expected loss; if the current spread is only 1.5%, it does not cover expected loss, let alone the risk premium and liquidity compensation. These are teaching assumptions; in practice use risk-neutral or conditional historical probabilities.

## Boundary and mistakes

First, coupon is not safe income: price falls and default losses can exceed years of coupon. Second, a wide spread is not automatically cheap; it may reflect worse default probability or recovery. Third, duration assumes unchanged cash flows; callable, floating and amortising bonds have different duration. Fourth, recovery is an outcome after default, not a guarantee of today's price. Fifth, a credit rating is an opinion, not a precise default probability, and can lag.

## Failure modes

The first failure is treating spread as default probability: spread also contains liquidity, tax, call features and risk premium, so the same spread can map to very different loss distributions. The second is looking only at yield, not duration: a 50bp widening costs 1% on a two-year duration bond and 4% on an eight-year bond — four times the risk. The third is assuming a fixed recovery rate: recovery depends on collateral, seniority, jurisdiction and liquidation time, and falling asset prices in stress lower recovery too. The fourth is ignoring callability: when rates fall, the issuer may redeem early, leaving the investor with principal but no high coupon. The fifth is treating a historical average spread as the future centre; credit cycles and monetary policy shift the distribution.

## Three checks

First, how much of the spread is expected loss, and how much is risk premium and liquidity compensation? Second, do duration and convexity match your holding period, and what is the loss if spreads widen 100bp? Third, what is the recovery path after default: do collateral, seniority, jurisdiction and liquidation time support your recovery assumption? These three determine whether you are buying 'high yield' or 'underpriced high risk'.

## Adjacent concepts and a counterexample

Credit spread is easily confused with yield to maturity and default probability. Yield to maturity discounts all cash flows and contains the risk-free rate, credit spread, liquidity premium and tax; the credit spread is only the credit-related part; default probability is the chance of issuer failure and is not the spread. A counterexample is 'a wide spread is value': a wide spread may compensate higher expected loss, or simply poor liquidity, weak covenants or tax disadvantage; if expected loss exceeds the spread, the price can still be rich. Another is 'short duration is safe': shorter duration lowers rate risk, but spread widening, default gaps and lower recovery still hurt, and tail risk in low-rated short bonds can exceed that of long high-rated bonds. Decompose spread into expected loss, risk premium and liquidity compensation, then check duration and recovery.

## Scope and limits

This credit-spread framework applies to credit bonds with public quotes, identifiable issuers and seniority, and estimable recovery. If the bond is illiquid, terms include complex guarantees, or issuer information is opaque, spread is dominated by liquidity premium and accounting. It does not apply to reading spread width as default probability, nor to cross-bond comparisons that ignore duration and tax. Decompose spread, then check duration and recovery, and recompute under default, downgrade and liquidity scenarios; a single spread is not a complete price.

Finally, cross-currency credit bonds also need a consistent FX-hedge basis.

## Default, restructuring and recovery path

Default is an event, restructuring is a process, and recovery is an outcome; they are not interchangeable. Default can be non-payment, bankruptcy, cross-default or a distressed exchange. Restructuring can cut principal (a haircut), extend maturity, reduce coupon, convert debt to equity or exchange old bonds for new ones. For bondholders, the economic loss depends on the present value of the restructured cash flows, not on the label “default” [4].

Mechanically, restructuring replaces old cash flows with new ones and discounts them at a market yield. If face value falls from 100 to 70, coupon from 5% to 3%, and maturity is extended by three years, the face-value haircut is 30%, but the true loss also depends on the new coupon, maturity, security and discount rate; if the new bond trades below par, the holder may also recognise an immediate market loss. Collective action clauses (CACs) let a qualified majority bind a minority to the restructuring terms, reducing holdout risk, but thresholds differ by jurisdiction and bond terms [4].

Example: a 100-face bond defaults and recovers 40, a loss of 60. If the restructuring is “30% principal haircut + three-year extension + 3% coupon”, the holder receives 70 of new principal and a lower coupon. The face recovery is 70%, but at an 8% discount rate the present value may be only a little above 60, so economic recovery is below the face number. Teaching assumptions.

Boundary: default is not zero recovery, and restructuring is not always default; a distressed exchange may or may not be treated as a default by rating agencies. Sovereign debt has no unified bankruptcy procedure, so restructuring depends on negotiation and contract terms [4]; corporate bankruptcy has a statutory priority waterfall, but recovery still depends on collateral, jurisdiction and liquidation time. Do not treat “restructuring completed” as “principal safe”, or “no default” as “no loss”.

## Related

- Continue with: Credit Spreads and Default Recovery: Expected Loss, Liquidity Premia and the Cycle (MKT-080).
- MKT-004 Bond Rights and Cash Flows: adjacent main article; read it before this supplement.
- FIN-009 The Time Value of Money: adjacent main article; read it before this supplement.
- FIN-011 Present Value and Discounted Cash Flows: adjacent main article; read it before this supplement.
- MKT-001 Assets and Instruments: adjacent main article; read it before this supplement.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Source note

This article uses FINRA, TreasuryDirect, TreasuryDirect to check definitions, institutions or measurement conventions; the exact terms, numbers and dates follow the sources [1][2][3].

## What the product is: rights and cash-flow structure

A credit bond’s price can be decomposed into the risk-free rate, credit spread, liquidity and terms: the credit spread is the extra compensation for bearing default and recovery uncertainty. Duration measures the first-order price sensitivity to rates, and recovery determines what is left after default.

Bondholders have the right to coupons and principal, and participate in priority claims on default; issuers have options to call, refinance and restructure. CDS buyers receive protection on a credit event.

| Date/condition | Cash flow | Amount | Currency | Uncertainty |
| --- | --- | ---: | --- | --- |
| Buy | Pay bond price | − clean price − accrued interest | CNY | Spread and liquidity |
| Hold | Receive coupons | + coupon | CNY | Issuer default and early call |
| Default or maturity | Recovery or principal repayment | recovery × face value | CNY | Recovery and priority |

## Participants, trading, holding and exit

Participants include issuers, bond investors, dealers, rating agencies, custodians, CDS counterparties and clearing houses. Dealers make markets, rating agencies opine, custodians hold bonds, and the CDS market offers another credit exposure.

Credit bonds trade as cash bonds, repo collateral, CDS or fund shares. Holding requires watching coupons, spreads, duration and credit events; exit can be a sale, holding to maturity or hedging, and default leads to restructuring or liquidation.

## Costs, risks and terms and documents

Costs: Bid-ask spread, commissions, repo funding, custody, rating fees, CDS premium and default-workout costs. For illiquid credit, a wide quoted spread may also mean a high real exit cost.

Risks: Default, spread widening, duration, recovery uncertainty, liquidity, rating migration, terms and legal restructuring risk. A credit spread is not a guaranteed cushion; default losses can far exceed coupons.

Terms: Key documents are the bond prospectus, indenture, priority waterfall, CDS confirmation and custody agreement. Check guarantees, collateral, cross-default, early call and recovery assumptions.

## Figures in plain language

The four figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Credit Spreads, Duration and Recovery: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Credit Spreads, Duration and Recovery — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Credit Spreads, Duration and Recovery: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Credit bonds</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">yield more than…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Credit bonds</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">yield more than</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">risk-free rates</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">to compensate</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">default, uncerta…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: A</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">credit spread is…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: A</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">credit spread</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">is a credit</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">bond's yield to</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">maturity minus…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose a five-ye</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">ar bond pays a…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose a</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">five-year bond</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">pays a 5%</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">coupon, has a</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">CNY 100 face…</text>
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
  <figcaption>Figure 1: Credit Spreads, Duration and Recovery — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Credit Spreads, Duration and Recovery: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Credit Spreads, Duration and Recovery: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, coupon is not safe</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">income: price falls and</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">default losses can exceed</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">years of coupon.…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, coupon is not safe</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">income: price falls and</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">default losses can exceed</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">years of coupon.…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 2: Credit Spreads, Duration and Recovery — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Credit Spreads, Duration and Recovery: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Credit Spreads, Duration and Recovery: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Credit bonds yield</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">more than risk-free…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, coupon is not</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">safe income: price…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, coupon is not safe</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">income: price falls and default…</text>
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
  <figcaption>Figure 3: Credit Spreads, Duration and Recovery — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-038-credit-spreads-duration-and-recovery-example-title fig-038-credit-spreads-duration-and-recovery-example-desc" viewBox="0 0 460 290" width="100%">
    <title id="fig-038-credit-spreads-duration-and-recovery-example-title">Three-row worked example: Credit bond: coupon, spread and expected loss</title>
    <desc id="fig-038-credit-spreads-duration-and-recovery-example-desc">Reading path: three rows give the key number, unit and worked-example condition; not market data.</desc>
    <text x="16" y="24" font-size="12.2" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Three-row worked example</text>
    <text x="16" y="40" font-size="9.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Units as labelled; sample is the article’s teaching assumption</text>
    <line x1="12" y1="48" x2="448" y2="48" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="12" y="58" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="76" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Coupon</text>
      <text x="448" y="80" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">5 per 100 face</text>
      <text x="24" y="96" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">5% coupon</text>
    </g>
    <g>
      <rect x="12" y="128" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="146" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Credit spread</text>
      <text x="448" y="150" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">220bp</text>
      <text x="24" y="166" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">6.2% yield − 4.0% government</text>
    </g>
    <g>
      <rect x="12" y="198" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="216" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Expected loss</text>
      <text x="448" y="220" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">1.2%</text>
      <text x="24" y="236" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">2% default × 60% LGD</text>
    </g>
    <line x1="12" y1="266" x2="448" y2="266" stroke="var(--border)" stroke-width="1"/>
    <text x="16" y="280" font-size="8.8" fill="var(--muted)" font-family="inherit" text-anchor="start">A relationship illustration only; not a forecast or investment advice</text>
  </svg>
  <figcaption>Figure 4：The credit spread must cover expected loss before any risk premium。Units as labelled; sample is the article’s teaching assumption, not market or statistical data; it only illustrates the quantitative relationship.</figcaption>
</figure>

## Exercises

1. **Concept check:** Concept check: does a wider credit spread always mean a cheaper bond?
2. **Calculation:** Calculation: modified duration 4.5, yields rise 100 bp. What is the approximate price change?
3. **Boundary:** Boundary: why can't a callable bond's duration use the plain bond formula?
4. **Source check (advanced).** In "Credit Spreads, Duration and Recovery", which claim does registered core source [1] ("Bonds") support? State the claim and give two checks for the source's currency and definition.
5. **Cross-article synthesis (advanced).** The Related section notes: MKT-004 Bond Rights and Cash Flows: adjacent main article; read it before this supplement. Using the core concepts of "Credit Spreads, Duration and Recovery", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
6. **Concept check.** In 2–3 sentences, explain the core concept of "Credit Spreads, Duration and Recovery" and state one assumption or boundary.
7. **Figure check.** Read Figure 1 of "Credit Spreads, Duration and Recovery": Credit Spreads, Duration and Recovery: mechanism chain. Describe what it shows (object, unit or sample) and one relationship visible in it.
8. **Summary check (1).** In 2–3 sentences, restate the central question and conclusion of "Credit Spreads, Duration and Recovery", and note one limitation.
9. **Summary check (2).** In 2–3 sentences, restate the central question and conclusion of "Credit Spreads, Duration and Recovery", and note one limitation.
10. **Summary check (3).** In 2–3 sentences, restate the central question and conclusion of "Credit Spreads, Duration and Recovery", and note one limitation.
11. **Summary check (4).** In 2–3 sentences, restate the central question and conclusion of "Credit Spreads, Duration and Recovery", and note one limitation.

<details>
<summary>Suggested answers</summary>

**1.** No. A wider spread can reflect higher default probability, lower recovery or worse liquidity; the lower price may not compensate enough.

**2.** About 4.5%.

**3.** Call, put or amortisation features change cash flows, and rate moves change exercise probability, so duration must be option-adjusted.

**4.** Reference answer: source [1] is FINRA, "Bonds" (https://www.finra.org/investors/investing/investment-products/bonds, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**5.** Reference answer: MKT-004 Bond Rights and Cash Flows: adjacent main article; read it before this supplement. In light of the article's core idea: A credit spread is a credit bond's yield to maturity minus the risk-free rate of the same maturity, usually decomposed into expected default loss, liquidity premium, tax and term compensati… Also state the boundary or counterexample: A credit spread is a credit bond's yield to maturity minus the risk-free rate of the same maturity, usually decomposed into expected default loss, liquidity premium, tax and term compensati… The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**6.** Reference answer: A credit spread is a credit bond's yield to maturity minus the risk-free rate of the same maturity, usually decomposed into expected default loss, liquidity premium, tax and term compensati…

**7.** Reference answer — Figure 1, "Credit Spreads, Duration and Recovery: mechanism chain". Caption: Figure 1: Credit Spreads, Duration and Recovery — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.

**8.** Reference answer: Credit bonds yield more than risk-free rates to compensate default, uncertain recovery, liquidity and terms; duration amplifies rate and spread moves.

**9.** Reference answer: Credit bonds yield more than risk-free rates to compensate default, uncertain recovery, liquidity and terms; duration amplifies rate and spread moves.

**10.** Reference answer: Credit bonds yield more than risk-free rates to compensate default, uncertain recovery, liquidity and terms; duration amplifies rate and spread moves.

**11.** Reference answer: Credit bonds yield more than risk-free rates to compensate default, uncertain recovery, liquidity and terms; duration amplifies rate and spread moves.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-MKT-038-01"></div>

<div data-photo="PH-MKT-038-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] FINRA | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Credit Spreads, Duration and Recovery"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [2] TreasuryDirect | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Credit Spreads, Duration and Recovery"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [3] TreasuryDirect | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Credit Spreads, Duration and Recovery"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [4] IMF | Sovereign debt has no unified bankruptcy mechanism; collective action clauses (CACs) let a qualified majority bind a minority to restructuring terms and reduce holdouts, with voting thresholds varying by jurisdiction and contract. |
| [5] CFTC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] EIA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Use of IMF credit (DOD, current US$)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Compulsory education, duration (years)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Preprimary education, duration (years)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Primary education, duration (years)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Secondary education, duration (years)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. FINRA. *Bonds*. FINRA. © 2026 FINRA. All rights reserved. Linked summary only.. <https://www.finra.org/investors/investing/investment-products/bonds> (accessed 2026-10-30)
2. U.S. Department of the Treasury. *Treasury Notes*. TreasuryDirect. U.S. Government work (public domain), 17 U.S.C. §105. <https://www.treasurydirect.gov/marketable-securities/treasury-notes/> (accessed 2026-11-04)
3. U.S. Department of the Treasury. *Treasury Bonds*. TreasuryDirect. U.S. Government work (public domain), 17 U.S.C. §105. <https://www.treasurydirect.gov/marketable-securities/treasury-bonds/> (accessed 2026-11-04)
4. International Monetary Fund. *A Stocktaking of the Current International Architecture for Resolving Sovereign Debt Involving Private Sector Creditors*. 2025. <https://www.imf.org/-/media/files/publications/pp/2025/english/ppea2025034.pdf> (accessed 2026-11-24)
5. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm> (accessed 2026-11-25)
6. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/> (accessed 2026-11-25)
7. World Bank. *Use of IMF credit (DOD, current US$) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/DT.DOD.DIMF.CD> (accessed 2026-12-19)
8. World Bank. *Compulsory education, duration (years) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.COM.DURS> (accessed 2026-12-19)
9. World Bank. *Preprimary education, duration (years) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.PRE.DURS> (accessed 2026-12-19)
10. World Bank. *Primary education, duration (years) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.PRM.DURS> (accessed 2026-12-19)
11. World Bank. *Secondary education, duration (years) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.SEC.DURS> (accessed 2026-12-19)
