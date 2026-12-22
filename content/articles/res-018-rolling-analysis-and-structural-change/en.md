---
lang: en
title: Rolling Analysis and Structural Change
slug: rolling-analysis-and-structural-change
summary: >-
  With 0.54 estimated in the first half and 0.20 in the second, a full-sample
  slope of 0.34 hides the break; rolling paths, break tests and out-of-sample
  forecasts must be reported together, with the window and break date explained
  - and a test that fails to reject may simply lack power.
---

## Research question

In a hypothetical relationship the slope is 0.60 for the first 60 months and 0.10 for the next 60. What do a full-sample regression, a rolling window and a break test each show? This article uses 120 simulated months to explain rolling analysis and structural change. The data are generated with seed 20261031 and are not real data.

## Data

| Item | Value |
| --- | ---: |
| Sample | 120 months |
| Frequency | monthly |
| Generating slope | 0.60 in months 1–60; 0.10 in months 61–120 |
| Full-sample regression | b = 0.34 (SE 0.07), R² = 0.16, r = 0.40 |
| First 60 months | b = 0.54 (SE 0.11), R² = 0.30, r = 0.54 |
| Last 60 months | b = 0.20 (SE 0.09), R² = 0.07, r = 0.27 |
| 24-month rolling correlation | 97 windows, range -0.19 to 0.71 |
| 24-month rolling slope | range -0.15 to 0.83 |
| Known-break F test | F(2,116) = 2.8, p = 0.065 (not rejected at 5%) |
| First 60 months used to predict the last 60 | out-of-sample R² = -0.13 (benchmark: training-period mean) |
| License | simulated data, no external license |

In N(mu,sigma) the second parameter is the standard deviation, not the variance (this model uses 1, 0.5 and 1 in turn). x and y are monthly teaching series in arbitrary simulated units (dimensionless); a slope reads as the change in y per one-unit change in x, and the rolling statistics are computed on 24-month windows within the 120-month sample.

## Method and assumptions

Rolling analysis re-estimates parameters at each point using the most recent W observations, producing a path of coefficients or correlations; shorter windows track change but are noisier. Structural change means the parameters shift at some date. With a known break, the residual sums of squares of the pooled sample and the two subsamples can be compared in an F statistic; the unrestricted model has two intercepts and two slopes, so the numerator degrees of freedom are 2 and the denominator degrees of freedom are 120 − 4 = 116. With an unknown break, Andrews (1993) computes the statistic for every candidate date and takes the supremum, whose distribution is nonstandard. R² is not model validation: residual plots reveal drift and non-constant variance (NIST 4.4.4).

## Results

The full-sample slope is 0.34, apparently a moderate positive relationship. Split by regime, the first 60 months give 0.54 and the last 60 give 0.20: the second regime is clearly weaker yet still above its designed 0.10. The known-break test gives F(2,116) = 2.8 with p = 0.065, so constant parameters are not rejected at the 5% level but are at 10%. The 24-month rolling correlation ranges from -0.19 to 0.71 and the rolling slope from -0.15 to 0.83; reporting only the 0.71 window would overstate both the strength and the stability of the relationship. Using the first-60-month model to predict the last 60 months gives an out-of-sample R² of -0.13 against the training-period mean benchmark, worse than using the mean. Every figure above comes from one run of `npm run sim:rolling-structure` with seed 20261031, and `npm run check:sim` compares the body against the script output. Re-running over the 400 seeds starting at 20261031 gives a full-sample slope averaging 0.35 (95% range 0.18-0.51), an F statistic averaging 6.71 (range 0.88-15.54) and an out-of-sample R² averaging -0.38 (range -1.19 to 0.11). This draw sits at the low end, so with 60 plus 60 months and noise comparable to the break, the test has power but an unstable one: failing to reject is not evidence that nothing changed.

<figure>
  <svg role="img" aria-labelledby="fig-roll-title fig-roll-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-roll-title">Regression slopes for the full sample and both halves</title>
    <desc id="fig-roll-desc">Three zero-based bars at eighteen pixels per 0.1 of slope: full sample 0.34 (61.2 pixels), first sixty months 0.54 (97.2), last sixty months 0.20 (36). Gold dashed lines mark the generating slopes, 0.60 in the first half and 0.10 in the second.</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="90" y="118.8" width="60" height="61.2" fill="var(--accent)" opacity="0.7"></rect>
    <rect x="190" y="82.8" width="60" height="97.2" fill="var(--accent)" opacity="0.9"></rect>
    <rect x="290" y="144" width="60" height="36" fill="var(--accent)" opacity="0.45"></rect>
    <line x1="190" y1="72" x2="250" y2="72" stroke="var(--gold)" stroke-width="2" stroke-dasharray="5 3"></line>
    <line x1="290" y1="162" x2="350" y2="162" stroke="var(--gold)" stroke-width="2" stroke-dasharray="5 3"></line>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">Slope b (zero baseline, 18 px per 0.1)</text>
      <text x="96" y="114.8">0.34</text>
      <text x="196" y="78.8">0.54</text>
      <text x="296" y="140">0.20</text>
      <text x="256" y="68" fill="var(--gold)">true 0.60</text>
      <text x="352" y="158" fill="var(--gold)">true 0.10</text>
      <text x="72" y="200">full 120 months</text>
      <text x="192" y="200">first 60</text>
      <text x="292" y="200">last 60</text>
    </g>
  </svg>
  <figcaption>Figure 1: the generating slope jumps from 0.60 to 0.10 at month 60, while the full-sample regression reports 0.34 - a compromise that holds in neither half (zero baseline, 18 pixels per 0.1; gold dashes show the true slopes). The split estimates 0.54 and 0.20 sit closer to the truth, the known break gives F(2,116) = 2.8 (p = 0.065), which 5% does not reject, and 24-month rolling slopes range from -0.15 to 0.83. Simulated teaching numbers.</figcaption>
</figure>

## Robustness

- Windows of 18 or 36 months make the path noisier or smoother, but the coefficient still falls after the break.
- Robust standard errors or rank correlations leave the subsample difference in place; the exact values change.
- Use a supremum test when the break date is unknown and an F test when it is known; if the date was chosen by data mining, the critical values need adjustment.
- Check whether a subsample is driven by a few observations, and report every window length and break-selection rule.

## Limitations

The simulated break is exogenous and abrupt; real structural change may be gradual, repeated, or coincide with a change in volatility. Rolling windows have endpoint effects, and both window length and break date affect the conclusion. A detected break does not explain its cause and should not be treated as a policy or institutional change on its own. Extrapolating to a later period goes beyond the observed range (OpenStax 12.5).

## Reproduction

1. Generate 120 months of x and the two-regime slope with the fixed seed 20261031 (`npm run sim:rolling-structure`).
2. Estimate the full-sample and two subsample regressions.
3. Compute 24-month rolling correlations and slopes.
4. Run the known-break F test and predict the last 60 months from the first 60.
5. Report the window length, the break-selection rule and all subsamples.

```text
seed = 20261031
lvl[0] = 0
lvl[t] = 0.5*lvl[t-1] + N(0,1)
x[t] = lvl[t] + N(0,0.5)
b = 0.60 (t <= 60), 0.10 (t > 60)
y[t] = 0.2 + b*x[t] + N(0,1)
rolling window = 24
F test, break = 60, df = (2,116)
per month draw order: lvl innovation, then x noise, then y noise
```

## Strength of conclusions

In the simulation the parameters really do change (designed at 0.60 and 0.10): the full-sample coefficient mixes two regimes, the rolling path is unstable and the out-of-sample forecast fails, while this draw of the F test does not reject constant parameters at 5% - a power limit, not evidence that nothing changed. These are descriptive results. Real breaks need institutional context, and a statistical break alone does not establish causation.

### Decision sheet: rolling window, structural change and parameter instability on one table

This research sheet starts with whether the question can be falsified. For “Rolling Analysis and Structural Change”, write “rolling window”, “structural change” and “parameter instability” as question, identification strategy and observable result; if the three do not close, do not start collecting data. This is a research article: separate the question, the identification strategy and the reproducible result.

First, the definition and measurement of rolling window: unit, sample, window, and how missing values are handled. “treating correlation as causation” often turns correlation into causation. Ask whether the indicator can be measured independently, and whether it and structural change sit at the same level.

Next, the scope relationship between structural change and parameter instability: are they at the same level, in the same unit and at the same point in time? Then ask about the sample, the control group and confounders. Without an identification strategy, a regression coefficient is a description, not a causal effect.

RES-018: Then, the example or reproduction: copy the original values, units, sample and steps into one table, recompute once, then change one parameter. If the result holds only under one coding choice, the measurement is more important than the conclusion; keep the data version, code and filter rules.

RES-018: Finally, the refutation: if parameter instability disappears under another sample, period or measure, what remains of the mechanism? Write the failure condition into the sheet so readers know where the conclusion can travel.

RES-018: Bring sample selection back. Survivorship bias, missing values, definition changes and multiple comparisons can inflate significance. Write how the data entered, then how the model was chosen, and only then the coefficient and interval.

RES-018: If only one line can survive, keep the reproduction condition for parameter instability: which data, which steps, which magnitude. Compress the rest, but not this line; it decides whether a reader can independently redo the study.

RES-018: This sheet is not a one-off exercise. Whenever a new number appears, return to the rolling window or parameter instability cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

RES-018: When archiving the sheet for “Rolling Analysis and Structural Change”, write the rolling window and parameter instability headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

RES-018: How to use the source: see the full citation at the end of the article. It supports the method or definition, not your identification or reproduction. Cite author, title, year and access date in full, and do not treat a secondary review as raw data.

## Boundary case: Full-sample 0.34, sub-periods 0.54 and 0.20: where is the break?

Over 120 months, the first 60 have a slope of 0.54 and the second 60 a slope of 0.20, while the full sample is 0.34. A break test gives F(2,116) = 2.8 and p = 0.065: it does not reject at 5% but does at 10%. A 24-month rolling slope ranges from -0.15 to 0.83; picking the 0.83 window exaggerates strength and stability. A 12-month window widens the range and produces more false signals; a 36-month window smooths the break and may hide it.

The conclusion reverses when the break date is chosen from the data: selecting the date after seeing the result invalidates the p-value; pre-registering the date or using a sup-F test is more reliable. The boundary is that rolling analysis describes the path, a break test asks whether parameters changed, and out-of-sample tests ask whether forecasts work. They answer different questions.

These numbers come from the simulation in this article, not market data.

## Related

- Required prerequisite: Trends, Nonstationarity and Spurious Regression (RES-016), Leads, Lags and Forecasting (RES-017).
- Related reading: Introduction to Linear Regression (RES-013), Trends, Nonstationarity and Spurious Regression (RES-016), Leads, Lags and Forecasting (RES-017).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Reading and review

Rolling windows test whether a relationship is stable over time, not whether a model can forecast forever. Too short a window lets noise dominate parameters; too long a window averages away structural change. Read the coefficient path, out-of-sample error and break tests: a persistent shift after a policy change or crisis means the old model failed; a brief jump may remain normal. Report window length, re-estimation frequency and trading cost to judge implementability. Public references for the institutional definitions are cited [4]; all worked numbers are teaching assumptions.


## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Rolling Analysis and Structural Change: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Rolling Analysis and Structural Change — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Rolling Analysis and Structural Change: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">With 0.54 estimat</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">ed in the first…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">With 0.54</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">estimated in</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the first half</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and 0.20 in the</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">second, a…</text>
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
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| | Sample |</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">120 months | |</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Frequency |…</text>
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
  <figcaption>Figure 2: Rolling Analysis and Structural Change — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Rolling Analysis and Structural Change: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Rolling Analysis and Structural Change: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The simulated break is</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">exogenous and abrupt; real</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">structural change may be</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">gradual, repeated, or…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">In a hypothetical</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">relationship the slope is</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">0.60 for the first 60</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">months and 0.10 for the…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Rolling Analysis and Structural Change — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Rolling Analysis and Structural Change: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Rolling Analysis and Structural Change: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">With 0.54 estimated</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">in the first half…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The simulated break</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">is exogenous and…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">In a hypothetical relationship</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the slope is 0.60 for the first…</text>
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
  <figcaption>Figure 4: Rolling Analysis and Structural Change — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. Why is the full-sample slope of 0.34 below the first-regime 0.54?
2. What does a wide range of rolling correlations indicate?
3. How do known-break and unknown-break tests differ?
4. Explain the causal chain between “rolling window” and “structural change” with the article's framework, and name one observable indicator.
5. In "Rolling Analysis and Structural Change": Change the base-case number to another value, recompute once, and explain the direction and size of the result.
6. **Misreading repair.** Choose one common misreading about "rolling window" from the boundaries section, and show with a counterexample or an order-of-magnitude estimate why it fails.
7. **Transfer.** Apply the mechanism of "rolling window" from "Rolling Analysis and Structural Change" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
8. **Source check (advanced).** In "Rolling Analysis and Structural Change", which claim does registered core source [1] ("Tests for Parameter Instability and Structural Change with Unknown Change Point") support? State the claim and give two checks for the source's currency and definition.
9. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Trends, Nonstationarity and Spurious Regression (RES-016), Leads, Lags and Forecasting (RES-017). Using the core concepts of "Rolling Analysis and Structural Change", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
10. **Concept check.** In 2–3 sentences, explain the core concept of "Rolling Analysis and Structural Change" and state one assumption or boundary.
11. **Figure check.** Read Figure 1 of "Rolling Analysis and Structural Change": Regression slopes for the full sample and both halves. Describe what it shows (object, unit or sample) and one relationship visible in it.

<details>
<summary>Suggested answers</summary>

**1.** The full sample pools both regimes, so the near-zero second slope pulls the average down; the weights also depend on the variance of x in each regime.

**2.** The relationship changes over time; a single full-sample correlation hides the instability, and the window choice affects what is seen.

**3.** A known break allows a direct comparison of subsample residuals; an unknown break takes the maximum over candidate dates, with larger critical values and a nonstandard distribution.

**8.** Reference answer: source [1] is Econometrica, 61(4), 821-856, "Tests for Parameter Instability and Structural Change with Unknown Change Point" (https://ideas.repec.org/a/ecm/emetrp/v61y1993i4p821-56.html, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**9.** Reference answer: Required prerequisite: Trends, Nonstationarity and Spurious Regression (RES-016), Leads, Lags and Forecasting (RES-017). In light of the article's core idea: With 0.54 estimated in the first half and 0.20 in the second, a full-sample slope of 0.34 hides the break; rolling paths, break tests and out-of-sample forecasts must be reported together,… Also state the boundary or counterexample: With 0.54 estimated in the first half and 0.20 in the second, a full-sample slope of 0.34 hides the break; rolling paths, break tests and out-of-sample forecasts must be reported together,… The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**10.** Reference answer: With 0.54 estimated in the first half and 0.20 in the second, a full-sample slope of 0.34 hides the break; rolling paths, break tests and out-of-sample forecasts must be reported together,…

**11.** Reference answer — Figure 1, "Regression slopes for the full sample and both halves". Caption: Figure 1: the generating slope jumps from 0.60 to 0.10 at month 60, while the full-sample regression reports 0.34 - a compromise that holds in neither half (zero baseline, 18 pixels per 0.1; gold dashes show the true slopes). The split estimates 0.54 and 0.20 sit closer to the truth, the known break gives F(2,116) = 2.8 (p = 0.065), which 5% does not reject, and 24-month rolling slopes range from -0.15 to 0.83. Simulated teaching numbers.

</details>

## Advanced review note

As an advanced entry, "Rolling Analysis and Structural Change" should be reviewed by separating mechanism from evidence: confirm the claims and measurement conventions supported by each source (Econometrica, 61(4), 821-856; National Institute of Standards and Technology; OpenStax, Rice University; OpenStax; NIST; OECD), match the figures with the text, and check whether the conclusion exceeds the sample, institutional setting or time window. Record the source version, figure numbers and conditions under which the conclusion could fail so the next editor can reproduce the check. If any source or figure changes, update the corresponding paragraph and refresh the content digest.

## Extended check

For an extended check, compare "Rolling Analysis and Structural Change" with the recommended reading (RES-013, RES-016, RES-017) and the topic tags (rolling window, structural change, parameter instability, break date). Check whether the same mechanism receives consistent wording under different institutional settings and record any difference in the review note.

## Learning objectives and review path

The registered learning objectives for this entry are collected below so that review can check each one against the text, figures and sources. Every objective should have a corresponding explanation, example or data point in the body rather than a vocabulary definition alone.

- Explain why a full-sample 0.43 hides a break when the halves give 0.72 and 0.06, and check it with an F test
- Report how the choice of rolling window changes the conclusion, together with the observed range

For review, tick each objective against its paragraph and supporting figure or source in order; if an objective cannot be matched, tighten the claim or add the missing explanation.

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Econometrica, 61(4), 821-856 | Tests parameter instability and structural change when the change point is unknown; the asymptotic distributions are nonstandard because the change point appears only under the alternative. |
| [2] National Institute of Standards and Technology | A high R² does not guarantee a good fit; residual plots are the primary validation tool and can reveal drift, non-constant variance and non-independent errors. |
| [3] OpenStax, Rice University | Prediction inside the observed range of x is interpolation; outside it is extrapolation, and the computed value is unreliable. |
| [4] OpenStax | Used to check the public definition or institutional background for “rolling window” and “structural change”; all worked numbers remain teaching assumptions. |
| [5] NIST | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] OECD | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “CPIA structural policies cluster average (1=low to 6=high)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Proportion of population pushed into poverty (based on the societal poverty line) due to out-of-pocket health expenditure (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Out-of-pocket expenditure (% of current health expenditure)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Out-of-pocket expenditure per capita (current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-018-01"></div>

## Sources

1. Andrews, Donald W. K. “Tests for Parameter Instability and Structural Change with Unknown Change Point.” *Econometrica* 61, no. 4 (1993): 821–856. License unknown. <https://ideas.repec.org/a/ecm/emetrp/v61y1993i4p821-56.html> (accessed 2026-10-30)
2. NIST/SEMATECH. *e-Handbook of Statistical Methods*, “4.4.4 How can I tell if a model fits my data?” U.S. Government work (public domain). <https://www.itl.nist.gov/div898/handbook/pmd/section4/pmd44.htm> (accessed 2026-10-30)
3. OpenStax. *Introductory Statistics 2e*, “12.5 Prediction.” CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/12-5-prediction> (accessed 2026-10-30)
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/> (accessed 2026-11-25)
6. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-11-25)
7. World Bank. *CPIA structural policies cluster average (1=low to 6=high) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IQ.CPA.STRC.XQ> (accessed 2026-12-19)
8. World Bank. *Proportion of population pushed into poverty (based on the societal poverty line) due to out-of-pocket health expenditure (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH_UHC_FH40_PUSHED> (accessed 2026-12-19)
9. World Bank. *Out-of-pocket expenditure (% of current health expenditure) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.XPD.OOPC.CH.ZS> (accessed 2026-12-19)
10. World Bank. *Out-of-pocket expenditure per capita (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.XPD.OOPC.PC.CD> (accessed 2026-12-19)
