---
lang: en
title: "Research Reproducibility: Auditing Code, Data and Computational Environments"
slug: reproducibility-code-data-audit-2026
summary: "Build a reproducible audit chain from raw data and processing scripts to figures and conclusions, covering version pinning, random seeds, data lineage and failure logs."
---

## Definition

Reproducibility means another researcher using the same data, code and environment can rerun and obtain the same or numerically equivalent results; replicability additionally asks whether conclusions hold with new data or researchers. The former is a minimum bar and the latter a scientific test, yet many studies stop at describing methods without runnable materials [1][2].

A reproducible chain includes archived raw data with checksums, cleaning and transformation scripts, analysis code, pinned dependency versions and environment, random seeds, figure-generation scripts, and a map from outputs to numbers in the text. Data lineage records which file, retrieval and rule produced each variable; without release vintage or retrieval date, revisions cannot be assessed later [2][4]. [1][2]

## Intuition

Think of reproducibility as leaving a recipe: not “add some salt” but ingredient batch, grams, heat, time and pan; otherwise others get a different taste, and you cannot tell whether the difference came from ingredients or steps. [2][3]

## Formal expression

The audit chain is a mapping $Outputs = f(Data_{raw}, Code_{version}, Environment_{pinned}, Seed)$. If any input is unfixed, the output of $f$ is not unique. Compare raw-file SHA-256, script version, dependency lock file, random seed, run date, output tables and text numbers item by item; the teaching indices (base 100, low 92, high 106, stress 86) only illustrate recomputation of differences, not actual project outputs [1][3][5]. [3][4]

Mapped onto this article's chain, the relation runs "Research question → Pre-registration and analysis plan → Code and data package → Independent rerun and reproducibility". The teaching example takes "Replication-package baseline" as the reference point and lists four scenarios (No pre-registration, Replication-package baseline, Pinned environment and independent rerun, Environment drift and selective reporting: 62/100/114/48 reproducibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Research question → Pre-registration and analysis plan → Code and data package → Independent rerun and reproducibility". The teaching example takes "Replication-package baseline" as the reference point and lists four scenarios (No pre-registration, Replication-package baseline, Pinned environment and independent rerun, Environment drift and selective reporting: 62/100/114/48 reproducibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Research question → Pre-registration and analysis plan → Code and data package → Independent rerun and reproducibility". The teaching example takes "Replication-package baseline" as the reference point and lists four scenarios (No pre-registration, Replication-package baseline, Pinned environment and independent rerun, Environment drift and selective reporting: 62/100/114/48 reproducibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Research question → Pre-registration and analysis plan → Code and data package → Independent rerun and reproducibility". The teaching example takes "Replication-package baseline" as the reference point and lists four scenarios (No pre-registration, Replication-package baseline, Pinned environment and independent rerun, Environment drift and selective reporting: 62/100/114/48 reproducibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Research question → Pre-registration and analysis plan → Code and data package → Independent rerun and reproducibility". The teaching example takes "Replication-package baseline" as the reference point and lists four scenarios (No pre-registration, Replication-package baseline, Pinned environment and independent rerun, Environment drift and selective reporting: 62/100/114/48 reproducibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Research question → Pre-registration and analysis plan → Code and data package → Independent rerun and reproducibility". The teaching example takes "Replication-package baseline" as the reference point and lists four scenarios (No pre-registration, Replication-package baseline, Pinned environment and independent rerun, Environment drift and selective reporting: 62/100/114/48 reproducibility index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Research question → Pre-registration and analysis plan → Code and data package → Independent rerun and reproducibility". The teaching example takes "Replication-package baseline" as the reference point and lists four scenarios (No pre-registration, Replication-package baseline, Pinned environment and independent rerun, Environment drift and selective reporting: 62/100/114/48 reproducibility index points); the values only show how conditions pass through each link, not measured data.

## When it applies

Conditions include data licences permitting storage or redistribution, a rebuildable environment, adequately commented code and records of failed attempts. With commercial or restricted data, provide checksums, queries and derived files and state access limits; for heavy computation, save intermediate outputs and seeds so results do not run only on the author’s machine [2][4]. [4][5]

## Worked example

Suppose a paper reports significant results but omits code, supplies only summary tables and does not record software versions. When another team reruns it elsewhere, different random seeds or package versions change the results; reproducibility becomes verifiable only with pre-registration, a data dictionary, pinned environments and an independent rerun.

| Scenario | Value (reproducibility index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| No pre-registration | 62 | -38 | -38.0% |
| Replication-package baseline | 100 | 0 | 0.0% |
| Pinned environment and independent rerun | 114 | +14 | 14.0% |
| Environment drift and selective reporting | 48 | -52 | -52.0% |

Taking Replication-package baseline (100 reproducibility index points) as the baseline, Pinned environment and independent rerun is 114: the difference is 114 − 100 = +14 (reproducibility index points), or (+14 ÷ 100) × 100% = 14.0%; Environment drift and selective reporting is 48, a difference of 48 − 100 = -52 (reproducibility index points), or (-52 ÷ 100) × 100% = -52.0%. Reproducibility is part of research quality rather than an add-on; pre-registration, complete code and data, pinned environments and independent reruns limit selective reporting and post hoc specification changes.

The table for "Research Reproducibility: Auditing Code, Data and Computational Environments" recomputes teaching assumptions in reproducibility index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

Common mistakes are treating “code in cloud storage” as reproducible while ignoring dependencies and data versions, or saving only final scripts and deleting failed attempts, leaving model choices unexplained. Provide run instructions, directory structure, expected outputs, runtime and known differences, and link data, code, figures and claims item by item. [1][5]

The fix is not more assertions but separating layers of evidence: what the source directly states, what the formula assumes, what the teaching example shows, and what the author infers. For "Reproducibility", "Data Lineage" and "Environment Pinning", if these layers are mixed, separate them first; if sources cover definitions but not current data, add verifiable material instead of hiding the gap in complex wording.

## Related

- Prerequisite: RES-001 (Data Units and Statistical Definitions); related reading: RES-024 (Evidence Hierarchies and Research Reports); RES-034 (Research Reading and Writing: Question, Evidence and Reproduction).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "Research Reproducibility: Auditing Code, Data and Computational Environments"; figures 2 and 3 use one set of teaching assumptions in reproducibility index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="res-061-en-1-title res-061-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-061-en-1-title">Research Reproducibility: Auditing Code, Data and Computational Environments Figure 1</title>
    <desc id="res-061-en-1-desc">Figure 1 shows the mechanism chain in &quot;Research Reproducibility: Auditing Code, Data and Computational Environments&quot;: Research question, Pre-registration and analysis plan, Code and data package, Independent rerun and reproducibility; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Research</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">question</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Pre-registration</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">and analysis</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Code and data</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">package</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Independent</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">rerun and</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Research → Pre-registration → Code and data → Independent</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Research question&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-061-en-2-title res-061-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-061-en-2-title">Research Reproducibility: Auditing Code, Data and Computational Environments Figure 2</title>
    <desc id="res-061-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Research Reproducibility: Auditing Code, Data and Computational Environments&quot;: No pre-registration 62, Replication-package baseline 100, Pinned environment and independent rerun 114, Environment drift and selective reporting 48, in reproducibility index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">No pre-registration</text>
    <rect x="180" y="68" width="92" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="278" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">62</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Replication-package</text>
    <rect x="180" y="112" width="149" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="335" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Pinned environment</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">114</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Environment drift</text>
    <rect x="180" y="200" width="72" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="258" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">48</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (62 / 100 / 114 / 48). Unit: reproducibility index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-061-en-3-title res-061-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-061-en-3-title">Research Reproducibility: Auditing Code, Data and Computational Environments Figure 3</title>
    <desc id="res-061-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Research Reproducibility: Auditing Code, Data and Computational Environments&quot;: No pre-registration 62, Replication-package baseline 100, Pinned environment and independent rerun 114, Environment drift and selective reporting 48, baseline 100, in reproducibility index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="155" width="56" height="65" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="148" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">62</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">No</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">pre-registration</text>
    <rect x="145" y="85" width="56" height="135" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="78" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Replication-package</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">baseline</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">114</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Pinned</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">environment</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">48</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Environment</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">drift and</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: reproducibility index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-061-en-4-title res-061-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-061-en-4-title">Research Reproducibility: Auditing Code, Data and Computational Environments Figure 4</title>
    <desc id="res-061-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;Research Reproducibility: Auditing Code, Data and Computational Environments&quot; in two columns: the left covers &quot;Research question&quot;, &quot;Pre-registration and analysis plan&quot;, &quot;Code and data package&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Research question&quot; is</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">observable and consistently</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">&quot;Pre-registration and analysis</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. Reproducibility is part of</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">research quality rather than</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Independent rerun and</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Pre-registration and analysis</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Research question&quot; → &quot;Independent rerun and reproducibility&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Research question" to "Independent rerun and reproducibility" as a conditional chain. If someone sees improvement in "Research question" and concludes that "Independent rerun and reproducibility" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "No pre-registration" with "Pinned environment and independent rerun": how do Pre-registration and analysis plan and Code and data package change, and how do those changes push Independent rerun and reproducibility to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Pinned environment and independent rerun).** The worked example gives No pre-registration 62, Replication-package baseline 100, Pinned environment and independent rerun 114 and Environment drift and selective reporting 48 (unit: reproducibility index points). Compute the gap and percentage change of Pinned environment and independent rerun versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Environment drift and selective reporting).** Compute the gap and ratio between Environment drift and selective reporting 48 and No pre-registration 62 (ratio to two decimals), then compute the percentage change of Environment drift and selective reporting versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "Introductory Statistics 2e" (OpenStax, Rice University). What kind of claim about "Research question" or "Pre-registration and analysis plan" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 62, 100, 114 and 48 (No pre-registration, Replication-package baseline, Pinned environment and independent rerun, Environment drift and selective reporting; unit: reproducibility index points). What type of evidence are these numbers? If a report says the Environment drift and selective reporting scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Reproducibility is part of research quality rather than an add-on; pre-registration, complete code and data, pinned environments and independent reruns limit selective reporting and post hoc specification changes." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes RES-024 ("Evidence Hierarchies and Research Reports"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Pre-registration and analysis plan → Code and data package" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Independent rerun and reproducibility" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Reproducibility is part of research quality rather than an add-on; pre-registration, complete code and data, pinned environments and independent reruns limit selective reporting and post hoc specification changes." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Environment drift and selective reporting (48 reproducibility index points) is most likely to be mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Research question" → "Pre-registration and analysis plan" → "Code and data package" → "Independent rerun and reproducibility"; unless "Pre-registration and analysis plan" or "Code and data package" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "No pre-registration", the combination of Pre-registration and analysis plan and Code and data package leaves Independent rerun and reproducibility at 62 (reproducibility index points); under "Pinned environment and independent rerun" both improve and Independent rerun and reproducibility reaches 114. The chain breaks if Pre-registration and analysis plan is offset by an external institutional or price shock, or if Code and data package cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 114 − 100 = +14 (reproducibility index points); percentage change (+14 ÷ 100) × 100% = 14.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 48 − 62 = -14 (reproducibility index points); ratio 48 ÷ 62 ≈ 0.77; versus baseline (48 − 100) ÷ 100 × 100% = -52.0%. Environment drift and selective reporting (48) is above the lowest No pre-registration (62); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Research question" and "Pre-registration and analysis plan". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Code and data package" to "Independent rerun and reproducibility", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in reproducibility index points with Environment drift and selective reporting set to 48, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Independent rerun and reproducibility; (ii) the unit (reproducibility index points) and baseline scenario (Replication-package baseline, baseline value 100); (iii) the four scenario labels and values (No pre-registration, Replication-package baseline, Pinned environment and independent rerun, Environment drift and selective reporting); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Research question" that moves both "Pre-registration and analysis plan" and "Independent rerun and reproducibility", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Code and data package". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Independent rerun and reproducibility should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Pre-registration and analysis plan" and "Code and data package" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the reproducibility index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Pre-registration and analysis plan" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Code and data package" are comparable; and (iii) whether the measurement convention and baseline (100) for reproducibility index points are consistent. Conditional hypothesis: if these three conditions hold, then "Reproducibility is part of research quality rather than an add-on; pre-registration, complete code and data, pinned environments and independent reruns limit selective reporting and post hoc specification changes."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (reproducibility index points), baseline (Replication-package baseline, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 114 − 100 = +14, 14.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] Introductory Statistics 2e (OpenStax, Rice University) | checks definitions, conventions or institutional background for "Research question" and "Pre-registration and analysis plan"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] NBER Working Papers and History (NBER) | checks institutional facts and measurement conventions behind "Pre-registration and analysis plan" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] Gross Domestic Product (GDP) (FRED) | checks evidence or measurement conventions linking "Code and data package" to "Independent rerun and reproducibility"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] BIS statistics (BIS) | offers alternative explanations, cross-case context or background for "Independent rerun and reproducibility"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] World Bank Open Data (World Bank) | adds research background and further-reading leads on "Research question"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Research Reproducibility: Auditing Code, Data and Computational Environments", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-073-02"></div>

## Sources

1. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e*. OpenStax, Rice University. <https://openstax.org/books/introductory-statistics-2e/pages/1-introduction> (accessed 2026-12-22)
2. National Bureau of Economic Research. *NBER Working Papers and History*. NBER. <https://www.nber.org/> (accessed 2026-12-22)
3. Federal Reserve Bank of St. Louis. *Gross Domestic Product (GDP)*. FRED. <https://fred.stlouisfed.org/series/GDP> (accessed 2026-12-22)
4. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/> (accessed 2026-12-22)
5. World Bank. *World Bank Open Data*. World Bank. <https://data.worldbank.org/> (accessed 2026-12-22)
