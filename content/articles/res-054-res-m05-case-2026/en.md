---
lang: en
title: "Axes, Dual Axes and Misleading Charts: Case Study on \"Coordinates\" and \"Dual Axes\""
slug: res-m05-case-2026
summary: "Starting from axes, scales, dual axes and legends, this case shows how charts shape perception of differences, trends and correlations, and which choices mislead."
---

## Definition

Charts encode data through position, length, colour and shape. Horizontal and vertical axes carry the variables, tick spacing shapes apparent slope, dual-axis charts put two unit-different series on left and right axes, legends map colours and groups, and the baseline sets the proportion of bar length. [1][2]

## Intuition

The same stock moving from 99 to 101 yuan looks like a spike when the axis starts at 98 and almost flat when it starts at 0. [2][3]

## Formal expression

Written as a conditional chain, the mechanism runs Data and question → Axes and scale choice → Visual encoding and comparison → Reader judgement and misleading risk. Across the four teaching scenarios (Truncated axis exaggeration, Well-labelled baseline, Log scale with clear labels, Dual-axis spurious correlation), Reader judgement and misleading risk takes 62 / 100 / 112 / 48 (chart-integrity index points); the chain shows how conditions pass through intermediate links, and the values are teaching demonstrations rather than measured data. [1][4]

## When it applies

Chart-design principles apply wherever data comparisons, trends and distributions are presented, especially policy reports, journalism and research. When a zoomed axis is genuinely needed, label the break explicitly; when dual axes show one driver in two units, state why and provide the underlying numbers. [3][4]

## Worked example

Suppose unemployment falls from 5.2% to 5.0% after a policy. Starting the axis at 4.9% makes the decline look like a cliff; starting at 0% shows a small move. On a dual axis with another rising indicator, a crossing may be an artefact of scaling, and correlation direction and significance need statistical testing. [4][5]

| Scenario | Value (chart-integrity index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Truncated axis exaggeration | 62 | -38 | -38.0% |
| Well-labelled baseline | 100 | 0 | 0.0% |
| Log scale with clear labels | 112 | +12 | 12.0% |
| Dual-axis spurious correlation | 48 | -52 | -52.0% |

Taking Well-labelled baseline (100 chart-integrity index points) as the baseline, Log scale with clear labels is 112: the difference is 112 − 100 = +12 (chart-integrity index points), or (+12 ÷ 100) × 100% = 12.0%; Dual-axis spurious correlation is 48, a difference of 48 − 100 = -52 (chart-integrity index points), or (-52 ÷ 100) × 100% = -52.0%. Charts are part of the argument: axes, scales, colours and windows change judgement; preserve proportions, label units and breaks, justify dual or log scales, and cite underlying data.

The table for "Axes, Dual Axes and Misleading Charts: Case Study on "Coordinates" and "Dual Axes"" recomputes teaching assumptions in chart-integrity index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

A common misreading assumes true data means an honest chart. Even accurate data can mislead through truncated axes, area scaling, 3D pie charts, rainbow colour maps and selective windows, and charts can make correlation look causal. [1][5]

## Related

- Prerequisite: RES-005 (Axes, Dual Axes and Misleading Charts); related reading: RES-005 (Axes, Dual Axes and Misleading Charts); RES-006 (Indexing, Logarithms and Growth Rates).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "Axes, Dual Axes and Misleading Charts: Case Study on "Coordinates" and "Dual Axes""; figures 2 and 3 use one set of teaching assumptions in chart-integrity index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="res-054-en-1-title res-054-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-054-en-1-title">Axes, Dual Axes and Misleading Charts: Case Study on &quot;Coordinates&quot; and &quot;Dual Axes&quot; Figure 1</title>
    <desc id="res-054-en-1-desc">Figure 1 shows the mechanism chain in &quot;Axes, Dual Axes and Misleading Charts: Case Study on &quot;Coordinates&quot; and &quot;Dual Axes&quot;&quot;: Data and question, Axes and scale choice, Visual encoding and comparison, Reader judgement and misleading risk; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Data and</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">question</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Axes and</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">scale choice</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Visual</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">encoding and</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Reader</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">judgement and</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Data and → Axes and → Visual → Reader</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Data and question&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-054-en-2-title res-054-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-054-en-2-title">Axes, Dual Axes and Misleading Charts: Case Study on &quot;Coordinates&quot; and &quot;Dual Axes&quot; Figure 2</title>
    <desc id="res-054-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Axes, Dual Axes and Misleading Charts: Case Study on &quot;Coordinates&quot; and &quot;Dual Axes&quot;&quot;: Truncated axis exaggeration 62, Well-labelled baseline 100, Log scale with clear labels 112, Dual-axis spurious correlation 48, in chart-integrity index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Truncated axis</text>
    <rect x="180" y="68" width="94" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="280" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">62</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Well-labelled</text>
    <rect x="180" y="112" width="152" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="338" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Log scale with clear</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">112</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Dual-axis spurious</text>
    <rect x="180" y="200" width="73" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="259" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">48</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (62 / 100 / 112 / 48). Unit: chart-integrity index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-054-en-3-title res-054-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-054-en-3-title">Axes, Dual Axes and Misleading Charts: Case Study on &quot;Coordinates&quot; and &quot;Dual Axes&quot; Figure 3</title>
    <desc id="res-054-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Axes, Dual Axes and Misleading Charts: Case Study on &quot;Coordinates&quot; and &quot;Dual Axes&quot;&quot;: Truncated axis exaggeration 62, Well-labelled baseline 100, Log scale with clear labels 112, Dual-axis spurious correlation 48, baseline 100, in chart-integrity index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="154" width="56" height="66" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="147" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">62</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Truncated</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">axis</text>
    <rect x="145" y="82" width="56" height="138" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="75" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Well-labelled</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">baseline</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">112</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Log scale</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">with</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">48</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Dual-axis</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">spurious</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: chart-integrity index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-054-en-4-title res-054-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-054-en-4-title">Axes, Dual Axes and Misleading Charts: Case Study on &quot;Coordinates&quot; and &quot;Dual Axes&quot; Figure 4</title>
    <desc id="res-054-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;Axes, Dual Axes and Misleading Charts: Case Study on &quot;Coordinates&quot; and &quot;Dual Axes&quot;&quot; in two columns: the left covers &quot;Data and question&quot;, &quot;Axes and scale choice&quot;, &quot;Visual encoding and comparison&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Data and question&quot; is</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">observable and consistently</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from &quot;Axes and</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">scale choice&quot; to &quot;Visual</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. Charts are part of the</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">argument: axes, scales,</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Reader judgement and</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Axes and scale choice&quot;, so</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Data and question&quot; → &quot;Reader judgement and misleading risk&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Data and question" to "Reader judgement and misleading risk" as a conditional chain. If someone sees improvement in "Data and question" and concludes that "Reader judgement and misleading risk" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Truncated axis exaggeration" with "Log scale with clear labels": how do Axes and scale choice and Visual encoding and comparison change, and how do those changes push Reader judgement and misleading risk to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Log scale with clear labels).** The worked example gives Truncated axis exaggeration 62, Well-labelled baseline 100, Log scale with clear labels 112 and Dual-axis spurious correlation 48 (unit: chart-integrity index points). Compute the gap and percentage change of Log scale with clear labels versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Dual-axis spurious correlation).** Compute the gap and ratio between Dual-axis spurious correlation 48 and Truncated axis exaggeration 62 (ratio to two decimals), then compute the percentage change of Dual-axis spurious correlation versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "NIST/SEMATECH e-Handbook of Statistical Methods, 1.3.3.26 Scatter Plot" (National Institute of Standards and Technology). What kind of claim about "Data and question" or "Axes and scale choice" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 62, 100, 112 and 48 (Truncated axis exaggeration, Well-labelled baseline, Log scale with clear labels, Dual-axis spurious correlation; unit: chart-integrity index points). What type of evidence are these numbers? If a report says the Dual-axis spurious correlation scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Charts are part of the argument: axes, scales, colours and windows change judgement; preserve proportions, label units and breaks, justify dual or log scales, and cite underlying data." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes RES-005 ("Axes, Dual Axes and Misleading Charts"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Axes and scale choice → Visual encoding and comparison" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Reader judgement and misleading risk" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Charts are part of the argument: axes, scales, colours and windows change judgement; preserve proportions, label units and breaks, justify dual or log scales, and cite underlying data." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Dual-axis spurious correlation (48 chart-integrity index points) is most likely to be mislabelled as measured data.
12. **Evidence location.** Figures 2 and 3 show Truncated axis exaggeration, Well-labelled baseline, Log scale with clear labels and Dual-axis spurious correlation at 62 / 100 / 112 / 48 (chart-integrity index points). If a report cites only Log scale with clear labels (112) as a "forecast", identify two errors and rewrite the statement accurately.
13. **Test design.** To test the article's core judgement about "Reader judgement and misleading risk", which two types of evidence should be collected, and which rival explanation does each rule out?
14. **Applied case.** Choose a real object (household, firm, market or policy), apply the chain "Data and question → Axes and scale choice → Visual encoding and comparison → Reader judgement and misleading risk" and propose three observable indicators plus one boundary condition.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Data and question" → "Axes and scale choice" → "Visual encoding and comparison" → "Reader judgement and misleading risk"; unless "Axes and scale choice" or "Visual encoding and comparison" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Truncated axis exaggeration", the combination of Axes and scale choice and Visual encoding and comparison leaves Reader judgement and misleading risk at 62 (chart-integrity index points); under "Log scale with clear labels" both improve and Reader judgement and misleading risk reaches 112. The chain breaks if Axes and scale choice is offset by an external institutional or price shock, or if Visual encoding and comparison cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 112 − 100 = +12 (chart-integrity index points); percentage change (+12 ÷ 100) × 100% = 12.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 48 − 62 = -14 (chart-integrity index points); ratio 48 ÷ 62 ≈ 0.77; versus baseline (48 − 100) ÷ 100 × 100% = -52.0%. Dual-axis spurious correlation (48) is above the lowest Truncated axis exaggeration (62); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Data and question" and "Axes and scale choice". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Visual encoding and comparison" to "Reader judgement and misleading risk", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in chart-integrity index points with Dual-axis spurious correlation set to 48, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Reader judgement and misleading risk; (ii) the unit (chart-integrity index points) and baseline scenario (Well-labelled baseline, baseline value 100); (iii) the four scenario labels and values (Truncated axis exaggeration, Well-labelled baseline, Log scale with clear labels, Dual-axis spurious correlation); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Data and question" that moves both "Axes and scale choice" and "Reader judgement and misleading risk", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Visual encoding and comparison". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Reader judgement and misleading risk should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Axes and scale choice" and "Visual encoding and comparison" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the chart-integrity index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Axes and scale choice" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Visual encoding and comparison" are comparable; and (iii) whether the measurement convention and baseline (100) for chart-integrity index points are consistent. Conditional hypothesis: if these three conditions hold, then "Charts are part of the argument: axes, scales, colours and windows change judgement; preserve proportions, label units and breaks, justify dual or log scales, and cite underlying data."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (chart-integrity index points), baseline (Well-labelled baseline, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 112 − 100 = +12, 12.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.
12. **Model answer:** Error one: treating teaching assumptions as measured data or a forecast; error two: ignoring the baseline Well-labelled baseline (100) and the other scenarios Truncated axis exaggeration and Dual-axis spurious correlation. Accurate version: under teaching assumptions in chart-integrity index points, Log scale with clear labels is 112, used to show the "Axes and scale choice → Visual encoding and comparison" transmission; it is not a real outcome or forecast. **Scoring guide:** Identifies the evidence-type error (1 point); notes the missing baseline and scenarios (1 point); gives an accurate statement with unit and teaching status (2 points). **Common mistake:** Describing the illustrative numbers in figures 2 and 3 as forecasts or official statistics.
13. **Model answer:** First, direct measurement evidence on Visual encoding and comparison and Reader judgement and misleading risk rules out the misreading that a change in "Data and question" alone implies the outcome. Second, comparative or counterfactual evidence where "Axes and scale choice" changes while other conditions stay similar rules out simultaneous shocks and reverse causation. If the two conflict, downgrade the conclusion to a conditional claim. **Scoring guide:** Two specific types of evidence (2 points); clear link to rival explanations (2 points). **Common mistake:** Repeating the article conclusion without evidence that distinguishes its mechanism from alternatives.
14. **Model answer:** Example: with "Well-labelled baseline" as the baseline, observe (1) a change indicator for "Data and question"; (2) intermediate indicators for "Axes and scale choice" and "Visual encoding and comparison"; and (3) an outcome indicator for "Reader judgement and misleading risk" measured in chart-integrity index points or a compatible convention. Boundary: Charts are part of the argument: axes, scales, colours and windows change judgement; preserve proportions, label units and breaks, justify dual or log scales, and cite underlying data.; if a middle link is missing or definitions differ, the article's numbers cannot be transferred directly. **Scoring guide:** Three indicators match the chain (2 points); boundary condition is specific (2 points). **Common mistake:** Choosing only an outcome indicator, skipping intermediate links, or ignoring definitions and scope.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] NIST/SEMATECH e-Handbook of Statistical Methods, 1.3.3.26 Scatter Plot (National Institute of Standards and Technology) | checks definitions, conventions or institutional background for "Data and question" and "Axes and scale choice"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] NIST/SEMATECH e-Handbook of Statistical Methods, 1.3.3.14 Histogram (National Institute of Standards and Technology) | checks institutional facts and measurement conventions behind "Axes and scale choice" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] Introductory Statistics 2e, 2.2 Histograms, Frequency Polygons, and Time Series Graphs (OpenStax) | checks evidence or measurement conventions linking "Visual encoding and comparison" to "Reader judgement and misleading risk"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] DataBank (World Bank) | offers alternative explanations, cross-case context or background for "Reader judgement and misleading risk"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] NIST data and standards (NIST) | adds research background and further-reading leads on "Data and question"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [6] OECD data (OECD) | checks definitions, conventions or institutional background for "Data and question" and "Axes and scale choice"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [7] NIST Digital Library of Mathematical Functions, 4.2 Logarithm (National Institute of Standards and Technology) | checks institutional facts and measurement conventions behind "Axes and scale choice" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [8] Seasonal adjustment (Office for National Statistics (UK)) | checks evidence or measurement conventions linking "Visual encoding and comparison" to "Reader judgement and misleading risk"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [9] National assessment for learning outcomes in Ethiopia, grade 12, Biology, optimal competency (%) — World Bank Open Data indicator (World Bank) | offers alternative explanations, cross-case context or background for "Reader judgement and misleading risk"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [10] National assessment for learning outcomes in Georgia, grade 1, English, students in lowest level (%) — World Bank Open Data indicator (World Bank) | adds research background and further-reading leads on "Data and question"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [11] National assessment for learning outcomes in Ghana, P3, English, students above proficient levels (%) — World Bank Open Data indicator (World Bank) | checks definitions, conventions or institutional background for "Data and question" and "Axes and scale choice"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [12] PASEC in Guinea, CP2, French and Mathematics, mean score at the end of year (%) — World Bank Open Data indicator (World Bank) | checks institutional facts and measurement conventions behind "Axes and scale choice" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Axes, Dual Axes and Misleading Charts: Case Study on "Coordinates" and "Dual Axes"", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

<div data-photo="PH-RES-005-01"></div>

## Sources

1. National Institute of Standards and Technology; SEMATECH. *NIST/SEMATECH e-Handbook of Statistical Methods, 1.3.3.26 Scatter Plot*. National Institute of Standards and Technology. <https://www.itl.nist.gov/div898/handbook/eda/section3/eda33q.htm> (accessed: 2026-10-30)
2. National Institute of Standards and Technology; SEMATECH. *NIST/SEMATECH e-Handbook of Statistical Methods, 1.3.3.14 Histogram*. National Institute of Standards and Technology. <https://www.itl.nist.gov/div898/handbook/eda/section3/eda33e.htm> (accessed: 2026-10-30)
3. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e, 2.2 Histograms, Frequency Polygons, and Time Series Graphs*. OpenStax. <https://openstax.org/books/introductory-statistics-2e/pages/2-2-histograms-frequency-polygons-and-time-series-graphs> (accessed: 2026-10-30)
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/> (accessed: 2026-11-25)
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/> (accessed: 2026-11-25)
6. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed: 2026-11-25)
7. National Institute of Standards and Technology. *NIST Digital Library of Mathematical Functions, 4.2 Logarithm*. National Institute of Standards and Technology. <https://dlmf.nist.gov/4.2> (accessed: 2026-11-21)
8. Office for National Statistics. *Seasonal adjustment*. Office for National Statistics (UK). <https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/seasonaladjustment> (accessed: 2026-11-25)
9. World Bank. *National assessment for learning outcomes in Ethiopia, grade 12, Biology, optimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.9_ETH.LEAR.TEST.12.BIO.OPT> (accessed 2026-12-19)
10. World Bank. *National assessment for learning outcomes in Georgia, grade 1, English, students in lowest level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.9_GEO.LEAR.TEST.1.ENG.LOWEST> (accessed 2026-12-19)
11. World Bank. *National assessment for learning outcomes in Ghana, P3, English, students above proficient levels (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.9_GHA.LEAR.TEST.P3.ENG.ABOV.PROF> (accessed 2026-12-19)
12. World Bank. *PASEC in Guinea, CP2, French and Mathematics, mean score at the end of year (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.9_GIN.PASEC.CP2.FR.MATH.MEAN.BEG> (accessed 2026-12-19)
