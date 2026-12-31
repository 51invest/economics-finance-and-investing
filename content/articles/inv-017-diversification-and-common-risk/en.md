---
lang: en
title: Diversification and Common Risk
slug: diversification-and-common-risk
summary: Diversification reduces idiosyncratic risk but cannot remove the market and recession risks shared by all assets.
---


## Problem and output

If money is spread across several stocks, bonds or other assets, is risk eliminated? The answer depends on the type of risk and the correlations among assets. Diversification can reduce company-, industry- or region-specific risk, but it cannot remove macro risks shared by all assets. This article presents the two-asset risk formula, shows how correlation, weights and volatility affect a portfolio, and lists the limits of diversification. The SEC guide defines diversification as spreading investments across different assets to reduce risk [1]; what it mainly reduces is idiosyncratic risk, while common risk does not disappear simply because more assets are held — a standard result of portfolio theory.

## Inputs and data requirements

- asset weights that sum to one when leverage and short sales are excluded;
- assumed volatility or standard deviation for each asset;
- correlations or covariances among assets;
- the same return frequency and sample period;
- fees, taxes, liquidity, trading constraints and horizon.

Correlations must be estimated from a common sample at the same frequency. Splicing different periods or frequencies produces risk figures that are not comparable.

## Assumptions and steps

The simplified two-asset portfolio variance is:

<div class="formula" role="math" aria-label="Portfolio variance equals the sum of squared weight times variance terms plus two times the product of weights, correlation and standard deviations">σ_p² = w₁²σ₁² + w₂²σ₂² + 2w₁w₂ρσ₁σ₂</div>

where `w` is a weight, `σ` a standard deviation and `ρ` the correlation. Portfolio volatility is `σ_p = √σ_p²`. The formula assumes stable weights and volatilities over the period, an estimable correlation, and a mainly linear covariance relationship.

## Worked example

Suppose two assets each have an assumed volatility of 20% — a teaching assumption, not a forecast about real assets — and equal 50% weights. Changing only the correlation gives:

| Correlation ρ | Portfolio volatility |
| ---: | ---: |
| 1.0 | 20.00% |
| 0.5 | 17.32% |
| 0.0 | 14.14% |
| -1.0 | 0.00% (theoretical limit) |

For ρ = 0.5:

`σ_p² = 0.5² × 0.2² + 0.5² × 0.2² + 2 × 0.5 × 0.5 × 0.5 × 0.2 × 0.2 = 0.03`, so `σ_p ≈ 17.32%`.

With perfect positive correlation, portfolio volatility is the weighted average and diversification offers no risk reduction. Lower correlation usually lowers portfolio volatility. Perfect negative correlation can theoretically produce zero volatility, but correlations change in practice and a historical estimate is not a guarantee.

<figure>
  <svg role="img" aria-labelledby="fig-div-title-en fig-div-desc-en" viewBox="0 0 440 240" width="100%">
    <title id="fig-div-title-en">Two-asset portfolio volatility under different correlations</title>
    <desc id="fig-div-desc-en">Both assets have twenty percent volatility and equal weights. The vertical axis starts at the zero baseline and carries a dashed gridline and label every five percent (zero, five, ten, fifteen, twenty). Portfolio volatility is twenty percent at correlation one, seventeen point three two percent at zero point five, fourteen point one four percent at zero, and theoretically zero at minus one.</desc>
    <line x1="60" y1="190" x2="400" y2="190" stroke="var(--border)" stroke-width="2"></line>
    <rect x="80" y="70" width="52" height="120" fill="var(--accent)" opacity="0.8"></rect>
    <rect x="165" y="86" width="52" height="104" fill="var(--accent)" opacity="0.65"></rect>
    <rect x="250" y="105" width="52" height="85" fill="var(--accent)" opacity="0.5"></rect>
    <rect x="335" y="187" width="52" height="3" fill="var(--gold)"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="82" y="62">20.0%</text>
      <text x="167" y="78">17.3%</text>
      <text x="252" y="97">14.1%</text>
      <text x="337" y="182">0%</text>
      <text x="90" y="212">ρ = 1</text>
      <text x="172" y="212">ρ = 0.5</text>
      <text x="257" y="212">ρ = 0</text>
      <text x="340" y="212">ρ = -1</text>
      <text x="175" y="235">Portfolio volatility</text>
<line x1="70" y1="190" x2="395" y2="190" stroke="var(--border)" stroke-width="1" stroke-dasharray="3 3"></line>
<text x="46" y="193" font-size="10">0%</text>
<line x1="70" y1="160" x2="395" y2="160" stroke="var(--border)" stroke-width="1" stroke-dasharray="3 3"></line>
<text x="46" y="163" font-size="10">5%</text>
<line x1="70" y1="130" x2="395" y2="130" stroke="var(--border)" stroke-width="1" stroke-dasharray="3 3"></line>
<text x="46" y="133" font-size="10">10%</text>
<line x1="70" y1="100" x2="395" y2="100" stroke="var(--border)" stroke-width="1" stroke-dasharray="3 3"></line>
<text x="46" y="103" font-size="10">15%</text>
<line x1="70" y1="70" x2="395" y2="70" stroke="var(--border)" stroke-width="1" stroke-dasharray="3 3"></line>
<text x="46" y="73" font-size="10">20%</text>
    </g>
  </svg>
  <figcaption>Figure 1: Portfolio volatility for equal weights and 20% asset volatility at different correlations. The vertical axis starts at the 0% baseline with a dashed gridline and label every 5% (6 pixels per 1%); bar heights are proportional to the values, and the theoretical zero at ρ = -1 is drawn as a thin sliver above the baseline. Portfolio volatility comes from σp = √(w1²σ1² + w2²σ2² + 2w1w2ρσ1σ2): 20.0% at ρ = 1, 17.32% at 0.5, 14.14% at 0 and 0% at -1. Teaching calculation, not any real portfolio.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

The SEC guide frames asset allocation as dividing assets according to goals, horizon and risk tolerance, diversification as spreading investments across asset classes to reduce risk, and rebalancing as restoring the target mix [1].

## Interpreting the result

- Diversification is not a one-off decision: once one asset class has risen substantially the portfolio drifts from its intended mix. The SEC guide defines rebalancing as bringing a portfolio back to the original asset allocation mix, so the rule used here is that when the drift exceeds a stated threshold the class that grew is trimmed and the lagging class is bought back to restore the mix[1].

- Adding low-correlation assets usually lowers total portfolio volatility, and the part removed is mainly risk that does not occur at the same time across assets; how much is removed depends on weights and correlations.
- When all assets are exposed to the same macro shock, the portfolio can still lose value; diversification does not remove common risk, also called systematic or market risk.
- Mechanically, if correlations rise during stress, the diversification benefit weakens — this is a standard concern when using historical correlations, and this article does not test it with data; an average historical correlation is not a crisis correlation.
- The number of holdings is not the only measure: overlapping positions, industry concentration and factor exposures (sensitivity to a shared source of risk, such as interest rates or the overall stock market) can make many products carry essentially the same risk.

The correlation coefficient measures the direction and strength of the linear relationship between two variables and is a key input to portfolio risk (OpenStax) [2].

## Diagram: which risk falls, by how much, when it fails

<figure id="figure-diversification-three-layers">
  <svg role="img" aria-labelledby="fig-div-layers-title-en fig-div-layers-desc-en" viewBox="0 0 380 420" width="100%">
    <title id="fig-div-layers-title-en">Diversification in three layers: two risks, the correlation effect and failure conditions</title>
    <desc id="fig-div-layers-desc-en">Layer one separates diversifiable idiosyncratic risk from common risk that remains; layer two lists portfolio volatility of 20, 17.32, 14.14 and theoretical zero at correlations of one, 0.5, zero and negative one; layer three lists stress correlations, fake diversification, trading constraints and the absence of a return guarantee.</desc>
    <text x="20" y="22" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">Diversification: which risk falls, by how much, when it fails</text>
    <text x="20" y="43" font-size="9" fill="var(--muted)" font-family="inherit">Two assets, 50/50, both 20% volatility; only correlation ρ changes</text>
    <rect x="16" y="54" width="348" height="104" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="28" y="70" font-size="9.8" font-weight="650" fill="var(--accent)" font-family="inherit">① Two risks, two fates</text>
    <text x="28" y="90" font-size="8.6" fill="var(--secondary)" font-family="inherit">Idiosyncratic: one firm, sector or region; can be diversified</text>
    <text x="28" y="108" font-size="8.6" fill="var(--secondary)" font-family="inherit">Common: recession, rates, the whole market; still there</text>
    <text x="28" y="128" font-size="8.6" fill="var(--muted)" font-family="inherit">Diversification lowers the first, not the second; count is not enough</text>
    <rect x="16" y="164" width="348" height="104" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="28" y="180" font-size="9.8" font-weight="650" fill="var(--accent)" font-family="inherit">② Correlation sets the drop</text>
    <text x="28" y="200" font-size="9" fill="var(--secondary)" font-family="inherit">ρ = 1.0　→　portfolio volatility 20.00%</text>
    <text x="28" y="218" font-size="9" fill="var(--secondary)" font-family="inherit">ρ = 0.5　→　portfolio volatility 17.32%</text>
    <text x="28" y="236" font-size="9" fill="var(--secondary)" font-family="inherit">ρ = 0　　→　portfolio volatility 14.14%</text>
    <text x="28" y="254" font-size="8.6" fill="var(--secondary)" font-family="inherit">ρ = −1　→　0% (theoretical limit; not a real-world guarantee)</text>
    <rect x="16" y="274" width="348" height="104" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="28" y="290" font-size="9.8" font-weight="650" fill="var(--accent)" font-family="inherit">③ When it fails</text>
    <text x="28" y="311" font-size="8.4" fill="var(--secondary)" font-family="inherit">Correlations rise in stress; the historical benefit weakens</text>
    <text x="28" y="329" font-size="8.4" fill="var(--secondary)" font-family="inherit">Overlapping holdings, sector and factor bets can fake it</text>
    <text x="28" y="347" font-size="8.4" fill="var(--secondary)" font-family="inherit">Costs, liquidity, minimums and short-sale limits bind</text>
    <text x="28" y="365" font-size="8.4" fill="var(--secondary)" font-family="inherit">No return guarantee, and no principal protection</text>
    <text x="20" y="400" font-size="8.6" fill="var(--muted)" font-family="inherit">Teaching calculation; 20% volatility and 50/50 weights are assumptions.</text>
  </svg>
  <figcaption>Figure 2: three layers. Separate the risks: idiosyncratic risk can be diversified, common risk cannot. Then the size: with equal weights and both volatilities at 20%, cutting ρ from 1 to 0 lowers portfolio volatility from 20.00% to 14.14%. Finally the failure conditions: correlations rise in stress, overlapping holdings create fake diversification, trading constraints bind, and diversification guarantees neither return nor principal. Teaching figures.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

## Failure conditions

- Correlation estimation error, sample changes and structural breaks (the relationship itself shifting within the sample, for example an inflation shock affecting stocks and bonds differently after a given date) can make realized risk higher than expected.
- In extreme markets assets can fall together, and a correlation estimated in normal times describes that joint-tail behaviour only partially (the dependence of extreme moves on each other is called tail dependence); a linear correlation does not fully capture joint crashes.
- Trading costs, taxes, minimum investment sizes, liquidity limits and short-sale constraints restrict diversification.
- Over-diversification can add management costs and tracking error, and “false diversification” can arise when different products hold the same underlying assets.
- Diversification does not guarantee positive returns or principal protection; it changes the sources and concentration of risk.

## Verification and reproduction

1. Specify weights, frequency, currency and the common sample.
2. Compute the correlation matrix; inspect missing values and outliers rather than relying on a single pair.
3. Compute portfolio risk with the formula or scenarios, then stress-test it.
4. Examine look-through holdings and industry, region and factor concentration, plus changes in correlation.
5. Report fees, constraints and estimation error; describe the result as a risk profile, not a return guarantee.

<!-- kp-supplement:start -->
## Knowledge-point review

### diversification

**Definition**: Diversification spreads capital across assets, sectors, regions and factors to reduce the impact of any single risk.

**Mechanism**: Its effect depends on correlation and risk contribution; low-correlation assets cut volatility, but correlations rise in crises.

**Example**: For example, adding bonds, overseas markets and style exposures reduces single-market shocks.

**Boundary**: Diversification is not many holdings; homogeneous positions, hidden factors and liquidity concentrate risk, and over-diversification dilutes edge and raises cost.

### efficient frontier

**Definition**: The efficient frontier is the set of portfolios with the highest expected return for a given risk, or lowest risk for a given return.

**Mechanism**: It depends on expected returns, volatility and correlation; constraints, costs and taxes distort it, and estimation error makes it unreliable.

**Example**: For example, stock-bond mixes trace a risk-return curve, and the best point depends on goals.

**Boundary**: The frontier is not a practical optimum; input errors, tail risk and liquidity worsen out-of-sample results, and constraints limit the feasible set.

### risk budgeting

**Definition**: Risk budgeting allocates total portfolio risk across assets, strategies or teams by risk contribution rather than capital.

**Mechanism**: It can use volatility, VaR or stress loss; correlation, leverage and capacity determine actual contribution.

**Example**: For example, a risk budget might assign 60 percent to equity, 30 to bonds and 10 to alternatives, not capital weights.

**Boundary**: Risk budgeting is not precise control; correlation shifts, tails and model error deviate actual risk, and leverage magnifies budget overruns.

### strategic and tactical allocation

**Definition**: Strategic allocation sets long-term target weights, and tactical allocation deviates short term to capture valuation, cycle or event opportunities.

**Mechanism**: Strategy reflects goals, risk and liabilities; tactics reflect short views and catalysts; deviations need ranges and exit rules.

**Example**: For example, a 60/40 strategy may tactically underweight equity by 5 points at extreme valuations.

**Boundary**: Strategy is not fixed forever and tactics are not frequent trading; blurred boundaries cause drift, and short-term timing has low hit rates and high costs.

### rebalancing and liability matching

**Definition**: Rebalancing restores target weights, and liability matching aligns asset cash flows and maturities with future obligations.

**Mechanism**: Rebalancing controls risk and buys low, liability matching reduces surplus volatility; cash flow, duration and inflation matter.

**Example**: For example, a pension matches retirement liabilities with long bonds and rebalances quarterly.

**Boundary**: Rebalancing is not automatic alpha and liability matching is not risk-free; trends make it sell winners, and liability assumptions and inflation can open gaps.
### Data and institutional check: diversification

Before using "diversification" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns idiosyncratic risk.

Third, the institutional boundary. common risk is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: diversification

Learning "diversification" should not stop at a definition. The real exercise is to separate it from "idiosyncratic risk": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "common risk" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of diversification still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind idiosyncratic risk reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "diversification" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "idiosyncratic risk" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

### Review questions: diversification

1. State the numerator, denominator and unit of "diversification" in one sentence, then explain why it is not the same metric as "idiosyncratic risk".
2. Give an example where a change in "common risk" reverses the conclusion, and name the rule that changed.
3. Find a time series and show how seasonal adjustment, base period or revision changes its direction.
4. Design a transfer test: from firm to household, or bank to fund; which parameters must be re-estimated?
5. Write a falsifiable claim: which observable signal would make you abandon this article's conclusion?

Short answers are enough, but each must leave a number, date or source location. If you cannot answer, the module is still at the noun level; if you can, you have the minimum condition for transferring the concept to new data.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: diversification, efficient frontier, risk budgeting

| Check | Question | Failure signal |
| --- | --- | --- |
| diversification | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| efficient frontier | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| risk budgeting | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Point-by-point knowledge check (INV-M11)

This module registers 5 knowledge points: diversification; efficient frontier; risk budgeting; strategic and tactical allocation; rebalancing and liability matching. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- diversification (linked articles: INV-017, INV-018, INV-019): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- efficient frontier (linked articles: INV-017, INV-018, INV-019): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- risk budgeting (linked articles: INV-017, INV-018, INV-019): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- strategic and tactical allocation (linked articles: INV-017, INV-018, INV-019): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- rebalancing and liability matching (linked articles: INV-017, INV-018, INV-019): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: The 60/40 portfolio in 2022: the correlation ledger of a joint drawdown (INV-053), Diversification and Correlation: Tail Dependence, Concentration and the Illusion of Diversification (INV-073), Scenario-Based Position Sizing and Kelly Constraints: From Hit Rate to Survival Probability (INV-083).
- Required prerequisite: Return, Risk and Cost Trade-offs (INV-002).
- Related reading: Writing Investment Goals and Constraints (INV-001), Covariance and Correlation (RES-010), Risk Premium (FIN-013).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Diversification and Common Risk: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Diversification and Common Risk — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Diversification and Common Risk: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Diversification</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">reduces idiosyncr…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Diversification</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">reduces idiosync</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ratic risk but</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">cannot remove</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the market and…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Verification and reproduction</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Verification and</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">reproduction: 1.…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Verification</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and reproduction</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">: 1.</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Inputs and data requirements</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">asset weights</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">that sum to one…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">asset weights</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">that sum to one</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">when leverage</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and short sales</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">are excluded…</text>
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
  <figcaption>Figure 3: Diversification and Common Risk — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Diversification and Common Risk: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Diversification and Common Risk: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Correlation estimation</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">error, sample changes and</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">structural breaks (the</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">relationship itself…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">If money is spread across</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">several stocks, bonds or</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">other assets, is risk</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">eliminated?…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 4: Diversification and Common Risk — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Diversification and Common Risk: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Diversification and Common Risk: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Diversification</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">reduces idiosyncratic…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Correlation estimatio</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">n error, sample…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">If money is spread across</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">several stocks, bonds or other…</text>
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
  <figcaption>Figure 5: Diversification and Common Risk — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Perfect positive correlation.** Two assets have 20% volatility, equal weights and correlation 1. What is portfolio volatility? Does diversification reduce risk?
2. **Negative-correlation limit.** If correlation is -1, what is theoretical portfolio volatility? Why is it not a practical guarantee?
3. **Common risk.** Why does holding more different companies not remove recession risk?
4. In 100 words, state the core metric in "Diversification and Common Risk", including its denominator and unit.
5. Write "diversification" and "idiosyncratic risk" as observable variables and name the time gap between them.
6. Find one rule change in "common risk" and explain how it changes sample coverage.
7. In "Diversification and Common Risk": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Diversification and Common Risk": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Diversification and Common Risk": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Counterfactual arithmetic.** Choose one key parameter in "Diversification and Common Risk", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
11. **Misreading repair.** Choose one common misreading about "diversification" from the boundaries section, and show with a counterexample or an order-of-magnitude estimate why it fails.
12. **Source check (advanced).** In "Diversification and Common Risk", which claim does registered core source [1] ("Beginners' Guide to Asset Allocation, Diversification, and Rebalancing") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Return, Risk and Cost Trade-offs (INV-002). Using the core concepts of "Diversification and Common Risk", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** Portfolio volatility is 20%, the weighted average; perfect positive correlation offers no diversification benefit.

**2.** The simplified formula gives 0%, but this requires exact weights, stable perfect negative correlation and executable trades. Correlations change, estimates have error, and costs and constraints exist.

**3.** A recession is a common shock that affects the earnings and valuations of most companies. Diversification reduces company-specific risk, not the market-wide exposure.

**12.** Reference answer: source [1] is U.S. Securities and Exchange Commission, "Beginners' Guide to Asset Allocation, Diversification, and Rebalancing" (https://www.sec.gov/investor/pubs/assetallocation.htm, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisite: Return, Risk and Cost Trade-offs (INV-002). In light of the article's core idea: Example: For example, adding bonds, overseas markets and style exposures reduces single-market shocks. Also state the boundary or counterexample: Example: For example, adding bonds, overseas markets and style exposures reduces single-market shocks. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [3][4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-INV-017-01"></div>

<div data-photo="PH-INV-017-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | Asset allocation divides a portfolio by goals, horizon and risk tolerance; diversification spreads investments to reduce risk, and rebalancing restores the target mix. |
| [2] OpenStax | The correlation coefficient measures the direction and strength of a linear relationship and is a key input to portfolio risk. |
| [3] SEC | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [4] CFA Institute | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] CFA Institute | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] FINRA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, Spain to Mozambique (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, Sida to Ethiopia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, UNICEF to Mozambique (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, UNICEF to Ethiopia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. U.S. Securities and Exchange Commission. “Beginners' Guide to Asset Allocation, Diversification, and Rebalancing.” <https://www.sec.gov/investor/pubs/assetallocation.htm> (accessed 2026-10-30)
2. Illowsky, Barbara, and Susan Dean. *Introductory Statistics 2e*, “12.4 Testing the Significance of the Correlation Coefficient.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/12-4-testing-the-significance-of-the-correlation-coefficient> (accessed 2026-10-30)
3. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
4. CFA Institute. *Research and standards*. CFA Institute. <https://www.cfainstitute.org/> (accessed 2026-11-25)
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed 2026-11-25)
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors> (accessed 2026-11-25)
7. World Bank. *International aid disbursed to total education, Spain to Mozambique (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.13_MOZ.TOTA.AID.ESP> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to total education, Sida to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.14_ETH.TOTA.AID.SIDA> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to total education, UNICEF to Mozambique (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.14_MOZ.TOTA.AID.UNICEF> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to total education, UNICEF to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.15_ETH.TOTA.AID.UNICEF> (accessed 2026-12-19)
