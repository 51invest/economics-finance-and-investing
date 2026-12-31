---
lang: en
title: 'Leads, Lags and Forecasting'
slug: leads-lags-and-forecasting
summary: >-
  Cross-correlation and lagged regression can describe which series moves first,
  but transformations, windows and multiple tests all manufacture “leads”;
  forecasting skill must be judged by out-of-sample error.
---


## Research question

Does a hypothetical leading indicator lead output by three months, and can that relationship be used to forecast? This article uses 144 simulated months to demonstrate cross-correlation, lagged regression and an out-of-sample test. The data are generated with seed 20261030 and are not real data.

## Data

| Item | Value |
| --- | ---: |
| Sample | 144 months |
| Frequency | monthly |
| Generating process | c_t = 0.7c_{t-1} + N(0,1); x_t = c_{t+3} + N(0,0.8); y_t = c_t + N(0,0.8). In the notation N(μ, σ) the second parameter is the standard deviation (1 and 0.8 here), not the variance |
| r(x_t, y_{t+k}), k = 0…6 | 0.27, 0.40, 0.55, 0.76, 0.55, 0.42, 0.24 |
| Lagged regression y_{t+3} = a + b x_t | b = 0.76 (SE 0.055), t = 13.8, R² = 0.58, n = 141 |
| Fit on 105 pairs, test on 36 | out-of-sample R² = 0.54, RMSE 1.05; benchmark RMSE 1.55 |
| r(x_t, y_{t+3}) in the two halves | 0.77 and 0.76 |
| License | simulated data, no external license |

x and y are monthly teaching series in arbitrary simulated units (dimensionless). The number of usable pairs falls as the lag grows, leaving 138 pairs at the longest lag, k = 6.

## Method and assumptions

A lag plot scatters a series against itself at a fixed time displacement to check randomness and serial correlation (NIST 1.3.3.15). A cross-correlation is the correlation between x_t and y_{t+k}, where k > 0 means x moves first. Cross-correlations are computed on growth rates to avoid the common trend of level series; seven lags are compared, and the 5% significance threshold is about 0.165 with n = 141 and about 0.167 with 138 pairs. Next, y_{t+3} is regressed on x_t. A forecast claim requires stable coefficients and out-of-sample performance better than a benchmark; lead-lag tests ask whether past values improve prediction, not whether one series causes another.

## Results

The correlation peaks at 0.76 at three months and then falls, matching the constructed three-month lead. The regression gives a slope of 0.76, t = 13.8 and R² = 0.58; the slope means y is 0.76 units higher three months later for each one-unit higher x, in simulated units. Estimating on the first 105 pairs and testing on the last 36 yields an out-of-sample R² of 0.54 and RMSE of 1.05, below the benchmark RMSE of 1.55 (the training-period mean). The two half-sample correlations are 0.77 and 0.76, so both halves read the same; note that they come from one simulated path and are not evidence of stability across samples. Every figure above comes from a single run of `npm run sim:leads-lags` with seed 20261030, and `npm run check:sim` compares the body against the script output. Re-running the same model over the 400 seeds starting at 20261030 gives a three-month correlation averaging 0.742 (95% range 0.631–0.829) and an out-of-sample R² averaging 0.540 (range 0.194–0.769). The 0.76 and 0.54 reported here fall inside those ranges, so they are typical outcomes of the design rather than a hand-picked draw.

<figure>
  <svg role="img" aria-labelledby="fig-lag-title fig-lag-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-lag-title">Correlation against the forecast horizon k</title>
    <desc id="fig-lag-desc">The horizontal axis is the horizon k from zero to six and the vertical axis is the correlation on a zero baseline, eighteen pixels per 0.1. The seven values are 0.27, 0.40, 0.55, 0.76, 0.55, 0.42 and 0.24, peaking at k equals three before falling again.</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <polyline points="70,131.4 118,108 166,81 214,43.2 262,81 310,104.4 358,136.8" fill="none" stroke="var(--accent)" stroke-width="2.5"></polyline>
    <g fill="var(--gold)">
      <circle cx="70" cy="131.4" r="4.5"></circle>
      <circle cx="118" cy="108" r="4.5"></circle>
      <circle cx="166" cy="81" r="4.5"></circle>
      <circle cx="214" cy="43.2" r="5.5"></circle>
      <circle cx="262" cy="81" r="4.5"></circle>
      <circle cx="310" cy="104.4" r="4.5"></circle>
      <circle cx="358" cy="136.8" r="4.5"></circle>
    </g>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="13">r(x_t, y_{t+k}) (zero baseline, 18 px per 0.1)</text>
      <text x="232" y="28">peak at k = 3: 0.76</text>
      <text x="66" y="198">0</text>
      <text x="114" y="198">1</text>
      <text x="162" y="198">2</text>
      <text x="210" y="198">3</text>
      <text x="258" y="198">4</text>
      <text x="306" y="198">5</text>
      <text x="354" y="198">6</text>
      <text x="60" y="212" font-size="10">lagged regression y_{t+3} = a + b·x_t: b 0.76 (SE 0.055), t 13.8, R² 0.58</text>
    </g>
  </svg>
  <figcaption>Figure 1: the correlation profile across forecast horizons k = 0 to 6 months (zero baseline, 18 pixels per 0.1), peaking at 0.76 for k = 3 and then declining - consistent with the generating process x_t = c_{t+3} + noise, so x leads y by about three months. The peak marks the aligned lead, not a stronger relationship; the series are simulated for teaching.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

## Robustness

- Seven lags are compared: even with no relationship at all, the chance that at least one looks significant at the 5% level is about 1 - 0.95^7 ≈ 30%. That figure treats the seven tests as independent, and neighbouring lag correlations move together, so the true probability is smaller; either way “a significant lag” is not evidence by itself.
- Using first differences or lags of two to four months keeps the peak near three months but changes the coefficient and R².
- One 36-month out-of-sample split cannot establish stability; the model should be re-estimated on a rolling basis with all results reported. Fixing the lag range and the number of tests in advance is more credible than choosing the peak afterwards.

The methodological anchor for the lead-lag test is the 1969 Econometrica paper, which studies causal relations with econometric models and cross-spectral methods and originates this line of testing [3].

## Limitations

The simulation imposes the lead, while real lead times vary with the cycle, data revisions and institutions. In-sample R² is not forecast skill, and a leading indicator may only proxy a common shock. Extrapolating beyond the observed range is unreliable (OpenStax 12.5). Real-time forecasting can only use the data as published at the time; a revised history overstates what was knowable then. Nothing here forecasts real asset returns.

## Reproduction

1. Generate the cyclical component and both growth series with the fixed seed.
2. Compute scatter plots and correlations for k = 0…6.
3. Estimate y_{t+3} on x_t.
4. Fit on the first 105 pairs and compute out-of-sample R² and RMSE on the last 36.
5. Report every lag, subsample and benchmark.

```text
seed = 20261030
c[t] = 0.7*c[t-1] + N(0,1)
x[t] = c[t+3] + N(0,0.8)
y[t] = c[t] + N(0,0.8)
corr(x[t], y[t+k]) for k = 0..6
y[t+3] ~ x[t]; fit 1..105, test 106..141
```

## Strength of conclusions

In the simulation x leads y by three months and the out-of-sample R² is positive, so the result is a predictive association. Without randomisation or an exogenous shock it is not causal; a real forecast would also need release timing, revisions and trading costs.

### Decision sheet: lead-lag, cross-correlation and lagged regression on one table

This research sheet starts with whether the question can be falsified. For “Leads, Lags and Forecasting”, write “lead-lag”, “cross-correlation” and “lagged regression” as question, identification strategy and observable result; if the three do not close, do not start collecting data. This is a research article: separate the question, the identification strategy and the reproducible result.

First, the definition and measurement of lead-lag: unit, sample, window, and how missing values are handled. “treating correlation as causation” often turns correlation into causation. Ask whether the indicator can be measured independently, and whether it and cross-correlation sit at the same level.

Next, the scope relationship between cross-correlation and lagged regression: are they at the same level, in the same unit and at the same point in time? Then ask about the sample, the control group and confounders. Without an identification strategy, a regression coefficient is a description, not a causal effect.

RES-017: Then, the example or reproduction: copy the original values, units, sample and steps into one table, recompute once, then change one parameter. If the result holds only under one coding choice, the measurement is more important than the conclusion; keep the data version, code and filter rules.

RES-017: Finally, the refutation: if lagged regression disappears under another sample, period or measure, what remains of the mechanism? Write the failure condition into the sheet so readers know where the conclusion can travel.

RES-017: Bring sample selection back. Survivorship bias, missing values, definition changes and multiple comparisons can inflate significance. Write how the data entered, then how the model was chosen, and only then the coefficient and interval.

RES-017: If only one line can survive, keep the reproduction condition for lagged regression: which data, which steps, which magnitude. Compress the rest, but not this line; it decides whether a reader can independently redo the study.

RES-017: This sheet is not a one-off exercise. Whenever a new number appears, return to the lead-lag or lagged regression cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

RES-017: When archiving the sheet for “Leads, Lags and Forecasting”, write the lead-lag and lagged regression headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

RES-017: How to use the source: see the full citation at the end of the article. It supports the method or definition, not your identification or reproduction. Cite author, title, year and access date in full, and do not treat a secondary review as raw data.

## Boundary case: seven lags and one hundred and forty comparisons

The article compares seven lags, k = 0…6, with a peak of 0.76 at k = 3. Even if the true relation were zero, the chance that at least one of seven tests looks significant at 5% is about 1 - 0.95⁷ = 30.2%; adjacent lags are correlated, so the true chance is lower, but finding a peak is still not evidence.

Compare 20 candidate indicators at seven lags each, 140 tests, and the chance of at least one false positive is about 1 - 0.95¹⁴⁰ = 99.9%. At that point, pre-specify the indicator and lag range, or use out-of-sample tests and multiple-testing correction; otherwise a “leading indicator” is almost guaranteed to appear.

| Comparisons | Chance of at least one false positive | Required stance |
| ---: | ---: | --- |
| 7 | 30.2% | Treat the peak as a hypothesis, not a conclusion |
| 140 | 99.9% | Pre-register or use an independent out-of-sample test |

Out-of-sample can also fail. The article fits the first 105 pairs and tests the last 36, with out-of-sample R² = 0.54 and RMSE 1.05 against a baseline of 1.55. But if the lead disappears after month 105, out-of-sample R² can turn negative and RMSE can exceed the baseline; the in-sample R² of 0.58 then says only that the past fit well, not that the future is predictable.

The boundaries: a cross-correlation peak is not causation, in-sample fit is not forecasting, and more comparisons should raise suspicion of a “discovery”. Without pre-registration, an independent out-of-sample window, and real-time data, a lead-lag result is a hypothesis to test. For real forecasting, at least roll the estimate, report every lag, and include trading costs and data revisions.

## Related

- Continue with: Seasonality and Seasonal Adjustment: YoY, MoM and Moving Holidays (RES-069).
- Required prerequisite: Introduction to Linear Regression (RES-013).
- Related reading: Indexing, Logarithms and Growth Rates (RES-006), Covariance and Correlation (RES-010), Trends, Nonstationarity and Spurious Regression (RES-016).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Reading and review

Lead-lag relations are easy to find in-sample: test dozens of candidates and several lags and one correlation will look significant. The correct order is a mechanism first, then a limited candidate set and lag direction, then out-of-sample or independent validation. Read the whole cross-correlation shape, not just the peak; if the leader is revised or released late, real-time availability disappears. Compare forecast skill with a simple baseline, or a contemporaneous correlation is mistaken for leadership. Public references for the institutional definitions are cited [4]; all worked numbers are teaching assumptions.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Leads, Lags and Forecasting: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Leads, Lags and Forecasting — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Leads, Lags and Forecasting: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Cross-correlation</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start"> and lagged…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Cross-correlatio</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">n and lagged</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">regression can</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">describe which</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">series moves…</text>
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
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">144 months | |</text>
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
  <figcaption>Figure 2: Leads, Lags and Forecasting — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Leads, Lags and Forecasting: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Leads, Lags and Forecasting: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The simulation imposes the</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">lead, while real lead times</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">vary with the cycle, data</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">revisions and institutions.…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Does a hypothetical leading</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">indicator lead output by</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">three months, and can that</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">relationship be used to…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Leads, Lags and Forecasting — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Leads, Lags and Forecasting: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Leads, Lags and Forecasting: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Cross-correlation</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and lagged regression…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The simulation</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">imposes the lead…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Does a hypothetical leading</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">indicator lead output by three…</text>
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
  <figcaption>Figure 4: Leads, Lags and Forecasting — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. Why compute cross-correlations on growth rates rather than levels?
2. Does a correlation of 0.76 prove that x causes y?
3. What problem arises from testing seven lags at once?
4. Explain the causal chain between “lead-lag” and “cross-correlation” with the article's framework, and name one observable indicator.
5. In "Leads, Lags and Forecasting": Change the base-case number to another value, recompute once, and explain the direction and size of the result.
6. In "Leads, Lags and Forecasting": **Figure reading.** Examine Figure 1, "the figure": explain in your own words what the two compared items or variables mean, and identify the detail most likely to be misread as causation.
7. **Counterfactual arithmetic.** Choose one key parameter in "Leads, Lags and Forecasting", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
8. **Source check (advanced).** In "Leads, Lags and Forecasting", which claim does registered core source [1] ("e-Handbook of Statistical Methods, 1.3.3.15 Lag Plot") support? State the claim and give two checks for the source's currency and definition.
9. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Introduction to Linear Regression (RES-013). Using the core concepts of "Leads, Lags and Forecasting", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
10. **Concept check.** In 2–3 sentences, explain the core concept of "Leads, Lags and Forecasting" and state one assumption or boundary.
11. **Figure check.** Read Figure 1 of "Leads, Lags and Forecasting": Correlation against the forecast horizon k. Describe what it shows (object, unit or sample) and one relationship visible in it.

<details>
<summary>Suggested answers</summary>

**1.** Level series often share a trend, which can be mistaken for a lead; differencing or growth rates reduce spurious correlation.

**2.** No. It shows a lagged association that may come from a common shock or a third variable.

**3.** Multiple comparisons: even with no relationship, one lag may look significant; correct for it, pre-specify the lag, or test out of sample.

**8.** Reference answer: source [1] is National Institute of Standards and Technology, "e-Handbook of Statistical Methods, 1.3.3.15 Lag Plot" (https://www.itl.nist.gov/div898/handbook/eda/section3/lagplot.htm, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**9.** Reference answer: Required prerequisite: Introduction to Linear Regression (RES-013). In light of the article's core idea: Cross-correlation and lagged regression can describe which series moves first, but transformations, windows and multiple tests all manufacture “leads”; forecasting skill must be judged by o… Also state the boundary or counterexample: Cross-correlation and lagged regression can describe which series moves first, but transformations, windows and multiple tests all manufacture “leads”; forecasting skill must be judged by o… The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**10.** Reference answer: Cross-correlation and lagged regression can describe which series moves first, but transformations, windows and multiple tests all manufacture “leads”; forecasting skill must be judged by o…

**11.** Reference answer — Figure 1, "Correlation against the forecast horizon k". Caption: Figure 1: the correlation profile across forecast horizons k = 0 to 6 months (zero baseline, 18 pixels per 0.1), peaking at 0.76 for k = 3 and then declining - consistent with the generating process x_t = c_{t+3} + noise, so x leads y by about three months. The peak marks the aligned lead, not a stronger relationship; the series are simulated for teaching.; sample: the article’s own argument; units as stated in the text.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-017-01"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] National Institute of Standards and Technology | A lag plot compares a series with itself at a fixed time displacement to check randomness and serial correlation; strong autocorrelation suggests an autoregressive model. |
| [2] OpenStax, Rice University | Prediction inside the observed range of x is interpolation; outside it is extrapolation, and the computed value is unreliable even if the equation accepts the input. |
| [3] Econometrica, 37(3), 424-438 | This 1969 paper studies causal relations with econometric models and cross-spectral methods and is an early reference for lead-lag testing. |
| [4] OpenStax | Used to check the public definition or institutional background for “lead-lag” and “cross-correlation”; all worked numbers remain teaching assumptions. |
| [5] NIST | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] OECD | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “Children out of school, primary, male” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Children out of school, male (% of male primary school age)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Children out of school (% of primary school age)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Adolescents out of school, male (% of male lower secondary school age)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. NIST/SEMATECH. *e-Handbook of Statistical Methods*, “1.3.3.15 Lag Plot.” U.S. Government work (public domain). <https://www.itl.nist.gov/div898/handbook/eda/section3/lagplot.htm> (accessed 2026-10-30)
2. OpenStax. *Introductory Statistics 2e*, “12.5 Prediction.” CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/12-5-prediction> (accessed 2026-10-30)
3. Granger, C. W. J. “Investigating Causal Relations by Econometric Models and Cross-Spectral Methods.” *Econometrica* 37, no. 3 (1969): 424–438. License unknown. <https://ideas.repec.org/a/ecm/emetrp/v37y1969i3p424-38.html> (accessed 2026-10-30)
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/> (accessed 2026-11-25)
6. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-11-25)
7. World Bank. *Children out of school, primary, male — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.PRM.UNER.MA> (accessed 2026-12-19)
8. World Bank. *Children out of school, male (% of male primary school age) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.PRM.UNER.MA.ZS> (accessed 2026-12-19)
9. World Bank. *Children out of school (% of primary school age) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.PRM.UNER.ZS> (accessed 2026-12-19)
10. World Bank. *Adolescents out of school, male (% of male lower secondary school age) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.SEC.UNER.LO.MA.ZS> (accessed 2026-12-19)
