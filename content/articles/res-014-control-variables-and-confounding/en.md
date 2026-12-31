---
lang: en
title: Control Variables and Confounding
slug: control-variables-and-confounding
summary: Control variables are used to block confounding paths, not to include every available variable; a simple association can shrink after adjustment, but adjustment itself can introduce new bias.
---


## Research question

A hypothetical 72-month sample: fund monthly excess return y, a standardized investor-sentiment index x and market monthly excess return z. Simple regression shows a positive x–y association. How much of x's coefficient remains after adding z, and is z a confounder, a mediator or some other structure? This article sets out the logic of choosing controls and the limits of the evidence. All numbers are hypothetical, not real market data.

## Data

| Item | Value |
| --- | ---: |
| Sample size n | 72 |
| Mean / standard deviation of y | 0.70% / 0.77 percentage points |
| Mean / standard deviation of x | 0 / 1.00 |
| Mean / standard deviation of z | 0.55% / 4.00 percentage points |
| Correlation of x and z | 0.60 |
| Simple regression slope on x | 0.45 (SE 0.075) |
| Multiple regression slope on x | 0.10 (SE 0.062) |
| Multiple regression slope on z | 0.146 (SE 0.0156) |
| R² | 0.34 → 0.71 |

x is a standardized sentiment index (unitless) and z is the market excess return; the data are hypothetical monthly observations, not real data. The figures come from a setting a reader can rebuild: the true model is `y = 0.10·x + 0.146·z + u`, with `u` of standard deviation 0.41 percentage points and `corr(x,z) = 0.60`; this gives a standard deviation of `y` of 0.77 percentage points and `R² = 0.71`. Regressing `y` on `x` alone returns a slope of `0.10 + 0.146 × 2.40 = 0.45`, which is exactly the bias left by the omitted confounder. The standard errors use the population approximations `SE(b) = s_e/(s_x·√(n-2))` for the simple regression and `SE = s_e/(s_x·√(n-3)·√(1-corr(x,z)²))` for the multiple regression; the table rounds them, so a resampled reproduction can differ by about 0.01.

## Method and assumptions

The simple regression is y = a + b x; the multiple regression is y = a + b x + c z. Confounding means that the effects of several factors on a response cannot be separated, and a relationship between two variables does not mean that one causes the other (OpenStax 1.2). If z affects both x and y and is not caused by x, it confounds; omitting it biases b. Omitted-variable bias is approximately c × δ, where c is the coefficient on z in the multiple regression and δ is the slope obtained by regressing the confounder on the explanatory variable, i.e. `z = d + δ·x + e` (in standard-deviation terms δ = corr(x,z)·s_z/s_x). Controls should block backdoor paths, not be added indiscriminately: controlling a mediator removes part of the effect, while controlling a collider creates bias. Linearity, independence, equal variance and correct form are still assumed; blocking can hold nuisance factors constant (NIST 5.3.3.2).

## Results

Simple regression: b = 0.45 (SE 0.075, t = 6.00, 95% interval 0.30 to 0.60), R² = 0.34.

Multiple regression: b = 0.10 (SE 0.062, t = 1.61, p ≈ 0.11, 95% interval -0.02 to 0.22), c = 0.146 (SE 0.0156, t = 9.36), R² = 0.71. In both regressions the response is the fund's monthly excess return in percentage points; b is priced per one standard deviation of x and c per one percentage point of z.

`corr(x,z) = 0.60` gives δ = 0.60 × 4.00 / 1.00 = 2.40, so the omitted-variable bias c × δ = 0.146 × 2.40 = 0.35, exactly the gap between 0.45 and 0.10. After adding z, x's coefficient falls from 0.45 to 0.10 and is no longer significant. One reasonable reading is that most of the simple association reflects market exposure rather than an independent sentiment effect. But "reasonable" is not "proven".

<figure>
  <svg role="img" aria-labelledby="fig-att-title fig-att-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-att-title">Slope of x on y before and after controlling for the market</title>
    <desc id="fig-att-desc">The horizontal axis is the standardized sentiment index x from -2.2 to 2.2; the vertical axis is fund monthly excess return in percentage points from -0.5 to 2.0. A solid line is the simple regression with intercept 0.70 and slope 0.45; a dashed line is the fit after controlling for market excess return z held at its mean, with intercept 0.6197 and slope 0.10. Dotted guide lines mark x = 0 and y = 0.</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <line x1="60" y1="30" x2="60" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <line x1="220" y1="30" x2="220" y2="180" stroke="var(--muted)" stroke-width="1" stroke-dasharray="4 3"></line>
    <line x1="60" y1="150" x2="380" y2="150" stroke="var(--muted)" stroke-width="1" stroke-dasharray="4 3"></line>
    <line x1="60" y1="167.4" x2="380" y2="48.6" stroke="var(--accent)" stroke-width="2.5"></line>
    <line x1="60" y1="126" x2="380" y2="99.6" stroke="var(--gold)" stroke-width="2.5" stroke-dasharray="7 4"></line>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="22">y (pp per month; range −0.5 to 2.0)</text>
      <text x="180" y="42" fill="var(--accent)">simple: ŷ = 0.70 + 0.45x</text>
      <text x="228" y="92" fill="var(--gold)">with z controlled: ŷ = 0.6197 + 0.10x</text>
      <text x="62" y="198">x = −2.2</text>
      <text x="214" y="198">0</text>
      <text x="352" y="198">+2.2</text>
    </g>
  </svg>
  <figcaption>Figure 1: two lines from the same teaching data - a simple-regression slope of 0.45 and a slope of 0.10 once market excess return z is controlled and fixed at its mean of 0.55%. The controlled line's intercept is 0.70 − 0.146 × 0.55 = 0.6197. Only the lines implied by the coefficients in the text are drawn; the 72 monthly observations are not given, so no scatter appears. Numbers are teaching assumptions.</figcaption>
</figure>

Figure 1 shows that the slope changes after the control; Figure 2 draws why as a backdoor path: z affects both x and y, so without controlling it the x–y association absorbs market exposure; with z controlled, the slope falls from 0.45 to 0.10.

## Diagram: the backdoor path

<figure id="figure-backdoor-dag">
  <svg role="img" aria-labelledby="fig-dag-title-en fig-dag-desc-en" viewBox="0 0 380 300" width="100%">
    <title id="fig-dag-title-en">Market return z affects both sentiment x and fund return y</title>
    <desc id="fig-dag-desc-en">Three nodes: market return z at the top, standardized sentiment x at the lower left, and monthly fund excess return y at the lower right. Two gold dashed arrows run from z to x and from z to y, forming the backdoor path x from z to y; a solid arrow runs from x to y. After controlling z, the x coefficient falls from 0.45 to 0.10.</desc>
    <defs>
      <marker id="fig-dag-gold" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="var(--gold)"/></marker>
      <marker id="fig-dag-accent" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="var(--accent)"/></marker>
    </defs>
    <g font-family="inherit">
      <rect x="140" y="44" width="100" height="46" rx="9" fill="var(--surface-2)" stroke="var(--gold)"/>
      <rect x="10" y="160" width="110" height="46" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <rect x="260" y="160" width="110" height="46" rx="9" fill="var(--surface-2)" stroke="var(--accent)"/>
      <g text-anchor="middle">
        <text x="190" y="64" font-size="11.8" font-weight="650" fill="var(--text)">Market z</text>
        <text x="190" y="80" font-size="9.8" fill="var(--secondary)">affects both</text>
        <text x="65" y="180" font-size="11.8" font-weight="650" fill="var(--text)">Sentiment x</text>
        <text x="65" y="196" font-size="9.8" fill="var(--secondary)">standardized</text>
        <text x="315" y="180" font-size="11.8" font-weight="650" fill="var(--text)">Fund return y</text>
        <text x="315" y="196" font-size="9.8" fill="var(--secondary)">monthly excess</text>
      </g>
      <line x1="150" y1="90" x2="85" y2="156" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="5 4" marker-end="url(#fig-dag-gold)"/>
      <line x1="230" y1="90" x2="295" y2="156" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="5 4" marker-end="url(#fig-dag-gold)"/>
      <line x1="120" y1="183" x2="254" y2="183" stroke="var(--accent)" stroke-width="2.2" marker-end="url(#fig-dag-accent)"/>
      <text x="190" y="142" font-size="10.2" font-weight="650" fill="var(--gold)" text-anchor="middle">backdoor path</text>
      <text x="10" y="244" font-size="11.2" fill="var(--accent)">After controlling z: x coefficient 0.45 → 0.10</text>
      <text x="10" y="266" font-size="10.2" fill="var(--muted)">Gold dashed = backdoor path; controlling z blocks it.</text>
      <text x="10" y="286" font-size="10.2" fill="var(--secondary)">Mediators take away the effect; colliders add bias.</text>
    </g>
  </svg>
  <figcaption>Figure 2: z affects both x and y, creating the backdoor path x ← z → y; controlling z blocks it, and the x coefficient falls from 0.45 to 0.10. The arrows are a teaching structure, not proven causation; the numbers are teaching assumptions.</figcaption>
</figure>

## Robustness

The figures below are also hypothetical; they show which checks to run and cannot be derived from the setting above.

- Two lags of z: x coefficient 0.08 (SE 0.10), still insignificant.
- HAC standard errors: x SE about 0.10, same conclusion.
- Two halves give x coefficients of 0.12 and 0.07, both insignificant, with wider intervals.
- Alternative sentiment measure: 0.11 (SE 0.09).
- If z is a mediator, controlling it understates the total effect; if it is a consequence of x or a collider, controlling it creates bias. Data alone cannot fully distinguish these structures; institutional knowledge and the timing of the variables are needed.

## Limitations

Observational design cannot prove causation: when units cannot be assigned at random, the groups differ in more than the explanatory variable, and random assignment is what spreads potential differences evenly so that an experiment isolates the treatment effect (OpenStax 1.4). Mediator, collider and backdoor path are ordinary causal-inference terms used as this article's own methodological statement; the three registered sources cover the definition of confounding, random assignment and blocking, not these two kinds of mis-control. z may be mismeasured; size, style and fees may remain uncontrolled; functional form may be wrong; 72 months cover a limited environment. More controls are not always better; bad controls create bias. Numbers are hypothetical.

## Reproduction

1. Set out the time order, definitions and units of y, x and z.
2. Run the simple regression; record the coefficient, SE and R².
3. Plot x–z and y–z; assess whether z affects both.
4. Add z; compare the change in the coefficient and report the auxiliary δ and the direction of the bias.
5. Check robust SEs, subsamples and alternative measures.
6. State the confounders that cannot be excluded.

```text
short: y ~ x
long:  y ~ x + z
aux:   z ~ x          # δ = slope on x in this auxiliary regression
bias ≈ coef(x in long) * δ
       = omitted-variable bias, relative to the short-regression slope
```

## Strength of conclusions

The simple association is 0.45; after z it is 0.10 and insignificant. This supports confounding by market exposure but does not prove x has no causal effect or that z is the only confounder. It is a conditional association, not a causal effect.

<!-- kp-supplement:start -->
## Knowledge-point review

### causal graphs

**Definition**: A causal graph uses nodes and arrows to represent causal relations, often a directed acyclic graph (DAG).

**Mechanism**: DAGs identify confounders, colliders and mediators and guide control choice; backdoor and frontdoor criteria assess identification.

**Example**: For example, education affects income and ability affects both, so ability is a confounder to control; controlling post-graduation occupation, a mediator, blocks part of the effect.

**Boundary**: A causal graph is not fact; arrow direction rests on domain knowledge and assumptions, unobserved variables and feedback limit identification, and a wrong graph leads to wrong controls.

### confounding

**Definition**: Confounding is a third variable affecting both treatment and outcome, mixing non-causal association into the observed relation.

**Mechanism**: It creates spurious or exaggerated effects; randomisation, matching, regression controls and instruments mitigate it but require knowing confounders.

**Example**: For example, ice-cream sales correlate with drowning, but weather affects both and is a confounder.

**Boundary**: Confounding is not correlation itself; unobserved confounding is hard to control, controlling colliders or mediators adds bias, matching can miss variables, and causal claims need design.

### randomised experiments

**Definition**: A randomised experiment assigns treatment randomly, making treated and control groups comparable in expectation, the gold standard for causal identification.

**Mechanism**: Randomisation removes observed and unobserved confounding and identifies average treatment effects; sample size, compliance and external validity matter.

**Example**: For example, randomly giving half of patients a drug and half a placebo compares outcomes.

**Boundary**: Randomisation is not magic; non-compliance, attrition, ethics and cost limit experiments, it ensures internal validity only, and results in one sample may not generalise.

### natural experiments

**Definition**: A natural experiment uses policy changes, geographic borders or accidental events that create quasi-random variation to identify causality.

**Mechanism**: It relies on exogenous shocks and comparability; policy thresholds, weather, disasters and institutional changes are used, but exogeneity must be tested.

**Example**: For example, one region raises the minimum wage while a neighbour does not, allowing employment comparison.

**Boundary**: A natural experiment is not a true experiment; exogeneity is contested, treatment coincides with other policies, migration and anticipation contaminate controls, and conclusions depend on institutions and period.

### instrumental variables

**Definition**: An instrumental variable correlates with treatment but not directly with the outcome error, isolating the causal effect of treatment.

**Mechanism**: It needs relevance and exclusion restriction, estimated by two-stage least squares.

**Example**: For example, distance or policy changes instrument for years of schooling to estimate returns to education.

**Boundary**: Instruments are not any correlated variable; weak instruments, exclusion failure and local effects mislead, exogeneity cannot be fully tested, and the estimate is local to a subpopulation.

### difference-in-differences and regression discontinuity

**Definition**: Difference-in-differences compares treated and control groups before and after, and regression discontinuity uses near-random differences around a threshold.

**Mechanism**: DID relies on parallel trends, RD on continuity and no manipulation near the cutoff; both need placebo and robustness checks.

**Example**: For example, a city policy is compared with similar cities before and after, and college admission compares scores around a cutoff.

**Boundary**: Methods are not automatically causal; parallel trends can fail, cutoffs can be manipulated or confounded, windows and functional form matter, and spillovers contaminate controls.
### Data and institutional check: control variables

Before using "control variables" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns confounding.

Third, the institutional boundary. omitted variable bias is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: control variables

Learning "control variables" should not stop at a definition. The real exercise is to separate it from "confounding": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "omitted variable bias" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of control variables still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind confounding reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "control variables" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "confounding" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: causal graphs, confounding, randomised experiments

| Check | Question | Failure signal |
| --- | --- | --- |
| causal graphs | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| confounding | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| randomised experiments | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Point-by-point knowledge check (RES-M07)

This module registers 6 knowledge points: causal graphs; confounding; randomised experiments; natural experiments; instrumental variables; difference-in-differences and regression discontinuity. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- causal graphs (linked articles: RES-014, RES-015): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- confounding (linked articles: RES-014, RES-015): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- randomised experiments (linked articles: RES-014, RES-015): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- natural experiments (linked articles: RES-014, RES-015): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- instrumental variables (linked articles: RES-014, RES-015): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- difference-in-differences and regression discontinuity (linked articles: RES-014, RES-015): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: Instrumental Variables and Weak Instruments: Exclusion, Relevance and Overidentification (RES-066), Regression Discontinuity (RDD): Thresholds, Bandwidths and Manipulation Checks (RES-067), Difference-in-Differences (DID): Parallel Trends, Treatment Timing and Heterogeneous Effects (RES-068).
- Required prerequisite: Introduction to Linear Regression (RES-013).
- Related reading: Hypothesis Testing and Practical Significance (RES-012), Introduction to Linear Regression (RES-013), Causality and Identification (RES-015).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Control Variables and Confounding: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Control Variables and Confounding — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Control Variables and Confounding: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Control variables</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start"> are used to…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Control variable</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">s are used to</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">block confoundin</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">g paths, not to</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">include every…</text>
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
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">| Item | Value |</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">| --- | ---: | |…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| Item | Value</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| | --- | ---:</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| | Sample size</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">n | 72 | | Mean</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">/ standard…</text>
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
  <figcaption>Figure 3: Control Variables and Confounding — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Control Variables and Confounding: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Control Variables and Confounding: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Observational design cannot</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">prove causation: when units</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">cannot be assigned at</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">random, the groups differ…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A hypothetical 72-month</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">sample: fund monthly excess</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">return y, a standardized</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">investor-sentiment index x…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 4: Control Variables and Confounding — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Control Variables and Confounding: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Control Variables and Confounding: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Control variables</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">are used to block…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Observational design</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">cannot prove…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A hypothetical 72-month sample:</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">fund monthly excess return y, a…</text>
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
  <figcaption>Figure 5: Control Variables and Confounding — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. How does a control differ from a confounder?
2. Why does controlling a mediator change the target effect?
3. What if z is a collider and is controlled?
4. In 100 words, state the core metric in "Control Variables and Confounding", including its denominator and unit.
5. Write "control variables" and "confounding" as observable variables and name the time gap between them.
6. Find one rule change in "omitted variable bias" and explain how it changes sample coverage.
7. In "Control Variables and Confounding": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Control Variables and Confounding": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Control Variables and Confounding": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "control variables".
11. **Source check.** Return to source [1], Introductory Statistics 2e, 1.2 Data, Sampling, and Variation in Data and Sampling, and locate one checkable fact about "control variables" used in "Control Variables and Confounding". Record its publication date and definition; if the figure were later revised, identify which conclusion in the article would need rewriting.
12. **Source check (advanced).** In "Control Variables and Confounding", which claim does registered core source [1] ("Introductory Statistics 2e, 1.2 Data, Sampling, and Variation in Data and Sampling") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Introduction to Linear Regression (RES-013). Using the core concepts of "Control Variables and Confounding", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** A confounder affects both the treatment and the outcome and forms a third path that has to be blocked, in the design or in the regression; a control is a variable included for that purpose, not simply every variable that happens to be available.

**2.** A mediator lies on the causal chain from treatment to outcome, so controlling it takes away part of what belongs in the total effect; what is estimated is a direct effect rather than the total effect.

**3.** Controlling a collider opens a path that was closed and can introduce selection bias, moving the coefficient away from the target.

**12.** Reference answer: source [1] is OpenStax, "Introductory Statistics 2e, 1.2 Data, Sampling, and Variation in Data and Sampling" (https://openstax.org/books/introductory-statistics-2e/pages/1-2-data-sampling-and-variation-in-data-and-sampling, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisite: Introduction to Linear Regression (RES-013). In light of the article's core idea: Example: For example, education affects income and ability affects both, so ability is a confounder to control; controlling post-graduation occupation, a mediator, blocks part of the effect. Also state the boundary or counterexample: Example: For example, education affects income and ability affects both, so ability is a confounder to control; controlling post-graduation occupation, a mediator, blocks part of the effect. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-014-01"></div>

<div data-photo="PH-RES-014-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Confounding occurs when the effects of multiple factors on a response cannot be separated; a relationship between two variables does not mean that one causes the other. |
| [2] OpenStax | Lurking variables can cloud a study; random assignment spreads potential differences roughly equally across groups; a control group and placebo help isolate a treatment effect; an experiment can support a cause-and-effect conclusion. |
| [3] National Institute of Standards and Technology | Blocking controls nuisance factors by holding them constant or restricting them to homogeneous blocks, thereby reducing experimental error. |
| [4] World Bank | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] NIST | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] OECD | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, New Zealand to Afghanistan (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, Italian Cooperation to Ethiopia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, AUSAID to Cambodia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, WFP to Laos (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Illowsky, Barbara, and Susan Dean. *Introductory Statistics 2e*, “1.2 Data, Sampling, and Variation in Data and Sampling.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/1-2-data-sampling-and-variation-in-data-and-sampling> (accessed 2026-10-30)
2. Illowsky, Barbara, and Susan Dean. *Introductory Statistics 2e*, “1.4 Experimental Design and Ethics.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/1-4-experimental-design-and-ethics> (accessed 2026-10-30)
3. NIST/SEMATECH. *e-Handbook of Statistical Methods*, “5.3.3.2 Randomized block designs.” U.S. Government work (public domain). <https://www.itl.nist.gov/div898/handbook/pri/section3/pri332.htm> (accessed 2026-10-30)
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/> (accessed 2026-11-25)
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/> (accessed 2026-11-25)
6. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-11-25)
7. World Bank. *International aid disbursed to basic education, New Zealand to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.9_AFG.BAS.AID.NZL> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to basic education, Italian Cooperation to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.9_ETH.BAS.AID.ITA> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to basic education, AUSAID to Cambodia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.9_KHM.BAS.AID.USAID> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to basic education, WFP to Laos (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.9_LAO.BAS.AID.WFP> (accessed 2026-12-19)
