---
lang: en
title: "Performance Attribution: Separating Allocation, Selection and Currency"
slug: performance-attribution-allocation-selection-currency-2026
summary: "Outperformance may come from asset allocation, security selection, currency or shared risk exposures, and misattribution creates wrong incentives."
---

## Definition

Outperformance may come from asset allocation, security selection, currency or shared risk exposures, and misattribution creates wrong incentives. This article explains Brinson attribution, factor attribution and currency attribution, and the data and assumptions each requires.

The analysis connects Performance Attribution, Allocation Effect and Selection Effect. Brinson attribution splits excess return into allocation, selection and interaction effects: allocation compares portfolio and benchmark category weights, selection measures security performance within categories, and interaction captures their joint deviation. [1][2]

## Intuition

Beating a benchmark need not come from good stock picking; it may come from holding the right asset mix, or simply from currency moves and common factors. Decomposing returns into allocation, selection within asset classes and currency effects shows where performance actually came from. Crediting beta and exchange gains to managerial skill invites disappointment when style or rates change, so attribution should separate luck, exposure and skill.

## Formal expression

Writing the relation as a conditional function gives Performance attribution = F(Asset weights, Within-class selection, FX & common factors; other conditions). Comparative statics depend on the marginal response at each link; the teaching scenarios in the worked example (Allocation drag/Baseline/Positive allocation & selection/FX reversal: 72/80/96/60 excess-return attribution index points) only illustrate this relation and are not measured data.

## Conditions

Attribution depends on benchmark choice and horizon; stale valuations of illiquid assets distort allocation and selection effects, and hedge costs plus derivative margin change net contributions.

Factor attribution decomposes exposures into market, size, value, momentum, credit and other risk factors, leaving security-specific return; model choice, factor definitions and risk-estimation error change results, so robustness checks are needed. [2][3]

## Worked example

A global portfolio's benchmark holds 60% equities, 30% bonds and 10% cash. Underweighting the strongest asset class scores 72 on an attribution index; the baseline 80; positive allocation and security selection together reach 96; an unhedged FX reversal offsetting overseas returns cuts it to 60. Brinson attribution separates allocation, selection and interaction, while currency attribution treats FX separately.

| Scenario | Value (excess-return attribution index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Allocation drag | 72 | -8 | -10.0% |
| Baseline | 80 | 0 | 0.0% |
| Positive allocation & selection | 96 | +16 | 20.0% |
| FX reversal | 60 | -20 | -25.0% |

Taking Baseline (80 excess-return attribution index points) as the baseline, Positive allocation & selection is 96: the difference is 96 − 80 = +16 (excess-return attribution index points), or (+16 ÷ 80) × 100% = 20.0%; FX reversal is 60, a difference of 60 − 80 = -20 (excess-return attribution index points), or (-20 ÷ 80) × 100% = -25.0%. Fix the benchmark and return basis before attributing performance, then separate allocation, selection, interaction and currency; models use different data and assumptions and should not double-count the same excess return.

The table for "Performance Attribution: Separating Allocation, Selection and Currency" recomputes teaching assumptions in excess-return attribution index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common misreadings

Crediting all excess return over a benchmark to stock picking, or judging a manager by one year’s ranking.

Cross-border portfolios must separate currency contribution from local-currency asset returns and include hedge instrument results; evaluation combines peers, benchmark, risk-adjusted returns and multiple horizons so one period’s luck is not mistaken for skill. [4][5]

## Related

- Prerequisite: INV-001 (Writing Investment Goals and Constraints); related reading: INV-021 (Performance Evaluation and Attribution); INV-033 (Performance Attribution: Where the Return Came From).

## Figures

The three figures show the mechanism chain, scenario comparison and numeric review for "Performance Attribution: Separating Allocation, Selection and Currency"; figures 2 and 3 use one set of teaching assumptions in excess-return attribution index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="inv-086-en-1-title inv-086-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-086-en-1-title">Performance Attribution: Separating Allocation, Selection and Currency Figure 1</title>
    <desc id="inv-086-en-1-desc">Figure 1 shows the mechanism chain in &quot;Performance Attribution: Separating Allocation, Selection and Currency&quot;: Asset weights, Within-class selection, FX &amp; common factors, Performance attribution; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Asset weights</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Within-class</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">selection</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">FX &amp; common</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">factors</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Performance</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">attribution</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Asset weights → Within-class → FX &amp; common → Performance</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Asset weights&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-086-en-2-title inv-086-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-086-en-2-title">Performance Attribution: Separating Allocation, Selection and Currency Figure 2</title>
    <desc id="inv-086-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Performance Attribution: Separating Allocation, Selection and Currency&quot;: Allocation drag 72, Baseline 80, Positive allocation &amp; selection 96, FX reversal 60, in excess-return attribution index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Allocation drag</text>
    <rect x="180" y="68" width="128" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="314" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">72</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Baseline</text>
    <rect x="180" y="112" width="142" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="328" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">80</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Positive allocation</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">96</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">FX reversal</text>
    <rect x="180" y="200" width="106" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="292" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">60</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (72 / 80 / 96 / 60). Unit: excess-return attribution index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-086-en-3-title inv-086-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-086-en-3-title">Performance Attribution: Separating Allocation, Selection and Currency Figure 3</title>
    <desc id="inv-086-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Performance Attribution: Separating Allocation, Selection and Currency&quot;: Allocation drag 72, Baseline 80, Positive allocation &amp; selection 96, FX reversal 60, baseline 80, in excess-return attribution index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="140" width="56" height="80" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="133" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">72</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Allocation</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">drag</text>
    <rect x="145" y="113" width="56" height="107" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="106" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">80</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">96</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Positive</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">allocation</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">60</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">FX</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">reversal</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 80; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 80). Unit: excess-return attribution index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Asset weights" to "Performance attribution" as a conditional chain. If someone sees improvement in "Asset weights" and concludes that "Performance attribution" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Allocation drag" with "Positive allocation & selection": how do Within-class selection and FX & common factors change, and how do those changes push Performance attribution to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Positive allocation & selection).** The worked example gives Allocation drag 72, Baseline 80, Positive allocation & selection 96 and FX reversal 60 (unit: excess-return attribution index points). Compute the gap and percentage change of Positive allocation & selection versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (FX reversal).** Compute the gap and ratio between FX reversal 60 and Allocation drag 72 (ratio to two decimals), then compute the percentage change of FX reversal versus baseline 80 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "OECD data" (OECD). What kind of claim about "Asset weights" or "Within-class selection" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 72, 80, 96 and 60 (Allocation drag, Baseline, Positive allocation & selection, FX reversal; unit: excess-return attribution index points). What type of evidence are these numbers? If a report says the FX reversal scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Fix the benchmark and return basis before attributing performance, then separate allocation, selection, interaction and currency; models use different data and assumptions and should not double-count the same excess return." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes INV-021 ("Performance Evaluation and Attribution"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Within-class selection → FX & common factors" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Performance attribution" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Fix the benchmark and return basis before attributing performance, then separate allocation, selection, interaction and currency; models use different data and assumptions and should not double-count the same excess return." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario FX reversal (60 excess-return attribution index points) is most likely to be mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Asset weights" → "Within-class selection" → "FX & common factors" → "Performance attribution"; unless "Within-class selection" or "FX & common factors" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Allocation drag", the combination of Within-class selection and FX & common factors leaves Performance attribution at 72 (excess-return attribution index points); under "Positive allocation & selection" both improve and Performance attribution reaches 96. The chain breaks if Within-class selection is offset by an external institutional or price shock, or if FX & common factors cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 96 − 80 = +16 (excess-return attribution index points); percentage change (+16 ÷ 80) × 100% = 20.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 60 − 72 = -12 (excess-return attribution index points); ratio 60 ÷ 72 ≈ 0.83; versus baseline (60 − 80) ÷ 80 × 100% = -25.0%. FX reversal (60) is above the lowest Allocation drag (72); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Asset weights" and "Within-class selection". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "FX & common factors" to "Performance attribution", and the teaching value 80 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 80. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in excess-return attribution index points with FX reversal set to 60, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Performance attribution; (ii) the unit (excess-return attribution index points) and baseline scenario (Baseline, baseline value 80); (iii) the four scenario labels and values (Allocation drag, Baseline, Positive allocation & selection, FX reversal); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Asset weights" that moves both "Within-class selection" and "Performance attribution", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "FX & common factors". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Performance attribution should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Within-class selection" and "FX & common factors" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the excess-return attribution index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Within-class selection" operates in the same way in the target setting; (ii) whether the constraints or costs behind "FX & common factors" are comparable; and (iii) whether the measurement convention and baseline (80) for excess-return attribution index points are consistent. Conditional hypothesis: if these three conditions hold, then "Fix the benchmark and return basis before attributing performance, then separate allocation, selection, interaction and currency; models use different data and assumptions and should not double-count the same excess return."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (excess-return attribution index points), baseline (Baseline, baseline value 80) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 96 − 80 = +16, 20.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] OECD data (OECD) | checks definitions, conventions or institutional background for "Asset weights" and "Within-class selection"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] Beginners' Guide to Asset Allocation, Diversification, and Rebalancing (U.S. Securities and Exchange Commission) | checks institutional facts and measurement conventions behind "Within-class selection" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] Asset Allocation and Diversification (FINRA) | checks evidence or measurement conventions linking "FX & common factors" to "Performance attribution"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] Net acquisition of financial assets (% of GDP) — World Development Indicators (World Bank) | offers alternative explanations, cross-case context or background for "Performance attribution"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] Federal Reserve data (Federal Reserve) | adds research background and further-reading leads on "Asset weights"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Performance Attribution: Separating Allocation, Selection and Currency", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

The documentary photograph below supplements the objects, institutions or historical background discussed here; all photographs come from open licences that allow commercial reuse and adaptation, and they support explanation without replacing the text or data figures. asset allocation and financial institutions. Documentary photograph (source date: 2022-04-12 14:38:28); see the original source page for date and location.

<div data-photo="PH-INV-019-01"></div>

## Sources

1. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-12-22)
2. U.S. Securities and Exchange Commission. *Beginners' Guide to Asset Allocation, Diversification, and Rebalancing*. U.S. Securities and Exchange Commission. <https://www.sec.gov/investor/pubs/assetallocation.htm> (accessed 2026-12-22)
3. FINRA. *Asset Allocation and Diversification*. FINRA. <https://www.finra.org/investors/investing/investing-basics/asset-allocation-diversification> (accessed 2026-12-22)
4. World Bank. *Net acquisition of financial assets (% of GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/GC.AST.TOTL.GD.ZS> (accessed 2026-12-22)
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-12-22)
