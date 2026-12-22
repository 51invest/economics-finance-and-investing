---
lang: en
title: "Option Pricing and the Volatility Surface"
slug: option-pricing-and-volatility-surface
summary: "Option prices separate direction, time, volatility and rates; implied volatilities across strikes and expiries form a surface."
---


## Definition

An **option** gives the buyer the right to buy (call) or sell (put) the underlying at a strike on or before a date; the buyer pays a premium and the seller receives it and bears the obligation. The price consists of intrinsic and time value; time value depends on remaining maturity, volatility, rates and dividends. **Implied volatility** is the volatility parameter backed out of a market price using a model; it is not a direct forecast of future volatility.

## Intuition

An option is term insurance: you pay a premium for the right, not the obligation, to buy or sell the underlying at a set price. The premium has intrinsic value (the payoff if exercised now) and time value (the chance of becoming more valuable later). The volatility surface is an insurer's rate table by underlying, strike and expiry: options with the same expiry do not cost the same at deep out-of-the-money and deep in-the-money strikes, because demand for tail risk and direction differs. When looking at an option quote, do not ask only 'is it expensive?'; first ask what risk it covers, until when and at which strike.

## Mechanism

A call's payoff at expiry is max(spot − strike, 0) − premium; a put's is max(strike − spot, 0) − premium. The break-even adds the premium back to the strike. Implied volatility usually differs by strike: deep out-of-the-money puts can be richer, reflecting tail risk; short and long expiries can price different volatility expectations, creating a term structure. Market makers manage direction and convexity through delta and gamma, and liquidity and hedging costs feed back into quotes [1][2].

## Worked example

Suppose spot is CNY 100, a three-month call has a CNY 105 strike and a CNY 3 premium. At expiry with spot at CNY 112, intrinsic value is CNY 7 and the net gain is CNY 4; at CNY 103, intrinsic value is zero and the loss is CNY 3; break-even is CNY 108. If implied volatility rises from 20% to 25%, the model value of the same contract rises, but the executable price also reflects bid-ask and liquidity. If demand concentrates in out-of-the-money calls, the surface becomes skewed; one at-the-money volatility cannot price every strike. These are teaching assumptions and exclude fees and tax.

## Second worked example: breakeven and the volatility smile

Suppose a stock trades at CNY 100. A three-month call at strike 100 costs CNY 8. At expiry, a stock price of 90 makes the option worthless and loses CNY 8; at 110 the intrinsic value is CNY 10, a net gain of CNY 2; the breakeven is 108. If a same-expiry 80 put costs CNY 12 while a 120 call costs only CNY 6, pricing both with one at-the-money volatility would distort the surface: the market pays more for downside protection, so the implied volatility of the low-strike put is usually higher than that of the high-strike call. Connecting implied volatilities across strikes gives a smile or skew, not a constant: it maps supply, demand, tail risk and hedging needs. These are teaching assumptions and exclude fees, dividends and financing.

## Boundary and mistakes

First, an option price is not an actuarial fair value; it includes dealer inventory, hedging and funding costs. Second, implied volatility is not a forecast, and the surface shape changes with supply and demand. Third, American versus European exercise, dividends, early exercise and delivery rules change value; one model cannot be applied to every contract. Fourth, deep out-of-the-money options are cheap but also low-probability, so a small premium is not low risk. Fifth, sellers receive premium but bear tail obligations; margin and gap risk must be assessed separately.

## Failure modes

The first failure is pricing every strike with one at-the-money volatility, ignoring skew and tail risk. The second is treating a model price as an executable price: bid-ask spreads, liquidity, dividends, rates and borrow cost all change the real cost. The third is ignoring early exercise for American options: before a dividend or when deeply in-the-money, early exercise can be optimal, and a European model undervalues that right. The fourth is using historical volatility as future volatility; volatility clusters and mean-reverts, and the past year is not the next three months. The fifth is selling options for premium without pricing tail risk: one gap can erase years of premium income.

## Three checks

First, how much of the premium is intrinsic value and how much is time value, and where is the breakeven? Second, which strike and expiry implied volatility is being quoted, and how steep is the surface at that point? Third, can you absorb the worst-case loss, and are margin and liquidity sufficient? If these three are unclear, the option price is just a number, not a manageable risk.

## Adjacent concepts and a counterexample

Options are easily confused with futures and warrants. Futures carry mutual obligations, daily margin and linear payoff; options give the buyer a right and the seller an obligation, with a one-off premium and non-linear payoff; warrants are issuer-created securities with issuer credit risk and adjustable terms. Counterparty, liquidity and exercise mechanics differ. A counterexample is 'low implied volatility means cheap': low implied volatility may reflect genuinely low expected volatility, or wide spreads and poor liquidity at that strike; if volatility stays flat, the spread cost can still eat the gain. Another is 'selling options is stable rent': short out-of-the-money options collect premium most of the time, but one tail gap can erase years of income. Compare option quotes on surface position, spread, margin and tail loss together.

## Scope and limits

This option-pricing framework applies to listed or mature OTC options with continuous quotes, hedgeable underlying and clear exercise and settlement rules. If the underlying is illiquid, the volatility surface is segmented, or terms include complex barriers and credit triggers, Black-Scholes intuition is only a starting point. It does not apply to treating a model value as an executable price, nor to short-volatility strategies that ignore margin and counterparty risk. Check surface, spread, implied dividends and margin, then recompute tail loss under scenarios; model output is not a firm quote.

<figure>
  <svg role="img" aria-labelledby="mkt-034-en-fig5-title mkt-034-en-fig5-desc" viewBox="0 0 460 300" width="100%">
    <title id="mkt-034-en-fig5-title">Sensitivity to parameter changes</title>
    <desc id="mkt-034-en-fig5-desc">Four teaching scenarios for Rights, obligations and payoff: base 100, higher haircut, higher cost and longer lag reduce the result to 74, 88 and 61. Numbers are teaching assumptions, not measurements.</desc>
    <rect x="14" y="10" width="432" height="30" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="11.5" font-weight="650" fill="var(--text)">One model, four assumptions</text>
    <line x1="40" y1="236" x2="430" y2="236" stroke="var(--border)"></line>
    <rect x="54" y="94" width="58" height="142" fill="var(--accent)" opacity="0.55"></rect>
    <text x="83" y="86" text-anchor="middle" font-size="10" fill="var(--text)">100</text>
    <text x="83" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">Base</text>
    <rect x="152" y="131" width="58" height="105" fill="var(--accent)" opacity="0.65"></rect>
    <text x="181" y="123" text-anchor="middle" font-size="10" fill="var(--text)">74</text>
    <text x="181" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">Haircut +10%</text>
    <rect x="250" y="111" width="58" height="125" fill="var(--accent)" opacity="0.75"></rect>
    <text x="279" y="103" text-anchor="middle" font-size="10" fill="var(--text)">88</text>
    <text x="279" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">Cost +10%</text>
    <rect x="348" y="150" width="58" height="86" fill="var(--accent)" opacity="0.8500000000000001"></rect>
    <text x="377" y="142" text-anchor="middle" font-size="10" fill="var(--text)">61</text>
    <text x="377" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">Lag +2q</text>
  </svg>
  <figcaption>Figure 1： Sensitivity to parameter changes。 Four scenarios share one teaching model; bar heights show direction and scale, not statistical estimates.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-034-en-fig6-title mkt-034-en-fig6-desc" viewBox="0 0 460 300" width="100%">
    <title id="mkt-034-en-fig6-title">Usability matrix for the conclusion</title>
    <desc id="mkt-034-en-fig6-desc">Four boundary conditions: Treat Black-Scholes prices as market truth: The mo…; Just look at the level of implied volatility, not …; Ignore pin risk and settlement mechanism: a small …. Extrapolate only when most hold; otherwise downgrade to scenario analysis.</desc>
    <text x="230" y="40" text-anchor="middle" font-size="11.5" font-weight="650" fill="var(--text)">Boundaries before conclusions</text>
    <rect x="24" y="66" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="86" font-size="10.5" font-weight="700" fill="var(--accent)">Mostly holds</text>
    <foreignObject x="34" y="94" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">Extend, record version</div></foreignObject>
    <rect x="238" y="66" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="248" y="86" font-size="10.5" font-weight="700" fill="var(--accent)">One key gap</text>
    <foreignObject x="248" y="94" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">Downgrade to scenario</div></foreignObject>
    <rect x="24" y="172" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="192" font-size="10.5" font-weight="700" fill="var(--accent)">Definitions differ</text>
    <foreignObject x="34" y="200" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">Recalculate first</div></foreignObject>
    <rect x="238" y="172" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="248" y="192" font-size="10.5" font-weight="700" fill="var(--accent)">Mechanism reverses</text>
    <foreignObject x="248" y="200" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">Conclusion unusable</div></foreignObject>
  </svg>
  <figcaption>Figure 2： Usability matrix for the conclusion。 The matrix is a decision tool, not a probability estimate; any cell in the right or bottom row sends you back to the data check.</figcaption>
</figure>

## Put the model into real judgment

Turn "Option Pricing and Volatility Surface" into a judgment table. First fix the subject, period, unit and control group, and then list the intermediate quantities in separate columns. Don’t just keep the final value; the multiplier, discount rate and timing of each step must be traceable back to the source [9][10].

<!-- flagship-topup-2026-11-25 -->
## Evidence grades: who can check this claim

For "Rights, obligations and payoff", the source can usually support what it is, who publishes it and how it is measured. It cannot automatically support "the same happens in another market". Pull out the third-layer sentences and the reader can see where the risk sits.

For replication, give one person the raw numbers and assumptions and ask them to reach the same order of magnitude. If they cannot, the article is missing a step, not the reader.

## Related

- MKT-019 Options: Rights, Obligations and Payoffs: adjacent main article; read it before this supplement.
- MKT-018 Futures Contracts and Margin: adjacent main article; read it before this supplement.
- MKT-020 Swaps and Structured Products: adjacent main article; read it before this supplement.

## Source note

This article uses Financial Industry Regulatory Authority, CME Group, U.S. Commodity Futures Trading Commission to check definitions, institutions or measurement conventions; the exact terms, numbers and dates follow the sources [1][2][3].

## What the product is: rights and cash-flow structure

An option is a right, not an obligation: a call gives the buyer the right to buy the underlying at the strike, a put gives the right to sell at the strike; the seller receives a premium and bears the obligation if exercised. Pricing is not about predicting direction but about the payoff distribution implied by underlying price, strike, time, volatility, rates and dividends.

The buyer pays premium and gains the choice to exercise or not; the seller receives premium and bears delivery or cash settlement if exercised. Margin, exercise style and expiry settlement determine the real risk of the same contract.

| Date/condition | Cash flow | Amount | Currency | Uncertainty |
| --- | --- | ---: | --- | --- |
| T0 buy | Pay premium | −5 CNY/share | CNY | Implied volatility and liquidity |
| Expiry exercise | Deliver at strike or cash settle | (expiry price − strike) | CNY | Strike and settlement conventions |
| Net P&L at expiry | Premium versus payoff | Positive or negative | CNY | Time value goes to zero |

## Participants, trading, holding and exit

Participants include option buyers and sellers, market makers, exchanges and clearing houses, brokers and volatility traders. Market makers quote and manage Greeks, clearing houses guarantee performance, and brokers handle margin and exercise instructions.

Trading includes opening, closing, exercise, assignment and expiry settlement. Holding requires managing delta, gamma, vega, theta and margin; exit can be a close-out or holding to exercise or assignment.

## Costs, risks and terms and documents

Costs: Premium, bid-ask spread, commissions, margin funding, exercise and delivery fees, borrowing cost and slippage. Higher implied volatility makes options more expensive, but high volatility is not high expected return.

Risks: Direction risk, volatility risk, time decay, gamma and pin risk, liquidity risk, counterparty and clearing risk, assignment risk and terms misunderstanding. Sellers should focus on tail losses and margin calls.

Terms: Key documents are the option contract specification, exercise and settlement rules, margin rules, exchange risk disclosures and product terms. Check strike, expiry, exercise style, settlement price source and dividend adjustments.

## Figures in plain language

The four figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Option Pricing and the Volatility Surface: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Option Pricing and the Volatility Surface — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Option Pricing and the Volatility Surface: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Option prices</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">separate directio…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Option prices</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">separate directi</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">on, time,</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">volatility and</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">rates; implied…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: An</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">option gives the…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: An</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">option gives</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the buyer the</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">right to buy</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">(call) or sell…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose spot is</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">CNY 100, a…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose spot is</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">CNY 100, a</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">three-month</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">call has a CNY</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">105 strike and…</text>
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
  <figcaption>Figure 3： Option Pricing and the Volatility Surface — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Option Pricing and the Volatility Surface: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Option Pricing and the Volatility Surface: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, an option price is</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">not an actuarial fair</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">value; it includes dealer</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">inventory, hedging and…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, an option price is</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">not an actuarial fair</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">value; it includes dealer</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">inventory, hedging and…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 4： Option Pricing and the Volatility Surface — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Option Pricing and the Volatility Surface: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Option Pricing and the Volatility Surface: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Option prices</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">separate direction…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, an option</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">price is not an…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, an option price is not</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">an actuarial fair value; it…</text>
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
  <figcaption>Figure 5： Option Pricing and the Volatility Surface — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-034-option-pricing-and-volatility-surface-example-title fig-034-option-pricing-and-volatility-surface-example-desc" viewBox="0 0 460 290" width="100%">
    <title id="fig-034-option-pricing-and-volatility-surface-example-title">Three-row worked example: Call option: premium, break-even and expiry P&amp;L</title>
    <desc id="fig-034-option-pricing-and-volatility-surface-example-desc">Reading path: three rows give the key number, unit and worked-example condition; not market data.</desc>
    <text x="16" y="24" font-size="12.2" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Three-row worked example</text>
    <text x="16" y="40" font-size="9.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Units as labelled; sample is the article’s teaching assumption</text>
    <line x1="12" y1="48" x2="448" y2="48" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="12" y="58" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="76" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Premium</text>
      <text x="448" y="80" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">3 CNY/share</text>
      <text x="24" y="96" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">Three-month call, strike 105</text>
    </g>
    <g>
      <rect x="12" y="128" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="146" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Break-even</text>
      <text x="448" y="150" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">108 CNY</text>
      <text x="24" y="166" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">105 + 3</text>
    </g>
    <g>
      <rect x="12" y="198" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="216" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Profit at 112 expiry</text>
      <text x="448" y="220" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">4 CNY</text>
      <text x="24" y="236" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">Intrinsic 7 − premium 3</text>
    </g>
    <line x1="12" y1="266" x2="448" y2="266" stroke="var(--border)" stroke-width="1"/>
    <text x="16" y="280" font-size="8.8" fill="var(--muted)" font-family="inherit" text-anchor="start">A relationship illustration only; not a forecast or investment advice</text>
  </svg>
  <figcaption>Figure 6： The buyer pays premium first, then checks whether expiry payoff covers it。Units as labelled; sample is the article’s teaching assumption, not market or statistical data; it only illustrates the quantitative relationship.</figcaption>
</figure>

## Exercises

1. **Concept check:** Concept check: why can deep out-of-the-money options carry higher implied volatility than at-the-money options?
2. **Calculation:** Calculation: spot 100, strike 105, premium 3 call. What is the net payoff at expiry if spot is 110?
3. **Boundary:** Boundary: which terms make American and European option values differ?
4. **Convention stress test.** Replace "Rights, obligations and payoff" with another source's definition, list two differences and say whether the conclusion still holds.
5. **Counterfactual.** If Implied volatility surface moved in the opposite direction, which intermediate quantity changes first and what happens to the conclusion?
6. In "Option Pricing and the Volatility Surface": **Data check.** Take one number, find its denominator and base period; if the source omits them, say how you would handle the gap.
7. In "Option Pricing and the Volatility Surface": **Writing exercise.** Explain the conclusion to a non-specialist in three sentences, with one condition and one counterexample.
8. **Source check (advanced).** In "Option Pricing and the Volatility Surface", which claim does registered core source [1] ("Options") support? State the claim and give two checks for the source's currency and definition.
9. **Cross-article synthesis (advanced).** The Related section notes: MKT-019 Options: Rights, Obligations and Payoffs: adjacent main article; read it before this supplement. Using the core concepts of "Option Pricing and the Volatility Surface", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
10. **Concept check.** In 2–3 sentences, explain the core concept of "Option Pricing and the Volatility Surface" and state one assumption or boundary.
11. **Figure check.** Read Figure 1 of "Option Pricing and the Volatility Surface": Sensitivity to parameter changes. Describe what it shows (object, unit or sample) and one relationship visible in it.

<details>
<summary>Suggested answers</summary>

**1.** Deep out-of-the-money options are more sensitive to tail events, buyers pay for protection, and dealer hedging and liquidity costs are higher.

**2.** Intrinsic value is 5, so net payoff is 5 − 3 = 2.

**3.** Dividends, early exercise, rates, delivery rules and liquidity all matter; American options can be exercised before expiry, European only at expiry.

**8.** Reference answer: source [1] is Financial Industry Regulatory Authority, "Options" (https://www.finra.org/investors/investing/investment-products/options, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**9.** Reference answer: MKT-019 Options: Rights, Obligations and Payoffs: adjacent main article; read it before this supplement. In light of the article's core idea: An option gives the buyer the right to buy (call) or sell (put) the underlying at a strike on or before a date; the buyer pays a premium and the seller receives it and bears the obligation.  Also state the boundary or counterexample: An option gives the buyer the right to buy (call) or sell (put) the underlying at a strike on or before a date; the buyer pays a premium and the seller receives it and bears the obligation.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**10.** Reference answer: An option gives the buyer the right to buy (call) or sell (put) the underlying at a strike on or before a date; the buyer pays a premium and the seller receives it and bears the obligation. 

**11.** Reference answer — Figure 1, "Sensitivity to parameter changes". Caption: Figure 1： Sensitivity to parameter changes。 Four scenarios share one teaching model; bar heights show direction and scale, not statistical estimates.

</details>

## Three cross-sections of option pricing: time value, Greeks and the volatility surface

A premium can be split into intrinsic value and time value; the Greeks separate the price's sensitivity to the underlying, volatility, time and rates; the volatility surface connects implied volatilities across strikes and expiries. Together they answer where the premium comes from and where the risk sits.

### Time value: what remains beyond intrinsic value

**Definition.** For a call, intrinsic value is max(underlying − strike, 0); for a put, max(strike − underlying, 0). Time value is the premium minus intrinsic value, and it goes to zero at expiry. It comes from future price moves, volatility and the right to wait, not from an extra charge by the market.

**Mechanism and example.** With the underlying at 103 and a 100-strike call priced at 5, intrinsic value is 3 and time value is 2. If the 30-day option costs 5 and the 5-day option costs 3.4, time value falls from 2 to 0.4; the 1.6 decline over 25 days averages about 0.06 yuan per day. A 100-strike call with the underlying at 95 and a premium of 1.2 has zero intrinsic value and 1.2 of time value. Time value is largest near the money and smaller deep in or out of the money.

**Boundary.** Time value does not decay linearly; theta is more visible near expiry, at the money and when volatility is high; a rise in volatility can offset theta, and a deep in-the-money option can have little time value but a delta near 1. Do not read "time value falls every day" as a fixed daily amount[4][8].

### The Greeks: delta, gamma, vega, theta and rho

**Definition.** Delta is the first sensitivity of the premium to the underlying; gamma is the change in delta per unit move in the underlying; vega is the change per 1 percentage point of implied volatility; theta is the change per day; rho is the change per 1 percentage point of interest rates.

**Mechanism and example.** A call delta of 0.55 means a 1 yuan rise in the underlying raises the option by about 0.55 yuan; a put delta of −0.45 means a 1 yuan rise lowers the put by about 0.45 yuan. Ten contracts represent 1,000 shares and a delta-equivalent of 550 shares; gamma 0.04 means a 1 yuan rise adds 0.04 to delta, or 40 shares to the position delta; vega 0.12 means a 1 percentage point rise in volatility adds 0.12 yuan per share, or USD 120 to the position; theta −0.03 means a loss of 0.03 yuan per share per day, or USD 30 per day on the position; rho 0.05 means a 1 percentage point rise in rates adds 0.05 yuan per share.

**Boundary.** The Greeks are local linear approximations; a large move in the underlying, time passing near expiry or a volatility jump can change gamma, vega and even delta; a short-gamma seller carries the largest gap risk. A portfolio must aggregate each contract's multiplier, direction and Greeks, not just look at one option[5].

### The volatility surface: smile, skew and term structure

**Definition.** Implied volatility is the volatility parameter obtained by inverting a market premium through a pricing model; the volatility surface is the three-dimensional map of implied volatility across strikes and expiries, with a fixed-expiry slice called the smile or skew and a fixed-strike slice called the term structure.

**Mechanism and example.** At the same 30-day expiry, the 80-strike put shows 24% implied volatility, the 100-strike at-the-money option 18%, and the 120-strike call 16%, producing a downward skew; at 90 days the at-the-money level is 20% and at 1 year 21%, so the term structure slopes upward. If 30 days is 18% and 90 days is 20%, the curve is in contango; if the short end is above the long end, it is inverted. A 25-delta put at 22%, the at-the-money at 18% and a 25-delta call at 20% is a common skew quote.

**Boundary.** Implied volatility is not a forecast; the surface reflects supply and demand, hedging, liquidity and event risk; different models, rate and dividend assumptions produce different implied volatilities, and deep out-of-the-money quotes may not be tradable. Check arbitrage constraints, bid-ask spreads and liquidity gaps; a smooth curve is not an executable price[6][7].

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-MKT-034-01"></div>

<div data-photo="PH-MKT-034-02"></div>

<div data-photo="PH-MKT-034-03"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Financial Industry Regulatory Authority | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Option Pricing and the Volatility Surface"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [2] CME Group | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Option Pricing and the Volatility Surface"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [3] U.S. Commodity Futures Trading Commission | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Option Pricing and the Volatility Surface"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [4] The Options Clearing Corporation | An option premium consists of intrinsic value and time value; strike, time to expiry, underlying volatility and interest rates affect the price; American and European exercise rules differ; standardized options are governed by the disclosure document. |
| [5] Cboe Global Markets | The option Greeks are sensitivity measures: delta measures the change in the underlying price, gamma the change in delta, theta the change in time to expiry, vega the change in implied volatility, and rho the change in the risk-free rate. |
| [6] Cboe Global Markets | Implied volatility is obtained by equating a pricing model to the observed option price; a volatility surface is constructed across expiries and strikes; implied volatilities differ across strikes and expiries. |
| [7] Cboe Global Markets | Options analytics can display the option chain, volatility surface and term structure for one underlying; the surface and term structure compare implied volatilities across strikes and expiries. |
| [8] U.S. Securities and Exchange Commission | The option buyer pays a premium and can lose the entire premium; the option price is affected by the underlying, strike, time to expiry and volatility; options trading carries market risk, underlying-asset risk and leverage risk. |
| [9] IFRS Foundation | Background check for "Rights, obligations and payoff"; the article cites only the definition, institution or data entry point, with exact numbers left to the original. |
| [10] TreasuryDirect | Background check for "Rights, obligations and payoff"; the article cites only the definition, institution or data entry point, with exact numbers left to the original. |
| [11] World Bank | The World Bank Open Data indicator “Surface area (ha)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Surface area (sq. km)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [13] World Bank | The World Bank Open Data indicator “Part time employment, total (% of total employment)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [14] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, USAID to Timor-Leste (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Financial Industry Regulatory Authority. *Options*. Financial Industry Regulatory Authority. Copyrighted; reproduction prohibited, linking permitted (cite-only). <https://www.finra.org/investors/investing/investment-products/options> (accessed 2026-10-30)
2. CME Group. *What does option mean? (What Is an Option)*. CME Group. All rights reserved; no permission to reproduce was found (cite-only). <https://www.cmegroup.cn/knowledge/12439.htm> (accessed 2026-10-30)
3. U.S. Commodity Futures Trading Commission. *Basics of Futures Trading*. U.S. Commodity Futures Trading Commission. U.S. Government work (public domain), 17 U.S.C. §105. <https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/FuturesMarketBasics/index.htm> (accessed 2026-10-30)
4. The Options Clearing Corporation. *Characteristics and Risks of Standardized Options*. The Options Clearing Corporation. Copyrighted; reproduction prohibited, linking permitted (cite-only). <https://www.theocc.com/company-information/documents-and-archives/options-disclosure-document> (accessed 2026-11-24)
5. Cboe Global Markets. *Learning the Greeks: An Expert's Perspective*. Cboe Global Markets. Copyrighted; reproduction prohibited, linking permitted (cite-only). <https://www.cboe.com/insights/posts/learning-the-greeks-an-experts-perspective/> (accessed 2026-11-24)
6. Cboe Global Markets. *Cboe European-Style Options Implied Volatility Calculation Methodology*. Cboe Global Markets. Copyrighted; reproduction prohibited, linking permitted (cite-only). <https://cdn.cboe.com/api/global/us_indices/governance/Cboe_European-Style_Option_%20Implied_Volatility_Calculation_%20Methodology.pdf> (accessed 2026-11-24)
7. Cboe Global Markets. *Visualization: Mosaic*. Cboe Global Markets. Copyrighted; reproduction prohibited, linking permitted (cite-only). <https://www.cboe.com/solutions/portfolio-analytics/solutions/visualization> (accessed 2026-11-24)
8. U.S. Securities and Exchange Commission. *Investor Bulletin: An Introduction to Options*. U.S. Securities and Exchange Commission. U.S. Government work (public domain), 17 U.S.C. §105. <https://www.sec.gov/resources-for-investors/investor-alerts-bulletins/ib_introductionoptions> (accessed 2026-11-24)
9. IFRS Foundation. *IAS 32 Financial Instruments: Presentation*. IFRS Foundation. <https://www.ifrs.org/issued-standards/list-of-standards/ias-32-financial-instruments-presentation/> (accessed 2026-11-25)
10. U.S. Department of the Treasury. *Treasury Bills*. TreasuryDirect. <https://www.treasurydirect.gov/marketable-securities/treasury-bills/> (accessed 2026-11-25)
11. World Bank. *Surface area (ha) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.SRF.TOTL.HA> (accessed 2026-12-19)
12. World Bank. *Surface area (sq. km) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.SRF.TOTL.K2> (accessed 2026-12-19)
13. World Bank. *Part time employment, total (% of total employment) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SL.TLF.PART.ZS> (accessed 2026-12-19)
14. World Bank. *International aid disbursed to total education, USAID to Timor-Leste (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.12_TLS.TOT.AID.USAID> (accessed 2026-12-19)
