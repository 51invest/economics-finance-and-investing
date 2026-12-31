---
lang: en
title: "Mathematical Foundations"
slug: mathematical-foundations
summary: "Mathematics for research is not a pile of formulas; it turns a question into functions, constraints and computable steps, and tells you when approximations fail."
---


## Problem

**Mathematical foundations** address how to write an economic or financial problem as functions, constraints and computable steps, and when approximations hold or numerical solutions fail. It is a modelling language, not a pile of formulas; the same problem expressed as a ratio, a logarithm or a derivative yields different intuition and error.

## Inputs

**Inputs** include variable definitions, units, time scale, data range and precision. State whether growth is year-on-year or period-on-period, prices are nominal or real, and returns are arithmetic or geometric before choosing a tool. Wrong inputs make later derivations meaningless.

## Assumptions

**Assumptions** include functional form, continuity, differentiability, linearisation range, independence and numerical convergence. Common approximations: a first derivative for small changes; log differences for growth rates; normal approximations for large samples. Each has a valid range; outside it, error grows quickly[3].

## Steps

**Steps** fall into four groups: write the problem (variables, units, relationship or objective, constraints); choose a representation (ratio, logarithm, derivative); solve (analytically or numerically, with convergence checks); and check boundaries (domain, error, stability and sensitivity)[4][5].

For a growth problem: end value = start value × (1 + g)^n; taking logs gives ln(end/start) = n × ln(1 + g). For small g, ln(1+g) ≈ g, so cumulative log growth over n years is about n×g. The approximation is decent at g=7% and n=10, but clearly understates at g=30%.

### A worked example

Start with 100, grow at 7% a year for 10 years. The exact terminal value is 100×1.07^10≈196.72. Cumulative log growth is 10×ln(1.07)≈0.6766, and e^0.6766≈1.9672, almost the same. Replacing the log with 10×0.07=0.70 gives e^0.70≈2.0138, an overestimate of about 4.7 percentage points. The approximation worsens as growth rises:

| Annual g | ln(1+g) | Linear approximation g | Error g−ln(1+g) | Error relative to ln(1+g) |
| --- | --- | --- | --- | --- |
| 5% | 0.04879 | 0.05000 | 0.00121 | 2.5% |
| 7% | 0.06766 | 0.07000 | 0.00234 | 3.5% |
| 10% | 0.09531 | 0.10000 | 0.00469 | 4.9% |
| 20% | 0.18232 | 0.20000 | 0.01768 | 9.7% |
| 30% | 0.26236 | 0.30000 | 0.03764 | 14.3% |

Small growth rates tolerate the linear approximation; at 30% it is visibly wrong. The numbers are teaching assumptions and can be checked with a calculator.

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-res-025-chain-title fig-res-025-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-res-025-chain-title">Mathematical Foundations: three-stage chain</title>
    <desc id="fig-res-025-chain-desc">Write the problem: Objective, variables, constraints; Solve: Closed form or numerical approximation; Check the limits: Domain, error and stability</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">START</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Write the problem</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">Objective, variables, constraints</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">MECHANISM</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Solve</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">Closed form or numerical approximation</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">CHECK</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Check the limits</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">Domain, error and stability</text>
  </svg>
  <figcaption>Figure 1: a three-stage chain in Mathematical Foundations — Write the problem → Solve → Check the limits. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.</figcaption>
</figure>

## Interpreting results

**Interpreting results** must separate levels, growth rates and elasticities: levels depend on units, growth needs a base, elasticity is a unit-free ratio. Numerical solutions should report convergence criteria, iterations and error; optimisation results should state local versus global optimum and whether constraints bind[4][5].

## Failure conditions

**Failure conditions** include discontinuity or non-differentiability on the domain; linearisation outside its range; singular or ill-conditioned matrices; local optima; non-convergent iterations; unit mismatch and dimensional error. Failure is not “miscalculation” but a mismatch between model assumptions and data conditions[4][5].

## Reproduction

**Reproduction** requires saving code, data, parameters and random seeds; validate numerical results against analytical solutions, known special cases or Monte Carlo. Sensitivity analysis should vary key parameters and initial values and report a range, not a single number[1][2][3][4][5].

<!-- kp-supplement:start -->
## Knowledge-point review

### functions

**Definition**: A function maps an input to an output, with a domain of allowed inputs and a range of possible outputs.

**Mechanism**: Linear functions change by a fixed slope, exponential functions by a fixed ratio, and nonlinear functions capture saturation, thresholds and interactions; finance uses them for prices, returns and models.

**Example**: For example, simple interest grows linearly, compound interest exponentially, and demand curves can be nonlinear.

**Boundary**: A function is not causal proof; fitted relations can be spurious, extrapolation outside the domain is risky, and breaks and jumps defeat one function, so mechanisms and assumptions matter.

### ratios and proportions

**Definition**: A ratio compares two quantities, a percentage multiplies by 100, and ratios standardise quantities of different scale.

**Mechanism**: Ratios remove scale effects, but denominator choice, units and base period define meaning; per-capita, debt ratio and margin are ratios.

**Example**: For example, 5 percent GDP growth is relative to last year, and debt/GDP is a stock-to-flow ratio.

**Boundary**: A ratio is not an absolute quantity; small bases exaggerate percentages, zero or negative denominators are meaningless, and ratios can hide distribution and composition.

### logarithms

**Definition**: A logarithm transforms multiplicative relations into additive ones, commonly natural or base-10.

**Mechanism**: Logs compress large values, stabilise variance and suit growth and heavy tails; log differences approximate percentage changes, and log axes show equal ratios as equal distances.

**Example**: For example, 1 to 10 and 10 to 100 are equally spaced on a log axis, both tenfold.

**Boundary**: Logs are not universal; zero and negatives are undefined, approximations hold for small changes, and transformation changes interpretation and errors, so back-transformation needs care.

### growth

**Definition**: Growth is an increase over time, described by period-on-period, year-on-year, CAGR and exponential growth.

**Mechanism**: Simple growth uses a base, CAGR annualises multi-period growth, and exponential growth compounds at a fixed ratio; doubling time is about 70 divided by the percentage rate.

**Example**: For example, 100 to 121 over two years is 10 percent CAGR, and 7 percent annual growth doubles in about a decade.

**Boundary**: Growth is not one number; base, inflation, population and FX matter, negative growth and volatility distort CAGR, and extrapolating exponentials ignores constraints.

### calculus

**Definition**: Calculus studies rates of change and accumulation: derivatives are instantaneous rates and integrals continuous totals.

**Mechanism**: Derivatives support marginal analysis, optimisation and sensitivity; integrals turn flows into stocks and densities into totals, used for duration, probability and continuous compounding.

**Example**: For example, marginal cost is the derivative of total cost with respect to output, and continuous compounding is exponential accumulation.

**Boundary**: Calculus is not only for smooth functions; jumps, heavy tails and discrete data need other tools, local derivatives do not establish global or causal claims, and assumptions matter.

### linear algebra

**Definition**: Linear algebra studies vectors, matrices, linear transformations and systems, underpinning regression, portfolio optimisation and machine learning.

**Mechanism**: Matrix multiplication represents linear combinations, eigen- and singular-value decompositions reduce dimensions, and least squares solves regression coefficients.

**Example**: For example, an asset return matrix times a weight vector gives portfolio return, and a covariance matrix describes risk.

**Boundary**: Linear algebra is not the model; linear assumptions can fail, singular matrices and collinearity make solutions unstable, and eigenvalue interpretation depends on scaling and domain knowledge.

### optimisation and numerical methods

**Definition**: Optimisation finds a maximum or minimum of an objective under constraints, and numerical methods approximate solutions iteratively.

**Mechanism**: Gradient descent steps along the negative gradient, Newton uses second-order information, constrained methods use Lagrange or projection; convergence, local optima and stability matter.

**Example**: For example, portfolio optimisation maximises expected return under risk budgets using gradients or quadratic programming.

**Boundary**: Optimisation is not finding the true optimum; non-convexity, noise and conflicting constraints yield local solutions, overfitting and numerical error mislead, and a wrong objective optimises the wrong thing.
### Data and institutional check: mathematical foundations

Before using "mathematical foundations" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns logarithm.

Third, the institutional boundary. calculus is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: mathematical foundations

Learning "mathematical foundations" should not stop at a definition. The real exercise is to separate it from "logarithm": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "calculus" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of mathematical foundations still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind logarithm reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "mathematical foundations" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "logarithm" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

### Point-by-point knowledge check (RES-M01)

This module registers 7 knowledge points: functions; ratios and proportions; logarithms; growth; calculus; linear algebra; optimisation and numerical methods. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- functions (linked articles: RES-025, RES-028): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- ratios and proportions (linked articles: RES-025, RES-028): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- logarithms (linked articles: RES-025, RES-028): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- growth (linked articles: RES-025, RES-028): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- calculus (linked articles: RES-025, RES-028): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- linear algebra (linked articles: RES-025, RES-028): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- optimisation and numerical methods (linked articles: RES-025, RES-028): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: Numerical stability: condition numbers, matrix inversion, and floating point errors (RES-036), Mathematical Foundations: Case Study on "Functions" and "Ratios" (RES-051).
| Knowledge ID | Title | Relation |
| --- | --- | --- |
| RES-001 | Data Units and Statistical Definitions | Prerequisite |
| RES-006 | Indexing, Logarithms and Growth Rates | Recommended |
| RES-009 | Probability Distributions, Expectation and Variance | Recommended |
| RES-013 | Introduction to Linear Regression | Recommended |
- Background entry points: [6][7]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Mathematical Foundations: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Mathematical Foundations — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Mathematical Foundations: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Mathematics for</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">research is not…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Mathematics for</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">research is not</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a pile of</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">formulas; it</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">turns a question…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reproduction</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">requires saving</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">code, data,</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">parameters and…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Mathematical</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">foundations…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Mathematical</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">foundations</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">address how to</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">write an economi</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">c or financial…</text>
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
  <figcaption>Figure 2: Mathematical Foundations — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Mathematical Foundations: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Mathematical Foundations: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Failure conditions include</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">discontinuity or</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">non-differentiability on</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the domain; linearisation…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Mathematical foundations</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">address how to write an</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">economic or financial</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">problem as functions…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Mathematical Foundations — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Mathematical Foundations: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Mathematical Foundations: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Mathematics for</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">research is not a…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">risk prerequisite</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">include discontinuity…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Mathematical foundations</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">address how to write an…</text>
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
  <figcaption>Figure 4: Mathematical Foundations — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. Concept check: explain why growth uses a log difference while level changes cannot simply be subtracted.
2. Calculation: using ln(1.07)≈0.0677, estimate the 10-year cumulative multiple at 7% and compare with 1.07^10.
3. Conditions: give one case where linearisation fails.
4. **Source check (advanced).** In "Mathematical Foundations", which claim does registered core source [1] ("SI Units") support? State the claim and give two checks for the source's currency and definition.
5. **Cross-article synthesis (advanced).** The Related section notes: | RES-001 | Data Units and Statistical Definitions | Prerequisite |. Using the core concepts of "Mathematical Foundations", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
6. **Key-point check.** In "Mathematical Foundations", what is the definition of the knowledge point "functions", and what mechanism does it describe?
7. **Boundary check.** How does "Mathematical Foundations" describe the boundary of the knowledge point "functions"? Give one example or counterexample from the article.
8. **Key-point check.** In "Mathematical Foundations", what is the definition of the knowledge point "ratios and proportions", and what mechanism does it describe?
9. **Boundary check.** How does "Mathematical Foundations" describe the boundary of the knowledge point "ratios and proportions"? Give one example or counterexample from the article.
10. **Key-point check.** In "Mathematical Foundations", what is the definition of the knowledge point "logarithms", and what mechanism does it describe?
11. **Boundary check.** How does "Mathematical Foundations" describe the boundary of the knowledge point "logarithms"? Give one example or counterexample from the article.

<details>
<summary>Suggested answers</summary>

**1.** Growth is multiplicative. A log difference log(y_t/y_{t−1}) turns “+10% then +10%” into the additive 0.0953+0.0953, whereas a level difference depends on units and base and cannot be added across series.

**2.** 10×ln(1.07)≈0.6766, e^0.6766≈1.967, cumulative growth about 96.7%; 1.07^10≈1.967, the same. Using 0.70 gives e^0.70≈2.014, an overestimate of about 4.7 percentage points.

**3.** 30% annual growth is the counterexample: ln(1.3)≈0.262 but the linear approximation uses 0.30; after ten years e^3≈20.09 versus the true 1.3^10≈13.79. When growth is large or curvature strong, use the exact form or a higher-order expansion.

**4.** Reference answer: source [1] is NIST Physical Measurement Laboratory, "SI Units" (https://www.nist.gov/pml/owm/metric-si/si-units, accessed 2026-11-21), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**5.** Reference answer: | RES-001 | Data Units and Statistical Definitions | Prerequisite |. In light of the article's core idea: Example: For example, simple interest grows linearly, compound interest exponentially, and demand curves can be nonlinear. Also state the boundary or counterexample: Example: For example, simple interest grows linearly, compound interest exponentially, and demand curves can be nonlinear. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**6.** Reference answer — Definition: A function maps an input to an output, with a domain of allowed inputs and a range of possible outputs. Mechanism: Linear functions change by a fixed slope, exponential functions by a fixed ratio, and nonlinear functions capture saturation, thresholds and interactions; finance uses them for prices, returns and models.

**7.** Reference answer — Boundary: A function is not causal proof; fitted relations can be spurious, extrapolation outside the domain is risky, and breaks and jumps defeat one function, so mechanisms and assumptions matter. Example: For example, simple interest grows linearly, compound interest exponentially, and demand curves can be nonlinear.

**8.** Reference answer — Definition: A ratio compares two quantities, a percentage multiplies by 100, and ratios standardise quantities of different scale. Mechanism: Ratios remove scale effects, but denominator choice, units and base period define meaning; per-capita, debt ratio and margin are ratios.

**9.** Reference answer — Boundary: A ratio is not an absolute quantity; small bases exaggerate percentages, zero or negative denominators are meaningless, and ratios can hide distribution and composition. Example: For example, 5 percent GDP growth is relative to last year, and debt/GDP is a stock-to-flow ratio.

**10.** Reference answer — Definition: A logarithm transforms multiplicative relations into additive ones, commonly natural or base-10. Mechanism: Logs compress large values, stabilise variance and suit growth and heavy tails; log differences approximate percentage changes, and log axes show equal ratios as equal distances.

**11.** Reference answer — Boundary: Logs are not universal; zero and negatives are undefined, approximations hold for small changes, and transformation changes interpretation and errors, so back-transformation needs care. Example: For example, 1 to 10 and 10 to 100 are equally spaced on a log axis, both tenfold.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-025-01"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] NIST Physical Measurement Laboratory | NIST's SI Units page gives the seven base units, their definitions and derived-unit rules; dimensional consistency requires matching units and operations. The article uses it to support units, dimensions and input definitions. |
| [2] National Institute of Standards and Technology | DLMF 4.2 gives the logarithm definition, change of base, product/quotient/power rules and common approximations; logarithms turn multiplication into addition and support growth rates and cumulative growth. The article uses it to support log differences and growth approximations. |
| [3] OpenStax, Rice University | Linear approximation replaces a function near a by its tangent L(x)=f(a)+f'(a)(x-a), and the differential dy=f'(a)dx estimates small changes; error grows with distance from a and curvature, and the approximation can fail outside a local interval. The article uses it to support first-order linearisation and error bounds. |
| [4] Cambridge University Press, 2020 | The book covers linear algebra, analytic geometry, matrix decompositions, vector calculus, probability and optimisation; the optimisation chapters discuss gradient descent, convexity, constraints and convergence, while numerical computation stresses conditioning and stability. The article uses it to support matrices, optimisation and convergence/conditioning. |
| [5] SciPy documentation | SciPy optimize provides unconstrained and constrained minimisation, local and global optimisation, least squares and root finding; result objects report iterations, convergence status and tolerances; local optima depend on initial values, algorithm and constraints. The article uses it to support numerical solving, constraints and convergence checks. |
| [6] NIST | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] OECD | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [8] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Georgia, grade 9, Mathematics, students in higher level (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Niger, CE2, Mathematics, optimal competency (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Georgia, grade 9, Language, students in highest level (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Niger, CM2, Mathematics, optimal competency (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. National Institute of Standards and Technology. *SI Units*. NIST Physical Measurement Laboratory. https://www.nist.gov/pml/owm/metric-si/si-units (accessed 2026-10-30)
2. National Institute of Standards and Technology. *NIST Digital Library of Mathematical Functions, 4.2 Logarithm*. National Institute of Standards and Technology. https://dlmf.nist.gov/4.2 (accessed 2026-10-30)
3. OpenStax. *Calculus Volume 1, 4.2 Linear Approximations and Differentials*. OpenStax, Rice University. https://openstax.org/books/calculus-volume-1/pages/4-2-linear-approximations-and-differentials (accessed 2026-11-21)
4. Marc Peter Deisenroth, A. Aldo Faisal and Cheng Soon Ong. *Mathematics for Machine Learning*. Cambridge University Press, 2020. https://mml-book.github.io/book/mml-book.pdf (accessed 2026-11-21)
5. SciPy. *Optimization (scipy.optimize)*. SciPy documentation. https://docs.scipy.org/doc/scipy/reference/optimize.html (accessed 2026-11-21)
7. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-11-25)
8. World Bank. *National assessment for learning outcomes in Georgia, grade 9, Mathematics, students in higher level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.17_GEO.LEAR.TEST.9.MAT.HIGH> (accessed 2026-12-19)
9. World Bank. *National assessment for learning outcomes in Niger, CE2, Mathematics, optimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.17_NER.LEAR.TEST.CE2.MATH.OPTIM> (accessed 2026-12-19)
10. World Bank. *National assessment for learning outcomes in Georgia, grade 9, Language, students in highest level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.18_GEO.LEAR.TEST.9.LAG.HIGHEST> (accessed 2026-12-19)
11. World Bank. *National assessment for learning outcomes in Niger, CM2, Mathematics, optimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.18_NER.LEAR.TEST.CM2.MATH.OPTIM> (accessed 2026-12-19)
