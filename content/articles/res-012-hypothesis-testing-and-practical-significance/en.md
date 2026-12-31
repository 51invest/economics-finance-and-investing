---
lang: en
title: Hypothesis Testing and Practical Significance
slug: hypothesis-testing-and-practical-significance
summary: >-
  Hypothesis testing treats “no difference” as the null and asks whether the
  sample supports rejecting it; a small p-value means the data are inconsistent
  with the null, not that the effect is large, important or real.
---

## Research question

Using a hypothetical 36-month sample: mean 1.20%, standard deviation 2.40%. Did the strategy produce a mean return above zero? If the minimum economic requirement, fixed in advance, is 0.60% monthly, can the same data establish practical significance? This article separates statistical from practical significance and explains p-values, significance levels and the two types of error. All numbers are hypothetical.

## Data

| Item | Value |
| --- | ---: |
| Sample size n | 36 |
| Sample mean | 1.20% per month |
| Sample standard deviation | 2.40 percentage points |
| Standard error | 0.40 percentage points |
| Null hypothesis H0 | μ = 0 |
| Alternative Ha | μ ≠ 0 |
| Practical threshold (pre-set) | 0.60% per month |

Observations are hypothetical; the threshold was fixed before seeing the data.

## Method and assumptions

The test statistic is:

<div class="formula" role="math" aria-label="t statistic formula">t = (x̄ - μ0) / (s / √n)</div>

Under H0 it follows a t distribution with n-1 degrees of freedom. For a two-sided test at α = 0.05, reject H0 if |t| > t(0.975, 35) = 2.030 or p < 0.05 (OpenStax 9.1, 9.5). α is the probability of rejecting a true null; β is the probability of failing to reject a false null and rises as the difference shrinks (OpenStax 9.2; NIST 7.1.3 notes small differences are harder to detect and β rises as α falls). Assumptions: simple random sampling, independent observations, approximate normality, and a pre-specified μ0 and threshold. Power is the probability of correctly rejecting a false H0, which OpenStax writes as 1−β (OpenStax 9.2). The significance level governs the false-alarm rate and power governs the chance that a real difference is detected at a given sample size, so the 0.60% practical threshold must be fixed in advance: the closer the threshold is to zero, the harder it is to raise power at n=36, and only a larger sample or a better design helps.

## Results

SE = 0.40.

t = (1.20 - 0)/0.40 = 3.00, df = 35.

Two-sided p ≈ 0.005; the 95% interval is 0.39% to 2.01%, excluding 0. At α = 0.05 we reject H0: the data are inconsistent with zero.

The threshold is 0.60%: a one-sided test gives t = 1.50, p ≈ 0.071, so we cannot reject μ ≤ 0.60% at 5%. The result is statistically distinguishable from zero but does not establish the 0.60% economic threshold. p = 0.005 is neither the probability that H0 is true nor that the effect is real.

<figure>
  <svg role="img" aria-labelledby="fig-prac-title fig-prac-desc" viewBox="0 0 420 190" width="100%">
    <title id="fig-prac-title">Statistical significance and practical significance are two different lines</title>
    <desc id="fig-prac-desc">A horizontal scale of mean monthly excess return from 0 to 2.0 percent. Zero is the null value, 0.60 is the pre-set practical-significance threshold and 1.20 is the sample mean, marked with a dot. The mean sits both to the right of the threshold and far from zero.</desc>
    <line x1="60" y1="120" x2="380" y2="120" stroke="var(--border)" stroke-width="2"></line>
    <line x1="60" y1="60" x2="60" y2="145" stroke="var(--muted)" stroke-width="2"></line>
    <line x1="156" y1="60" x2="156" y2="145" stroke="var(--gold)" stroke-width="2" stroke-dasharray="5 3"></line>
    <circle cx="252" cy="120" r="7" fill="var(--accent)"></circle>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">Mean monthly excess return (% per month, 0-2.0)</text>
      <text x="48" y="160">0 = H₀</text>
      <text x="118" y="160">0.60 = practical threshold</text>
      <text x="222" y="100">sample mean 1.20</text>
      <text x="246" y="160">1.20</text>
      <text x="60" y="46">t = 3.00: significantly different from 0; 0.60 threshold not met (one-sided p≈0.071)</text>
    </g>
  </svg>
  <figcaption>Figure 1: three positions on one scale - the null value 0, the pre-set practical threshold of 0.60% per month and the sample mean of 1.20% (16 pixels per 0.1). The statistic t = 1.20 ÷ 0.40 = 3.00 at df = 35 says a zero effect is unlikely; the threshold line is a reminder that significance still has to be compared with what is worth acting on. Numbers are teaching assumptions.</figcaption>
</figure>

## Robustness

At α = 0.01, t = 3.00 exceeds 2.724, so the conclusion that the mean is not zero is unchanged; practical significance still fails. A one-sided μ > 0 test gives p ≈ 0.0025, the same conclusion. With n = 100, same mean and s, SE = 0.24, t = 5.00 and the 95% interval is 0.72% to 1.68%; 0.60% now lies outside it, changing the practical conclusion. Testing many strategies, periods or thresholds accumulates false positives; pre-register hypotheses and report all attempts. Serial correlation makes p-values too small; bias shifts the estimate.

## Limitations

p-values depend on the design and model; they do not measure effect size, economic value or causation. Significance can come from a large sample and a tiny difference, while practical significance depends on costs, risk, capacity and opportunity cost. Choosing thresholds after seeing results, reporting only significant findings and treating correlation as causation overstate evidence. Numbers are hypothetical.

## Reproduction

1. State H0, Ha, α and the practical threshold first.
2. Compute n, x̄, s, SE, t and degrees of freedom.
3. Obtain a two-sided or one-sided p-value.
4. Compare with α and state the conclusion's strength.
5. Report the interval, effect size and all tests.

```text
se = s / sqrt(n)
t = (mean - mu0) / se
p_two = 2 * (1 - pt(abs(t), df=n-1))
```

## Strength of conclusions

In this hypothetical sample, mean return differs from zero at the 5% level (t = 3.00, p ≈ 0.005, 95% interval 0.39% to 2.01%), but the data do not establish the 0.60% threshold (one-sided p ≈ 0.071), nor that the strategy works or has a causal effect.

## Reading checklist

A final check is pre-registration: write the hypothesis, test and stopping rule before seeing the data. Without it, the p-value is chosen after many looks. Report the number of tests and the full specification; a significant result from an unregistered search is a hypothesis, not a finding.

## Further check

Before applying “Hypothesis Testing and Practical Significance”, test the weakest link between “hypothesis testing” and “p-value”. Write down the observable proxy, the direction of the causal link and the condition under which the link reverses. Then ask whether the data are measured at the same frequency and definition as the decision, and whether a cost or lag sits between the signal and the outcome. If the chain cannot be stated without hand-waving, the result is a description, not a usable claim. Run one counterexample and one stress case before extending the conclusion to another market, period or population.


### Decision sheet: hypothesis testing, p-value and significance level on one table

This research sheet starts with whether the question can be falsified. For “Hypothesis Testing and Practical Significance”, write “hypothesis testing”, “p-value” and “significance level” as question, identification strategy and observable result; if the three do not close, do not start collecting data. This is a research article: separate the question, the identification strategy and the reproducible result.

First, the definition and measurement of hypothesis testing: unit, sample, window, and how missing values are handled. “treating correlation as causation” often turns correlation into causation. Ask whether the indicator can be measured independently, and whether it and p-value sit at the same level.

Next, the scope relationship between p-value and significance level: are they at the same level, in the same unit and at the same point in time? Then ask about the sample, the control group and confounders. Without an identification strategy, a regression coefficient is a description, not a causal effect.

RES-012: Then, the example or reproduction: copy the original values, units, sample and steps into one table, recompute once, then change one parameter. If the result holds only under one coding choice, the measurement is more important than the conclusion; keep the data version, code and filter rules.

RES-012: Finally, the refutation: if significance level disappears under another sample, period or measure, what remains of the mechanism? Write the failure condition into the sheet so readers know where the conclusion can travel.

RES-012: Bring sample selection back. Survivorship bias, missing values, definition changes and multiple comparisons can inflate significance. Write how the data entered, then how the model was chosen, and only then the coefficient and interval.

RES-012: If only one line can survive, keep the reproduction condition for significance level: which data, which steps, which magnitude. Compress the rest, but not this line; it decides whether a reader can independently redo the study.

RES-012: This sheet is not a one-off exercise. Whenever a new number appears, return to the hypothesis testing or significance level cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

RES-012: When archiving the sheet for “Hypothesis Testing and Practical Significance”, write the hypothesis testing and significance level headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

RES-012: How to use the source: see the full citation at the end of the article. It supports the method or definition, not your identification or reproduction. Cite author, title, year and access date in full, and do not treat a secondary review as raw data.

## Boundary case: one test versus many tests

The baseline is n = 36, mean 1.20% per month, standard deviation 2.40 points, standard error 0.40, t = 3.00, two-sided p ≈ 0.005. If only one pre-specified hypothesis is tested, reject H0 at the 5% level; but p = 0.005 is not the probability that H0 is true, nor the probability that the effect is large.

Test five independent strategies, each at 5%, and the chance of at least one false positive is about 1 - 0.95⁵ = 22.6%. Bonferroni correction lowers each threshold to 0.05/5 = 0.01; the article's p = 0.005 still passes. Test 20 strategies and the threshold falls to 0.0025; the same p = 0.005 no longer passes. The data did not change; the conclusion changed with the number of tests.

| Number of tests | Per-test α | Chance of at least one false positive | Adjusted threshold | Is p = 0.005 significant? |
| ---: | ---: | ---: | ---: | --- |
| 1 | 5% | 5.0% | 5% | Yes |
| 5 | 5% | 22.6% | 1.0% | Yes |
| 20 | 5% | 64.2% | 0.25% | No |

Practical significance is separate. The 0.60% economic threshold gives a one-sided p ≈ 0.071, so the data cannot reject “μ ≤ 0.60%” at 5%; being statistically different from zero is not the same as reaching a threshold worth acting on. If the sample grows to 100 with the same mean and standard deviation, SE falls to 0.24 and t = 5.00; 0.60% then falls outside the 95% interval, and the practical conclusion changes.

The boundaries: report α, the number of tests, sample size, and the economic threshold together; a p-value is not an effect size or proof of causation. A bare “significant” without the number of attempts and the threshold cannot tell a discovery from a selected coincidence.

## Related

- Continue with: Sampling and Confidence Intervals: Case Study on "Confidence Intervals" and "Hypothesis Testing" (RES-053).
- Required prerequisite: Sampling and Confidence Intervals (RES-011).
- Related reading: Probability Distributions, Expectation and Variance (RES-009), Sampling and Confidence Intervals (RES-011), Introduction to Linear Regression (RES-013).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Reading and review

A p-value is the probability of seeing a result at least this extreme if the null is true, not the probability that the null is true. A 5% significance level is an ex-ante error threshold; multiple tests inflate type-I error, and a large sample can make a trivial difference significant. Practical meaning needs effect size, confidence interval and decision cost: a statistically significant 0.1% difference may not justify action. Report the estimate, interval, number of tests and missing-data treatment together. Public references for the institutional definitions are cited [4]; all worked numbers are teaching assumptions.


## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Hypothesis Testing and Practical Significance: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Hypothesis Testing and Practical Significance — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Hypothesis Testing and Practical Significance: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Hypothesis</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">testing treats…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Hypothesis</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">testing treats</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">“no distinction”</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> as the null</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and asks if the…</text>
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
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">n | 36 | |</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Sample mean |…</text>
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
  <figcaption>Figure 2: Hypothesis Testing and Practical Significance — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Hypothesis Testing and Practical Significance: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Hypothesis Testing and Practical Significance: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">p-values depend on the</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">design and model; they do</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">not measure effect size,</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">economic value or causation.…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Using a hypothetical</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">36-month sample: mean</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">1.20%, standard deviation</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">2.40%.…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Hypothesis Testing and Practical Significance — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Hypothesis Testing and Practical Significance: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Hypothesis Testing and Practical Significance: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Hypothesis testing</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">treats “no difference…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">p-values depend on</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the design and…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Using a hypothetical 36-month</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">sample: mean 1.20%, standard…</text>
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
  <figcaption>Figure 4: Hypothesis Testing and Practical Significance — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. Does p = 0.04 mean the effect is important?
2. As the sample grows, how does p change? Does practical significance follow?
3. Explain α and β, and why a fixed sample cannot reduce both at once.
4. Explain the causal chain between “hypothesis testing” and “p-value” with the article's framework, and name one observable indicator.
5. In "Hypothesis Testing and Practical Significance": Change the base-case number to another value, recompute once, and explain the direction and size of the result.
6. **Source check.** Return to source [1], Introductory Statistics 2e, 9.1 Null and Alternative Hypotheses, and locate one checkable fact about "hypothesis testing" used in "Hypothesis Testing and Practical Significance". Record its publication date and definition; if the figure were later revised, identify which conclusion in the article would need rewriting.
7. **Misreading repair.** Choose one common misreading about "hypothesis testing" from the boundaries section, and show with a counterexample or an order-of-magnitude estimate why it fails.
8. **Source check (advanced).** In "Hypothesis Testing and Practical Significance", which claim does registered core source [1] ("Introductory Statistics 2e, 9.1 Null and Alternative Hypotheses") support? State the claim and give two checks for the source's currency and definition.
9. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Sampling and Confidence Intervals (RES-011). Using the core concepts of "Hypothesis Testing and Practical Significance", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
10. **Concept check.** In 2–3 sentences, explain the core concept of "Hypothesis Testing and Practical Significance" and state one assumption or boundary.
11. **Figure check.** Read Figure 1 of "Hypothesis Testing and Practical Significance": Statistical significance and practical significance are two different lines. Describe what it shows (object, unit or sample) and one relationship visible in it.

<details>
<summary>Suggested answers</summary>

**1.** No. The p-value is the chance of the observed or a more extreme result under H0; importance depends on effect size, interval and costs.

**2.** A larger sample lowers SE, raises t and lowers p; practical significance depends on the threshold, not p alone.

**3.** α is the chance of rejecting a true null; β the chance of not rejecting a false null. Lowering α raises β at fixed n; reducing both needs more data.

**8.** Reference answer: source [1] is OpenStax, "Introductory Statistics 2e, 9.1 Null and Alternative Hypotheses" (https://openstax.org/books/introductory-statistics-2e/pages/9-1-null-and-alternative-hypotheses, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**9.** Reference answer: Required prerequisite: Sampling and Confidence Intervals (RES-011). In light of the article's core idea: Hypothesis testing treats “no difference” as the null and asks whether the sample supports rejecting it; a small p-value means the data are inconsistent with the null, not that the effect i… Also state the boundary or counterexample: Hypothesis testing treats “no difference” as the null and asks whether the sample supports rejecting it; a small p-value means the data are inconsistent with the null, not that the effect i… The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**10.** Reference answer: Hypothesis testing treats “no difference” as the null and asks whether the sample supports rejecting it; a small p-value means the data are inconsistent with the null, not that the effect i…

**11.** Reference answer — Figure 1, "Statistical significance and practical significance are two different lines". Caption: Figure 1: three positions on one scale - the null value 0, the pre-set practical threshold of 0.60% per month and the sample mean of 1.20% (16 pixels per 0.1). The statistic t = 1.20 ÷ 0.40 = 3.00 at df = 35 says a zero effect is unlikely; the threshold line is a reminder that significance still has to be compared with what is worth acting on. Numbers are teaching assumptions.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-012-01"></div>

<div data-photo="PH-RES-012-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | The null hypothesis is usually a statement of no difference; the alternative is contradictory to it; the null is rejected only when the sample data favour the alternative. |
| [2] OpenStax | α is the probability of rejecting a true null (Type I error); β is the probability of not rejecting a false null (Type II error); power is 1−β. |
| [3] National Institute of Standards and Technology | A statistical test uses a null and an alternative hypothesis to make a quantitative decision; the significance level α is the risk of rejecting a true null; β is determined by the size of the real discrepancy, small discrepancies are harder to detect, and β rises as α falls. |
| [4] OpenStax | Used to check the public definition or institutional background for “hypothesis testing” and “p-value”; all worked numbers remain teaching assumptions. |
| [5] NIST | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] OECD | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Statistical performance indicators (SPI): Pillar 5 data infrastructure score (scale 0-100)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Vietnam, grade 5, Mathematics - Level 1, scores in indicated level (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Vietnam, grade 5, Reading - Level 1, scores in indicated level (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Georgia, grade 9, Language, students in lowest level (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Georgia, grade 9, Mathematics, students in lowest level (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Illowsky, Barbara, and Susan Dean. *Introductory Statistics 2e*, “9.1 Null and Alternative Hypotheses.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/9-1-null-and-alternative-hypotheses> (accessed 2026-10-30)
2. Illowsky, Barbara, and Susan Dean. *Introductory Statistics 2e*, “9.2 Outcomes and the Type I and Type II Errors.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/9-2-outcomes-and-the-type-i-and-type-ii-errors> (accessed 2026-10-30)
3. NIST/SEMATECH. *e-Handbook of Statistical Methods*, “7.1.3 What are statistical tests?” U.S. Government work (public domain). <https://www.itl.nist.gov/div898/handbook/prc/section1/prc13.htm> (accessed 2026-10-30)
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/> (accessed 2026-11-25)
6. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-11-25)
7. World Bank. *Statistical performance indicators (SPI): Pillar 5 data infrastructure score (scale 0-100) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IQ.SPI.PIL5> (accessed 2026-12-19)
8. World Bank. *National assessment for learning outcomes in Vietnam, grade 5, Mathematics - Level 1, scores in indicated level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.1_VNM.LEAR.TEST.5.MAT1> (accessed 2026-12-19)
9. World Bank. *National assessment for learning outcomes in Vietnam, grade 5, Reading - Level 1, scores in indicated level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.1_VNM.LEAR.TEST.5.READ1> (accessed 2026-12-19)
10. World Bank. *National assessment for learning outcomes in Georgia, grade 9, Language, students in lowest level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.10_GEO.LEAR.TEST.9.LANG.LOWEST> (accessed 2026-12-19)
11. World Bank. *National assessment for learning outcomes in Georgia, grade 9, Mathematics, students in lowest level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.11_GEO.LEAR.TEST.9.MAT.LOWEST> (accessed 2026-12-19)
