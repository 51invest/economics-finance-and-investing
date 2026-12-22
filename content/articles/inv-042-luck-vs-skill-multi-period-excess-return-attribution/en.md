---
lang: en
title: 'Luck versus Skill: Evidence from Multi-Period Excess Returns'
slug: luck-vs-skill-multi-period-excess-return-attribution
summary: >-
  One year of outperformance may be luck; a decade of consistent outperformance
  may be skill. Separating luck from skill needs sample length, t-statistics,
  persistence and attribution, not cumulative return alone.
---


## Definition and intuition

**Luck** is random outcome; **skill** is sustainable, repeatable decision quality. To separate them, look at whether outperformance is stable, explainable and repeatable, not just how much it earned.

Three tools: the **t-statistic** (mean excess return / standard deviation / √periods), **performance persistence** (do past winners keep winning), and **attribution** (does excess return come from stock selection, industry, factors or leverage).

A t-value above 2 is usually statistically significant but not proof of skill: a favourable style period can produce a high t. Attribution and persistence separate style beta from true alpha[1][2].

## Formal expression and worked example

Suppose a fund has 3% annual excess return over 10 years and 6% tracking error. The t-value is about `3%/6%×√10 = 1.58`, below 2 and not significant; the zero-luck hypothesis cannot be rejected.

With 20 years of 3% excess and 6% tracking error, the t-value is about 2.24, significant; but if the excess comes mainly from small-cap and value factors, attribution may show only 1% alpha and the rest style exposure.

If the fund outperforms for five years and underperforms for five, persistence fails; if it outperforms across different markets and industries, the skill evidence is stronger. All numbers are teaching assumptions.

## Three checks

**Check 1: sample length.** Short records are noisy; cover at least a full cycle and different market environments.

**Check 2: benchmark and style.** A wrong benchmark creates fake alpha; use multi-factor models to strip style, size, industry and leverage.

**Check 3: persistence and repeatability.** Does the same team, process and constraints persist; staff, size and strategy changes alter skill.

Evaluate statistical significance, economic significance and explainability together; cumulative return or Sharpe alone misleads through luck and style[3][4].

## Figures

<figure>
<svg role="img" aria-labelledby="fig-luck-vs-skill-multi-period-excess-return-attribution-1-title fig-luck-vs-skill-multi-period-excess-return-attribution-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-luck-vs-skill-multi-period-excess-return-attribution-1-title">From excess return to skill evidence</title>
<desc id="fig-luck-vs-skill-multi-period-excess-return-attribution-1-desc">Four steps: excess return, t-value, attribution, persistence.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Luck-versus-skill evidence chain</text>
<text x="24" y="54" font-size="11" text-anchor="start">Excess return, t-value, attributio</text>
<text x="24" y="68" font-size="11" text-anchor="start">n and persistence.</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">Excess</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">3%</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">t-value</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">1.58</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">Attribution</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">Style/alpha</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">Persistence</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">10 years</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">Teaching diagram, no statistical data.</text>
</g>
</svg>
<figcaption>Figure 1: from excess return to skill evidence; teaching diagram.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-luck-vs-skill-multi-period-excess-return-attribution-2-title fig-luck-vs-skill-multi-period-excess-return-attribution-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-luck-vs-skill-multi-period-excess-return-attribution-2-title">Sample length and significance</title>
<desc id="fig-luck-vs-skill-multi-period-excess-return-attribution-2-desc">t-values for two sample lengths with the same excess and tracking error.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">t-values over 10 and 20 years</text>
<text x="24" y="54" font-size="11" text-anchor="start">10 years 1.58; 20 years 2.24.</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">10 years</text>
<rect x="178" y="78" width="253.92857142857142" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">1.58</text>
<text x="20" y="145" font-size="12">20 years</text>
<rect x="178" y="126" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">2.24</text>
<text x="24" y="292" font-size="11" text-anchor="start">Teaching assumptions; unit: t-value.</text>
</g>
</svg>
<figcaption>Figure 2: sample length and significance; teaching assumptions.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-luck-vs-skill-multi-period-excess-return-attribution-3-title fig-luck-vs-skill-multi-period-excess-return-attribution-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-luck-vs-skill-multi-period-excess-return-attribution-3-title">Two-dimensional matrix of performance evidence</title>
<desc id="fig-luck-vs-skill-multi-period-excess-return-attribution-3-desc">Axes: statistical and economic significance; quadrants map to credible, weak evidence, noise and suspicious.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Four performance cases by statistical and</text>
<text x="24" y="49" font-size="16" text-anchor="start">economic significance</text>
<text x="24" y="54" font-size="11" text-anchor="start">Both significant is most credible;</text>
<text x="24" y="68" font-size="11" text-anchor="start"> statistically significant but eco</text>
<text x="24" y="82" font-size="11" text-anchor="start">nomically weak may be noise.</text>
<text x="40" y="68" font-size="11">Statistically significant</text>
<text x="40" y="286" font-size="11">Statistically weak</text>
<text x="110" y="314" font-size="11" text-anchor="middle">Economically weak</text>
<text x="500" y="314" font-size="11" text-anchor="middle">Economically strong</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">Weak evidence</text>
<text x="108" y="130" font-size="11" text-anchor="start">Significant, weak economics</text>
<text x="108" y="170" font-size="11" font-weight="700">Large sample</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">Credible</text>
<text x="350" y="130" font-size="11" text-anchor="start">Both significant</text>
<text x="350" y="170" font-size="11" font-weight="700">Skill</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">Noise</text>
<text x="108" y="244" font-size="11" text-anchor="start">Neither significant</text>
<text x="108" y="284" font-size="11" font-weight="700">Luck</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">Suspicious</text>
<text x="350" y="244" font-size="11" text-anchor="start">Weak stats, strong economics</text>
<text x="350" y="284" font-size="11" font-weight="700">Tail/leverage</text>
</g>
</svg>
<figcaption>Figure 3: two-dimensional matrix of performance evidence; comparison and classification diagram.</figcaption>
</figure>

Figure 1 links excess return, t-value, attribution and persistence into an evidence chain. Figure 2 compares t-values over 10 and 20 years. Figure 3 uses statistical and economic significance axes to mark four performance cases. All numbers are teaching assumptions.

## Conditions, boundaries and common mistakes

**Boundary 1: significance is not skill.** Sample selection, survivorship bias and multiple testing create false significance; correct for them.

**Boundary 2: alpha may be risk.** Leverage, illiquidity, tail risk and option-selling can produce high returns while hiding risk.

**Boundary 3: skill decays.** Scale, competition and staff turnover reduce alpha; history does not extrapolate linearly.

**Mistake 1: three consecutive winning years prove skill.** Three years are too short and noisy; use longer periods and attribution.

**Mistake 2: a high Sharpe means high skill.** Sharpe can be flattered by tail-selling, smoothed valuations and leverage; read tails and non-linear risk.

## Deeper note: multi-period performance, skill tests and noise

**One period's excess return cannot separate luck from skill.** A strategy beating by 10% in a year may reflect beta, style, sector concentration or luck; look at multiple periods, different environments and risk-adjusted stability.

**Skill tests** use three kinds of evidence: first, persistent excess return after style and beta; second, an explainable process (research, portfolio construction, risk control); third, reproducible decision records (ex-ante judgements versus outcomes). Missing one leaves luck plausible.

**Statistical significance** is hard in multi-period performance. With 3% annual excess and 8% volatility, about seven years are needed for one standard error; small capacity and short samples weaken conclusions. Do not rely on t-statistics alone; weigh economic meaning and out-of-sample evidence.

**Survivorship bias** inflates skill. Failed funds exit databases, leaving a higher average; backfill and selection biases add. Ask whether the sample contains disappeared funds, strategies and accounts.

**Attribution**: excess return comes from beta, style, sector, selection, timing and leverage. Only alpha after removing style and beta may be skill, but attribution models have errors and the residual is not 'pure skill'.

**Multi-period stability**: rolling windows, different environments (bull, bear, high and low volatility) and different asset sizes. A strategy that works only in one environment is environment-dependent, not stable alpha.

**Common misuses**: treating one-year ranking as skill, backtests as live results, survivor samples as the population, and attribution residuals as alpha.

**Finally**, separating luck from skill is a probability judgement, not a binary verdict; report confidence intervals, sample length and environment dependence rather than canonising or dismissing.

## Skill-versus-luck checklist

To judge whether performance is luck or skill, do not rely on a t-statistic alone. Split eight questions:

1. **Is the sample long and independent enough?** Short samples, few trades and overlapping holdings overstate significance; use rolling windows and out-of-sample tests.
2. **Is the benchmark style-matched?** A wrong benchmark turns beta into alpha; run factor attribution first, then inspect residuals.
3. **Is the t-statistic adjusted for multiple testing?** Picking the best of many strategies can produce t=2 from data snooping; report the number of trials.
4. **Is performance persistent?** Do past winners keep winning; persistence tests are closer to skill than a single-period t-stat.
5. **Does attribution explain most of the return?** Split selection, industry, factors, leverage and timing; the unexplained residual is the alpha candidate.
6. **Is survivorship bias possible?** Failed funds leave databases and flatter average performance; use the full fund universe.
7. **Is the economic logic testable?** Skill should have a repeatable process and an explicable edge; pure data mining rarely persists.
8. **Is Bayesian shrinkage sensible?** Combine priors with the sample to avoid extreme estimates, especially with short track records.

Skill is not 'won once' but repeatable positive excess return after a sensible benchmark, full sample and multiple-testing correction.

Finally, turn 'skill' into a manageable process: decision records, ex-ante hypotheses, ex-post review and an independent benchmark. Performance without a process is hard to separate from skill, style exposure and one-off luck, even with a high t-statistic.

**Minimum action:** keep a strategy file with each decision's ex-ante hypothesis, benchmark, number of trials and ex-post result; run an out-of-sample test quarterly and report t-statistics with multiple-testing correction.

**Record:** keep failed strategies in the sample; counting only winners repeats survivorship bias. Add a 'no-skill' benchmark, and do not pay active fees unless the strategy beats it consistently.

**In one line:** skill is process plus out-of-sample evidence, not one high t-statistic.

**Note:** keep failed strategies in the sample; counting winners repeats survivorship bias and cannot identify skill.

**Label:** require at least three years out-of-sample including a stress period; otherwise it is unverified excess return, not repeatable skill, and no active fee should be paid.

## What would change the conclusion

Skill judgements depend on benchmark, sample and multiple testing:

1. **Wrong benchmark.** If the benchmark is not style-matched, beta is read as alpha.
2. **Survivorship bias.** If failed funds leave the sample, average performance is overstated.
3. **Multiple testing.** If the best of many strategies is selected, t=2 may be data snooping.
4. **Capacity constraints.** If strategy capacity is small, returns decay with scale and history cannot be extrapolated.
5. **Incomplete attribution.** If leverage, shorting and derivatives are not separated, residual alpha is contaminated.

**Practical implication:** skill assessment should be procedural: ex-ante hypotheses, an independent benchmark, out-of-sample tests and multiple-testing correction; a high t-statistic without process does not justify active fees.

**Data note:** use net-of-fee returns, the full fund universe and a style-matched benchmark; gross returns and survivor samples overstate skill.

**Scope note:** report the number of trials and the strategy universe; a final t-statistic alone cannot show significance after multiple-testing correction.

**Final note:** report the total number of trials, not only the final t-statistic; otherwise significance after multiple testing cannot be judged.

**Check:** report total trial counts and net-of-fee returns, not only the final t-statistic.

## Exercises

1. Define the difference between luck and skill.
2. Excess 3%, tracking error 6%, 10 years: what is the approximate t-value?
3. Same data over 20 years: what is the t-value?
4. Why can a significant t still not prove skill?
5. How does attribution separate style from alpha?
6. What causes skill decay?
7. True or false: three consecutive winning years prove skill. Explain.
8. Which three kinds of evidence are needed to judge skill, and why are all three necessary?
9. Why does 3% annual excess with 8% volatility need about seven years for one standard error?
10. **Source check.** Return to source [1], Global Investment Performance Standards (GIPS), and locate one checkable fact about "Performance attribution" used in "Luck versus Skill: Evidence from Multi-Period Excess Returns". Record its publication date and definition; if the figure were later revised, identify which conclusion in the article would need rewriting.
11. **Transfer.** Apply the mechanism of "Performance attribution" from "Luck versus Skill: Evidence from Multi-Period Excess Returns" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
12. **Source check (advanced).** In "Luck versus Skill: Evidence from Multi-Period Excess Returns", which claim does registered core source [1] ("Global Investment Performance Standards (GIPS)") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite INV-009; compare INV-040; neighbours MKT-030 and FIN-006. Using the core concepts of "Luck versus Skill: Evidence from Multi-Period Excess Returns", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**12.** Reference answer: source [1] is CFA Institute, "Global Investment Performance Standards (GIPS)" (https://rpc.cfainstitute.org/gips-standards, accessed 2026-11-21), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Prerequisite INV-009; compare INV-040; neighbours MKT-030 and FIN-006. In light of the article's core idea: Luck is random outcome; skill is sustainable, repeatable decision quality.  Also state the boundary or counterexample: Luck is random outcome; skill is sustainable, repeatable decision quality.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Further reading: the skill-measurement literature

**Grinold-Kahn's fundamental law** decomposes the information ratio into 'information coefficient × breadth': better forecasts and more independent bets raise the ratio. It explains why high-turnover strategies may look skilled while costs and capacity offset the gain.

**The Sharpe ratio** measures risk-adjusted return but cannot separate skill from luck; it needs multiple periods, out-of-sample evidence and confidence intervals. **Bailey and López de Prado's deflated Sharpe** adjusts significance for multiple testing and backtest selection, reminding us that after many trials the best backtest is easily 'significant'.

**Skill-persistence research** finds weak persistence in fund alpha; a few top funds sustain alpha, but most past winners mean-revert. Check manager changes, capacity changes and style drift.

**Reading suggestion**: combine the fundamental law, deflated Sharpe and multi-period attribution into a forecast-portfolio-test chain, not a single t-statistic.

## Chapter takeaways

- One period's excess return cannot separate luck from skill; use multiple periods, environments and risk adjustment.
- Skill needs three kinds of evidence: persistent alpha, an explainable process and reproducible decision records.
- Statistical significance is hard in multi-period performance; weigh economic meaning and out-of-sample evidence.
- Survivorship, backfill and attribution residuals inflate skill.
- Conclude with probability, confidence intervals and environment dependence.

<figure>
  <svg role="img" aria-labelledby="inv-042-en-fig4-title inv-042-en-fig4-desc" viewBox="0 0 460 300" width="100%">
    <title id="inv-042-en-fig4-title">Boundary check card</title>
    <desc id="inv-042-en-fig4-desc">Four conditions check Performance attribution, Luck and skill, Consistent definitions, Enough time window; at least three of four must hold before extending the conclusion to a new setting.</desc>
    <rect x="14" y="8" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="12" font-weight="700" fill="var(--text)">At least three of four before extrapolating</text>
  <rect x="14" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="74" font-size="10" font-weight="700" fill="var(--accent)">Check 1</text>
    <foreignObject x="24" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Performance attribution</div></foreignObject>
  <rect x="244" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="74" font-size="10" font-weight="700" fill="var(--accent)">Check 2</text>
    <foreignObject x="254" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Luck and skill</div></foreignObject>
  <rect x="14" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="194" font-size="10" font-weight="700" fill="var(--accent)">Check 3</text>
    <foreignObject x="24" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Consistent definitions</div></foreignObject>
  <rect x="244" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="194" font-size="10" font-weight="700" fill="var(--accent)">Check 4</text>
    <foreignObject x="254" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Enough time window</div></foreignObject>
  </svg>
  <figcaption>Figure 4：Boundary check card。 Four conditions check Performance attribution, Luck and skill, Consistent definitions, Enough time window; at least three of four must hold before extending the conclusion to a new setting. Teaching decision diagram.</figcaption>
</figure>

### Decision sheet: Performance attribution, Luck and skill and the institutional boundary on one table

This portfolio sheet starts with constraints, not views. For “Luck versus Skill: Evidence from Multi-Period Excess Returns”, ask what the liabilities, horizon, tax base and tradable universe are, and in which account and horizon “Performance attribution” and “Luck and skill” are compared. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion.

First, the scope of Performance attribution: total return or price return, before or after tax, local currency or foreign currency? “treating correlation as causation” usually puts returns from different accounts and horizons into one table. Align currency, fees and rebalancing frequency before ranking.

Next, the relationship between Luck and skill and the institutional boundary: how much risk budget, correlation, liquidity and trading cost change, and which portfolio line absorbs the effect. If a link is only an assumption, mark it; do not present it as a realised fact.

INV-042: Then, the worked example: copy the currency, fees, rebalancing frequency and original values into one table and recompute, then change one parameter to see whether the result flips. If the result holds only under one assumption, put that assumption in the header; a conclusion that flips with the assumption is a scenario, not an allocation rule.

INV-042: Finally, the refutation: if correlation rises, liquidity falls or after-tax return is eaten by fees, does the advantage of Performance attribution survive? Write the switch condition into the sheet, so you know when to trim, switch or do nothing.

INV-042: Bring liabilities and horizon back. Long liabilities with short-duration assets, or floating liabilities with fixed income, can make an “average return” fail at the wrong moment. The sheet needs a cash-flow maturity ladder, not only expected return and volatility.

INV-042: If only one line can survive, keep the rebalancing rule for the institutional boundary: which signal triggers, how often to check, and the trading-cost cap. Compress the rest, but not this line; it decides whether the allocation can be executed consistently.

INV-042: This sheet is not a one-off exercise. Whenever a new number appears, return to the Performance attribution or the institutional boundary cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

INV-042: When archiving the sheet for “Luck versus Skill: Evidence from Multi-Period Excess Returns”, write the Performance attribution and the institutional boundary headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

INV-042: How to use the source: see the full citation at the end of the article. It supports the method or scope, not an investment recommendation. Cite author, title, year and access date in full, and do not treat a historical example as future return.

## Related

Prerequisite INV-009; compare INV-040; neighbours MKT-030 and FIN-006.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] CFA Institute | Supports performance reporting, portfolio and benchmark disclosure standards. |
| [2] OpenStax, Rice University | Supports performance measurement, risk adjustment and benchmark comparison. |
| [3] Dartmouth College, Tuck School of Business | Supports factor models and excess-return attribution. |
| [4] OTexts, 2021 | Supports time series, forecast evaluation and statistical significance. |
| [5] Investor.gov | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] CFA Institute | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, Germany (GIZ and KfW) to Laos (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid to total education executed by JICA in Madagascar (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, Finland to Mozambique (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, UNESCO to Mauritania (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-INV-042-01"></div>

## Sources

1. CFA Institute, *Global Investment Performance Standards (GIPS)*. CFA Institute, accessed 2026-11-21. <https://rpc.cfainstitute.org/gips-standards>
2. Julie Dahlquist; Rainford Knight, *Principles of Finance, 15.4 Applications in Performance Measurement*. OpenStax, Rice University, accessed 2026-10-30. <https://openstax.org/books/principles-finance/pages/15-4-applications-in-performance-measurement>
3. Kenneth R. French, *Description of Fama/French 5 Factors (2x3)*. Dartmouth College, Tuck School of Business, accessed 2026-11-24. <https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/f-f_5_factors_2x3.html>
4. Rob J. Hyndman and George Athanasopoulos, *Forecasting: Principles and Practice, 3rd edition*. OTexts, 2021, accessed 2026-11-21. <https://otexts.com/fpp3/>
5. U.S. Securities and Exchange Commission. *Investor.gov*. Investor.gov. <https://www.investor.gov/> (accessed 2026-11-25)
6. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed 2026-11-25)
7. World Bank. *International aid disbursed to total education, Germany (GIZ and KfW) to Laos (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.4_LAO.TOTA.AID.DEU> (accessed 2026-12-19)
8. World Bank. *International aid to total education executed by JICA in Madagascar (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.4_MDG.TOTA.AID.JICA> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to total education, Finland to Mozambique (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.4_MOZ.TOTA.AID.FIN> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to total education, UNESCO to Mauritania (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.4_MRT.TOTA.AID.UNESCO> (accessed 2026-12-19)
