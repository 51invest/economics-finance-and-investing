---
lang: en
title: Trends, Nonstationarity and Spurious Regression
slug: trends-nonstationarity-and-spurious-regression
summary: Two nonstationary series with their own trends can produce a high R-squared and a significant slope even when they are independent; level-regression significance must be read alongside trends, autocorrelation and differenced results.
---


## Research question

Two hypothetical 120-month independent random walks: A drifts 0.30 per month with shock SD 1.00; B drifts 0.25 per month with shock SD 1.20. Will a level regression of B on A show a high R² and a significant slope? Why? This article explains trends, nonstationarity and spurious regression, contrasting differenced and detrended diagnostics. Every number comes from `scripts/simulate-spurious-regression.mjs`: the documented draw uses seed 20261030, and the mechanism is reported over 500 independent draws starting from that seed.

## Data

| Item | Value |
| --- | ---: |
| A | random walk, drift 0.30, shock SD 1.00 |
| B | random walk, drift 0.25, shock SD 1.20 |
| Level slope b (median R² basis) | -0.069 (SE 0.120) in the documented draw |
| Level R² (median of 500 draws) | 0.793 |
| Level R² (documented draw, seed 20261030) | 0.003 |
| Difference slope b | 0.052 (SE 0.124) in the documented draw |
| Difference R² (median of 500 draws) | 0.004 |
| Detrended R² (median of 500 draws) | 0.091 |
| Residual lag-1 autocorrelation | 0.963 |

A and B are dimensionless teaching series; drift and shock SD are per month, and a slope reads as “the change in B per one-unit change in A”.

## Method and assumptions

The level regression B_t = a + b A_t + e_t assumes stationary, independent, homoskedastic errors. With stochastic trends (unit roots), conventional t distributions do not apply; independent trending series can produce falsely significant relationships—spurious regression (Granger & Newbold 1974). Diagnosis includes time plots, autocorrelation, unit-root tests, and comparisons of levels, differences and detrended results. Differences, ΔB_t = a + b ΔA_t + e_t, remove stochastic trends; levels may be meaningful only under cointegration. Autocorrelation detects non-randomness; if randomness fails, use a time-series model (NIST 1.3.5.12).

## Results

Start with the documented draw (seed 20261030): levels give b = -0.069, SE = 0.120, t = -0.6, R² = 0.003, p = 0.57, residual lag-1 autocorrelation 0.963. This pair of random walks produced no impressive spurious fit at all - which is exactly why one draw is not evidence. The mechanism lives in the distribution over 500 independent draws: level R² has median 0.793, a 5th percentile of 0.226 and a 95th percentile of 0.938, and 83% of the draws exceed 0.5. The series are independent by construction; the fit comes from their separate random trends drifting in the same direction in a finite sample, not from an economic link.

Across the same 500 draws, difference R² has median 0.004 and a 95th percentile of 0.031, with no draw above 0.5; in the documented draw, differences give b = 0.052, SE = 0.124, t = 0.4, R² = 0.001, p = 0.68, correlation 0.04. Differencing removes the unit root, so the spurious relation disappears. Detrending behaves differently: the documented draw gives b = -0.945, SE = 0.087, t = -10.9, R² = 0.500, p = 0.00, and over 500 draws the median is 0.091 with a 95th percentile of 0.491 and 5% of draws above 0.5. Subtracting a fitted straight line from a random walk leaves a unit root behind - detrending does not remove the unit root - which is precisely the dividing line against trend-stationary series.

<figure>
  <svg role="img" aria-labelledby="fig-spur-title-en fig-spur-desc-en" viewBox="0 0 420 215" width="100%">
    <title id="fig-spur-title-en">Goodness of fit under three specifications</title>
    <desc id="fig-spur-desc-en">Three zero-based bars showing the median R-squared over 500 independent draws, at fifteen pixels per 0.1. Levels 0.793 (118.9 pixels tall); first differences 0.004 (0.7 pixels); detrended 0.091 (13.7 pixels). The first bar towers over the other two.</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="90" y="61.1" width="60" height="118.9" fill="var(--accent)" opacity="0.75"></rect>
    <rect x="190" y="179.3" width="60" height="0.7" fill="var(--accent)" opacity="0.75"></rect>
    <rect x="290" y="166.3" width="60" height="13.7" fill="var(--accent)" opacity="0.75"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">R² (zero baseline, 15 px per 0.1)</text>
      <text x="96" y="57">0.793</text>
      <text x="196" y="175">0.004</text>
      <text x="296" y="162">0.091</text>
      <text x="82" y="200">levels (median)</text>
      <text x="190" y="200">first difference</text>
      <text x="298" y="200">detrended</text>
      <text x="60" y="36">Two independent random walks each carry a trend ⇒ levels often show high R²; differencing removes it</text>
    </g>
  </svg>
<figcaption>Figure 1: median R² for the same pair under three specifications over 500 independent draws (zero baseline, 15 pixels per 0.1): levels 0.793, first differences 0.004, detrended 0.091. Both series are random walks (monthly drifts of 0.30 and 0.25) that are independent by construction, so what they share is a time trend rather than an economic link; differencing removes the unit root and the fit collapses, while detrending leaves a unit root behind, which is why its median stays at 0.091 with a 95th percentile of 0.491. Values generated by `scripts/simulate-spurious-regression.mjs`; teaching simulation, not real data.
</figcaption>
</figure>

## Robustness

- With another seed or sample window the level R² is usually high again (83% of 500 draws exceed 0.5) while no differenced draw exceeds 0.5; the documented draw's level R² of 0.003 shows that a single seed proves nothing and must not be chosen for how it looks.
- Log differences (growth rates) in the documented draw: b = 0.245, SE = 0.093, R² = 0.057 - the sign and size of a single draw are unstable, so report the distribution rather than a picked seed.
- Putting a time trend directly into the level regression is the same operation as detrending here: after detrending a random walk still has a unit root, so the median R² over 500 draws is 0.091 with a 95th percentile of 0.491 rather than an automatically clean result.
- If the series are trend-stationary rather than unit-root, detrending may restore a relationship; misclassification leads to over-differencing.
- Unit-root tests have low power; use economic meaning and multiple diagnostics.

## Limitations

The simulation illustrates a mechanism, not a real-data test. Real data have breaks, seasonality, measurement error and common shocks; spurious and genuine trends are hard to distinguish. The charts and data snapshots on this site show co-movement and correlation: they are associational evidence, the caution drawn here applies to them, and no causal or forecasting conclusion follows from them. A high R² is not evidence of a correct model; residual analysis informs adequacy (NIST 4.4.4). Unit-root or cointegration tests, robust SEs and out-of-sample validation are needed. Numbers are simulated, not real data.

## Reproduction

1. Plot both series against time.
2. Compute the level and difference regressions, with R² and t.
3. Check residual autocorrelation and unit roots.
4. Add a trend or use differences.
5. Report all specifications, not only significant ones.
6. Reproduce with the fixed seed.

```text
node scripts/simulate-spurious-regression.mjs          # documented draw (seed 20261030) plus the 500-draw distribution
node scripts/simulate-spurious-regression.mjs --check   # asserts that every number quoted in the body comes from the script
node scripts/simulate-spurious-regression.mjs --selftest # determinism, OLS and t-distribution known answers

Model, drawn once per month, A before B, so one seed fixes the whole sample:
A[t] = A[t-1] + 0.30 + N(0, 1.00), A[0] = 0
B[t] = B[t-1] + 0.25 + N(0, 1.20), B[0] = 0
levels: B ~ A   changes: diff(B) ~ diff(A)   detrended: B ~ A after removing each series' fitted linear trend

Every number in the article comes from the script above, and no seed was chosen because it looked good. The old pseudocode is dropped so that two model descriptions do not compete.
```

## Strength of conclusions

Mechanically, level R² has a median of 0.793 across 500 independent draws - 83% exceed 0.5 - even though the walks are independent by construction, and differencing collapses the median to 0.004 with no draw above 0.5. The documented draw inverts the easy story: its level R² is only 0.003 while the detrended R² reaches 0.500, which shows both that a single seed is not evidence and that detrending does not remove the unit root. Level significance alone is therefore not evidence of a relationship; trends and nonstationarity must be handled, and results reported as a distribution. This is not a causal or forecasting claim about real markets.

<!-- kp-supplement:start -->
## Knowledge-point review

### trend stationarity

**Definition**: Trend stationarity means a series fluctuates around a deterministic trend and is stationary after detrending, unlike a unit-root process where shocks persist.

**Mechanism**: Trend-stationary series can be detrended, unit roots need differencing; wrong handling causes spurious correlation or overdifferencing.

**Example**: For example, real GDP is modelled as trend-stationary or unit-root, and the choice affects forecasts and causality.

**Boundary**: Trend stationarity is not a visual judgment; unit-root tests have low power, structural breaks mislead, trends and random walks are hard to distinguish, and model choice affects long forecasts.

### differencing

**Definition**: Differencing subtracts the previous value from the current one to remove trend and unit roots and make a series more stationary.

**Mechanism**: First differences give changes, seasonal differencing removes seasonal patterns; overdifferencing introduces negative autocorrelation and noise.

**Example**: For example, differencing price levels gives returns and differencing GDP gives growth.

**Boundary**: More differencing is not better; it loses level information, amplifies noise, treats unit roots and trend stationarity differently, and changes model interpretation.

### lags

**Definition**: Lags use past values of variables as regressors or instruments to capture dynamics, expectations and timing.

**Mechanism**: Lag order follows information criteria, theory and sample; lags address autocorrelation and reverse causality but can add omission and overfitting.

**Example**: For example, past quarterly investment forecasts current GDP, or lagged policy identifies effects.

**Boundary**: Lags are not causal proof; selection, look-ahead and lag-length manipulation matter, lagged variables can correlate with other factors, and dynamic models need stability checks.

### cointegration

**Definition**: Cointegration means a linear combination of non-stationary series is stationary, indicating a long-run equilibrium.

**Mechanism**: Engle-Granger or Johansen tests identify it, and error-correction models capture long-run relation and short-run adjustment.

**Example**: For example, house prices and income may trend but a price-to-rent or income ratio can be in long-run equilibrium.

**Boundary**: Cointegration is not any correlation; spurious regression, breaks and sample periods create false cointegration, the relation can shift, and strategies need adjustment speed and costs.

### seasonality

**Definition**: Seasonality is a pattern repeating at fixed intervals such as months, quarters or weeks, driven by weather, holidays, production and behaviour.

**Mechanism**: Seasonal models use dummies, Fourier terms, seasonal differencing or decomposition; adjustment and forecasting must separate true seasonality from one-offs.

**Example**: For example, retail rises before Spring Festival and electricity peaks in summer.

**Boundary**: Seasonality is not fixed; moving holidays, climate and structure change patterns, over-adjustment removes real signal, and seasonal and cyclical effects are easily confused.

### rolling analysis

**Definition**: Rolling analysis re-estimates or backtests over moving windows to see how parameters, returns and risk change.

**Mechanism**: Window length trades stability for adaptability; rolling backtests detect overfitting and regime shifts but create multiple comparisons and boundary effects.

**Example**: For example, a 36-month rolling window estimates beta and shows drift.

**Boundary**: Rolling is not out-of-sample proof; window choice affects results, overlapping windows correlate, rolling backtests can still snoop, and breaks invalidate historical windows.

### structural change and volatility

**Definition**: Structural change is a persistent shift in the data-generating process at some point, and volatility is variance clustering and changing over time.

**Mechanism**: Chow, Bai-Perron and ARCH/GARCH models identify them; policy, technology and crises often create breaks.

**Example**: For example, volatility rose and clustered after the financial crisis, and regulatory reform changed market structure.

**Boundary**: Structural change is not an outlier; break location and number are uncertain, volatility clustering can have confounders, and historical windows no longer represent the future after breaks.
### Data and institutional check: trend

Before using "trend" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns nonstationarity.

Third, the institutional boundary. spurious regression is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: trend

Learning "trend" should not stop at a definition. The real exercise is to separate it from "nonstationarity": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "spurious regression" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of trend still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind nonstationarity reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "trend" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "nonstationarity" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

### Review questions: trend

1. State the numerator, denominator and unit of "trend" in one sentence, then explain why it is not the same metric as "nonstationarity".
2. Give an example where a change in "spurious regression" reverses the conclusion, and name the rule that changed.
3. Find a time series and show how seasonal adjustment, base period or revision changes its direction.
4. Design a transfer test: from firm to household, or bank to fund; which parameters must be re-estimated?
5. Write a falsifiable claim: which observable signal would make you abandon this article's conclusion?

Short answers are enough, but each must leave a number, date or source location. If you cannot answer, the module is still at the noun level; if you can, you have the minimum condition for transferring the concept to new data.

<!-- kp-supplement:end -->

### Point-by-point knowledge check (RES-M08)

This module registers 7 knowledge points: trend stationarity; differencing; lags; cointegration; seasonality; rolling analysis; structural change and volatility. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- trend stationarity (linked articles: RES-016, RES-017, RES-018): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- differencing (linked articles: RES-016, RES-017, RES-018): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- lags (linked articles: RES-016, RES-017, RES-018): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- cointegration (linked articles: RES-016, RES-017, RES-018): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- seasonality (linked articles: RES-016, RES-017, RES-018): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- rolling analysis (linked articles: RES-016, RES-017, RES-018): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- structural change and volatility (linked articles: RES-016, RES-017, RES-018): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: The 2008 Oregon Medicaid Lottery: Random Assignment and Policy Evaluation (RES-046), Structural Breaks, Rolling Windows and Spurious Regression: A Testing Workflow for Non-stationary Data (RES-059).
- Required prerequisite: Introduction to Linear Regression (RES-013).
- Related reading: Indexing, Logarithms and Growth Rates (RES-006), Introduction to Linear Regression (RES-013), Causality and Identification (RES-015).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Trends, Nonstationarity and Spurious Regression: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Trends, Nonstationarity and Spurious Regression — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Trends, Nonstationarity and Spurious Regression: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Two nonstationary</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start"> series with…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Two nonstationar</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">y series with</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">their own</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">trends can</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">produce a high…</text>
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
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| | A | random</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">walk, drift</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">0.30, shock SD…</text>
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
  <figcaption>Figure 2: Trends, Nonstationarity and Spurious Regression — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Trends, Nonstationarity and Spurious Regression: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Trends, Nonstationarity and Spurious Regression: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The simulation illustrates</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a mechanism, not a</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">real-data test.</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Two hypothetical 120-month</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">independent random walks: A</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">drifts 0.30 per month with</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">shock SD 1.00; B drifts…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Trends, Nonstationarity and Spurious Regression — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Trends, Nonstationarity and Spurious Regression: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Trends, Nonstationarity and Spurious Regression: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Two nonstationary</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">series with their…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The simulation</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">illustrates a…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Two hypothetical 120-month</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">independent random walks: A…</text>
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
  <figcaption>Figure 4: Trends, Nonstationarity and Spurious Regression — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. Why do two independent trending series produce a significant slope, and why is detrending not a cure?
2. What is the difference between differencing and detrending?
3. Why is a high R² not proof?
4. In 100 words, state the core metric in "Trends, Nonstationarity and Spurious Regression", including its denominator and unit.
5. Write "trend" and "nonstationarity" as observable variables and name the time gap between them.
6. Find one rule change in "spurious regression" and explain how it changes sample coverage.
7. In "Trends, Nonstationarity and Spurious Regression": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Trends, Nonstationarity and Spurious Regression": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Trends, Nonstationarity and Spurious Regression": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Counterfactual arithmetic.** Choose one key parameter in "Trends, Nonstationarity and Spurious Regression", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
11. **Evidence grades.** Identify one factual statement, one teaching inference and one counterfactual in "Trends, Nonstationarity and Spurious Regression". Explain what evidence each type of claim would need to stand.
12. **Source check (advanced).** In "Trends, Nonstationarity and Spurious Regression", which claim does registered core source [1] ("e-Handbook of Statistical Methods, 1.3.5.12 Autocorrelation") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Introduction to Linear Regression (RES-013). Using the core concepts of "Trends, Nonstationarity and Spurious Regression", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** Both rise over time, so the regression mistakes a common trend for a common movement; residuals are autocorrelated and SEs too small.

**2.** Differencing removes a stochastic trend and works on changes; detrending only removes a fitted deterministic trend, so for a random walk it leaves the unit root in place (detrending does not remove the unit root: median R² 0.091 and a 95th percentile of 0.491 over 500 draws). The choice depends on whether the series is difference-stationary or trend-stationary.

**3.** R² measures in-sample fit only; residual autocorrelation, heteroskedasticity or omitted variables can make a high-R² model invalid.

**12.** Reference answer: source [1] is National Institute of Standards and Technology, "e-Handbook of Statistical Methods, 1.3.5.12 Autocorrelation" (https://www.itl.nist.gov/div898/handbook/eda/section3/eda35c.htm, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisite: Introduction to Linear Regression (RES-013). In light of the article's core idea: Example: For example, real GDP is modelled as trend-stationary or unit-root, and the choice affects forecasts and causality. Also state the boundary or counterexample: Example: For example, real GDP is modelled as trend-stationary or unit-root, and the choice affects forecasts and causality. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-016-01"></div>

<div data-photo="PH-RES-016-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] National Institute of Standards and Technology | Autocorrelation is the correlation between values of the same variable at different times and can detect non-randomness; if the randomness assumption fails, a time-series or nonlinear model is needed. |
| [2] National Institute of Standards and Technology | A high R-squared does not guarantee a good fit; residual analysis provides information on model adequacy, and lack-of-fit tests help interpret borderline residual plots. |
| [3] Journal of Econometrics, 2(2), 111-120 | Titled “Spurious regressions in econometrics,” this 1974 paper is an original econometrics reference for the term “spurious regression.” |
| [4] World Bank | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] NIST | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] OECD | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, Global Partnership for Education to Madagascar (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, USAID to Malawi (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, Luxembourg to Niger (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, Portugal to Timor-Leste (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. NIST/SEMATECH. *e-Handbook of Statistical Methods*, “1.3.5.12 Autocorrelation.” U.S. Government work (public domain). <https://www.itl.nist.gov/div898/handbook/eda/section3/eda35c.htm> (accessed 2026-10-30)
2. NIST/SEMATECH. *e-Handbook of Statistical Methods*, “4.4.4 How can I tell if a model fits my data?” U.S. Government work (public domain). <https://www.itl.nist.gov/div898/handbook/pmd/section4/pmd44.htm> (accessed 2026-10-30)
3. Granger, C. W. J., and P. Newbold. “Spurious regressions in econometrics.” *Journal of Econometrics* 2, no. 2 (1974): 111–120. License unknown. <https://ideas.repec.org/a/eee/econom/v2y1974i2p111-120.html> (accessed 2026-10-30)
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/> (accessed 2026-11-25)
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/> (accessed 2026-11-25)
6. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-11-25)
7. World Bank. *International aid disbursed to basic education, Global Partnership for Education to Madagascar (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.9_MDG.BAS.AID.GPE> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to basic education, USAID to Malawi (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.9_MWI.BAS.AID.USAID> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to basic education, Luxembourg to Niger (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.9_NER.BAS.AID.LUX> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to total education, Portugal to Timor-Leste (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.9_TLS.TOT.AID.PRT> (accessed 2026-12-19)
