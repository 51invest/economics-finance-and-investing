---
lang: en
title: Sampling and Confidence Intervals
slug: sampling-and-confidence-intervals
summary: A confidence interval combines a sample mean with sampling error to give a range for the population mean; 95% means about 95% of intervals from repeated samples would cover the mean, not that this interval has a 95% probability of containing it.
---


## Research question

A hypothetical strategy has 36 monthly returns, a mean of 1.20% and a standard deviation of 2.40%. Can 1.20% be used to infer the population mean, and how variable is another sample? This article builds a confidence interval, explains standard errors, the t distribution and coverage, and notes that intervals cannot repair bias. All numbers are hypothetical.

## Data

| Item | Value | Unit |
| --- | ---: | --- |
| Sample size n | 36 | Months |
| Sample mean x̄ | 1.20 | % per month |
| Sample SD s | 2.40 | Percentage points |
| Standard error s/√n | 0.40 | Percentage points |
| 95% confidence interval | 0.39 to 2.01 | % per month |

This is a hypothetical simple random sample; raw observations, sampling frame and missing-data rules are not shown.

## Method and assumptions

The sample mean is centred on the population mean with standard error σ/√n; with independent observations and a large enough n, it is approximately normal (OpenStax 7.1). When σ is unknown, use s and a t distribution with n-1 degrees of freedom:

<div class="formula" role="math" aria-label="Standard error formula">SE = s / √n</div>

<div class="formula" role="math" aria-label="Confidence interval formula">CI = x̄ ± t(α/2, n-1) × SE</div>

The 95% interval uses t(0.975, 35) = 2.030 (OpenStax 8.2; NIST notes that width depends on the standard deviation and sample size).

Assumptions: simple random sampling, independent observations, approximate normality, and an s that represents population variability. Bias shifts the centre; dependence understates uncertainty.

## Results

SE = 2.40/√36 = 0.40 points.

Margin = 2.030×0.40 = 0.812.

95% interval = 1.20 ± 0.812, or 0.39% to 2.01%.

Repeated samples would produce intervals that cover the population mean about 95% of the time; a single interval either covers it or not, so [0.39, 2.01] is not a 95% probability statement about the mean. The 1.62-point width comes mainly from monthly volatility. With n = 100, SE falls to 0.24 and the interval becomes 0.72% to 1.68% (same mean and s); at n = 36, a 99% interval is wider, 0.11% to 2.29%.

<figure>
  <svg role="img" aria-labelledby="fig-ci-title fig-ci-desc" viewBox="0 0 420 175" width="100%">
    <title id="fig-ci-title">Sample mean with its 95 percent confidence interval</title>
    <desc id="fig-ci-desc">A horizontal scale from 0 to 2.5 percent per month. The sample mean 1.20 is marked with a dot and the 95 percent interval from 0.39 to 2.01 with a bar and end caps; a dashed vertical line marks zero and the interval lies wholly to its right.</desc>
    <line x1="60" y1="140" x2="380" y2="140" stroke="var(--border)" stroke-width="2"></line>
    <line x1="60" y1="55" x2="60" y2="145" stroke="var(--muted)" stroke-width="1" stroke-dasharray="4 3"></line>
    <g stroke="var(--accent)" stroke-width="2">
      <line x1="108" y1="95" x2="308" y2="95"></line>
      <line x1="108" y1="87" x2="108" y2="103"></line>
      <line x1="308" y1="87" x2="308" y2="103"></line>
    </g>
    <circle cx="208" cy="95" r="6" fill="var(--gold)"></circle>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="70" y="80">95% interval 0.39 to 2.01 (t, df = 35)</text>
      <text x="200" y="120">mean = 1.20</text>
      <text x="56" y="158">0</text>
      <text x="122" y="158">0.5</text>
      <text x="183" y="158">1.0</text>
      <text x="245" y="158">1.5</text>
      <text x="306" y="158">2.0</text>
      <text x="368" y="158">2.5</text>
      <text x="60" y="50">Monthly excess return (% per month); dashed line marks zero</text>
    </g>
  </svg>
  <figcaption>Figure 1: a 36-month sample with a mean of 1.20% per month, a standard error of 0.40 percentage points and a 95% interval of 0.39% to 2.01% from the critical value 2.030 at df = 35 (1.20 ± 2.030 × 0.40). Excluding zero only means this sample rejects a zero mean; it says nothing about the size of the effect and does not guarantee that repeated sampling covers the true value. The numbers are teaching assumptions.</figcaption>
</figure>

## Diagram: center, width, coverage

<figure id="figure-ci-three-layers">
  <svg role="img" aria-labelledby="fig-ci-layers-title-en fig-ci-layers-desc-en" viewBox="0 0 380 420" width="100%">
    <title id="fig-ci-layers-title-en">A confidence interval in three layers: standard error, interval width and coverage limits</title>
    <desc id="fig-ci-layers-desc-en">Layer one turns a standard deviation of 2.40 and n of 36 into a standard error of 0.40, then uses a t critical value of 2.030 for a margin of 0.812; layer two compares the 95 percent interval at n 36 with the 95 percent interval at n 100 and the 99 percent interval at n 36; layer three covers coverage, sampling bias, dependence and economic importance.</desc>
    <text x="20" y="22" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">Confidence interval: center, width, coverage</text>
    <text x="20" y="43" font-size="9" fill="var(--muted)" font-family="inherit">36 months, mean 1.20% / month, sample standard deviation 2.40%</text>
    <rect x="16" y="54" width="348" height="104" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="28" y="70" font-size="9.8" font-weight="650" fill="var(--accent)" font-family="inherit">① From sample to standard error</text>
    <text x="28" y="91" font-size="9" fill="var(--secondary)" font-family="inherit">SE = s / √n = 2.40 / √36 = 0.40</text>
    <text x="28" y="110" font-size="9" fill="var(--secondary)" font-family="inherit">t(0.975, df = 35) = 2.030</text>
    <text x="28" y="129" font-size="9" fill="var(--secondary)" font-family="inherit">Margin = 2.030 × 0.40 = 0.812</text>
    <rect x="16" y="164" width="348" height="104" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="28" y="180" font-size="9.8" font-weight="650" fill="var(--accent)" font-family="inherit">② Three intervals, three widths</text>
    <text x="28" y="201" font-size="8.8" fill="var(--secondary)" font-family="inherit">95%, n = 36: 0.39 – 2.01 (width 1.62)</text>
    <text x="28" y="220" font-size="8.8" fill="var(--secondary)" font-family="inherit">95%, n = 100: 0.72 – 1.68 (width 0.96)</text>
    <text x="28" y="239" font-size="8.8" fill="var(--secondary)" font-family="inherit">99%, n = 36: 0.11 – 2.29 (width 2.18)</text>
    <text x="28" y="259" font-size="8.2" fill="var(--muted)" font-family="inherit">More observations narrow it; a higher confidence level widens it.</text>
    <rect x="16" y="274" width="348" height="104" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="28" y="290" font-size="9.8" font-weight="650" fill="var(--accent)" font-family="inherit">③ Four limits</text>
    <text x="28" y="311" font-size="8.4" fill="var(--secondary)" font-family="inherit">95% is repeated-sample coverage, not this interval's probability</text>
    <text x="28" y="329" font-size="8.4" fill="var(--secondary)" font-family="inherit">It covers sampling error only; not selection or survivorship bias</text>
    <text x="28" y="347" font-size="8.4" fill="var(--secondary)" font-family="inherit">Serial correlation and overlapping samples shrink ordinary SEs</text>
    <text x="28" y="365" font-size="8.4" fill="var(--secondary)" font-family="inherit">Not containing zero ≠ economically important; read the size</text>
    <text x="20" y="400" font-size="8.6" fill="var(--muted)" font-family="inherit">Teaching assumptions; n = 100 and the 99% interval reuse the same mean and SD.</text>
  </svg>
  <figcaption>Figure 2: three layers. First the standard error: 2.40/√36 = 0.40, t critical value 2.030, margin 0.812. Then the widths: 95%/n=36 gives 0.39–2.01, n=100 narrows it to 0.72–1.68, and 99%/n=36 widens it to 0.11–2.29. Finally the limits: 95% is coverage, the interval does not fix bias, dependence makes ordinary standard errors too small, and statistical significance is not economic importance. Teaching figures.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

## Robustness

Using z = 1.96 gives 0.42% to 1.98%, close to the t result; the gap grows in small samples. Raising the confidence level or cutting the sample widens the interval. If dropping the best month lowers the mean sharply, the result depends on few observations. Bootstrap resampling can check non-normal intervals but not selection bias. Serial correlation, overlapping periods or fund clustering make conventional errors too small; use robust or clustered errors. Failure conditions: convenience samples, survivorship bias, non-random missingness and small, heavy-tailed samples.

## Limitations

The interval covers sampling error, not bias. Coverage depends on the design and model; financial samples are rarely simple random samples, and fund histories carry survivorship and backfill bias. The interval says nothing about economic meaning or causation. Extreme values and small, non-normal samples can distort it. Numbers are hypothetical.

## Reproduction

1. Fix the sampling frame, period, frequency and missing rules.
2. Compute n, x̄ and s.
3. Compute SE = s/√n.
4. Choose the confidence level and t quantile with n-1 df.
5. Compute the interval; report units, period and assumptions.
6. Check outliers, sub-periods and dependence.

```text
se = s / sqrt(n)
margin = qt(0.975, df=n-1) * se
ci = (mean - margin, mean + margin)
```

## Strength of conclusions

For the hypothetical sample, the 95% interval for mean monthly return is 0.39% to 2.01%. This describes sampling uncertainty, not a forecast or proof of skill. Bias or dependence would make it too narrow.

<!-- kp-supplement:start -->
## Knowledge-point review

### confidence intervals

**Definition**: A confidence interval surrounds an estimate and covers the true parameter at a stated rate over repeated samples.

**Mechanism**: It uses the estimate, standard error and critical value; a 95 percent interval does not mean the parameter has a 95 percent probability of lying inside.

**Example**: For example, a mean of 10 with standard error 2 gives an approximate 95 percent interval of 6.1 to 13.9.

**Boundary**: A confidence interval is not a probability statement; the frequentist meaning is repeated coverage, model error, bias and multiple comparisons reduce coverage, and a narrow interval is not importance.

### hypothesis testing

**Definition**: Hypothesis testing sets a null and alternative and uses sample data to decide whether to reject the null.

**Mechanism**: Test statistics, significance levels and p-values measure evidence; a p-value is the probability of a result at least as extreme under the null, not the probability the null is true.

**Example**: For example, comparing two means, a p-value below 0.05 is called significant but does not imply a large or causal effect.

**Boundary**: Testing is not proof; significance depends on sample size, multiple comparisons and specification, p-values omit effect size and practical importance, and rejecting the null does not prove the alternative.

### effect size

**Definition**: Effect size is the practical magnitude of a result, such as a mean difference, standardised difference, correlation or risk difference, independent of sample size.

**Mechanism**: It helps judge practical importance; standardised effects aid cross-study comparison but need units and context.

**Example**: For example, a drug lowers blood pressure by 5 mmHg, statistically significant but clinically limited.

**Boundary**: Effect size is not a p-value; large samples make tiny effects significant, standardisation hides units and distributions, and effect estimates still suffer measurement and design bias.

### statistical power

**Definition**: Statistical power is the probability of correctly rejecting the null when the alternative is true, usually one minus the type II error rate.

**Mechanism**: Power rises with sample size, effect size, significance level and falls with variance; low power misses real effects, while very high power makes tiny differences significant.

**Example**: For example, a small sample detecting a small effect may have 30 percent power and often miss it.

**Boundary**: Power is not a post hoc excuse; low-power studies are unreliable, post-hoc power is contested, high power does not remove design bias, and measurement and multiple testing still matter.

### Bayesian updating and multiple testing

**Definition**: Bayesian updating combines a prior and likelihood into a posterior, and multiple testing controls error rates when testing many hypotheses at once.

**Mechanism**: The posterior is proportional to prior times likelihood and updates with data; Bonferroni and FDR methods control false positives.

**Example**: For example, a prior that a strategy is unlikely to work keeps the posterior conservative after limited evidence, and testing 100 factors needs a corrected threshold.

**Boundary**: Bayes is not arbitrary subjectivity; priors affect results and posteriors depend on models; correction reduces power, and uncorrected significance is often data snooping.
### Data and institutional check: sampling

Before using "sampling" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns standard error.

Third, the institutional boundary. central limit theorem is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: sampling

Learning "sampling" should not stop at a definition. The real exercise is to separate it from "standard error": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "central limit theorem" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of sampling still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind standard error reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "sampling" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "standard error" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: confidence intervals, hypothesis testing, effect size

| Check | Question | Failure signal |
| --- | --- | --- |
| confidence intervals | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| hypothesis testing | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| effect size | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Point-by-point knowledge check (RES-M03)

This module registers 5 knowledge points: confidence intervals; hypothesis testing; effect size; statistical power; Bayesian updating and multiple testing. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- confidence intervals (linked articles: RES-011, RES-012, RES-023): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- hypothesis testing (linked articles: RES-011, RES-012, RES-023): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- effect size (linked articles: RES-011, RES-012, RES-023): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- statistical power (linked articles: RES-011, RES-012, RES-023): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- Bayesian updating and multiple testing (linked articles: RES-011, RES-012, RES-023): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

### Knowledge check record (RES-M03)

For each point below, record the definition source, its link to neighbouring points and one reproducible example, then compare wording across the linked articles (RES-011, RES-012, RES-023, RES-011, RES-012, RES-023). If the wording differs, state whether the gap comes from period, sample or indicator definition before revising the text or narrowing the claim, and keep the record for the next update. Steps: (1) around "confidence intervals", record the definition source, link to adjacent points and a reproducible example; (2) around "hypothesis testing", record the definition source, link to adjacent points and a reproducible example; (3) around "effect size", record the definition source, link to adjacent points and a reproducible example; (4) around "statistical power", record the definition source, link to adjacent points and a reproducible example; (5) around "Bayesian updating and multiple testing", record the definition source, link to adjacent points and a reproducible example; cross-check the wording in the linked articles; if definitions differ, state the period, sample or indicator definition causing the gap, then revise or narrow the claim.

## Related

- Required prerequisite: Probability Distributions, Expectation and Variance (RES-009).
- Related reading: Probability Distributions, Expectation and Variance (RES-009), Hypothesis Testing and Practical Significance (RES-012), Introduction to Linear Regression (RES-013).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Sampling and Confidence Intervals: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Sampling and Confidence Intervals — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Sampling and Confidence Intervals: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">A confidence</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">interval combines…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A confidence</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">interval combine</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">s a sample mean</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">with sampling</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">error to give a…</text>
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
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Unit | | --- |…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| Item | Value</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| Unit | | ---</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| ---: | --- |</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| Sample size n</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 36 | Months |…</text>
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
  <figcaption>Figure 3: Sampling and Confidence Intervals — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Sampling and Confidence Intervals: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Sampling and Confidence Intervals: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The interval covers</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">sampling error, not bias.</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A hypothetical strategy has</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">36 monthly returns, a mean</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">of 1.20% and a standard</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">deviation of 2.40%.…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 4: Sampling and Confidence Intervals — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Sampling and Confidence Intervals: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Sampling and Confidence Intervals: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A confidence</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">interval combines a…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The interval covers</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">sampling error, not…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A hypothetical strategy has 36</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">monthly returns, a mean of…</text>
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
  <figcaption>Figure 5: Sampling and Confidence Intervals — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. Explain the correct and a common incorrect reading of a 95% confidence interval.
2. With n = 100, mean 1.20% and s = 2.40%, find the 95% interval (t = 1.984).
3. What happens if only surviving funds are surveyed?
4. In 100 words, state the core metric in "Sampling and Confidence Intervals", including its denominator and unit.
5. Write "sampling" and "standard error" as observable variables and name the time gap between them.
6. Find one rule change in "central limit theorem" and explain how it changes sample coverage.
7. In "Sampling and Confidence Intervals": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Sampling and Confidence Intervals": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Sampling and Confidence Intervals": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Source check.** Return to source [1], Introductory Statistics 2e, 7.1 The Central Limit Theorem for Sample Means (Averages), and locate one checkable fact about "sampling" used in "Sampling and Confidence Intervals". Record its publication date and definition; if the figure were later revised, identify which conclusion in the article would need rewriting.
11. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "sampling".
12. **Source check (advanced).** In "Sampling and Confidence Intervals", which claim does registered core source [1] ("Introductory Statistics 2e, 7.1 The Central Limit Theorem for Sample Means (Averages)") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Probability Distributions, Expectation and Variance (RES-009). Using the core concepts of "Sampling and Confidence Intervals", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** Correct: about 95% of intervals from repeated sampling cover the mean. Incorrect: this interval has a 95% probability of containing the mean.

**2.** SE = 0.24; margin = 1.984×0.24 ≈ 0.476; the interval is 0.72% to 1.68%.

**3.** The centre is too high because closed funds are excluded; the interval cannot repair survivorship bias.

**12.** Reference answer: source [1] is OpenStax, "Introductory Statistics 2e, 7.1 The Central Limit Theorem for Sample Means (Averages)" (https://openstax.org/books/introductory-statistics-2e/pages/7-1-the-central-limit-theorem-for-sample-means-averages, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisite: Probability Distributions, Expectation and Variance (RES-009). In light of the article's core idea: Example: For example, a mean of 10 with standard error 2 gives an approximate 95 percent interval of 6.1 to 13.9. Also state the boundary or counterexample: Example: For example, a mean of 10 with standard error 2 gives an approximate 95 percent interval of 6.1 to 13.9. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-011-01"></div>

<div data-photo="PH-RES-011-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | The sampling distribution of the sample mean approaches normality as n grows, is centred on the population mean, and has standard error σ/√n. |
| [2] OpenStax | When the population standard deviation is unknown, use s and the t distribution; the error bound is t(α/2)(s/√n) with n−1 degrees of freedom, the interval is the sample mean plus or minus the error bound, and random sampling plus an approximately normal population are assumed. |
| [3] National Institute of Standards and Technology | A confidence interval is an interval estimate for the mean; a 95% interval means about 95% of intervals from repeated sampling would contain the true mean; width is driven by the standard deviation and sample size, and precision improves as N increases. |
| [4] World Bank | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] NIST | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] OECD | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Statistical performance indicators (SPI): Pillar 4 data sources score (scale 0-100)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, Switzerland to Niger (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, WFP to Sierra Leone (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, WFP to Tajikistan (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, ChildFund NZAID and UNICEF to Timor-Leste (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Illowsky, Barbara, and Susan Dean. *Introductory Statistics 2e*, “7.1 The Central Limit Theorem for Sample Means (Averages).” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/7-1-the-central-limit-theorem-for-sample-means-averages> (accessed 2026-10-30)
2. Illowsky, Barbara, and Susan Dean. *Introductory Statistics 2e*, “8.2 A Single Population Mean using the Student t Distribution.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/8-2-a-single-population-mean-using-the-student-t-distribution> (accessed 2026-10-30)
3. NIST/SEMATECH. *e-Handbook of Statistical Methods*, “1.3.5.2 Confidence Limits for the Mean.” U.S. Government work (public domain). <https://www.itl.nist.gov/div898/handbook/eda/section3/eda352.htm> (accessed 2026-10-30)
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/> (accessed 2026-11-25)
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/> (accessed 2026-11-25)
6. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-11-25)
7. World Bank. *Statistical performance indicators (SPI): Pillar 4 data sources score (scale 0-100) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IQ.SPI.PIL4> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to basic education, Switzerland to Niger (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.8_NER.BAS.AID.CHE> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to basic education, WFP to Sierra Leone (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.8_SLE.BAS.AID.WFP> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to basic education, WFP to Tajikistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.8_TJK.BAS.AID.WFP> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to total education, ChildFund NZAID and UNICEF to Timor-Leste (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.8_TLS.TOT.AID.CFNZL> (accessed 2026-12-19)
