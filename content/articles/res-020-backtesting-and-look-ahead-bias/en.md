---
lang: en
title: Backtesting and Look-Ahead Bias
slug: backtesting-and-look-ahead-bias
summary: A signal that includes the current month’s return earns 20.8% a year, while the version using only data through last month earns 11.4%; look-ahead inflates a constructed result, not skill, and the best of 1000 random strategies does not survive out of sample.
---


## Research question

Using 240 months of returns for three hypothetical assets, two 12-month momentum signals are compared: one uses returns through month t (including the current month, look-ahead) and one through t-1 (implementable). How much does look-ahead inflate the annualized return? And after selecting the best of 1000 random strategies, what remains out of sample? Returns use seed 20261033 and strategies seed 20261034; both are simulated.

## Data

| Item | Value |
| --- | ---: |
| Sample | 240 months; 228 portfolio months |
| Frequency and unit | monthly returns; annualized percent; Sharpe is unitless |
| Assets | 3 hypothetical assets, monthly rebalancing |
| Look-ahead momentum | 20.8% annualized (simple basis 23.1%), Sharpe 1.32 |
| Lagged momentum | 11.4% annualized (simple basis 12.0%), Sharpe 0.72 |
| Equal-weight portfolio | 9.2% annualized (simple basis 9.6%), Sharpe 0.72 |
| Random strategies | 1000; 120 in-sample months, 108 out-of-sample months |
| Best in-sample Sharpe | 0.87; its out-of-sample value -0.10 |
| Mean out-of-sample Sharpe of the top 10 | -0.26 |
| Correlation of in-sample and out-of-sample Sharpe | -0.23 (mean out-of-sample across all 1000 strategies 0.01) |
| License | simulated data, no external license |

## Method and assumptions

The backtest forms a position at the start of each month from the signal and holds it to month-end; only information available at formation may be used. Look-ahead bias means using future or same-period information that was not yet published, for example the current month’s return in the current month’s position. The random strategy family runs on **pure-noise** assets (μ = 0), so no real skill exists and its best in-sample value measures luck; an extreme-value approximation for 1000 draws gives 0.84, the same order as the 0.87 actually obtained. The multiple-testing problem here is reporting only the best selected strategy and not the number of trials (see *Multiple Testing and Data Snooping*); Bailey et al. (2014) show that the probability of backtest overfitting rises with the number of configurations tried, while the number tried is rarely reported [1]. The two experiments run on different asset universes with their own seeds, and the model is produced by one run of the in-repo script `scripts/simulate-backtesting.mjs` (mulberry32 pseudo-random numbers with a Marsaglia polar normal; the same seed reproduces the output byte for byte). Look-ahead universe: 3 hypothetical assets over 240 months with monthly means μ = 1.0%, 0.4%, -0.2%, monthly standard deviations σ = 5.0%, and pairwise correlation ρ = 30.0% (seed 20261033). Multiple-testing universe: 10 **pure-noise** assets with μ = 0, σ = 5.0% and ρ = 0 (seed 20261036); the 1000 strategies are random long/short portfolios holding each asset at ±1/10 (weight seed 20261034). Returns are annualised as the mean monthly log return times 12 (log basis), with the simple-return equivalent in brackets; Sharpe is mean over standard deviation times √12. Implied monthly volatility works out to 4.5% for the look-ahead series, 4.6% for the lagged series and 3.7% for equal weight. Neither measure deducts a risk-free rate or trading costs.

## Results

Look-ahead momentum earns 20.8% annualized with Sharpe 1.32; the implementable version earns 11.4% with Sharpe 0.72; equal weight earns 9.2% with Sharpe 0.72. Look-ahead is 9.4 percentage points higher, and the gap mainly comes from the signal containing the return being predicted. Among 1000 random long/short strategies built on pure-noise assets, the best in-sample Sharpe is 0.87 with an out-of-sample value of -0.10; the top 10 average -0.26 out of sample, all 1000 strategies average 0.01 out of sample, and the in-sample/out-of-sample correlation is -0.23. The selected maximum carries no forward information.

<figure>
  <svg role="img" aria-labelledby="fig-la-title fig-la-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-la-title">Look-ahead momentum, lagged momentum and an equal-weight benchmark</title>
    <desc id="fig-la-desc">Three zero-based bars at five pixels per percentage point. Look-ahead momentum earns 20.8% annualised (104 pixels, Sharpe 1.32); the lagged version 11.4% (57 pixels, Sharpe 0.72); the equal-weight portfolio 9.2% (46 pixels, Sharpe 0.72). The first bar stands clearly above the other two.</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="90" y="76" width="60" height="104" fill="var(--gold)" opacity="0.9"></rect>
    <rect x="190" y="123" width="60" height="57" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="290" y="134" width="60" height="46" fill="var(--accent)" opacity="0.55"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">Annualised return (%, zero baseline, 5 px per point)</text>
      <text x="96" y="72">20.8</text>
      <text x="196" y="119">11.4</text>
      <text x="296" y="130">9.2</text>
      <text x="66" y="200">look-ahead S 1.32</text>
      <text x="170" y="200">lagged S 0.72</text>
      <text x="272" y="200">equal-weight S 0.72</text>
      <text x="60" y="36">the 9.4-point gap mainly comes from trading today with today’s data</text>
    </g>
  </svg>
  <figcaption>Figure 1: annualised returns (zero baseline, 5 pixels per percentage point, log basis) and Sharpe ratios for three settings: look-ahead momentum 20.8%/1.32, the same rule lagged one month 11.4%/0.72, and an equal-weight portfolio 9.2%/0.72. The 9.4-point difference is not alpha but information that was unavailable when the trade would have been made. The lagged rule beats the equal-weight benchmark on return while the two Sharpe ratios differ only in the third decimal (0.716 against 0.723), so neither &quot;more elaborate&quot; nor &quot;higher return&quot; means better risk-adjusted performance — the gap here is finer than this teaching sample can resolve. Numbers come from one run of the model this article defines.</figcaption>
</figure>

## Robustness

- With 6- or 9-month momentum and quarterly rebalancing, the look-ahead signal still contains the month being predicted; the values change but the direction does not.
- Comparisons should deduct trading costs, turnover and borrowing fees; costs press down both versions, while the gap between the look-ahead and the implementable version comes from the timing of the information, not from the cost assumptions.
- A different out-of-sample split changes the best strategy’s out-of-sample result, but not the instability of the in-sample ranking.

## Limitations

The simulated assets and random strategies are teaching devices, not a real market; costs, borrowing fees, liquidity and capacity are omitted. The multiple-testing example covers one strategy family, while real research also faces data snooping, survivorship bias and parameter search (survivorship bias and cost handling are the subject of *Survivorship Bias and Trading Costs*). A high in-sample Sharpe is only a fit statistic, and a fit statistic alone cannot show that a model is adequate (NIST/SEMATECH, 4.4.4). Out-of-sample testing is not final either: a strategy can fail after publication. A high look-ahead return is not performance evidence.

## Reproduction

1. Run `scripts/simulate-backtesting.mjs`: it generates 240 months of returns for the three trending assets with seed 20261033 (μ 1.0%, 0.4%, -0.2%, σ 5.0%, ρ 30.0%).
2. Select an asset with 12-month returns including the current month, then with returns lagged one month.
3. Compute annualized returns and Sharpe over 228 months.
4. On 10 pure-noise assets from seed 20261036, generate 1000 random long/short strategies with weight seed 20261034, select the best on the first 120 months and evaluate the last 108.
5. Report the number of trials, all results and the cost assumptions; if the parameters change, rerun `node scripts/simulate-backtesting.mjs --selftest` and `node scripts/simulate-backtesting.mjs --check` rather than editing numbers by hand.

```text
universe_A (look-ahead): assets = 3; mu_month = 1.0%, 0.4%, -0.2%; sigma_month = 5.0%; rho = 30.0%; seed = 20261033
universe_B (multiple testing): assets = 10; mu = 0; sigma = 5.0%; rho = 0; seed = 20261036
months = 240; portfolio months = 228
signal_ahead = sum(log(1+r[a,t-11..t]))
signal_lagged = sum(log(1+r[a,t-12..t-1]))
Sharpe = mean/sd*sqrt(12)
1000 random long/short strategies; IS 120, OOS 108
```

## Strength of conclusions

The look-ahead return is an artifact of construction, not strategy skill, and the best in-sample result among random strategies does not extrapolate; OpenStax notes that a prediction outside the observed range is unreliable even when the equation produces a value. The evidence supports the rule that a backtest must use information available at the time and report the number of trials; it does not support any forecast of a real strategy’s return.

<!-- kp-supplement:start -->
## Knowledge-point review

### look-ahead bias

**Definition**: Look-ahead bias uses information unavailable at the time, such as future earnings, revised data or post-close prices.

**Mechanism**: It comes from timestamp mismatch, announcement lags and adjustment, making strategies look better than live.

**Example**: For example, using the close to decide an open trade, or final revised GDP to backtest a real-time strategy.

**Boundary**: Look-ahead is not only obvious errors; release timing, time zones, vendor coverage and missing point-in-time data cause it, and fixing requires rebuilding data as-of availability.

### survivorship bias

**Definition**: Survivorship bias uses only firms, funds or assets that survived to today, ignoring delisted, bankrupt or closed ones.

**Mechanism**: It overstates historical returns and understates risk, especially in fund databases and index membership.

**Example**: For example, backtesting only current listed firms excludes bankruptcies and delistings, inflating returns.

**Boundary**: Survivorship is not minor; delistings, mergers and closures change samples, index history and fund databases include backfill, and point-in-time universes are needed.

### data snooping

**Definition**: Data snooping repeatedly examines the same data and tries many models or parameters until a significant result appears.

**Mechanism**: It exploits chance patterns and creates false discoveries; multiple testing, out-of-sample and preregistration mitigate it.

**Example**: For example, testing hundreds of factors yields some apparently significant, which fail out of sample.

**Boundary**: Snooping is not deliberate cheating; researchers may select unconsciously, publication bias and HARKing amplify it, and correction reduces power but is necessary.

### overfitting

**Definition**: Overfitting fits training-sample noise too closely and generalises poorly out of sample.

**Mechanism**: It comes from too many parameters or features, small samples and repeated tuning; regularisation, simplification, cross-validation and more data help.

**Example**: For example, a complex model is 99 percent accurate in training but 55 percent in test.

**Boundary**: Overfitting is not just complexity; simple models can underfit, regularisation and validation are biased, and economic meaning and stability matter more than training accuracy.

### out-of-sample testing

**Definition**: Out-of-sample testing evaluates a model on data not used for training or tuning, testing generalisation.

**Mechanism**: Strict out-of-sample needs time splits, locked models and one-shot tests; rolling out-of-sample mimics real-time updates.

**Example**: For example, train on 2010-2018 and test untouched data from 2019-2022.

**Boundary**: Out-of-sample is not absolute proof; repeated tests become in-sample, drift invalidates history, and passing may still fail on costs, capacity and execution.

### trading costs

**Definition**: Trading costs are fees and frictions from trading, including commissions, spreads, impact, slippage, financing and taxes.

**Mechanism**: Costs rise with size, illiquidity, volatility and frequency; backtests must deduct realistic costs for credible net returns and capacity.

**Example**: For example, a high-turnover strategy with 10 percent gross return may net only 3 after spreads and impact.

**Boundary**: Costs are not fixed assumptions; market state, order size and execution change them, backtests often understate, and capacity estimates become optimistic.

### robustness and sensitivity

**Definition**: Robustness means results withstand reasonable changes, and sensitivity is how results respond to parameters, samples, periods and costs.

**Mechanism**: Checks include different samples, subperiods, parameters, benchmarks and costs; sensitivity shows key assumptions.

**Example**: For example, a strategy is robust only if it works across most subperiods and cost assumptions.

**Boundary**: Robustness is not repeating one result; too many tests snoop, robustness can reflect shared bias, sensitivity ranges can be chosen to flatter, and rules should be pre-set.
### Data and institutional check: backtesting

Before using "backtesting" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns look-ahead bias.

Third, the institutional boundary. overfitting is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: backtesting

Learning "backtesting" should not stop at a definition. The real exercise is to separate it from "look-ahead bias": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "overfitting" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of backtesting still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind look-ahead bias reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "backtesting" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "look-ahead bias" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: look-ahead bias, survivorship bias, data snooping

| Check | Question | Failure signal |
| --- | --- | --- |
| look-ahead bias | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| survivorship bias | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| data snooping | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Point-by-point knowledge check (RES-M11)

This module registers 7 knowledge points: look-ahead bias; survivorship bias; data snooping; overfitting; out-of-sample testing; trading costs; robustness and sensitivity. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- look-ahead bias (linked articles: RES-020, RES-021, RES-022): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- survivorship bias (linked articles: RES-020, RES-021, RES-022): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- data snooping (linked articles: RES-020, RES-021, RES-022): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- overfitting (linked articles: RES-020, RES-021, RES-022): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- out-of-sample testing (linked articles: RES-020, RES-021, RES-022): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- trading costs (linked articles: RES-020, RES-021, RES-022): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- robustness and sensitivity (linked articles: RES-020, RES-021, RES-022): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: Walk-Forward Optimization and Parameter Stability: Reducing Ex-Post Fitting in Backtests (RES-073), Multiple Testing, Deflated Sharpe Ratios and False Discovery (RES-074).
- Required prerequisite: Rolling Analysis and Structural Change (RES-018).
- Related reading: Leads, Lags and Forecasting (RES-017), Rolling Analysis and Structural Change (RES-018), A Reproducible Research Workflow (RES-008).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Backtesting and Look-Ahead Bias: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Backtesting and Look-Ahead Bias — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Backtesting and Look-Ahead Bias: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">A signal that</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">includes the…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A signal that</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">includes the</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">current month’s</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">return earns</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">20.8% a year…</text>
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
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">240 months; 228</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">portfolio…</text>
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
  <figcaption>Figure 2: Backtesting and Look-Ahead Bias — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Backtesting and Look-Ahead Bias: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Backtesting and Look-Ahead Bias: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The simulated assets and</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">random strategies are</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">teaching devices, not a</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">real market; costs…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Using 240 months of returns</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">for three hypothetical</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">assets, two 12-month</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">momentum signals are…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Backtesting and Look-Ahead Bias — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Backtesting and Look-Ahead Bias: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Backtesting and Look-Ahead Bias: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A signal that</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">includes the current…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The simulated assets</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and random strategies…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Using 240 months of returns for</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">three hypothetical assets, two…</text>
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
  <figcaption>Figure 4: Backtesting and Look-Ahead Bias — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. When does using the current month’s return in a signal count as look-ahead bias?
2. Why is the best in-sample Sharpe close to zero out of sample?
3. Why does reporting the number of trials matter?
4. In 100 words, state the core metric in "Backtesting and Look-Ahead Bias", including its denominator and unit.
5. Write "backtesting" and "look-ahead bias" as observable variables and name the time gap between them.
6. Find one rule change in "overfitting" and explain how it changes sample coverage.
7. In "Backtesting and Look-Ahead Bias": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Backtesting and Look-Ahead Bias": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Backtesting and Look-Ahead Bias": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. In "Backtesting and Look-Ahead Bias": **Figure reading.** Examine Figure 1, "the figure": explain in your own words what the two compared items or variables mean, and identify the detail most likely to be misread as causation.
11. **Review checklist.** Design a three-item review checklist for this article: one item checks a date or unit, one checks whether the source on "backtesting" really supports the sentence, and one checks whether a counterfactual is falsifiable.
12. **Source check (advanced).** In "Backtesting and Look-Ahead Bias", which claim does registered core source [1] ("Pseudo-mathematics and financial charlatanism: The effects of backtest overfitting on out-of-sa…") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Rolling Analysis and Structural Change (RES-018). Using the core concepts of "Backtesting and Look-Ahead Bias", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** The current month’s return is known only at month-end; using it to form a position at the start of the month uses information not then available.

**2.** Taking the maximum of many random strategies mostly selects luck, and the same luck is absent out of sample.

**3.** The more trials, the more likely the maximum is an accidental high value; without the count, readers cannot judge the degree of overfitting.

**12.** Reference answer: source [1] is Notices of the American Mathematical Society, 61(5), 458-471 (author manuscript), "Pseudo-mathematics and financial charlatanism: The effects of backtest overfitting on out-of-sample performance" (https://www.davidhbailey.com/dhbpapers/backtest-pseudo.pdf, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisite: Rolling Analysis and Structural Change (RES-018). In light of the article's core idea: Example: For example, using the close to decide an open trade, or final revised GDP to backtest a real-time strategy. Also state the boundary or counterexample: Example: For example, using the close to decide an open trade, or final revised GDP to backtest a real-time strategy. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-020-01"></div>

<div data-photo="PH-RES-020-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Notices of the American Mathematical Society, 61(5), 458-471 (author manuscript) | The more strategy configurations are tried, the higher the probability of backtest overfitting; analysts rarely report the number tried, so investors cannot judge the degree of overfitting. |
| [2] National Institute of Standards and Technology | A high R² does not guarantee a good fit; validation cannot rely on a fit statistic alone, and residual analysis provides information on model adequacy. |
| [3] OpenStax, Rice University | Prediction within the observed range is interpolation; beyond it is extrapolation, and the computed value is unreliable. |
| [4] World Bank | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] NIST | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] OECD | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “Out-of-pocket expenditure per capita, PPP (current international $)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “GNI per capita (2011 $)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “PASEC in Burkina Faso, CP2, French (mean score)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “PASEC in Cameroon, grades 2 and 5, French (mean score)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Bailey, David H., Jonathan M. Borwein, Marcos López de Prado, and Qiji Jim Zhu. “Pseudo-mathematics and financial charlatanism: The effects of backtest overfitting on out-of-sample performance.” *Notices of the American Mathematical Society* 61, no. 5 (2014): 458–471. Copyright held by the authors; cite-only. <https://www.davidhbailey.com/dhbpapers/backtest-pseudo.pdf> (accessed 2026-10-30)
2. NIST/SEMATECH. *e-Handbook of Statistical Methods*, “4.4.4 How can I tell if a model fits my data?” U.S. Government work (public domain). <https://www.itl.nist.gov/div898/handbook/pmd/section4/pmd44.htm> (accessed 2026-10-30)
3. OpenStax. *Introductory Statistics 2e*, “12.5 Prediction.” CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/12-5-prediction> (accessed 2026-10-30)
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/> (accessed 2026-11-25)
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/> (accessed 2026-11-25)
6. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-11-25)
7. World Bank. *Out-of-pocket expenditure per capita, PPP (current international $) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.XPD.OOPC.PP.CD> (accessed 2026-12-19)
8. World Bank. *GNI per capita (2011 $) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/6.0.GNIpc> (accessed 2026-12-19)
9. World Bank. *PASEC in Burkina Faso, CP2, French (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.1_BFA.PASEC.CP2.FR> (accessed 2026-12-19)
10. World Bank. *PASEC in Cameroon, grades 2 and 5, French (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.1_CMR.PASEC.25.FRE> (accessed 2026-12-19)
