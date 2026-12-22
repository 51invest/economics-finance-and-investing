---
lang: en
title: Introduction to Asset Pricing Models
slug: asset-pricing-models-introduction
summary: >-
  Asset pricing models map systematic risk to a required return, which is then
  used to discount cash flows; CAPM is the simplest one-factor benchmark.
---

## Definition

An asset pricing model maps an asset’s systematic risk to an expected return, which is then used to discount future cash flows — this article’s own summary. The capital asset pricing model (CAPM) prices systematic risk only; the textbook reads verbatim "The CAPM focuses on systematic risk, rather than a stock’s individual risk, because firm-specific risk can be eliminated through diversification."[3], so this article treats it as the benchmark built on a single risk factor and measures an asset’s sensitivity to the market with beta, defined on the same page verbatim as "The systematic risk of a particular stock is measured by how much the stock moves with the market. The measure of how much a stock moves with the market is known as its beta."[3]. The risk of an individual asset is, verbatim, "This uncertainty about what the return will be is referred to as risk.", and its most common measure is the standard deviation of returns — "The most commonly used measure of volatility of returns in finance is the standard deviation of the returns."[1].

## Intuition

Two projects each expect to pay 108 yuan (CNY) one year from now, but one has beta 0.8 and the other 1.2. With a 4.0% risk-free rate and a 5.0% market risk premium, the first requires a return of 8.0% and the second 10.0%. Their values today are 100.00 yuan and 98.18 yuan. For the same future cash flow, higher systematic risk means a lower price today.

## Formal expression

CAPM:

<div class="formula" role="math" aria-label="Expected return equals the risk-free rate plus beta times the market return minus the risk-free rate">E[R_i] = R_f + β_i × (E[R_m] - R_f)</div>

Beta:

<div class="formula" role="math" aria-label="Beta equals the covariance of asset and market returns divided by the variance of market returns">β_i = Cov(R_i, R_m) / Var(R_m)</div>

The display above is the CAPM equation the textbook gives; its text layer reads "Re=Rf + Beta × (Rm - Rf)" (the math markup repeats the same formula twice and this article quotes one occurrence)[3], with the variables defined verbatim "where Re is the expected return of the asset, Rf is the risk-free rate of return, and Rm is the expected return of the market."[3] — the page sets the subscripts as Re, Rf and Rm, while this article uses `E[R_i]`, `R_f` and `E[R_m]` for the same quantities. Here `E[R_i]` is the asset's expected return, `R_f` the risk-free rate, `E[R_m]` the expected return of the market portfolio and `E[R_m] - R_f` the market risk premium (MRP). Writing beta as `Cov` over `Var` is **a definition this article supplies**: that section defines beta only as how much a stock moves with the market[3] and never uses covariance or variance. Returns and rates are percentages over the horizon used here (one year), beta is a ratio and so carries no unit, and cash flows and prices are in yuan. One-period pricing:

<div class="formula" role="math" aria-label="Current price equals expected next-period cash flow divided by one plus the required return">P_0 = E[CF_1] / (1 + E[R_i])</div>

Multi-period valuation discounts each expected cash flow at its own required return; when the horizon or the risk changes, do not apply one discount rate to all of them. In equilibrium, expected and required returns coincide.

## Conditions and limits

The next three bullets are **assumptions this article lists**, not the wording of section 15.3, which never uses assumption, homogeneous, frictionless or mean-variance (asserted against the whole page). Cite a verbatim source for an assumptions list in a valuation report or paper:

- Investors are risk averse, care only about mean and variance, and decide over one period.
- Investors share the same expectations for expected returns, variances and covariances.
- Unlimited risk-free borrowing and lending, frictionless markets, and a market portfolio containing all tradable assets.
- CAPM prices only systematic risk [3]; diversification reduces idiosyncratic risk, and the systematic kind stays, verbatim "This systematic risk cannot be eliminated through diversification."[2].
- Beta and expected returns are not directly observable; estimates from historical data carry sampling error and instability.
- CAPM is a benchmark, not a precise forecast; multifactor models add other risk factors.

## Worked example

All numbers are hypothetical teaching assumptions; amounts are in yuan (CNY) and returns are percentages over one year. Let `R_f = 4.0%`, the market risk premium `MRP = 5.0%`, and the expected cash flow one year out `E[CF_1] = 108 yuan`.

- `β = 0.8`: `E[R] = 4.0% + 0.8 × 5.0% = 8.0%`; `P_0 = 108 yuan / 1.08 = 100.00 yuan`.
- `β = 1.2`: `E[R] = 4.0% + 1.2 × 5.0% = 10.0%`; `P_0 = 108 yuan / 1.10 = 98.18 yuan`.

If both trade at 100.00 yuan, the beta-1.2 asset offers an expected return of 8.0% (`108 yuan / 100.00 yuan - 1 = 8.0%`), below its 10.0% required return, so the model values it at 98.18 yuan; under the model's assumptions it is relatively overvalued. This conclusion depends on the beta, MRP and cash-flow estimates, is not a certain fact, and is not investment advice.

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-sml-title-en fig-sml-desc-en" viewBox="0 0 520 300" width="100%">
    <title id="fig-sml-title-en">Security market line: required return rises with beta</title>
    <desc id="fig-sml-desc-en">Horizontal axis beta, vertical axis required return; risk-free rate 4.0%, market risk premium 5.0%, beta 0.8 maps to 8.0% and beta 1.2 to 10.0%.</desc>
    <g stroke="var(--border)" stroke-width="1">
      <line x1="70" y1="30" x2="70" y2="240"></line>
      <line x1="70" y1="240" x2="490" y2="240"></line>
      <line x1="70" y1="187.5" x2="490" y2="187.5" stroke-dasharray="4 4"></line>
      <line x1="70" y1="135" x2="490" y2="135" stroke-dasharray="4 4"></line>
      <line x1="70" y1="82.5" x2="490" y2="82.5" stroke-dasharray="4 4"></line>
      <line x1="70" y1="30" x2="490" y2="30" stroke-dasharray="4 4"></line>
    </g>
    <line x1="70" y1="170" x2="490" y2="38.75" stroke="var(--accent)" stroke-width="2"></line>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="64" y="255">0</text>
      <text x="204" y="255">0.5</text>
      <text x="344" y="255">1.0</text>
      <text x="490" y="255" text-anchor="middle">1.5</text>
      <text x="56" y="244" text-anchor="end">0%</text>
      <text x="56" y="191.5" text-anchor="end">3%</text>
      <text x="56" y="139" text-anchor="end">6%</text>
      <text x="56" y="86.5" text-anchor="end">9%</text>
      <text x="56" y="34" text-anchor="end">12%</text>
      <text x="510" y="255">β</text>
      <text x="70" y="20">Required return</text>
    </g>
    <circle cx="294" cy="100" r="4" fill="var(--accent)"></circle>
    <circle cx="406" cy="65" r="4" fill="var(--accent)"></circle>
    <g fill="var(--accent)" font-size="11" font-family="inherit">
      <text x="270" y="92">0.8, 8.0%</text>
      <text x="430" y="62">1.2, 10.0%</text>
    </g>
    <text x="78" y="185" fill="var(--muted)" font-size="11" font-family="inherit">4.0%</text>
  </svg>
  <figcaption>Figure 1: Security market line with a 4.0% intercept and a 5.0% slope. Values are hypothetical teaching inputs; see Table 1.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

Table 1: Beta and required return (hypothetical)

| β | Required return |
| ---: | ---: |
| 0.0 | 4.0% |
| 0.8 | 8.0% |
| 1.0 | 9.0% |
| 1.2 | 10.0% |
| 1.5 | 11.5% |

## Common misconceptions

- **High beta always delivers high returns.** No. It raises the required return, and the realized return can still fall short — verbatim "However, no investment is a sure thing. The return may not be what the investor was expecting."[1].
- **CAPM gives precise prices.** No. It relies on unobservable expectations and the market portfolio, and input errors pass into prices.
- **Diversification eliminates all risk.** No. It reduces idiosyncratic risk; systematic risk remains [2].
- **Beta is a permanent constant.** No. It varies with sample period, market proxy and leverage.

### Decision sheet: asset pricing, capital asset pricing model and beta on one table

This reconciliation sheet does not start with “worth it” or “not worth it”. Ask when the cash flows occur, who bears which risk, and whether “asset pricing” and “capital asset pricing model” share the same scope. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion.

The first line is asset pricing: nominal or real, before or after tax, annualised or period value? Is the denominator principal, assets or income? “treating correlation as causation” often comes from mixing two denominators. Write the interest basis, the fee convention and the start date before comparing yields.

The second line is the transmission from capital asset pricing model to beta: fees, tenor, liquidity or credit conditions change one cash flow first, then the result. Order the statement by date, not by percentage; cash arriving today and cash arriving in two days can be two different trades.

FIN-015: The third line is the worked example: copy the dates, amounts, interest basis and fee convention into one cash-flow table and recompute, then change one parameter to see whether the terminal value flips. If a cent is missing, find the date it belongs to; if the fee is charged on the gross balance rather than deducted from the net rate, the terminal value will be lower still.

FIN-015: The fourth line is the refutation: if the fee is charged on assets, the tenor is shortened, the credit spread widens or the liquidity discount grows, does the conclusion reverse? The switch point is the product boundary, not a slogan about the long run.

FIN-015: Put taxes and rights back in. Tax changes the ranking, fees change the terminal value, and early redemption, penalties and guarantees change executability. On one statement, nominal yield, after-tax yield and redemption value must be separate lines.

FIN-015: If only one line can survive, keep the date and amount of the beta cash flow: when it comes in, when it goes out, and who bears the loss first. Compress the rest, but not this line; it decides whether the trade can actually be executed.

FIN-015: This sheet is not a one-off exercise. Whenever a new number appears, return to the asset pricing or beta cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

FIN-015: When archiving the sheet for “Introduction to Asset Pricing Models”, write the asset pricing and beta headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

FIN-015: How to use the source: see the full citation at the end of the article. It supports the product definition or calculation convention, not a return promise. Cite author, title, year and access date in full, and do not treat an example number as a market quote.

## Boundary case: beta and the market risk premium move together

The article's baseline is R_f = 4.0%, MRP = 5.0%, E[CF_1] = 108. At beta 1.2 the required return is 10.0% and the price is 108 / 1.10 = 98.18; at beta 0.8 the required return is 8.0% and the price is 100.00. With the same cash flow, the higher-beta asset is cheaper.

Change MRP from 5.0% to 3.0%. At beta 1.2 the required return becomes 4.0% + 1.2 × 3.0% = 7.6%, and the price 108 / 1.076 = 100.37; at beta 0.8 the required return is 6.4% and the price 101.50. Both get more expensive, but the high-beta asset gains more. If MRP rises to 7.0%, beta 1.2 requires 12.4% and the price is 96.09; beta 0.8 requires 9.6% and the price is 98.54. High beta is more sensitive to MRP.

| MRP | Beta 0.8 required | Beta 0.8 price | Beta 1.2 required | Beta 1.2 price |
| ---: | ---: | ---: | ---: | ---: |
| 3.0% | 6.4% | 101.50 | 7.6% | 100.37 |
| 5.0% | 8.0% | 100.00 | 10.0% | 98.18 |
| 7.0% | 9.6% | 98.54 | 12.4% | 96.09 |

The boundaries: beta is not a permanent constant and moves with the sample window, market proxy, and leverage; MRP is an expectation, not an observation. If beta is estimated at 0.9 instead of 1.2, required returns and prices reorder; if beta is estimated over 60 months while leverage changes, financial risk enters the estimate. CAPM gives a conditional ranking, not an exact price. If prices barely move when inputs change, check whether beta and MRP were treated as constants before calling the model accurate.

## Related

- Required prerequisite: Risk Premium (FIN-013), The Law of One Price and No-Arbitrage (FIN-014).
- Related reading: Cost of Capital (FIN-016), Return, Risk and Cost Trade-offs (INV-002), Bond Rights and Cash Flows (MKT-004), Diversification and Common Risk (INV-017), Comparability in Relative Valuation (INV-010).
- Background: [5] NBER Working Paper 4022; used only to check the concept and institutional convention, not to replace numbers in the body.
- Background entry points: [6][7]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Reading and review

An asset-pricing model is not a formula that computes future returns; it decomposes return into compensated risk. CAPM measures sensitivity to the market portfolio with beta, and the security market line writes expected return as the risk-free rate plus beta times the equity risk premium. It needs strong assumptions: an observable market portfolio, no frictions and priceable risk. In practice beta changes with the estimation window and the market portfolio is hard to observe fully. Report beta's interval, the source of the premium and the unexplained residual instead of treating a line as truth. Public references for the institutional definitions are cited [4]; all worked numbers are teaching assumptions.


## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Introduction to Asset Pricing Models: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Introduction to Asset Pricing Models — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Introduction to Asset Pricing Models: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Asset pricing</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">models map…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Asset pricing</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">models map</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">systematic risk</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">to a required</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">return, which…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: An</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">asset pricing…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: An</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">asset pricing</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">model maps an</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">asset’s systemat</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ic risk to an…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">All numbers are</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">hypothetical…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">All numbers are</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">hypothetical</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">teaching assumpt</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ions; amounts</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">are in yuan…</text>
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
  <figcaption>Figure 2: Introduction to Asset Pricing Models — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Introduction to Asset Pricing Models: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Introduction to Asset Pricing Models: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The next three bullets are</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">assumptions this article</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">lists, not the wording of</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">section 15.3, which never…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">An asset pricing model maps</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">an asset’s systematic risk</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">to an expected return,</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">which is then used to…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Introduction to Asset Pricing Models — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Introduction to Asset Pricing Models: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Introduction to Asset Pricing Models: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Asset pricing models</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">map systematic risk…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The next three</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">bullets are assumptio…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">An asset pricing model maps an</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">asset’s systematic risk to an…</text>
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
  <figcaption>Figure 4: Introduction to Asset Pricing Models — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Concept.** In CAPM, what should the expected return of an asset with beta 1.0 equal?
2. **Calculation.** `R_f = 4.0%`, `MRP = 5.0%`, `β = 0.8`. What is the required return? If next-period expected cash flow is 108 yuan, what is the value today?
3. **Conditions.** Why should a CAPM estimate for a small-cap stock not be treated as precise?
4. Explain the causal chain between “asset pricing” and “capital asset pricing model” with the article's framework, and name one observable indicator.
5. In "Introduction to Asset Pricing Models": Change the base-case number to another value, recompute once, and explain the direction and size of the result.
6. **Figure reading.** Examine Figure 1, "the figure": explain in your own words what the two compared items or variables mean, and identify the detail most likely to be misread as causation.
7. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "asset pricing".
8. **Source check (advanced).** In "Introduction to Asset Pricing Models", which claim does registered core source [1] ("Principles of Finance 2e, 15.1 Risk and Return to an Individual Asset") support? State the claim and give two checks for the source's currency and definition.
9. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Risk Premium (FIN-013), The Law of One Price and No-Arbitrage (FIN-014). Using the core concepts of "Introduction to Asset Pricing Models", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
10. **Concept check.** In 2–3 sentences, explain the core concept of "Introduction to Asset Pricing Models" and state one assumption or boundary.
11. **Figure check.** Read Figure 1 of "Introduction to Asset Pricing Models": Security market line: required return rises with beta. Describe what it shows (object, unit or sample) and one relationship visible in it.

<details>
<summary>Suggested answers</summary>

**1.** The expected market return, `R_f + MRP = 9.0%`.

**2.** A required return of 8.0%; `108 yuan / 1.08 = 100.00 yuan`.

**3.** Beta and the market risk premium are estimates; sample period, market proxy, liquidity and firm changes create error. Use sensitivity analysis and consider multifactor models.

**8.** Reference answer: source [1] is OpenStax, "Principles of Finance 2e, 15.1 Risk and Return to an Individual Asset" (https://openstax.org/books/principles-finance-2e/pages/15-1-risk-and-return-to-an-individual-asset, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**9.** Reference answer: Required prerequisite: Risk Premium (FIN-013), The Law of One Price and No-Arbitrage (FIN-014). In light of the article's core idea: An asset pricing model maps an asset’s systematic risk to an expected return, which is then used to discount future cash flows — this article’s own summary.  Also state the boundary or counterexample: An asset pricing model maps an asset’s systematic risk to an expected return, which is then used to discount future cash flows — this article’s own summary.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**10.** Reference answer: An asset pricing model maps an asset’s systematic risk to an expected return, which is then used to discount future cash flows — this article’s own summary. 

**11.** Reference answer — Figure 1, "Security market line: required return rises with beta". Caption: Figure 1: Security market line with a 4.0% intercept and a 5.0% slope. Values are hypothetical teaching inputs; see Table 1.; sample: the article’s own argument; units as stated in the text.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-015-01"></div>

<div data-photo="PH-FIN-015-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | An individual asset's risk is the uncertainty of its return, verbatim "This uncertainty about what the return will be is referred to as risk."; return volatility is the risk ("In finance, this volatility of returns is considered risk.") and its most common measure is the standard deviation of returns ("The most commonly used measure of volatility of returns in finance is the standard deviation of the returns."); realized returns may differ from what was expected ("However, no investment is a sure thing. The return may not be what the investor was expecting."). Firm-specific risk gets its own subsection. This section does not present CAPM or a covariance-over-variance form of beta. |
| [2] OpenStax | Diversification reduces firm-specific risk but cannot remove systematic risk, verbatim "This systematic risk cannot be eliminated through diversification."; portfolio standard deviation falls quickly with the number of stocks to a level it cannot go below. The words homogeneous and frictionless never appear on this page. |
| [3] OpenStax | CAPM prices only systematic risk, verbatim "The CAPM focuses on systematic risk, rather than a stock’s individual risk, because firm-specific risk can be eliminated through diversification."; beta is defined verbatim "The systematic risk of a particular stock is measured by how much the stock moves with the market. The measure of how much a stock moves with the market is known as its beta."; the equation appears in the page's text layer as "Re=Rf + Beta × (Rm - Rf)" (the math markup repeats the same formula twice and this article quotes one occurrence), with the variables defined verbatim "where Re is the expected return of the asset, Rf is the risk-free rate of return, and Rm is the expected return of the market." — the page sets the subscripts as Re, Rf and Rm, while this article uses `E[R_i]`, `R_f` and `E[R_m]` for the same quantities. The words assumption, homogeneous, frictionless, mean-variance, covariance and variance never appear in this section (asserted against the whole page), so it carries neither an assumptions list nor the covariance-over-variance form of beta, and never calls CAPM a one-factor model. |
| [4] OpenStax | Used to check the public definition or institutional background for “asset pricing” and “capital asset pricing model”; all worked numbers remain teaching assumptions. |
| [5] NBER Working Paper 4022 | Background and institutional entry point only; used to check the historical origin or official convention behind the concept. Numbers in the body still follow the original sources. |
| [6] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [8] World Bank | The World Bank Open Data indicator “Net capital account (BoP, current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Taxes on income, profits and capital gains (current LCU)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Taxes on income, profits and capital gains (% of revenue)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Taxes on income, profits and capital gains (% of total taxes)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Unemployed-Bottom 40 Percent (%), Female” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “15.1 Risk and Return to an Individual Asset.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/15-1-risk-and-return-to-an-individual-asset> (accessed 2026-10-30)
2. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “15.2 Risk and Return to Multiple Assets.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/15-2-risk-and-return-to-multiple-assets> (accessed 2026-10-30)
3. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “15.3 The Capital Asset Pricing Model (CAPM).” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/15-3-the-capital-asset-pricing-model-capm> (accessed 2026-10-30)
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. Eugene F. Fama and Kenneth R. French. *Common Risk Factors in the Returns on Stocks and Bonds*. NBER Working Paper 4022. <https://www.nber.org/papers/w4022> (accessed 2026-11-25)
6. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
7. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
8. World Bank. *Net capital account (BoP, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/BN.TRF.KOGT.CD> (accessed 2026-12-19)
9. World Bank. *Taxes on income, profits and capital gains (current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.TAX.YPKG.CN> (accessed 2026-12-19)
10. World Bank. *Taxes on income, profits and capital gains (% of revenue) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.TAX.YPKG.RV.ZS> (accessed 2026-12-19)
11. World Bank. *Taxes on income, profits and capital gains (% of total taxes) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.TAX.YPKG.ZS> (accessed 2026-12-19)
12. World Bank. *Unemployed-Bottom 40 Percent (%), Female — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.2.Unemp.B40> (accessed 2026-12-19)
