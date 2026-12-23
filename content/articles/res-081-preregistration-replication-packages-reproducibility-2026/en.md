---
lang: en
title: "Pre-Registration, Replication Packages and Reproducibility Checks"
slug: preregistration-replication-packages-reproducibility-2026
summary: "Reproducible research requires not only runnable code but traceable data, sample rules, computational environment and analytical choices."
---

## Definition

Reproducible research requires not only runnable code but traceable data, sample rules, computational environment and analytical choices. This article lays out a workflow from pre-registration and environment locking to replication packages and independent reruns, distinguishing reproducibility from replication.

The analysis connects Pre-Registration, Replication Package and Reproducibility. Pre-registration fixes hypotheses, primary outcomes, sample exclusions and statistical tests before analysis, preventing selective reporting and results-driven model changes; exploratory work remains allowed but must be labelled exploratory rather than confirmatory. [1][2]

## Intuition

Whether a study deserves trust depends not only on significant results but on whether others can reproduce them. Pre-registering hypotheses and analysis steps stops researchers from changing specifications after seeing data; a complete replication package lets an independent team rerun the work on another machine. Software-version drift and unrecorded random seeds can make results fail to reproduce.

## Formal expression

Writing the relation as a conditional function gives Independent rerun = F(Research hypotheses, Pre-registration, Reproducibility package; other conditions). Comparative statics depend on the marginal response at each link; the teaching scenarios in the worked example (No pre-registration/Baseline/Complete package/Environment drift: 60/76/96/54 reproducibility index points) only illustrate this relation and are not measured data.

## Conditions

Commercial and privacy-protected data cannot be fully public, so reproducibility relies on restricted access and audit logs; code versions and environment changes can still break reruns over time.

A replication package includes raw or legally shareable data, cleaning scripts, analysis code, a variable dictionary, environment and random seeds; without inputs or versions, others may hold code but still fail to recreate tables and figures. [2][3]

## Worked example

Split reproducibility into pre-specified hypotheses, complete data and cleaning scripts, a locked computing environment and independent reruns. Sharing only result tables without pre-registration or code scores 60; the baseline 76; archived primary outcomes, exclusion rules, code and containerised environments reproduced externally reach 96; package drift or missing random seeds cut it to 54. Replicability extends a result to new data, while reproducibility lets another analyst obtain the same result.

| Scenario | Value (reproducibility index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| No pre-registration | 60 | -16 | -21.1% |
| Baseline | 76 | 0 | 0.0% |
| Complete package | 96 | +20 | 26.3% |
| Environment drift | 54 | -22 | -28.9% |

Taking Baseline (76 reproducibility index points) as the baseline, Complete package is 96: the difference is 96 − 76 = +20 (reproducibility index points), or (+20 ÷ 76) × 100% = 26.3%; Environment drift is 54, a difference of 54 − 76 = -22 (reproducibility index points), or (-22 ÷ 76) × 100% = -28.9%. Pre-registration should separate confirmatory hypotheses from exploratory analysis; a reproduction package needs a data dictionary, exclusion rules, code, environment and seeds so independent researchers can rerun it rather than just read the results.

The table for "Pre-Registration, Replication Packages and Reproducibility Checks" recomputes teaching assumptions in reproducibility index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common misreadings

Equating uploading code with a replication package, or treating identical results on the same data as external replication.

Independent reruns regenerate all results from raw data in an isolated environment and check numbers, sample sizes and figures; where privacy blocks sharing, provide synthetic samples, restricted-access protocols and detailed processing logs. [4][5]

## Related

- Prerequisite: RES-001 (Data Units and Statistical Definitions); related reading: RES-008 (A Reproducible Research Workflow); RES-029 (Data Versioning, Pipelines and Reproducible Experiments).

## Figures

The three figures show the mechanism chain, scenario comparison and numeric review for "Pre-Registration, Replication Packages and Reproducibility Checks"; figures 2 and 3 use one set of teaching assumptions in reproducibility index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="res-081-en-1-title res-081-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-081-en-1-title">Pre-Registration, Replication Packages and Reproducibility Checks Figure 1</title>
    <desc id="res-081-en-1-desc">Figure 1 shows the mechanism chain in &quot;Pre-Registration, Replication Packages and Reproducibility Checks&quot;: Research hypotheses, Pre-registration, Reproducibility package, Independent rerun; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Research</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">hypotheses</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Pre-registrat</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">ion</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Reproducibility</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">package</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Independent</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">rerun</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Research → Pre-registrat → Reproducibility → Independent</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Research hypotheses&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-081-en-2-title res-081-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-081-en-2-title">Pre-Registration, Replication Packages and Reproducibility Checks Figure 2</title>
    <desc id="res-081-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Pre-Registration, Replication Packages and Reproducibility Checks&quot;: No pre-registration 60, Baseline 76, Complete package 96, Environment drift 54, in reproducibility index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">No pre-registration</text>
    <rect x="180" y="68" width="106" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="292" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">60</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Baseline</text>
    <rect x="180" y="112" width="135" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="321" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">76</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Complete package</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">96</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Environment drift</text>
    <rect x="180" y="200" width="96" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="282" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">54</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (60 / 76 / 96 / 54). Unit: reproducibility index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-081-en-3-title res-081-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-081-en-3-title">Pre-Registration, Replication Packages and Reproducibility Checks Figure 3</title>
    <desc id="res-081-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Pre-Registration, Replication Packages and Reproducibility Checks&quot;: No pre-registration 60, Baseline 76, Complete package 96, Environment drift 54, baseline 76, in reproducibility index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="163" width="56" height="57" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="156" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">60</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">No</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">pre-registration</text>
    <rect x="145" y="117" width="56" height="103" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="110" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">76</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">96</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Complete</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">package</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">54</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Environment</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">drift</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 76; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 76). Unit: reproducibility index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Research hypotheses" to "Independent rerun" as a conditional chain. If someone sees improvement in "Research hypotheses" and concludes that "Independent rerun" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "No pre-registration" with "Complete package": how do Pre-registration and Reproducibility package change, and how do those changes push Independent rerun to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Complete package).** The worked example gives No pre-registration 60, Baseline 76, Complete package 96 and Environment drift 54 (unit: reproducibility index points). Compute the gap and percentage change of Complete package versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Environment drift).** Compute the gap and ratio between Environment drift 54 and No pre-registration 60 (ratio to two decimals), then compute the percentage change of Environment drift versus baseline 76 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "Engineering Statistics Handbook" (NIST). What kind of claim about "Research hypotheses" or "Pre-registration" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 60, 76, 96 and 54 (No pre-registration, Baseline, Complete package, Environment drift; unit: reproducibility index points). What type of evidence are these numbers? If a report says the Environment drift scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Pre-registration should separate confirmatory hypotheses from exploratory analysis; a reproduction package needs a data dictionary, exclusion rules, code, environment and seeds so independent researchers can rerun it rather than just read the results." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes RES-008 ("A Reproducible Research Workflow"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Pre-registration → Reproducibility package" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Independent rerun" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Pre-registration should separate confirmatory hypotheses from exploratory analysis; a reproduction package needs a data dictionary, exclusion rules, code, environment and seeds so independent researchers can rerun it rather than just read the results." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Environment drift (54 reproducibility index points) is most likely to be mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Research hypotheses" → "Pre-registration" → "Reproducibility package" → "Independent rerun"; unless "Pre-registration" or "Reproducibility package" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "No pre-registration", the combination of Pre-registration and Reproducibility package leaves Independent rerun at 60 (reproducibility index points); under "Complete package" both improve and Independent rerun reaches 96. The chain breaks if Pre-registration is offset by an external institutional or price shock, or if Reproducibility package cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 96 − 76 = +20 (reproducibility index points); percentage change (+20 ÷ 76) × 100% = 26.3%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 54 − 60 = -6 (reproducibility index points); ratio 54 ÷ 60 ≈ 0.90; versus baseline (54 − 76) ÷ 76 × 100% = -28.9%. Environment drift (54) is above the lowest No pre-registration (60); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Research hypotheses" and "Pre-registration". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Reproducibility package" to "Independent rerun", and the teaching value 76 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 76. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in reproducibility index points with Environment drift set to 54, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Independent rerun; (ii) the unit (reproducibility index points) and baseline scenario (Baseline, baseline value 76); (iii) the four scenario labels and values (No pre-registration, Baseline, Complete package, Environment drift); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Research hypotheses" that moves both "Pre-registration" and "Independent rerun", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Reproducibility package". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Independent rerun should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Pre-registration" and "Reproducibility package" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the reproducibility index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Pre-registration" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Reproducibility package" are comparable; and (iii) whether the measurement convention and baseline (76) for reproducibility index points are consistent. Conditional hypothesis: if these three conditions hold, then "Pre-registration should separate confirmatory hypotheses from exploratory analysis; a reproduction package needs a data dictionary, exclusion rules, code, environment and seeds so independent researchers can rerun it rather than just read the results."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (reproducibility index points), baseline (Baseline, baseline value 76) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 96 − 76 = +20, 26.3%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] Engineering Statistics Handbook (NIST) | checks definitions, conventions or institutional background for "Research hypotheses" and "Pre-registration"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] Benchmarking and related techniques (Statistics Canada Quality Guidelines, Catalogue 12-539-X) (Statistics Canada) | checks institutional facts and measurement conventions behind "Pre-registration" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] The Office for National Statistics' Revisions Policy and Correction of Errors Policy (Office for National Statistics (UK)) | checks evidence or measurement conventions linking "Reproducibility package" to "Independent rerun"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] Dissemination Standards Bulletin Board: Special Data Dissemination Standard, introduction (International Monetary Fund) | offers alternative explanations, cross-case context or background for "Independent rerun"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] OECD data (OECD) | adds research background and further-reading leads on "Research hypotheses"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Pre-Registration, Replication Packages and Reproducibility Checks", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

The documentary photograph below supplements the objects, institutions or historical background discussed here; all photographs come from open licences that allow commercial reuse and adaptation, and they support explanation without replacing the text or data figures. data engineering and reproducibility infrastructure. Documentary photograph (source date: 2018-08-12); see the original source page for date and location.

<div data-photo="PH-RES-029-01"></div>

## Sources

1. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/> (accessed 2026-12-22)
2. Statistics Canada. *Benchmarking and related techniques (Statistics Canada Quality Guidelines, Catalogue 12-539-X)*. Statistics Canada. <https://www150.statcan.gc.ca/n1/pub/12-539-x/2009001/benchmarking-etalonnage-eng.htm> (accessed 2026-12-22)
3. Office for National Statistics. *The Office for National Statistics' Revisions Policy and Correction of Errors Policy*. Office for National Statistics (UK). <https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/revisions/guidetostatisticalrevisions> (accessed 2026-12-22)
4. International Monetary Fund. *Dissemination Standards Bulletin Board: Special Data Dissemination Standard, introduction*. International Monetary Fund. <https://dsbb.imf.org/sdds/introduction> (accessed 2026-12-22)
5. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-12-22)
