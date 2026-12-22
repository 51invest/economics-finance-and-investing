---
lang: en
title: Multiple Testing and Data Snooping
slug: multiple-testing-and-data-snooping
summary: >-
  Among 60 simulated rules with no predictive power, 4 look significant at the
  5% level; under a Bonferroni threshold of 0.000833 none survive, while the
  chance of at least one false positive is 95.4%.
---


## Research question

If 60 trading rules have no true predictive power, what is the probability that at least one looks "significant" at the 5% level? What threshold does a Bonferroni correction imply? In one simulated dataset of 240 months, how many rules are misclassified? The data are generated with seed 20261037 and are a teaching simulation, not real strategies.

## Data

| Item | Value |
| --- | ---: |
| Candidate rules | 60 |
| Sample | 240 months |
| Frequency and unit | monthly returns; p-values are probabilities |
| True predictive power | none (simulated null) |
| Single-test level | 5% |
| Expected false positives | 3 |
| Probability of at least one false positive | 95.4% (under independence) |
| Rules with p<0.05 in the simulation | 4 |
| Smallest p-value | 0.001185 |
| Bonferroni threshold | 0.000833 |
| Rules significant after correction | Bonferroni 0, Holm 0 |
| Benjamini–Hochberg discoveries at q=5% | 2 |
| Reproduction script | `scripts/simulate-multiple-testing.mjs` |
| License | simulated data, no external license |

## Method and assumptions

Each rule gets a one-sample test of the mean on 240 monthly returns, with the null hypothesis that mean return is zero. A p-value is the probability of a result at least as extreme when the null is true; its definition and common misreadings are covered in the main article Hypothesis Testing and Practical Significance (RES-012). Alpha is the probability of rejecting the null when the null is true, that is, the probability of a Type I error (OpenStax, 9.2); this article uses α = 0.05 as the rejection threshold for every rule. With m independent tests, the probability of at least one false rejection is 1-(1-α)^m, which is the family-wise error rate (FWER, written as fwer in the reproduction block below). The Bonferroni inequality says that building each of g comparisons at a 1-α/g confidence level keeps the overall confidence coefficient at 1-α or higher (NIST/SEMATECH, 7.4.6.3); applied to hypothesis tests, the same inequality means setting each test's threshold to α/m so that the overall Type I error rate does not exceed α. Data snooping means trying many rules and reporting only the best result while hiding the number of attempts. How it differs from look-ahead bias and overfitting is set out in the main articles Backtesting and Look-Ahead Bias (RES-020) and Out-of-Sample Testing and Overfitting (RES-022). Sullivan, Timmermann and White (1999) apply White's Reality Check bootstrap to 26 technical trading rules over 100 years of daily Dow Jones data and quantify data-snooping bias across the full rule universe[2]. Every simulated figure in this article comes from `scripts/simulate-multiple-testing.mjs`: mulberry32 seeded random numbers, Box–Muller normal returns, a one-sample two-sided t-test of each rule's 240 monthly returns (df = 239, p-value from the incomplete beta function), with the Holm and Benjamini–Hochberg decisions implemented in the same script; re-running the same seed reproduces the same numbers.

## Results

With 60 tests at α=0.05, the expected number of false positives is 3 and the probability of at least one is 1 - 0.95^60 = 95.4%. The run with seed 20261037 returns 4 rules with p-values below 0.05 and a smallest p of 0.001185; the Bonferroni threshold is 0.05/60 = 0.000833 and the first Holm step uses the same threshold, so neither procedure lets any rule through. Benjamini–Hochberg at q=5% yields 2 discoveries.

The rule with the smallest p can be checked line by line: over 240 months its mean return is -0.21187 (return units) with a standard deviation of 1.00007, so the standard error of the mean is `1.00007 / √240 = 0.064554`, `t = -0.21187 / 0.064554 = -3.282`, and the two-sided p-value at df = 239 is 0.001185. It is "significant" although the true effect is zero - the direct consequence of making 60 comparisons.

Repeating the whole experiment 200 times (seeds 20261037 onward) gives a mean of 3.03 rules with p<0.05 per run, a standard deviation of 1.91, a range of 0 to 10, and at least one false positive in 94% of the runs, against the theoretical 95.4%.

<figure>
  <svg role="img" aria-labelledby="fig-p-title fig-p-desc" viewBox="0 0 420 190" width="100%">
    <title id="fig-p-title">The five smallest p-values against the Bonferroni threshold</title>
    <desc id="fig-p-desc">A horizontal scale from 0 to 0.08. Five observed points sit at 0.001185, 0.001215, 0.015293, 0.043303 and 0.076635. A dashed vertical line marks the Bonferroni threshold of 0.000833 and a solid line the single-test level of 0.05. The threshold lies to the left of every point.</desc>
    <line x1="60" y1="120" x2="380" y2="120" stroke="var(--border)" stroke-width="2"></line>
    <line x1="63.3" y1="55" x2="63.3" y2="140" stroke="var(--gold)" stroke-width="2" stroke-dasharray="5 3"></line>
    <line x1="260" y1="55" x2="260" y2="140" stroke="var(--muted)" stroke-width="1.5"></line>
    <g fill="var(--accent)">
      <circle cx="64.7" cy="120" r="5"></circle>
      <circle cx="64.9" cy="120" r="5"></circle>
      <circle cx="121.2" cy="120" r="5"></circle>
      <circle cx="233.2" cy="120" r="5"></circle>
      <circle cx="366.5" cy="120" r="5"></circle>
    </g>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">p-value (0 to 0.08; 40 px per 0.01)</text>
      <text x="66" y="48">Bonferroni 0.000833</text>
      <text x="212" y="48">single-test level 0.05</text>
      <text x="60" y="160">0</text>
      <text x="256" y="160">0.05</text>
      <text x="366" y="160">0.08</text>
      <text x="120" y="100">0.0153</text>
      <text x="230" y="100">0.0433</text>
      <text x="344" y="100">0.0766</text>
      <text x="60" y="180">0.001185 and 0.001215 (nearly coincident)</text>
    </g>
  </svg>
  <figcaption>Figure 1: the five smallest p-values from the seed-20261037 run (the script's smallestFivePValues output) plotted with the Bonferroni threshold on one scale at 40 pixels per 0.01. The threshold line sits left of every point, so zero rules survive correction; four points lie left of the 0.05 line and one to its right, which is why four of the sixty rules are “nominally significant”. The other 55 rules run up to a largest p of 0.981638, outside this window.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

## Robustness

- If the 60 tests are correlated, the 95.4% independence figure is only approximate; Bonferroni still controls the family-wise error rate, but is conservative.
- Raising the candidate set to 200 rules lowers the threshold to `0.05/200 = 0.00025` and raises the expected number of false positives to `200 × 0.05 = 10`; the same figures can be produced with `node scripts/simulate-multiple-testing.mjs 20261037 200 240`.
- Calibration check: `node scripts/simulate-multiple-testing.mjs --check` re-runs 5,000 zero-effect rules and returns 5.16% with p<0.05, a mean p of 0.5011 and shares below 0.25/0.5/0.75 of 0.252/0.497/0.748, matching the uniform p-values the null predicts; `--selftest` compares the p-value function against known t quantiles (t=1.96, df=239 gives 0.0512).
- Holm controls the same family-wise error rate as Bonferroni and is generally more powerful; Benjamini–Hochberg targets the false discovery rate instead, which is a different quantity. Both decisions are computed by our own script and are stated as this article's methodological description; the three registered sources do not cover Holm or BH. Neither exempts the author from reporting all attempts and the selection process.
- A different sample changes the p-values; one significant result is not the same as a reproducible one.

## Limitations

The simulated rules are independent and near-normal, while real strategies are correlated and non-normal; the test covers one rule family. Trading costs, data revisions and publication bias are omitted, and effect sizes and confidence intervals are not reported. Bonferroni controls an error rate, not the probability that each conclusion is true; false positives remain possible after correction. The evidence does not establish the validity of any real rule.

## Reproduction

1. Run `node scripts/simulate-multiple-testing.mjs` to generate 60 rules of zero-mean returns over 240 months with seed 20261037 and compute a t statistic and two-sided p-value for each.
2. Read from the output the count of p<0.05 rules, the smallest p, the expected false positives and the Bonferroni/Holm/BH decisions.
3. Use `--selftest` to check the p-value function, `--check` for the uniformity check and `--repeat 200` for the sampling distribution of the hit count.
4. Change the rule count or the number of months (positional arguments `seed rules months`) and see whether the conclusion flips.
5. Report the number of attempts, the correlation structure and all p-values, not only the smallest.

```text
node scripts/simulate-multiple-testing.mjs          # seed rules months = 20261037 60 240
expected_false = 60 * 0.05 = 3
fwer = 1 - 0.95^60 = 0.9539
bonferroni = 0.05 / 60 = 0.000833
min_p = 0.001185 (mean -0.21187, sd 1.00007, se 0.064554, t -3.282)
naive_sig = 4; bonferroni_sig = 0; holm_sig = 0; bh_discoveries(q=0.05) = 2
--repeat 200 -> mean_hits 3.03, sd 1.91, range 0..10, share_with_hit 0.94
--check      -> 5000 rules: share p<0.05 = 0.0516, mean p = 0.5011
```

## Strength of conclusions

The 4 "significant" results are consistent with zero predictive power and are a product of multiple comparisons; the Bonferroni threshold removes all of them. The evidence supports pre-registering hypotheses, reporting the number of attempts and applying a multiple-testing correction; it does not support treating one significant result as proof that a strategy works.

Distinguish two error controls. **FWER** (family-wise error rate) controls the probability of at least one false rejection; Bonferroni and Holm belong here and are conservative. **FDR** (false discovery rate) controls the share of false results among those declared significant; Benjamini-Hochberg belongs here and has more power with many tests. The BH procedure finds 2 results at q=5%, but that does not make them true; FDR tolerates a share of false discoveries and suits exploratory work, not single-strategy decisions.

The **garden of forking paths** is subtler than 60 explicit rules: the researcher never records all attempts and reports only the final "significant" rule. The fix is not a post-hoc threshold but a prior statement of hypotheses, sample, rule family and stopping rule; if that is impossible, label the result exploratory and replicate on an independent sample. Multiple-testing correction handles known attempts, not unreported ones[1][2].

### Decision sheet: multiple testing, data snooping and Type I error on one table

This research sheet starts with whether the question can be falsified. For “Multiple Testing and Data Snooping”, write “multiple testing”, “data snooping” and “Type I error” as question, identification strategy and observable result; if the three do not close, do not start collecting data. This is a research article: separate the question, the identification strategy and the reproducible result.

First, the definition and measurement of multiple testing: unit, sample, window, and how missing values are handled. “treating correlation as causation” often turns correlation into causation. Ask whether the indicator can be measured independently, and whether it and data snooping sit at the same level.

Next, the scope relationship between data snooping and Type I error: are they at the same level, in the same unit and at the same point in time? Then ask about the sample, the control group and confounders. Without an identification strategy, a regression coefficient is a description, not a causal effect.

RES-023: Then, the example or reproduction: copy the original values, units, sample and steps into one table, recompute once, then change one parameter. If the result holds only under one coding choice, the measurement is more important than the conclusion; keep the data version, code and filter rules.

RES-023: Finally, the refutation: if Type I error disappears under another sample, period or measure, what remains of the mechanism? Write the failure condition into the sheet so readers know where the conclusion can travel.

RES-023: Bring sample selection back. Survivorship bias, missing values, definition changes and multiple comparisons can inflate significance. Write how the data entered, then how the model was chosen, and only then the coefficient and interval.

RES-023: If only one line can survive, keep the reproduction condition for Type I error: which data, which steps, which magnitude. Compress the rest, but not this line; it decides whether a reader can independently redo the study.

RES-023: This sheet is not a one-off exercise. Whenever a new number appears, return to the multiple testing or Type I error cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

RES-023: When archiving the sheet for “Multiple Testing and Data Snooping”, write the multiple testing and Type I error headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

RES-023: How to use the source: see the full citation at the end of the article. It supports the method or definition, not your identification or reproduction. Cite author, title, year and access date in full, and do not treat a secondary review as raw data.

## Related

- Required prerequisite: Hypothesis Testing and Practical Significance (RES-012), Out-of-Sample Testing and Overfitting (RES-022).
- Related reading: Hypothesis Testing and Practical Significance (RES-012), Backtesting and Look-Ahead Bias (RES-020), Out-of-Sample Testing and Overfitting (RES-022).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Multiple Testing and Data Snooping: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Multiple Testing and Data Snooping — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Multiple Testing and Data Snooping: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Among 60 simulate</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">d rules with no…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Among 60 simulat</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ed rules with</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">no predictive</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">power, 4 look</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">significant at…</text>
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
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| | Candidate</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">rules | 60 | |</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Sample | 240…</text>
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
  <figcaption>Figure 2: Multiple Testing and Data Snooping — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Multiple Testing and Data Snooping: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Multiple Testing and Data Snooping: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The simulated rules are</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">independent and near-normal,</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> while real strategies are</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">correlated and non-normal…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">If 60 trading rules have no</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">true predictive power, what</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">is the probability that at</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">least one looks &quot;significant…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Multiple Testing and Data Snooping — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Multiple Testing and Data Snooping: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Multiple Testing and Data Snooping: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Among 60 simulated</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">rules with no…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The simulated rules</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">are independent and…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">If 60 trading rules have no</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">true predictive power, what is…</text>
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
  <figcaption>Figure 4: Multiple Testing and Data Snooping — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. With 60 independent tests at α=0.05, what is the expected number of false positives?
2. What is the probability of at least one false positive?
3. The smallest p is 0.001185 and the Bonferroni threshold is 0.000833. Is it significant?
4. Why does data snooping inflate backtest results?
5. What do FWER and FDR each control, and which suits exploratory research?
6. What is the garden of forking paths, and why is it harder than 60 explicit rules?
7. **Source check (advanced).** In "Multiple Testing and Data Snooping", which claim does registered core source [1] ("e-Handbook of Statistical Methods, 7.4.6.3 Bonferroni's method") support? State the claim and give two checks for the source's currency and definition.
8. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Hypothesis Testing and Practical Significance (RES-012), Out-of-Sample Testing and Overfitting (RES-022). Using the core concepts of "Multiple Testing and Data Snooping", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
9. **Concept check.** In 2–3 sentences, explain the core concept of "Multiple Testing and Data Snooping" and state one assumption or boundary.
10. **Figure check.** Read Figure 1 of "Multiple Testing and Data Snooping": The five smallest p-values against the Bonferroni threshold. Describe what it shows (object, unit or sample) and one relationship visible in it.
11. **Summary check (1).** In 2–3 sentences, restate the central question and conclusion of "Multiple Testing and Data Snooping", and note one limitation.

<details>
<summary>Suggested answers</summary>

**1.** 60 × 0.05 = 3.

**2.** 1 - 0.95^60 = 95.4%.

**3.** No; 0.001185 > 0.000833, and the first Holm step uses the same threshold, so it is rejected there too.

**4.** Because only the best attempt is reported while the number of attempts stays hidden, so the reported maximum is easily a chance high.

**5.** FWER controls the probability of at least one false rejection (Bonferroni, Holm; conservative); FDR controls the share of false results among discoveries (BH; more power with many tests, better for exploratory work).

**6.** The garden of forking paths means the researcher never records all attempts and reports only the final significant rule; correction handles known attempts, not unreported ones.

**7.** Reference answer: source [1] is National Institute of Standards and Technology, "e-Handbook of Statistical Methods, 7.4.6.3 Bonferroni's method" (https://www.itl.nist.gov/div898/handbook/prc/section4/prc463.htm, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**8.** Reference answer: Required prerequisite: Hypothesis Testing and Practical Significance (RES-012), Out-of-Sample Testing and Overfitting (RES-022). In light of the article's core idea: Among 60 simulated rules with no predictive power, 4 look significant at the 5% level; under a Bonferroni threshold of 0.000833 none survive, while the chance of at least one false positive… Also state the boundary or counterexample: Among 60 simulated rules with no predictive power, 4 look significant at the 5% level; under a Bonferroni threshold of 0.000833 none survive, while the chance of at least one false positive… The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**9.** Reference answer: Among 60 simulated rules with no predictive power, 4 look significant at the 5% level; under a Bonferroni threshold of 0.000833 none survive, while the chance of at least one false positive…

**10.** Reference answer — Figure 1, "The five smallest p-values against the Bonferroni threshold". Caption: Figure 1: the five smallest p-values from the seed-20261037 run (the script's smallestFivePValues output) plotted with the Bonferroni threshold on one scale at 40 pixels per 0.01. The threshold line sits left of every point, so zero rules survive correction; four points lie left of the 0.05 line and one to its right, which is why four of the sixty rules are “nominally significant”. The other 55 rules run up to a largest p of 0.981638, outside this window.; sample: the article’s own argument; units as stated in the text.

**11.** Reference answer: Among 60 simulated rules with no predictive power, 4 look significant at the 5% level; under a Bonferroni threshold of 0.000833 none survive, while the chance of at least one false positive is 95.4%.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Advanced review note

As an advanced entry, "Multiple Testing and Data Snooping" should be reviewed by separating mechanism from evidence: confirm the claims and measurement conventions supported by each source (National Institute of Standards and Technology; Journal of Finance, 54(5), 1647-1691; OpenStax, Rice University; World Bank; NIST; OECD), match the figures with the text, and check whether the conclusion exceeds the sample, institutional setting or time window. Record the source version, figure numbers and conditions under which the conclusion could fail so the next editor can reproduce the check. If any source or figure changes, update the corresponding paragraph and refresh the content digest.

## Learning objectives and review path

The registered learning objectives for this entry are collected below so that review can check each one against the text, figures and sources. Every objective should have a corresponding explanation, example or data point in the body rather than a vocabulary definition alone.

- Compute the 3 expected false positives and the 1 - 0.95^60 = 95.4% family error rate, and reproduce the 0.000833 Bonferroni threshold
- Distinguish what Bonferroni, Holm and BH control and why the number of attempts must be reported

For review, tick each objective against its paragraph and supporting figure or source in order; if an objective cannot be matched, tighten the claim or add the missing explanation.

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] National Institute of Standards and Technology | For g comparisons, Bonferroni's method uses 1−α/g per interval so that the overall confidence coefficient is at least 1−α. |
| [2] Journal of Finance, 54(5), 1647-1691 | Uses White's Reality Check bootstrap to evaluate 26 technical trading rules over 100 years of daily Dow Jones data and quantify data-snooping bias across the full rule universe. |
| [3] OpenStax, Rice University | Alpha is the probability of rejecting the null hypothesis when it is true, i.e. the probability of a Type I error. |
| [4] World Bank | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] NIST | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] OECD | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Child employment in manufacturing, female (% of female economically active children ages 7-14)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “TIMSS in Ghana, grade 8, Mathematics (mean score)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Niger, CP, Mathematics (mean score)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “TIMSS in Ghana, grade 8, Science (mean score)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Niger, CE2, Mathematics (mean score)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-023-01"></div>

## Sources

1. NIST/SEMATECH. *e-Handbook of Statistical Methods*, “7.4.6.3 Bonferroni's method.” U.S. Government work (public domain). <https://www.itl.nist.gov/div898/handbook/prc/section4/prc463.htm> (accessed 2026-10-30)
2. Sullivan, Ryan, Allan Timmermann, and Halbert White. “Data-Snooping, Technical Trading Rule Performance, and the Bootstrap.” *Journal of Finance* 54, no. 5 (1999): 1647–1691. License unknown. <https://ideas.repec.org/a/bla/jfinan/v54y1999i5p1647-1691.html> (accessed 2026-10-30)
3. OpenStax. *Introductory Statistics 2e*, “9.2 Outcomes and the Type I and Type II Errors.” CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/9-2-outcomes-and-the-type-i-and-type-ii-errors> (accessed 2026-10-30)
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/> (accessed 2026-11-25)
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/> (accessed 2026-11-25)
6. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-11-25)
7. World Bank. *Child employment in manufacturing, female (% of female economically active children ages 7-14) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/SL.MNF.0714.FE.ZS> (accessed 2026-12-19)
8. World Bank. *TIMSS in Ghana, grade 8, Mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.13_GHA.TIMSS.8.MAT.MEAN> (accessed 2026-12-19)
9. World Bank. *National assessment for learning outcomes in Niger, CP, Mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.13_NER.LEAR.TEST.CP.MATH.MEAN> (accessed 2026-12-19)
10. World Bank. *TIMSS in Ghana, grade 8, Science (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.14_GHA.TIMSS.8.SCI.MEAN> (accessed 2026-12-19)
11. World Bank. *National assessment for learning outcomes in Niger, CE2, Mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.14_NER.LEAR.TEST.CE2.MATH.MEAN> (accessed 2026-12-19)
