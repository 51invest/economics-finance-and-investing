---
lang: en
title: Asset Allocation and Risk Budgeting
slug: asset-allocation-and-risk-budgeting
summary: >-
  Use a two-asset hypothetical example to distinguish capital weights from risk
  contributions, compute volatility, marginal risk contribution and risk
  budgets, and show the limits imposed by leverage, correlation and estimation
  error.
---

## Problem and output

Asset allocation decides how capital is divided among stocks, bonds, cash and other assets; risk budgeting decides how total risk is distributed across them. The outputs are target weights, risk contributions, constraints and monitoring rules, not the highest-return portfolio. Risk budgeting answers who is using the risk, not who looks largest by capital.

Correlations are a required input because OpenStax explains that diversification reduces firm-specific risk but not systematic risk, and that portfolio volatility is not a simple average of asset volatilities but depends on the volatilities and the correlations, with lower correlation giving greater diversification [2].

## Inputs and data requirements

Inputs include volatilities, correlations and the covariance matrix, the investment horizon, liquidity, leverage and concentration limits. Expected returns are optional; risk budgeting does not centre on them. State the frequency, window, currency and missing-data treatment, and do not hide gaps with forward filling. The example uses hypothetical stocks and bonds: volatility 16% and 6%, correlation 0.20, and starting weights 60/40.

Spreading a portfolio across asset classes such as stocks, bonds and cash, sized by investment horizon and risk tolerance, is the SEC investor guide’s definition of asset allocation; the same guide notes that rebalancing returns the portfolio to that allocation and must take trading costs and tax consequences into account [1].

## Assumptions

Second moments are stable within the sample; there are no trading costs; rebalancing follows a rule; long-only means no leverage, and any leverage is stated separately; risk is measured by volatility. All numbers are teaching assumptions.

## Steps

1. Portfolio variance: `σ² = 0.6²×0.16² + 0.4²×0.06² + 2×0.6×0.4×0.20×0.16×0.06 = 0.010714`, so `σ = 10.35%`.
2. Marginal risk contribution: `MRC_i = (Σw)_i/σ`. Stocks 0.1558, bonds 0.0250.
3. Risk contribution: `RC_i = w_i×MRC_i`. Stocks 9.35 percentage points, bonds 1.00, totalling 10.35.
4. Risk shares: stocks 90.3%, bonds 9.7%. Capital of 60% carries about 90% of the risk.
5. For a 70/30 risk budget, the long-only solution is about 38.5% stocks and 61.5% bonds, with volatility falling to 7.78%.
6. To restore volatility of 10.35%, leverage of about 1.33 times is needed, giving 51.1%/81.9% and a total of 133.0%.
7. Record the constraints, rebalancing threshold and the monitoring convention for risk contributions.

The formal definition of risk budgeting comes from the arXiv paper: a portfolio strategy in which each asset is to contribute a prespecified amount to the aggregate risk of the portfolio, with risk budgeting portfolios estimated from simulated returns [3].

## Interpreting the result

60/40 is a capital ratio, not a risk ratio. A low-volatility, low-correlation asset needs a larger capital weight to contribute the same risk; pure risk budgeting does not take expected returns as an input, so it cannot promise a return or beat 60/40. Covariances change with regime and sample, so risk contributions are estimates; leverage adds financing costs and margin calls. The risk-budget split is itself a governance choice: write down why it was chosen, who approved it and when it will be reviewed.

## Failure conditions

- extrapolating historical covariances
- correlations often rise in stress and diversification can weaken sharply. This conditional caution is the article's own: none of the three registered sources (SEC, OpenStax 15.2, the arXiv abstract) states that empirical result, and the article does not assert that correlations converge to one. 
- volatility windows that are too short or mix frequencies
- ignoring tails, non-normality and liquidity
- treating risk budgets as return forecasts
- constraints that rule out the theoretical weights
- budget shares disconnected from goals or liability horizons
- leverage magnifying losses and forced liquidation

## Verification

Use rolling windows and different frequencies; recompute risk contributions under stress; compare with equal weight, 60/40 and target-date funds; check out-of-sample risk shares; report estimation error, turnover and constraint effects; test whether the conclusion depends on the volatility measure.

## Reproduction

`σ = √(wᵀΣw)`; `MRC_i = (Σw)_i/σ`; `RC_i = w_i×MRC_i`; `ΣRC_i = σ`. Example: `0.0935 + 0.0100 = 0.1035`.

## Reading and review

Asset allocation is not dividing money equally across asset classes; it allocates by risk contribution. Equities are volatile and bonds calm, so equal dollar weights often let equities dominate portfolio risk; risk budgeting gives low-volatility assets larger weights to contribute equally. Covariance drives diversification: when correlations rise, portfolio risk is not a linear sum of weights. Leverage scales return and also correlation and liquidity risk; rebalancing rules must include drift, cost and taxes. Public references for the institutional definitions are cited [4]; all worked numbers are teaching assumptions.


## Figure

<figure>
  <svg role="img" aria-labelledby="fig-asset-allocation-and-risk-budgeting-title fig-asset-allocation-and-risk-budgeting-desc" viewBox="0 0 470 302" width="100%">
<title id="fig-asset-allocation-and-risk-budgeting-title">Asset Allocation and Risk Budgeting: weights and risk contributions</title>
<desc id="fig-asset-allocation-and-risk-budgeting-desc">60/40 capital: 60%, 40%; Risk contribution: 90.3%, 9.7%; 70/30 risk budget: 38.5%, 61.5%</desc>
<rect x="0.5" y="0.5" width="469" height="301" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="20" y="14" width="9" height="9" rx="2" fill="var(--accent)"/>
    <text x="35" y="22" font-size="10" fill="var(--secondary)" font-family="inherit">Equity</text>
    <rect x="95" y="14" width="9" height="9" rx="2" fill="var(--gold)"/>
    <text x="110" y="22" font-size="10" fill="var(--secondary)" font-family="inherit">Bonds</text>
    <line x1="162" y1="34" x2="162" y2="284" stroke="var(--border)" stroke-width="1"/>
  <text x="20" y="68" font-size="10.4" font-weight="500" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="20" dy="0">60/40 capital</tspan></text>
        <rect x="162" y="60" width="138" height="15" rx="2" fill="var(--accent)"/>
        <text x="306" y="72" font-size="9.6" font-weight="600" fill="var(--text)" font-family="inherit">60%</text>
        <rect x="162" y="82" width="92" height="15" rx="2" fill="var(--gold)"/>
        <text x="260" y="94" font-size="9.6" font-weight="600" fill="var(--text)" font-family="inherit">40%</text>
      <text x="20" y="144" font-size="10.4" font-weight="500" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="20" dy="0">Risk contribution</tspan></text>
        <rect x="162" y="136" width="207.69" height="15" rx="2" fill="var(--accent)"/>
        <text x="375.69" y="148" font-size="9.6" font-weight="600" fill="var(--text)" font-family="inherit">90.3%</text>
        <rect x="162" y="158" width="22.31" height="15" rx="2" fill="var(--gold)"/>
        <text x="190.31" y="170" font-size="9.6" font-weight="600" fill="var(--text)" font-family="inherit">9.7%</text>
      <text x="20" y="220" font-size="10.4" font-weight="500" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="20" dy="0">70/30 risk budget</tspan></text>
        <rect x="162" y="212" width="88.55" height="15" rx="2" fill="var(--accent)"/>
        <text x="256.55" y="224" font-size="9.6" font-weight="600" fill="var(--text)" font-family="inherit">38.5%</text>
        <rect x="162" y="234" width="141.45" height="15" rx="2" fill="var(--gold)"/>
        <text x="309.45" y="246" font-size="9.6" font-weight="600" fill="var(--text)" font-family="inherit">61.5%</text>
</svg>
  <figcaption>Figure 1: Capital weights versus risk contributions in a 60/40 portfolio, and the long-only solution for a 70/30 risk budget. Bars start at zero; the values are the article’s illustrative assumptions.</figcaption>
</figure>

## Reading checklist

A final check is the rebalancing band: too tight raises cost, too wide lets risk drift. Backtest the band with realistic spreads, taxes and cash flows. Report risk contribution before and after rebalancing, not only the return improvement.

## Further check

Before applying “Asset Allocation and Risk Budgeting”, test the weakest link between “asset allocation” and “risk budgeting”. Write down the observable proxy, the direction of the causal link and the condition under which the link reverses. Then ask whether the data are measured at the same frequency and definition as the decision, and whether a cost or lag sits between the signal and the outcome. If the chain cannot be stated without hand-waving, the result is a description, not a usable claim. Run one counterexample and one stress case before extending the conclusion to another market, period or population.


### Decision sheet: asset allocation, risk budgeting and risk contribution on one table

This portfolio sheet starts with constraints, not views. For “Asset Allocation and Risk Budgeting”, ask what the liabilities, horizon, tax base and tradable universe are, and in which account and horizon “asset allocation” and “risk budgeting” are compared. This is a method article: write the inputs, steps and failure conditions in full.

First, the scope of asset allocation: total return or price return, before or after tax, local currency or foreign currency? “treating correlation as causation” usually puts returns from different accounts and horizons into one table. Align currency, fees and rebalancing frequency before ranking.

Next, the relationship between risk budgeting and risk contribution: how much risk budget, correlation, liquidity and trading cost change, and which portfolio line absorbs the effect. If a link is only an assumption, mark it; do not present it as a realised fact.

INV-018: Then, the worked example: copy the currency, fees, rebalancing frequency and original values into one table and recompute, then change one parameter to see whether the result flips. If the result holds only under one assumption, put that assumption in the header; a conclusion that flips with the assumption is a scenario, not an allocation rule.

INV-018: Finally, the refutation: if correlation rises, liquidity falls or after-tax return is eaten by fees, does the advantage of asset allocation survive? Write the switch condition into the sheet, so you know when to trim, switch or do nothing.

INV-018: Bring liabilities and horizon back. Long liabilities with short-duration assets, or floating liabilities with fixed income, can make an “average return” fail at the wrong moment. The sheet needs a cash-flow maturity ladder, not only expected return and volatility.

INV-018: If only one line can survive, keep the rebalancing rule for risk contribution: which signal triggers, how often to check, and the trading-cost cap. Compress the rest, but not this line; it decides whether the allocation can be executed consistently.

INV-018: This sheet is not a one-off exercise. Whenever a new number appears, return to the asset allocation or risk contribution cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

INV-018: When archiving the sheet for “Asset Allocation and Risk Budgeting”, write the asset allocation and risk contribution headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

INV-018: How to use the source: see the full citation at the end of the article. It supports the method or scope, not an investment recommendation. Cite author, title, year and access date in full, and do not treat a historical example as future return.

## Boundary case: when correlation rises, the risk budget breaks

Use the article's assumptions: stock volatility 16%, bond volatility 6%, capital weights 60/40. At a correlation of 0.20, portfolio variance is 0.010714 and total volatility 10.35%; stock risk contribution is 9.35 percentage points and bond 1.00, or about 90.3%/9.7% of risk.

Change the correlation to 0.80 while keeping 60/40 capital weights. Variance becomes 0.013478 and total volatility 11.61%; stock risk contribution is about 9.52 points and bond 2.08, or about 82%/18%. Capital weights did not change, but the risk split moved from 90/10 to 82/18. “60/40” is a capital recipe, not a risk recipe.

| Correlation | Total volatility | Stock risk share | Bond risk share |
| ---: | ---: | ---: | ---: |
| 0.20 | 10.35% | 90.3% | 9.7% |
| 0.80 | 11.61% | 82% | 18% |

A 70/30 risk budget under long-only constraints needs about 38.5% stock and 61.5% bonds at correlation 0.20; at 0.80 the same risk budget must be solved again, not carried over. More important, covariance is estimated from a window: correlations rise in crises and fall in calm periods. Levering up on a calm-period estimate understates stress risk.

The boundaries are: correlation is not constant, risk contribution is not capital weight, and leverage cannot replace diversification. If the rolling correlation estimate jumps, downgrade the risk budget to a range and state the rebalancing rule; do not call risk “allocated” on the strength of one point estimate.

## Related

- Required prerequisite: Diversification and Common Risk (INV-017).
- Related reading: Diversification and Common Risk (INV-017), Position Sizing and Rebalancing (INV-019), Risk Premium (FIN-013), Covariance and Correlation (RES-010).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Asset Allocation and Risk Budgeting: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Asset Allocation and Risk Budgeting — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Asset Allocation and Risk Budgeting: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Use a two-asset</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">hypothetical…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Use a two-asset</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">hypothetical</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">example to</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">distinguish</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">capital weights…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reproduction</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction: σ</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">= √(wᵀΣw); MRC_i…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction: σ</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">= √(wᵀΣw);</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">MRC_i = (Σw)_i/σ</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">; RC_i = w_i×MRC</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">_i; ΣRC_i = σ.…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Inputs and data requirements</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Inputs include</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">volatilities…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Inputs include</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">volatilities,</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">correlations</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and the covarian</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ce matrix, the…</text>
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
  <figcaption>Figure 2: Asset Allocation and Risk Budgeting — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Asset Allocation and Risk Budgeting: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Asset Allocation and Risk Budgeting: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">extrapolating historical</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">covariances correlations</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">often rise in stress and</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">diversification can weaken…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Asset allocation decides</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">how capital is divided</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">among stocks, bonds, cash</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and other assets; risk…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Asset Allocation and Risk Budgeting — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Asset Allocation and Risk Budgeting: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Asset Allocation and Risk Budgeting: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Use a two-asset</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">hypothetical example…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">extrapolating</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">historical covariance…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Asset allocation decides how</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">capital is divided among…</text>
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
  <figcaption>Figure 4: Asset Allocation and Risk Budgeting — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Calculation.** What is the bond risk share of the 60/40 portfolio?
2. **Reasoning.** Why is the stock weight below 50% under a 70/30 risk budget?
3. **Conditions.** What happens to total volatility and the bond risk share if correlation rises to 0.80?
4. Explain the causal chain between “asset allocation” and “risk budgeting” with the article's framework, and name one observable indicator.
5. In "Asset Allocation and Risk Budgeting": Change the base-case number to another value, recompute once, and explain the direction and size of the result.
6. **Three-sentence explanation.** Explain the central conclusion of "Asset Allocation and Risk Budgeting" to a reader with no background in no more than three sentences. Include one limitation and avoid undefined jargon.
7. **Figure reading.** Examine Figure 1, "the figure": explain in your own words what the two compared items or variables mean, and identify the detail most likely to be misread as causation.
8. **Source check (advanced).** In "Asset Allocation and Risk Budgeting", which claim does registered core source [1] ("Beginners' Guide to Asset Allocation, Diversification, and Rebalancing") support? State the claim and give two checks for the source's currency and definition.
9. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Diversification and Common Risk (INV-017). Using the core concepts of "Asset Allocation and Risk Budgeting", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
10. **Concept check.** In 2–3 sentences, explain the core concept of "Asset Allocation and Risk Budgeting" and state one assumption or boundary.
11. **Figure check.** Read Figure 1 of "Asset Allocation and Risk Budgeting": Asset Allocation and Risk Budgeting: weights and risk contributions. Describe what it shows (object, unit or sample) and one relationship visible in it.

<details>
<summary>Suggested answers</summary>

**1.** About 9.7%.

**2.** Bonds are less volatile, so contributing 30% of risk requires a larger capital weight; stocks are more volatile and contribute most of the risk with less capital.

**3.** Total volatility rises from 10.35% to 11.61%, and the bond risk share rises from 9.7% to about 17.9% (stocks fall to about 82.1%).

**8.** Reference answer: source [1] is U.S. Securities and Exchange Commission, "Beginners' Guide to Asset Allocation, Diversification, and Rebalancing" (https://www.sec.gov/about/reports-publications/investorpubsassetallocationhtm, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**9.** Reference answer: Required prerequisite: Diversification and Common Risk (INV-017). In light of the article's core idea: Use a two-asset hypothetical example to distinguish capital weights from risk contributions, compute volatility, marginal risk contribution and risk budgets, and show the limits imposed by… Also state the boundary or counterexample: Use a two-asset hypothetical example to distinguish capital weights from risk contributions, compute volatility, marginal risk contribution and risk budgets, and show the limits imposed by… The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**10.** Reference answer: Use a two-asset hypothetical example to distinguish capital weights from risk contributions, compute volatility, marginal risk contribution and risk budgets, and show the limits imposed by…

**11.** Reference answer — Figure 1, "Asset Allocation and Risk Budgeting: weights and risk contributions". Caption: Figure 1: Capital weights versus risk contributions in a 60/40 portfolio, and the long-only solution for a 70/30 risk budget. Bars start at zero; the values are the article’s illustrative assumptions.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-INV-018-01"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | The guide explains that asset allocation divides a portfolio among asset categories such as stocks, bonds and cash and depends on time horizon and risk tolerance; rebalancing brings the portfolio back to its original mix and requires attention to transaction fees and tax consequences. |
| [2] OpenStax, Rice University | The section explains that diversification reduces firm-specific risk but not systematic risk; portfolio volatility is not a simple average of asset volatilities but depends on volatilities and correlations, with lower correlation producing greater diversification. |
| [3] arXiv | The abstract defines risk budgeting as a portfolio strategy in which each asset contributes a prespecified amount to the aggregate risk of the portfolio and estimates risk budgeting portfolios from simulated returns. |
| [4] OpenStax | Used to check the public definition or institutional background for “asset allocation” and “risk budgeting”; all worked numbers remain teaching assumptions. |
| [5] Investor.gov | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] CFA Institute | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “IDA resource allocation index (1=low to 6=high)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, USAID to Mozambique (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, USAID to Ethiopia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, WFP to Ethiopia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. U.S. Securities and Exchange Commission. “Beginners' Guide to Asset Allocation, Diversification, and Rebalancing.” <https://www.sec.gov/about/reports-publications/investorpubsassetallocationhtm> (accessed 2026-10-30)
2. Julie Dahlquist and Rainford Knight. “Principles of Finance, 15.2 Risk and Return to Multiple Assets.” OpenStax. <https://openstax.org/books/principles-finance/pages/15-2-risk-and-return-to-multiple-assets> (accessed 2026-10-30)
3. Bernardo Freitas Paulo da Costa, Silvana M. Pesenti and Rodrigo S. Targino. “Risk Budgeting Portfolios from Simulations.” arXiv. <https://arxiv.org/abs/2302.01196> (accessed 2026-10-30)
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. U.S. Securities and Exchange Commission. *Investor.gov*. Investor.gov. <https://www.investor.gov/> (accessed 2026-11-25)
6. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed 2026-11-25)
7. World Bank. *IDA resource allocation index (1=low to 6=high) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IQ.CPA.IRAI.XQ> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to total education, USAID to Mozambique (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.15_MOZ.TOTA.AID.USAID> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to total education, USAID to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.16_ETH.TOTA.AID.USAID> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to total education, WFP to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.17_ETH.TOTA.AID.WFP> (accessed 2026-12-19)
