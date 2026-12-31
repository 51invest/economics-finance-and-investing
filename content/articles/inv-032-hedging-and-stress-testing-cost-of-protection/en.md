---
lang: en
title: 'Hedging and Stress Testing: The Cost of Protection'
slug: hedging-and-stress-testing-cost-of-protection
summary: >-
  Hedging does not remove risk; it changes its shape. Futures lock in a price
  but give up upside; options pay a premium but keep some upside. Stress testing
  asks whether protection still works in extreme scenarios.
---

## Problem

Hedging is not about whether risk exists but which risk you want to keep. An airline locking fuel cost can use futures; an exporter locking FX can use forwards; a portfolio wanting upside but limited downside can buy protective puts. Every tool changes the shape of risk and brings basis, premium or liquidity costs[1].

## Inputs

Exposure to hedge, beta or sensitivity, contract size and margin, basis or premium, correlation, liquidity, price shocks under stress. Also the hedge horizon and cash-flow timing; maturity mismatch leaves a gap when rolling[2].

## Assumptions

First, correlation between hedge and exposure is stable; second, basis or premium is observable; third, margin and liquidity are sufficient; fourth, stress scenarios cover extreme but feasible jumps; fifth, hedge accounting and tax do not change the economic result[3].

## Steps

Step 1, measure exposure: spot value \(V\), beta \(\beta\). Step 2, compute hedge ratio: \(h = \beta V / F\), where \(F\) is notional per contract. Step 3, choose the tool: futures, forwards, options or natural hedge. Step 4, compute cost: basis, premium, margin and roll. Step 5, stress test: price jumps, correlation rises, liquidity disappears. Step 6, monitor residual risk and basis changes.

## Interpreting results

With portfolio value 100, beta 1.2 and futures notional 100, \(h = 1.2\) contracts; selling 1.2 futures brings market exposure near 0. A protective put with strike 90 and premium 3 caps downside at about 13% (10% price fall plus 3% premium) but keeps upside minus the premium. Hedging is not free insurance.

## Failure conditions

First, correlation differs from assumptions; second, basis is unfavourable at roll; third, option premium eats returns; fourth, margin calls force liquidation; fifth, stress scenarios miss liquidity gaps; sixth, the hedge instrument itself carries credit or settlement risk.

## Reproduction

Use historical prices and exposure to compute return distributions before and after hedging, reporting basis, premium and margin costs separately; set stress scenarios for price jumps, volatility spikes and correlation reversals; check hedge-ratio stability across windows.

## Reading and review

Hedging cost has three layers: basis, premium and margin. Futures lock price, but basis moves with transport, inventory and delivery month; options pay a premium for asymmetric protection, and time value decays as volatility falls; margin can jump in stress and force an early close. A portfolio with beta 1.2, spot 100 and futures 100 per contract can sell 1.2 contracts to cut beta near zero, but basis and correlation risk remain. Stress the price, correlation and liquidity together, not only a 10% price fall. Public references for the institutional definitions are cited [4]; all worked numbers are teaching assumptions.


## Figures

<figure>
  <svg role="img" aria-labelledby="fig-inv-032-1-title fig-inv-032-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-032-1-title">From hedge ratio to residual risk</title>
    <desc id="fig-inv-032-1-desc">Exposure 100 100, Futures 1.2 1.2, Residual risk basis. With beta 1.2, portfolio 100 and futures 100 per contract, sell 1.2 contracts; basis and correlation risk remain. Units: funding units and contracts; numbers are teaching assumptions. Teaching mechanism figure.</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">h=βV/F；1.2×100/100=1.2</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Exposure 100</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">100</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">spot</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">beta 1.2</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Futures 1.2</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">1.2</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">notional 100</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">sell</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Residual risk</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">basis</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">roll</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">correlation</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Hedging swaps price risk for basis and roll risk</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">With beta 1.2, portfolio 100 and futures 100 per contract, sell 1.2 contracts; basis and correlation risk remain. Units: funding units and contracts; numbers are teaching assumptions.</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 1:Exposure 100, Futures 1.2, Residual risk basis. With beta 1.2, portfolio 100 and futures 100 per contract, sell 1.2 contracts; basis and correlation risk remain. Units: funding units and contracts; numbers are teaching assumptions. Teaching mechanism figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-032-2-title fig-inv-032-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-032-2-title">Futures versus option protection</title>
    <desc id="fig-inv-032-2-desc">Futures versus option protection. Futures hedge: Cost basis, Downside locked, Upside give up; Protective put: Cost premium 3, Downside -13%, Upside retained, less 3. Futures lock price but give up upside; options pay a premium and keep some upside. Units: percent; numbers are teaching assumptions. Numbers are teaching assumptions.</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">futures lock price; option 90/3</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Futures hedge</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Cost</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">basis</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Downside</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">locked</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Upside</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">give up</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Protective put</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Cost</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">premium 3</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Downside</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">-13%</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Upside</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">retained, less 3</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">Futures lock price but give up upside; options pay a premium and keep some upside. Units: percent; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 2:Futures versus option protection. Futures hedge: Cost basis, Downside locked, Upside give up; Protective put: Cost premium 3, Downside -13%, Upside retained, less 3. Futures lock price but give up upside; options pay a premium and keep some upside. Units: percent; numbers are teaching assumptions. Numbers are teaching assumptions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-032-3-title fig-inv-032-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-032-3-title">Futures versus options</title>
    <desc id="fig-inv-032-3-desc">Futures versus options. Futures: Symmetry symmetric, Cost basis/margin, Liquidity higher; Options: Symmetry asymmetric, Cost premium, Liquidity lower. Futures payoffs are symmetric, options asymmetric; the choice depends on which risk to keep. Units: qualitative comparison; numbers are teaching assumptions. Teaching comparison figure.</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Futures</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Symmetry</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">symmetric</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Cost</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">basis/margin</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Liquidity</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">higher</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Options</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Symmetry</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">asymmetric</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Cost</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">premium</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Liquidity</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">lower</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">Futures payoffs are symmetric, options asymmetric; the choice depends on which risk to keep. Units: qualitative comparison; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 3:Futures versus options. Futures: Symmetry symmetric, Cost basis/margin, Liquidity higher; Options: Symmetry asymmetric, Cost premium, Liquidity lower. Futures payoffs are symmetric, options asymmetric; the choice depends on which risk to keep. Units: qualitative comparison; numbers are teaching assumptions. Teaching comparison figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-032-4-title fig-inv-032-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-032-4-title">6 conditions for stress testing</title>
    <desc id="fig-inv-032-4-desc">6 conditions for stress testing. Feasible scenarios; Correlation reversal; Liquidity gap; Sufficient margin; Maturity match; Instrument credit. If one of the 6 conditions fails, stress testing may cover only historical scenarios; protection depends on these conditions. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Check scenarios, correlation and liquidity</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Feasible scenarios</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">extreme but possible</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Correlation reversal</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">fall together</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Liquidity gap</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">bid-ask spread</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Sufficient margin</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">call capacity</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Maturity match</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">roll gap</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Instrument credit</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">settlement risk</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">If one of the 6 conditions fails, stress testing may cover only historical scenarios; protection depends on these conditions. Units: condition checklist; numbers are teaching assumptions.</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 4:6 conditions for stress testing. Feasible scenarios; Correlation reversal; Liquidity gap; Sufficient margin; Maturity match; Instrument credit. If one of the 6 conditions fails, stress testing may cover only historical scenarios; protection depends on these conditions. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</figcaption>
</figure>

## Reading checklist

Hedging also differs between accounting and economics: futures gains and losses may hit current earnings while the spot value is not recognised at the same time. An economically effective hedge can still make reported profit volatile. Design the hedge with cash flow, statements and taxes in view, not beta alone.

## Further check

Before applying “Hedging and Stress Testing: The Cost of Protection”, test the weakest link between “Futures hedging and basis” and “Option protection and premium”. Write down the observable proxy, the direction of the causal link and the condition under which the link reverses. Then ask whether the data are measured at the same frequency and definition as the decision, and whether a cost or lag sits between the signal and the outcome. If the chain cannot be stated without hand-waving, the result is a description, not a usable claim. Run one counterexample and one stress case before extending the conclusion to another market, period or population.

## One last check

Finally, check who bears the residual risk when the hedge fails: the treasury desk, the operating unit or the shareholder. A hedge that transfers risk inside the firm without disclosure is not risk reduction; it is risk relocation.


### Decision sheet: Futures hedging and basis, Option protection and premium and Stress scenarios and residual risk on one table

This portfolio sheet starts with constraints, not views. For “Hedging and Stress Testing: The Cost of Protection”, ask what the liabilities, horizon, tax base and tradable universe are, and in which account and horizon “Futures hedging and basis” and “Option protection and premium” are compared. This is a method article: write the inputs, steps and failure conditions in full.

First, the scope of Futures hedging and basis: total return or price return, before or after tax, local currency or foreign currency? “treating correlation as causation” usually puts returns from different accounts and horizons into one table. Align currency, fees and rebalancing frequency before ranking.

Next, the relationship between Option protection and premium and Stress scenarios and residual risk: how much risk budget, correlation, liquidity and trading cost change, and which portfolio line absorbs the effect. If a link is only an assumption, mark it; do not present it as a realised fact.

INV-032: Then, the worked example: copy the currency, fees, rebalancing frequency and original values into one table and recompute, then change one parameter to see whether the result flips. If the result holds only under one assumption, put that assumption in the header; a conclusion that flips with the assumption is a scenario, not an allocation rule.

INV-032: Finally, the refutation: if correlation rises, liquidity falls or after-tax return is eaten by fees, does the advantage of Futures hedging and basis survive? Write the switch condition into the sheet, so you know when to trim, switch or do nothing.

INV-032: Bring liabilities and horizon back. Long liabilities with short-duration assets, or floating liabilities with fixed income, can make an “average return” fail at the wrong moment. The sheet needs a cash-flow maturity ladder, not only expected return and volatility.

INV-032: If only one line can survive, keep the rebalancing rule for Stress scenarios and residual risk: which signal triggers, how often to check, and the trading-cost cap. Compress the rest, but not this line; it decides whether the allocation can be executed consistently.

INV-032: This sheet is not a one-off exercise. Whenever a new number appears, return to the Futures hedging and basis or Stress scenarios and residual risk cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

INV-032: When archiving the sheet for “Hedging and Stress Testing: The Cost of Protection”, write the Futures hedging and basis and Stress scenarios and residual risk headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

INV-032: How to use the source: see the full citation at the end of the article. It supports the method or scope, not an investment recommendation. Cite author, title, year and access date in full, and do not treat a historical example as future return.

## Boundary case: Beta of 1.2 versus 0.8: a 0.4 difference in the hedge ratio

Spot exposure is 10 million yuan and each futures contract has a notional value of 1 million. At beta 1.2, the hedge ratio is 1.2 × 10 ÷ 1 = 12 contracts; at beta 0.8, it is 8. If price falls 20%, 12 short futures gain 2.4 million while spot loses 2 million, a net gain of 0.4 million; 8 contracts gain only 1.6 million, a net loss of 0.4 million. If basis weakens by 1%, futures gain 0.1 million less and the 12-contract net gain falls to 0.3 million.

The conclusion reverses when correlation rises or liquidity disappears: in stress, futures and spot may diverge and the beta estimate fails; options preserve upside but a 5% premium drags returns. The boundary is that the hedge ratio is an estimate, not a guarantee. Futures lock prices, options insure, and natural hedges differ in cost and residual risk.

All numbers are teaching assumptions, not a hedging plan.

## Related

- Continue with: Portfolio Stress Testing: Joint Liquidity, Rate, Credit and FX Shocks (INV-090).
- Relationship to **INV-020 Hedging: Purpose and Cost**:The parent article gives the module's overall frame; this article isolates “the cost of protection, hedge ratios and residual risk in extreme scenarios” and turns it into a worked example and explicit conditions.
- Relationship to **INV-021 Performance Evaluation and Attribution**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “the cost of protection, hedge ratios and residual risk in extreme scenarios”.
- Relationship to **INV-031 Where Strategy Returns Come From: Beta, Factors and Capacity**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “the cost of protection, hedge ratios and residual risk in extreme scenarios”.
- Background: [5] BIS; used only to check the concept and institutional convention, not to replace numbers in the body.
- Background entry points: [6][7]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. Hedge question: portfolio 100, beta 1.2, futures notional 100 per contract. How many contracts to sell? What if beta falls to 0.8?
2. Cost question: protective put premium 3, strike 90. What is maximum downside, and how does upside change?
3. Conditions question: list three failure conditions for stress testing and explain how each changes protection.
4. Explain the causal chain between “Futures hedging and basis” and “Option protection and premium” with the article's framework, and name one observable indicator.
5. In "Hedging and Stress Testing: The Cost of Protection": Change the base-case number to another value, recompute once, and explain the direction and size of the result.
6. In "Hedging and Stress Testing: The Cost of Protection": List at least three boundary conditions and say which one is most often ignored.
7. In "Hedging and Stress Testing: The Cost of Protection": Construct a counterexample in which the article's conclusion fails; state the conditions it needs.
8. In "Hedging and Stress Testing: The Cost of Protection": If you could keep only one check, which would it be, and how does it prevent the worst error?
9. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "Futures hedging and basis".
10. **Evidence grades.** Identify one factual statement, one teaching inference and one counterfactual in "Hedging and Stress Testing: The Cost of Protection". Explain what evidence each type of claim would need to stand.
11. **Source check (advanced).** In "Hedging and Stress Testing: The Cost of Protection", which claim does registered core source [1] ("Principles of Finance, 20.1 The Importance of Risk Management") support? State the claim and give two checks for the source's currency and definition.
12. **Cross-article synthesis (advanced).** The Related section notes: Relationship to INV-020 Hedging: Purpose and Cost:The parent article gives the module's overall frame; this article isolates “the cost of protection, hedge ratios and residual risk in extreme scenarios” and turns it int…. Using the core concepts of "Hedging and Stress Testing: The Cost of Protection", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**11.** Reference answer: source [1] is OpenStax, Rice University, "Principles of Finance, 20.1 The Importance of Risk Management" (https://openstax.org/books/principles-finance/pages/20-1-the-importance-of-risk-management, accessed 2026-11-24), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**12.** Reference answer: Relationship to INV-020 Hedging: Purpose and Cost:The parent article gives the module's overall frame; this article isolates “the cost of protection, hedge ratios and residual risk in extreme scenarios” and turns it into a worked example a…. In light of the article's core idea: Hedging does not remove risk; it changes its shape.  Also state the boundary or counterexample: Hedging does not remove risk; it changes its shape.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-INV-032-01"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax, Rice University | Used to check the public concept, institutional or historical background for “hedging and stress testing”; numerical examples are teaching assumptions, not statistics. |
| [2] OpenStax, Rice University | Used to check the public concept, institutional or historical background for “hedging and stress testing”; numerical examples are teaching assumptions, not statistics. |
| [3] OpenStax, Rice University | Used to check the public concept, institutional or historical background for “hedging and stress testing”; numerical examples are teaching assumptions, not statistics. |
| [4] OpenStax | Used to check the public definition or institutional background for “Futures hedging and basis” and “Option protection and premium”; all worked numbers remain teaching assumptions. |
| [5] BIS | Background and institutional entry point only; used to check the historical origin or official convention behind the concept. Numbers in the body still follow the original sources. |
| [6] Investor.gov | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] CFA Institute | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, DFID to Ethiopia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, USAID to Georgia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, JICA to Djibouti (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, ADPP (other donors) to Guinea Bissau (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Julie Dahlquist; Rainford Knight, *Principles of Finance, 20.1 The Importance of Risk Management*, OpenStax, Rice University. https://openstax.org/books/principles-finance/pages/20-1-the-importance-of-risk-management
2. Julie Dahlquist; Rainford Knight, *Principles of Finance, 20.2 Commodity Price Risk*, OpenStax, Rice University. https://openstax.org/books/principles-finance/pages/20-2-commodity-price-risk
3. Julie Dahlquist; Rainford Knight, *Principles of Finance, 20.3 Exchange Rates and Risk*, OpenStax, Rice University. https://openstax.org/books/principles-finance/pages/20-3-exchange-rates-and-risk
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. Bank for International Settlements. *BIS statistics: derivatives and foreign exchange*. BIS. <https://www.bis.org/statistics/> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *Investor.gov*. Investor.gov. <https://www.investor.gov/> (accessed 2026-11-25)
7. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed 2026-11-25)
8. World Bank. *International aid disbursed to total education, DFID to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.3_ETH.TOTA.AID.DFID> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to total education, USAID to Georgia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.3_GEO.TOTA.AID.USAID> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to total education, JICA to Djibouti (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.3_GHA.TOTA.AID.JICA> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to total education, ADPP (other donors) to Guinea Bissau (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.3_GNB.TOTA.AID.ADPP.OTH> (accessed 2026-12-19)
