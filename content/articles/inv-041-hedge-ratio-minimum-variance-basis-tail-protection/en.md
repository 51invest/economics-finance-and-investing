---
lang: en
title: 'Hedge Ratio: Minimum Variance, Basis Risk and Tail Protection'
slug: hedge-ratio-minimum-variance-basis-tail-protection
summary: >-
  A hedge ratio is not '100% or nothing'; it is how much to hedge, with which
  instrument and how much basis risk to bear. The minimum-variance ratio cuts
  volatility but may sacrifice return; tail protection needs non-linear tools,
  not simply more shorts.
---


## Definition and intuition

The **hedge ratio (h)** is the derivative position relative to the hedged asset. The **minimum-variance ratio** is `h* = Cov(asset, instrument) / Var(instrument)`, minimising portfolio variance.

If asset and instrument move one-for-one, `h*=1`; if the instrument is more volatile, `h*<1`; if they are negatively correlated, `h*` can be negative (reverse hedge).

**Basis risk** is the risk that the price gap between asset and instrument changes: futures versus spot, delivery location, credit quality. **Tail risk** is the risk that linear hedges fail in extreme events; options, tail funds and dynamic hedging suit tails better[1][2].

## Formal expression and worked example

Suppose the asset's monthly volatility is 8%, the instrument's 10% and correlation 0.8. `h* = 0.8×8%/10% = 0.64`, hedging 64% of exposure.

At 100% hedge, basis risk remains: if the instrument rises 10% and the asset 8%, the short loses 10% while the asset gains 8%, a net loss of 2%. At 64%, the net result is closer to zero but basis risk remains.

In a gap, a linear short cannot protect the upside tail; a put option limits downside but costs premium. Choose the ratio by objective: h* to cut volatility, options or tail strategies to protect tails. All numbers are teaching assumptions.

## Three trade-offs

**Trade-off 1: variance versus return.** The minimum-variance ratio cuts volatility and may cut expected return; if the asset has positive alpha, over-hedging removes it.

**Trade-off 2: linear versus non-linear.** Futures, forwards and swaps are linear, cheap but limited tail protection; options are non-linear, protect tails but cost premium.

**Trade-off 3: static versus dynamic.** A static ratio is set from estimates; a dynamic ratio adjusts with correlation, trades more and carries model risk.

Hedging does not remove risk; it swaps one risk for another: basis, counterparty, liquidity and model risk. Define what you are hedging before choosing tools[3][4].

## Figures

A practical test is to compare realised hedge effectiveness with the residual tail loss in the worst month. A low variance ratio with a large tail loss is not protection.

<figure>
<svg role="img" aria-labelledby="fig-hedge-ratio-minimum-variance-basis-tail-protection-1-title fig-hedge-ratio-minimum-variance-basis-tail-protection-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-hedge-ratio-minimum-variance-basis-tail-protection-1-title">From asset to basis</title>
<desc id="fig-hedge-ratio-minimum-variance-basis-tail-protection-1-desc">Four steps: asset, hedge instrument, ratio, basis.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Hedging chain</text>
<text x="24" y="54" font-size="11" text-anchor="start">Asset, instrument, ratio and basis</text>
<text x="24" y="68" font-size="11" text-anchor="start">.</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">Asset</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">8% vol</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">Instrument</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">10% vol</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">Ratio</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">64%</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">Basis</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">Residual</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">Teaching diagram, no statistical data.</text>
</g>
</svg>
<figcaption>Figure 1: from asset to basis; teaching diagram.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-hedge-ratio-minimum-variance-basis-tail-protection-2-title fig-hedge-ratio-minimum-variance-basis-tail-protection-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-hedge-ratio-minimum-variance-basis-tail-protection-2-title">Hedge ratio and net result</title>
<desc id="fig-hedge-ratio-minimum-variance-basis-tail-protection-2-desc">Net results when the asset rises 8% and the instrument 10%.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Net results at three hedge ratios</text>
<text x="24" y="54" font-size="11" text-anchor="start">0% gives 0%; 64% about −1.3%; 100%</text>
<text x="24" y="68" font-size="11" text-anchor="start"> −2%.</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">0%</text>
<rect x="178" y="78" width="8" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">0%</text>
<text x="20" y="145" font-size="12">64%</text>
<rect x="178" y="126" width="234" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">-1.3%</text>
<text x="20" y="193" font-size="12">100%</text>
<rect x="178" y="174" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="191" font-size="12" font-weight="700">-2%</text>
<text x="24" y="292" font-size="11" text-anchor="start">Teaching assumptions; unit: %.</text>
</g>
</svg>
<figcaption>Figure 2: hedge ratio and net result; teaching assumptions.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-hedge-ratio-minimum-variance-basis-tail-protection-3-title fig-hedge-ratio-minimum-variance-basis-tail-protection-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-hedge-ratio-minimum-variance-basis-tail-protection-3-title">Two-dimensional matrix of hedging strategies</title>
<desc id="fig-hedge-ratio-minimum-variance-basis-tail-protection-3-desc">Axes: basis risk and tail risk; quadrants map to basis management, tail funds, linear and options.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Four strategies by basis and tail risk</text>
<text x="24" y="54" font-size="11" text-anchor="start">Low basis with low tail suits line</text>
<text x="24" y="68" font-size="11" text-anchor="start">ar hedges; high tail needs options</text>
<text x="24" y="82" font-size="11" text-anchor="start"> or tail tools.</text>
<text x="40" y="68" font-size="11">High basis</text>
<text x="40" y="286" font-size="11">Low basis</text>
<text x="110" y="314" font-size="11" text-anchor="middle">Low tail risk</text>
<text x="500" y="314" font-size="11" text-anchor="middle">High tail risk</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">Basis management</text>
<text x="108" y="130" font-size="11" text-anchor="start">High basis, low tail</text>
<text x="108" y="170" font-size="11" font-weight="700">Choose instrument</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">Tail fund</text>
<text x="350" y="130" font-size="11" text-anchor="start">High basis, high tail</text>
<text x="350" y="170" font-size="11" font-weight="700">Non-linear</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">Linear</text>
<text x="108" y="244" font-size="11" text-anchor="start">Low basis, low tail</text>
<text x="108" y="284" font-size="11" font-weight="700">Futures</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">Options</text>
<text x="350" y="244" font-size="11" text-anchor="start">Low basis, high tail</text>
<text x="350" y="284" font-size="11" font-weight="700">Buy protection</text>
</g>
</svg>
<figcaption>Figure 3: two-dimensional matrix of hedging strategies; comparison and classification diagram.</figcaption>
</figure>

Figure 1 links asset, instrument, hedge ratio and basis. Figure 2 compares net results at 0%, 64% and 100% hedge ratios. Figure 3 uses basis-risk and tail-risk axes to mark four hedging strategies. All numbers are teaching assumptions.

## Conditions, boundaries and common mistakes

**Boundary 1: correlations are unstable.** In crises, asset-instrument correlation changes and historical h* fails; stress test it.

**Boundary 2: instrument liquidity.** Options and tail tools can lose liquidity under stress, with wider premia and spreads.

**Boundary 3: accounting and margin.** Margin, collateral and accounting for hedges affect cash flow; do not look only at economic hedge effectiveness.

**Mistake 1: 100% hedging is safest.** Full hedging still carries basis and instrument risk; over-hedging can reduce returns.

**Mistake 2: hedging is buying insurance.** Linear hedges cut volatility but not tails; insurance needs options or non-linear tools.

## Deeper note: optimal hedge ratio, basis and tail protection

**The hedge ratio is not 1:1.** The minimum-variance ratio is the covariance of spot and futures returns divided by the variance of futures returns: `h*=Cov(ΔS,ΔF)/Var(ΔF)`. If they move together perfectly, h*=1; if futures are more volatile, h*<1; if correlation is low, h* is near 0. A 1:1 hedge may under- or over-hedge.

**Basis risk** is the residual risk. Basis equals spot minus futures; changes in basis create gains or losses even when the price direction is right. Basis depends on storage, transport, interest rates, convenience yield and contract expiry; location, quality and timing differ.

**Dynamic hedging** is path-dependent. Futures require margin, and adverse moves trigger calls; insufficient cash can force liquidation at the worst point. Plan hedge ratio, margin and liquidity together, not just theoretical variance.

**Tail protection** conflicts with minimum variance. A minimum-variance hedge cuts everyday volatility but may over-hedge the tail; options preserve upside and pay premium, good for tail protection but costly. The goal decides: lower volatility or floor losses.

**Cross hedging** uses a related but different asset, with more basis risk; correlations can fail under stress and historical correlations cannot be extrapolated.

**Evaluation**: post-hedge volatility, maximum drawdown, basis P&L, margin usage and roll cost. Watching only post-hedge return ignores risk and cost.

**Common misuses**: treating hedging as risk elimination, using historical correlation instead of live basis, ignoring margin and rolls, and over-hedging so the directional exposure flips.

**Finally**, hedging trades a certain cost for an uncertain loss; it is not free insurance. Ratio, instrument and tenor must match the risk source.

## Hedging review checklist

Review a hedge for whether it reduces the intended risk rather than swapping one risk for another:

1. **What is the hedge objective?** Lower volatility, lock a price, protect the tail or raise Sharpe; objectives dictate tools and ratios.
2. **Is the minimum-variance ratio stable?** Cov/Var estimated on a historical window drifts as basis and correlation change; report estimation error.
3. **How large is basis risk?** Futures versus spot, delivery location, credit grade and maturity mismatches create basis; it jumps in stress.
4. **Is tail protection linear?** Short futures fail in an extreme rally; options, dynamic hedging and tail funds have different costs.
5. **Are hedging costs included?** Margin, roll, option premium and liquidity discounts erode returns; ignoring them overstates protection.
6. **Can you fund liquidity and margin calls?** Margin rises in extremes and can force liquidation; stress-test the funding chain.
7. **Does the ratio follow the view?** Tactical deviations from h* are allowed if the reason and drawdown threshold are written down.
8. **Are accounting and tax treatments consistent?** Instrument classification, P&L recognition and period matching affect reported results.

A good hedge is not 'did you buy insurance' but which risk is covered, at what cost, and whether it still works in extremes.

Finally, the hedge plan should state when to stop or adjust: basis beyond a threshold, correlation reversal, insufficient margin or a changed objective. A hedge without exit rules can become a new risk source in stress.

**Minimum action:** write a one-pager for each hedge: target risk, instrument, ratio, basis threshold, margin cap and exit condition; stress-test at three times historical volatility.

**Record:** archive basis and margin data daily so the layer of hedge failure can be identified afterwards.

**In one line:** hedge exit rules matter as much as entry rules.

**Note:** archive hedge ratio and basis together; P&L alone cannot support a review.

**Label:** update stress tests quarterly and include a doubling of margin.

## What would change the conclusion

Hedge-ratio conclusions depend on stable basis and correlation:

1. **Basis is non-stationary.** If spot-futures structure changes, historical h* drifts and the static ratio fails.
2. **Option volatility is mispriced.** If implied volatility is below true tail risk, insurance cost is understated.
3. **Margin is procyclical.** If margin rises in stress, hedgers may be forced to liquidate and amplify risk.
4. **Correlation regimes switch.** If asset-tool correlation reverses in a crisis, linear hedges fail.

**Practical implication:** a hedge plan must state target risk, ratio, basis threshold, margin cap and exit condition; without exit rules, a hedge becomes a new risk source in stress.

**Data note:** compare hedges on total return and all-in cost; price P&L alone misses margin, roll and option premium.

**Scope note:** compare hedges on the same accounting and tax basis; instrument classification affects P&L recognition and period matching.

**Final note:** accounting and tax bases change hedge P&L recognition; compare strategies on the same basis or Sharpe ratios are not comparable.

**Check:** put hedge P&L on the same accounting and tax basis before comparing strategies.

## Reading supplement

Hedge ratio depends on the objective. A minimum-variance ratio stabilises portfolio volatility but may sacrifice tail protection; basis and roll cost change the effective ratio; if the goal is extreme-loss protection, options fit better than linear futures. State the objective function, horizon and acceptable residual risk before choosing the ratio.

<figure>
  <svg role="img" aria-labelledby="fig-inv-041-4-boundary-title fig-inv-041-4-boundary-desc" viewBox="0 0 460 320" width="100%">
    <title id="fig-inv-041-4-boundary-title">Four boundary conditions</title>
    <desc id="fig-inv-041-4-boundary-desc">At least three of four conditions—Hedge ratio, Basis and tails, Data definition, Time window—must hold before extending the conclusion; with fewer than three it remains a hypothesis. Teaching illustration; unit: conditions.</desc>
    <text x="14" y="34" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Boundary check: at least 3 of 4 conditions</text>
    <rect x="14" y="64" width="204" height="66" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="26" y="86" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">01</text>
    <text x="26" y="106" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Hedge ratio</text>
    <text x="26" y="122" font-size="9" fill="var(--muted)" font-family="inherit">holds=1; fails=0</text>
    <rect x="242" y="64" width="204" height="66" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="254" y="86" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">02</text>
    <text x="254" y="106" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Basis and tails</text>
    <text x="254" y="122" font-size="9" fill="var(--muted)" font-family="inherit">holds=1; fails=0</text>
    <rect x="14" y="146" width="204" height="66" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="168" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">03</text>
    <text x="26" y="188" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Data definition</text>
    <text x="26" y="204" font-size="9" fill="var(--muted)" font-family="inherit">holds=1; fails=0</text>
    <rect x="242" y="146" width="204" height="66" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="168" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">04</text>
    <text x="254" y="188" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Time window</text>
    <text x="254" y="204" font-size="9" fill="var(--muted)" font-family="inherit">holds=1; fails=0</text>
    <rect x="14" y="238" width="432" height="40" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="26" y="263" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Count: 0–2 = hypothesis; 3–4 = extendable</text>
    <text x="14" y="312" font-size="8.6" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary: 3/4 conditions must hold (illustrative); sample: teaching assumption; units: conditions</text>
</svg>
  <figcaption>Figure 4:At least three of four conditions—Hedge ratio, Basis and tails, Data definition, Time window—must hold before extending the conclusion; with fewer than three it remains a hypothesis. Teaching illustration; unit: conditions.; sample: teaching assumption (INV-041); units: as labelled in the figure.</figcaption>
</figure>

## Exercises

1. Write the minimum-variance hedge ratio formula.
2. Asset volatility 8%, instrument 10%, correlation 0.8: what is h*?
3. 100% hedge, instrument +10%, asset +8%: what is the net result?
4. What differences create basis risk?
5. What objectives suit linear and non-linear hedges?
6. What is the model risk of dynamic hedging?
7. True or false: 100% hedging is safest. Explain.
8. How is the minimum-variance hedge ratio computed, and why is it usually not 1?
9. Why can basis risk lose money even when the direction call is right?
10. In "Hedge Ratio: Minimum Variance, Basis Risk and Tail Protection": Mark each of the four boundary conditions 0 or 1; if only two hold, write a counterexample that defeats the conclusion.
11. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "Hedge ratio".
12. **Source check.** Return to source [1], OTC derivatives statistics at end-June 2025, and locate one checkable fact about "Hedge ratio" used in "Hedge Ratio: Minimum Variance, Basis Risk and Tail Protection". Record its publication date and definition; if the figure were later revised, identify which conclusion in the article would need rewriting.
13. **Source check (advanced).** In "Hedge Ratio: Minimum Variance, Basis Risk and Tail Protection", which claim does registered core source [1] ("OTC derivatives statistics at end-June 2025") support? State the claim and give two checks for the source's currency and definition.
14. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite INV-014; compare INV-011; neighbours INV-019 and FIN-034. Using the core concepts of "Hedge Ratio: Minimum Variance, Basis Risk and Tail Protection", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**13.** Reference answer: source [1] is Bank for International Settlements, "OTC derivatives statistics at end-June 2025" (https://www.bis.org/publ/otc_hy2512.htm, accessed 2026-11-05), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**14.** Reference answer: Prerequisite INV-014; compare INV-011; neighbours INV-019 and FIN-034. In light of the article's core idea: The hedge ratio (h) is the derivative position relative to the hedged asset.  Also state the boundary or counterexample: The hedge ratio (h) is the derivative position relative to the hedged asset.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Suggested answers

1. h* = Cov(ΔS,ΔF)/Var(ΔF).
2. h* = 0.8×8%/10% = 0.64 using correlation times the volatility ratio.
3. Tool up 10%, asset up 8%, a 100% hedge gives about −2% before basis and costs.
4. Delivery location, quality, timing, storage, transport, rates and convenience yield; any futures-spot difference can shift.
5. Linear hedges suit everyday volatility; options and non-linear tools suit tail protection while preserving upside.
6. The model assumes stable volatility and correlation, which change; path, margin and liquidity add risk.
7. No. A 100% hedge can over-hedge and ignores basis, margin and roll cost; the optimal ratio is usually below 1.
8. Covariance divided by futures variance; when futures are more volatile or correlation is low, h* is below 1.
9. Basis changes create P&L even when direction is right; supply-demand, storage and contract expiry drive it.

## Chapter takeaways

- The minimum-variance hedge ratio is covariance over futures variance, usually below 1.
- Basis risk comes from location, quality, timing and supply-demand; the right direction can still lose.
- Dynamic hedging needs margin and liquidity buffers to avoid forced liquidation at the worst point.
- Minimum variance and tail protection are different goals; options cost more but preserve upside.
- Evaluate post-hedge volatility, drawdown, basis and roll cost, not return alone.

## Related

Prerequisite INV-014; compare INV-011; neighbours INV-019 and FIN-034.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Learning objectives and review path

The registered learning objectives for this entry are collected below so that review can check each one against the text, figures and sources. Every objective should have a corresponding explanation, example or data point in the body rather than a vocabulary definition alone.

- Calculate the minimum-variance hedge ratio.
- Distinguish basis risk from tail risk.
- Choose linear versus non-linear hedging tools.

For review, tick each objective against its paragraph and supporting figure or source in order; if an objective cannot be matched, tighten the claim or add the missing explanation.

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Bank for International Settlements | Supports global OTC derivative notionals, instruments and counterparty structure. |
| [2] OpenStax | Supports risk-return, portfolio variance and correlation. |
| [3] OpenStax | Supports interest-rate risk, duration and repricing risk. |
| [4] OpenStax | Supports CAPM, systematic risk and hedging boundaries. |
| [5] Investor.gov | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] CFA Institute | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “National assessment at the end of lower secondary (BEPC) in Guinea, 10 grade, minimum competency” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Ghana, P6, English, students above minimum competency (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Pupils below minimum reading proficiency at end of primary (%). Low GAML threshold” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Female pupils below minimum reading proficiency at end of primary (%). Low GAML threshold” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-INV-041-01"></div>

A practical audit also separates the hedging decision from the accounting and liquidity constraints around it. The optimal statistical hedge ratio answers only how much variance was reduced in a chosen sample; the investor still has to check contract expiry, roll yield, margin calls, counterparty exposure and whether the hedge instrument matches the actual asset being protected. If cash is needed during a drawdown or the futures curve moves against the position, forced adjustments can overwhelm the variance reduction estimated in calm periods. Writing these operational constraints beside the hedge ratio keeps a statistical estimate from becoming a false sense of protection.

A hedge programme also needs a clear decision calendar so that ratios are not revised in response to every price move. Before each roll, compare the current exposure, the remaining maturity of the hedge and the budget for basis risk, then record whether the ratio is being kept for statistical reasons or adjusted for a change in the underlying business. Separating routine roll decisions from strategic changes prevents small market fluctuations from generating unnecessary trades, while a formal review after a large currency or rate move lets the team update estimates without hindsight. The written record also gives auditors and colleagues a way to see why a position was held, what risk it was meant to reduce and which operational limits were binding.

## Sources

1. Bank for International Settlements, *OTC derivatives statistics at end-June 2025*. Bank for International Settlements, accessed 2026-11-05. <https://www.bis.org/publ/otc_hy2512.htm>
2. Julie Dahlquist; Rainford Knight, *Principles of Finance 2e, 15.1 Risk and Return to an Individual Asset*. OpenStax, accessed 2026-10-30. <https://openstax.org/books/principles-finance-2e/pages/15-1-risk-and-return-to-an-individual-asset>
3. Julie Dahlquist; Rainford Knight, *Principles of Finance 2e, 10.4 Risks of Interest Rates and Default*. OpenStax, accessed 2026-11-03. <https://openstax.org/books/principles-finance-2e/pages/10-4-risks-of-interest-rates-and-default>
4. Julie Dahlquist; Rainford Knight, *Principles of Finance 2e, 15.3 The Capital Asset Pricing Model (CAPM)*. OpenStax, accessed 2026-10-30. <https://openstax.org/books/principles-finance-2e/pages/15-3-the-capital-asset-pricing-model-capm>
5. U.S. Securities and Exchange Commission. *Investor.gov*. Investor.gov. <https://www.investor.gov/> (accessed 2026-11-25)
6. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed 2026-11-25)
7. World Bank. *National assessment at the end of lower secondary (BEPC) in Guinea, 10 grade, minimum competency — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.15_GIN.LEAR.TEST.BEPC.MIN> (accessed 2026-12-19)
8. World Bank. *National assessment for learning outcomes in Ghana, P6, English, students above minimum competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.6_GHA.LEAR.TEST.P6.ENG.ABOV.MIN> (accessed 2026-12-19)
9. World Bank. *Pupils below minimum reading proficiency at end of primary (%). Low GAML threshold — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.LPV.PRIM.LD> (accessed 2026-12-19)
10. World Bank. *Female pupils below minimum reading proficiency at end of primary (%). Low GAML threshold — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.LPV.PRIM.LD.FE> (accessed 2026-12-19)
