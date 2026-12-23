---
lang: en
title: "Sampling and Confidence Intervals: Case Study on \"Confidence Intervals\" and \"Hypothesis Testing\""
slug: res-m03-case-2026
summary: "This case explains confidence intervals, hypothesis tests, Type I and II errors and statistical power, showing that p-values are not the probability a claim is true and how sample size and multiple testing affect inference."
---

## Definition

Statistical inference uses sample information to judge population parameters. A confidence interval gives a range that covers the true parameter with stated probability over repeated samples; hypothesis testing sets a null, computes the probability of data at least as extreme under it (the p-value) and compares with a threshold. Type I error rejects a true null; Type II fails to reject a false null. [1][2]

## Intuition

A poll of 1,000 people giving 52% support has sampling error that could put true support between 49% and 55%, so 52% is not proof of a lead. A p-value of 0.03 does not mean the null has a 3% chance of being true; it says such extreme data would occur about 3% of the time if the null held. Small samples and weak effects often go undetected. [2][3]

## Formal expression

Written as a conditional chain, the mechanism runs Population parameter and sample → Estimator and standard error → Confidence interval and test → Statistical and economic conclusion. Across the four teaching scenarios (Small sample, low power, Standard test baseline, Large sample, narrow interval, Multiple-comparison false positives), Statistical and economic conclusion takes 62 / 100 / 116 / 50 (statistical-inference credibility index points); the chain shows how conditions pass through intermediate links, and the values are teaching demonstrations rather than measured data. [1][4]

## When it applies

Confidence intervals and tests fit sampling inference with representative samples and roughly satisfied assumptions. With selection bias, correlated observations, multiple comparisons or misspecification, p-values and intervals are distorted; financial data also show fat tails and time dependence, requiring robust errors or resampling. [3][4]

## Worked example

Suppose a trial randomises 100 people and a new method raises scores by 2 points with p = 0.08; the small sample leaves a wide interval, so one cannot say it is useless or proven. Expanding to 2,000 may make the 2-point gain significant, while testing 20 outcomes and reporting only one with p < 0.05 sharply raises false positives without correction. [4][5]

| Scenario | Value (statistical-inference credibility index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Small sample, low power | 62 | -38 | -38.0% |
| Standard test baseline | 100 | 0 | 0.0% |
| Large sample, narrow interval | 116 | +16 | 16.0% |
| Multiple-comparison false positives | 50 | -50 | -50.0% |

Taking Standard test baseline (100 statistical-inference credibility index points) as the baseline, Large sample, narrow interval is 116: the difference is 116 − 100 = +16 (statistical-inference credibility index points), or (+16 ÷ 100) × 100% = 16.0%; Multiple-comparison false positives is 50, a difference of 50 − 100 = -50 (statistical-inference credibility index points), or (-50 ÷ 100) × 100% = -50.0%. Statistical inference should report effect size, interval and sample size, not p-values alone; significance is not economic importance, non-significance is not no effect, and multiple testing needs correction.

The table for "Sampling and Confidence Intervals: Case Study on "Confidence Intervals" and "Hypothesis Testing"" recomputes teaching assumptions in statistical-inference credibility index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

A common misreading treats statistical significance as economic importance or non-significance as no effect. Large samples make tiny differences significant, while small samples miss large effects; report effect size, interval width and practical relevance together. [1][5]

## Related

- Prerequisite: RES-011 (Sampling and Confidence Intervals); related reading: RES-011 (Sampling and Confidence Intervals); RES-012 (Hypothesis Testing and Practical Significance).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "Sampling and Confidence Intervals: Case Study on "Confidence Intervals" and "Hypothesis Testing""; figures 2 and 3 use one set of teaching assumptions in statistical-inference credibility index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="res-053-en-1-title res-053-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-053-en-1-title">Sampling and Confidence Intervals: Case Study on &quot;Confidence Intervals&quot; and &quot;Hypothesis Testing&quot; Figure 1</title>
    <desc id="res-053-en-1-desc">Figure 1 shows the mechanism chain in &quot;Sampling and Confidence Intervals: Case Study on &quot;Confidence Intervals&quot; and &quot;Hypothesis Testing&quot;&quot;: Population parameter and sample, Estimator and standard error, Confidence interval and test, Statistical and economic conclusion; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Population</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">parameter and</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Estimator and</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">standard</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Confidence</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">interval and</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Statistical</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">and economic</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Population → Estimator and → Confidence → Statistical</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Population parameter and sample&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-053-en-2-title res-053-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-053-en-2-title">Sampling and Confidence Intervals: Case Study on &quot;Confidence Intervals&quot; and &quot;Hypothesis Testing&quot; Figure 2</title>
    <desc id="res-053-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Sampling and Confidence Intervals: Case Study on &quot;Confidence Intervals&quot; and &quot;Hypothesis Testing&quot;&quot;: Small sample, low power 62, Standard test baseline 100, Large sample, narrow interval 116, Multiple-comparison false positives 50, in statistical-inference credibility index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Small sample, low</text>
    <rect x="180" y="68" width="91" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="277" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">62</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Standard test</text>
    <rect x="180" y="112" width="147" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="333" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Large sample, narrow</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">116</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Multiple-comparison</text>
    <rect x="180" y="200" width="73" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="259" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">50</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (62 / 100 / 116 / 50). Unit: statistical-inference credibility index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-053-en-3-title res-053-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-053-en-3-title">Sampling and Confidence Intervals: Case Study on &quot;Confidence Intervals&quot; and &quot;Hypothesis Testing&quot; Figure 3</title>
    <desc id="res-053-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Sampling and Confidence Intervals: Case Study on &quot;Confidence Intervals&quot; and &quot;Hypothesis Testing&quot;&quot;: Small sample, low power 62, Standard test baseline 100, Large sample, narrow interval 116, Multiple-comparison false positives 50, baseline 100, in statistical-inference credibility index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="158" width="56" height="62" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="151" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">62</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Small</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">sample,</text>
    <rect x="145" y="89" width="56" height="131" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="82" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Standard</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">test</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">116</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Large</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">sample,</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">50</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Multiple-comparison</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">false</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: statistical-inference credibility index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-053-en-4-title res-053-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-053-en-4-title">Sampling and Confidence Intervals: Case Study on &quot;Confidence Intervals&quot; and &quot;Hypothesis Testing&quot; Figure 4</title>
    <desc id="res-053-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;Sampling and Confidence Intervals: Case Study on &quot;Confidence Intervals&quot; and &quot;Hypothesis Testing&quot;&quot; in two columns: the left covers &quot;Population parameter and sample&quot;, &quot;Estimator and standard error&quot;, &quot;Confidence interval and test&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Population parameter and</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">sample&quot; is observable and</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from &quot;Estimator</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">and standard error&quot; to</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. Statistical inference</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">should report effect size,</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Statistical and economic</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Estimator and standard</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Population parameter and sample&quot; → &quot;Statistical and economic conclusion&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Population parameter and sample" to "Statistical and economic conclusion" as a conditional chain. If someone sees improvement in "Population parameter and sample" and concludes that "Statistical and economic conclusion" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Small sample, low power" with "Large sample, narrow interval": how do Estimator and standard error and Confidence interval and test change, and how do those changes push Statistical and economic conclusion to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Large sample, narrow interval).** The worked example gives Small sample, low power 62, Standard test baseline 100, Large sample, narrow interval 116 and Multiple-comparison false positives 50 (unit: statistical-inference credibility index points). Compute the gap and percentage change of Large sample, narrow interval versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Multiple-comparison false positives).** Compute the gap and ratio between Multiple-comparison false positives 50 and Small sample, low power 62 (ratio to two decimals), then compute the percentage change of Multiple-comparison false positives versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "Introductory Statistics 2e, 7.1 The Central Limit Theorem for Sample Means (Averages)" (OpenStax). What kind of claim about "Population parameter and sample" or "Estimator and standard error" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 62, 100, 116 and 50 (Small sample, low power, Standard test baseline, Large sample, narrow interval, Multiple-comparison false positives; unit: statistical-inference credibility index points). What type of evidence are these numbers? If a report says the Multiple-comparison false positives scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Statistical inference should report effect size, interval and sample size, not p-values alone; significance is not economic importance, non-significance is not no effect, and multiple testing needs correction." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes RES-011 ("Sampling and Confidence Intervals"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Estimator and standard error → Confidence interval and test" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Statistical and economic conclusion" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Statistical inference should report effect size, interval and sample size, not p-values alone; significance is not economic importance, non-significance is not no effect, and multiple testing needs correction." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Multiple-comparison false positives (50 statistical-inference credibility index points) is most likely to be mislabelled as measured data.
12. **Evidence location.** Figures 2 and 3 show Small sample, low power, Standard test baseline, Large sample, narrow interval and Multiple-comparison false positives at 62 / 100 / 116 / 50 (statistical-inference credibility index points). If a report cites only Large sample, narrow interval (116) as a "forecast", identify two errors and rewrite the statement accurately.
13. **Test design.** To test the article's core judgement about "Statistical and economic conclusion", which two types of evidence should be collected, and which rival explanation does each rule out?
14. **Applied case.** Choose a real object (household, firm, market or policy), apply the chain "Population parameter and sample → Estimator and standard error → Confidence interval and test → Statistical and economic conclusion" and propose three observable indicators plus one boundary condition.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Population parameter and sample" → "Estimator and standard error" → "Confidence interval and test" → "Statistical and economic conclusion"; unless "Estimator and standard error" or "Confidence interval and test" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Small sample, low power", the combination of Estimator and standard error and Confidence interval and test leaves Statistical and economic conclusion at 62 (statistical-inference credibility index points); under "Large sample, narrow interval" both improve and Statistical and economic conclusion reaches 116. The chain breaks if Estimator and standard error is offset by an external institutional or price shock, or if Confidence interval and test cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 116 − 100 = +16 (statistical-inference credibility index points); percentage change (+16 ÷ 100) × 100% = 16.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 50 − 62 = -12 (statistical-inference credibility index points); ratio 50 ÷ 62 ≈ 0.81; versus baseline (50 − 100) ÷ 100 × 100% = -50.0%. Multiple-comparison false positives (50) is above the lowest Small sample, low power (62); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Population parameter and sample" and "Estimator and standard error". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Confidence interval and test" to "Statistical and economic conclusion", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in statistical-inference credibility index points with Multiple-comparison false positives set to 50, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Statistical and economic conclusion; (ii) the unit (statistical-inference credibility index points) and baseline scenario (Standard test baseline, baseline value 100); (iii) the four scenario labels and values (Small sample, low power, Standard test baseline, Large sample, narrow interval, Multiple-comparison false positives); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Population parameter and sample" that moves both "Estimator and standard error" and "Statistical and economic conclusion", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Confidence interval and test". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Statistical and economic conclusion should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Estimator and standard error" and "Confidence interval and test" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the statistical-inference credibility index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Estimator and standard error" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Confidence interval and test" are comparable; and (iii) whether the measurement convention and baseline (100) for statistical-inference credibility index points are consistent. Conditional hypothesis: if these three conditions hold, then "Statistical inference should report effect size, interval and sample size, not p-values alone; significance is not economic importance, non-significance is not no effect, and multiple testing needs correction."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (statistical-inference credibility index points), baseline (Standard test baseline, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 116 − 100 = +16, 16.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.
12. **Model answer:** Error one: treating teaching assumptions as measured data or a forecast; error two: ignoring the baseline Standard test baseline (100) and the other scenarios Small sample, low power and Multiple-comparison false positives. Accurate version: under teaching assumptions in statistical-inference credibility index points, Large sample, narrow interval is 116, used to show the "Estimator and standard error → Confidence interval and test" transmission; it is not a real outcome or forecast. **Scoring guide:** Identifies the evidence-type error (1 point); notes the missing baseline and scenarios (1 point); gives an accurate statement with unit and teaching status (2 points). **Common mistake:** Describing the illustrative numbers in figures 2 and 3 as forecasts or official statistics.
13. **Model answer:** First, direct measurement evidence on Confidence interval and test and Statistical and economic conclusion rules out the misreading that a change in "Population parameter and sample" alone implies the outcome. Second, comparative or counterfactual evidence where "Estimator and standard error" changes while other conditions stay similar rules out simultaneous shocks and reverse causation. If the two conflict, downgrade the conclusion to a conditional claim. **Scoring guide:** Two specific types of evidence (2 points); clear link to rival explanations (2 points). **Common mistake:** Repeating the article conclusion without evidence that distinguishes its mechanism from alternatives.
14. **Model answer:** Example: with "Standard test baseline" as the baseline, observe (1) a change indicator for "Population parameter and sample"; (2) intermediate indicators for "Estimator and standard error" and "Confidence interval and test"; and (3) an outcome indicator for "Statistical and economic conclusion" measured in statistical-inference credibility index points or a compatible convention. Boundary: Statistical inference should report effect size, interval and sample size, not p-values alone; significance is not economic importance, non-significance is not no effect, and multiple testing needs correction.; if a middle link is missing or definitions differ, the article's numbers cannot be transferred directly. **Scoring guide:** Three indicators match the chain (2 points); boundary condition is specific (2 points). **Common mistake:** Choosing only an outcome indicator, skipping intermediate links, or ignoring definitions and scope.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] Introductory Statistics 2e, 7.1 The Central Limit Theorem for Sample Means (Averages) (OpenStax) | checks definitions, conventions or institutional background for "Population parameter and sample" and "Estimator and standard error"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] Introductory Statistics 2e, 8.2 A Single Population Mean using the Student t Distribution (OpenStax) | checks institutional facts and measurement conventions behind "Estimator and standard error" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] e-Handbook of Statistical Methods, 1.3.5.2 Confidence Limits for the Mean (National Institute of Standards and Technology) | checks evidence or measurement conventions linking "Confidence interval and test" to "Statistical and economic conclusion"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] DataBank (World Bank) | offers alternative explanations, cross-case context or background for "Statistical and economic conclusion"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] NIST data and standards (NIST) | adds research background and further-reading leads on "Population parameter and sample"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [6] OECD data (OECD) | checks definitions, conventions or institutional background for "Population parameter and sample" and "Estimator and standard error"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [7] Data-Snooping, Technical Trading Rule Performance, and the Bootstrap (Journal of Finance, 54(5), 1647-1691) | checks institutional facts and measurement conventions behind "Estimator and standard error" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [8] Seasonal adjustment (Office for National Statistics (UK)) | checks evidence or measurement conventions linking "Confidence interval and test" to "Statistical and economic conclusion"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [9] National assessment for learning outcomes in Laos, grade 5, world around us (minimal competency) — World Bank Open Data indicator (World Bank) | offers alternative explanations, cross-case context or background for "Statistical and economic conclusion"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [10] TIMSS in Moldova, Mathematics (mean score) — World Bank Open Data indicator (World Bank) | adds research background and further-reading leads on "Population parameter and sample"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [11] National assessment for learning outcomes in Niger, CE2, French, minimal competency (%) — World Bank Open Data indicator (World Bank) | checks definitions, conventions or institutional background for "Population parameter and sample" and "Estimator and standard error"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [12] PASEC in Senegal, French (mean score) — World Bank Open Data indicator (World Bank) | checks institutional facts and measurement conventions behind "Estimator and standard error" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Sampling and Confidence Intervals: Case Study on "Confidence Intervals" and "Hypothesis Testing"", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

<div data-photo="PH-RES-011-01"></div>

## Sources

1. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e, 7.1 The Central Limit Theorem for Sample Means (Averages)*. OpenStax. <https://openstax.org/books/introductory-statistics-2e/pages/7-1-the-central-limit-theorem-for-sample-means-averages> (accessed: 2026-10-30)
2. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e, 8.2 A Single Population Mean using the Student t Distribution*. OpenStax. <https://openstax.org/books/introductory-statistics-2e/pages/8-2-a-single-population-mean-using-the-student-t-distribution> (accessed: 2026-10-30)
3. NIST/SEMATECH. *e-Handbook of Statistical Methods, 1.3.5.2 Confidence Limits for the Mean*. National Institute of Standards and Technology. <https://www.itl.nist.gov/div898/handbook/eda/section3/eda352.htm> (accessed: 2026-10-30)
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/> (accessed: 2026-11-25)
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/> (accessed: 2026-11-25)
6. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed: 2026-11-25)
7. Ryan Sullivan; Allan Timmermann; Halbert White. *Data-Snooping, Technical Trading Rule Performance, and the Bootstrap*. Journal of Finance, 54(5), 1647-1691. <https://ideas.repec.org/a/bla/jfinan/v54y1999i5p1647-1691.html> (accessed: 2026-10-30)
8. Office for National Statistics. *Seasonal adjustment*. Office for National Statistics (UK). <https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/seasonaladjustment> (accessed: 2026-11-25)
9. World Bank. *National assessment for learning outcomes in Laos, grade 5, world around us (minimal competency) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.8_LAO.LEAR.TEST.5.WORLD.MIN> (accessed 2026-12-19)
10. World Bank. *TIMSS in Moldova, Mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.8_MDA.TIMSS.MAT.MEAN> (accessed 2026-12-19)
11. World Bank. *National assessment for learning outcomes in Niger, CE2, French, minimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.8_NER.LEAR.TEST.CE2.FR.MIN> (accessed 2026-12-19)
12. World Bank. *PASEC in Senegal, French (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.8_SEN.PASEC.FR.MEAN> (accessed 2026-12-19)
