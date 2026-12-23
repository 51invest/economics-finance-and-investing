---
lang: en
title: "Chart Integrity: Dual Axes, Log Scales, Truncated Y-Axes and Misleading Risks"
slug: chart-integrity-axes-scales-2026
summary: "Identify misreadings from dual axes, truncated y-axes, log scales and area encoding, and build a chart self-check list and accessible alternatives."
---

## Definition

Chart integrity requires visual encoding to match the data: truncated y-axes magnify small differences, dual axes can manufacture or hide correlation through scaling, log scales make equal proportional changes equidistant while changing slope intuition, and area charts invite judgements by area rather than one-dimensional length.

Misleading charts also come from connecting missing values, definition changes, sample selection and arbitrary start or end dates. Fixes include stating units, zero baselines or truncation notices, consistent definitions, showing period and source, using small multiples, and providing data tables and text summaries for key charts. [1][2]

## Intuition

Think of a truncated y-axis as a magnifying glass over a step: a 2% difference becomes a cliff; dual axes are two rulers with different scales side by side, letting the author make either line look higher, so correlations need cautious interpretation. [2][3]

## Formal expression

Self-check: (1) does the title state metric, unit and period? (2) does the y-axis start at zero, and is truncation clearly marked? (3) are dual axes necessary, or can indexing or faceting replace them? (4) are missing values, revisions and definitions explained? (5) is there a non-colour encoding such as shape or labels for colour-blind readers? (6) are data tables and sources provided? [3][4]

Mapped onto this article's chain, the relation runs "Data distribution → Axis and scale choice → Visual encoding → Chart integrity and misleading risk". The teaching example takes "Well-labelled baseline" as the reference point and lists four scenarios (Truncated axis exaggeration, Well-labelled baseline, Cautious dual axis, Log scale hides differences: 64/100/112/48 chart-integrity index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Data distribution → Axis and scale choice → Visual encoding → Chart integrity and misleading risk". The teaching example takes "Well-labelled baseline" as the reference point and lists four scenarios (Truncated axis exaggeration, Well-labelled baseline, Cautious dual axis, Log scale hides differences: 64/100/112/48 chart-integrity index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Data distribution → Axis and scale choice → Visual encoding → Chart integrity and misleading risk". The teaching example takes "Well-labelled baseline" as the reference point and lists four scenarios (Truncated axis exaggeration, Well-labelled baseline, Cautious dual axis, Log scale hides differences: 64/100/112/48 chart-integrity index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Data distribution → Axis and scale choice → Visual encoding → Chart integrity and misleading risk". The teaching example takes "Well-labelled baseline" as the reference point and lists four scenarios (Truncated axis exaggeration, Well-labelled baseline, Cautious dual axis, Log scale hides differences: 64/100/112/48 chart-integrity index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Data distribution → Axis and scale choice → Visual encoding → Chart integrity and misleading risk". The teaching example takes "Well-labelled baseline" as the reference point and lists four scenarios (Truncated axis exaggeration, Well-labelled baseline, Cautious dual axis, Log scale hides differences: 64/100/112/48 chart-integrity index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Data distribution → Axis and scale choice → Visual encoding → Chart integrity and misleading risk". The teaching example takes "Well-labelled baseline" as the reference point and lists four scenarios (Truncated axis exaggeration, Well-labelled baseline, Cautious dual axis, Log scale hides differences: 64/100/112/48 chart-integrity index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Data distribution → Axis and scale choice → Visual encoding → Chart integrity and misleading risk". The teaching example takes "Well-labelled baseline" as the reference point and lists four scenarios (Truncated axis exaggeration, Well-labelled baseline, Cautious dual axis, Log scale hides differences: 64/100/112/48 chart-integrity index points); the values only show how conditions pass through each link, not measured data.

## When it applies

Common mistakes are assuming a good-looking chart proves a strong result or that log scales are wrong. Log scales suit growth rates and orders of magnitude, but must be labelled and not read as linear slopes; no chart replaces checking the source and definition. [4][5]

## Worked example

Suppose a chart truncates the vertical axis from 98 to 102, making a 1% change look like a doubling; starting at 0 shrinks the apparent difference. A dual-axis chart whose scales are chosen freely can manufacture correlation; log scales clarify growth rates but can understate level gaps for readers who miss the label.

| Scenario | Value (chart-integrity index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Truncated axis exaggeration | 64 | -36 | -36.0% |
| Well-labelled baseline | 100 | 0 | 0.0% |
| Cautious dual axis | 112 | +12 | 12.0% |
| Log scale hides differences | 48 | -52 | -52.0% |

Taking Well-labelled baseline (100 chart-integrity index points) as the baseline, Cautious dual axis is 112: the difference is 112 − 100 = +12 (chart-integrity index points), or (+12 ÷ 100) × 100% = 12.0%; Log scale hides differences is 48, a difference of 48 − 100 = -52 (chart-integrity index points), or (-52 ÷ 100) × 100% = -52.0%. Chart design should preserve proportions, label units and axes, and avoid truncated axes, arbitrary dual axes and misleading colours; when using log scales for growth, say so explicitly.

The table for "Chart Integrity: Dual Axes, Log Scales, Truncated Y-Axes and Misleading Risks" recomputes teaching assumptions in chart-integrity index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

Common mistakes are treating correlation as causation, nominal changes as real changes, teaching examples as measured data, or ignoring that a source supports only what it explicitly states. [1][5]

The fix is not more assertions but separating layers of evidence: what the source directly states, what the formula assumes, what the teaching example shows, and what the author infers. For "Dual Axes", "Truncated Axis" and "Chart Integrity", if these layers are mixed, separate them first; if sources cover definitions but not current data, add verifiable material instead of hiding the gap in complex wording.

## Related

- Prerequisite: RES-001 (Data Units and Statistical Definitions); related reading: RES-005 (Axes, Dual Axes and Misleading Charts); RES-006 (Indexing, Logarithms and Growth Rates).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "Chart Integrity: Dual Axes, Log Scales, Truncated Y-Axes and Misleading Risks"; figures 2 and 3 use one set of teaching assumptions in chart-integrity index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="res-062-en-1-title res-062-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-062-en-1-title">Chart Integrity: Dual Axes, Log Scales, Truncated Y-Axes and Misleading Risks Figure 1</title>
    <desc id="res-062-en-1-desc">Figure 1 shows the mechanism chain in &quot;Chart Integrity: Dual Axes, Log Scales, Truncated Y-Axes and Misleading Risks&quot;: Data distribution, Axis and scale choice, Visual encoding, Chart integrity and misleading risk; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Data</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">distribution</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Axis and</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">scale choice</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Visual</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">encoding</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Chart</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">integrity and</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Data → Axis and → Visual → Chart</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Data distribution&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-062-en-2-title res-062-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-062-en-2-title">Chart Integrity: Dual Axes, Log Scales, Truncated Y-Axes and Misleading Risks Figure 2</title>
    <desc id="res-062-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Chart Integrity: Dual Axes, Log Scales, Truncated Y-Axes and Misleading Risks&quot;: Truncated axis exaggeration 64, Well-labelled baseline 100, Cautious dual axis 112, Log scale hides differences 48, in chart-integrity index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Truncated axis</text>
    <rect x="180" y="68" width="97" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="283" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">64</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Well-labelled</text>
    <rect x="180" y="112" width="152" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="338" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Cautious dual axis</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">112</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Log scale hides</text>
    <rect x="180" y="200" width="73" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="259" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">48</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (64 / 100 / 112 / 48). Unit: chart-integrity index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-062-en-3-title res-062-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-062-en-3-title">Chart Integrity: Dual Axes, Log Scales, Truncated Y-Axes and Misleading Risks Figure 3</title>
    <desc id="res-062-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Chart Integrity: Dual Axes, Log Scales, Truncated Y-Axes and Misleading Risks&quot;: Truncated axis exaggeration 64, Well-labelled baseline 100, Cautious dual axis 112, Log scale hides differences 48, baseline 100, in chart-integrity index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="150" width="56" height="70" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="143" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">64</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Truncated</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">axis</text>
    <rect x="145" y="82" width="56" height="138" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="75" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Well-labelled</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">baseline</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">112</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Cautious</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">dual axis</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">48</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Log scale</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">hides</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: chart-integrity index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-062-en-4-title res-062-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-062-en-4-title">Chart Integrity: Dual Axes, Log Scales, Truncated Y-Axes and Misleading Risks Figure 4</title>
    <desc id="res-062-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;Chart Integrity: Dual Axes, Log Scales, Truncated Y-Axes and Misleading Risks&quot; in two columns: the left covers &quot;Data distribution&quot;, &quot;Axis and scale choice&quot;, &quot;Visual encoding&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Data distribution&quot; is</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">observable and consistently</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from &quot;Axis and</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">scale choice&quot; to &quot;Visual</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. Chart design should</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">preserve proportions, label</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Chart integrity and</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Axis and scale choice&quot;, so</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Data distribution&quot; → &quot;Chart integrity and misleading risk&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Data distribution" to "Chart integrity and misleading risk" as a conditional chain. If someone sees improvement in "Data distribution" and concludes that "Chart integrity and misleading risk" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Truncated axis exaggeration" with "Cautious dual axis": how do Axis and scale choice and Visual encoding change, and how do those changes push Chart integrity and misleading risk to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Cautious dual axis).** The worked example gives Truncated axis exaggeration 64, Well-labelled baseline 100, Cautious dual axis 112 and Log scale hides differences 48 (unit: chart-integrity index points). Compute the gap and percentage change of Cautious dual axis versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Log scale hides differences).** Compute the gap and ratio between Log scale hides differences 48 and Truncated axis exaggeration 64 (ratio to two decimals), then compute the percentage change of Log scale hides differences versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "Introductory Statistics 2e" (OpenStax, Rice University). What kind of claim about "Data distribution" or "Axis and scale choice" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 64, 100, 112 and 48 (Truncated axis exaggeration, Well-labelled baseline, Cautious dual axis, Log scale hides differences; unit: chart-integrity index points). What type of evidence are these numbers? If a report says the Log scale hides differences scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Chart design should preserve proportions, label units and axes, and avoid truncated axes, arbitrary dual axes and misleading colours; when using log scales for growth, say so explicitly." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes RES-005 ("Axes, Dual Axes and Misleading Charts"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Axis and scale choice → Visual encoding" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Chart integrity and misleading risk" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Chart design should preserve proportions, label units and axes, and avoid truncated axes, arbitrary dual axes and misleading colours; when using log scales for growth, say so explicitly." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Log scale hides differences (48 chart-integrity index points) is most likely to be mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Data distribution" → "Axis and scale choice" → "Visual encoding" → "Chart integrity and misleading risk"; unless "Axis and scale choice" or "Visual encoding" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Truncated axis exaggeration", the combination of Axis and scale choice and Visual encoding leaves Chart integrity and misleading risk at 64 (chart-integrity index points); under "Cautious dual axis" both improve and Chart integrity and misleading risk reaches 112. The chain breaks if Axis and scale choice is offset by an external institutional or price shock, or if Visual encoding cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 112 − 100 = +12 (chart-integrity index points); percentage change (+12 ÷ 100) × 100% = 12.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 48 − 64 = -16 (chart-integrity index points); ratio 48 ÷ 64 ≈ 0.75; versus baseline (48 − 100) ÷ 100 × 100% = -52.0%. Log scale hides differences (48) is above the lowest Truncated axis exaggeration (64); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Data distribution" and "Axis and scale choice". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Visual encoding" to "Chart integrity and misleading risk", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in chart-integrity index points with Log scale hides differences set to 48, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Chart integrity and misleading risk; (ii) the unit (chart-integrity index points) and baseline scenario (Well-labelled baseline, baseline value 100); (iii) the four scenario labels and values (Truncated axis exaggeration, Well-labelled baseline, Cautious dual axis, Log scale hides differences); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Data distribution" that moves both "Axis and scale choice" and "Chart integrity and misleading risk", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Visual encoding". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Chart integrity and misleading risk should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Axis and scale choice" and "Visual encoding" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the chart-integrity index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Axis and scale choice" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Visual encoding" are comparable; and (iii) whether the measurement convention and baseline (100) for chart-integrity index points are consistent. Conditional hypothesis: if these three conditions hold, then "Chart design should preserve proportions, label units and axes, and avoid truncated axes, arbitrary dual axes and misleading colours; when using log scales for growth, say so explicitly."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (chart-integrity index points), baseline (Well-labelled baseline, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 112 − 100 = +12, 12.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] Introductory Statistics 2e (OpenStax, Rice University) | checks definitions, conventions or institutional background for "Data distribution" and "Axis and scale choice"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] Consumer Price Index for All Urban Consumers: All Items (CPIAUCSL) (FRED) | checks institutional facts and measurement conventions behind "Axis and scale choice" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] Gross Domestic Product (GDP) (FRED) | checks evidence or measurement conventions linking "Visual encoding" to "Chart integrity and misleading risk"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] World Bank Open Data (World Bank) | offers alternative explanations, cross-case context or background for "Chart integrity and misleading risk"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] NBER Working Papers and History (NBER) | adds research background and further-reading leads on "Data distribution"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Chart Integrity: Dual Axes, Log Scales, Truncated Y-Axes and Misleading Risks", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-031-02"></div>

## Sources

1. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e*. OpenStax, Rice University. <https://openstax.org/books/introductory-statistics-2e/pages/1-introduction> (accessed 2026-12-22)
2. Federal Reserve Bank of St. Louis. *Consumer Price Index for All Urban Consumers: All Items (CPIAUCSL)*. FRED. <https://fred.stlouisfed.org/series/CPIAUCSL> (accessed 2026-12-22)
3. Federal Reserve Bank of St. Louis. *Gross Domestic Product (GDP)*. FRED. <https://fred.stlouisfed.org/series/GDP> (accessed 2026-12-22)
4. World Bank. *World Bank Open Data*. World Bank. <https://data.worldbank.org/> (accessed 2026-12-22)
5. National Bureau of Economic Research. *NBER Working Papers and History*. NBER. <https://www.nber.org/> (accessed 2026-12-22)
