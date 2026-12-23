---
lang: en
title: "Difference-in-Differences (DID): Parallel Trends, Treatment Timing and Heterogeneous Effects"
slug: difference-in-differences-parallel-trends-2026
summary: "Explain DID identification, event-study tests and bias with staggered timing, comparing staggered DID with synthetic control."
---

## Definition

Difference-in-differences compares the before–after change in a treated group with the before–after change in a control group; identification needs parallel trends: absent treatment, outcomes would follow the same trend. This cannot be tested directly and is supported by pre-trends, covariate balance and placebo tests.

With staggered treatment timing, two-way fixed effects (TWFE) can put negative weights on some units when effects are heterogeneous, even reversing signs; modern estimators such as event studies, Callaway–Sant’Anna, Sun–Abraham or Borusyak estimate group–period effects and aggregate them. [1][2]

## Intuition

Think of DID as comparing two schools’ test gains: treated gains 10 points and controls gain 4 from an easier exam, so the net effect is about 6; but if the treated school was already improving faster or the exam change hit only it, parallel trends fails. [2][3]

## Formal expression

Event-study plots check whether pre-treatment coefficients are near zero and show dynamic effects; choose a base period, controls and clustering level, and watch for anticipation. If treatment timing correlates with local shocks, IV, matching or synthetic control can strengthen credibility. [3][4]

Mapped onto this article's chain, the relation runs "Treatment timing and groups → Parallel trends → Effect heterogeneity → Robust DID estimator". The teaching example takes "Two-way fixed-effects baseline" as the reference point and lists four scenarios (Two-period simple DID, Two-way fixed-effects baseline, Event study plus heterogeneity-robust, Parallel trends fail: 62/100/114/50 identification-credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Treatment timing and groups → Parallel trends → Effect heterogeneity → Robust DID estimator". The teaching example takes "Two-way fixed-effects baseline" as the reference point and lists four scenarios (Two-period simple DID, Two-way fixed-effects baseline, Event study plus heterogeneity-robust, Parallel trends fail: 62/100/114/50 identification-credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Treatment timing and groups → Parallel trends → Effect heterogeneity → Robust DID estimator". The teaching example takes "Two-way fixed-effects baseline" as the reference point and lists four scenarios (Two-period simple DID, Two-way fixed-effects baseline, Event study plus heterogeneity-robust, Parallel trends fail: 62/100/114/50 identification-credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Treatment timing and groups → Parallel trends → Effect heterogeneity → Robust DID estimator". The teaching example takes "Two-way fixed-effects baseline" as the reference point and lists four scenarios (Two-period simple DID, Two-way fixed-effects baseline, Event study plus heterogeneity-robust, Parallel trends fail: 62/100/114/50 identification-credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Treatment timing and groups → Parallel trends → Effect heterogeneity → Robust DID estimator". The teaching example takes "Two-way fixed-effects baseline" as the reference point and lists four scenarios (Two-period simple DID, Two-way fixed-effects baseline, Event study plus heterogeneity-robust, Parallel trends fail: 62/100/114/50 identification-credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Treatment timing and groups → Parallel trends → Effect heterogeneity → Robust DID estimator". The teaching example takes "Two-way fixed-effects baseline" as the reference point and lists four scenarios (Two-period simple DID, Two-way fixed-effects baseline, Event study plus heterogeneity-robust, Parallel trends fail: 62/100/114/50 identification-credibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Treatment timing and groups → Parallel trends → Effect heterogeneity → Robust DID estimator". The teaching example takes "Two-way fixed-effects baseline" as the reference point and lists four scenarios (Two-period simple DID, Two-way fixed-effects baseline, Event study plus heterogeneity-robust, Parallel trends fail: 62/100/114/50 identification-credibility index points); the values only show how conditions pass through each link, not measured data.

## When it applies

Common mistakes are treating insignificant pre-trends as proof of parallel trends (power may be low) or assuming TWFE is safe with staggered adoption. Report event studies, cohort effects and alternative estimators, and limit conclusions to comparable groups and periods. [4][5]

## Worked example

Suppose minimum-wage policies roll out across cities in batches. A simple before-after comparison attributes concurrent shocks to the policy; if treated and control cities trended differently beforehand, parallel trends fail. With staggered adoption, simple two-way fixed effects also use already-treated units as controls and can produce negative weights, so event studies and heterogeneity-robust estimators are needed.

| Scenario | Value (identification-credibility index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Two-period simple DID | 62 | -38 | -38.0% |
| Two-way fixed-effects baseline | 100 | 0 | 0.0% |
| Event study plus heterogeneity-robust | 114 | +14 | 14.0% |
| Parallel trends fail | 50 | -50 | -50.0% |

Taking Two-way fixed-effects baseline (100 identification-credibility index points) as the baseline, Event study plus heterogeneity-robust is 114: the difference is 114 − 100 = +14 (identification-credibility index points), or (+14 ÷ 100) × 100% = 14.0%; Parallel trends fail is 50, a difference of 50 − 100 = -50 (identification-credibility index points), or (-50 ÷ 100) × 100% = -50.0%. The core DID assumption is parallel trends, not that running a regression proves causation; plot event studies, test pre-trends, handle staggered adoption and heterogeneity and report placebo results.

The table for "Difference-in-Differences (DID): Parallel Trends, Treatment Timing and Heterogeneous Effects" recomputes teaching assumptions in identification-credibility index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

Common mistakes are treating correlation as causation, nominal changes as real changes, teaching examples as measured data, or ignoring that a source supports only what it explicitly states. [1][5]

The fix is not more assertions but separating layers of evidence: what the source directly states, what the formula assumes, what the teaching example shows, and what the author infers. For "Difference-in-Differences", "Parallel Trends" and "Staggered Adoption", if these layers are mixed, separate them first; if sources cover definitions but not current data, add verifiable material instead of hiding the gap in complex wording.

## Related

- Prerequisite: RES-014 (Control Variables and Confounding); related reading: RES-014 (Control Variables and Confounding); RES-015 (Causality and Identification).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "Difference-in-Differences (DID): Parallel Trends, Treatment Timing and Heterogeneous Effects"; figures 2 and 3 use one set of teaching assumptions in identification-credibility index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="res-068-en-1-title res-068-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-068-en-1-title">Difference-in-Differences (DID): Parallel Trends, Treatment Timing and Heterogeneous Effects Figure 1</title>
    <desc id="res-068-en-1-desc">Figure 1 shows the mechanism chain in &quot;Difference-in-Differences (DID): Parallel Trends, Treatment Timing and Heterogeneous Effects&quot;: Treatment timing and groups, Parallel trends, Effect heterogeneity, Robust DID estimator; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Treatment</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">timing and</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Parallel</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">trends</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Effect</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">heterogeneity</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Robust DID</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">estimator</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Treatment → Parallel → Effect → Robust DID</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Treatment timing and groups&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-068-en-2-title res-068-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-068-en-2-title">Difference-in-Differences (DID): Parallel Trends, Treatment Timing and Heterogeneous Effects Figure 2</title>
    <desc id="res-068-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Difference-in-Differences (DID): Parallel Trends, Treatment Timing and Heterogeneous Effects&quot;: Two-period simple DID 62, Two-way fixed-effects baseline 100, Event study plus heterogeneity-robust 114, Parallel trends fail 50, in identification-credibility index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Two-period simple</text>
    <rect x="180" y="68" width="92" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="278" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">62</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Two-way</text>
    <rect x="180" y="112" width="149" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="335" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Event study plus</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">114</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Parallel trends fail</text>
    <rect x="180" y="200" width="75" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="261" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">50</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (62 / 100 / 114 / 50). Unit: identification-credibility index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-068-en-3-title res-068-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-068-en-3-title">Difference-in-Differences (DID): Parallel Trends, Treatment Timing and Heterogeneous Effects Figure 3</title>
    <desc id="res-068-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Difference-in-Differences (DID): Parallel Trends, Treatment Timing and Heterogeneous Effects&quot;: Two-period simple DID 62, Two-way fixed-effects baseline 100, Event study plus heterogeneity-robust 114, Parallel trends fail 50, baseline 100, in identification-credibility index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="157" width="56" height="63" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="150" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">62</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Two-period</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">simple</text>
    <rect x="145" y="86" width="56" height="134" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="79" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Two-way</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">fixed-effects</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">114</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Event</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">study</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">50</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Parallel</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">trends</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: identification-credibility index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-068-en-4-title res-068-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-068-en-4-title">Difference-in-Differences (DID): Parallel Trends, Treatment Timing and Heterogeneous Effects Figure 4</title>
    <desc id="res-068-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;Difference-in-Differences (DID): Parallel Trends, Treatment Timing and Heterogeneous Effects&quot; in two columns: the left covers &quot;Treatment timing and groups&quot;, &quot;Parallel trends&quot;, &quot;Effect heterogeneity&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Treatment timing and</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">groups&quot; is observable and</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from &quot;Parallel</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">trends&quot; to &quot;Effect</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. The core DID assumption is</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">parallel trends, not that</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Robust DID estimator&quot; changes</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Parallel trends&quot;, so &quot;Effect</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Treatment timing and groups&quot; → &quot;Robust DID estimator&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Treatment timing and groups" to "Robust DID estimator" as a conditional chain. If someone sees improvement in "Treatment timing and groups" and concludes that "Robust DID estimator" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Two-period simple DID" with "Event study plus heterogeneity-robust": how do Parallel trends and Effect heterogeneity change, and how do those changes push Robust DID estimator to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Event study plus heterogeneity-robust).** The worked example gives Two-period simple DID 62, Two-way fixed-effects baseline 100, Event study plus heterogeneity-robust 114 and Parallel trends fail 50 (unit: identification-credibility index points). Compute the gap and percentage change of Event study plus heterogeneity-robust versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Parallel trends fail).** Compute the gap and ratio between Parallel trends fail 50 and Two-period simple DID 62 (ratio to two decimals), then compute the percentage change of Parallel trends fail versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "Introductory Statistics 2e" (OpenStax, Rice University). What kind of claim about "Treatment timing and groups" or "Parallel trends" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 62, 100, 114 and 50 (Two-period simple DID, Two-way fixed-effects baseline, Event study plus heterogeneity-robust, Parallel trends fail; unit: identification-credibility index points). What type of evidence are these numbers? If a report says the Parallel trends fail scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "The core DID assumption is parallel trends, not that running a regression proves causation; plot event studies, test pre-trends, handle staggered adoption and heterogeneity and report placebo results." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes RES-014 ("Control Variables and Confounding"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Parallel trends → Effect heterogeneity" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Robust DID estimator" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "The core DID assumption is parallel trends, not that running a regression proves causation; plot event studies, test pre-trends, handle staggered adoption and heterogeneity and report placebo results." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Parallel trends fail (50 identification-credibility index points) is most likely to be mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Treatment timing and groups" → "Parallel trends" → "Effect heterogeneity" → "Robust DID estimator"; unless "Parallel trends" or "Effect heterogeneity" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Two-period simple DID", the combination of Parallel trends and Effect heterogeneity leaves Robust DID estimator at 62 (identification-credibility index points); under "Event study plus heterogeneity-robust" both improve and Robust DID estimator reaches 114. The chain breaks if Parallel trends is offset by an external institutional or price shock, or if Effect heterogeneity cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 114 − 100 = +14 (identification-credibility index points); percentage change (+14 ÷ 100) × 100% = 14.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 50 − 62 = -12 (identification-credibility index points); ratio 50 ÷ 62 ≈ 0.81; versus baseline (50 − 100) ÷ 100 × 100% = -50.0%. Parallel trends fail (50) is above the lowest Two-period simple DID (62); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Treatment timing and groups" and "Parallel trends". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Effect heterogeneity" to "Robust DID estimator", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in identification-credibility index points with Parallel trends fail set to 50, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Robust DID estimator; (ii) the unit (identification-credibility index points) and baseline scenario (Two-way fixed-effects baseline, baseline value 100); (iii) the four scenario labels and values (Two-period simple DID, Two-way fixed-effects baseline, Event study plus heterogeneity-robust, Parallel trends fail); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Treatment timing and groups" that moves both "Parallel trends" and "Robust DID estimator", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Effect heterogeneity". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Robust DID estimator should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Parallel trends" and "Effect heterogeneity" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the identification-credibility index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Parallel trends" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Effect heterogeneity" are comparable; and (iii) whether the measurement convention and baseline (100) for identification-credibility index points are consistent. Conditional hypothesis: if these three conditions hold, then "The core DID assumption is parallel trends, not that running a regression proves causation; plot event studies, test pre-trends, handle staggered adoption and heterogeneity and report placebo results."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (identification-credibility index points), baseline (Two-way fixed-effects baseline, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 114 − 100 = +14, 14.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] Introductory Statistics 2e (OpenStax, Rice University) | checks definitions, conventions or institutional background for "Treatment timing and groups" and "Parallel trends"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] NBER Working Papers and History (NBER) | checks institutional facts and measurement conventions behind "Parallel trends" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] World Bank Open Data (World Bank) | checks evidence or measurement conventions linking "Effect heterogeneity" to "Robust DID estimator"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] Gross Domestic Product (GDP) (FRED) | offers alternative explanations, cross-case context or background for "Robust DID estimator"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] Unemployment Rate (UNRATE) (FRED) | adds research background and further-reading leads on "Treatment timing and groups"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Difference-in-Differences (DID): Parallel Trends, Treatment Timing and Heterogeneous Effects", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-034-02"></div>

## Sources

1. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e*. OpenStax, Rice University. <https://openstax.org/books/introductory-statistics-2e/pages/1-introduction> (accessed 2026-12-22)
2. National Bureau of Economic Research. *NBER Working Papers and History*. NBER. <https://www.nber.org/> (accessed 2026-12-22)
3. World Bank. *World Bank Open Data*. World Bank. <https://data.worldbank.org/> (accessed 2026-12-22)
4. Federal Reserve Bank of St. Louis. *Gross Domestic Product (GDP)*. FRED. <https://fred.stlouisfed.org/series/GDP> (accessed 2026-12-22)
5. Federal Reserve Bank of St. Louis. *Unemployment Rate (UNRATE)*. FRED. <https://fred.stlouisfed.org/series/UNRATE> (accessed 2026-12-22)
