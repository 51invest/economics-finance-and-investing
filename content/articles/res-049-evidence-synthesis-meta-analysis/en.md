---
title: Evidence Synthesis and Meta-Analysis
slug: evidence-synthesis-meta-analysis
summary: A meta-analysis is not an average of paper conclusions; it puts the question, effect sizes, samples, bias and heterogeneity on one table to judge whether the pooled effect is credible.
lang: en
---

## Problem and scope

A single paper is often amplified into "research proves." But one study has a small sample, different definitions and selection bias; its result may be noise. Evidence synthesis systematically searches, screens, codes, weights and tests heterogeneity to produce a conclusion with uncertainty and scope. Meta-analysis is one quantitative pooling method within evidence synthesis, not the whole of it.

This article follows seven steps: PICO question, search and screening, effect size, weighting model, heterogeneity, publication bias and applicability. The aim is not software operation but reading a forest plot: why some studies receive more weight, and why a "significant pooled effect" can still be untrustworthy. All numbers are teaching assumptions, not a reproduction of any real literature.

## Start with PICO

A question that cannot be written as PICO cannot be synthesised well. **P** is the population, **I** the intervention or exposure, **C** the comparator, **O** the outcome. For example, "the effect of a vocational programme on employment for low-income youth": P is low-income youth aged 18–24, I is an eight-week programme, C is no training or placebo, O is formal employment after 12 months. If the question is "does training work," there are a hundred outcomes and no boundary for search or pooling.

After PICO, write **inclusion and exclusion criteria**: design (randomised, quasi-experimental, observational), time window, geography, language, publication type and outcome measurement. The criteria must be written before the search, not changed after seeing results. Otherwise the arrow is drawn before the target.

<figure>
  <svg role="img" aria-labelledby="fig-res-049-evidence-synthesis-meta-analysis-en-1-title fig-res-049-evidence-synthesis-meta-analysis-en-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-049-evidence-synthesis-meta-analysis-en-1-title">Evidence synthesis from PICO and search to coding and pooling (teaching illustration)</title>
    <desc id="fig-res-049-evidence-synthesis-meta-analysis-en-1-desc">Evidence synthesis from PICO and search to coding and pooling (teaching illustration)。Numbers are teaching assumptions, not official statistics.</desc>
<text x="230" y="40" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">Four accounting nodes</text>
    <rect x="16" y="120" width="96" height="62" rx="9" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="64" y="155" font-size="10.5" font-weight="600" fill="var(--text)" text-anchor="middle" font-family="inherit">PICO</text>
    <line x1="112" y1="151" x2="126" y2="151" stroke="currentColor" stroke-width="1.4"></line>
    <rect x="126" y="120" width="96" height="62" rx="9" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="174" y="155" font-size="10.5" font-weight="600" fill="var(--text)" text-anchor="middle" font-family="inherit">Search/screen</text>
    <line x1="222" y1="151" x2="236" y2="151" stroke="currentColor" stroke-width="1.4"></line>
    <rect x="236" y="120" width="96" height="62" rx="9" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="284" y="155" font-size="10.5" font-weight="600" fill="var(--text)" text-anchor="middle" font-family="inherit">Code</text>
    <line x1="332" y1="151" x2="346" y2="151" stroke="currentColor" stroke-width="1.4"></line>
    <rect x="346" y="120" width="96" height="62" rx="9" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="394" y="155" font-size="10.5" font-weight="600" fill="var(--text)" text-anchor="middle" font-family="inherit">Pool/grade</text>
    <text x="230" y="238" font-size="9.5" font-weight="500" fill="var(--muted)" text-anchor="middle" font-family="inherit">Arrows show accounting order, not causation</text>
  </svg>
  <figcaption>Figure 1：Evidence synthesis from PICO and search to coding and pooling (teaching illustration)。</figcaption>
</figure>

## Search, screening and coding

Search at least three source types: databases (Web of Science, Scopus, PubMed, CNKI and others), grey literature (working papers, government reports, dissertations) and reference chasing. Searching only English journals misses local policy evaluations; searching only published papers overstates effects because negative results are harder to publish.

Screening usually has two stages: title/abstract, then full text. Record the number and reason for exclusion at each stage and draw a PRISMA flow diagram. Two independent reviewers should screen and calculate agreement, with a third adjudicating disagreements; a single reviewer should at least do a sampled recheck.

Design the coding sheet in advance: sample size, population, intervention intensity, comparator, outcome definition, follow-up, effect size, standard error, adjusted variables and study quality. Coding is not copying the abstract; it translates each study into comparable numbers. Coding errors are more common than model errors and harder to fix.

## Effect sizes and weights

Studies report different outcomes: mean difference, standardised mean difference (SMD), risk ratio (RR) or odds ratio (OR). Convert to one scale before pooling. Continuous outcomes often use Hedges' g; binary outcomes use RR or OR. State the conversion formula; do not treat OR as RR.

Weights depend on precision. Fixed-effect models weight by 1/variance: larger samples and smaller standard errors get more weight. Random-effects models add a between-study variance τ² to the weights, balancing large and small studies. Fixed effects ask whether the studies share one true effect; random effects ask for the mean of a distribution of effects. Different questions, different models; do not choose by which result is more significant.

## Heterogeneity and publication bias

Heterogeneity is central, not an appendix. The Q test asks whether observed differences exceed sampling error; I² is the share of total variation explained by between-study differences. I² = 0 is consistent, 50% moderate, above 75% high. With high heterogeneity, a pooled average may be meaningless; use subgroup analysis or narrative synthesis.

Publication bias is another trap. Significant results are easier to publish, so pooled effects are biased upward. A funnel plot graphs effect size against precision; small, large-effect studies should scatter at the bottom. Asymmetry suggests bias, but the plot is unreliable with high heterogeneity and few studies; Egger's test is a clue, not a verdict.

## A numerical example

Take three teaching studies with effects 0.20, 0.35 and 0.50 and standard errors 0.10, 0.12 and 0.15. Fixed-effect weights are 1/SE²: 100, 69.44 and 44.44, total 213.88. The weighted mean is (100×0.20 + 69.44×0.35 + 44.44×0.50)/213.88 = (20 + 24.30 + 22.22)/213.88 = 0.311.

Q is the sum of squared deviations from the weighted mean times the weights: 100×(0.20−0.311)² = 1.23; 69.44×(0.35−0.311)² = 0.104; 44.44×(0.50−0.311)² = 1.59; total 2.92. With df = 3−1 = 2, Q = 2.92 is below the critical value of about 5.99, so the homogeneity hypothesis is not rejected; I² = max(0,(2.92−2)/2.92) = 31.5%, low to moderate. The example shows that effects from 0.20 to 0.50 can look far apart while sampling error explains part of the spread.

If the third standard error falls to 0.05, its weight rises to 400, Q and I² increase sharply. A more precise study with a different conclusion makes heterogeneity more, not less, important. Meta-analysis is not "the largest sample wins"; it is "precision gets weight, while between-study differences are tested."

<figure>
  <svg role="img" aria-labelledby="fig-res-049-evidence-synthesis-meta-analysis-en-2-title fig-res-049-evidence-synthesis-meta-analysis-en-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-049-evidence-synthesis-meta-analysis-en-2-title">Fixed-effect weights of three studies: 100, 69.4, 44.4 (teaching assumption)</title>
    <desc id="fig-res-049-evidence-synthesis-meta-analysis-en-2-desc">Fixed-effect weights of three studies: 100, 69.4, 44.4 (teaching assumption)。Numbers are teaching assumptions, not official statistics.</desc>
<text x="230" y="38" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">Value comparison (teaching assumption)</text>
    <line x1="40" y1="232" x2="430" y2="232" stroke="var(--border)" stroke-width="1.2"></line>
    <rect x="63" y="172" width="56" height="60" rx="4" fill="currentColor" opacity=".82"></rect>
    <text x="91" y="165" font-size="9.5" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">100weight</text>
    <text x="91" y="252" font-size="9" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">Study 1</text>
    <rect x="153" y="190.36" width="56" height="41.64" rx="4" fill="currentColor" opacity=".82"></rect>
    <text x="181" y="183.36" font-size="9.5" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">69.4weight</text>
    <text x="181" y="252" font-size="9" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">Study 2</text>
    <rect x="243" y="205.36" width="56" height="26.64" rx="4" fill="currentColor" opacity=".82"></rect>
    <text x="271" y="198.36" font-size="9.5" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">44.4weight</text>
    <text x="271" y="252" font-size="9" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">Study 3</text>
    <rect x="333" y="103.66" width="56" height="128.34" rx="4" fill="currentColor" opacity=".55"></rect>
    <text x="361" y="96.66" font-size="9.5" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">213.9weight</text>
    <text x="361" y="252" font-size="9" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">Total</text>
  </svg>
  <figcaption>Figure 2：Fixed-effect weights of three studies: 100, 69.4, 44.4 (teaching assumption)。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-049-evidence-synthesis-meta-analysis-en-3-title fig-res-049-evidence-synthesis-meta-analysis-en-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-049-evidence-synthesis-meta-analysis-en-3-title">Study effects and pooled mean 0.311 (teaching assumption)</title>
    <desc id="fig-res-049-evidence-synthesis-meta-analysis-en-3-desc">Study effects and pooled mean 0.311 (teaching assumption)。Numbers are teaching assumptions, not official statistics.</desc>
<text x="230" y="38" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">Path and threshold (teaching assumption)</text>
    <line x1="44" y1="230" x2="430" y2="230" stroke="var(--border)" stroke-width="1.2"></line>
    <line x1="50" y1="180" x2="170" y2="142.5" stroke="currentColor" stroke-width="2"></line>
    <line x1="170" y1="142.5" x2="290" y2="105" stroke="currentColor" stroke-width="2"></line>
    <line x1="290" y1="105" x2="410" y2="152.25" stroke="currentColor" stroke-width="2"></line>
    <circle cx="50" cy="180" r="3.4" fill="currentColor"></circle>
    <text x="50" y="170" font-size="9" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">0.2effect</text>
    <text x="50" y="252" font-size="8.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">Study 1</text>
    <circle cx="170" cy="142.5" r="3.4" fill="currentColor"></circle>
    <text x="170" y="132.5" font-size="9" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">0.35effect</text>
    <text x="170" y="252" font-size="8.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">Study 2</text>
    <circle cx="290" cy="105" r="3.4" fill="currentColor"></circle>
    <text x="290" y="95" font-size="9" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">0.5effect</text>
    <text x="290" y="252" font-size="8.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">Study 3</text>
    <circle cx="410" cy="152.25" r="3.4" fill="currentColor"></circle>
    <text x="410" y="142.25" font-size="9" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">0.311effect</text>
    <text x="410" y="252" font-size="8.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">Pooled</text>
  </svg>
  <figcaption>Figure 3：Study effects and pooled mean 0.311 (teaching assumption)。</figcaption>
</figure>

## Reading a forest plot

A forest plot is a visual audit of the pooling, not decoration. Each row is a study: a square marks the point estimate, its size usually reflects the weight, and the horizontal line is the confidence interval. The vertical line at zero (or one, for ratios) is the null. The diamond at the bottom is the pooled effect and its confidence interval. If the diamond crosses the null, the pooled effect is not statistically distinguishable from no effect at the chosen level; if it does not, the average is significant, but heterogeneity and bias still decide whether it is credible.

The plot reveals four things a table can hide. First, whether a large study dominates: one huge square with narrow whiskers can pull the diamond toward its own result. Second, whether studies disagree in direction: intervals that straddle the null on both sides suggest a real subgroup split, not just noise. Third, whether the pooled confidence interval is implausibly narrow: pooling many small studies can produce a precise average from imprecise evidence, a warning sign of overfitting the model. Fourth, whether the scale is consistent: an OR and an RR plotted on the same axis is a coding error, not a finding.

A practical workflow follows the plot. Define the question and outcomes; pre-register the protocol; search and de-duplicate; screen in two stages; code study-level data; convert effect sizes; choose fixed or random effects based on the question; calculate Q, I² and τ²; inspect subgroups; test publication bias; rate the evidence; write the conclusion with boundaries. Each step leaves a record, so a reader can reproduce the decision rather than trust the diamond.

The workflow also needs a stopping rule. If the search finds no comparable studies, the correct output is a narrative synthesis, not a pooled estimate. If the studies are comparable but of low quality, the correct output is a cautious conclusion with a quality caveat. A meta-analysis that forces a pool because the software offers one is a method failure.

Software defaults are not methodological choices. A package may default to a random-effects model, a particular τ² estimator, a continuity correction or a specific weighting scheme. Each default changes the result. The analyst must state which estimator was used, why it fits the question, and how the result changes under a plausible alternative. A sensitivity table with three models is more informative than one precise-looking forest plot.

Evidence grading is not a score attached to the forest plot. GRADE starts high for randomised evidence and lowers it for risk of bias, inconsistency, indirectness, imprecision and publication bias; it can raise observational evidence for large effects or dose-response. The final label—high, moderate, low or very low—is a judgment about confidence in the effect estimate, not about whether the effect is large. A meta-analysis can produce a precise average and still be low-confidence evidence. The protocol should name who will make that judgment and which disagreements require a third reviewer. The protocol is therefore part of the result, not paperwork.

<figure>
  <svg role="img" aria-labelledby="fig-res-049-evidence-synthesis-meta-analysis-en-4-title fig-res-049-evidence-synthesis-meta-analysis-en-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-049-evidence-synthesis-meta-analysis-en-4-title">Effect, standard error and fixed-effect weight (teaching assumption)</title>
    <desc id="fig-res-049-evidence-synthesis-meta-analysis-en-4-desc">Effect, standard error and fixed-effect weight (teaching assumption)。Numbers are teaching assumptions, not official statistics.</desc>
<text x="230" y="38" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">Key numbers table (teaching assumption)</text>
    <rect x="20" y="62" width="140" height="38" rx="4" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="90" y="86" font-size="9.6" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">Study</text>
    <rect x="170" y="62" width="140" height="38" rx="4" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="240" y="86" font-size="9.6" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">Effect</text>
    <rect x="320" y="62" width="140" height="38" rx="4" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="390" y="86" font-size="9.6" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">SE</text>
    <rect x="20" y="108" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="90" y="132" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">Study 1</text>
    <rect x="170" y="108" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="240" y="132" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">0.20</text>
    <rect x="320" y="108" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="390" y="132" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">0.10</text>
    <rect x="20" y="154" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="90" y="178" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">Study 2</text>
    <rect x="170" y="154" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="240" y="178" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">0.35</text>
    <rect x="320" y="154" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="390" y="178" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">0.12</text>
    <rect x="20" y="200" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="90" y="224" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">Study 3</text>
    <rect x="170" y="200" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="240" y="224" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">0.50</text>
    <rect x="320" y="200" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="390" y="224" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">0.15</text>
  </svg>
  <figcaption>Figure 4：Effect, standard error and fixed-effect weight (teaching assumption)。</figcaption>
</figure>

## Data conventions

Convention one: harmonise effect direction and scale. SMD, RR and OR are not interchangeable; OR cannot be read as RR, especially when event rates exceed 20%. Coding must state comparator, time window and outcome definition.

Convention two: report weights, model and heterogeneity together. Fixed effects weight by 1/SE²; SE 0.10/0.12/0.15 gives weights 100/69.4/44.4. With Q=2.92 and df=2, I² is about 31.5%, and a random-effects model changes the result.

Convention three: publication bias needs search scope, grey literature and power. With fewer than ten studies, funnel plots and Egger's test cannot diagnose; unpublished nulls and unregistered outcomes still inflate the pooled effect.

Convention four: leave a reproducibility package. Search strings, screening table, coding sheet, effect-size conversion, weights, model and sensitivity analyses must be recomputable; a forest plot alone cannot show whether 0.311 is a data result or an analyst choice.

## Boundaries and counterexamples

First, **do not pool different questions**. Combining "training and employment" with "training and wages" produces a meaningless average. PICO must be unified first.

Second, **do not look only at significance**. An effect of 0.05 can be significant in a large sample but policy-relevant almost not at all; an effect of 0.30 with a large standard error may be too uncertain. Report effect size, confidence interval and clinical/policy meaning.

Third, **do not ignore study quality**. Randomised versus observational, pre-registered versus post hoc, peer-reviewed versus working paper have different evidence levels. Quality ratings such as GRADE belong in the conclusion, not an appendix.

Fourth, **do not treat I² as an absolute threshold**. I² depends on sample size and number of studies and is unstable with few studies. Look at direction, source and subgroups, not one percentage.

Fifth, **do not use a funnel plot alone**. With fewer than ten studies, the test has little power; Egger's test is also affected by heterogeneity. Pre-registration, grey-literature search, trim-and-fill sensitivity analysis and disclosure of unresolved bias are more robust.

Sixth, **meta-analysis is not a permanent answer**. New studies, data and methods change the result; state the search date and update plan. Treating one meta-analysis as final is as dangerous as treating one paper as truth.

<figure>
  <svg role="img" aria-labelledby="fig-res-049-evidence-synthesis-meta-analysis-en-5-title fig-res-049-evidence-synthesis-meta-analysis-en-5-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-049-evidence-synthesis-meta-analysis-en-5-title">Pooling strategy under heterogeneity and study count (teaching illustration)</title>
    <desc id="fig-res-049-evidence-synthesis-meta-analysis-en-5-desc">Pooling strategy under heterogeneity and study count (teaching illustration). Numbers are teaching assumptions, not official statistics.</desc>
<text x="230" y="36" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">Two-axis decision matrix (teaching illustration)</text>
    <rect x="88" y="76" width="170" height="88" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="173" y="124" font-size="10" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">Pool</text>
    <rect x="88" y="174" width="170" height="88" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="173" y="222" font-size="10" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">Subgroup</text>
    <rect x="268" y="76" width="170" height="88" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="353" y="124" font-size="10" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">Narrative</text>
    <rect x="268" y="174" width="170" height="88" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="353" y="222" font-size="10" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">Do not pool</text>
    <text x="44" y="118" font-size="9" font-weight="600" fill="var(--text)" text-anchor="start" font-family="inherit">Low heterogeneity</text>
    <text x="44" y="216" font-size="9" font-weight="600" fill="var(--text)" text-anchor="start" font-family="inherit">High heterogeneity</text>
    <text x="173" y="62" font-size="9" font-weight="600" fill="var(--text)" text-anchor="middle" font-family="inherit">Many studies</text>
    <text x="353" y="62" font-size="9" font-weight="600" fill="var(--text)" text-anchor="middle" font-family="inherit">Few studies</text>
  </svg>
  <figcaption>Figure 5：Pooling strategy under heterogeneity and study count (teaching illustration). </figcaption>
</figure>

Additional boundary one: meta-analysis is not averaging conclusions. It defines the question, searches, screens and codes before weighting by standard error. Three studies with SE 0.10/0.12/0.15 get fixed weights 100/69.4/44.4; effects 0.20/0.35/0.50 give a weighted mean of about 0.311, and another model changes it.

Additional boundary two: heterogeneity is not noise. With Q=2.92 and df=2, I² is about 31.5%, low to moderate; with Q=12 and df=2 it is about 83%, where a pooled mean hides differences in population, dose and outcome.

Additional boundary three: publication bias cannot be diagnosed from a funnel plot. With fewer than ten studies, funnel plots and Egger's test lack power; unpublished nulls, unregistered outcomes and undisclosed analysis paths all inflate effects.

Additional boundary four: GRADE rates confidence, not effect size. Risk of bias, inconsistency, indirectness, imprecision and publication bias can downgrade evidence; observational studies start lower. A meta-analysis can compute 0.311 but cannot decide whether the effect is worth acting on.

## One-page checklist

- Write PICO, inclusion/exclusion criteria and outcomes before searching.
- Search databases, grey literature and references; record exclusions and counts.
- Report screening with a PRISMA flow diagram; double-screen or recheck a sample.
- Convert to one effect size and state the formula; choose fixed or random effects by question.
- Report Q, I², τ² and subgroup analysis, not only a pooled effect.
- Check publication bias with funnel plot, Egger, trim-and-fill and grey literature.
- Rate evidence with GRADE or similar; state the population and boundaries.
- Label every teaching number as an assumption; never pass it off as a real literature result.

- Put search strings, screening table, coding sheet and sensitivity analyses in a reproducibility package so a third party can recompute 0.311.
- State the conclusion for a population, dose and outcome; do not write 'the research proves it works'.
- For syntheses with fewer than ten studies, state that power is insufficient; do not treat a symmetric funnel plot as proof of no bias.
## Common misreads

Misread one: more studies always make a better meta-analysis. Pooling different questions, doses and outcomes makes bias more precise; check PICO and inclusion criteria before counting studies.

Misread two: high I² forbids pooling. High heterogeneity weakens the interpretation of an average, not synthesis itself; use subgroups, meta-regression or narrative synthesis, but state why.

Misread three: a symmetric funnel plot means no publication bias. Funnel plots and Egger's test lack power with fewer than ten studies; unpublished nulls and unregistered outcomes can still inflate effects.

Misread four: a pooled effect can become policy directly. 0.311 is a weighted average, not a causal effect for any population; generalisation depends on population, implementation and dose, and GRADE rates confidence.

Misread five: more studies mean stronger evidence. Ten poorly designed, overlapping studies are worth less than three preregistered studies with consistent definitions; information depends on bias risk, independence and outcome consistency, not the number of PDFs.,Misread six: low GRADE means a small effect. GRADE rates confidence in the effect estimate, not the effect size; a large effect from a high-bias study can still be low-confidence evidence.

## Exercises

1. Write 'does vocational training raise employment' as PICO and specify one outcome.
2. Write at least four inclusion/exclusion criteria and explain why they must precede the search.
3. List databases, grey literature and reference chasing with one example each.
4. Explain when to use SMD, RR and OR, and why OR cannot be treated as RR.
5. Three studies have SE 0.10/0.12/0.15; compute fixed-effect weights 1/SE².
6. Using effects 0.20/0.35/0.50 and the weights above, compute the weighted mean.
7. Compute I² for Q=2.92 and df=2, and classify it as low, moderate or high.
8. With high heterogeneity, why can a pooled average be meaningless? Give two alternatives.
9. What are the limits of a funnel plot and Egger's test, especially with fewer than ten studies?
10. List the five GRADE downgrade domains and state whether GRADE rates confidence or effect size.
11. Software defaults for fixed or random effects change conclusions; design a three-model sensitivity table.
12. Explain in one paragraph that meta-analysis is a reproducible evidence audit, not an average of conclusions.
13. **Review checklist.** Design a three-item review checklist for this article: one item checks a date or unit, one checks whether the source on "evidence synthesis" really supports the sentence, and one checks whether a counterfactual is falsifiable.
14. **Three-sentence explanation.** Explain the central conclusion of "Evidence Synthesis and Meta-Analysis" to a reader with no background in no more than three sentences. Include one limitation and avoid undefined jargon.
15. **Source check (advanced).** In "Evidence Synthesis and Meta-Analysis", which claim does registered core source [1] ("Cochrane Handbook for Systematic Reviews of Interventions") support? State the claim and give two checks for the source's currency and definition.
16. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite: RES-035 Triangulation across Sources: Satellite, Text and Administrative Data. Using the core concepts of "Evidence Synthesis and Meta-Analysis", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**15.** Reference answer: source [1] is Cochrane, "Cochrane Handbook for Systematic Reviews of Interventions" (https://training.cochrane.org/handbook, accessed 2026-11-25), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**16.** Reference answer: Prerequisite: RES-035 Triangulation across Sources: Satellite, Text and Administrative Data. In light of the article's core idea: A meta-analysis is not an average of paper conclusions; it puts the question, effect sizes, samples, bias and heterogeneity on one table to judge whether the pooled effect is credible. Also state the boundary or counterexample: A meta-analysis is not an average of paper conclusions; it puts the question, effect sizes, samples, bias and heterogeneity on one table to judge whether the pooled effect is credible. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Related

- Prerequisite: RES-035 Triangulation across Sources: Satellite, Text and Administrative Data.
- Further reading: RES-044 Reproduction of a paper: from abstract to code.

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Cochrane | Used to check the institutional, data or methodological entry points; teaching inferences are separated from source facts. |
| [2] PRISMA | Used to check the institutional, data or methodological entry points; teaching inferences are separated from source facts. |
| [3] GRADE | Used to check the institutional, data or methodological entry points; teaching inferences are separated from source facts. |
| [4] Campbell Collaboration | Used to check the institutional, data or methodological entry points; teaching inferences are separated from source facts. |
| [5] Wiley | Used to check the institutional, data or methodological entry points; teaching inferences are separated from source facts. |
| [6] PLOS Medicine | Used to check the institutional, data or methodological entry points; teaching inferences are separated from source facts. |
| [7] CRAN | Used to check the institutional, data or methodological entry points; teaching inferences are separated from source facts. |
| [8] NIH | Used to check the institutional, data or methodological entry points; teaching inferences are separated from source facts. |
| [9] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Vietnam, grade 5, Mathematics - Level 1, scores in indicated level (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “PASEC in Côte d'Ivoire, CP2 and CM1, French and Mathematics (mean score)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Ethiopia, grade 12, English, optimal competency (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “PISA in Georgia, grade 9, Mathematics (mean score)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-049-01"></div>

## Sources

1. Cochrane. *Cochrane Handbook for Systematic Reviews of Interventions*. <https://training.cochrane.org/handbook> (accessed 2026-11-25)
2. PRISMA. *Preferred Reporting Items for Systematic Reviews and Meta-Analyses*. <https://www.prisma-statement.org/> (accessed 2026-11-25)
3. GRADE Working Group. *Grading of Recommendations Assessment, Development and Evaluation*. <https://www.gradeworkinggroup.org/> (accessed 2026-11-25)
4. Campbell Collaboration. *Systematic reviews and evidence synthesis*. <https://www.campbellcollaboration.org/> (accessed 2026-11-25)
5. Borenstein, M. et al. *Introduction to Meta-Analysis*. <https://www.wiley.com/> (accessed 2026-11-25)
6. Ioannidis, J. P. A. *Why most published research findings are false*. <https://www.ncbi.nlm.nih.gov/pmc/articles/PMC1182327/> (accessed 2026-11-25)
7. R Foundation. *metafor package for meta-analysis*. <https://cran.r-project.org/package=metafor> (accessed 2026-11-25)
8. National Institutes of Health. *Evidence-based research resources*. <https://www.nih.gov/> (accessed 2026-11-25)
9. World Bank. *National assessment for learning outcomes in Vietnam, grade 5, Mathematics - Level 1, scores in indicated level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.6_VNM.LEAR.TEST.5.MAT6> (accessed 2026-12-19)
10. World Bank. *PASEC in Côte d'Ivoire, CP2 and CM1, French and Mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.7_CIV.PASEC.PRI.FRE.MAT> (accessed 2026-12-19)
11. World Bank. *National assessment for learning outcomes in Ethiopia, grade 12, English, optimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.7_ETH.LEAR.TEST.12.ENG.OPT> (accessed 2026-12-19)
12. World Bank. *PISA in Georgia, grade 9, Mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.7_GEO.PISA.9.MAT.MEAN> (accessed 2026-12-19)
