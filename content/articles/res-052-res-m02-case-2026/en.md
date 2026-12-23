---
lang: en
title: "Probability Distributions, Expectation and Variance: Case Study on \"Random Variables\" and \"Distributions\""
slug: res-m02-case-2026
summary: "Starting from random variables, distributions, expectation and variance, this case explains how the law of large numbers and central limit theorem support sampling inference, and why tails matter."
---

## Definition

A random variable maps uncertain outcomes to numbers, and a probability distribution describes their likelihood. Expectation is the long-run mean and variance measures dispersion; the law of large numbers says sample means converge to the population mean as samples grow, while the central limit theorem makes sums and means of independent identically distributed variables approximately normal. [1][2]

## Intuition

Toss a fair coin once and the outcome is 0 or 1; over 1,000 tosses the head share is usually near 50%, though not guaranteed. Stock returns often have fat tails and skewness, so a normal assumption understates crash odds; a stable sample mean does not make a single outcome safe. [2][3]

## Formal expression

Written as a conditional chain, the mechanism runs Random variable and distribution → Expectation and variance → Sample mean and limit theorems → Probabilistic inference and tail risk. Across the four teaching scenarios (Small sample, fat tails, Baseline distribution, Large i.i.d. sample, Extreme tail shock), Probabilistic inference and tail risk takes 64 / 100 / 112 / 48 (probabilistic-estimation robustness index points); the chain shows how conditions pass through intermediate links, and the values are teaching demonstrations rather than measured data. [1][4]

## When it applies

Probability and sampling theorems fit repeated random trials or approximately i.i.d. data. Financial returns show volatility clustering, fat tails, dependence and breaks, so simple i.i.d. assumptions understate extreme risk; with small samples normal approximations may fail and t, bootstrap or empirical distributions are safer. [3][4]

## Worked example

Suppose a strategy earns a mean monthly return of 1% with 4% volatility; under normality a loss beyond 10% would be very rare, yet fat-tailed history has more months at -12%. Expanding the sample from 24 to 240 months improves the mean estimate but not tail risk, which stress tests must address. [4][5]

| Scenario | Value (probabilistic-estimation robustness index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Small sample, fat tails | 64 | -36 | -36.0% |
| Baseline distribution | 100 | 0 | 0.0% |
| Large i.i.d. sample | 112 | +12 | 12.0% |
| Extreme tail shock | 48 | -52 | -52.0% |

Taking Baseline distribution (100 probabilistic-estimation robustness index points) as the baseline, Large i.i.d. sample is 112: the difference is 112 − 100 = +12 (probabilistic-estimation robustness index points), or (+12 ÷ 100) × 100% = 12.0%; Extreme tail shock is 48, a difference of 48 − 100 = -52 (probabilistic-estimation robustness index points), or (-52 ÷ 100) × 100% = -52.0%. Distributions are models, not truth; mean, variance and limit theorems describe long-run patterns, but small samples, dependence and fat tails understate extreme risk and require robust distributions and stress tests.

The table for "Probability Distributions, Expectation and Variance: Case Study on "Random Variables" and "Distributions"" recomputes teaching assumptions in probabilistic-estimation robustness index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

A common misreading assumes the law of large numbers guarantees average return will be realised, or treats normality as the true model for all asset returns. The law only gives probabilistic convergence, not short-run safety, and normal models understate fat tails on which VaR and other risk numbers depend. [1][5]

## Related

- Prerequisite: RES-009 (Probability Distributions, Expectation and Variance); related reading: RES-009 (Probability Distributions, Expectation and Variance); RES-010 (Covariance and Correlation).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "Probability Distributions, Expectation and Variance: Case Study on "Random Variables" and "Distributions""; figures 2 and 3 use one set of teaching assumptions in probabilistic-estimation robustness index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="res-052-en-1-title res-052-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-052-en-1-title">Probability Distributions, Expectation and Variance: Case Study on &quot;Random Variables&quot; and &quot;Distributions&quot; Figure 1</title>
    <desc id="res-052-en-1-desc">Figure 1 shows the mechanism chain in &quot;Probability Distributions, Expectation and Variance: Case Study on &quot;Random Variables&quot; and &quot;Distributions&quot;&quot;: Random variable and distribution, Expectation and variance, Sample mean and limit theorems, Probabilistic inference and tail risk; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Random</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">variable and</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Expectation</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">and variance</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Sample mean</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">and limit</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Probabilistic</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">inference and</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Random → Expectation → Sample mean → Probabilistic</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Random variable and distribution&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-052-en-2-title res-052-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-052-en-2-title">Probability Distributions, Expectation and Variance: Case Study on &quot;Random Variables&quot; and &quot;Distributions&quot; Figure 2</title>
    <desc id="res-052-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Probability Distributions, Expectation and Variance: Case Study on &quot;Random Variables&quot; and &quot;Distributions&quot;&quot;: Small sample, fat tails 64, Baseline distribution 100, Large i.i.d. sample 112, Extreme tail shock 48, in probabilistic-estimation robustness index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Small sample, fat</text>
    <rect x="180" y="68" width="97" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="283" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">64</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Baseline</text>
    <rect x="180" y="112" width="152" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="338" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Large i.i.d. sample</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">112</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Extreme tail shock</text>
    <rect x="180" y="200" width="73" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="259" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">48</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (64 / 100 / 112 / 48). Unit: probabilistic-estimation robustness index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-052-en-3-title res-052-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-052-en-3-title">Probability Distributions, Expectation and Variance: Case Study on &quot;Random Variables&quot; and &quot;Distributions&quot; Figure 3</title>
    <desc id="res-052-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Probability Distributions, Expectation and Variance: Case Study on &quot;Random Variables&quot; and &quot;Distributions&quot;&quot;: Small sample, fat tails 64, Baseline distribution 100, Large i.i.d. sample 112, Extreme tail shock 48, baseline 100, in probabilistic-estimation robustness index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="150" width="56" height="70" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="143" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">64</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Small</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">sample,</text>
    <rect x="145" y="82" width="56" height="138" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="75" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">distribution</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">112</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Large</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">i.i.d.</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">48</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Extreme</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">tail</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: probabilistic-estimation robustness index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-052-en-4-title res-052-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-052-en-4-title">Probability Distributions, Expectation and Variance: Case Study on &quot;Random Variables&quot; and &quot;Distributions&quot; Figure 4</title>
    <desc id="res-052-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;Probability Distributions, Expectation and Variance: Case Study on &quot;Random Variables&quot; and &quot;Distributions&quot;&quot; in two columns: the left covers &quot;Random variable and distribution&quot;, &quot;Expectation and variance&quot;, &quot;Sample mean and limit theorems&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Random variable and</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">distribution&quot; is observable</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from &quot;Expectation</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">and variance&quot; to &quot;Sample mean</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. Distributions are models,</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">not truth</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Probabilistic inference and</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Expectation and variance&quot;, so</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Random variable and distribution&quot; → &quot;Probabilistic inference and tail risk&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Random variable and distribution" to "Probabilistic inference and tail risk" as a conditional chain. If someone sees improvement in "Random variable and distribution" and concludes that "Probabilistic inference and tail risk" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Small sample, fat tails" with "Large i.i.d. sample": how do Expectation and variance and Sample mean and limit theorems change, and how do those changes push Probabilistic inference and tail risk to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Large i.i.d. sample).** The worked example gives Small sample, fat tails 64, Baseline distribution 100, Large i.i.d. sample 112 and Extreme tail shock 48 (unit: probabilistic-estimation robustness index points). Compute the gap and percentage change of Large i.i.d. sample versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Extreme tail shock).** Compute the gap and ratio between Extreme tail shock 48 and Small sample, fat tails 64 (ratio to two decimals), then compute the percentage change of Extreme tail shock versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "Introductory Statistics 2e, 4.1 Probability Distribution Function (PDF) for a Discrete Random Variable" (OpenStax). What kind of claim about "Random variable and distribution" or "Expectation and variance" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 64, 100, 112 and 48 (Small sample, fat tails, Baseline distribution, Large i.i.d. sample, Extreme tail shock; unit: probabilistic-estimation robustness index points). What type of evidence are these numbers? If a report says the Extreme tail shock scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Distributions are models, not truth; mean, variance and limit theorems describe long-run patterns, but small samples, dependence and fat tails understate extreme risk and require robust distributions and stress tests." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes RES-009 ("Probability Distributions, Expectation and Variance"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Expectation and variance → Sample mean and limit theorems" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Probabilistic inference and tail risk" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Distributions are models, not truth; mean, variance and limit theorems describe long-run patterns, but small samples, dependence and fat tails understate extreme risk and require robust distributions and stress tests." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Extreme tail shock (48 probabilistic-estimation robustness index points) is most likely to be mislabelled as measured data.
12. **Evidence location.** Figures 2 and 3 show Small sample, fat tails, Baseline distribution, Large i.i.d. sample and Extreme tail shock at 64 / 100 / 112 / 48 (probabilistic-estimation robustness index points). If a report cites only Large i.i.d. sample (112) as a "forecast", identify two errors and rewrite the statement accurately.
13. **Test design.** To test the article's core judgement about "Probabilistic inference and tail risk", which two types of evidence should be collected, and which rival explanation does each rule out?
14. **Applied case.** Choose a real object (household, firm, market or policy), apply the chain "Random variable and distribution → Expectation and variance → Sample mean and limit theorems → Probabilistic inference and tail risk" and propose three observable indicators plus one boundary condition.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Random variable and distribution" → "Expectation and variance" → "Sample mean and limit theorems" → "Probabilistic inference and tail risk"; unless "Expectation and variance" or "Sample mean and limit theorems" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Small sample, fat tails", the combination of Expectation and variance and Sample mean and limit theorems leaves Probabilistic inference and tail risk at 64 (probabilistic-estimation robustness index points); under "Large i.i.d. sample" both improve and Probabilistic inference and tail risk reaches 112. The chain breaks if Expectation and variance is offset by an external institutional or price shock, or if Sample mean and limit theorems cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 112 − 100 = +12 (probabilistic-estimation robustness index points); percentage change (+12 ÷ 100) × 100% = 12.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 48 − 64 = -16 (probabilistic-estimation robustness index points); ratio 48 ÷ 64 ≈ 0.75; versus baseline (48 − 100) ÷ 100 × 100% = -52.0%. Extreme tail shock (48) is above the lowest Small sample, fat tails (64); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Random variable and distribution" and "Expectation and variance". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Sample mean and limit theorems" to "Probabilistic inference and tail risk", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in probabilistic-estimation robustness index points with Extreme tail shock set to 48, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Probabilistic inference and tail risk; (ii) the unit (probabilistic-estimation robustness index points) and baseline scenario (Baseline distribution, baseline value 100); (iii) the four scenario labels and values (Small sample, fat tails, Baseline distribution, Large i.i.d. sample, Extreme tail shock); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Random variable and distribution" that moves both "Expectation and variance" and "Probabilistic inference and tail risk", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Sample mean and limit theorems". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Probabilistic inference and tail risk should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Expectation and variance" and "Sample mean and limit theorems" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the probabilistic-estimation robustness index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Expectation and variance" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Sample mean and limit theorems" are comparable; and (iii) whether the measurement convention and baseline (100) for probabilistic-estimation robustness index points are consistent. Conditional hypothesis: if these three conditions hold, then "Distributions are models, not truth; mean, variance and limit theorems describe long-run patterns, but small samples, dependence and fat tails understate extreme risk and require robust distributions and stress tests."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (probabilistic-estimation robustness index points), baseline (Baseline distribution, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 112 − 100 = +12, 12.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.
12. **Model answer:** Error one: treating teaching assumptions as measured data or a forecast; error two: ignoring the baseline Baseline distribution (100) and the other scenarios Small sample, fat tails and Extreme tail shock. Accurate version: under teaching assumptions in probabilistic-estimation robustness index points, Large i.i.d. sample is 112, used to show the "Expectation and variance → Sample mean and limit theorems" transmission; it is not a real outcome or forecast. **Scoring guide:** Identifies the evidence-type error (1 point); notes the missing baseline and scenarios (1 point); gives an accurate statement with unit and teaching status (2 points). **Common mistake:** Describing the illustrative numbers in figures 2 and 3 as forecasts or official statistics.
13. **Model answer:** First, direct measurement evidence on Sample mean and limit theorems and Probabilistic inference and tail risk rules out the misreading that a change in "Random variable and distribution" alone implies the outcome. Second, comparative or counterfactual evidence where "Expectation and variance" changes while other conditions stay similar rules out simultaneous shocks and reverse causation. If the two conflict, downgrade the conclusion to a conditional claim. **Scoring guide:** Two specific types of evidence (2 points); clear link to rival explanations (2 points). **Common mistake:** Repeating the article conclusion without evidence that distinguishes its mechanism from alternatives.
14. **Model answer:** Example: with "Baseline distribution" as the baseline, observe (1) a change indicator for "Random variable and distribution"; (2) intermediate indicators for "Expectation and variance" and "Sample mean and limit theorems"; and (3) an outcome indicator for "Probabilistic inference and tail risk" measured in probabilistic-estimation robustness index points or a compatible convention. Boundary: Distributions are models, not truth; mean, variance and limit theorems describe long-run patterns, but small samples, dependence and fat tails understate extreme risk and require robust distributions and stress tests.; if a middle link is missing or definitions differ, the article's numbers cannot be transferred directly. **Scoring guide:** Three indicators match the chain (2 points); boundary condition is specific (2 points). **Common mistake:** Choosing only an outcome indicator, skipping intermediate links, or ignoring definitions and scope.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] Introductory Statistics 2e, 4.1 Probability Distribution Function (PDF) for a Discrete Random Variable (OpenStax) | checks definitions, conventions or institutional background for "Random variable and distribution" and "Expectation and variance"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] Introductory Statistics 2e, 4.2 Mean or Expected Value and Standard Deviation (OpenStax) | checks institutional facts and measurement conventions behind "Expectation and variance" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] e-Handbook of Statistical Methods, 1.3.5.6 Measures of Scale (National Institute of Standards and Technology) | checks evidence or measurement conventions linking "Sample mean and limit theorems" to "Probabilistic inference and tail risk"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] DataBank (World Bank) | offers alternative explanations, cross-case context or background for "Probabilistic inference and tail risk"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] NIST data and standards (NIST) | adds research background and further-reading leads on "Random variable and distribution"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [6] OECD data (OECD) | checks definitions, conventions or institutional background for "Random variable and distribution" and "Expectation and variance"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [7] Seasonal adjustment (Office for National Statistics (UK)) | checks institutional facts and measurement conventions behind "Expectation and variance" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [8] System of National Accounts 2008, Chapter 2 "Overview" (¶2.56), Chapter 3 "Stocks, flows and accounting rules" and Chapter 13 "The balance sheet" (United Nations) | checks evidence or measurement conventions linking "Sample mean and limit theorems" to "Probabilistic inference and tail risk"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [9] PISA in Georgia, grade 9, Science (mean score) — World Bank Open Data indicator (World Bank) | offers alternative explanations, cross-case context or background for "Probabilistic inference and tail risk"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [10] National assessment for learning outcomes in Ghana, P6, Mathematics, students above minimal competency (%) — World Bank Open Data indicator (World Bank) | adds research background and further-reading leads on "Random variable and distribution"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [11] PASEC in Guinea, CM1, French and Mathematics, mean score at the end of year (%) — World Bank Open Data indicator (World Bank) | checks definitions, conventions or institutional background for "Random variable and distribution" and "Expectation and variance"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [12] PISA in Kyrgyzstan, grades 8-9, Reading - science (mean score) — World Bank Open Data indicator (World Bank) | checks institutional facts and measurement conventions behind "Expectation and variance" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Probability Distributions, Expectation and Variance: Case Study on "Random Variables" and "Distributions"", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

<div data-photo="PH-RES-009-01"></div>

## Sources

1. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e, 4.1 Probability Distribution Function (PDF) for a Discrete Random Variable*. OpenStax. <https://openstax.org/books/introductory-statistics-2e/pages/4-1-probability-distribution-function-pdf-for-a-discrete-random-variable> (accessed: 2026-10-30)
2. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e, 4.2 Mean or Expected Value and Standard Deviation*. OpenStax. <https://openstax.org/books/introductory-statistics-2e/pages/4-2-mean-or-expected-value-and-standard-deviation> (accessed: 2026-10-30)
3. NIST/SEMATECH. *e-Handbook of Statistical Methods, 1.3.5.6 Measures of Scale*. National Institute of Standards and Technology. <https://www.itl.nist.gov/div898/handbook/eda/section3/eda356.htm> (accessed: 2026-10-30)
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/> (accessed: 2026-11-25)
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/> (accessed: 2026-11-25)
6. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed: 2026-11-25)
7. Office for National Statistics. *Seasonal adjustment*. Office for National Statistics (UK). <https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/seasonaladjustment> (accessed: 2026-11-25)
8. European Commission; International Monetary Fund; Organisation for Economic Co-operation and Development; United Nations; World Bank. *System of National Accounts 2008, Chapter 2 "Overview" (¶2.56), Chapter 3 "Stocks, flows and accounting rules" and Chapter 13 "The balance sheet"*. United Nations. <https://unstats.un.org/unsd/nationalaccount/docs/SNA2008.pdf> (accessed: 2026-11-03)
9. World Bank. *PISA in Georgia, grade 9, Science (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.8_GEO.PISA.9.SCI.MEAN> (accessed 2026-12-19)
10. World Bank. *National assessment for learning outcomes in Ghana, P6, Mathematics, students above minimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.8_GHA.LEAR.TEST.P6.MAT.ABOV.MIN> (accessed 2026-12-19)
11. World Bank. *PASEC in Guinea, CM1, French and Mathematics, mean score at the end of year (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.8_GIN.PASEC.CM1.FR.MATH.MEAN.END> (accessed 2026-12-19)
12. World Bank. *PISA in Kyrgyzstan, grades 8-9, Reading - science (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.8_KGZ.PISA.89.READ8> (accessed 2026-12-19)
