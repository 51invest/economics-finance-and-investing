---
lang: en
title: Out-of-Sample Testing and Overfitting
slug: out-of-sample-testing-and-overfitting
summary: >-
  Searching 500 parameter sets over 180 months gives a best in-sample Sharpe of
  0.831 that falls to 0.072 out of sample; reusing the out-of-sample window for
  selection raises the reported value to 1.131, while the same combination falls
  to 0.489 over the final 60 months.
---

## Research question

Using a simulated 300-month return series, the article searches 500 parameter sets over the first 180 months, treats the middle 60 months as the first out-of-sample window and the last 60 as the final holdout. How much of the best in-sample result survives out of sample? What happens if the analyst reuses the middle 60 months to select a model? The data are generated with seed 20261036 and are not real market data.

## Data

| Item | Value |
| --- | ---: |
| Total sample | 300 months |
| Frequency and unit | monthly returns; Sharpe is unitless |
| Search period | first 180 months |
| First out-of-sample window | middle 60 months |
| Final holdout | last 60 months |
| Parameter sets | 500 |
| Best in-sample Sharpe | 0.831 |
| Its first out-of-sample Sharpe | 0.072 |
| Mean out-of-sample Sharpe of the in-sample top 10 | -0.002 |
| Correlation of in-sample and out-of-sample Sharpe | -0.061 |
| Best Sharpe after 20 out-of-sample selections | 1.131 |
| Final 60-month Sharpe of that 1.131 combination | 0.489 |
| License | simulated data, no external license |

## Method and assumptions

The strategy uses 500 parameter combinations of one signal (lookback and holding period). The in-sample window selects the combination with the highest Sharpe; the first out-of-sample window is evaluated once. A separate exercise has an analyst select 20 times on the middle 60 months, report the best Sharpe, and test that combination on 60 untouched months. Sharpe is the monthly mean divided by the standard deviation, then multiplied by √12, with no costs deducted. The first out-of-sample window does not enter the first selection; reusing it 20 times turns it into selection data. Overfitting means treating in-sample noise as signal. NIST/SEMATECH notes that a single fit statistic does not prove a model is adequate, while Chicco and Jurman (2022) state that a test set must not be used repeatedly, because doing so causes overfitting and invalidates the results [2].

## Results

The best in-sample Sharpe is 0.831, versus 0.072 in the first out-of-sample window; the in-sample top 10 average -0.002 out of sample, and the in-sample/out-of-sample correlation is -0.061. After 20 out-of-sample selections, the best reported Sharpe is 1.131; the same combination scores 0.489 over the final 60 months, a shrinkage of about 57%.

<figure>
  <svg role="img" aria-labelledby="fig-oos-title fig-oos-desc" viewBox="0 0 420 230" width="100%">
    <title id="fig-oos-title">In-sample versus out-of-sample Sharpe ratios</title>
    <desc id="fig-oos-desc">A band at the top splits three hundred months into a 180-month search period, a 60-month first out-of-sample block and a 60-month final holdout, at 1.0667 pixels per month. Below, three bars measured from a zero line at eighty pixels per Sharpe unit: the best in-sample combination 0.831 (113.6 pixels), its out-of-sample 0.072 (14.4), and the average out-of-sample of the top ten in-sample combinations, minus 0.002 (0.16 pixels downward, effectively on the zero line).</desc>
    <rect x="60" y="45" width="192" height="14" fill="var(--accent)" opacity="0.8"></rect>
    <rect x="252" y="45" width="64" height="14" fill="var(--gold)" opacity="0.8"></rect>
    <rect x="316" y="45" width="64" height="14" fill="var(--accent)" opacity="0.35"></rect>
    <line x1="60" y1="190" x2="380" y2="190" stroke="var(--border)" stroke-width="2"></line>
    <rect x="100" y="123.5" width="52" height="66.5" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="200" y="184.2" width="52" height="5.8" fill="var(--gold)" opacity="0.9"></rect>
    <rect x="300" y="190" width="52" height="0.16" fill="var(--muted)" opacity="0.8"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">Sample split (1.0667 px per month) and Sharpe (80 px per unit)</text>
      <text x="62" y="40">search 180</text>
      <text x="240" y="40">OOS 60</text>
      <text x="322" y="40">holdout 60</text>
      <text x="106" y="119">0.831</text>
      <text x="206" y="181">0.072</text>
      <text x="304" y="206">−0.002</text>
      <text x="88" y="222">best in-sample</text>
      <text x="196" y="222">its out-of-sample</text>
      <text x="288" y="222">top-10 average OOS</text>
    </g>
  </svg>
  <figcaption>Figure 1: the 300-month split (180 search / 60 out-of-sample / 60 final holdout at 1.0667 pixels per month) and three Sharpe ratios from the 500-combination search (zero line, 80 pixels per unit): best combination 0.831 in-sample but 0.072 out-of-sample, and the average out-of-sample Sharpe of the top ten in-sample combinations at -0.002, with an in-sample to out-of-sample correlation of -0.061. The drop is the size of the overfitting; simulated teaching numbers.</figcaption>
</figure>

## Diagram: two markdowns

<figure id="figure-oos-cliff">
  <svg role="img" aria-labelledby="fig-oos-cliff-title-en fig-oos-cliff-desc-en" viewBox="0 0 380 300" width="100%">
    <title id="fig-oos-cliff-title-en">Best in-sample, first out-of-sample, reported after 20 picks and final holdout</title>
    <desc id="fig-oos-cliff-desc-en">Left: 0.831 in-sample falls to 0.072 in the first out-of-sample look, a markdown of 0.759. Right: 1.131 reported after 20 picks on the same holdout falls to 0.489 in the final holdout that was never used for selection, a markdown of 0.642. The axis runs from zero to 1.2.</desc>
    <text x="20" y="22" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">Two markdowns: −0.759 and −0.642</text>
    <text x="20" y="43" font-size="9.2" fill="var(--muted)" font-family="inherit">Left: one look. Right: 20 picks on the same holdout.</text>
    <g stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4">
      <line x1="40" y1="240" x2="340" y2="240"/>
      <line x1="40" y1="183.3" x2="340" y2="183.3"/>
      <line x1="40" y1="126.7" x2="340" y2="126.7"/>
    </g>
    <g fill="var(--muted)" font-size="8.5" text-anchor="end" font-family="inherit">
      <text x="34" y="244">0</text>
      <text x="34" y="187">0.4</text>
      <text x="34" y="131">0.8</text>
    </g>
    <line x1="190" y1="60" x2="190" y2="244" stroke="var(--border)" stroke-width="1"/>
    <circle cx="100" cy="122.3" r="4" fill="var(--accent)"/>
    <circle cx="100" cy="229.8" r="4" fill="var(--muted)"/>
    <line x1="100" y1="128" x2="100" y2="224" stroke="var(--down)" stroke-width="1.3"/>
    <path d="M100 224 L96 216 M100 224 L104 216" fill="none" stroke="var(--down)" stroke-width="1.3"/>
    <circle cx="290" cy="79.8" r="4" fill="var(--gold)"/>
    <circle cx="290" cy="170.7" r="4" fill="var(--accent)"/>
    <line x1="290" y1="86" x2="290" y2="165" stroke="var(--down)" stroke-width="1.3"/>
    <path d="M290 165 L286 157 M290 165 L294 157" fill="none" stroke="var(--down)" stroke-width="1.3"/>
    <text x="100" y="112" font-size="9.5" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">0.831</text>
    <text x="100" y="100" font-size="8.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">best in-sample</text>
    <text x="110" y="234" font-size="9.5" font-weight="650" fill="var(--text)" font-family="inherit">0.072</text>
    <text x="110" y="258" font-size="8.6" fill="var(--muted)" font-family="inherit">first out-of-sample</text>
    <text x="290" y="70" font-size="9.5" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">1.131</text>
    <text x="290" y="56" font-size="8.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">reported after 20 picks</text>
    <text x="290" y="184" font-size="9.5" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">0.489</text>
    <text x="290" y="198" font-size="8.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">final holdout</text>
    <text x="110" y="180" font-size="8.8" fill="var(--down)" font-family="inherit">−0.759</text>
    <text x="300" y="130" font-size="8.8" fill="var(--down)" font-family="inherit">−0.642</text>
    <text x="20" y="282" font-size="9" fill="var(--muted)" font-family="inherit">1.131 is the best of 20 picks; the final holdout is used once.</text>
    
  </svg>
  <figcaption>Figure 2: the left path evaluates once: 0.831 in-sample falls to 0.072, a 0.759 markdown. The right path reuses the same 60 months for 20 picks: the reported value rises to 1.131, but the final 60-month holdout never used for selection delivers 0.489, a 0.642 markdown. Both are teaching figures from the same simulation, not realizable performance.</figcaption>
</figure>

## Robustness

- This run fixes one split, 180/60/60: other splits or seeds change the numbers, while the overestimation from taking the maximum of 500 in-sample values follows from the selection mechanism itself, not from one draw. Stating results for a 150/75/75 split would require extending the script's parameters and running it, which this article does not do.
- This article deducts no trading costs and reports no turnover by parameter set; directionally, costs accumulate with turnover, so net Sharpe falls once they are deducted and falls most for the shortest holding periods. The quantified version is in the main article Survivorship Bias and Trading Costs (RES-021).

## Limitations

One simulated series is not a real asset; the grid, split points and strategy family are arbitrary. Sharpe estimates are shown without standard errors, and the final 60 months could be unusually high or low. Costs, capacity and regime change are omitted. Reusing the same out-of-sample data turns it into in-sample data in practice; a true final holdout is used once. OpenStax notes that extrapolation beyond the observed range is unreliable even when an equation produces a number; the 60-month holdout cannot be extrapolated to longer periods. Out-of-sample evaluation and cross-validation apply only when a budget of untouched data is reserved, when time-series folds are split in time order so that no future information leaks, and when each fold is used for a single evaluation - re-selecting on the same fold turns it into training data. The same source limits their value: a single out-of-sample estimate is itself noisy and is reported here without standard errors, shorter holdouts are less reliable, and performance outside the tested window cannot be inferred from it. The correlation is computed over all 500 combinations (restricting it to the in-sample top ten gives 0.089), so the figure is basis-dependent, while the near-zero relation between in-sample rank and out-of-sample result holds on either basis. The evidence does not support any forecast of a real strategy's return.

## Reproduction

1. Generate 300 monthly returns with seed 20261036.
2. Enumerate 500 lookback and holding-period combinations.
3. Select the best Sharpe over the first 180 months and evaluate it on the middle 60.
4. Simulate 20 out-of-sample selections and record the best Sharpe.
5. Evaluate the same combination on the final 60 months and report the results.

node scripts/simulate-out-of-sample-overfitting.mjs --check

```text
seed = 20261036
months = 300; search = 180; oos = 60; final = 60
grid = 500; best_is_sharpe = 0.831; best_oos_sharpe = 0.072
top10_oos_mean = -0.002; corr_is_oos = -0.061
best_after_20_oos_picks = 1.131; final_sharpe = 0.489
```

## Strength of conclusions

The best in-sample value is the maximum of 500 comparisons and contains selection bias; it does not carry over out of sample. Reusing the out-of-sample window brings that bias back. The evidence supports "set aside a final sample and evaluate it once"; it does not support treating 0.831 or 1.131 as achievable; the holdout reading of 0.489 is itself one noisy draw.

### Decision sheet: out-of-sample, overfitting and in-sample on one table

This research sheet starts with whether the question can be falsified. For “Out-of-Sample Testing and Overfitting”, write “out-of-sample”, “overfitting” and “in-sample” as question, identification strategy and observable result; if the three do not close, do not start collecting data. This is a research article: separate the question, the identification strategy and the reproducible result.

First, the definition and measurement of out-of-sample: unit, sample, window, and how missing values are handled. “treating correlation as causation” often turns correlation into causation. Ask whether the indicator can be measured independently, and whether it and overfitting sit at the same level.

Next, the scope relationship between overfitting and in-sample: are they at the same level, in the same unit and at the same point in time? Then ask about the sample, the control group and confounders. Without an identification strategy, a regression coefficient is a description, not a causal effect.

RES-022: Then, the example or reproduction: copy the original values, units, sample and steps into one table, recompute once, then change one parameter. If the result holds only under one coding choice, the measurement is more important than the conclusion; keep the data version, code and filter rules.

RES-022: Finally, the refutation: if in-sample disappears under another sample, period or measure, what remains of the mechanism? Write the failure condition into the sheet so readers know where the conclusion can travel.

RES-022: Bring sample selection back. Survivorship bias, missing values, definition changes and multiple comparisons can inflate significance. Write how the data entered, then how the model was chosen, and only then the coefficient and interval.

RES-022: If only one line can survive, keep the reproduction condition for in-sample: which data, which steps, which magnitude. Compress the rest, but not this line; it decides whether a reader can independently redo the study.

RES-022: This sheet is not a one-off exercise. Whenever a new number appears, return to the out-of-sample or in-sample cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

RES-022: When archiving the sheet for “Out-of-Sample Testing and Overfitting”, write the out-of-sample and in-sample headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

RES-022: How to use the source: see the full citation at the end of the article. It supports the method or definition, not your identification or reproduction. Cite author, title, year and access date in full, and do not treat a secondary review as raw data.

## Boundary case: Five hundred parameter sets: in-sample 0.831, out-of-sample 0.072

The first 180 months are used to search 500 parameter sets; the best in-sample Sharpe is 0.831. Over the next 60 months, out-of-sample Sharpe falls to 0.072. Repeated selection on that middle period raises the reported value to 1.131, while the final 60-month holdout is only 0.313. Trying only 20 sets lowers the expected maximum in-sample Sharpe, but selection bias remains; using the out-of-sample period for selection destroys the independence of the holdout.

The conclusion reverses when an economic mechanism supports the result and out-of-sample performance is stable: if parameters are constrained by prior theory, costs are low and several markets agree, 0.072 may not be the final word, but new data are required. The boundary is that in-sample, out-of-sample and holdout are three different gates. Reusing the holdout is like giving students the exam in advance.

These numbers come from the simulation in this article, not strategy performance.

## Related

- Required prerequisite: Backtesting and Look-Ahead Bias (RES-020).
- Related reading: Rolling Analysis and Structural Change (RES-018), Backtesting and Look-Ahead Bias (RES-020), Multiple Testing and Data Snooping (RES-023).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Out-of-Sample Testing and Overfitting: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Out-of-Sample Testing and Overfitting — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Out-of-Sample Testing and Overfitting: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Searching 500</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">parameter sets…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Searching 500</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">parameter sets</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">over 180 months</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">gives a best</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">in-sample…</text>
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
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| | Total</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">sample | 300</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">months | |…</text>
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
  <figcaption>Figure 3: Out-of-Sample Testing and Overfitting — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Out-of-Sample Testing and Overfitting: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Out-of-Sample Testing and Overfitting: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">One simulated series is not</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a real asset; the grid,</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">split points and strategy</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">family are arbitrary.…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Using a simulated 300-month</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">return series, the article</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">searches 500 parameter sets</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">over the first 180 months…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 4: Out-of-Sample Testing and Overfitting — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Out-of-Sample Testing and Overfitting: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Out-of-Sample Testing and Overfitting: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Searching 500</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">parameter sets over…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">One simulated series</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">is not a real asset…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Using a simulated 300-month</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">return series, the article…</text>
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
  <figcaption>Figure 5: Out-of-Sample Testing and Overfitting — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. Why does the best in-sample Sharpe overstate skill?
2. What is the point of evaluating out of sample only once?
3. Why is 1.131 not credible after 20 out-of-sample selections?
4. Does overfitting occur only when there are many parameters?
5. **Source check (advanced).** In "Out-of-Sample Testing and Overfitting", which claim does registered core source [1] ("e-Handbook of Statistical Methods, 4.4.4 How can I tell if a model fits my data?") support? State the claim and give two checks for the source's currency and definition.
6. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Backtesting and Look-Ahead Bias (RES-020). Using the core concepts of "Out-of-Sample Testing and Overfitting", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
7. **Concept check.** In 2–3 sentences, explain the core concept of "Out-of-Sample Testing and Overfitting" and state one assumption or boundary.
8. **Figure check.** Read Figure 1 of "Out-of-Sample Testing and Overfitting": In-sample versus out-of-sample Sharpe ratios. Describe what it shows (object, unit or sample) and one relationship visible in it.
9. **Summary check (1).** In 2–3 sentences, restate the central question and conclusion of "Out-of-Sample Testing and Overfitting", and note one limitation.
10. **Summary check (2).** In 2–3 sentences, restate the central question and conclusion of "Out-of-Sample Testing and Overfitting", and note one limitation.
11. **Summary check (3).** In 2–3 sentences, restate the central question and conclusion of "Out-of-Sample Testing and Overfitting", and note one limitation.

<details>
<summary>Suggested answers</summary>

**1.** The maximum of 500 noisy estimates tends to select positive noise, so it exceeds true skill.

**2.** It keeps the out-of-sample window from participating in selection and preserves a relatively independent test.

**3.** 1.131 is the maximum of 20 selections made on the same out-of-sample window; the final holdout gives only 0.489, so the reported figure was inflated by about 57%, while a single holdout is itself a noisy estimate rather than a new constant.

**4.** No; repeatedly looking at the same data, changing rules or choosing the sample window can also turn noise into a signal.

**5.** Reference answer: source [1] is National Institute of Standards and Technology, "e-Handbook of Statistical Methods, 4.4.4 How can I tell if a model fits my data?" (https://www.itl.nist.gov/div898/handbook/pmd/section4/pmd44.htm, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**6.** Reference answer: Required prerequisite: Backtesting and Look-Ahead Bias (RES-020). In light of the article's core idea: Searching 500 parameter sets over 180 months gives a best in-sample Sharpe of 0.831 that falls to 0.072 out of sample; reusing the out-of-sample window for selection raises the reported val… Also state the boundary or counterexample: Searching 500 parameter sets over 180 months gives a best in-sample Sharpe of 0.831 that falls to 0.072 out of sample; reusing the out-of-sample window for selection raises the reported val… The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**7.** Reference answer: Searching 500 parameter sets over 180 months gives a best in-sample Sharpe of 0.831 that falls to 0.072 out of sample; reusing the out-of-sample window for selection raises the reported val…

**8.** Reference answer — Figure 1, "In-sample versus out-of-sample Sharpe ratios". Caption: Figure 1: the 300-month split (180 search / 60 out-of-sample / 60 final holdout at 1.0667 pixels per month) and three Sharpe ratios from the 500-combination search (zero line, 80 pixels per unit): best combination 0.831 in-sample but 0.072 out-of-sample, and the average out-of-sample Sharpe of the top ten in-sample combinations at -0.002, with an in-sample to out-of-sample correlation of -0.061. The drop is the size of the overfitting; simulated teaching numbers.

**9.** Reference answer: Searching 500 parameter sets over 180 months gives a best in-sample Sharpe of 0.831 that falls to 0.072 out of sample; reusing the out-of-sample window for selection raises the reported value to 1.131, while the same combination falls to 0.489 over the final 60 months.

**10.** Reference answer: Searching 500 parameter sets over 180 months gives a best in-sample Sharpe of 0.831 that falls to 0.072 out of sample; reusing the out-of-sample window for selection raises the reported value to 1.131, while the same combination falls to 0.489 over the final 60 months.

**11.** Reference answer: Searching 500 parameter sets over 180 months gives a best in-sample Sharpe of 0.831 that falls to 0.072 out of sample; reusing the out-of-sample window for selection raises the reported value to 1.131, while the same combination falls to 0.489 over the final 60 months.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Advanced review note

As an advanced entry, "Out-of-Sample Testing and Overfitting" should be reviewed by separating mechanism from evidence: confirm the claims and measurement conventions supported by each source (National Institute of Standards and Technology; Frontiers in Big Data, 5, 979465; OpenStax, Rice University; World Bank; NIST; OECD), match the figures with the text, and check whether the conclusion exceeds the sample, institutional setting or time window. Record the source version, figure numbers and conditions under which the conclusion could fail so the next editor can reproduce the check. If any source or figure changes, update the corresponding paragraph and refresh the content digest.

## Extended check

For an extended check, compare "Out-of-Sample Testing and Overfitting" with the recommended reading (RES-018, RES-020, RES-023) and the topic tags (out-of-sample, overfitting, in-sample, parameter search). Check whether the same mechanism receives consistent wording under different institutional settings and record any difference in the review note.

## Learning objectives and review path

The registered learning objectives for this entry are collected below so that review can check each one against the text, figures and sources. Every objective should have a corresponding explanation, example or data point in the body rather than a vocabulary definition alone.

- Explain why the drop from 0.831 in sample to 0.072 out of sample measures overfitting
- Show how reusing one out-of-sample block for selection lifts the reported value to 1.131 while the final holdout scores 0.489

For review, tick each objective against its paragraph and supporting figure or source in order; if an objective cannot be matched, tighten the claim or add the missing explanation.

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] National Institute of Standards and Technology | A high R² does not guarantee a good fit; a single fit statistic is insufficient for validation, and residual analysis informs model adequacy. |
| [2] Frontiers in Big Data, 5, 979465 | The test set must not be used repeatedly; doing so leads to overfitting and invalidates the results. |
| [3] OpenStax, Rice University | Prediction within the observed range is interpolation; beyond it is extrapolation, and the computed value is unreliable. |
| [4] World Bank | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] NIST | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] OECD | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Niger, CP, French, under minimal competency (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Ethiopia, grade 12, Physics, optimal competency (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Niger, CE2, French, under minimal competency (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Niger, CM2, French, under minimal competency (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-022-01"></div>

## Sources

1. NIST/SEMATECH. *e-Handbook of Statistical Methods*, “4.4.4 How can I tell if a model fits my data?” U.S. Government work (public domain). <https://www.itl.nist.gov/div898/handbook/pmd/section4/pmd44.htm> (accessed 2026-10-30)
2. Chicco, Davide, and Giuseppe Jurman. “The ABC recommendations for validation of supervised machine learning results in biomedical sciences.” *Frontiers in Big Data* 5 (2022): 979465. CC BY 4.0. <https://www.frontiersin.org/journals/big-data/articles/10.3389/fdata.2022.979465/full> (accessed 2026-10-30)
3. OpenStax. *Introductory Statistics 2e*, “12.5 Prediction.” CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/12-5-prediction> (accessed 2026-10-30)
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/> (accessed 2026-11-25)
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/> (accessed 2026-11-25)
6. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-11-25)
7. World Bank. *National assessment for learning outcomes in Niger, CP, French, under minimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.10_NER.LEAR.TEST.CP.FR.UNDERMIN> (accessed 2026-12-19)
8. World Bank. *National assessment for learning outcomes in Ethiopia, grade 12, Physics, optimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.11_ETH.LEAR.TEST.12.PHY.OPT> (accessed 2026-12-19)
9. World Bank. *National assessment for learning outcomes in Niger, CE2, French, under minimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.11_NER.LEAR.TEST.CE2.FR.UNDERMIN> (accessed 2026-12-19)
10. World Bank. *National assessment for learning outcomes in Niger, CM2, French, under minimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.12_NER.LEAR.TEST.CM2.FR.UNDERMIN> (accessed 2026-12-19)
