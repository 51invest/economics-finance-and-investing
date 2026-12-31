---
lang: en
title: "Performance Evaluation and Attribution"
slug: performance-evaluation-and-attribution
summary: "Compare a hypothetical 8.7% portfolio return with a 6.8% benchmark, deduct a 0.60% fee, and decompose the 1.30 percentage point net excess into allocation, selection and interaction effects while showing why one year cannot prove skill."
---


## Problem and output

Performance evaluation asks whether the result met the objective at the risk taken; attribution asks whether excess return came from allocation, selection or interaction. The outputs are net return, excess return versus a benchmark, risk-adjusted measures, an attribution decomposition and an uncertainty statement, not an overall verdict on a manager.

## Inputs and data requirements

Inputs include portfolio and benchmark returns over the same period, beginning weights, fees, cash flows and sample length. Return frequency must match, weights must refer to the same instant, and the benchmark must be investable and style-consistent. The example is a hypothetical one-year, 12-month observation: portfolio stocks/bonds 70/30 versus benchmark 60/40; stock returns 12% portfolio and 10% benchmark; bond returns 1% portfolio and 2% benchmark; annual fee 0.60%; tracking error 4%.

The performance-presentation convention follows CFA Institute GIPS: report portfolio performance using total return time-weighted, aggregate portfolios into composites and make the required disclosures, with fair presentation and full disclosure as the objective [1].

## Assumptions

Returns are gross; the 0.60% annual fee is deducted directly from excess return as an approximation; there are no interim cash flows, or time-weighted returns have removed their effect; one currency, no taxes; weights are set at the start; the significance test assumes monthly excess returns are independent and identically distributed; all numbers are teaching assumptions.

## Steps

1. Portfolio return `0.7×12% + 0.3×1% = 8.7%`; benchmark `0.6×10% + 0.4×2% = 6.8%`; gross excess `1.9` percentage points.
2. Deduct the fee: net excess is about `1.9%-0.60% = 1.30` percentage points.
3. Allocation effect `Σ(w_p-w_b)×r_b = 0.1×10% + (-0.1)×2% = 0.8` percentage points.
4. Selection effect `Σw_b×(r_p-r_b) = 0.6×2% + 0.4×(-1%) = 0.8` percentage points.
5. Interaction effect `Σ(w_p-w_b)×(r_p-r_b) = 0.1×2% + (-0.1)×(-1%) = 0.3` percentage points; the three sum to `1.9`, matching gross excess.
6. Risk adjustment: information ratio `1.30%/4% = 0.33`.
7. Significance: mean monthly excess `1.30%/12 = 0.108%`, monthly tracking error `4%/√12 = 1.15%`; their ratio `0.108%/1.15% ≈ 0.09` is the monthly information ratio, and multiplying by `√12` gives `t ≈ 0.33`, so "no skill" cannot be rejected.

The portfolio arithmetic follows OpenStax: a portfolio return is the weighted average of the asset returns, and portfolio volatility depends on the weights, the individual volatilities and the correlations [2].

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-inv-021-chain-title fig-inv-021-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-021-chain-title">INV-021: three-stage chain</title>
    <desc id="fig-inv-021-chain-desc">Gross excess: Portfolio minus benchmark; Attribute: Allocation, selection, interaction; Significance: Information ratio and t-stat</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">START</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Gross excess</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">Portfolio minus benchmark</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">MECHANISM</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Attribute</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">Allocation, selection, interaction</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">CHECK</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Significance</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">Information ratio and t-stat</text>
  </svg>
  <figcaption>Figure 1: a three-stage chain in INV-021 — Gross excess → Attribute → Significance. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.</figcaption>
</figure>

## Diagram: splitting the 1.9-point excess

<figure id="figure-attribution-bridge">
  <svg role="img" aria-labelledby="fig-attrib-title-en fig-attrib-desc-en" viewBox="0 0 380 300" width="100%">
    <title id="fig-attrib-title-en">Attribution staircase from a 6.8% benchmark to an 8.7% portfolio</title>
    <desc id="fig-attrib-desc-en">Benchmark 6.8%, plus allocation 0.8, selection 0.8 and interaction 0.3, gives a gross return of 8.7%. After a 0.60 fee the net return is 8.1%, or 1.30 points over the benchmark. The vertical axis starts at 6.5%.</desc>
    <text x="20" y="22" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">From a 6.8% benchmark to 8.7%</text>
    <text x="20" y="43" font-size="9.2" fill="var(--muted)" font-family="inherit">Allocation +0.8 | selection +0.8 | interaction +0.3; total +1.9</text>
    <line x1="45" y1="60" x2="45" y2="240" stroke="var(--border)" stroke-width="1"/>
    <g fill="var(--muted)" font-size="8.5" text-anchor="end" font-family="inherit">
      <text x="40" y="244">6.5%</text>
      <text x="40" y="204">7.0</text>
      <text x="40" y="164">7.5</text>
      <text x="40" y="124">8.0</text>
      <text x="40" y="84">8.5</text>
    </g>
    <g stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4">
      <line x1="45" y1="200" x2="270" y2="200"/>
      <line x1="45" y1="160" x2="270" y2="160"/>
      <line x1="45" y1="120" x2="270" y2="120"/>
    </g>
    <rect x="55" y="216" width="50" height="24" fill="var(--muted)" opacity="0.42"/>
    <rect x="105" y="152" width="50" height="64" fill="var(--accent)" opacity="0.72"/>
    <rect x="155" y="88" width="50" height="64" fill="var(--accent)" opacity="0.88"/>
    <rect x="205" y="64" width="50" height="24" fill="var(--gold)" opacity="0.62"/>
    <g font-size="8.6" fill="var(--secondary)" font-family="inherit">
      <text x="80" y="208" text-anchor="middle">Base 6.8%</text>
      <text x="126" y="144" text-anchor="middle">+0.8 alloc</text>
      <text x="176" y="80" text-anchor="middle">+0.8 select</text>
      <text x="226" y="56" text-anchor="middle">+0.3 inter.</text>
    </g>
    <text x="262" y="72" font-size="9.2" font-weight="650" fill="var(--text)" font-family="inherit">Portfolio 8.7%</text>
    <text x="20" y="264" font-size="9.2" fill="var(--muted)" font-family="inherit">Fee 0.60 → net 8.1%; net excess over the benchmark 1.30.</text>
    <text x="20" y="284" font-size="9" fill="var(--muted)" font-family="inherit">Information ratio 1.30 / 4 = 0.33; one year proves little.</text>
  </svg>
  <figcaption>Figure 2: a 6.8% benchmark plus allocation +0.8, selection +0.8 and interaction +0.3 gives a 1.9-point gross excess and an 8.7% gross return. After the 0.60 fee, net return is 8.1%, or 1.30 over the benchmark. The axis starts at 6.5%; figures are teaching assumptions and a different attribution convention can change the split.</figcaption>
</figure>

## Interpreting the result

The 1.30 percentage point net excess is indistinguishable from noise over one year; 0.8 points of allocation come from overweighting the higher-returning stock sector, 0.8 points of selection from stocks beating their benchmark by 2 points offset by bonds lagging by 1 point, and 0.3 points from interaction. Attribution is an ex post decomposition, not repeatable proof of skill; shorter samples and larger tracking error weaken the conclusion. The same numbers under a different attribution convention produce a different allocation and selection split, so the convention must be fixed in advance and disclosed. Evaluation should combine net return, risk, style consistency and rule adherence, not a ranking alone.

## Failure conditions

- benchmark mismatched in style, currency or horizon
- judging net results with gross returns and ignoring fees, taxes and slippage
- a short or selected sample with survivorship bias
- using beginning weights when weights changed during the period
- zero tracking error or a zero denominator
- hiding the attribution residual or dumping interaction into one component
- inferring long-term skill from a single year

## Verification

Recompute with daily or weekly data; use a style-matched alternative benchmark; check that the three effects sum to excess return; estimate intervals with rolling windows and bootstrapping; compare after-fee and after-tax results; audit cash-flow treatment in both portfolio and benchmark.

## Reproduction

`R_p=Σw_p r_p`; `R_b=Σw_b r_b`; `allocation=Σ(w_p-w_b)r_b`; `selection=Σw_b(r_p-r_b)`; `interaction=Σ(w_p-w_b)(r_p-r_b)`. Example: `8.7%-6.8%=1.9%`; `1.9%-0.60%=1.30%`; `0.8+0.8+0.3=1.9`.

<!-- kp-supplement:start -->
## Knowledge-point review

### benchmarks

**Definition**: A benchmark is the reference for evaluating portfolio performance and should match mandate, risk, currency and constraints.

**Mechanism**: It can be a market index, peer group, liability or absolute target; choice affects attribution, incentives and flows.

**Example**: For example, a China equity fund uses the CSI 300, while a global portfolio uses a local-currency or hedged global index.

**Boundary**: A benchmark is not an easy low bar; mismatch hides risk and creates fake alpha, and benchmarks can be gamed or stale.

### money-weighted and time-weighted returns

**Definition**: Time-weighted return removes cash-flow timing and measures the strategy, while money-weighted return reflects the investor's actual capital experience.

**Mechanism**: Time-weighted suits manager comparison, money-weighted reflects contributions and withdrawals; large flows significantly change the latter.

**Example**: For example, a fund returns 10 percent annually, but an investor buying high and selling low can have a negative money-weighted return.

**Boundary**: The two are not interchangeable; time-weighted ignores investor timing, and money-weighted mixes investor decisions with manager skill.

### risk-adjusted performance

**Definition**: Risk-adjusted performance compares return with volatility, downside, beta or drawdown using Sharpe, Sortino, information and Treynor ratios.

**Mechanism**: Metrics should match the risk definition and strategy; Sharpe uses total volatility, Sortino downside, information ratio tracking error.

**Example**: For example, two funds with equal returns, the lower-volatility one has a higher Sharpe and better risk-adjusted result.

**Boundary**: Risk adjustment is not one ranking; metrics depend on sample, frequency and tails, leverage can lift Sharpe while adding blowup risk, and returns may omit unpriced risk.

### style and performance attribution

**Definition**: Style describes value, growth, size and other traits, and attribution decomposes return into market, sector, selection, factor and interaction effects.

**Mechanism**: Attribution separates beta from alpha and allocation from selection; style exposure and sector weights drive performance in different environments.

**Example**: For example, a portfolio beats its benchmark by 3 percent, with 2 from sector overweight and 1 from selection.

**Boundary**: Attribution is not exact; models, cross terms and residuals matter, style exposure can hide, and short performance may be style beta rather than skill.

### luck and skill

**Definition**: Luck is random or non-repeatable outcome, while skill is repeatable judgment, execution and risk management.

**Mechanism**: Separating them needs long samples, benchmarks, process and out-of-sample tests; short outperformance can be beta, style or luck.

**Example**: For example, a manager beats for two years but holds hot factors, which may not be stock-selection skill.

**Boundary**: Performance is not proof of skill; survivorship, backtests and short samples exaggerate, luck breeds overconfidence, and process matters more than one result.
### Data and institutional check: performance evaluation

Before using "performance evaluation" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns benchmark.

Third, the institutional boundary. attribution analysis is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: performance evaluation

Learning "performance evaluation" should not stop at a definition. The real exercise is to separate it from "benchmark": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "attribution analysis" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of performance evaluation still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind benchmark reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "performance evaluation" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "benchmark" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

### Review questions: performance evaluation

1. State the numerator, denominator and unit of "performance evaluation" in one sentence, then explain why it is not the same metric as "benchmark".
2. Give an example where a change in "attribution analysis" reverses the conclusion, and name the rule that changed.
3. Find a time series and show how seasonal adjustment, base period or revision changes its direction.
4. Design a transfer test: from firm to household, or bank to fund; which parameters must be re-estimated?
5. Write a falsifiable claim: which observable signal would make you abandon this article's conclusion?

Short answers are enough, but each must leave a number, date or source location. If you cannot answer, the module is still at the noun level; if you can, you have the minimum condition for transferring the concept to new data.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: benchmarks, money-weighted and time-weighted returns, risk-adjusted performance

| Check | Question | Failure signal |
| --- | --- | --- |
| benchmarks | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| money-weighted and time-weighted returns | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| risk-adjusted performance | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Point-by-point knowledge check (INV-M13)

This module registers 5 knowledge points: benchmarks; money-weighted and time-weighted returns; risk-adjusted performance; style and performance attribution; luck and skill. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- benchmarks (linked articles: INV-021, INV-033, INV-042): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- money-weighted and time-weighted returns (linked articles: INV-021, INV-033, INV-042): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- risk-adjusted performance (linked articles: INV-021, INV-033, INV-042): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- style and performance attribution (linked articles: INV-021, INV-033, INV-042): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- luck and skill (linked articles: INV-021, INV-033, INV-042): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: Performance Attribution and Benchmark Choice: Separating Allocation, Selection and Luck (INV-075), Performance Attribution: Separating Allocation, Selection and Currency (INV-086).
- Required prerequisite: Asset Allocation and Risk Budgeting (INV-018).
- Related reading: Choosing an Investment Benchmark (INV-004), Asset Allocation and Risk Budgeting (INV-018), Covariance and Correlation (RES-010), Trade Execution and Slippage (INV-022).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Performance Evaluation and Attribution: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Performance Evaluation and Attribution — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Performance Evaluation and Attribution: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">distinction a</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">hypothetical…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">distinction a</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">hypothetical</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">8.7% portfolio</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">return with a</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">6.8% benchmark…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reproduction</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">R_p=Σw_p r_p…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">R_p=Σw_p r_p;</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">R_b=Σw_b r_b;</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">allocation=Σ(w_p</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">-w_b)r_b…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Inputs and data requirements</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Inputs include</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">portfolio and…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Inputs include</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">portfolio and</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">benchmark</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">returns over</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the same period…</text>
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
  <figcaption>Figure 3: Performance Evaluation and Attribution — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Performance Evaluation and Attribution: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Performance Evaluation and Attribution: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">benchmark mismatched in</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">style, currency or horizon</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">judging net results with</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">gross returns and ignoring…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Performance evaluation asks</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">whether the result met the</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">objective at the risk</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">taken; attribution asks…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 4: Performance Evaluation and Attribution — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Performance Evaluation and Attribution: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Performance Evaluation and Attribution: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Compare a hypothetica</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">l 8.7% portfolio…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">benchmark mismatched</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">in style, currency…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Performance evaluation asks if</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the result met the objective at…</text>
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
  <figcaption>Figure 5: Performance Evaluation and Attribution — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Calculation.** What are the portfolio and benchmark returns?
2. **Decomposition.** What are the allocation, selection and interaction effects?
3. **Judgement.** Does a 1.30 percentage point net excess prove management skill?
4. In 100 words, state the core metric in "Performance Evaluation and Attribution", including its denominator and unit.
5. Write "performance evaluation" and "benchmark" as observable variables and name the time gap between them.
6. Find one rule change in "attribution analysis" and explain how it changes sample coverage.
7. In "Performance Evaluation and Attribution": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Performance Evaluation and Attribution": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Performance Evaluation and Attribution": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Source check.** Return to source [1], Global Investment Performance Standards (GIPS), and locate one checkable fact about "performance evaluation" used in "Performance Evaluation and Attribution". Record its publication date and definition; if the figure were later revised, identify which conclusion in the article would need rewriting.
11. **Review checklist.** Design a three-item review checklist for this article: one item checks a date or unit, one checks whether the source on "performance evaluation" really supports the sentence, and one checks whether a counterfactual is falsifiable.
12. **Source check (advanced).** In "Performance Evaluation and Attribution", which claim does registered core source [1] ("Global Investment Performance Standards (GIPS)") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Asset Allocation and Risk Budgeting (INV-018). Using the core concepts of "Performance Evaluation and Attribution", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** `8.7%` and `6.8%`.

**2.** Allocation `0.8`, selection `0.8`, interaction `0.3` percentage points, summing to `1.9`.

**3.** No; it is one year with `t≈0.33`, and style drift and multiple testing are not addressed.

**12.** Reference answer: source [1] is CFA Institute, "Global Investment Performance Standards (GIPS)" (https://rpc.cfainstitute.org/gips-standards, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisite: Asset Allocation and Risk Budgeting (INV-018). In light of the article's core idea: Example: For example, a China equity fund uses the CSI 300, while a global portfolio uses a local-currency or hedged global index. Also state the boundary or counterexample: Example: For example, a China equity fund uses the CSI 300, while a global portfolio uses a local-currency or hedged global index. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [3][4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-INV-021-01"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] CFA Institute | GIPS require presenting portfolio performance with time-weighted total returns, aggregating portfolios into composites and making required disclosures, with the aim of fair representation and full disclosure. |
| [2] OpenStax, Rice University | The section explains that portfolio return is a weighted average of asset returns and that portfolio volatility depends on weights, asset volatilities and correlations. |
| [3] SEC | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [4] CFA Institute | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] CFA Institute | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] FINRA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “Logistics performance index: Ease of arranging competitively priced shipments (1=low to 5=high)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Logistics performance index: Competence and quality of logistics services (1=low to 5=high)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Logistics performance index: Overall (1=low to 5=high)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Logistics performance index: Ability to track and trace consignments (1=low to 5=high)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. CFA Institute. “Global Investment Performance Standards (GIPS).” <https://rpc.cfainstitute.org/gips-standards> (accessed 2026-10-30)
2. Julie Dahlquist and Rainford Knight. “Principles of Finance, 15.2 Risk and Return to Multiple Assets.” OpenStax. <https://openstax.org/books/principles-finance/pages/15-2-risk-and-return-to-multiple-assets> (accessed 2026-10-30)
3. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
4. CFA Institute. *Research and standards*. CFA Institute. <https://www.cfainstitute.org/> (accessed 2026-11-25)
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed 2026-11-25)
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors> (accessed 2026-11-25)
7. World Bank. *Logistics performance index: Ease of arranging competitively priced shipments (1=low to 5=high) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/LP.LPI.ITRN.XQ> (accessed 2026-12-19)
8. World Bank. *Logistics performance index: Competence and quality of logistics services (1=low to 5=high) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/LP.LPI.LOGS.XQ> (accessed 2026-12-19)
9. World Bank. *Logistics performance index: Overall (1=low to 5=high) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/LP.LPI.OVRL.XQ> (accessed 2026-12-19)
10. World Bank. *Logistics performance index: Ability to track and trace consignments (1=low to 5=high) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/LP.LPI.TRAC.XQ> (accessed 2026-12-19)
