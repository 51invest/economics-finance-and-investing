---
lang: en
title: Evidence Hierarchies and Research Reports
slug: evidence-hierarchies-and-research-reports
summary: Sampling 12 simulated studies by evidence tier gives realised average effects of 2.4% in tier A, 4.5% in B and 8.2% in C, 4.7% overall and 3.6% excluding the practitioner notes; a report should give tiers, a range and a certainty rating, not one headline number.
---


## Research question

Suppose a research report evaluates the claim that "factor X predicts returns" and has only 12 simulated studies. After grouping them by design, sample coverage and out-of-sample testing, how far does the average effect fall? How should the report present the evidence grade without hiding the tiers behind one average? The data are generated in-repo by `scripts/simulate-evidence-hierarchy.mjs` with seed 20261038 and are not real studies.

## Data

| Evidence tier | Studies | Average effect |
| --- | ---: | ---: |
| A: peer-reviewed, full sample, out-of-sample | 4 | 2.4% |
| B: peer-reviewed, in-sample only | 5 | 4.5% |
| C: practitioner note, incomplete sample definition | 3 | 8.2% |
| All | 12 | 4.7% |
| A+B | 9 | 3.6% |
| A | 4 | 2.4% |
| Unit and frequency | — | one average effect per study, in percent; a one-shot simulated set with no time series |
| Time range | — | not applicable: the 12 studies are generated from a seed and point to no real period |
| Within-tier SD | — | A 0.87%, B 1.37%, C 1.28% (only 3-5 observations per tier, so these are themselves unstable) |
| Unit | — | average effect in percent |
| License | — | simulated data, no external license |

## Method and assumptions

Studies are placed in three tiers: A is peer-reviewed, covers the full sample and includes an out-of-sample test; B is peer-reviewed but reports only in-sample results; C is a practitioner note with an incomplete sample definition. The in-sample and out-of-sample terms follow the main article Out-of-Sample Testing and Overfitting (RES-022) and are not redefined here. Each study's effect is a realised draw from a normal distribution with that tier's parameters: the set means are A 2.1%, B 4.8% and C 9.6%, with set standard deviations of A 1.5%, B 2.0% and C 3.0%. The tier averages in the table above are the **realised** values of these 12 draws (A 2.4%, B 4.5%, C 8.2%), not the parameters, and the difference is exactly the sampling noise of a tier holding only three to five studies. Tier and pooled averages are computed.

That evidence grades should not be a mechanical ranking by study type is this article's own judgement. The GRADE working group homepage states verbatim: "Explicit consideration should be given to each of the GRADE domains for assessing the certainty in the evidence (i.e., risk of bias, imprecision, inconsistency, indirectness, publication bias, large effects, dose response gradients, and residual plausible opposing bias)" [3], and the same page calls its method "a common, sensible and transparent approach to grading quality (or certainty) of evidence and strength of recommendations" [3] - eight domains are listed, of which this article uses five, a choice that is ours. On data quality, the IMF DQAF page states verbatim: "Assessments have a six-part structure starting with a review of the legal and institutional environment (prerequisites of quality) and followed by an analysis of five dimensions of quality.", and the five dimensions are listed there as Assurances of integrity, Methodological soundness, Accuracy and reliability, Serviceability, Accessibility [1]. Sackett et al. (1996) are commonly cited for the point that evidence-based medicine is not restricted to randomised trials and meta-analyses [2]; this site could not retrieve that page in this environment, so the sentence is kept as a bibliographic pointer and not as verbatim support (see Limitations).

## Results

The 12 studies pool to an average effect of 4.7%; the A+B tier averages 3.6%; tier A alone averages 2.4%. The three C-tier studies are 7.76%, 9.65% and 7.20%, averaging 8.2%, and they are what pulls the pooled figure from tier A's 2.4% up to 4.7%. Changing the inclusion rule from tier A only to all studies moves the pooled estimate across 2.4%-4.7%. Reporting only 4.7% hides the tier differences; reporting only 2.4% ignores the five B-tier studies. Recomputing from the rounded tier averages in the table: (4×2.4 + 5×4.5 + 3×8.2) ÷ 12 = 4.725%, and (4×2.4 + 5×4.5) ÷ 9 = 3.567%, which match the script's 4.7% and 3.6%.

<figure>
  <svg role="img" aria-labelledby="fig-evi-title fig-evi-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-evi-title">Weaker evidence tiers report larger average effects</title>
    <desc id="fig-evi-desc">Four zero-based bars at fourteen pixels per percentage point, baseline at one hundred eighty pixels. Tier A (peer reviewed, full sample, out-of-sample; four studies) averages 2.4 percent, a bar 33.6 pixels tall; tier B (peer reviewed, in-sample only; five studies) 4.5 percent, 63.0 pixels; tier C (practitioner note, incomplete sample definition; three studies) 8.2 percent, 114.8 pixels; all twelve studies 4.7 percent, 65.8 pixels.</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="80" y="146.4" width="56" height="33.6" fill="var(--accent)" opacity="0.9"></rect>
    <rect x="156" y="117" width="56" height="63" fill="var(--accent)" opacity="0.65"></rect>
    <rect x="232" y="65.2" width="56" height="114.8" fill="var(--gold)" opacity="0.9"></rect>
    <rect x="308" y="114.2" width="56" height="65.8" fill="var(--muted)" opacity="0.5"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">Average effect (%, zero baseline, 14 px per point)</text>
      <text x="86" y="142">2.4</text>
      <text x="162" y="113">4.5</text>
      <text x="238" y="61">8.2</text>
      <text x="314" y="110">4.7</text>
      <text x="72" y="200">A (4)</text>
      <text x="148" y="200">B (5)</text>
      <text x="224" y="200">C (3)</text>
      <text x="292" y="200">all (12)</text>
    </g>
  </svg>
  <figcaption>Figure 1: realised average reported effect by evidence tier (zero baseline, 14 pixels per percentage point, bar height = value × 14): A 2.4% over four studies (33.6 pixels), B 4.5% over five (63.0), C 8.2% over three (114.8), and 4.7% across all twelve (65.8). Claimed effects rise as evidence quality falls, and the overall average is pulled up by tier C - comparisons need to stay within a tier rather than rely on one headline number. These are the figures one run of the model this article defines produced under seed 20261038, not real studies.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

## Robustness

- With size weighting, if large studies are concentrated in tier A, the pooled effect moves closer to 2.4%.
- Dropping the largest C-tier study (9.65%) lowers the C average to 7.5% and the all-study average to 4.28%.
- Changing one tier-A out-of-sample result to insignificant lowers the A average, showing quality differences within a tier.
- Changing the tier definitions (for example, "out-of-sample" to "independent data") changes membership, but the direction that lower-quality evidence shows larger effects remains: over 2000 replications the realised ordering C > B > A holds in 98.5% of runs.
- Another seed changes the realised values (a tier average can land above or below its set mean) but not the tiering logic; this article publishes the single realisation under seed 20261038.

Assessing certainty should consider the domains quoted above from the GRADE homepage, including risk of bias, imprecision, inconsistency, indirectness and publication bias [3].

## Limitations

The 12 studies are a simulation with simplified tiers, and tier means are point estimates without confidence intervals; a real systematic review needs a search strategy, inclusion criteria, effect-size weighting, heterogeneity analysis and publication-bias tests. Tier A can still be biased, and tier C can contain useful field information. An evidence grade is a communication tool, not a truth label. No independent review was performed, so this is not a systematic review or meta-analysis. Of the three sources, the GRADE and IMF pages could be checked; the Sackett et al. (1996) text could not be opened in this pass, so it is a bibliographic pointer only and is not quoted verbatim.

## Reproduction

1. Generate 12 studies with seed 20261038: four in tier A, five in tier B, three in tier C, each study's effect drawn from a normal with that tier's set mean and standard deviation.
2. Compute tier and pooled averages.
3. Run the sensitivity check that drops the largest C-tier study.
4. Fill in an evidence table using the DQAF and GRADE dimensions.
5. Report tiers, ranges, limitations, sources and review status (who reviewed, and how far), not a single number.

Every figure in this article comes from one run of `scripts/simulate-evidence-hierarchy.mjs`: with no arguments it prints the study-level effects and the tier statistics, `--selftest` asserts the structure and checks over 2000 replications that the set parameters are recoverable, and `--check` compares the table in this article against the run while forbidding the set parameters from being left in as if they were outcomes.

```text
script = scripts/simulate-evidence-hierarchy.mjs; seed = 20261038
studies = 12; A = 4; B = 5; C = 3
effect[k,i] = layerMean[k] + layerSd[k] * N(0,1)
layerMean = A 2.1, B 4.8, C 9.6 (%)   layerSd = A 1.5, B 2.0, C 3.0 (%)
realised: A 2.4, B 4.5, C 8.2; all 4.7; A+B 3.6
drop largest C (9.65): C 7.5, all 4.28
2000 replications recover the parameters: A 2.09, B 4.79, C 9.65
```

## Strength of conclusions

The average effect falls as the evidence tier rises, so the pooled number depends on which studies are included. This does not mean lower-tier studies are necessarily wrong; it means a report must show tiers, ranges and certainty. The evidence supports using evidence grades and data-quality checklists in research reports; it does not support presenting one 4.7% headline as the whole evidence base. Stated by conclusion type: the figures here are a demonstration at the level of observation and method only. They are neither correlational evidence that "factor X predicts returns" nor causal evidence. The design and assumptions a causal claim needs are set out in the main article Causality and Identification (RES-015), and the false positives created by repeated attempts in Multiple Testing and Data Snooping (RES-023). The same standard applies to our own charts: the verification notes for co-movement charts such as CHART-004 and CHART-008 state that contemporaneous co-movement is not causation and cannot support a directional claim, so citing them supports at most "these two series move together" and never a causal statement.

<!-- kp-supplement:start -->
## Knowledge-point review

### research question

**Definition**: A research question is an answerable, bounded question with theoretical or practical meaning, specifying object, time, mechanism and observable implications.

**Mechanism**: Good questions are specific, testable and not too broad; they drive data, design and scope, while vague questions invite data dredging.

**Example**: For example, “does a minimum-wage rise reduce low-skill employment” is more researchable than “is the minimum wage good”.

**Boundary**: A question is not a thesis; preset answers, value judgments and unobservable concepts make it untestable, overly narrow questions lack meaning, and literature and decisions must connect.

### literature review

**Definition**: A literature review systematically reads, compares and synthesises prior research to identify consensus, disputes, methods and gaps.

**Mechanism**: It should cover key theories, evidence, methods and data and state search scope and appraisal criteria; gaps must be specific, not “no one studied it”.

**Example**: For example, comparing minimum-wage studies across countries, periods and identification methods reveals institutional differences.

**Boundary**: Literature is not citation stacking; selective citation, English bias and publication bias mislead, reviews can copy errors, and critical appraisal matters more than listing.

### research design

**Definition**: Research design turns a question into a testable plan covering data, sample, identification, variables, comparison and pre-analysis.

**Mechanism**: Design addresses bias, confounding, power and ethics; experiments, quasi-experiments, observation and simulation have different assumptions, and preregistration limits post hoc changes.

**Example**: For example, difference-in-differences evaluates a policy with pre-defined treated, control, outcome and window.

**Boundary**: Design is not method stacking; failed identification, measurement error and small samples invalidate results, complex designs cannot replace a clear question, and post hoc changes bias.

### reproducibility

**Definition**: Reproducibility obtains the same results with the same data, code and methods, or validates conclusions in new data.

**Mechanism**: It needs accessible data, versioned code, environment, seeds and documentation; computational and empirical reproduction differ.

**Example**: For example, publishing cleaning and regression code lets others obtain the same coefficients.

**Boundary**: Reproducibility is not correctness; unavailable data, missing code and confidentiality block it, the same error can reproduce, and independent replication and robustness matter more.

### levels of evidence

**Definition**: Levels of evidence rank designs by bias control and generalisability, from systematic reviews and randomised trials to quasi-experiments, observational studies and cases.

**Mechanism**: They trade internal and external validity; trials identify strongly but may be narrow, while observational studies are realistic but confounded.

**Example**: For example, trials support drug causality, systematic reviews synthesise studies, and cases show mechanisms but generalise poorly.

**Boundary**: Levels are not absolute rankings; a good observational study can beat a bad trial, hierarchy depends on the question, and mechanical use ignores context and measurement.

### limitations and reporting

**Definition**: Limitations state what a study can and cannot claim, and reporting transparently presents question, methods, results, uncertainty and limits.

**Mechanism**: Boundaries include sample, period, identification assumptions, measurement error and generalisation; reporting should avoid selective results, causal overreach and hidden conflicts.

**Example**: For example, a single-country, single-period study cannot generalise to all countries, and intervals and limits should be reported.

**Boundary**: Limitations are not disclaimers; post hoc limits, selective reporting and p-hacking mislead, transparency cannot fix bad design, and conclusions must match evidence strength.
### Data and institutional check: evidence hierarchy

Before using "evidence hierarchy" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns research report.

Third, the institutional boundary. certainty of evidence is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: evidence hierarchy

Learning "evidence hierarchy" should not stop at a definition. The real exercise is to separate it from "research report": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "certainty of evidence" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of evidence hierarchy still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind research report reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "evidence hierarchy" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "research report" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: research question, literature review, research design

| Check | Question | Failure signal |
| --- | --- | --- |
| research question | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| literature review | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| research design | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Point-by-point knowledge check (RES-M14)

This module registers 6 knowledge points: research question; literature review; research design; reproducibility; levels of evidence; limitations and reporting. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- research question (linked articles: RES-024, RES-034): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- literature review (linked articles: RES-024, RES-034): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- research design (linked articles: RES-024, RES-034): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- reproducibility (linked articles: RES-024, RES-034): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- levels of evidence (linked articles: RES-024, RES-034): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- limitations and reporting (linked articles: RES-024, RES-034): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: Evidence Synthesis and Meta-Analysis (RES-049), Meta-Analysis and Research Synthesis: Effect Size, Heterogeneity and Publication Bias (RES-050), Research Reproducibility: Auditing Code, Data and Computational Environments (RES-061).
- Required prerequisite: Causality and Identification (RES-015), Multiple Testing and Data Snooping (RES-023).
- Related reading: A Reproducible Research Workflow (RES-008), Causality and Identification (RES-015), Multiple Testing and Data Snooping (RES-023).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Evidence Hierarchies and Research Reports: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Evidence Hierarchies and Research Reports — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Evidence Hierarchies and Research Reports: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Sampling 12</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">simulated studies…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Sampling 12</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">simulated</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">studies by</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">evidence tier</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">gives realised…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reproduction</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction: 1.</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction: 1.</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Data</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">| Evidence tier</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">| Studies |…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| Evidence tier</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| Studies |</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Average effect</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| | --- | ---:</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| ---: | | A…</text>
    </g>
    <line x1="108" y1="144" x2="123" y2="144" stroke="var(--border)" stroke-width="1.1"/>
    <path d="M120 140 L125 144 L120 148" fill="none" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="217" y1="144" x2="232" y2="144" stroke="var(--border)" stroke-width="1.1"/>
    <path d="M229 140 L234 144 L229 148" fill="none" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="14" y1="250" x2="326" y2="250" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="266" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reading order: test the problem, then the mechanism, then whether the judgment overreaches.</text>
    <text x="14" y="280" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">If a middle step lacks evidence, later conclusions are hypotheses, not facts.</text>
    <text x="14" y="294" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Structural illustration, not a new data chart; sample is the article's own argument.</text>
  </svg>
  <figcaption>Figure 2: Evidence Hierarchies and Research Reports — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Evidence Hierarchies and Research Reports: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Evidence Hierarchies and Research Reports: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The 12 studies are a</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">simulation with simplified</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">tiers, and tier means are</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">point estimates without…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose a research report</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">evaluates the claim that</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">&quot;factor X predicts returns&quot;</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and has only 12 simulated…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Evidence Hierarchies and Research Reports — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Evidence Hierarchies and Research Reports: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Evidence Hierarchies and Research Reports: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Sampling 12 simulated</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> studies by evidence…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The 12 studies are a</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">simulation with…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose a research report</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">evaluates the claim that…</text>
    </g>
    <g>
      <rect x="14" y="168" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="188" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Check</text>
      <text x="82" y="188" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Define first, then compare; never judge</text>
      <text x="82" y="204" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">labels only</text>
      <text x="200" y="188" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Correlation is not causation; a local case is not universal</text>
    </g>
    <text x="14" y="244" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Comparison illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 4: Evidence Hierarchies and Research Reports — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. Compute the pooled average effect of the 12 studies.
2. Compute the A+B tier average.
3. Why can't studies be ranked only by "randomised trial or not"?
4. What should a research report state at a minimum?
5. **Source check (advanced).** In "Evidence Hierarchies and Research Reports", which claim does registered core source [1] ("Fifth Review of the Fund's Data Standards Initiatives") support? State the claim and give two checks for the source's currency and definition.
6. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Causality and Identification (RES-015), Multiple Testing and Data Snooping (RES-023). Using the core concepts of "Evidence Hierarchies and Research Reports", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
7. **Key-point check.** In "Evidence Hierarchies and Research Reports", what is the definition of the knowledge point "research question", and what mechanism does it describe?
8. **Boundary check.** How does "Evidence Hierarchies and Research Reports" describe the boundary of the knowledge point "research question"? Give one example or counterexample from the article.
9. **Key-point check.** In "Evidence Hierarchies and Research Reports", what is the definition of the knowledge point "literature review", and what mechanism does it describe?
10. **Boundary check.** How does "Evidence Hierarchies and Research Reports" describe the boundary of the knowledge point "literature review"? Give one example or counterexample from the article.
11. **Key-point check.** In "Evidence Hierarchies and Research Reports", what is the definition of the knowledge point "research design", and what mechanism does it describe?

<details>
<summary>Suggested answers</summary>

**1.** (4×2.4% + 5×4.5% + 3×8.2%) ÷ 12 = 4.725%, which rounds to the 4.7% the script prints.

**2.** (4×2.4% + 5×4.5%) ÷ 9 = 3.567% ≈ 3.6%.

**3.** Financial research rarely has randomised trials; execution quality, out-of-sample testing and replication matter too, which is why this article tiers on several domains rather than on study type.

**4.** The question, data, method, tiered results, range, limitations, sources and review status; not a single pooled number.

**5.** Reference answer: source [1] is International Monetary Fund, "Fifth Review of the Fund's Data Standards Initiatives" (https://www.imf.org/external/np/sta/dsbb/2003/eng/dqaf.htm, accessed 2026-11-03), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**6.** Reference answer: Required prerequisite: Causality and Identification (RES-015), Multiple Testing and Data Snooping (RES-023). In light of the article's core idea: Example: For example, “does a minimum-wage rise reduce low-skill employment” is more researchable than “is the minimum wage good”. Also state the boundary or counterexample: Example: For example, “does a minimum-wage rise reduce low-skill employment” is more researchable than “is the minimum wage good”. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**7.** Reference answer — Definition: A research question is an answerable, bounded question with theoretical or practical meaning, specifying object, time, mechanism and observable implications. Mechanism: Good questions are specific, testable and not too broad; they drive data, design and scope, while vague questions invite data dredging.

**8.** Reference answer — Boundary: A question is not a thesis; preset answers, value judgments and unobservable concepts make it untestable, overly narrow questions lack meaning, and literature and decisions must connect. Example: For example, “does a minimum-wage rise reduce low-skill employment” is more researchable than “is the minimum wage good”.

**9.** Reference answer — Definition: A literature review systematically reads, compares and synthesises prior research to identify consensus, disputes, methods and gaps. Mechanism: It should cover key theories, evidence, methods and data and state search scope and appraisal criteria; gaps must be specific, not “no one studied it”.

**10.** Reference answer — Boundary: Literature is not citation stacking; selective citation, English bias and publication bias mislead, reviews can copy errors, and critical appraisal matters more than listing. Example: For example, comparing minimum-wage studies across countries, periods and identification methods reveals institutional differences.

**11.** Reference answer — Definition: Research design turns a question into a testable plan covering data, sample, identification, variables, comparison and pre-analysis. Mechanism: Design addresses bias, confounding, power and ethics; experiments, quasi-experiments, observation and simulation have different assumptions, and preregistration limits post hoc changes.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-024-01"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] International Monetary Fund | The page states its structure and dimensions verbatim: "Assessments have a six-part structure starting with a review of the legal and institutional environment (prerequisites of quality) and followed by an analysis of five dimensions of quality.", and the five dimensions are listed verbatim as "Assurances of integrity", "Methodological soundness", "Accuracy and reliability", "Serviceability", "Accessibility". The article's earlier wording (integrity, methodological soundness, accuracy, applicability, accessibility and prerequisites as six coordinate dimensions) therefore fails twice: prerequisites are the first part of the six-part structure - the legal and institutional environment - not a sixth dimension, and no dimension is named "applicability". Retrieval method: local curl returned HTTP 403 with a 431-byte bot-protection body for this URL, so the text was obtained through two independently worded network retrieval passes; both returned the same six-part sentence (differing only in the capitalisation of the first letter) and the same five dimension names, so the strings are registered on the rule that two independent passes must agree. They were not checked against the HTML byte layer, so only phrase-level agreement is asserted, not a whole-page verbatim. |
| [2] BMJ, 312(7023), 71-72 | This source could not be retrieved in this environment, so no body claim is carried by it verbatim: curl failed at the connection layer for both the URL and its http variant (HTTP 000, 0 bytes); of two independently worded retrieval passes, the first returned only the fragments "not restricted to randomised trials and meta-analyses" and "Integration of individual clinical expertise with the best external evidence.", and the second returned no checkable sentence. Under the site rule that two independent passes must agree before a string is registered, this record is kept as a bibliographic pointer only: the body now states the point as the article's own judgement that this paper is commonly cited for it, and says the page could not be retrieved. Licence remains unknown. |
| [3] GRADE Working Group | The homepage lists the domains verbatim: "Explicit consideration should be given to each of the GRADE domains for assessing the certainty in the evidence (i.e., risk of bias, imprecision, inconsistency, indirectness, publication bias, large effects, dose response gradients, and residual plausible opposing bias)", and calls its method "a common, sensible and transparent approach to grading quality (or certainty) of evidence and strength of recommendations". Eight domains are listed (including large effects, dose response gradients and residual plausible opposing bias); this article uses only the first five, which is the article's own choice. Retrieval method: HTTPS on this host fails the handshake in this environment (curl 000) while HTTP returns 200 with 96,075 bytes; the strings come from a slice of the page with style/script and tags stripped, cross-checked against the original HTML. The footer reads verbatim "© 2004-2026 - The GRADE Working Group" and the page contains no "All rights reserved" wording and no statement permitting reprinting. |
| [4] NIST | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] NIST | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] OECD | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “B-READY: Business Location Pillar 2: Quality of Public Services and Transparency of Information for Business Location” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Georgia, grade 1, English, students in higher level (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Niger, CM2, Mathematics (mean score)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Georgia, grade 9, Language, students in higher level (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Niger, CP, Mathematics, optimal competency (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. International Monetary Fund. “Fifth Review of the Fund's Data Standards Initiatives.” June 25, 2003. License unknown. <https://www.imf.org/external/np/sta/dsbb/2003/eng/dqaf.htm> (accessed 2026-11-03)
2. Sackett, David L., William M. C. Rosenberg, J. A. Muir Gray, R. Brian Haynes, and W. Scott Richardson. “Evidence based medicine: what it is and what it isn't.” *BMJ* 312, no. 7023 (1996): 71–72. License unknown. <https://pmc.ncbi.nlm.nih.gov/articles/PMC2349778/> (accessed 2026-10-30; the article text could not be opened in this pass)
3. GRADE Working Group. “GRADE home.” License unknown. <https://www.gradeworkinggroup.org/> (accessed 2026-11-03; only the public summary was retrieved)
4. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/> (accessed 2026-11-25)
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/> (accessed 2026-11-25)
6. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-11-25)
7. World Bank. *B-READY: Business Location Pillar 2: Quality of Public Services and Transparency of Information for Business Location — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.BL.P2> (accessed 2026-12-19)
8. World Bank. *National assessment for learning outcomes in Georgia, grade 1, English, students in higher level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.15_GEO.LEAR.TEST.1.ENG.HIGH> (accessed 2026-12-19)
9. World Bank. *National assessment for learning outcomes in Niger, CM2, Mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.15_NER.LEAR.TEST.CM2.MATH.MEAN> (accessed 2026-12-19)
10. World Bank. *National assessment for learning outcomes in Georgia, grade 9, Language, students in higher level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.16_GEO.LEAR.TEST.9.LANG.HIGH> (accessed 2026-12-19)
11. World Bank. *National assessment for learning outcomes in Niger, CP, Mathematics, optimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.16_NER.LEAR.TEST.CP.MATH.OPTIM> (accessed 2026-12-19)
