---
lang: en
title: Probability Distributions, Expectation and Variance
slug: probability-distributions-expectation-and-variance
summary: A probability distribution assigns a probability to each possible outcome; expectation is the long-run average, while variance and standard deviation measure dispersion. They describe an assumed distribution, not the next outcome.
---


## Research question

A hypothetical monthly return has three outcomes: -2%, 0% and +4%, with probabilities 0.25, 0.45 and 0.30. What is the average outcome and how wide is the dispersion? Does an expected value of 0.70% mean next month will return 0.70%? This article separates the distribution, expectation and variance, and states what they can and cannot answer. All numbers are teaching hypotheticals, not real fund data.

## Data

| Outcome x (%) | Probability P(x) | Note |
| ---: | ---: | --- |
| -2 | 0.25 | Loss |
| 0 | 0.45 | Flat |
| +4 | 0.30 | Gain |
| Total | 1.00 | Must sum to 1 |

Outcomes are mutually exclusive and exhaustive; probabilities sum to 1.00. They are assumed, not historical frequencies.

## Method and assumptions

A discrete random variable X lists each value and its probability; probabilities lie between 0 and 1 and sum to 1 (OpenStax 4.1). The expected value is the probability-weighted average:

<div class="formula" role="math" aria-label="Expected value equals the sum of each outcome times its probability">μ = Σ x · P(x)</div>

Variance is the probability-weighted average of squared deviations:

<div class="formula" role="math" aria-label="Variance equals the sum of squared deviations from the mean times their probabilities">σ² = Σ (x - μ)² · P(x)</div>

The standard deviation is its square root, in percentage points (OpenStax 4.2; NIST defines variance as average squared distance from the mean).

Key assumptions: outcomes are mutually exclusive and exhaustive; probabilities are known and stable over the period; observations are independent and identically distributed; the horizon is one period. Expectation is a long-run average, not the most likely outcome, and need not occur.

## Results

μ = 0.25×(-2) + 0.45×0 + 0.30×4 = 0.70 (%).

σ² = 0.25×(-2.70)² + 0.45×(-0.70)² + 0.30×(3.30)² = 1.8225 + 0.2205 + 3.2670 = 5.31 (%²).

σ = √5.31 ≈ 2.30 (percentage points).

The expected 0.70% is not one of the three possible outcomes; 0% is most likely (45%) and the loss probability is 25%. Variance is in squared percentage points and cannot be compared directly with a return, so the 2.30-percentage-point standard deviation is reported as well. Reporting only the expectation hides the 25% loss probability and the 2.30-point dispersion.

<figure>
  <svg role="img" aria-labelledby="fig-dist-title fig-dist-desc" viewBox="0 0 420 228" width="100%">
    <title id="fig-dist-title">A three-outcome probability distribution</title>
    <desc id="fig-dist-desc">The horizontal axis is the outcome x in percent per month with ticks at minus two, zero and plus four; the vertical axis is probability on a zero baseline. Minus two carries 0.25, zero carries 0.45 and plus four carries 0.30, and the three sum to one.</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="78" y="150" width="44" height="30" fill="var(--accent)" opacity="0.6"></rect>
    <rect x="158" y="126" width="44" height="54" fill="var(--accent)" opacity="0.8"></rect>
    <rect x="318" y="144" width="44" height="36" fill="var(--gold)" opacity="0.85"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">Probability (zero baseline, 1.2 px per 0.01)</text>
      <text x="86" y="146">0.25</text>
      <text x="166" y="122">0.45</text>
      <text x="326" y="140">0.30</text>
      <text x="84" y="198">−2</text>
      <text x="176" y="198">0</text>
      <text x="336" y="198">+4</text>
      <text x="60" y="36">outcome x (% per month); 0.25 + 0.45 + 0.30 = 1.00</text>
      <text x="226" y="104">space between bars means</text><text x="226" y="118">no such outcome, not missing probability</text><text x="60" y="220">The 0.70% expectation is not one of the three outcomes and is not drawn as a bar</text>
    </g>
  </svg>
  <figcaption>Figure 1: the three-point teaching distribution. Bars sit at their outcome values with spacing proportional to the differences (-2, 0, +4) and rise from a zero probability baseline at 1.2 pixels per 0.01. The probabilities sum to exactly 1.00; the distribution is not symmetric - the +4 bar is taller than the -2 bar, which is why the expectation lands to the right of zero. Numbers are teaching assumptions.</figcaption>
</figure>

## Robustness

With probabilities 0.20, 0.50 and 0.30, expectation rises to 0.80% and variance falls to 4.96 %²; values are assumption-sensitive. Adding a -10% tail outcome and scaling the others raises variance sharply; NIST notes that heavy tails distort the standard deviation. With 36 independent observations, the standard error would be about 2.30/√36 ≈ 0.38 points — sampling uncertainty, not distribution dispersion; sampling design and interval estimation follow the main article Sampling and Confidence Intervals (RES-011). If months are correlated, 12-month variance is not 12 times the monthly variance; joint movement of two series is covered in the main article Covariance and Correlation (RES-010).

## Limitations

Probabilities are unknown and change with institutions, market conditions and investor behaviour; historical frequencies are not future probabilities. Returns are often skewed and heavy-tailed; variance penalises upside and downside equally and ignores the order of losses. Expectation and variance omit tail losses, path dependence, liquidity and costs. Sample estimates face survivorship bias and multiple testing. The numbers are hypothetical and are not an assessment of any fund.

## Reproduction

1. List mutually exclusive, exhaustive outcomes; check probabilities sum to 1.
2. Compute μ.
3. Weight squared deviations by probability and sum for variance.
4. Take the square root and state the units (notation follows the main article Data Units and Statistical Definitions, RES-001).
5. Report probability source, sample size, period and independence.

```text
x = [-2, 0, 4]
p = [0.25, 0.45, 0.30]
mu = sum(xi * pi for xi, pi in zip(x, p))
var = sum(pi * (xi - mu) ** 2 for xi, pi in zip(x, p))
sd = var ** 0.5
```

## Strength of conclusions

Under the assumed distribution, expectation is 0.70% and standard deviation 2.30 percentage points: a descriptive calculation, not an estimate, forecast or causal claim. Sample-based probabilities also need a sampling design and a confidence interval; judgement-based ones hold only under that judgement.

<!-- kp-supplement:start -->
## Knowledge-point review

### random variables

**Definition**: A random variable maps outcomes of a random experiment to numbers, either discrete or continuous.

**Mechanism**: Discrete variables take countable values, continuous ones take interval values with a density; distributions, expectation and variance describe behaviour.

**Example**: For example, a die roll is discrete and a daily stock return can be modelled as continuous.

**Boundary**: A random variable is not an arbitrary number; the probability model and sample space define meaning, continuous point probabilities are zero, and discretisation and truncation change distributions.

### probability distributions

**Definition**: A distribution describes probabilities or densities of a random variable, including normal, binomial, Poisson, uniform and heavy-tailed forms.

**Mechanism**: Mean, variance, skew and tail shape characterise it; normal approximates symmetric data, binomial counts successes, and heavy tails suit extremes.

**Example**: For example, repeated coin flips are binomial, while financial returns often have fat tails and skew that normal underestimates.

**Boundary**: Distribution is not a label; wrong assumptions understate risk, mixtures, truncation and time variation defeat one distribution, and fit does not prove the data-generating process.

### expectation

**Definition**: Expectation is the probability-weighted average of a random variable, the long-run average over repeated trials.

**Mechanism**: Discrete expectation sums values times probabilities, continuous uses an integral; expectation is linear, but the expectation of a product equals the product only under independence.

**Example**: For example, a fair die has expectation 3.5, and portfolio expected return is weights times asset expectations.

**Boundary**: Expectation is not the most likely outcome; under heavy tails it can be dominated by extremes or undefined, sample means converge slowly, and expectation is not a realisable return.

### variance

**Definition**: Variance is the average squared deviation from expectation, and standard deviation is its square root, measuring dispersion.

**Mechanism**: Higher variance means more volatility, standard deviation is interpretable in data units, and covariance and correlation extend variance to multiple variables.

**Example**: For example, two funds with equal average returns, the lower-variance one is less volatile.

**Boundary**: Variance is not complete risk; it treats upside and downside alike, ignores tails and skew, can understate extreme losses, and depends on sample and frequency.

### covariance

**Definition**: Covariance measures how two random variables deviate from their expectations together, and correlation is standardised covariance.

**Mechanism**: Positive covariance means co-movement, negative means opposite; correlation lies between −1 and 1 and is comparable across variables.

**Example**: For example, stocks and bonds are often negatively correlated, so diversification cuts volatility, while same-sector stocks covary highly.

**Boundary**: Covariance is not causation; correlation can come from common factors, spurious relations or nonlinearity, rises in crises, and estimates depend on samples and outliers.

### sampling

**Definition**: Sampling selects a subset of a population, using simple random, stratified, cluster or systematic methods.

**Mechanism**: Method determines representativeness and error; probability sampling allows standard errors, while non-probability sampling is prone to selection bias.

**Example**: For example, stratified sampling draws firms by sector share, and simple random sampling gives each unit equal chance.

**Boundary**: Sampling is not arbitrary data collection; poor coverage, survivorship and self-selection bias the sample, large size does not remove bias, and convenience samples cannot infer the population.

### estimation and uncertainty

**Definition**: Estimation infers population parameters from samples: a point estimate gives one value, while intervals and standard errors express uncertainty.

**Mechanism**: Common estimates include means, proportions, regression coefficients and variances; unbiasedness, consistency and efficiency evaluate estimators, and standard errors reflect sampling variation.

**Example**: For example, a sample mean estimates the population mean and standard error falls with larger samples.

**Boundary**: An estimate is not the truth; bias, model error and sampling variation cause deviation, and standard errors cover sampling uncertainty, not bias or misspecification.
### Data and institutional check: probability distribution

Before using "probability distribution" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns expected value.

Third, the institutional boundary. variance is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: probability distribution

Learning "probability distribution" should not stop at a definition. The real exercise is to separate it from "expected value": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "variance" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of probability distribution still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind expected value reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "probability distribution" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "expected value" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

### Point-by-point knowledge check (RES-M02)

This module registers 7 knowledge points: random variables; probability distributions; expectation; variance; covariance; sampling; estimation and uncertainty. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- random variables (linked articles: RES-009, RES-010): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- probability distributions (linked articles: RES-009, RES-010): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- expectation (linked articles: RES-009, RES-010): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- variance (linked articles: RES-009, RES-010): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- covariance (linked articles: RES-009, RES-010): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- sampling (linked articles: RES-009, RES-010): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- estimation and uncertainty (linked articles: RES-009, RES-010): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Required prerequisite: Data Units and Statistical Definitions (RES-001).
- Related reading: Covariance and Correlation (RES-010), Sampling and Confidence Intervals (RES-011).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Probability Distributions, Expectation and Variance: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Probability Distributions, Expectation and Variance — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Probability Distributions, Expectation and Variance: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">A probability</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">distribution…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A probability</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">distribution</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">assigns a</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">probability to</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">each possible…</text>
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
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">| Outcome x (%)</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">| Probability…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| Outcome x (%)</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| Probability</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">P(x) | Note | |</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">---: | ---: |</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">--- | | -2 |…</text>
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
  <figcaption>Figure 2: Probability Distributions, Expectation and Variance — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Probability Distributions, Expectation and Variance: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Probability Distributions, Expectation and Variance: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Probabilities are unknown</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and change with institutions</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">, market conditions and</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">investor behaviour…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A hypothetical monthly</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">return has three outcomes:</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">-2%, 0% and +4%, with</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">probabilities 0.25, 0.45…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Probability Distributions, Expectation and Variance — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Probability Distributions, Expectation and Variance: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Probability Distributions, Expectation and Variance: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A probability</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">distribution assigns…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Probabilities are</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">unknown and change…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A hypothetical monthly return</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">has three outcomes: -2%, 0% and…</text>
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
  <figcaption>Figure 4: Probability Distributions, Expectation and Variance — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. Change the probabilities to 0.20, 0.50 and 0.40. What is wrong?
2. If x = 0 with probability 0.6 and x = 10 with probability 0.4, find the expectation, variance and standard deviation.
3. Two distributions both have an expectation of 5%, with standard deviations of 1% and 8%. What does that mean for an investor?
4. In 100 words, state the core metric in "Probability Distributions, Expectation and Variance", including its denominator and unit.
5. Write "probability distribution" and "expected value" as observable variables and name the time gap between them.
6. Find one rule change in "variance" and explain how it changes sample coverage.
7. In "Probability Distributions, Expectation and Variance": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Probability Distributions, Expectation and Variance": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Probability Distributions, Expectation and Variance": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "probability distribution".
11. **Counterfactual arithmetic.** Choose one key parameter in "Probability Distributions, Expectation and Variance", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
12. **Source check (advanced).** In "Probability Distributions, Expectation and Variance", which claim does registered core source [1] ("Introductory Statistics 2e, 4.1 Probability Distribution Function (PDF) for a Discrete Random V…") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Data Units and Statistical Definitions (RES-001). Using the core concepts of "Probability Distributions, Expectation and Variance", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** They sum to 1.10, not 1; the probabilities must be re-allocated before this set can be used.

**2.** μ = 0.6×0 + 0.4×10 = 4; σ² = 0.6×(0-4)² + 0.4×(10-4)² = 9.6 + 14.4 = 24; σ = √24 ≈ 4.90.

**3.** With equal expectations, the second is more volatile and carries a higher risk of losses and large drawdowns; expectation alone does not describe risk, so combine it with the standard deviation, tail losses and personal constraints.

**12.** Reference answer: source [1] is OpenStax, "Introductory Statistics 2e, 4.1 Probability Distribution Function (PDF) for a Discrete Random Variable" (https://openstax.org/books/introductory-statistics-2e/pages/4-1-probability-distribution-function-pdf-for-a-discrete-random-variable, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisite: Data Units and Statistical Definitions (RES-001). In light of the article's core idea: Example: For example, a die roll is discrete and a daily stock return can be modelled as continuous. Also state the boundary or counterexample: Example: For example, a die roll is discrete and a daily stock return can be modelled as continuous. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-009-01"></div>

<div data-photo="PH-RES-009-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | In a discrete probability distribution each probability lies between zero and one, the probabilities sum to one, and the random variable X takes values x with probability P(x). |
| [2] OpenStax | The expected value is the long-term average; the law of large numbers says relative frequency approaches theoretical probability as trials increase; for a discrete distribution μ=Σx·P(x) and σ=√Σ(x−μ)²·P(x). |
| [3] National Institute of Standards and Technology | Variance is the arithmetic average of squared distances from the mean; the standard deviation is its square root and returns to the original units; heavy tails distort the standard deviation. |
| [4] World Bank | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] NIST | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] OECD | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Statistical performance indicators (SPI): Pillar 2 data services score (scale 0-100)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, USAID to Zambia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, Netherlands to Afghanistan (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, USAID to Côte d'Ivoire (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, Japan (via UNICEF) to Guinea Bissau (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Illowsky, Barbara, and Susan Dean. *Introductory Statistics 2e*, “4.1 Probability Distribution Function (PDF) for a Discrete Random Variable.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/4-1-probability-distribution-function-pdf-for-a-discrete-random-variable> (accessed 2026-10-30)
2. Illowsky, Barbara, and Susan Dean. *Introductory Statistics 2e*, “4.2 Mean or Expected Value and Standard Deviation.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/4-2-mean-or-expected-value-and-standard-deviation> (accessed 2026-10-30)
3. NIST/SEMATECH. *e-Handbook of Statistical Methods*, “1.3.5.6 Measures of Scale.” U.S. Government work (public domain). <https://www.itl.nist.gov/div898/handbook/eda/section3/eda356.htm> (accessed 2026-10-30)
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/> (accessed 2026-11-25)
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/> (accessed 2026-11-25)
6. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-11-25)
7. World Bank. *Statistical performance indicators (SPI): Pillar 2 data services score (scale 0-100) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IQ.SPI.PIL2> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to basic education, USAID to Zambia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.7_ZMB.BAS.AID.USAID> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to basic education, Netherlands to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.8_AFG.BAS.AID.NLD> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to basic education, USAID to Côte d'Ivoire (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.8_CIV.BAS.AID.USAID> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to basic education, Japan (via UNICEF) to Guinea Bissau (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.8_GNB.BAS.AID.JAP> (accessed 2026-12-19)
