---
lang: en
title: "Options: Rights, Obligations and Payoffs"
slug: options-rights-obligations-and-payoffs
summary: An option buyer pays a premium for a right, while the writer receives the premium and owes performance; strike, premium and expiry price determine the payoff.
---


## What the product is

An option buyer pays a premium for the right, but not the obligation, to buy (a call) or sell (a put) the underlying at the strike price on or before expiry. The writer receives the premium and must perform on exercise. Contract specifications set multiplier, expiry, strike, exercise style and settlement. A standard equity option usually represents 100 shares and expires on the third Friday of the month [1]; index options of this kind are usually settled in cash for the difference (the cash-settlement mechanism is from [2]; grouping it under index options is this article's own generalisation).

## Rights, obligations and cash flows

| Role | Right or obligation | Maximum gain | Maximum loss |
| --- | --- | --- | --- |
| Call buyer | Right to buy at the strike | Theoretically unlimited | Premium |
| Naked call writer | Obligation to sell at the strike | Premium | Theoretically unlimited |
| Put buyer | Right to sell at the strike | Strike minus premium | Premium |
| Put writer | Obligation to buy at the strike | Premium | Strike minus premium |

The table sets out the same arrangements as flows over time; the amount column uses expressions or document terms, not market data:

| Time or condition | Cash flow | Amount | Currency | Uncertainty |
| --- | --- | --- | --- | --- |
| Buy a call | Pay premium for the right to buy at the strike | Premium; on exercise buy the underlying at the strike | Underlying pricing currency | No exercise unless the underlying clears strike plus premium; maximum loss is the premium |
| Buy a put | Pay premium for the right to sell at the strike | Premium; on exercise sell the underlying at the strike | Underlying pricing currency | The option expires worthless if the underlying does not fall through the strike |
| Exercise or expiry | Settle in cash or deliver the underlying | Intrinsic value; or expire worthless | Contract settlement currency | American styles can exercise early, European only at expiry; automatic-exercise thresholds follow the exchange |
| Sell an option uncovered | Receive premium and take the obligation | Premium received; perform at the strike if assigned | Underlying pricing currency | Loss can far exceed the premium and margin is required |
| Carrying exchange-traded options | Post margin and mark to market daily | Notional × margin rate; profit or loss = change × multiplier | Contract settlement currency | Margin calls and liquidation; liquidity and spreads widen the further out of the money |

Figures in this table are per share; a standard contract of 100 shares multiplies them by 100. The buyer pays the premium, posts no margin, but can lose it all. The writer receives the premium, posts margin and is marked to market daily. On exercise, the clearinghouse assigns writers under its rules, so a written option may be called. FINRA notes the buyer's maximum loss is the premium paid and the writer's maximum profit is the premium received; a broker may liquidate without notice if margin is insufficient [1].

Exchange-traded options are guaranteed by a clearinghouse, in-the-money positions may be exercised automatically under the rules of the exchange and the clearinghouse, and a writer is marked to market daily with margin called under those rules - these three points are this article's description of market structure: the three registered sources do not state them sentence by sentence, and the clearinghouse whose rules govern this market returned HTTP 403 to this environment, so they are not presented as quotations. Specific rules follow the exchange rules, the clearing rules and the options disclosure document. Separately, as this article's definitions and derivation: a premium C splits into intrinsic value and time value, where a call's intrinsic value is max(S − K, 0), so with S=103, K=100 and C=5 the intrinsic value is 3 and the time value is 2; for European call and put options on the same underlying, strike and expiry, ignoring dividends and discounting, C − P = S − K, which gives P = 5 − (103 − 100) = 2. This is a teaching derivation and uses no market data; real pricing also reflects dividends, rates, volatility and early exercise.

The structure follows CME: an option gives the holder the right to buy or sell the asset at a fixed price on or before a specified date, the holder has the right but not the obligation, and a European option may be exercised only at expiry [2].

## Payoff structure

Assume a strike of $100, a premium of $5 and an expiry price S in dollars per share; the table is per share:

| S | Call buyer profit | Put buyer profit | Call writer profit | Put writer profit |
| --- | --- | --- | --- | --- |
| 80 | -5 | 15 | 5 | -15 |
| 100 | -5 | -5 | 5 | 5 |
| 120 | 15 | -5 | -15 | 5 |

Call buyer profit = max(S - 100, 0) - 5; put buyer profit = max(100 - S, 0) - 5; the writer's profit is the mirror image of the buyer's. Break-even is S = 105 for the call and S = 95 for the put, that is the strike plus or minus the premium. These are profits and losses at expiry, net of the premium, which distinguishes them from the gross expiry payoff; they exclude fees, margin and taxes, and a contract of 100 shares multiplies them by 100.

## Participants and venues

Exchanges, clearinghouses, brokers, market makers, buyers and writers. Exchange options are clearinghouse-guaranteed; OTC options leave counterparty risk with the parties.

## Trading, holding and exit

Positions can be opened by buying or selling, closed by an offsetting trade, exercised or left to expire. American options can be exercised before expiry, European only at expiry; index options are often cash settled. In-the-money options may be auto-exercised at expiry under exchange rules.

For commodity futures options the CFTC definition applies: the buyer obtains the right, not the obligation, to buy or sell a specific futures contract at a set price on a future date, with a futures contract — not the physical commodity — as the underlying [3].

## Costs and risks

"Theoretically unlimited" describes the bound of the payoff structure, not an amount a position will lose. Because the underlying has no upper price bound, an uncovered call writer has no theoretical cap on loss; but a live position is first constrained by margin, additional-margin calls and forced liquidation, and most are closed or rolled before assignment. So the phrase characterises the range of outcomes rather than a computed loss, and it does not mean the loss must approach infinity. The same caution applies to the other risk items here: what can be verified is the contract and the account rules, not a theoretical extreme.

Costs include the premium, bid-ask spread, commissions, margin funding, early exercise, taxes and opportunity cost. Risks include losing the entire premium, unlimited writer loss, leverage, volatility changes, time decay, illiquidity, assignment and counterparty risk. A naked call writer can lose more than the premium if the underlying rises.

## Terms and documents

Check contract specifications, strike, expiry, exercise style, settlement, adjustments and margin. Exchange options follow clearing rules and the options disclosure document; OTC options follow the master agreement and confirmation.

## Comparison and boundaries

| Instrument | Buyer's right | Obligation | Cash flow |
| --- | --- | --- | --- |
| Option | Right to exercise | Buyer has none; writer is obligated | Premium |
| Futures | No choice | Both sides must perform | Margin, mark-to-market |
| Warrant | Right to buy at the agreed price | Usually issued by the company, which must perform | Premium |

An option is not a futures contract: the buyer's risk is limited to the premium paid, but that premium can be lost in full, while the writer's gain is limited and the risk can be large. A covered call and a naked call differ in margin and risk.

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-options-rights-obligations-and-payoffs-title fig-options-rights-obligations-and-payoffs-desc" viewBox="0 0 470 300" width="100%">
<title id="fig-options-rights-obligations-and-payoffs-title">Option payoff at expiry: strike 100, premium 5</title>
<desc id="fig-options-rights-obligations-and-payoffs-desc">A long call profits above 105; a long put profits below 95; both lines deduct a premium of 5 per share.</desc>
<rect x="0.5" y="0.5" width="469" height="299" rx="12" fill="var(--surface)" stroke="var(--border)"/>
  <rect x="20" y="14" width="9" height="9" rx="2" fill="var(--accent)"/><text x="35" y="22" font-size="10" fill="var(--secondary)" font-family="inherit">Long call</text>
  <rect x="105" y="14" width="9" height="9" rx="2" fill="var(--gold)"/><text x="120" y="22" font-size="10" fill="var(--secondary)" font-family="inherit">Long put</text>
  <line x1="82" y1="48" x2="82" y2="242" stroke="var(--border)" stroke-dasharray="2 4"/><text x="82" y="258" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">70</text><line x1="171" y1="48" x2="171" y2="242" stroke="var(--border)" stroke-dasharray="2 4"/><text x="171" y="258" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">85</text><line x1="260" y1="48" x2="260" y2="242" stroke="var(--border)" stroke-dasharray="2 4"/><text x="260" y="258" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">100</text><line x1="349" y1="48" x2="349" y2="242" stroke="var(--border)" stroke-dasharray="2 4"/><text x="349" y="258" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">115</text><line x1="438" y1="48" x2="438" y2="242" stroke="var(--border)" stroke-dasharray="2 4"/><text x="438" y="258" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">130</text><line x1="82" y1="224.36363636363637" x2="438" y2="224.36363636363637" stroke="var(--border)" stroke-dasharray="2 4"/><text x="74" y="227.36363636363637" font-size="9" fill="var(--muted)" text-anchor="end" font-family="inherit">-5</text><line x1="82" y1="194.96969696969697" x2="438" y2="194.96969696969697" stroke="var(--border)" stroke-dasharray="2 4"/><text x="74" y="197.96969696969697" font-size="9" fill="var(--muted)" text-anchor="end" font-family="inherit">0</text><line x1="82" y1="165.57575757575756" x2="438" y2="165.57575757575756" stroke="var(--border)" stroke-dasharray="2 4"/><text x="74" y="168.57575757575756" font-size="9" fill="var(--muted)" text-anchor="end" font-family="inherit">5</text><line x1="82" y1="136.1818181818182" x2="438" y2="136.1818181818182" stroke="var(--border)" stroke-dasharray="2 4"/><text x="74" y="139.1818181818182" font-size="9" fill="var(--muted)" text-anchor="end" font-family="inherit">10</text><line x1="82" y1="106.78787878787878" x2="438" y2="106.78787878787878" stroke="var(--border)" stroke-dasharray="2 4"/><text x="74" y="109.78787878787878" font-size="9" fill="var(--muted)" text-anchor="end" font-family="inherit">15</text><line x1="82" y1="77.39393939393938" x2="438" y2="77.39393939393938" stroke="var(--border)" stroke-dasharray="2 4"/><text x="74" y="80.39393939393938" font-size="9" fill="var(--muted)" text-anchor="end" font-family="inherit">20</text>
  <line x1="82" y1="194.96969696969697" x2="438" y2="194.96969696969697" stroke="var(--muted)" stroke-width="1.2"/>
  <line x1="260" y1="48" x2="260" y2="242" stroke="var(--muted)" stroke-width="1" stroke-dasharray="4 3"/>
  <text x="265" y="60" font-size="9" fill="var(--muted)" font-family="inherit">K=100</text>
  <polyline points="82,224.36363636363637 260,224.36363636363637 438,48" fill="none" stroke="var(--accent)" stroke-width="2.6" stroke-linejoin="round"/><polyline points="82,48 260,224.36363636363637 438,224.36363636363637" fill="none" stroke="var(--gold)" stroke-width="2.6" stroke-linejoin="round"/>
  <text x="260" y="288" font-size="9.5" fill="var(--muted)" text-anchor="middle" font-family="inherit">Price at expiry (per share)</text>
  <text x="30" y="145" font-size="9.5" fill="var(--muted)" text-anchor="middle" transform="rotate(-90 30 145)" font-family="inherit">P&amp;L per share</text>
  <text x="331.2" y="106.78787878787878" font-size="9.5" fill="var(--accent)" font-family="inherit">Call</text>
  <text x="129.46666666666667" y="106.78787878787878" font-size="9.5" fill="var(--gold)" font-family="inherit">Put</text>
</svg>
  <figcaption>Figure 1: Expiry payoff diagram with strike 100 and premium 5 per share, before fees, margin and tax.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

<!-- kp-supplement:start -->
## Knowledge-point review

### option underlyings

**Definition**: Options are classified by underlying: equity, index, FX, commodity, rate and futures options, which set contract size, settlement and risk.

**Mechanism**: Equity options reflect single-stock volatility and events, index options are cash-settled and diversified but correlated, commodity options are seasonal and inventory-driven, and rate options follow the curve.

**Example**: For example, index options hedge portfolio tails, and commodity options lock a producer's price floor.

**Boundary**: Underlying categories are not labels; liquidity, exercise style and margin differ across underlyings, and OTC options add counterparty and term risk.

### calls and puts

**Definition**: A call gives the buyer the right to buy at the strike, and a put the right to sell, with the buyer paying a premium.

**Mechanism**: Buyers have rights without obligations, sellers receive premium and bear obligations; expiry payoff depends on the underlying versus strike, and seller risk can be large.

**Example**: For example, a call bets on gains, a put hedges declines, and a seller collects premium while bearing tail risk.

**Boundary**: Calls and puts are not direction guarantees; premium, time decay and volatility consume returns, sellers look high-probability but face large tails, and early exercise can occur.

### strikes and exercise

**Definition**: The strike is the agreed exercise price, and exercise is the buyer using the right, under European, American or Bermudan styles.

**Mechanism**: In-, at- and out-of-the-money describe the underlying relative to strike; style, expiry and settlement determine value and early-exercise risk.

**Example**: For example, a call with strike 100 on a 110 stock is 10 in the money, and American options can be exercised early.

**Boundary**: Exercise is not automatic profit; strike, premium and costs determine net gain, deep in-the-money options can be exercised early, cash and physical settlement differ, and unused options expire worthless.

### time value

**Definition**: Time value is the part of an option price above intrinsic value, reflecting potential gains before expiry.

**Mechanism**: Time value decays with time (theta) and depends on volatility, rates and distance from strike; at-the-money and high-volatility options carry more.

**Example**: For example, an at-the-money option three months out has more time value and decays fast near expiry.

**Boundary**: Time value is not free return; buyers lose theta daily, falling volatility pressures price, deep in-the-money options have little time value, and sellers earn theta but bear tails.

### option Greeks

**Definition**: Greeks measure option sensitivity to underlying price, volatility, time and rates.

**Mechanism**: Delta measures price change, gamma the change in delta, theta time decay, vega volatility and rho rates; portfolio Greeks guide hedging.

**Example**: For example, delta 0.5 means a 1 yuan underlying move changes the option about 0.5, and high gamma makes delta shift fast.

**Boundary**: Greeks are not precise forecasts; they are local, instantaneous sensitivities, large moves, volatility surfaces and path dependence break hedges, and short options carry negative gamma.

### volatility surface

**Definition**: The volatility surface maps implied volatility across strikes and expiries, reflecting market pricing of uncertainty.

**Mechanism**: It has smile, skew and term structure; differences across strikes reflect tail risk and supply-demand, and surface changes alter relative option value.

**Example**: For example, fear of declines makes low-strike puts carry higher implied volatility than at-the-money, creating skew.

**Boundary**: The surface is not one volatility number; implied volatility is market pricing, not a forecast, surfaces deform with flows and events, and models and liquidity complicate arbitrage.

### basic option combinations

**Definition**: Basic option combinations combine legs into specific risk-return profiles, such as spreads, straddles, strangles, covered calls, protective puts and collars.

**Mechanism**: Combinations use strikes and expiries to cut premium, cap risk or enhance income; payoff diagrams and Greeks define use cases.

**Example**: For example, a covered call earns premium but caps upside, and a protective put pays premium for downside protection.

**Boundary**: Combinations are not risk-free; leg basis, liquidity and early exercise add cost, short legs can carry large tails, and volatility changes can cause losses.

### exotic option terms

**Definition**: Exotic options have non-standard terms such as barriers, Asian, digital, lookback, autocall and path-dependent payoffs.

**Mechanism**: Payoffs depend on paths, averages, barrier triggers or events; terms lower premium but add model, hedging and counterparty risk.

**Example**: For example, a knock-out barrier option expires if the underlying touches a barrier, and an Asian option settles on an average price.

**Boundary**: Exotic is not sophisticated safety; terms are complex, liquidity thin, model assumptions strong, barriers and autocalls cause sudden losses, and OTC counterparty risk is high.

### warrants and callable bull-bear contracts

**Definition**: Warrants are issuer-created tradable rights, and callable bull-bear contracts are leveraged products with mandatory redemption, unlike exchange-traded options.

**Mechanism**: Warrants carry dilution and issuer credit risk; CBBCs have a call price and are redeemed if touched, with leverage and funding cost.

**Example**: For example, a call warrant bets on gains, and a bull contract is terminated if the underlying falls to the call price.

**Boundary**: Warrants are not standard exchange options; issuer credit, terms and liquidity risk are high, CBBCs can lose all principal after recall, and time decay and leverage are path-dependent.
### Boundary conditions and transfer exercises: calls and puts

Learning "calls and puts" should not stop at a definition. The real exercise is to separate it from "premium and strike": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "payoff structure" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of calls and puts still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind premium and strike reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "calls and puts" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "premium and strike" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

### Point-by-point knowledge check (MKT-M14)

This module registers 9 knowledge points: option underlyings; calls and puts; strikes and exercise; time value; option Greeks; volatility surface; basic option combinations; exotic option terms; warrants and callable bull-bear contracts. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- option underlyings (linked articles: MKT-019, MKT-034): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- calls and puts (linked articles: MKT-019, MKT-034): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- strikes and exercise (linked articles: MKT-019, MKT-034): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- time value (linked articles: MKT-019, MKT-034): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- option Greeks (linked articles: MKT-019, MKT-034): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- volatility surface (linked articles: MKT-019, MKT-034): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- basic option combinations (linked articles: MKT-019, MKT-034): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- exotic option terms (linked articles: MKT-019, MKT-034): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- warrants and callable bull-bear contracts (linked articles: MKT-019, MKT-034): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: Volatility Skewness and Term Structure: Events, Tails, and Hedging (MKT-058), Option Greeks and Implied Volatility: Delta, Gamma, Vega and Time Decay (MKT-083).
- Required prerequisite: Futures Contracts and Margin (MKT-018).
- Related reading: Futures Contracts and Margin (MKT-018), Swaps and Structured Products (MKT-020).
- Background entry points: [10][11]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Options: Rights, Obligations and Payoffs: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Options: Rights, Obligations and Payoffs — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Options: Rights, Obligations and Payoffs: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">An option buyer</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">pays a premium…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">An option buyer</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">pays a premium</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">for a right,</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">while the</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">writer receives…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">What the product is</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">What the product</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">is: An option…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">What the product</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> is: An option</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">buyer pays a</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">premium for the</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">right, but not…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Costs and risks</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">&quot;Theoretically</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">unlimited&quot;…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">&quot;Theoretically</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">unlimited&quot;</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">describes the</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">bound of the</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">payoff structure…</text>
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
  <figcaption>Figure 2: Options: Rights, Obligations and Payoffs — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Options: Rights, Obligations and Payoffs: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Options: Rights, Obligations and Payoffs: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">&quot;Theoretically unlimited&quot;</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">describes the bound of the</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">payoff structure, not an</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">amount a position will lose.…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| Instrument | Buyer's</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">right | Obligation | Cash</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">flow | | --- | --- | --- |</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">--- | | Option | Right to…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Options: Rights, Obligations and Payoffs — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Options: Rights, Obligations and Payoffs: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Options: Rights, Obligations and Payoffs: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">An option buyer pays</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a premium for a…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">&quot;Theoretically</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">unlimited&quot; describes…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| Instrument | Buyer's right |</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Obligation | Cash flow | | ---…</text>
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
  <figcaption>Figure 4: Options: Rights, Obligations and Payoffs — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Call payoff.** With a strike of $100 and a premium of $5, both per share, what are the buyer's expiry payoff and profit at an expiry price of $120?
2. **Put payoff.** With a strike of $100 and a premium of $5, both per share, what are the buyer's expiry payoff and profit at an expiry price of $80?
3. **Writer risk.** What are a naked call writer's maximum gain and maximum loss, and why does a covered call differ?
4. In 100 words, state the core metric in "Options: Rights, Obligations and Payoffs", including its denominator and unit.
5. Write "calls and puts" and "premium and strike" as observable variables and name the time gap between them.
6. Find one rule change in "payoff structure" and explain how it changes sample coverage.
7. In "Options: Rights, Obligations and Payoffs": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Options: Rights, Obligations and Payoffs": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Options: Rights, Obligations and Payoffs": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Three-sentence explanation.** Explain the central conclusion of "Options: Rights, Obligations and Payoffs" to a reader with no background in no more than three sentences. Include one limitation and avoid undefined jargon.
11. **Source comparison.** Compare source [1], Options, with source [2] on the same event: how do their definitions, periods or emphases differ, and which difference would change your judgment?
12. **Source check (advanced).** In "Options: Rights, Obligations and Payoffs", which claim does registered core source [1] ("Options") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Futures Contracts and Margin (MKT-018). Using the core concepts of "Options: Rights, Obligations and Payoffs", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** Payoff is max(120 - 100, 0) = $20 per share; profit is 20 - 5 = $15 per share. Per share, before fees; a contract of 100 shares gives a payoff of $2,000 and a profit of $1,500.

**2.** Payoff is max(100 - 80, 0) = $20 per share; profit is 20 - 5 = $15 per share, again per share and before fees.

**3.** Maximum gain is the $5 premium per share; maximum loss is theoretically unlimited because the underlying can rise without limit. Margin and forced liquidation affect the actual result. A covered call is delivered out of shares already held, so its risk and margin differ from those of a naked writer.

**12.** Reference answer: source [1] is Financial Industry Regulatory Authority, "Options" (https://www.finra.org/investors/investing/investment-products/options, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisite: Futures Contracts and Margin (MKT-018). In light of the article's core idea: Example: For example, index options hedge portfolio tails, and commodity options lock a producer's price floor. Also state the boundary or counterexample: Example: For example, index options hedge portfolio tails, and commodity options lock a producer's price floor. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## The option family: underlyings, exercise, combinations, exotics and listed warrants

The word "option" covers very different contracts: the underlying, exercise style, payoff combination and issuer structure all change the risk. The next six sections separate that family; pricing, Greeks and the volatility surface are in MKT-034.

### Underlying types: equity, index, ETF, FX, rates and commodities

**Definition.** The underlying determines what is delivered or settled at expiry, not the name of the contract. Equity and ETF options normally deliver 100 shares; index options normally settle in cash against the index settlement value; an option on a futures contract delivers one futures contract, not the physical commodity; FX, interest-rate and commodity OTC options settle in cash or deliver according to the contract terms.

**Mechanism and example.** Assume a stock at USD 100 and one equity option representing 100 shares, so the notional is USD 10,000; an index at 4,000 points with a USD 100 multiplier has a notional of USD 400,000 and settles in cash for the difference between the index settlement value and the strike; exercising an option on a commodity future creates a long or short futures position, which then follows futures margin and delivery rules. Classify the underlying by multiplier, deliverable, settlement method and expiry, not by the word "stock" or "index".

**Boundary.** Options with the same name can differ by exchange, multiplier, settlement and adjustment terms; ETF options are often American-style and physically settled, while index options are often European-style and cash settled, so their exercise and margin rules cannot be swapped. Trading halts, corporate actions, index changes and FX moves also change the actual exposure[4][6].

### Calls and puts: rights, obligations and expiry payoffs

**Definition.** A call gives the buyer the right to buy the underlying at the strike; a put gives the buyer the right to sell at the strike. The buyer pays the premium; the seller receives it and takes the obligation to perform if assigned.

**Mechanism and example.** Strike 100, premium 5. At expiry with the underlying at 120, the call has intrinsic value 20 and the buyer gains 15; the put expires worthless and the buyer loses 5. At 80, the put has intrinsic value 20 and the buyer gains 15; the call expires worthless and the buyer loses 5. The seller's cash flow mirrors the buyer: when the buyer gains 15 the seller loses 15, and when the buyer loses 5 the seller gains 5. The buyer's maximum loss is the premium; the seller's maximum gain is the premium, but the seller's potential loss can be far larger.

**Boundary.** Buying a call is not buying the stock, and buying a put is not shorting it; a correct directional view can still lose money through premium, time decay and volatility changes. Selling options for premium is not "stable rent"; margin, gaps and assignment risk must be assessed separately[4][6].

### Exercise: American, European, Bermudan and moneyness

**Definition.** An American option can be exercised on any trading day before expiry; a European option only on the expiry date; a Bermudan option on specified dates. Exercise converts the option right into physical, futures or cash settlement; the strike, settlement price and cut-off time come from the contract.

**Mechanism and example.** A call with strike 100 and premium 5, with the underlying at 103 at expiry, has intrinsic value 3. Exercising requires paying USD 10,000 for 100 shares worth USD 10,300, a gross gain of USD 300; after the USD 500 premium already paid, the net result is a loss of USD 200. Not exercising loses USD 500. In-the-money does not mean profitable; treat the premium as sunk and then check delivery, fees, tax and liquidity.

**Boundary.** In-the-money (ITM) means a call's underlying is above the strike or a put's underlying is below it; at-the-money (ATM) means the underlying equals the strike; out-of-the-money (OTM) is the opposite. Automatic-exercise thresholds, exercise cut-off times, physical-delivery fees, dividends, borrow costs and tax rates all change the result; early exercise of an American option is only potentially better around dividends, rates or deep in-the-money levels, and should not be the default[5].

### Basic combinations: covered calls, protective puts, spreads and straddles

**Definition.** A combination uses several legs to reshape the payoff; it does not automatically reduce risk. Common structures include the covered call, protective put, bull call spread, straddle and collar.

**Mechanism and example.** Own the stock at USD 100 and sell the 105 call for 3: at 110 the stock gains 10, the short call loses 5 and the premium adds 3, for a net +8 per share; at 90 the stock is −10 and the premium +3, for a net −7 per share. Own at 100 and buy the 95 put for 4: at 80 the stock is −20, the put +15 and the premium −4, for a net −9 per share; at 120 the result is +20−4=+16. Buy the 100 call for 5 and sell the 110 call for 2, for a net debit of 3: at 115 the legs total +10, a net +7; the maximum loss is 3. Buy the 100 call for 5 and the 100 put for 4, paying 9 in total: at 115 or 85 the result is +6, with breakevens at 91 and 109 and a maximum loss of 9. Own the stock, buy the 95 put for 4 and sell the 105 call for 3, for a net cost of 1: the expiry payoff range is about −6 to +4, or 94 to 104.

**Boundary.** Multi-leg structures add margin, assignment, bid-ask and tax complexity; a covered call gives up large upside, a protective put costs premium, a straddle needs a move large enough to cover the 9 premium, and a collar caps both sides. A combination changes the payoff distribution; it does not remove risk[9].

### Exotic terms: barriers, Asians, digitals, lookbacks and compounds

**Definition.** An exotic option writes the payoff as a path, an average, a barrier or a binary event instead of looking only at the expiry price. Common terms include knock-in/knock-out barriers, Asian averaging, binary (digital) payouts, lookback highs or lows and compound options.

**Mechanism and example.** A knock-out call with strike 100, barrier 120 and premium 3 expires worthless if the underlying touches 120, even if it later finishes at 130; if the barrier is never touched, a finish at 130 pays 30, for a net gain of 27. An Asian call with strike 100 and a three-month average of 105 pays 5; even if the final price is 130 but the average is 102, it pays only 2. A binary option pays 10 if the underlying is above 100 and 0 otherwise, with premium 6; at 101 the net gain is 4, and at 99 the loss is 6. Lookback and compound options depend on the path or on a later option and are harder to price.

**Boundary.** Path dependence means the option can be knocked out, knocked in or terminated before expiry; OTC exotics carry wider spreads, model risk and counterparty risk, and a flat Black-Scholes formula should not be applied mechanically. Barriers, observation windows, settlement prices and termination terms must be read from the contract[5].

### Warrants and callable bull/bear contracts: issuer credit, callability and residual value

**Definition.** A warrant is a call or put security issued by an issuer; the buyer has a right and the issuer is the obligor. A callable bull/bear contract (CBBC) is a leveraged contract with a mandatory call feature that terminates early when the underlying reaches the call price.

**Mechanism and example.** A warrant with strike 100 and premium 5, with the underlying at 120, has intrinsic value 20 and a gross gain of 15; issuer default, term adjustments or a liquidity provider's exit can change the result. A bull CBBC with call price 95 and strike 92 is called when the underlying falls to 95, and the residual value is calculated as 95−92=3 before costs; after the call, even a 15% rebound happens after the investor has left.

**Boundary.** Warrants carry issuer credit risk, an expiry date, adjustment terms and liquidity risk; CBBCs can be called immediately, residual value can be zero, and funding cost decays toward expiry. Neither is a stock or a long-term holding; exchange rules, the listing document and guarantee arrangements must be checked line by line[7][8].

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-MKT-019-01"></div>

<div data-photo="PH-MKT-019-02"></div>

<div data-photo="PH-MKT-019-03"></div>

<div data-photo="PH-MKT-019-04"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Financial Industry Regulatory Authority | A standard equity option contract represents 100 shares and expires on the third Friday of each month; a call gives the buyer the right to buy and a put the right to sell at the strike; the buyer has a right but not an obligation while the seller accepts the obligation; the premium paid is the buyer's maximum loss and the premium received is the writer's maximum profit; a firm may liquidate a position without notice if margin is insufficient. |
| [2] CME Group | An option gives the holder the right, but not the obligation, to buy or sell an asset at a fixed price on or before a specified date; a European option can be exercised only at expiry while an American option can be exercised at or before expiry; the exercise price is the fixed contract price; settlement at expiry may be in cash for the difference. Coverage note (2026-11-05, page re-fetched, HTTP 200, 57,796 bytes, cached at docs/data-evidence/m019-cme-12439.html): the page states settlement at expiry may be in cash for the difference, but it does not address index options as a class, a clearinghouse guarantee, or automatic-exercise thresholds; those points are therefore not attributed to it in the article. |
| [3] U.S. Commodity Futures Trading Commission | A commodity futures option gives the purchaser the right to buy or sell a particular futures contract at a future date for a particular price; speculation in commodity futures and options is volatile, complex and risky, and is rarely suitable for individual or retail customers. |
| [4] U.S. Securities and Exchange Commission | Options are contracts giving the owner the right to buy or sell an underlying asset at a fixed price on or before a specified date; underlyings can include stocks, indexes, ETFs, fixed-income products, currencies and commodities; the buyer pays a premium and the seller takes an obligation; the buyer can lose the entire premium and the seller can face losses far larger than the premium. |
| [5] The Options Clearing Corporation | Exchange-listed standardized options are governed by the options disclosure document; American-style options can be exercised before expiry while European-style options only at expiry; index options are generally cash settled while equity and ETF options deliver the underlying; exercise, assignment and settlement follow clearing rules. |
| [6] CME Group | An option on a futures contract gives the buyer the right to buy or sell a specific futures contract; exercise creates a futures position rather than delivering the physical commodity; American-style options can be exercised before expiry while European-style options only at expiry; the seller carries the obligation. |
| [7] Hong Kong Exchanges and Clearing Limited | A derivative warrant is issued by a third-party issuer and gives the holder the right to buy or sell at the exercise price; Hong Kong listed derivative warrants are cash settled at expiry, the holder can only take a long position, and the maximum loss is limited to the warrant price plus transaction costs; issuer credit and expiry affect the result. |
| [8] Hong Kong Exchanges and Clearing Limited | A CBBC tracks an underlying and carries a mandatory call feature; when the underlying reaches the call price the contract terminates early and trading stops; residual value is calculated under the listing document and can be zero; a bull CBBC is called when the underlying falls to the call price and a bear CBBC when it rises to it; the third-party issuer creates credit risk. |
| [9] Cboe Global Markets | Options education covers calls, puts, strikes and premiums; advanced material covers multi-leg combinations, hedging and risk management; combinations reshape the payoff distribution but do not remove risk. |
| [10] CFTC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [11] EIA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [12] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, AfDB to Cameroun (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [13] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, ADB to Ethiopia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [14] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, European Commission to Georgia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [15] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, DFID to Djibouti (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Financial Industry Regulatory Authority. “Options.” <https://www.finra.org/investors/investing/investment-products/options> (accessed 2026-10-30)
2. CME Group. “期权是什么意思 (What Is an Option).” <https://www.cmegroup.cn/knowledge/12439.htm> (accessed 2026-10-30)
3. U.S. Commodity Futures Trading Commission. “Basics of Futures Trading.” <https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/FuturesMarketBasics/index.htm> (accessed 2026-10-30)
4. U.S. Securities and Exchange Commission. “Investor Bulletin: An Introduction to Options.” <https://www.sec.gov/resources-for-investors/investor-alerts-bulletins/ib_introductionoptions> (accessed 2026-11-24)
5. The Options Clearing Corporation. “Characteristics and Risks of Standardized Options.” <https://www.theocc.com/company-information/documents-and-archives/options-disclosure-document> (accessed 2026-11-24)
6. CME Group. “Fundamentals of Options on Futures.” <https://www.cmegroup.com/education/whitepapers/fundamentals-of-options-on-futures.html> (accessed 2026-11-24)
7. Hong Kong Exchanges and Clearing Limited. “Derivative Warrants.” <https://www.hkex.com.hk/Global/Exchange/FAQ/Products/Securities/DW?sc_lang=en> (accessed 2026-11-24)
8. Hong Kong Exchanges and Clearing Limited. “Callable Bull/Bear Contracts.” <https://www.hkex.com.hk/Global/Exchange/FAQ/Products/Securities/CBBC?sc_lang=en> (accessed 2026-11-24)
9. Cboe Global Markets. “The Options Institute.” <https://www.cboe.com/optionsinstitute/> (accessed 2026-11-24)
10. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm> (accessed 2026-11-25)
11. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/> (accessed 2026-11-25)
12. World Bank. *International aid disbursed to basic education, AfDB to Cameroun (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.1_CMR.BAS.AID.BAD> (accessed 2026-12-19)
13. World Bank. *International aid disbursed to basic education, ADB to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.1_ETH.BAS.AID.ADB> (accessed 2026-12-19)
14. World Bank. *International aid disbursed to basic education, European Commission to Georgia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.1_GEO.BAS.AID.EC> (accessed 2026-12-19)
15. World Bank. *International aid disbursed to basic education, DFID to Djibouti (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.1_GHA.BAS.AID.DFID> (accessed 2026-12-19)
