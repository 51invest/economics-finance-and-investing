---
lang: en
title: "Synthetic Control Methods: Constructing Counterfactuals in Regional Policy Evaluation"
slug: synthetic-control-regional-policy-case-studies-2026
summary: "When a single region adopts a policy and no ideal control exists, synthetic control builds a weighted combination of untreated regions to reproduce the pre-treatment path."
---

## Definition

When a single region adopts a policy and no ideal control exists, synthetic control builds a weighted combination of untreated regions to reproduce the pre-treatment path. This article explains weight selection, interpretation, fit diagnostics and placebo inference, and notes its limits.

The analysis connects Synthetic Control, Counterfactual Construction and Placebo Test. Synthetic control chooses weights on predictors and covariates so the synthetic region tracks the treated region before policy; a post-treatment gap far beyond historical fit error is preliminary evidence of policy effect. [1][2]

## Intuition

When the treatment unit is a single region, there is no identical control, so synthetic control weights several untreated regions to build a synthetic twin whose pre-policy path tracks the treated unit closely. The post-policy gap is actual minus synthetic. Poor pre-fit or extrapolating weights outside common support undermines credibility, so placebo tests and sensible weights are essential.

## Formal expression

Writing the relation as a conditional function gives Post-policy gap = F(Pre-treatment predictors, Weight optimisation, Synthetic counterfactual; other conditions). Comparative statics depend on the marginal response at each link; the teaching scenarios in the worked example (Poor pre-fit/Baseline/Good fit + placebo/Extrapolation: 64/78/96/52 synthetic-control credibility index points) only illustrate this relation and are not measured data.

## Conditions

Synthetic control fits one treated unit and a clear policy date; multiple treated regions or anticipation call for grouped or alternative methods, and spillovers in the donor pool contaminate the counterfactual.

Results depend heavily on the donor pool, predictors and pre-treatment window; donors should be structurally comparable and unaffected by the same policy, or weights may combine heterogeneous regions into an economically meaningless synthetic unit. [2][3]

## Worked example

When one region adopts a policy, synthetic control weights untreated regions to reproduce its pre-policy path. Large pre-treatment fit error scores 64 on credibility; the baseline 78; a close multi-period pre-fit, interpretable weights and placebo tests reach 96; a treated region far outside the donor pool requires extreme extrapolation and cuts it to 52. Post-policy gaps matter only if they exceed pre-fit error and placebo variation.

| Scenario | Value (synthetic-control credibility index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Poor pre-fit | 64 | -14 | -17.9% |
| Baseline | 78 | 0 | 0.0% |
| Good fit + placebo | 96 | +18 | 23.1% |
| Extrapolation | 52 | -26 | -33.3% |

Taking Baseline (78 synthetic-control credibility index points) as the baseline, Good fit + placebo is 96: the difference is 96 − 78 = +18 (synthetic-control credibility index points), or (+18 ÷ 78) × 100% = 23.1%; Extrapolation is 52, a difference of 52 − 78 = -26 (synthetic-control credibility index points), or (-26 ÷ 78) × 100% = -33.3%. Report pre-treatment fit, weight distribution and placebo inference for synthetic controls rather than treating weights as causal structure; applicability requires the treated unit to lie within the donor convex hull and no policy spillovers.

The table for "Synthetic Control Methods: Constructing Counterfactuals in Regional Policy Evaluation" recomputes teaching assumptions in synthetic-control credibility index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common misreadings

Treating good pre-treatment fit as identified policy effect, or ignoring donors affected by the same policy.

Inference usually relies on permutation or placebo tests, treating each donor in turn as if treated and comparing the distribution of post-treatment gaps; an extreme rank is more persuasive yet still needs spillover and structural-change checks. [4][5]

## Related

- Prerequisite: RES-001 (Data Units and Statistical Definitions); related reading: RES-014 (Control Variables and Confounding); RES-015 (Causality and Identification).

## Figures

The three figures show the mechanism chain, scenario comparison and numeric review for "Synthetic Control Methods: Constructing Counterfactuals in Regional Policy Evaluation"; figures 2 and 3 use one set of teaching assumptions in synthetic-control credibility index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="res-078-en-1-title res-078-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-078-en-1-title">Synthetic Control Methods: Constructing Counterfactuals in Regional Policy Evaluation Figure 1</title>
    <desc id="res-078-en-1-desc">Figure 1 shows the mechanism chain in &quot;Synthetic Control Methods: Constructing Counterfactuals in Regional Policy Evaluation&quot;: Pre-treatment predictors, Weight optimisation, Synthetic counterfactual, Post-policy gap; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Pre-treatment</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">predictors</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Weight</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">optimisation</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Synthetic</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">counterfactual</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Post-policy</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">gap</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Pre-treatment → Weight → Synthetic → Post-policy</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Pre-treatment predictors&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-078-en-2-title res-078-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-078-en-2-title">Synthetic Control Methods: Constructing Counterfactuals in Regional Policy Evaluation Figure 2</title>
    <desc id="res-078-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Synthetic Control Methods: Constructing Counterfactuals in Regional Policy Evaluation&quot;: Poor pre-fit 64, Baseline 78, Good fit + placebo 96, Extrapolation 52, in synthetic-control credibility index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Poor pre-fit</text>
    <rect x="180" y="68" width="113" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="299" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">64</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Baseline</text>
    <rect x="180" y="112" width="138" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="324" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">78</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Good fit + placebo</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">96</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Extrapolation</text>
    <rect x="180" y="200" width="92" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="278" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">52</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (64 / 78 / 96 / 52). Unit: synthetic-control credibility index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-078-en-3-title res-078-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-078-en-3-title">Synthetic Control Methods: Constructing Counterfactuals in Regional Policy Evaluation Figure 3</title>
    <desc id="res-078-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Synthetic Control Methods: Constructing Counterfactuals in Regional Policy Evaluation&quot;: Poor pre-fit 64, Baseline 78, Good fit + placebo 96, Extrapolation 52, baseline 78, in synthetic-control credibility index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="147" width="56" height="73" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="140" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">64</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Poor</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">pre-fit</text>
    <rect x="145" y="109" width="56" height="111" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="102" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">78</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">96</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Good fit</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">+ placebo</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">52</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Extrapola</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">tion</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 78; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 78). Unit: synthetic-control credibility index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Pre-treatment predictors" to "Post-policy gap" as a conditional chain. If someone sees improvement in "Pre-treatment predictors" and concludes that "Post-policy gap" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Poor pre-fit" with "Good fit + placebo": how do Weight optimisation and Synthetic counterfactual change, and how do those changes push Post-policy gap to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Good fit + placebo).** The worked example gives Poor pre-fit 64, Baseline 78, Good fit + placebo 96 and Extrapolation 52 (unit: synthetic-control credibility index points). Compute the gap and percentage change of Good fit + placebo versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Extrapolation).** Compute the gap and ratio between Extrapolation 52 and Poor pre-fit 64 (ratio to two decimals), then compute the percentage change of Extrapolation versus baseline 78 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "Introductory Statistics 2e, 1.1 Definitions of Statistics, Probability, and Key Terms" (OpenStax). What kind of claim about "Pre-treatment predictors" or "Weight optimisation" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 64, 78, 96 and 52 (Poor pre-fit, Baseline, Good fit + placebo, Extrapolation; unit: synthetic-control credibility index points). What type of evidence are these numbers? If a report says the Extrapolation scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Report pre-treatment fit, weight distribution and placebo inference for synthetic controls rather than treating weights as causal structure; applicability requires the treated unit to lie within the donor convex hull and no policy spillovers." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes RES-014 ("Control Variables and Confounding"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Weight optimisation → Synthetic counterfactual" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Post-policy gap" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Report pre-treatment fit, weight distribution and placebo inference for synthetic controls rather than treating weights as causal structure; applicability requires the treated unit to lie within the donor convex hull and no policy spillovers." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Extrapolation (52 synthetic-control credibility index points) is most likely to be mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Pre-treatment predictors" → "Weight optimisation" → "Synthetic counterfactual" → "Post-policy gap"; unless "Weight optimisation" or "Synthetic counterfactual" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Poor pre-fit", the combination of Weight optimisation and Synthetic counterfactual leaves Post-policy gap at 64 (synthetic-control credibility index points); under "Good fit + placebo" both improve and Post-policy gap reaches 96. The chain breaks if Weight optimisation is offset by an external institutional or price shock, or if Synthetic counterfactual cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 96 − 78 = +18 (synthetic-control credibility index points); percentage change (+18 ÷ 78) × 100% = 23.1%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 52 − 64 = -12 (synthetic-control credibility index points); ratio 52 ÷ 64 ≈ 0.81; versus baseline (52 − 78) ÷ 78 × 100% = -33.3%. Extrapolation (52) is above the lowest Poor pre-fit (64); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Pre-treatment predictors" and "Weight optimisation". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Synthetic counterfactual" to "Post-policy gap", and the teaching value 78 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 78. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in synthetic-control credibility index points with Extrapolation set to 52, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Post-policy gap; (ii) the unit (synthetic-control credibility index points) and baseline scenario (Baseline, baseline value 78); (iii) the four scenario labels and values (Poor pre-fit, Baseline, Good fit + placebo, Extrapolation); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Pre-treatment predictors" that moves both "Weight optimisation" and "Post-policy gap", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Synthetic counterfactual". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Post-policy gap should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Weight optimisation" and "Synthetic counterfactual" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the synthetic-control credibility index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Weight optimisation" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Synthetic counterfactual" are comparable; and (iii) whether the measurement convention and baseline (78) for synthetic-control credibility index points are consistent. Conditional hypothesis: if these three conditions hold, then "Report pre-treatment fit, weight distribution and placebo inference for synthetic controls rather than treating weights as causal structure; applicability requires the treated unit to lie within the donor convex hull and no policy spillovers."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (synthetic-control credibility index points), baseline (Baseline, baseline value 78) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 96 − 78 = +18, 23.1%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] Introductory Statistics 2e, 1.1 Definitions of Statistics, Probability, and Key Terms (OpenStax) | checks definitions, conventions or institutional background for "Pre-treatment predictors" and "Weight optimisation"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] NBER Working Papers and History (NBER) | checks institutional facts and measurement conventions behind "Weight optimisation" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] OECD data (OECD) | checks evidence or measurement conventions linking "Synthetic counterfactual" to "Post-policy gap"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] World Bank Open Data (World Bank) | offers alternative explanations, cross-case context or background for "Post-policy gap"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] Dissemination Standards Bulletin Board: Special Data Dissemination Standard, introduction (International Monetary Fund) | adds research background and further-reading leads on "Pre-treatment predictors"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Synthetic Control Methods: Constructing Counterfactuals in Regional Policy Evaluation", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

The documentary photograph below supplements the objects, institutions or historical background discussed here; all photographs come from open licences that allow commercial reuse and adaptation, and they support explanation without replacing the text or data figures.

<div data-photo="PH-RES-012-01"></div>

## Sources

1. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e, 1.1 Definitions of Statistics, Probability, and Key Terms*. OpenStax. <https://openstax.org/books/introductory-statistics-2e/pages/1-1-definitions-of-statistics-probability-and-key-terms> (accessed 2026-12-22)
2. National Bureau of Economic Research. *NBER Working Papers and History*. NBER. <https://www.nber.org/> (accessed 2026-12-22)
3. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-12-22)
4. World Bank. *World Bank Open Data*. World Bank. <https://data.worldbank.org/> (accessed 2026-12-22)
5. International Monetary Fund. *Dissemination Standards Bulletin Board: Special Data Dissemination Standard, introduction*. International Monetary Fund. <https://dsbb.imf.org/sdds/introduction> (accessed 2026-12-22)
