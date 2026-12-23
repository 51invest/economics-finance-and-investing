---
lang: en
title: "External Validity, Transportability and Heterogeneous Treatment Effects"
slug: external-validity-transportability-heterogeneous-effects-2026
summary: "An experiment or quasi-experiment that works in one sample need not hold in another population, region or period."
---

## Definition

An experiment or quasi-experiment that works in one sample need not hold in another population, region or period. This article explains how external validity differs from statistical generalisation, how heterogeneous treatment effects are identified, and how observable characteristics and mechanisms support transport to new settings.

The analysis connects External Validity, Transportability and Heterogeneous Treatment Effects. Internal validity asks what the causal effect is in this sample, while external validity asks whether it holds elsewhere; randomisation secures the former but does not make the sample representative of a country, other industries or the future. [1][2]

## Intuition

A result that holds in one sample may fail in another city, population or period because treatment effects are usually heterogeneous. To judge where it travels, identify the mechanism and the conditions it requires, then compare observable characteristics between the experimental and target settings; replication across several settings is more persuasive than internal validity alone in one sample.

## Formal expression

Writing the relation as a conditional function gives External validity = F(Internal validity, Heterogeneous effects, Observable traits; other conditions). Comparative statics depend on the marginal response at each link; the teaching scenarios in the worked example (Sample-only/Baseline/Mechanism + multi-site/External failure: 66/78/96/52 transportability index points) only illustrate this relation and are not measured data.

## Conditions

Transportability depends on data coverage and structural stability in the target; with general-equilibrium effects, spillovers or long-run behavioural adaptation, local experimental effects do not extrapolate simply.

Treatment effects often vary with age, income, institutions, risk and baseline levels, so averages conceal group differences; subgroup analysis needs pre-registration, multiple-testing correction and adequate power or it finds chance heterogeneity. [2][3]

## Worked example

An experiment valid in one sample need not hold in another population, region or period. Reporting only a sample average treatment effect without mechanisms or heterogeneity scores 66 on transportability; the baseline 78; identifying heterogeneous effects, explaining them with observables and mechanisms, and testing across sites reach 96; a target population driven by different effect modifiers cuts it to 52. Randomisation delivers internal validity, not representativeness.

| Scenario | Value (transportability index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Sample-only | 66 | -12 | -15.4% |
| Baseline | 78 | 0 | 0.0% |
| Mechanism + multi-site | 96 | +18 | 23.1% |
| External failure | 52 | -26 | -33.3% |

Taking Baseline (78 transportability index points) as the baseline, Mechanism + multi-site is 96: the difference is 96 − 78 = +18 (transportability index points), or (+18 ÷ 78) × 100% = 23.1%; External failure is 52, a difference of 52 − 78 = -26 (transportability index points), or (-26 ÷ 78) × 100% = -33.3%. Discuss external validity by stating the target population, sources of effect heterogeneity and institutional conditions; before transporting a result, list the variables likely to change the treatment effect and test them.

The table for "External Validity, Transportability and Heterogeneous Treatment Effects" recomputes teaching assumptions in transportability index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common misreadings

Turning a significant lab or single-region result into a universal law, or treating statistical significance as proof of transportability.

Transport to a new setting requires specifying the target population, treatment version and implementation conditions, reweighting or modelling heterogeneity with observable covariates, and testing whether mechanisms still operate; if the intermediate conditions change, the old effect should not be transplanted. [4][5]

## Related

- Prerequisite: RES-001 (Data Units and Statistical Definitions); related reading: RES-024 (Evidence Hierarchies and Research Reports); RES-034 (Research Reading and Writing: Question, Evidence and Reproduction).

## Figures

The three figures show the mechanism chain, scenario comparison and numeric review for "External Validity, Transportability and Heterogeneous Treatment Effects"; figures 2 and 3 use one set of teaching assumptions in transportability index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="res-082-en-1-title res-082-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-082-en-1-title">External Validity, Transportability and Heterogeneous Treatment Effects Figure 1</title>
    <desc id="res-082-en-1-desc">Figure 1 shows the mechanism chain in &quot;External Validity, Transportability and Heterogeneous Treatment Effects&quot;: Internal validity, Heterogeneous effects, Observable traits, External validity; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Internal</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">validity</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Heterogeneous</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">effects</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Observable</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">traits</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">External</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">validity</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Internal → Heterogeneous → Observable → External</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Internal validity&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-082-en-2-title res-082-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-082-en-2-title">External Validity, Transportability and Heterogeneous Treatment Effects Figure 2</title>
    <desc id="res-082-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;External Validity, Transportability and Heterogeneous Treatment Effects&quot;: Sample-only 66, Baseline 78, Mechanism + multi-site 96, External failure 52, in transportability index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Sample-only</text>
    <rect x="180" y="68" width="117" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="303" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">66</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Baseline</text>
    <rect x="180" y="112" width="138" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="324" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">78</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">process + multi-site</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">96</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">External shortfall</text>
    <rect x="180" y="200" width="92" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="278" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">52</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (66 / 78 / 96 / 52). Unit: transportability index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-082-en-3-title res-082-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-082-en-3-title">External Validity, Transportability and Heterogeneous Treatment Effects Figure 3</title>
    <desc id="res-082-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;External Validity, Transportability and Heterogeneous Treatment Effects&quot;: Sample-only 66, Baseline 78, Mechanism + multi-site 96, External failure 52, baseline 78, in transportability index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="142" width="56" height="78" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="135" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">66</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Sample-on</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">ly</text>
    <rect x="145" y="109" width="56" height="111" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="102" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">78</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">96</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">process +</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">multi-site</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">52</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">External</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">shortfall</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 78; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 78). Unit: transportability index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Internal validity" to "External validity" as a conditional chain. If someone sees improvement in "Internal validity" and concludes that "External validity" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Sample-only" with "Mechanism + multi-site": how do Heterogeneous effects and Observable traits change, and how do those changes push External validity to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Mechanism + multi-site).** The worked example gives Sample-only 66, Baseline 78, Mechanism + multi-site 96 and External failure 52 (unit: transportability index points). Compute the gap and percentage change of Mechanism + multi-site versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (External failure).** Compute the gap and ratio between External failure 52 and Sample-only 66 (ratio to two decimals), then compute the percentage change of External failure versus baseline 78 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "Introductory Statistics 2e, 1.1 Definitions of Statistics, Probability, and Key Terms" (OpenStax). What kind of claim about "Internal validity" or "Heterogeneous effects" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 66, 78, 96 and 52 (Sample-only, Baseline, Mechanism + multi-site, External failure; unit: transportability index points). What type of evidence are these numbers? If a report says the External failure scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Discuss external validity by stating the target population, sources of effect heterogeneity and institutional conditions; before transporting a result, list the variables likely to change the treatment effect and test them." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes RES-024 ("Evidence Hierarchies and Research Reports"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Heterogeneous effects → Observable traits" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "External validity" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Discuss external validity by stating the target population, sources of effect heterogeneity and institutional conditions; before transporting a result, list the variables likely to change the treatment effect and test them." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario External failure (52 transportability index points) is most likely to be mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Internal validity" → "Heterogeneous effects" → "Observable traits" → "External validity"; unless "Heterogeneous effects" or "Observable traits" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Sample-only", the combination of Heterogeneous effects and Observable traits leaves External validity at 66 (transportability index points); under "Mechanism + multi-site" both improve and External validity reaches 96. The chain breaks if Heterogeneous effects is offset by an external institutional or price shock, or if Observable traits cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 96 − 78 = +18 (transportability index points); percentage change (+18 ÷ 78) × 100% = 23.1%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 52 − 66 = -14 (transportability index points); ratio 52 ÷ 66 ≈ 0.79; versus baseline (52 − 78) ÷ 78 × 100% = -33.3%. External failure (52) is above the lowest Sample-only (66); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Internal validity" and "Heterogeneous effects". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Observable traits" to "External validity", and the teaching value 78 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 78. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in transportability index points with External failure set to 52, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of External validity; (ii) the unit (transportability index points) and baseline scenario (Baseline, baseline value 78); (iii) the four scenario labels and values (Sample-only, Baseline, Mechanism + multi-site, External failure); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Internal validity" that moves both "Heterogeneous effects" and "External validity", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Observable traits". Testable implications: after controlling for the external shock or using a consistent definition, the difference in External validity should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Heterogeneous effects" and "Observable traits" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the transportability index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Heterogeneous effects" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Observable traits" are comparable; and (iii) whether the measurement convention and baseline (78) for transportability index points are consistent. Conditional hypothesis: if these three conditions hold, then "Discuss external validity by stating the target population, sources of effect heterogeneity and institutional conditions; before transporting a result, list the variables likely to change the treatment effect and test them."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (transportability index points), baseline (Baseline, baseline value 78) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 96 − 78 = +18, 23.1%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] Introductory Statistics 2e, 1.1 Definitions of Statistics, Probability, and Key Terms (OpenStax) | checks definitions, conventions or institutional background for "Internal validity" and "Heterogeneous effects"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] NBER Working Papers and History (NBER) | checks institutional facts and measurement conventions behind "Heterogeneous effects" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] OECD data (OECD) | checks evidence or measurement conventions linking "Observable traits" to "External validity"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] World Bank Open Data (World Bank) | offers alternative explanations, cross-case context or background for "External validity"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] Dissemination Standards Bulletin Board: Special Data Dissemination Standard, introduction (International Monetary Fund) | adds research background and further-reading leads on "Internal validity"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "External Validity, Transportability and Heterogeneous Treatment Effects", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

The documentary photograph below supplements the objects, institutions or historical background discussed here; all photographs come from open licences that allow commercial reuse and adaptation, and they support explanation without replacing the text or data figures.

<div data-photo="PH-RES-009-02"></div>

## Sources

1. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e, 1.1 Definitions of Statistics, Probability, and Key Terms*. OpenStax. <https://openstax.org/books/introductory-statistics-2e/pages/1-1-definitions-of-statistics-probability-and-key-terms> (accessed 2026-12-22)
2. National Bureau of Economic Research. *NBER Working Papers and History*. NBER. <https://www.nber.org/> (accessed 2026-12-22)
3. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-12-22)
4. World Bank. *World Bank Open Data*. World Bank. <https://data.worldbank.org/> (accessed 2026-12-22)
5. International Monetary Fund. *Dissemination Standards Bulletin Board: Special Data Dissemination Standard, introduction*. International Monetary Fund. <https://dsbb.imf.org/sdds/introduction> (accessed 2026-12-22)
