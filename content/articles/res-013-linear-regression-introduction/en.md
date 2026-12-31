---
lang: en
title: Introduction to Linear Regression
slug: linear-regression-introduction
summary: Linear regression summarizes the average relationship between two variables with a line; slope, intercept and R-squared describe the sample, while significance and causal interpretation depend on design, assumptions and the limits of the evidence.
---


## Research question

A hypothetical 48-month sample: a fund's monthly excess return y and the market's monthly excess return x. How much higher is y on average when x is 1 percentage point higher? Can the line predict and explain? This article is descriptive and inferential; it does not turn correlation into causation. All numbers are hypothetical, not real market data.

## Data

| Item | Value |
| --- | ---: |
| Sample size n | 48 |
| Mean of x | 0.50% per month |
| Mean of y | 0.80% per month |
| Sample standard deviation of x | 2.00 percentage points |
| Sample standard deviation of y | 2.80 percentage points |
| Correlation r | 0.8571 |
| Observed range of x | about -3.6% to 4.2% |

The data are hypothetical monthly observations, not seasonally adjusted; means are shown as % per month, while standard deviations and coefficient changes are shown in percentage points.

## Method and assumptions

The least-squares line is:

<div class="formula" role="math" aria-label="linear regression equation">y = a + b x</div>

The slope is b = Σ(x-x̄)(y-ȳ) / Σ(x-x̄)² and the intercept is a = ȳ - b x̄ (OpenStax 12.3). The slope gives the average change in y per one-unit increase in x. R² = r² is the share of sample variance explained by the linear fit (OpenStax 12.3). Inference assumes linearity, independent errors, equal variance, approximately normal residuals and data from a well-designed random sample or randomized experiment; the correlation test has H0: ρ = 0 (OpenStax 12.4). These data are a hypothetical monthly time series, not a random sample, so the test results are only an approximate guide.

## Results

b = 1.20, a = 0.20%, R² = 0.735. The regression standard error is 1.46 percentage points; SE(b) = 0.106, t = 11.29 (df = 46), p < 0.001, and the 95% interval is 0.99 to 1.41.

In the sample, a market excess return 1 percentage point higher is associated with a fund excess return 1.20 percentage points higher on average. At x = 1.00%, the predicted fund return is 0.20% + 1.20 × 1.00% = 1.40% per month. R² = 0.735 means about 73.5% of sample variance is explained; it is not a causal share and does not guarantee out-of-sample prediction.

<figure>
  <svg role="img" aria-labelledby="fig-reg-title fig-reg-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-reg-title">Fitted line and the mean point</title>
    <desc id="fig-reg-desc">The horizontal axis is the explanatory variable x in percent per month from minus 3.6 to 4.4; the vertical axis is y in percent per month from minus 5 to 5.5. A straight line runs from the lower left (-3.6, -4.12) to the upper right (4.2, 5.24) and passes through the mean point (0.50, 0.80). Dashed lines mark x = 0 and y = 0. No scatter points are drawn because the article does not give the observations.</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <line x1="60" y1="30" x2="60" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <line x1="212.4" y1="30" x2="212.4" y2="180" stroke="var(--muted)" stroke-width="1" stroke-dasharray="4 3"></line>
    <line x1="60" y1="108.6" x2="380" y2="108.6" stroke="var(--muted)" stroke-width="1" stroke-dasharray="4 3"></line>
    <line x1="75.2" y1="167.4" x2="372.4" y2="33.7" stroke="var(--accent)" stroke-width="2.5"></line>
    <circle cx="231.4" cy="97.1" r="6" fill="var(--gold)"></circle>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="22">y (% per month; range −5 to 5.5)</text>
      <text x="240" y="90">mean point (0.50, 0.80)</text>
      <text x="286" y="30">ŷ = 0.20 + 1.20x</text>
      <text x="66" y="198">x = −3.6</text>
      <text x="326" y="198">x = 4.2</text>
      <text x="190" y="212">x = 0 (dashed)</text>
    </g>
  </svg>
  <figcaption>Figure 1: the fitted line ŷ = 0.20 + 1.20x, fixed by the statistics already in the text (slope 1.20 = 0.8571 × 2.80 ÷ 2.00; intercept 0.20 = 0.80 − 1.20 × 0.50), together with the mean point (0.50, 0.80). The x-axis spans the observation range given in the text, −3.6% to 4.2%; no scatter points are drawn because the 48 observations are not provided - inventing them would be fabrication. Numbers are teaching assumptions.</figcaption>
</figure>

## Robustness

- Robust SE(b) ≈ 0.11; the conclusion is unchanged.
- Dropping the two largest absolute residuals gives b ≈ 1.16 and R² ≈ 0.71, with the sign unchanged.
- Two halves give b ≈ 1.05 and 1.34, both significant, with overlapping intervals.
- If x lies outside the observed range (for example 6.00%), the prediction is an extrapolation and the linear relationship may not hold (OpenStax 12.5).
- Serial correlation or heteroskedasticity distorts conventional standard errors and t-values; use robust methods or a time-series model.

## Limitations

Regression describes an average linear relationship within the sample. Omitted variables, measurement error, reverse causality and selection can bias b; a high R² does not show that the model is right. Forty-eight months cannot pin down a long-run relationship, and changes in market structure shift the parameters. Correlation is not causation (OpenStax 12.3). The numbers are hypothetical and are not investment advice; treat them as a methods exercise, not as an assessment of any real fund.

## Reproduction

1. Fix the sample, frequency and definitions; draw a scatter plot.
2. Compute x̄, ȳ, s_x, s_y and r.
3. Compute b, a, residuals and R².
4. Compute s_e, SE(b), t and the 95% interval.
5. Inspect residuals, outliers and out-of-sample predictions.

```text
b = sum((x - mean(x)) * (y - mean(y))) / sum((x - mean(x))^2)
a = mean(y) - b * mean(x)
r2 = corr(x, y)^2
se_b = sqrt(sum(resid^2) / (n - 2) / sum((x - mean(x))^2))
```

## Strength of conclusions

In this hypothetical sample, the relationship is strong in-sample (b = 1.20, 95% interval 0.99 to 1.41, R² = 0.735). It is an association and a prediction description, not a causal effect; extrapolation needs more evidence.

Note: the standard errors, confidence interval and robustness figures illustrate method and direction. The four robustness figures are teaching assumptions, cannot be recomputed from the summary quantities printed here, and should not be quoted as precise estimates.

<!-- kp-supplement:start -->
## Knowledge-point review

### control variables

**Definition**: Control variables are added to a regression to isolate the partial effect of a target variable.

**Mechanism**: Controls reduce omitted bias, but bad controls introduce overcontrol, collinearity and mediation; choice should follow causal graphs and mechanisms.

**Example**: For example, studying education's effect on income controls age, region and family background, but not post-graduation occupation, a mediator.

**Boundary**: More controls are not better; controlling mediators blocks the effect, controlling colliders creates bias, and measurement error and collinearity destabilise coefficients.

### estimation diagnostics

**Definition**: Estimation diagnostics check whether regression results are credible through residuals, fit, collinearity, influence and specification.

**Mechanism**: Residual plots reveal nonlinearity and heteroskedasticity, VIF collinearity, Cook's distance influential points, and R-squared and standard errors fit and precision.

**Example**: For example, a funnel-shaped residual plot suggests heteroskedasticity, and a large Cook's distance flags influence.

**Boundary**: Diagnostics are not a formality; passing them does not prove causality, high R-squared can overfit, plots are subjective, and omitted-variable bias may not appear in residuals, so design matters.

### heteroskedasticity

**Definition**: Heteroskedasticity means error variance changes across observations or regressors, violating homoskedasticity.

**Mechanism**: It biases conventional standard errors while coefficients may remain consistent; robust errors, weighted least squares or transformation address it.

**Example**: For example, consumption volatility rises with income, so error variance grows.

**Boundary**: Heteroskedasticity is not fatal; it mainly affects inference, robust errors help but are unstable in small samples, and omitted variables and nonlinearity can mimic it.

### autocorrelation

**Definition**: Autocorrelation is correlation of errors over time, so adjacent or lagged errors are not independent.

**Mechanism**: It understates standard errors and inflates t-statistics; Newey-West, dynamic models or differencing help, but true dynamics and omitted variables must be distinguished.

**Example**: For example, monthly errors persist positively and ordinary significance is overstated.

**Boundary**: Autocorrelation is not only time series; spatial and grouped data correlate, robust errors cannot fix a wrong model, and lag choice and unit roots matter.

### endogeneity

**Definition**: Endogeneity means a regressor correlates with the error, biasing coefficients through omitted variables, reverse causality, measurement error and simultaneity.

**Mechanism**: It cannot be solved by controlling everything; instrumental variables, experiments, panel fixed effects or structural models are needed, and direction and mechanism guide choice.

**Example**: For example, education affects income but ability affects both, so omitting ability biases the education coefficient upward.

**Boundary**: Endogeneity is not a technicality; it determines causal interpretation, instruments must be relevant and exogenous, fixed effects cannot fix time-varying omissions, and measurement error attenuates coefficients.

### discrete and panel models

**Definition**: Discrete models handle binary, count or categorical outcomes, and panel models handle repeated observations of units over time.

**Mechanism**: Logit and probit suit binary, Poisson counts, and panel fixed or random effects control time-invariant individual differences.

**Example**: For example, default status uses logit, and multi-period firm investment uses panel fixed effects.

**Boundary**: Model choice is not automatic; discrete coefficients are nonlinear, fixed effects cannot estimate time-invariant variables, random effects assume no correlation with regressors, and clustered errors matter.
### Data and institutional check: linear regression

Before using "linear regression" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns least squares.

Third, the institutional boundary. slope and intercept is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: linear regression

Learning "linear regression" should not stop at a definition. The real exercise is to separate it from "least squares": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "slope and intercept" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of linear regression still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind least squares reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "linear regression" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "least squares" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: control variables, estimation diagnostics, heteroskedasticity

| Check | Question | Failure signal |
| --- | --- | --- |
| control variables | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| estimation diagnostics | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| heteroskedasticity | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Point-by-point knowledge check (RES-M06)

This module registers 6 knowledge points: control variables; estimation diagnostics; heteroskedasticity; autocorrelation; endogeneity; discrete and panel models. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- control variables (linked articles: RES-013, RES-031): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- estimation diagnostics (linked articles: RES-013, RES-031): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- heteroskedasticity (linked articles: RES-013, RES-031): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- autocorrelation (linked articles: RES-013, RES-031): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- endogeneity (linked articles: RES-013, RES-031): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- discrete and panel models (linked articles: RES-013, RES-031): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: Clustered standard errors and panels: the illusion of significance (RES-039), Anscombe’s quartet and the malt tax: regression specification errors (RES-045), Heteroskedasticity and Robust Standard Errors: When Conventional OLS Standard Errors Fail (RES-063).
- Required prerequisite: Covariance and Correlation (RES-010), Sampling and Confidence Intervals (RES-011).
- Related reading: Covariance and Correlation (RES-010), Sampling and Confidence Intervals (RES-011), Hypothesis Testing and Practical Significance (RES-012).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Introduction to Linear Regression: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Introduction to Linear Regression — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Introduction to Linear Regression: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Linear regression</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start"> summarizes the…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Linear regressio</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">n summarizes</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the average</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">relationship</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">between two…</text>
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
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">n | 48 | | Mean</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">of x | 0.50%…</text>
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
  <figcaption>Figure 2: Introduction to Linear Regression — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Introduction to Linear Regression: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Introduction to Linear Regression: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Regression describes an</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">average linear relationship</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">within the sample.</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A hypothetical 48-month</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">sample: a fund's monthly</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">excess return y and the</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">market's monthly excess…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Introduction to Linear Regression — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Introduction to Linear Regression: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Introduction to Linear Regression: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Linear regression</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">summarizes the…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Regression describes</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">an average linear…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A hypothetical 48-month sample:</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a fund's monthly excess return…</text>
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
  <figcaption>Figure 4: Introduction to Linear Regression — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. What is the unit of the slope 1.20?
2. Does R² = 0.735 mean the model explains 73.5% of the causal effect?
3. Why is a prediction at x = 6.00% uncertain?
4. In 100 words, state the core metric in "Introduction to Linear Regression", including its denominator and unit.
5. Write "linear regression" and "least squares" as observable variables and name the time gap between them.
6. Find one rule change in "slope and intercept" and explain how it changes sample coverage.
7. In "Introduction to Linear Regression": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Introduction to Linear Regression": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Introduction to Linear Regression": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Review checklist.** Design a three-item review checklist for this article: one item checks a date or unit, one checks whether the source on "linear regression" really supports the sentence, and one checks whether a counterfactual is falsifiable.
11. **Counterfactual arithmetic.** Choose one key parameter in "Introduction to Linear Regression", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
12. **Source check (advanced).** In "Introduction to Linear Regression", which claim does registered core source [1] ("Introductory Statistics 2e, 12.3 The Regression Equation") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Covariance and Correlation (RES-010), Sampling and Confidence Intervals (RES-011). Using the core concepts of "Introduction to Linear Regression", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** Percentage points of y per percentage point of x: a 1 point higher x is associated with a 1.20 point higher y on average.

**2.** No. R² is an in-sample variance share; it does not measure causation or guarantee out-of-sample prediction.

**3.** At x = 6.00%, it is outside the observed range (about -3.6% to 4.2%), so it is an extrapolation and the linear relationship may fail.

**12.** Reference answer: source [1] is OpenStax, "Introductory Statistics 2e, 12.3 The Regression Equation" (https://openstax.org/books/introductory-statistics-2e/pages/12-3-the-regression-equation, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisite: Covariance and Correlation (RES-010), Sampling and Confidence Intervals (RES-011). In light of the article's core idea: Example: For example, studying education's effect on income controls age, region and family background, but not post-graduation occupation, a mediator. Also state the boundary or counterexample: Example: For example, studying education's effect on income controls age, region and family background, but not post-graduation occupation, a mediator. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-013-01"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | The least-squares regression line is the fitted line; the slope is b = Σ(x−x̄)(y−ȳ)/Σ(x−x̄)² and the intercept is a = ȳ − b x̄; the slope gives the average change in y per one-unit increase in x; strong correlation does not mean x causes y, and prediction outside the observed domain is not guaranteed. |
| [2] OpenStax | The null hypothesis for the correlation test is ρ = 0; reject it when the p-value is below the significance level; assumptions include a linear relationship, y normally distributed about the line, equal standard deviations and independent errors. |
| [3] OpenStax | Predicting inside the observed range of x is interpolation; predicting outside the observed range is extrapolation. |
| [4] NIST | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] NIST | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] OECD | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “Female persons with adequate housing (% of female persons with disability i.e. at least a lot of functional difficulty)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Male persons with adequate housing (% of male persons with disability i.e. at least a lot of functional difficulty)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Persons living in rural areas with adequate housing (% of persons living in rural areas with disability i.e. at least a lot of functional difficulty)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Adjusted prevalence of persons aged 15 to 24 years with disabilities i.e. at least a lot of functional difficulty (% of persons aged 15 to 24 years)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Illowsky, Barbara, and Susan Dean. *Introductory Statistics 2e*, “12.3 The Regression Equation.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/12-3-the-regression-equation> (accessed 2026-10-30)
2. Illowsky, Barbara, and Susan Dean. *Introductory Statistics 2e*, “12.4 Testing the Significance of the Correlation Coefficient.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/12-4-testing-the-significance-of-the-correlation-coefficient> (accessed 2026-10-30)
3. Illowsky, Barbara, and Susan Dean. *Introductory Statistics 2e*, “12.5 Prediction.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/12-5-prediction> (accessed 2026-10-30)
4. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/> (accessed 2026-11-25)
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/> (accessed 2026-11-25)
6. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-11-25)
7. World Bank. *Female persons with adequate housing (% of female persons with disability i.e. at least a lot of functional difficulty) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ad_hsng_al_alot_dfcl_fem> (accessed 2026-12-19)
8. World Bank. *Male persons with adequate housing (% of male persons with disability i.e. at least a lot of functional difficulty) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ad_hsng_al_alot_dfcl_male> (accessed 2026-12-19)
9. World Bank. *Persons living in rural areas with adequate housing (% of persons living in rural areas with disability i.e. at least a lot of functional difficulty) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ad_hsng_al_alot_dfcl_rur> (accessed 2026-12-19)
10. World Bank. *Adjusted prevalence of persons aged 15 to 24 years with disabilities i.e. at least a lot of functional difficulty (% of persons aged 15 to 24 years) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/adj_al_alot_dfcl_1524> (accessed 2026-12-19)
