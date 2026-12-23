---
lang: en
title: "Missing Data, Revisions and Point-in-Time Data: Missing Mechanisms and Availability Bias"
slug: missing-data-vintages-pit-2026
summary: "Distinguish MCAR, MAR and MNAR, and explain how revisions, release timing and point-in-time datasets affect backtests and research conclusions."
---

## Definition

Missing data have three common mechanisms: missing completely at random (MCAR, missingness unrelated to any variable), missing at random (MAR, missingness explained by observed variables) and missing not at random (MNAR, missingness related to the unobserved value itself). Dropping incomplete rows is acceptable under MCAR but causes selection bias under MAR or MNAR, where multiple imputation or sensitivity analysis is needed [1][2].

Macro data are revised: initial, final and benchmarked values can differ materially, and release timing determines what was visible at the time. Point-in-time (PIT) or vintage datasets store the value available on each release date to avoid look-ahead bias. Backtesting a past trading rule on today’s revised GDP or unemployment overstates performance, because the market did not know those final values then [2][4]. [1][2]

## Intuition

Think of data as a news story rewritten over time: the first draft is what readers saw then, the final version is corrected years later; testing past decisions on the final version is like grading an exam with answers unavailable at exam time—accurate-looking but not replicable. [2][3]

## Formal expression

Let $Y$ be the value and $M$ the missing indicator. If $P(M=1|Y_{obs},Y_{miss}) = P(M=1|Y_{obs})$, data are MAR and imputation can use observed covariates; if missingness depends on $Y_{miss}$ itself, data are MNAR and need bounds or selection models. Revision bias can be measured by mean and mean-squared differences between first-release and latest values; the teaching indices (base 100, low 90, high 108, stress 84) only illustrate version differences, not actual revision magnitudes [1][3][5]. [3][4]

Mapped onto this article's chain, the relation runs "Missingness mechanism → Processing and imputation → Vintages and revisions → Point-in-Time evaluation". The teaching example takes "Simple imputation baseline" as the reference point and lists four scenarios (Complete-case bias, Simple imputation baseline, Multiple imputation with real-time vintages, Look-ahead revised data: 62/100/112/46 data-availability credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Missingness mechanism → Processing and imputation → Vintages and revisions → Point-in-Time evaluation". The teaching example takes "Simple imputation baseline" as the reference point and lists four scenarios (Complete-case bias, Simple imputation baseline, Multiple imputation with real-time vintages, Look-ahead revised data: 62/100/112/46 data-availability credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Missingness mechanism → Processing and imputation → Vintages and revisions → Point-in-Time evaluation". The teaching example takes "Simple imputation baseline" as the reference point and lists four scenarios (Complete-case bias, Simple imputation baseline, Multiple imputation with real-time vintages, Look-ahead revised data: 62/100/112/46 data-availability credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Missingness mechanism → Processing and imputation → Vintages and revisions → Point-in-Time evaluation". The teaching example takes "Simple imputation baseline" as the reference point and lists four scenarios (Complete-case bias, Simple imputation baseline, Multiple imputation with real-time vintages, Look-ahead revised data: 62/100/112/46 data-availability credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Missingness mechanism → Processing and imputation → Vintages and revisions → Point-in-Time evaluation". The teaching example takes "Simple imputation baseline" as the reference point and lists four scenarios (Complete-case bias, Simple imputation baseline, Multiple imputation with real-time vintages, Look-ahead revised data: 62/100/112/46 data-availability credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Missingness mechanism → Processing and imputation → Vintages and revisions → Point-in-Time evaluation". The teaching example takes "Simple imputation baseline" as the reference point and lists four scenarios (Complete-case bias, Simple imputation baseline, Multiple imputation with real-time vintages, Look-ahead revised data: 62/100/112/46 data-availability credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Missingness mechanism → Processing and imputation → Vintages and revisions → Point-in-Time evaluation". The teaching example takes "Simple imputation baseline" as the reference point and lists four scenarios (Complete-case bias, Simple imputation baseline, Multiple imputation with real-time vintages, Look-ahead revised data: 62/100/112/46 data-availability credibility index points); the values only show how conditions pass through each link, not measured data.

## When it applies

Conditions include a defensible missingness assumption, a correctly specified imputation model, manageable sample size and missing share, and an accurate release calendar. When missingness is extensive or related to outcomes, imputation creates false precision; when series have benchmark revisions, seasonal adjustment or redefinitions, fix the vintage date, record release timing and run sensitivity checks [2][4]. [4][5]

## Worked example

Suppose high-income households are less likely to answer income questions; dropping missing cases biases the mean downward, while multiple imputation reduces bias but must report uncertainty. Backtesting a macro strategy with today's revised GDP rather than the initial vintage available at the time creates look-ahead bias and overstates returns.

| Scenario | Value (data-availability credibility index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Complete-case bias | 62 | -38 | -38.0% |
| Simple imputation baseline | 100 | 0 | 0.0% |
| Multiple imputation with real-time vintages | 112 | +12 | 12.0% |
| Look-ahead revised data | 46 | -54 | -54.0% |

Taking Simple imputation baseline (100 data-availability credibility index points) as the baseline, Multiple imputation with real-time vintages is 112: the difference is 112 − 100 = +12 (data-availability credibility index points), or (+12 ÷ 100) × 100% = 12.0%; Look-ahead revised data is 46, a difference of 46 − 100 = -54 (data-availability credibility index points), or (-54 ÷ 100) × 100% = -54.0%. Missing data and revisions both change conclusions; state the missingness mechanism and imputation method, and distinguish first releases, revisions and Point-in-Time vintages to avoid look-ahead bias.

The table for "Missing Data, Revisions and Point-in-Time Data: Missing Mechanisms and Availability Bias" recomputes teaching assumptions in data-availability credibility index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

Common mistakes are treating complete-case deletion as “clean data” or assuming the latest revision equals what was known historically. Another is ignoring release dates: even without revisions, late publication creates look-ahead bias. Report raw missing shares, imputation methods, vintage dates and sensitivity of main results. [1][5]

The fix is not more assertions but separating layers of evidence: what the source directly states, what the formula assumes, what the teaching example shows, and what the author infers. For "Missing Mechanism", "Data Revision" and "Point-in-Time Data", if these layers are mixed, separate them first; if sources cover definitions but not current data, add verifiable material instead of hiding the gap in complex wording.

## Related

- Prerequisite: RES-001 (Data Units and Statistical Definitions); related reading: RES-008 (A Reproducible Research Workflow); RES-029 (Data Versioning, Pipelines and Reproducible Experiments).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "Missing Data, Revisions and Point-in-Time Data: Missing Mechanisms and Availability Bias"; figures 2 and 3 use one set of teaching assumptions in data-availability credibility index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="res-060-en-1-title res-060-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-060-en-1-title">Missing Data, Revisions and Point-in-Time Data: Missing Mechanisms and Availability Bias Figure 1</title>
    <desc id="res-060-en-1-desc">Figure 1 shows the mechanism chain in &quot;Missing Data, Revisions and Point-in-Time Data: Missing Mechanisms and Availability Bias&quot;: Missingness mechanism, Processing and imputation, Vintages and revisions, Point-in-Time evaluation; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Missingness</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">process</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Processing</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">and</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Vintages and</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">revisions</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Point-in-Time</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">evaluation</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Missingness → Processing → Vintages and → Point-in-Time</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Missingness process&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-060-en-2-title res-060-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-060-en-2-title">Missing Data, Revisions and Point-in-Time Data: Missing Mechanisms and Availability Bias Figure 2</title>
    <desc id="res-060-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Missing Data, Revisions and Point-in-Time Data: Missing Mechanisms and Availability Bias&quot;: Complete-case bias 62, Simple imputation baseline 100, Multiple imputation with real-time vintages 112, Look-ahead revised data 46, in data-availability credibility index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Complete-case bias</text>
    <rect x="180" y="68" width="94" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="280" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">62</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Simple imputation</text>
    <rect x="180" y="112" width="152" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="338" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Multiple imputation</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">112</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Look-ahead revised</text>
    <rect x="180" y="200" width="70" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="256" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">46</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (62 / 100 / 112 / 46). Unit: data-availability credibility index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-060-en-3-title res-060-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-060-en-3-title">Missing Data, Revisions and Point-in-Time Data: Missing Mechanisms and Availability Bias Figure 3</title>
    <desc id="res-060-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Missing Data, Revisions and Point-in-Time Data: Missing Mechanisms and Availability Bias&quot;: Complete-case bias 62, Simple imputation baseline 100, Multiple imputation with real-time vintages 112, Look-ahead revised data 46, baseline 100, in data-availability credibility index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="151" width="56" height="69" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="144" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">62</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Complete-case</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">bias</text>
    <rect x="145" y="82" width="56" height="138" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="75" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Simple</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">imputation</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">112</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Multiple</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">imputation</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">46</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Look-ahead</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">revised</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: data-availability credibility index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-060-en-4-title res-060-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-060-en-4-title">Missing Data, Revisions and Point-in-Time Data: Missing Mechanisms and Availability Bias Figure 4</title>
    <desc id="res-060-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;Missing Data, Revisions and Point-in-Time Data: Missing Mechanisms and Availability Bias&quot; in two columns: the left covers &quot;Missingness mechanism&quot;, &quot;Processing and imputation&quot;, &quot;Vintages and revisions&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Missingness process&quot; is</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">observable and consistently</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from &quot;Processing</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">and imputation&quot; to &quot;Vintages</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. Missing data and revisions</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">both change conclusions</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Point-in-Time evaluation&quot;</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Processing and imputation&quot;,</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Missingness mechanism&quot; → &quot;Point-in-Time evaluation&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Missingness mechanism" to "Point-in-Time evaluation" as a conditional chain. If someone sees improvement in "Missingness mechanism" and concludes that "Point-in-Time evaluation" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Complete-case bias" with "Multiple imputation with real-time vintages": how do Processing and imputation and Vintages and revisions change, and how do those changes push Point-in-Time evaluation to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Multiple imputation with real-time vintages).** The worked example gives Complete-case bias 62, Simple imputation baseline 100, Multiple imputation with real-time vintages 112 and Look-ahead revised data 46 (unit: data-availability credibility index points). Compute the gap and percentage change of Multiple imputation with real-time vintages versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Look-ahead revised data).** Compute the gap and ratio between Look-ahead revised data 46 and Complete-case bias 62 (ratio to two decimals), then compute the percentage change of Look-ahead revised data versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "Introductory Statistics 2e" (OpenStax, Rice University). What kind of claim about "Missingness mechanism" or "Processing and imputation" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 62, 100, 112 and 46 (Complete-case bias, Simple imputation baseline, Multiple imputation with real-time vintages, Look-ahead revised data; unit: data-availability credibility index points). What type of evidence are these numbers? If a report says the Look-ahead revised data scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Missing data and revisions both change conclusions; state the missingness mechanism and imputation method, and distinguish first releases, revisions and Point-in-Time vintages to avoid look-ahead bias." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes RES-008 ("A Reproducible Research Workflow"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Processing and imputation → Vintages and revisions" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Point-in-Time evaluation" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Missing data and revisions both change conclusions; state the missingness mechanism and imputation method, and distinguish first releases, revisions and Point-in-Time vintages to avoid look-ahead bias." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Look-ahead revised data (46 data-availability credibility index points) is most likely to be mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Missingness mechanism" → "Processing and imputation" → "Vintages and revisions" → "Point-in-Time evaluation"; unless "Processing and imputation" or "Vintages and revisions" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Complete-case bias", the combination of Processing and imputation and Vintages and revisions leaves Point-in-Time evaluation at 62 (data-availability credibility index points); under "Multiple imputation with real-time vintages" both improve and Point-in-Time evaluation reaches 112. The chain breaks if Processing and imputation is offset by an external institutional or price shock, or if Vintages and revisions cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 112 − 100 = +12 (data-availability credibility index points); percentage change (+12 ÷ 100) × 100% = 12.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 46 − 62 = -16 (data-availability credibility index points); ratio 46 ÷ 62 ≈ 0.74; versus baseline (46 − 100) ÷ 100 × 100% = -54.0%. Look-ahead revised data (46) is above the lowest Complete-case bias (62); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Missingness mechanism" and "Processing and imputation". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Vintages and revisions" to "Point-in-Time evaluation", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in data-availability credibility index points with Look-ahead revised data set to 46, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Point-in-Time evaluation; (ii) the unit (data-availability credibility index points) and baseline scenario (Simple imputation baseline, baseline value 100); (iii) the four scenario labels and values (Complete-case bias, Simple imputation baseline, Multiple imputation with real-time vintages, Look-ahead revised data); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Missingness mechanism" that moves both "Processing and imputation" and "Point-in-Time evaluation", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Vintages and revisions". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Point-in-Time evaluation should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Processing and imputation" and "Vintages and revisions" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the data-availability credibility index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Processing and imputation" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Vintages and revisions" are comparable; and (iii) whether the measurement convention and baseline (100) for data-availability credibility index points are consistent. Conditional hypothesis: if these three conditions hold, then "Missing data and revisions both change conclusions; state the missingness mechanism and imputation method, and distinguish first releases, revisions and Point-in-Time vintages to avoid look-ahead bias."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (data-availability credibility index points), baseline (Simple imputation baseline, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 112 − 100 = +12, 12.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] Introductory Statistics 2e (OpenStax, Rice University) | checks definitions, conventions or institutional background for "Missingness mechanism" and "Processing and imputation"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] Gross Domestic Product (GDP) (FRED) | checks institutional facts and measurement conventions behind "Processing and imputation" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] Unemployment Rate (UNRATE) (FRED) | checks evidence or measurement conventions linking "Vintages and revisions" to "Point-in-Time evaluation"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] Gross Domestic Product (BEA) | offers alternative explanations, cross-case context or background for "Point-in-Time evaluation"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] Employment Situation (BLS) | adds research background and further-reading leads on "Missingness mechanism"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Missing Data, Revisions and Point-in-Time Data: Missing Mechanisms and Availability Bias", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-054-02"></div>

## Sources

1. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e*. OpenStax, Rice University. <https://openstax.org/books/introductory-statistics-2e/pages/1-introduction> (accessed 2026-12-22)
2. Federal Reserve Bank of St. Louis. *Gross Domestic Product (GDP)*. FRED. <https://fred.stlouisfed.org/series/GDP> (accessed 2026-12-22)
3. Federal Reserve Bank of St. Louis. *Unemployment Rate (UNRATE)*. FRED. <https://fred.stlouisfed.org/series/UNRATE> (accessed 2026-12-22)
4. U.S. Bureau of Economic Analysis. *Gross Domestic Product*. BEA. <https://www.bea.gov/data/gdp/gross-domestic-product> (accessed 2026-12-22)
5. U.S. Bureau of Labor Statistics. *Employment Situation*. BLS. <https://www.bls.gov/ces/> (accessed 2026-12-22)
