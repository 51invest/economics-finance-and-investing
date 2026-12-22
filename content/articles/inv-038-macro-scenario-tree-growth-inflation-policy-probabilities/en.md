---
lang: en
title: 'The Macro Scenario Tree: Probabilities for Growth, Inflation and Policy Paths'
slug: macro-scenario-tree-growth-inflation-policy-probabilities
summary: >-
  A macro forecast is not a point but a scenario tree: growth, inflation and
  policy each have paths, and probabilities determine expected value and tail
  risk. Writing scenarios as a tree shows where a forecast can go wrong.
---


## Definition and intuition

A **scenario tree** decomposes macro outcomes into branches. The first layer is growth (high, base, low), the second inflation (high, low), the third policy (tight, easy), each with a probability and asset response.

A scenario tree does not forecast one future; it says 'if A, then B; if C, then D'. Its value is **conditioning**: policy response, asset correlations and tail losses sit in one framework.

Steps: identify key variables, set branches, assign probabilities, map asset returns and check consistency. Probabilities need not be precise but must be rankable and weightable[1][2].

## Formal expression and worked example

Suppose three scenarios: soft landing (3% growth, 2.5% inflation, neutral policy) with 50% probability and 8% portfolio return; stagflation (1% growth, 4% inflation, tight policy) with 30% and −6%; recession (−1% growth, 1% inflation, easy policy) with 20% and −12%.

Expected return is `0.5×8% + 0.3×(−6%) + 0.2×(−12%) = −0.2%`. The expected value is near zero but the tail loss is 12%; with leverage, the tail is larger.

If probabilities shift to 70/20/10, expected return is 2.4%, but stagflation and recession can still cause large drawdowns. Read both expected value and the worst branch, not only the weighted average. All numbers are teaching assumptions.

## Three checks

**Check 1: are tails covered?** Covering only soft landing and recession misses stagflation and underprices the policy dilemma; use at least growth, inflation and policy dimensions.

**Check 2: do probabilities sum to 100%?** If they exceed or fall short, scenarios overlap or leak.

**Check 3: is asset mapping reasonable?** Stock-bond-commodity correlations change by scenario; do not assume historical correlations hold.

Update the tree regularly: after data, policy and market pricing change, reassess probabilities and branches, or the tree becomes a stale narrative[3][4].

## Figures

<figure>
<svg role="img" aria-labelledby="fig-macro-scenario-tree-growth-inflation-policy-probabilities-1-title fig-macro-scenario-tree-growth-inflation-policy-probabilities-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-macro-scenario-tree-growth-inflation-policy-probabilities-1-title">From growth to asset response</title>
<desc id="fig-macro-scenario-tree-growth-inflation-policy-probabilities-1-desc">Four layers: growth, inflation, policy, asset returns.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Macro scenario tree</text>
<text x="24" y="54" font-size="11" text-anchor="start">Growth, inflation, policy and asse</text>
<text x="24" y="68" font-size="11" text-anchor="start">t response.</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">Growth</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">3%/-1%</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">Inflation</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">2.5%/4%</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">Policy</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">Neutral/tight</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">Assets</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">8%/-12%</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">Teaching diagram, no statistical data.</text>
</g>
</svg>
<figcaption>Figure 1: from growth to asset response; teaching diagram.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-macro-scenario-tree-growth-inflation-policy-probabilities-2-title fig-macro-scenario-tree-growth-inflation-policy-probabilities-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-macro-scenario-tree-growth-inflation-policy-probabilities-2-title">Probability-weighted returns</title>
<desc id="fig-macro-scenario-tree-growth-inflation-policy-probabilities-2-desc">Scenario probabilities and portfolio returns.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Probabilities and returns across three</text>
<text x="24" y="49" font-size="16" text-anchor="start">scenarios</text>
<text x="24" y="54" font-size="11" text-anchor="start">Soft landing 50%/8%; stagflation 3</text>
<text x="24" y="68" font-size="11" text-anchor="start">0%/−6%; recession 20%/−12%.</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">Soft landing</text>
<rect x="178" y="78" width="240" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">8%</text>
<text x="20" y="145" font-size="12">Stagflation</text>
<rect x="178" y="126" width="180" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">-6%</text>
<text x="20" y="193" font-size="12">Recession</text>
<rect x="178" y="174" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="191" font-size="12" font-weight="700">-12%</text>
<text x="24" y="292" font-size="11" text-anchor="start">Teaching assumptions; units: % and return.</text>
</g>
</svg>
<figcaption>Figure 2: probability-weighted returns; teaching assumptions.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-macro-scenario-tree-growth-inflation-policy-probabilities-3-title fig-macro-scenario-tree-growth-inflation-policy-probabilities-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-macro-scenario-tree-growth-inflation-policy-probabilities-3-title">Two-dimensional matrix of macro states</title>
<desc id="fig-macro-scenario-tree-growth-inflation-policy-probabilities-3-desc">Axes: growth and inflation; quadrants map to goldilocks, overheating, recession and stagflation.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Four macro states by growth and inflation</text>
<text x="24" y="54" font-size="11" text-anchor="start">High growth with low inflation is </text>
<text x="24" y="68" font-size="11" text-anchor="start">most favourable; low growth with h</text>
<text x="24" y="82" font-size="11" text-anchor="start">igh inflation is the toughest.</text>
<text x="40" y="68" font-size="11">High growth</text>
<text x="40" y="286" font-size="11">Low growth</text>
<text x="110" y="314" font-size="11" text-anchor="middle">Low inflation</text>
<text x="500" y="314" font-size="11" text-anchor="middle">High inflation</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">Goldilocks</text>
<text x="108" y="130" font-size="11" text-anchor="start">High growth, low inflation</text>
<text x="108" y="170" font-size="11" font-weight="700">Risk-on</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">Overheating</text>
<text x="350" y="130" font-size="11" text-anchor="start">High growth, high inflation</text>
<text x="350" y="170" font-size="11" font-weight="700">Tight policy</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">Recession</text>
<text x="108" y="244" font-size="11" text-anchor="start">Low growth, low inflation</text>
<text x="108" y="284" font-size="11" font-weight="700">Risk-off</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">Stagflation</text>
<text x="350" y="244" font-size="11" text-anchor="start">Low growth, high inflation</text>
<text x="350" y="284" font-size="11" font-weight="700">Dilemma</text>
</g>
</svg>
<figcaption>Figure 3: two-dimensional matrix of macro states; comparison and classification diagram.</figcaption>
</figure>

Figure 1 links growth, inflation, policy and asset responses. Figure 2 compares probabilities and returns across three scenarios. Figure 3 uses growth and inflation axes to mark four macro states. All numbers are teaching assumptions.

## Conditions, boundaries and common mistakes

**Boundary 1: probabilities are not exact science.** Macro probabilities come from judgement and models and differ across institutions; disclose assumptions and sensitivities.

**Boundary 2: scenarios are not forecasts.** A tree describes possibilities, not outcomes; the base case is not destiny.

**Boundary 3: policy responses are non-linear.** Central banks may tighten more than expected when inflation is high and ease more in recession; include 'policy surprise' branches.

**Mistake 1: more scenarios are better.** Too many branches dilute probability and add complexity; focus on key variables and non-linear risk.

**Mistake 2: a positive expected return makes tails irrelevant.** Survival depends on the worst scenario; leverage and liquidity amplify tail losses.

## Deeper note: scenario trees, conditional probabilities and asset mapping

**A scenario tree is not a forecast but structured uncertainty.** Choose two or three key variables (growth, inflation, policy), give each three states, and combine them into scenarios; each scenario needs triggers, a time window and observable indicators, not just 'bull/base/bear' labels.

**Probabilities must be calibrated.** Subjective probabilities are overconfident; anchor on historical frequencies, option-implied distributions, analyst dispersion and macro models, then adjust for current information. Precision is not required, but comparability and updatability are.

**Conditional probabilities** are more useful than unconditional ones. The probability of higher inflation given higher growth, or lower growth given tighter policy, is what asset mapping needs; treating variables as independent understates tail combinations.

**Asset mapping** must spell out the transmission chain: growth to earnings, valuation, rates, FX and credit spreads. Which assets gain or lose in each scenario, and which are non-linear; in stagflation, equities and bonds may fall together while commodities and inflation-linked bonds do relatively better.

**Update mechanism**: adjust probabilities monthly or quarterly with data, and record why; do not change probabilities because prices moved, or change data because the narrative did. Bayesian updating requires priors, likelihoods and posteriors to be written down.

**Hedging and positioning**: scenario probabilities inform tilts and tail hedges, not all-or-nothing bets. If a scenario's probability rises but is already priced, do not adjust much; if probability is low but loss is large, tail hedges still pay.

**Common misuses**: treating scenarios as forecasts, making up probabilities, assuming independence, ignoring transmission lags, and rewriting scenarios with hindsight. The value is thinking ahead, not calculating the future.

**Finally**, connect the tree to the IPS risk budget: each scenario's loss must stay within tolerance; if not, adjust positions or hedges before debating the view.

## Scenario-tree review checklist

Review a macro scenario tree for coherent probabilities and mappings, not for elegant branches:

1. **Are branches exhaustive and mutually exclusive?** Growth, inflation and policy combinations should cover the main outcomes; omitting 'low growth plus high inflation' understates the tail.
2. **Do probabilities sum to one?** Conditional probabilities multiply along the tree; adding branch probabilities directly is a common error.
3. **Where do probabilities come from?** Historical frequency, market pricing, expert judgement or a model; calibration differs by source.
4. **Is asset mapping conditional?** The same asset earns different returns in different scenarios; specify rates, credit spreads, FX and commodities.
5. **Do correlations shift with the scenario?** In crises stocks and bonds can fall together, commodities and the dollar can co-move; calm-period matrices understate losses.
6. **Is policy endogenous?** Fiscal and central-bank responses switch between growth and inflation; a fixed policy branch misses feedback.
7. **Are there falsifiable triggers?** Each branch needs indicators and review dates; otherwise the tree becomes storytelling.
8. **How is the weighted result used?** Report expected return, tail loss and hedge ratio separately; a mean alone hides the path.

Quality lies in calibration, conditional mapping and updatability, not the number of branches.

The review should also record what happened since the last update: which branch occurred, whether probabilities were calibrated and whether asset mappings diverged. Only after scoring does a scenario tree become an improvable tool rather than a forecast story.

**Minimum action:** give each branch one observable indicator and a review date, update probabilities quarterly, and delete branches without triggers.

**Record:** keep the prior version and actual outcome at each update so probabilities can be calibrated.

**In one line:** probabilities must be scorable after the fact.

**Note:** archive prior versions or calibration is impossible.

## What would change the conclusion

A scenario tree works only if probabilities and mappings hold:

1. **Branch probabilities are correlated.** If growth and inflation branches are not independent, simple multiplication understates joint probability.
2. **Asset responses are non-linear.** If options, credit and liquidity behave non-linearly in extremes, linear mapping mis-sizes hedges.
3. **The policy regime changes.** If central-bank or fiscal rules shift, historical conditional probabilities fail.
4. **The tail is missing.** If the tree lacks 'low growth plus high inflation plus a credit event', expected return is overstated.

**Practical implication:** a scenario tree is for preparation, not prediction; every branch needs triggers, asset mapping and a review date, or it is only storytelling.

**Data note:** label probability sources and update dates; map assets with total return and a common currency to avoid FX and dividend confusion.

**Scope note:** version the scenario tree; keep the old probabilities, branches and mappings at each update or posterior calibration is impossible.

**Final note:** version control is part of calibration; without old probabilities, there is no way to tell whether forecasting improved.

## Exercises

1. Build a three-layer growth-inflation-policy scenario tree.
2. 50% probability 8% return, 30% at −6%, 20% at −12%: what is expected return?
3. If probabilities become 70/20/10, what is expected return?
4. Why should the tree cover stagflation?
5. What does a probability sum other than 100% indicate?
6. How do policy surprises enter the tree?
7. True or false: positive expected return makes tails irrelevant. Explain.
8. How should scenario probabilities be calibrated, and why not rely on subjective judgement alone?
9. Why can equities and bonds fall together in stagflation?
10. **Source comparison.** Compare source [1], Principles of Finance 2e, 18.5 Forecasting Cash Flow and Assessing the Value of Growth, with source [2] on the same event: how do their definitions, periods or emphases differ, and which difference would change your judgment?
11. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "Macro scenarios".
12. **Source check (advanced).** In "The Macro Scenario Tree: Probabilities for Growth, Inflation and Policy Paths", which claim does registered core source [1] ("Principles of Finance 2e, 18.5 Forecasting Cash Flow and Assessing the Value of Growth") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite INV-005; compare ECO-039; neighbours INV-004 and FIN-034. Using the core concepts of "The Macro Scenario Tree: Probabilities for Growth, Inflation and Policy Paths", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**12.** Reference answer: source [1] is OpenStax, "Principles of Finance 2e, 18.5 Forecasting Cash Flow and Assessing the Value of Growth" (https://openstax.org/books/principles-finance-2e/pages/18-5-forecasting-cash-flow-and-assessing-the-value-of-growth, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Prerequisite INV-005; compare ECO-039; neighbours INV-004 and FIN-034. In light of the article's core idea: A scenario tree decomposes macro outcomes into branches.  Also state the boundary or counterexample: A scenario tree decomposes macro outcomes into branches.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Suggested answers

1. Growth (high/mid/low) × inflation (high/mid/low) × policy (loose/mid/tight) gives 27 states; merge into 6-8 economically meaningful scenarios, each with trigger indicators.
2. Expected return = 0.5×8% + 0.3×(−6%) + 0.2×(−12%) = 4% − 1.8% − 2.4% = −0.2%.
3. 0.7×8% + 0.2×(−6%) + 0.1×(−12%) = 5.6% − 1.2% − 1.2% = 3.2%.
4. Stagflation is falling growth with rising inflation, so stocks and bonds can fall together; omitting it understates tail correlation.
5. Probabilities not summing to 100% mean scenarios are incomplete or a state is missing; fill the gap or put the remainder in 'other'.
6. Policy surprises as a separate node: hikes/cuts, fiscal expansion/contraction, regulatory change; assign probabilities and triggers.
7. No. Positive expected return can be offset by a small-probability large loss; watch tail loss, drawdown and risk budget.
8. Anchor on historical frequency, option-implied distributions, analyst dispersion and macro models, then adjust for current information; pure subjectivity is overconfident.
9. In stagflation, higher inflation lifts rates and cuts valuations while weaker growth cuts earnings, so both fall; commodities and inflation-linked bonds do relatively better.

## Chapter takeaways

- A scenario tree structures growth, inflation and policy uncertainty; it is not a forecast.
- Probabilities should be calibrated with history, option-implied distributions and models, then updated.
- Conditional probabilities map to assets better than unconditional ones.
- Each scenario needs a transmission chain, winners/losers and tail loss.
- Scenario losses must fit the IPS risk budget; otherwise adjust positions first.

<figure>
  <svg role="img" aria-labelledby="inv-038-en-fig4-title inv-038-en-fig4-desc" viewBox="0 0 460 300" width="100%">
    <title id="inv-038-en-fig4-title">Boundary check card</title>
    <desc id="inv-038-en-fig4-desc">Four conditions check Macro scenarios, Probability weighting, Consistent definitions, Enough time window; at least three of four must hold before extending the conclusion to a new setting.</desc>
    <rect x="14" y="8" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="12" font-weight="700" fill="var(--text)">At least three of four before extrapolating</text>
  <rect x="14" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="74" font-size="10" font-weight="700" fill="var(--accent)">Check 1</text>
    <foreignObject x="24" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Macro scenarios</div></foreignObject>
  <rect x="244" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="74" font-size="10" font-weight="700" fill="var(--accent)">Check 2</text>
    <foreignObject x="254" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Probability weighting</div></foreignObject>
  <rect x="14" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="194" font-size="10" font-weight="700" fill="var(--accent)">Check 3</text>
    <foreignObject x="24" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Consistent definitions</div></foreignObject>
  <rect x="244" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="194" font-size="10" font-weight="700" fill="var(--accent)">Check 4</text>
    <foreignObject x="254" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Enough time window</div></foreignObject>
  </svg>
  <figcaption>Figure 4：Boundary check card。 Four conditions check Macro scenarios, Probability weighting, Consistent definitions, Enough time window; at least three of four must hold before extending the conclusion to a new setting. Teaching decision diagram.</figcaption>
</figure>

### Decision sheet: Macro scenarios, Probability weighting and the institutional boundary on one table

This portfolio sheet starts with constraints, not views. For “The Macro Scenario Tree: Probabilities for Growth, Inflation and Policy Paths”, ask what the liabilities, horizon, tax base and tradable universe are, and in which account and horizon “Macro scenarios” and “Probability weighting” are compared. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion.

First, the scope of Macro scenarios: total return or price return, before or after tax, local currency or foreign currency? “treating correlation as causation” usually puts returns from different accounts and horizons into one table. Align currency, fees and rebalancing frequency before ranking.

Next, the relationship between Probability weighting and the institutional boundary: how much risk budget, correlation, liquidity and trading cost change, and which portfolio line absorbs the effect. If a link is only an assumption, mark it; do not present it as a realised fact.

INV-038: Then, the worked example: copy the currency, fees, rebalancing frequency and original values into one table and recompute, then change one parameter to see whether the result flips. If the result holds only under one assumption, put that assumption in the header; a conclusion that flips with the assumption is a scenario, not an allocation rule.

INV-038: Finally, the refutation: if correlation rises, liquidity falls or after-tax return is eaten by fees, does the advantage of Macro scenarios survive? Write the switch condition into the sheet, so you know when to trim, switch or do nothing.

INV-038: Bring liabilities and horizon back. Long liabilities with short-duration assets, or floating liabilities with fixed income, can make an “average return” fail at the wrong moment. The sheet needs a cash-flow maturity ladder, not only expected return and volatility.

INV-038: If only one line can survive, keep the rebalancing rule for the institutional boundary: which signal triggers, how often to check, and the trading-cost cap. Compress the rest, but not this line; it decides whether the allocation can be executed consistently.

INV-038: This sheet is not a one-off exercise. Whenever a new number appears, return to the Macro scenarios or the institutional boundary cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

INV-038: When archiving the sheet for “The Macro Scenario Tree: Probabilities for Growth, Inflation and Policy Paths”, write the Macro scenarios and the institutional boundary headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

INV-038: How to use the source: see the full citation at the end of the article. It supports the method or scope, not an investment recommendation. Cite author, title, year and access date in full, and do not treat a historical example as future return.

## Related

Prerequisite INV-005; compare ECO-039; neighbours INV-004 and FIN-034.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Supports scenario forecasting, cash flow and valuation analysis. |
| [2] International Monetary Fund | Supports WEO assumptions, data conventions and forecasting practices. |
| [3] Board of Governors of the Federal Reserve System | Supports stress-test scenario design with severe but plausible paths. |
| [4] Bank for International Settlements | Supports monetary-policy lessons, inflation and policy-space analysis. |
| [5] Investor.gov | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] CFA Institute | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Expense (current LCU)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “GNI growth (annual %)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Population growth (annual %)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Rural population growth (annual %)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Urban population growth (annual %)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-INV-038-01"></div>

## Sources

1. OpenStax, *Principles of Finance 2e, 18.5 Forecasting Cash Flow and Assessing the Value of Growth*. OpenStax, accessed 2026-10-30. <https://openstax.org/books/principles-finance-2e/pages/18-5-forecasting-cash-flow-and-assessing-the-value-of-growth>
2. International Monetary Fund, *World Economic Outlook (WEO) Database: Assumptions and Data Conventions*. International Monetary Fund, accessed 2026-10-30. <https://www.imf.org/en/Publications/WEO/weo-database/assumptions-and-data-conventions>
3. Board of Governors of the Federal Reserve System, *2026 Stress Test Scenarios*. Board of Governors of the Federal Reserve System, accessed 2026-10-30. <https://www.federalreserve.gov/publications/2026-stress-test-scenarios.htm>
4. Bank for International Settlements, *Annual Economic Report 2024, II. Monetary policy in the 21st century: lessons learned and challenges ahead*. Bank for International Settlements, accessed 2026-11-23. <https://www.bis.org/publications/aer-2024/monetary-policy-21st-century-lessons-learned-challenges-ahead>
5. U.S. Securities and Exchange Commission. *Investor.gov*. Investor.gov. <https://www.investor.gov/> (accessed 2026-11-25)
6. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed 2026-11-25)
7. World Bank. *Expense (current LCU) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/GC.XPN.TOTL.CN> (accessed 2026-12-19)
8. World Bank. *GNI growth (annual %) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.GNP.MKTP.KD.ZG> (accessed 2026-12-19)
9. World Bank. *Population growth (annual %) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SP.POP.GROW> (accessed 2026-12-19)
10. World Bank. *Rural population growth (annual %) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SP.RUR.TOTL.ZG> (accessed 2026-12-19)
11. World Bank. *Urban population growth (annual %) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SP.URB.GROW> (accessed 2026-12-19)
