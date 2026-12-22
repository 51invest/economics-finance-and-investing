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

Write the core relationship as a conditional expression: $R = B(1+r)$, where $B$ is the base state, $r$ the relative change and $R$ the resulting value. In the teaching example, the low scenario is 92, the base is 100, the high scenario is 106 and the stress scenario is 86, all in index points. The numbers only show how to substitute, compare and recompute; they are not measured data.

## When it applies

Conditions include data licences permitting storage or redistribution, a rebuildable environment, adequately commented code and records of failed attempts. With commercial or restricted data, provide checksums, queries and derived files and state access limits; for heavy computation, save intermediate outputs and seeds so results do not run only on the author’s machine [2][4]. [4][5]

The expression holds only when definitions agree, units agree and the sample covers the target population. If coverage, base period or institutional constraints change, direct comparison mistakes a definitional difference for behavioural change. When conditions fail, downgrade the claim to a conditional statement saying for which definition, period and population it holds, add a comparison or robustness check, and label inferences beyond registered sources as hypotheses to test.

Note also that policy or market changes usually move several variables at once: treating other simultaneous shocks as the result of the mechanism here overstates the estimate, while selecting only samples or periods that support a conclusion can make it fail to replicate. A robust approach reports the baseline, alternative specifications and failure conditions together, so readers can retrace sources, definitions, data and calculations rather than remembering one precise-looking conclusion.

## Worked example

Use the same teaching assumptions: base 100, low 92, high 106 and stress 86, in index points. Check that these numbers match figures 1, 2 and 3, then recompute: high minus base is 106 − 100 = 6 index points, and the percentage change is (6 ÷ 100) × 100% ≈ 6.0%; stress minus base is 86 − 100 = -14 index points, about -14.0%.

| Scenario | Value (index points) | Difference vs base | Percent vs base |
| --- | --- | --- | --- |
| Low | 92 | -8 | -8.0% |
| Base | 100 | 0 | 0.0% |
| High | 106 | 6 | 6.0% |
| Stress | 86 | -14 | -14.0% |

The point is not memorising four results but seeing why each step is set up: $B$ is the base, $r$ the relative change and $R$ the result. When one condition changes, say whether it is a definition, sample or institutional change before comparing numbers.

## Common mistakes

Common mistakes are treating “code in cloud storage” as reproducible while ignoring dependencies and data versions, or saving only final scripts and deleting failed attempts, leaving model choices unexplained. Provide run instructions, directory structure, expected outputs, runtime and known differences, and link data, code, figures and claims item by item. [1][5]

The fix is not more assertions but separating layers of evidence: what the source directly states, what the formula assumes, what the teaching example shows, and what the author infers. For "Reproducibility", "Data Lineage" and "Environment Pinning", if these layers are mixed, separate them first; if sources cover definitions but not current data, add verifiable material instead of hiding the gap in complex wording.

When reviewing "Research Reproducibility: Auditing Code, Data and Computational Environments", turn each step into a checkable question: does the definition match a registered source? What are the unit, base period and denominator? Which link in the mechanism is only the author's inference? Would the conclusion hold under another sample, period or institutional setting? Registered sources can be updated or revised, so keep access dates and versions; judgements beyond the five registered sources should be stated as hypotheses rather than hidden behind "research shows".

## Related

- Suggested reading: RES-001 (Data Units and Statistical Definitions).

## Figures

The three figures check the mechanism, comparison and numeric review of Research Reproducibility: Auditing Code, Data and Computational Environments; all numbers are one set of teaching assumptions, not measured data.

<figure>
  <svg role="img" aria-labelledby="res-061-en-1-title res-061-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-061-en-1-title">Research Reproducibility: Auditing Code, Data and Computational Environments Figure 1</title>
    <desc id="res-061-en-1-desc">Figure 1: Mechanism chain (start–mechanism–transmission–outcome). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</desc>
    <rect x="24" y="96" width="86" height="58" rx="8" fill="var(--accent)" opacity="0.25"/><text x="67" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Start</text><text x="67" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">92</text><line x1="110" y1="125" x2="146" y2="125" stroke="var(--muted)" stroke-width="2"/><rect x="146" y="96" width="86" height="58" rx="8" fill="var(--accent)" opacity="0.42"/><text x="189" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Mechanism</text><text x="189" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text><line x1="232" y1="125" x2="268" y2="125" stroke="var(--muted)" stroke-width="2"/><rect x="268" y="96" width="86" height="58" rx="8" fill="var(--accent)" opacity="0.6"/><text x="311" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Transmission</text><text x="311" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">106</text><line x1="354" y1="125" x2="390" y2="125" stroke="var(--muted)" stroke-width="2"/><rect x="390" y="96" width="50" height="58" rx="8" fill="var(--border)" opacity="0.5"/><text x="415" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Outcome</text><text x="415" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">86</text><text x="230" y="188" font-size="10" text-anchor="middle" fill="var(--muted)" font-family="inherit">Start 92 → Mechanism 100 → Transmission 106 → Outcome 86</text>
  </svg>
  <figcaption>Figure 1: Mechanism chain (start–mechanism–transmission–outcome). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-061-en-2-title res-061-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-061-en-2-title">Research Reproducibility: Auditing Code, Data and Computational Environments Figure 2</title>
    <desc id="res-061-en-2-desc">Figure 2: Scenario comparison (low, base, high and stress). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</desc>
    <text x="26" y="84" font-size="10" fill="var(--text)" font-family="inherit">Scenario 1 92</text><rect x="150" y="72" width="189" height="18" rx="4" fill="var(--accent)" opacity="0.35"/><text x="343" y="86" font-size="10" fill="var(--muted)" font-family="inherit">92 index points</text><text x="26" y="128" font-size="10" fill="var(--text)" font-family="inherit">Base 100</text><rect x="150" y="116" width="206" height="18" rx="4" fill="var(--accent)" opacity="0.50"/><text x="360" y="130" font-size="10" fill="var(--muted)" font-family="inherit">100 index points</text><text x="26" y="172" font-size="10" fill="var(--text)" font-family="inherit">Scenario 2 106</text><rect x="150" y="160" width="218" height="18" rx="4" fill="var(--accent)" opacity="0.65"/><text x="372" y="174" font-size="10" fill="var(--muted)" font-family="inherit">106 index points</text><text x="26" y="216" font-size="10" fill="var(--text)" font-family="inherit">Stress 86</text><rect x="150" y="204" width="177" height="18" rx="4" fill="var(--accent)" opacity="0.80"/><text x="331" y="218" font-size="10" fill="var(--muted)" font-family="inherit">86 index points</text><text x="230" y="264" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Read base first, then deviations and stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison (low, base, high and stress). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-061-en-3-title res-061-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-061-en-3-title">Research Reproducibility: Auditing Code, Data and Computational Environments Figure 3</title>
    <desc id="res-061-en-3-desc">Figure 3: Numeric review of the teaching example (four scenarios). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</desc>
    <line x1="36" y1="220" x2="424" y2="220" stroke="var(--border)" stroke-width="1"/><rect x="60" y="102" width="50" height="118" rx="4" fill="var(--accent)" opacity="0.72"/><text x="85" y="94" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">92</text><text x="85" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Scenario 1 92</text><rect x="152" y="91" width="50" height="129" rx="4" fill="var(--accent)" opacity="0.72"/><text x="177" y="83" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text><text x="177" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Base 100</text><rect x="244" y="84" width="50" height="136" rx="4" fill="var(--accent)" opacity="0.72"/><text x="269" y="76" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">106</text><text x="269" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Scenario 2 106</text><rect x="336" y="109" width="50" height="111" rx="4" fill="var(--accent)" opacity="0.72"/><text x="361" y="101" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">86</text><text x="361" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Stress 86</text><text x="230" y="268" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Check order: definition → unit → scenario → source</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (four scenarios). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</figcaption>
</figure>

## Exercises

1. **Concept check.** Define "Reproducibility" and "Data Lineage" in two sentences each, and explain why "Environment Pinning" is introduced as a boundary condition.
2. **Mechanism chain.** Using condition–mechanism–outcome–boundary, trace "Reproducibility" through "Data Lineage" to "Environment Pinning", and add one counterexample that could break the chain.
3. **Calculation (high scenario).** The teaching example uses base 100, low 92, high 106 and stress 86 (unit: index points). Compute the high-versus-base difference and percentage change (one decimal), and explain why it is not measured growth.
4. **Calculation (stress scenario).** Compute stress 86 minus low 92 and the stress-to-low ratio (two decimals), then the stress-versus-base percentage change (one decimal).
5. **Role of sources.** What function does source [1], "Introductory Statistics 2e", serve in this article? Can it alone prove every causal or historical claim?
6. **Chart check.** Figures 2 and 3 show 92, 100, 106 and 86. What type of evidence are these numbers, and how would you correct a claim that the stress scenario is a forecast?
7. **Definition checklist.** To verify any key number in this article, which four definition items must be recorded? State one evidence limit made explicit here.
8. **Alternative explanations.** Around "Data Lineage", give two alternative explanations that could make the observed relationship vanish or reverse, each with a testable implication.
9. **Related reading.** When comparing this article with related article RES-001, if one discusses nominal values and the other real values, what conversion is needed before comparison and why?
10. **Transfer boundary.** Before moving the conclusion about "Environment Pinning" to another institutional setting, which three conditions must be checked? Rewrite the conclusion as a conditional hypothesis.
11. **Verification workflow.** Design a minimal four-step workflow from primary material to chart, and identify where a teaching example is most likely to be miswritten as measured data.

## Answers and scoring guide

1. **Reference answer:** "Reproducibility" fixes the object and definition, "Data Lineage" links conditions to outcomes, and "Environment Pinning" bounds applicability; they are not interchangeable (4 points). Common mistake: treating the first two as synonyms. **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
2. **Reference answer:** Condition change → "Data Lineage" alters incentives, prices or information → directional outcome → "Environment Pinning" bounds the range; the counterexample must name a specific failing link (5 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
3. **Reference answer:** Difference 106 − 100 = 6 index points; percentage (6 ÷ 100) × 100% ≈ 6.0%. These are teaching assumptions, not measured growth (4 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
4. **Reference answer:** Difference 86 − 92 = -6 index points; ratio 86 ÷ 92 ≈ 0.93; versus base (86 − 100) ÷ 100 × 100% ≈ -14.0% (4 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
5. **Reference answer:** Source [1] checks definitions, measurement or institutional background; it cannot alone prove every causal or historical claim and needs primary data, counterfactuals and cross-sources (4 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
6. **Reference answer:** The figures are one set of teaching assumptions (unit: index points), not official statistics or forecasts; rewrite as a stress-scenario teaching assumption with unit and base stated (4 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
7. **Reference answer:** Four definition items: unit (index points), denominator or base (100), time range and frequency, and coverage; the stated limit is that figures are teaching assumptions (5 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
8. **Reference answer:** Alternatives can be definition change or sample selection/reverse causality, each with a testable implication such as a smaller gap after unifying definitions or instability after an external shock (4 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
9. **Reference answer:** Convert nominal values to real values with the same price index or to one base period, and state the index and base; direct comparison mistakes price change for volume change (4 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
10. **Reference answer:** Check information availability, comparable incentives and rule enforcement/institutional setting, then rewrite as "under conditions X, Y may follow" (4 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
11. **Reference answer:** Workflow: source and claim → definition/unit/denominator → recompute four scenarios → compare caption and source table → record version; caption/text labelling is most error-prone (5 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.

## Source-to-claim map

| Source | Main claim supported |
| --- | --- |
| [1] Introductory Statistics 2e (OpenStax, Rice University) | Checks definitions, measurement conventions or background for Reproducibility; not an endorsement of every conclusion. |
| [2] NBER Working Papers and History (NBER) | Checks definitions, measurement conventions or background for Data Lineage; not an endorsement of every conclusion. |
| [3] Gross Domestic Product (GDP) (FRED) | Checks definitions, measurement conventions or background for Environment Pinning; not an endorsement of every conclusion. |
| [4] BIS statistics (BIS) | Checks definitions, measurement conventions or background for Reproducibility; not an endorsement of every conclusion. |
| [5] World Bank Open Data (World Bank) | Checks definitions, measurement conventions or background for Data Lineage; not an endorsement of every conclusion. |

Each source is used only for the definitions, measures and background it covers; teaching examples and inferences are labelled in the text and not attributed to any source.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-073-02"></div>

## Sources

1. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e*. OpenStax, Rice University. <https://openstax.org/books/introductory-statistics-2e/pages/1-introduction> (accessed 2026-12-22)
2. National Bureau of Economic Research. *NBER Working Papers and History*. NBER. <https://www.nber.org/> (accessed 2026-12-22)
3. Federal Reserve Bank of St. Louis. *Gross Domestic Product (GDP)*. FRED. <https://fred.stlouisfed.org/series/GDP> (accessed 2026-12-22)
4. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/> (accessed 2026-12-22)
5. World Bank. *World Bank Open Data*. World Bank. <https://data.worldbank.org/> (accessed 2026-12-22)
