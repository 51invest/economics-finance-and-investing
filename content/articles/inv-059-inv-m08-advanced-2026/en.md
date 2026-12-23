---
lang: en
title: "Economic Interpretation of Factor Strategies: Advanced Topic on \"Value, Growth, Quality and Dividend\" and \"Momentum\""
slug: inv-m08-advanced-2026
summary: "This advanced case reviews the economic sources, construction steps and failure conditions of value, growth, quality, dividend and momentum factors, and how standardisation, orthogonalisation and multiple testing shape credibility."
---

## Definition

A factor is a characteristic or risk exposure that helps explain differences in returns across stocks. Value compares price to fundamentals, growth tracks earnings and sales expansion, quality captures profitability stability and returns on capital, dividend captures cash payouts and momentum captures relative past performance. Construction requires a universe, ranking metric, sort or regression weights and industry-size neutralisation. [1][2]

## Intuition

Factor returns have two interpretations: compensation for risk, such as distress risk in value stocks, or mispricing from behavioural and structural constraints, such as momentum from herding. Both can fail: value can underperform for years and momentum crashes in sharp reversals. Factor research starts with economic logic before statistical significance. [2][3]

## Formal expression

Written as a conditional chain, the mechanism runs Factor definition and economic logic → Ranking and standardisation → Portfolio construction and neutralisation → Factor premia and failure tests. Across the four teaching scenarios (Crowded drawdown, Multi-factor baseline, Pre-registration and out-of-sample, Factor collinearity), Factor premia and failure tests takes 64 / 100 / 114 / 50 (factor-portfolio credibility index points); the chain shows how conditions pass through intermediate links, and the values are teaching demonstrations rather than measured data. [1][4]

## When it applies

Factor models fit markets with enough cross-sectional stocks, manageable costs and measurable style exposures. Under structural change, crowding, short-sale constraints or short samples, historical premia decay or reverse; capacity, taxes and price limits in small caps and emerging markets must also be included. [3][4]

## Worked example

Suppose a value portfolio of the cheapest 20% by price-to-book, rebalanced monthly, backs out a 4% annual excess return over 2010–2024. Excluding micro-caps, adding 0.3% trading costs and neutralising industries cut the excess to 1.5%; testing 200 factor variations without multiple-testing correction further overstates significance. [4][5]

| Scenario | Value (factor-portfolio credibility index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Crowded drawdown | 64 | -36 | -36.0% |
| Multi-factor baseline | 100 | 0 | 0.0% |
| Pre-registration and out-of-sample | 114 | +14 | 14.0% |
| Factor collinearity | 50 | -50 | -50.0% |

Taking Multi-factor baseline (100 factor-portfolio credibility index points) as the baseline, Pre-registration and out-of-sample is 114: the difference is 114 − 100 = +14 (factor-portfolio credibility index points), or (+14 ÷ 100) × 100% = 14.0%; Factor collinearity is 50, a difference of 50 − 100 = -50 (factor-portfolio credibility index points), or (-50 ÷ 100) × 100% = -50.0%. Factor credibility comes from economic mechanism, robust construction, out-of-sample replication and net-of-cost returns; standardisation, orthogonalisation and multiple testing are not details but safeguards against data mining and style concentration.

The table for "Economic Interpretation of Factor Strategies: Advanced Topic on "Value, Growth, Quality and Dividend" and "Momentum"" recomputes teaching assumptions in factor-portfolio credibility index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

A common misreading treats a high backtest Sharpe as proof of a factor or correlated factors as independent opportunities. Without multiple-testing correction, out-of-sample tests and trading costs, a factor may be data mining; stacking similar factors concentrates one style bet. [1][5]

## Related

- Prerequisite: INV-015 (Economic Interpretation of Factor Strategies); related reading: INV-015 (Economic Interpretation of Factor Strategies); INV-016 (Interpreting Backtest Results).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "Economic Interpretation of Factor Strategies: Advanced Topic on "Value, Growth, Quality and Dividend" and "Momentum""; figures 2 and 3 use one set of teaching assumptions in factor-portfolio credibility index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="inv-059-en-1-title inv-059-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-059-en-1-title">Economic Interpretation of Factor Strategies: Advanced Topic on &quot;Value, Growth, Quality and Dividend&quot; and &quot;Momentum&quot; Figure 1</title>
    <desc id="inv-059-en-1-desc">Figure 1 shows the mechanism chain in &quot;Economic Interpretation of Factor Strategies: Advanced Topic on &quot;Value, Growth, Quality and Dividend&quot; and &quot;Momentum&quot;&quot;: Factor definition and economic logic, Ranking and standardisation, Portfolio construction and neutralisation, Factor premia and failure tests; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Factor</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">definition</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Ranking and</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">standardisation</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Portfolio</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">construction</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Factor premia</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">and shortfall</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Factor → Ranking and → Portfolio → Factor premia</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Factor definition and economic logic&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-059-en-2-title inv-059-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-059-en-2-title">Economic Interpretation of Factor Strategies: Advanced Topic on &quot;Value, Growth, Quality and Dividend&quot; and &quot;Momentum&quot; Figure 2</title>
    <desc id="inv-059-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Economic Interpretation of Factor Strategies: Advanced Topic on &quot;Value, Growth, Quality and Dividend&quot; and &quot;Momentum&quot;&quot;: Crowded drawdown 64, Multi-factor baseline 100, Pre-registration and out-of-sample 114, Factor collinearity 50, in factor-portfolio credibility index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Crowded drawdown</text>
    <rect x="180" y="68" width="95" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="281" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">64</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Multi-factor</text>
    <rect x="180" y="112" width="149" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="335" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Pre-registration and</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">114</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Factor collinearity</text>
    <rect x="180" y="200" width="75" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="261" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">50</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (64 / 100 / 114 / 50). Unit: factor-portfolio credibility index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-059-en-3-title inv-059-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-059-en-3-title">Economic Interpretation of Factor Strategies: Advanced Topic on &quot;Value, Growth, Quality and Dividend&quot; and &quot;Momentum&quot; Figure 3</title>
    <desc id="inv-059-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Economic Interpretation of Factor Strategies: Advanced Topic on &quot;Value, Growth, Quality and Dividend&quot; and &quot;Momentum&quot;&quot;: Crowded drawdown 64, Multi-factor baseline 100, Pre-registration and out-of-sample 114, Factor collinearity 50, baseline 100, in factor-portfolio credibility index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="154" width="56" height="66" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="147" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">64</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Crowded</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">drawdown</text>
    <rect x="145" y="86" width="56" height="134" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="79" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Multi-factor</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">baseline</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">114</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Pre-registration</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">and</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">50</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Factor</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">collinearity</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: factor-portfolio credibility index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-059-en-4-title inv-059-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-059-en-4-title">Economic Interpretation of Factor Strategies: Advanced Topic on &quot;Value, Growth, Quality and Dividend&quot; and &quot;Momentum&quot; Figure 4</title>
    <desc id="inv-059-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;Economic Interpretation of Factor Strategies: Advanced Topic on &quot;Value, Growth, Quality and Dividend&quot; and &quot;Momentum&quot;&quot; in two columns: the left covers &quot;Factor definition and economic logic&quot;, &quot;Ranking and standardisation&quot;, &quot;Portfolio construction and neutralisation&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Factor definition and</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">economic logic&quot; is observable</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from &quot;Ranking and</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">standardisation&quot; to &quot;Portfolio</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. Factor credibility comes</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">from economic process, robust</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Factor premia and shortfall</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Ranking and standardisation&quot;,</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Factor definition and economic logic&quot; → &quot;Factor premia and failure tests&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Factor definition and economic logic" to "Factor premia and failure tests" as a conditional chain. If someone sees improvement in "Factor definition and economic logic" and concludes that "Factor premia and failure tests" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Crowded drawdown" with "Pre-registration and out-of-sample": how do Ranking and standardisation and Portfolio construction and neutralisation change, and how do those changes push Factor premia and failure tests to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Pre-registration and out-of-sample).** The worked example gives Crowded drawdown 64, Multi-factor baseline 100, Pre-registration and out-of-sample 114 and Factor collinearity 50 (unit: factor-portfolio credibility index points). Compute the gap and percentage change of Pre-registration and out-of-sample versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Factor collinearity).** Compute the gap and ratio between Factor collinearity 50 and Crowded drawdown 64 (ratio to two decimals), then compute the percentage change of Factor collinearity versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "Description of Fama/French 5 Factors (2x3)" (Dartmouth College, Tuck School of Business). What kind of claim about "Factor definition and economic logic" or "Ranking and standardisation" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 64, 100, 114 and 50 (Crowded drawdown, Multi-factor baseline, Pre-registration and out-of-sample, Factor collinearity; unit: factor-portfolio credibility index points). What type of evidence are these numbers? If a report says the Factor collinearity scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Factor credibility comes from economic mechanism, robust construction, out-of-sample replication and net-of-cost returns; standardisation, orthogonalisation and multiple testing are not details but safeguards against data mining and style concentration." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes INV-015 ("Economic Interpretation of Factor Strategies"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Ranking and standardisation → Portfolio construction and neutralisation" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Factor premia and failure tests" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Factor credibility comes from economic mechanism, robust construction, out-of-sample replication and net-of-cost returns; standardisation, orthogonalisation and multiple testing are not details but safeguards against data mining and style concentration." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Factor collinearity (50 factor-portfolio credibility index points) is most likely to be mislabelled as measured data.
12. **Evidence location.** Figures 2 and 3 show Crowded drawdown, Multi-factor baseline, Pre-registration and out-of-sample and Factor collinearity at 64 / 100 / 114 / 50 (factor-portfolio credibility index points). If a report cites only Pre-registration and out-of-sample (114) as a "forecast", identify two errors and rewrite the statement accurately.
13. **Test design.** To test the article's core judgement about "Factor premia and failure tests", which two types of evidence should be collected, and which rival explanation does each rule out?
14. **Applied case.** Choose a real object (household, firm, market or policy), apply the chain "Factor definition and economic logic → Ranking and standardisation → Portfolio construction and neutralisation → Factor premia and failure tests" and propose three observable indicators plus one boundary condition.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Factor definition and economic logic" → "Ranking and standardisation" → "Portfolio construction and neutralisation" → "Factor premia and failure tests"; unless "Ranking and standardisation" or "Portfolio construction and neutralisation" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Crowded drawdown", the combination of Ranking and standardisation and Portfolio construction and neutralisation leaves Factor premia and failure tests at 64 (factor-portfolio credibility index points); under "Pre-registration and out-of-sample" both improve and Factor premia and failure tests reaches 114. The chain breaks if Ranking and standardisation is offset by an external institutional or price shock, or if Portfolio construction and neutralisation cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 114 − 100 = +14 (factor-portfolio credibility index points); percentage change (+14 ÷ 100) × 100% = 14.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 50 − 64 = -14 (factor-portfolio credibility index points); ratio 50 ÷ 64 ≈ 0.78; versus baseline (50 − 100) ÷ 100 × 100% = -50.0%. Factor collinearity (50) is above the lowest Crowded drawdown (64); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Factor definition and economic logic" and "Ranking and standardisation". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Portfolio construction and neutralisation" to "Factor premia and failure tests", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in factor-portfolio credibility index points with Factor collinearity set to 50, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Factor premia and failure tests; (ii) the unit (factor-portfolio credibility index points) and baseline scenario (Multi-factor baseline, baseline value 100); (iii) the four scenario labels and values (Crowded drawdown, Multi-factor baseline, Pre-registration and out-of-sample, Factor collinearity); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Factor definition and economic logic" that moves both "Ranking and standardisation" and "Factor premia and failure tests", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Portfolio construction and neutralisation". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Factor premia and failure tests should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Ranking and standardisation" and "Portfolio construction and neutralisation" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the factor-portfolio credibility index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Ranking and standardisation" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Portfolio construction and neutralisation" are comparable; and (iii) whether the measurement convention and baseline (100) for factor-portfolio credibility index points are consistent. Conditional hypothesis: if these three conditions hold, then "Factor credibility comes from economic mechanism, robust construction, out-of-sample replication and net-of-cost returns; standardisation, orthogonalisation and multiple testing are not details but safeguards against data mining and style concentration."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (factor-portfolio credibility index points), baseline (Multi-factor baseline, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 114 − 100 = +14, 14.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.
12. **Model answer:** Error one: treating teaching assumptions as measured data or a forecast; error two: ignoring the baseline Multi-factor baseline (100) and the other scenarios Crowded drawdown and Factor collinearity. Accurate version: under teaching assumptions in factor-portfolio credibility index points, Pre-registration and out-of-sample is 114, used to show the "Ranking and standardisation → Portfolio construction and neutralisation" transmission; it is not a real outcome or forecast. **Scoring guide:** Identifies the evidence-type error (1 point); notes the missing baseline and scenarios (1 point); gives an accurate statement with unit and teaching status (2 points). **Common mistake:** Describing the illustrative numbers in figures 2 and 3 as forecasts or official statistics.
13. **Model answer:** First, direct measurement evidence on Portfolio construction and neutralisation and Factor premia and failure tests rules out the misreading that a change in "Factor definition and economic logic" alone implies the outcome. Second, comparative or counterfactual evidence where "Ranking and standardisation" changes while other conditions stay similar rules out simultaneous shocks and reverse causation. If the two conflict, downgrade the conclusion to a conditional claim. **Scoring guide:** Two specific types of evidence (2 points); clear link to rival explanations (2 points). **Common mistake:** Repeating the article conclusion without evidence that distinguishes its mechanism from alternatives.
14. **Model answer:** Example: with "Multi-factor baseline" as the baseline, observe (1) a change indicator for "Factor definition and economic logic"; (2) intermediate indicators for "Ranking and standardisation" and "Portfolio construction and neutralisation"; and (3) an outcome indicator for "Factor premia and failure tests" measured in factor-portfolio credibility index points or a compatible convention. Boundary: Factor credibility comes from economic mechanism, robust construction, out-of-sample replication and net-of-cost returns; standardisation, orthogonalisation and multiple testing are not details but safeguards against data mining and style concentration.; if a middle link is missing or definitions differ, the article's numbers cannot be transferred directly. **Scoring guide:** Three indicators match the chain (2 points); boundary condition is specific (2 points). **Common mistake:** Choosing only an outcome indicator, skipping intermediate links, or ignoring definitions and scope.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] Description of Fama/French 5 Factors (2x3) (Dartmouth College, Tuck School of Business) | checks definitions, conventions or institutional background for "Factor definition and economic logic" and "Ranking and standardisation"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] Detail for Monthly Momentum Factor (Mom) (Dartmouth College, Tuck School of Business) | checks institutional facts and measurement conventions behind "Ranking and standardisation" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] A five-factor asset pricing model (Journal of Financial Economics 116(1), 1-22; abstract) (Elsevier; abstract hosted by RePEc IDEAS) | checks evidence or measurement conventions linking "Portfolio construction and neutralisation" to "Factor premia and failure tests"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] Investor.gov (SEC) | offers alternative explanations, cross-case context or background for "Factor premia and failure tests"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] Refresher readings (CFA Institute) | adds research background and further-reading leads on "Factor definition and economic logic"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [6] FINRA investor education (FINRA) | checks definitions, conventions or institutional background for "Factor definition and economic logic" and "Ranking and standardisation"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [7] The Probability of Backtest Overfitting (Journal of Computational Finance; author manuscript hosted by David H. Bailey) | checks institutional facts and measurement conventions behind "Ranking and standardisation" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [8] The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality (Journal of Portfolio Management; author manuscript hosted by David H. Bailey) | checks evidence or measurement conventions linking "Portfolio construction and neutralisation" to "Factor premia and failure tests"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [9] Exports of goods and services (constant 2015 US$) — World Development Indicators (World Bank) | offers alternative explanations, cross-case context or background for "Factor premia and failure tests"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [10] International aid disbursed to total education, JICA to Malawi (USD million) — World Bank Open Data indicator (World Bank) | adds research background and further-reading leads on "Factor definition and economic logic"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [11] International aid disbursed to total education, WFP to Niger (USD million) — World Bank Open Data indicator (World Bank) | checks definitions, conventions or institutional background for "Factor definition and economic logic" and "Ranking and standardisation"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [12] International aid disbursed to total education, USAID to Senegal (USD million) — World Bank Open Data indicator (World Bank) | checks institutional facts and measurement conventions behind "Ranking and standardisation" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [13] International aid disbursed to total education, UNICEF to Sierra Leone (USD million) — World Bank Open Data indicator (World Bank) | checks evidence or measurement conventions linking "Portfolio construction and neutralisation" to "Factor premia and failure tests"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Economic Interpretation of Factor Strategies: Advanced Topic on "Value, Growth, Quality and Dividend" and "Momentum"", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

<div data-photo="PH-INV-015-01"></div>

## Sources

1. Kenneth R. French. *Description of Fama/French 5 Factors (2x3)*. Dartmouth College, Tuck School of Business. <https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/f-f_5_factors_2x3.html> (accessed: 2026-11-03)
2. Kenneth R. French. *Detail for Monthly Momentum Factor (Mom)*. Dartmouth College, Tuck School of Business. <https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/det_mom_factor.html> (accessed: 2026-11-03)
3. Eugene F. Fama; Kenneth R. French. *A five-factor asset pricing model (Journal of Financial Economics 116(1), 1-22; abstract)*. Elsevier; abstract hosted by RePEc IDEAS. <https://ideas.repec.org/a/eee/jfinec/v116y2015i1p1-22.html> (accessed: 2026-10-30)
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/> (accessed: 2026-11-25)
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed: 2026-11-25)
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors> (accessed: 2026-11-25)
7. David H. Bailey; Jonathan M. Borwein; Marcos López de Prado; Qiji Jim Zhu. *The Probability of Backtest Overfitting*. Journal of Computational Finance; author manuscript hosted by David H. Bailey. <https://www.davidhbailey.com/dhbpapers/backtest-prob.pdf> (accessed: 2026-10-30)
8. David H. Bailey; Marcos López de Prado. *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality*. Journal of Portfolio Management; author manuscript hosted by David H. Bailey. <https://www.davidhbailey.com/dhbpapers/deflated-sharpe.pdf> (accessed: 2026-10-30)
9. World Bank. *Exports of goods and services (constant 2015 US$) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/NE.EXP.GNFS.KD> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to total education, JICA to Malawi (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.6_MWI.TOTA.AID.JICA> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to total education, WFP to Niger (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.6_NER.TOTA.AID.WFP> (accessed 2026-12-19)
12. World Bank. *International aid disbursed to total education, USAID to Senegal (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.6_SEN.TOTA.AID.USAID> (accessed 2026-12-19)
13. World Bank. *International aid disbursed to total education, UNICEF to Sierra Leone (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.6_SLE.TOTA.AID.UNICEF> (accessed 2026-12-19)
