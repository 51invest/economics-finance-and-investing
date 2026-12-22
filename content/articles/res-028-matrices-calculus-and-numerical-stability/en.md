---
lang: en
title: "Matrices, Calculus and Numerical Stability"
slug: matrices-calculus-and-numerical-stability
summary: "Matrix operations and calculus underpin quantitative analysis, but conditioning, scaling and floating-point error make the same formula produce different answers."
---

## Definition

A **matrix** represents a linear transformation; a square matrix is invertible only if its determinant is non-zero, and the **condition number** measures how much a small input error is amplified. **Eigenvalues** describe stretching along special directions. A **derivative** is a local rate of change, a **gradient** points in the direction of fastest increase, and a **Taylor expansion** approximates a function with first- and second-order terms. Numerical stability means an algorithm still gives trustworthy results under floating-point error.

## Intuition

A matrix is a table that puts several variables on the table at once; solving a linear system means finding values that satisfy all equations simultaneously. Calculus is a magnifying glass: over a small range, a curved function looks like a straight line, and the slope approximates the change. Numerical stability means the magnifying glass must not magnify noise: if a matrix is nearly singular, a tiny input error becomes a large solution error; if a finite-difference step is too small, floating-point rounding eats the significant digits. Regression, covariance, portfolio optimisation and option pricing all end up in these two ideas.

## Mechanism

When solving linear systems, explicit inversion amplifies rounding error when the condition number is large; LU, QR or regularised least squares are more stable. Collinearity in regression makes the design matrix nearly singular, inflating coefficient variance and sometimes reversing signs. In optimisation, scale differences make gradient descent oscillate along one direction; standardisation, preconditioning and log transforms improve conditioning. Taylor approximation is local only; with a large step the second-order term cannot be ignored. Floating point has finite precision, and subtracting large nearly equal numbers loses digits, so avoid it [2][3].

## Worked example

Suppose A = [[1, 1], [1, 1.0001]], with determinant about 0.0001 and condition number about 40,000. If the second element of b has an error of 0.0001, the solution can move by about one unit; apparently precise inputs produce very different coefficients. For f(x)=x² at x=10, a first-order Taylor approximation gives f(10.1)≈100+20×0.1=102 versus the true 102.01, an error of 0.01; with a step of 1, the approximation is 120 versus 121, an error of 1. If gradient scales differ by 1,000× before standardisation, one learning rate is too large for one variable and too small for another. These are teaching examples.

## Second worked example: near-singular matrix and step size

Consider the system x + y = 2, x + 1.01y = 2.01, with solution x = 1, y = 1. If the second right-hand side rises by only 0.001 to 2.011, the system becomes x + 1.01y = 2.011, giving y = 1.1 and x = 0.9: a 0.05% change in the input causes a 10% change in the solution. The matrix [[1,1],[1,1.01]] has a condition number of about 400, so errors can be amplified hundreds of times. Another example: estimate the derivative of f(x) = x² at x = 3 with a forward difference. With step 0.01, (3.01² − 9)/0.01 = 6.01; with step 1e-8, floating-point rounding can push the result away from 6. Smaller is not always better; balance truncation error against rounding error. These are teaching examples.

## Boundary and common mistakes

First, invertible is not well-conditioned: a tiny determinant or large condition number makes inversion unreliable. Second, high correlation does not automatically require dropping a variable; economic meaning and forecast objective matter. Third, a zero gradient is only a stationary point, not a global optimum; non-convex problems need multiple starts and constraint checks. Fourth, Taylor approximation is not global and fails far from the expansion point. Fifth, higher floating-point precision reduces rounding but cannot fix an ill-conditioned problem itself.

## Failure modes

The first failure is solving least squares with normal equations: AᵀA squares the condition number, turning 400 into 160,000 and amplifying numerical error; use QR or SVD. The second is wildly different variable scales: one measured in yuan, another in millions, with six orders of magnitude between columns; the solver treats the small variable as noise. Standardise or scale first. The third is a finite-difference step so small that rounding drowns the derivative; use central differences, analytic derivatives or automatic differentiation. The fourth is extrapolating a linear approximation far from the expansion point; curvature makes the error uncontrollable. The fifth is ignoring floating-point precision and parallel summation order, which can make a covariance matrix lose positive definiteness.

## Three checks

First, what is the matrix condition number, is it near singular, and do you need QR/SVD or regularisation? Second, are variables on the same scale, do they need standardisation, and is the numerical range of sums controllable? Third, are the approximation step and expansion point reasonable, and is there an analytic or numerical error bound? Beyond these, separate 'the model solves' from 'the answer is trustworthy': a solution is not necessarily a correct solution.

## Adjacent concepts and a counterexample

Numerical stability is easily confused with model correctness and algorithm convergence. A correct model means the equations match the economic or statistical relationship; convergence means the iteration stops within finite steps; numerical stability means small input errors are not amplified into an untrustworthy solution. They are different: a correct model can be numerically unstable because the matrix is near singular, and a convergent algorithm can converge to a wrong answer. A counterexample is 'a small residual means the solution is right': a near-singular system can have a tiny residual while the solution is extremely sensitive to input error; check condition number, singular values and cross-validation, not residual alone. Another is 'a smaller step is more accurate': too small a finite-difference step is drowned by rounding and error rises. Compare methods on error bound, condition number, cost and reproducibility.

## Scope and limits

This numerical-stability framework applies to linear algebra and optimisation problems where the matrix can be formed, the condition number estimated and error sources separated. If the matrix comes from a black-box simulation, is too large for singular values, or error is mainly in the data rather than the algorithm, condition analysis gives only partial information. It does not apply to treating convergence speed as correctness, nor to general solvers that ignore scaling and sparsity. Scale first, then check condition number and residual, and validate small cases against high precision or analytic solutions; a small residual does not prove a correct solution.

Finally, with inequality constraints or non-convex objectives, the condition number explains only local error; check active constraints, step size and starting values, and rerun from multiple starts to avoid mistaking local convergence for a global optimum.

If the matrix has missing values, check whether imputation changes the condition number; report solutions under alternative imputations side by side and run sensitivity analysis.

Also keep reproducible intermediate records and scripts.

## Related

- RES-025 Mathematical Foundations: adjacent main article; read it before this supplement.
- RES-006 Indexing, Logarithms and Growth Rates: adjacent main article; read it before this supplement.
- RES-009 Probability Distributions, Expectation and Variance: adjacent main article; read it before this supplement.
- RES-013 Introduction to Linear Regression: adjacent main article; read it before this supplement.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Source note

This article uses NIST Physical Measurement Laboratory, OpenStax, Rice University, Cambridge University Press, 2020 to check definitions, institutions or measurement conventions; the exact terms, numbers and dates follow the sources [1][2][3].

## Research problem

Matrices, calculus and numerical methods ask “under what conditions is this calculation credible?” The same formula can return a precise-looking but completely wrong answer when conditioning is poor, the step size is unsuitable or floating-point precision is insufficient.

## Inputs

Inputs include matrices, vectors, functions, parameters, step sizes, iteration limits and tolerance; also record units, dimensions, data ranges and missing-value treatment.

## Assumptions

The matrix is invertible or full rank, the function is continuous and differentiable, the step is small enough, and floating-point error is controllable. If the condition number approaches the inverse of machine precision, inversion and differences amplify rounding error.

## Steps

Check units and scaling, inspect the condition number or spectral radius, choose a direct or iterative method, and for differences try several step sizes to see stability rather than picking the best-looking one.

## Interpreting results

Report the value, residual, condition number and error magnitude together. A result near zero does not mean zero error; if the residual is large or the result is step-sensitive, it is only an approximation.

## Failure conditions

Singular or near-singular matrices, ill-conditioned problems, steps too large or too small, non-convergence, overflow or underflow, and inconsistent units all invalidate the calculation.

## Reproduction and verification

Keep the matrix, script, step sizes and precision settings; compare against a high-precision library or analytic solution, and verify with at least one alternative algorithm.

## Figures in plain language

The four figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Matrices, Calculus and Numerical Stability: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Matrices, Calculus and Numerical Stability — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Matrices, Calculus and Numerical Stability: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Matrix operations</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start"> and calculus…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Matrix operation</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">s and calculus</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">underpin quantit</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ative analysis,</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">but prerequisite…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: A</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">matrix represents…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: A</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">matrix represent</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">s a linear</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">transformation;</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a square matrix…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose A = [,</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">[1, 1.0001]]…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose A = [,</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">[1, 1.0001]],</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">with determinant</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> about 0.0001</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and prerequisite…</text>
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
  <figcaption>Figure 1: Matrices, Calculus and Numerical Stability — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Matrices, Calculus and Numerical Stability: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Matrices, Calculus and Numerical Stability: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, invertible is not</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">well-conditioned: a tiny</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">determinant or large</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">condition number makes…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, invertible is not</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">well-conditioned: a tiny</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">determinant or large</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">condition number makes…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 2: Matrices, Calculus and Numerical Stability — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Matrices, Calculus and Numerical Stability: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Matrices, Calculus and Numerical Stability: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Matrix operations</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and calculus…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, invertible is</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">not well-prerequisite…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, invertible is not</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">well-prerequisiteed: a tiny…</text>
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
  <figcaption>Figure 3: Matrices, Calculus and Numerical Stability — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-028-matrices-calculus-and-numerical-stability-example-title fig-028-matrices-calculus-and-numerical-stability-example-desc" viewBox="0 0 460 290" width="100%">
    <title id="fig-028-matrices-calculus-and-numerical-stability-example-title">Three-row worked example: Near-singular matrix: how a small perturbation grows</title>
    <desc id="fig-028-matrices-calculus-and-numerical-stability-example-desc">Reading path: three rows give the key number, unit and worked-example condition; not market data.</desc>
    <text x="16" y="24" font-size="12.2" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Three-row worked example</text>
    <text x="16" y="40" font-size="9.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Units as labelled; sample is the article’s teaching assumption</text>
    <line x1="12" y1="48" x2="448" y2="48" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="12" y="58" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="76" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Matrix condition number</text>
      <text x="448" y="80" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">About 400</text>
      <text x="24" y="96" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">Ill-conditioning from a 1% row difference</text>
    </g>
    <g>
      <rect x="12" y="128" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="146" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Right-hand-side perturbation</text>
      <text x="448" y="150" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">0.05%</text>
      <text x="24" y="166" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">2.010 becomes 2.011</text>
    </g>
    <g>
      <rect x="12" y="198" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="216" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Change in solution</text>
      <text x="448" y="220" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">10%</text>
      <text x="24" y="236" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">y moves from 1 to 1.1</text>
    </g>
    <line x1="12" y1="266" x2="448" y2="266" stroke="var(--border)" stroke-width="1"/>
    <text x="16" y="280" font-size="8.8" fill="var(--muted)" font-family="inherit" text-anchor="start">A relationship illustration only; not a forecast or investment advice</text>
  </svg>
  <figcaption>Figure 4：An ill-conditioned matrix turns a small input error into a large solution error。Units as labelled; sample is the article’s teaching assumption, not market or statistical data; it only illustrates the quantitative relationship.</figcaption>
</figure>

## Exercises

1. **Concept check:** Concept check: are invertibility and numerical solvability the same thing?
2. **Calculation:** Calculation: first-order Taylor approximation of f(x)=x² at x=3; estimate f(3.1) and give the true value.
3. **Boundary:** Boundary: how does collinearity affect regression coefficients and prediction?
4. In 100 words, state the core metric in "Matrices, Calculus and Numerical Stability", including its denominator and unit.
5. Write "Matrices and conditioning" and "Derivatives, gradients and Taylor approximation" as observable variables and name the time gap between them.
6. Find one rule change in "Scaling, collinearity and floating-point error" and explain how it changes sample coverage.
7. In "Matrices, Calculus and Numerical Stability": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Matrices, Calculus and Numerical Stability": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Matrices, Calculus and Numerical Stability": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Three-sentence explanation.** Explain the central conclusion of "Matrices, Calculus and Numerical Stability" to a reader with no background in no more than three sentences. Include one limitation and avoid undefined jargon.
11. **Counterfactual arithmetic.** Choose one key parameter in "Matrices, Calculus and Numerical Stability", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
12. **Source check (advanced).** In "Matrices, Calculus and Numerical Stability", which claim does registered core source [1] ("SI Units") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: RES-025 Mathematical Foundations: adjacent main article; read it before this supplement. Using the core concepts of "Matrices, Calculus and Numerical Stability", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** No. Invertibility only means the determinant is non-zero; with a large condition number, small input errors are amplified and the numerical solution is unreliable.

**2.** Approximation 9 + 6×0.1 = 9.6; true value 9.61, error 0.01.

**3.** Coefficient variance rises, signs can reverse and individual coefficients may be insignificant, while overall prediction can still work; interpret coefficients cautiously.

**12.** Reference answer: source [1] is NIST Physical Measurement Laboratory, "SI Units" (https://www.nist.gov/pml/owm/metric-si/si-units, accessed 2026-11-21), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: RES-025 Mathematical Foundations: adjacent main article; read it before this supplement. In light of the article's core idea: A matrix represents a linear transformation; a square matrix is invertible only if its determinant is non-zero, and the condition number measures how much a small input error is amplified.  Also state the boundary or counterexample: A matrix represents a linear transformation; a square matrix is invertible only if its determinant is non-zero, and the condition number measures how much a small input error is amplified.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-028-01"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] NIST Physical Measurement Laboratory | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Matrices, Calculus and Numerical Stability"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [2] OpenStax, Rice University | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Matrices, Calculus and Numerical Stability"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [3] Cambridge University Press, 2020 | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Matrices, Calculus and Numerical Stability"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [4] NIST | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] NIST | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] OECD | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Ghana, P6, English, students above mean (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “PASEC in Guinea, CP2, Mathematics (mean score)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Cambodia, grade 3, Mathematics (mean score)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Laos, grade 5, Language (minimal competency)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. National Institute of Standards and Technology. *SI Units*. NIST Physical Measurement Laboratory. U.S. Government work (public domain), 17 U.S.C. §105. <https://www.nist.gov/pml/owm/metric-si/si-units> (accessed 2026-11-21)
2. OpenStax. *Calculus Volume 1, 4.2 Linear Approximations and Differentials*. OpenStax, Rice University. CC BY-NC-SA 4.0 (OpenStax Calculus Volume 1). <https://openstax.org/books/calculus-volume-1/pages/4-2-linear-approximations-and-differentials> (accessed 2026-11-21)
3. Marc Peter Deisenroth, A. Aldo Faisal and Cheng Soon Ong. *Mathematics for Machine Learning*. Cambridge University Press, 2020. © authors; free PDF, linked summary only. <https://mml-book.github.io/book/mml-book.pdf> (accessed 2026-11-21)
4. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/> (accessed 2026-11-25)
6. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-11-25)
7. World Bank. *National assessment for learning outcomes in Ghana, P6, English, students above mean (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_GHA.LEAR.TEST.P6.ENG.ABOV.MEAN> (accessed 2026-12-19)
8. World Bank. *PASEC in Guinea, CP2, Mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_GIN.PASEC.CP2.MAT.MEAN> (accessed 2026-12-19)
9. World Bank. *National assessment for learning outcomes in Cambodia, grade 3, Mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_KHM.LEAR.TEST.3.MAT.MEAN> (accessed 2026-12-19)
10. World Bank. *National assessment for learning outcomes in Laos, grade 5, Language (minimal competency) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_LAO.LEAR.TEST.5.LANG.MIN> (accessed 2026-12-19)
