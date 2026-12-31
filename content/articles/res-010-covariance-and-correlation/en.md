---
lang: en
title: Covariance and Correlation
slug: covariance-and-correlation
summary: >-
  Covariance and correlation describe linear co-movement. They do not identify
  causation and cannot replace checks on samples, timing and outliers.
---

## Research question

What does it mean for two variables to move together? If unemployment rises while inflation falls, does unemployment cause the change in inflation? This article defines covariance and correlation, explains what they can and cannot answer, and demonstrates the calculation with a small sample. The conclusion is descriptive only; it is not a causal or forecasting claim.

## Data

Five observations (purely illustrative, not a real statistical series):

| Observation | x | y |
| ---: | ---: | ---: |
| 1 | 1 | 2 |
| 2 | 2 | 4 |
| 3 | 3 | 5 |
| 4 | 4 | 4 |
| 5 | 5 | 5 |

Requirements: x and y must be aligned on the same observation unit; there are no missing values; the sample is tiny. For a time series, first confirm frequency, common period, seasonal adjustment and revision vintage; never pair series with different definitions.

A scatter plot is used to inspect the relationship between two variables and to check shape and outliers before computing a regression or a correlation, the step OpenStax recommends [2].

## Method and formulas

The sample covariance measures whether two variables deviate from their means in the same direction:

<div class="formula" role="math" aria-label="Sample covariance equals the sum of cross-products of deviations divided by n minus one">cov(x, y) = Σ[(x_i - x̄)(y_i - ȳ)] / (n - 1)</div>

The sample standard deviation is:

<div class="formula" role="math" aria-label="Sample standard deviation equals the square root of the sample variance">s_x = √[Σ (x_i - x̄)² / (n - 1)]</div>

Covariance carries the product of the two variables’ units (for example “percentage points × percentage points”), so its magnitude depends on scale and is hard to compare across pairs; the correlation coefficient standardizes covariance and removes units:

<div class="formula" role="math" aria-label="Correlation equals covariance divided by the product of the two standard deviations">r = cov(x, y) / (s_x × s_y)</div>

`r` ranges from -1 to 1. Its sign gives the linear direction, and its absolute value gives the strength of linear association. `r = 0` means no linear association; it does not mean the variables are independent. Using `n - 1` or `n` changes covariance and standard deviations (in this article's worked example, covariance moves from 1.5 to 1.2 and the standard deviations scale the same way) but not the correlation: both routes give `r = 0.7746` because numerator and denominator scale together; the denominator used must still be reported. That invariance is recomputed here from the article's own worked example, not quoted from an external source.

The correlation coefficient r measures the strength and direction of the linear relationship between x and y, and the null hypothesis tested is that the population correlation is zero — the OpenStax framing [1].

## Results

The means are `x̄ = 3` and `ȳ = 4`. The deviations and cross-products are:

| x | y | x - x̄ | y - ȳ | Product |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 2 | -2 | -2 | 4 |
| 2 | 4 | -1 | 0 | 0 |
| 3 | 5 | 0 | 1 | 0 |
| 4 | 4 | 1 | 0 | 0 |
| 5 | 5 | 2 | 1 | 2 |
| Sum |  | 0 | 0 | 6 |

Therefore:

- sample covariance `cov = 6 / 4 = 1.5`;
- `s_x = √(10 / 4) ≈ 1.5811`;
- `s_y = √(6 / 4) ≈ 1.2247`;
- correlation `r = 1.5 / (1.5811 × 1.2247) ≈ 0.7746`.

In this five-observation sample, x and y have a positive linear association of moderate-to-high strength. The number is not a reliable estimate of a population correlation, and it does not show that changes in x cause changes in y.

<figure>
  <svg role="img" aria-labelledby="fig-corr-title-en fig-corr-desc-en" viewBox="0 0 420 260" width="100%">
    <title id="fig-corr-title-en">Scatter plot of five observations</title>
      <desc id="fig-corr-desc-en">The horizontal axis is the observation index 0 to 5 at 60 pixels per unit; the vertical axis is value 1 to 5 at 32 pixels per unit, with dashed gridlines labelled 2 to 5 at the left. The five points are (1,2), (2,4), (3,5), (4,4) and (5,5), rising left to right to show a positive linear association; with only five observations the figure is for demonstration and cannot support inference.</desc>
    <g stroke="var(--border)" stroke-width="1">
      <line x1="60" y1="210" x2="380" y2="210"></line>
      <line x1="60" y1="40" x2="60" y2="210"></line>
      <line x1="60" y1="146" x2="380" y2="146" stroke-dasharray="3 4"></line>
      <line x1="60" y1="114" x2="380" y2="114" stroke-dasharray="3 4"></line>
      <line x1="60" y1="82" x2="380" y2="82" stroke-dasharray="3 4"></line>
      <line x1="60" y1="50" x2="380" y2="50" stroke-dasharray="3 4"></line>
      <line x1="120" y1="40" x2="120" y2="210" stroke-dasharray="3 4"></line>
      <line x1="180" y1="40" x2="180" y2="210" stroke-dasharray="3 4"></line>
      <line x1="240" y1="40" x2="240" y2="210" stroke-dasharray="3 4"></line>
      <line x1="300" y1="40" x2="300" y2="210" stroke-dasharray="3 4"></line>
      <line x1="360" y1="40" x2="360" y2="210" stroke-dasharray="3 4"></line>
    </g>
    <g fill="var(--accent)">
      <circle cx="120" cy="146" r="5"></circle>
      <circle cx="180" cy="82" r="5"></circle>
      <circle cx="240" cy="50" r="5"></circle>
      <circle cx="300" cy="82" r="5"></circle>
      <circle cx="360" cy="50" r="5"></circle>
    </g>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="56" y="225">0</text>
      <text x="116" y="225">1</text>
      <text x="176" y="225">2</text>
      <text x="236" y="225">3</text>
      <text x="296" y="225">4</text>
      <text x="356" y="225">5</text>
      <text x="40" y="182">1</text>
      <text x="40" y="150">2</text>
      <text x="40" y="118">3</text>
      <text x="40" y="86">4</text>
      <text x="40" y="54">5</text>
      <text x="170" y="245">x (observation index)</text>
      <text x="14" y="55">y</text>
    </g>
  </svg>
  <figcaption>Figure 1: scatter plot of the five-observation sample; sample covariance 1.5 and correlation about 0.77. The points are a teaching example, useful for direction and shape but not for population inference or causal conclusions.</figcaption>
</figure>

The sample covariance is the sum of cross-products of deviations divided by n−1; the `cov = 6 / 4` line in this article is that formula with the teaching numbers substituted (NIST/SEMATECH handbook) [3].

## Robustness and failure conditions

- **Small samples.** Five points can be changed by one observation; do not estimate a population relationship from them. Rolling time-series correlations should report the window and the number of valid pairs; this site’s formal charts will not display a coefficient with fewer than 12 valid pairs.
- **Outliers.** A single extreme value can move covariance and correlation substantially; inspect the raw series and measurement definitions instead of deleting points automatically.
- **Nonlinearity.** `r` measures linear association only. A clear U-shaped relationship can produce a coefficient near zero even when the variables are not independent.
- **Restricted range.** Observing only a narrow interval can lower the correlation and does not justify extrapolation.
- **Common sample and frequency.** Both series need the same period and frequency; mismatched frequencies, missing values and revisions can create false pairs.
- **Trends and spurious correlation.** Two series that both rise over time can correlate strongly without a direct mechanism; detrend, difference or use an explicit research design.
- **Selection and confounding.** How observations enter the sample and which variables are omitted and whether a common cause exists can change the interpretation.
- **Multiple attempts.** Trying many periods, transformations and indicators and reporting only the strongest result overstates the evidence.

## Limitations

The sample has only five observations and is constructed for teaching; there is no sampling design, population inference or control for confounding. Correlation analysis does not establish causal direction, predict the future or show stability. A real study needs documented data sources, sample period, frequency, missing-data rules and a research design, with alternative specifications and failed checks reported.

## Reproduction

1. Align observations and units; inspect missing values and outliers.
2. Compute means, deviations and cross-products.
3. Choose `n - 1` or `n` as the denominator and state it.
4. Compute covariance, both standard deviations and the correlation.
5. Plot the data and inspect nonlinearity, outliers and range.
6. Report sample size, valid pairs, period and transformations; do not report only `r`.

Pseudocode:

```text
mx = mean(x)
my = mean(y)
cov = sum((x[i] - mx) * (y[i] - my)) / (n - 1)
r = cov / (sd(x, n - 1) * sd(y, n - 1))
```

## Strength of conclusions

The defensible statement is: in these five teaching observations, x and y have a positive linear association (`r ≈ 0.7746`). Population correlation, causation, predictive power and statistical significance are not supported. A significance test requires its own assumptions and cannot repair a weak sample design or identification problem.

### Decision sheet: covariance, correlation coefficient and scatter plot on one table

This research sheet starts with whether the question can be falsified. For “Covariance and Correlation”, write “covariance”, “correlation coefficient” and “scatter plot” as question, identification strategy and observable result; if the three do not close, do not start collecting data. This is a research article: separate the question, the identification strategy and the reproducible result.

First, the definition and measurement of covariance: unit, sample, window, and how missing values are handled. “treating correlation as causation” often turns correlation into causation. Ask whether the indicator can be measured independently, and whether it and correlation coefficient sit at the same level.

Next, the scope relationship between correlation coefficient and scatter plot: are they at the same level, in the same unit and at the same point in time? Then ask about the sample, the control group and confounders. Without an identification strategy, a regression coefficient is a description, not a causal effect.

RES-010: Then, the example or reproduction: copy the original values, units, sample and steps into one table, recompute once, then change one parameter. If the result holds only under one coding choice, the measurement is more important than the conclusion; keep the data version, code and filter rules.

RES-010: Finally, the refutation: if scatter plot disappears under another sample, period or measure, what remains of the mechanism? Write the failure condition into the sheet so readers know where the conclusion can travel.

RES-010: Bring sample selection back. Survivorship bias, missing values, definition changes and multiple comparisons can inflate significance. Write how the data entered, then how the model was chosen, and only then the coefficient and interval.

RES-010: If only one line can survive, keep the reproduction condition for scatter plot: which data, which steps, which magnitude. Compress the rest, but not this line; it decides whether a reader can independently redo the study.

RES-010: This sheet is not a one-off exercise. Whenever a new number appears, return to the covariance or scatter plot cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

RES-010: When archiving the sheet for “Covariance and Correlation”, write the covariance and scatter plot headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

RES-010: How to use the source: see the full citation at the end of the article. It supports the method or definition, not your identification or reproduction. Cite author, title, year and access date in full, and do not treat a secondary review as raw data.

## Related

- Continue with: Tail Correlation and Copula: Why Correlation Jumps in Crisis (RES-037), Probability Distributions, Expectation and Variance: Case Study on "Random Variables" and "Distributions" (RES-052).
- Required prerequisite: Probability Distributions, Expectation and Variance (RES-009).
- Related reading: Data Units and Statistical Definitions (RES-001), Probability Distributions, Expectation and Variance (RES-009), Introduction to Linear Regression (RES-013).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Covariance and Correlation: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Covariance and Correlation — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Covariance and Correlation: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Covariance and</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">correlation…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Covariance and</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">correlation</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">describe linear</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">co-movement.</text>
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
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Five observations</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start"> (purely illustra…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Five observation</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">s (purely</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">illustrative,</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">not a real</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">statistical…</text>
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
  <figcaption>Figure 2: Covariance and Correlation — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Covariance and Correlation: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Covariance and Correlation: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Small samples.</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">What does it mean for two</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">variables to move together?</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Covariance and Correlation — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Covariance and Correlation: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Covariance and Correlation: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Covariance and</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">correlation describe…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Small samples.</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">What does it mean for two</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">variables to move together?…</text>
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
  <figcaption>Figure 4: Covariance and Correlation — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Degenerate case.** If all y values are identical, what is the covariance? Can the correlation be calculated?
2. **Nonlinearity.** Let x = -2, -1, 0, 1, 2 and y = x². y clearly depends on x; what is the correlation approximately, and what does that show?
3. **Causal judgment.** Ice-cream sales and drowning deaths are positively correlated. Does ice cream cause drowning? What alternatives should be considered?
4. In 100 words, state the core metric in "Covariance and Correlation", including its denominator and unit.
5. Write "covariance" and "correlation coefficient" as observable variables and name the time gap between them.
6. Find one rule change in "scatter plot" and explain how it changes sample coverage.
7. In "Covariance and Correlation": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Covariance and Correlation": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Covariance and Correlation": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. In "Covariance and Correlation": **Figure reading.** Examine Figure 1, "the figure": explain in your own words what the two compared items or variables mean, and identify the detail most likely to be misread as causation.
11. **Three-sentence explanation.** Explain the central conclusion of "Covariance and Correlation" to a reader with no background in no more than three sentences. Include one limitation and avoid undefined jargon.
12. **Source check (advanced).** In "Covariance and Correlation", which claim does registered core source [1] ("Introductory Statistics 2e, 12.4 Testing the Significance of the Correlation Coefficient") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Probability Distributions, Expectation and Variance (RES-009). Using the core concepts of "Covariance and Correlation", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** All y are equal, so `y_i - ȳ = 0` and covariance is zero; `s_y = 0`, so the correlation denominator is zero and `r` is undefined. Report “not computable,” not zero.

**2.** With mean x = 0 and mean y = 2, the cross-products sum to zero, so covariance and correlation are both zero. y is completely determined by x, yet the linear correlation is zero; always inspect the scatter plot and nonlinearity.

**3.** No. Common explanations include weather or season, more people near water, sample selection and reporting bias. Correlation alone cannot distinguish these mechanisms; additional identification is needed.

**12.** Reference answer: source [1] is OpenStax, "Introductory Statistics 2e, 12.4 Testing the Significance of the Correlation Coefficient" (https://openstax.org/books/introductory-statistics-2e/pages/12-4-testing-the-significance-of-the-correlation-coefficient, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisite: Probability Distributions, Expectation and Variance (RES-009). In light of the article's core idea: Covariance and correlation describe linear co-movement.  Also state the boundary or counterexample: Covariance and correlation describe linear co-movement.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-010-01"></div>

<div data-photo="PH-RES-010-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | The correlation coefficient r measures the strength and direction of the linear relationship between x and y; the null hypothesis is a zero population correlation. |
| [2] OpenStax | Scatter plots display the relationship between two variables and help inspect shape and outliers before regression or correlation. |
| [3] National Institute of Standards and Technology | The sample covariance is the sum of cross-products of deviations divided by n−1. |
| [4] World Bank | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] NIST | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] OECD | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Statistical performance indicators (SPI): Pillar 3 data products score (scale 0-100)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, UNICEF to Cambodia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, UNICEF to Laos (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid to basic education executed by UNICEF in Madagascar (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, UNICEF to Malawi (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Illowsky, Barbara, and Susan Dean. *Introductory Statistics 2e*, “12.4 Testing the Significance of the Correlation Coefficient.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/12-4-testing-the-significance-of-the-correlation-coefficient> (accessed 2026-10-30)
2. Illowsky, Barbara, and Susan Dean. *Introductory Statistics 2e*, “12.2 Scatter Plots.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/12-2-scatter-plots> (accessed 2026-10-30)
3. NIST/SEMATECH. *e-Handbook of Statistical Methods*, “6.5.4.1 Mean Vector and Covariance Matrix.” <https://www.itl.nist.gov/div898/handbook/pmc/section5/pmc541.htm> (accessed 2026-10-30)
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/> (accessed 2026-11-25)
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/> (accessed 2026-11-25)
6. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-11-25)
7. World Bank. *Statistical performance indicators (SPI): Pillar 3 data products score (scale 0-100) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IQ.SPI.PIL3> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to basic education, UNICEF to Cambodia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.8_KHM.BAS.AID.UNICEF> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to basic education, UNICEF to Laos (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.8_LAO.BAS.AID.UNICEF> (accessed 2026-12-19)
10. World Bank. *International aid to basic education executed by UNICEF in Madagascar (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.8_MDG.BAS.AID.UNICEF> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to basic education, UNICEF to Malawi (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.8_MWI.BAS.AID.UNICEF> (accessed 2026-12-19)
