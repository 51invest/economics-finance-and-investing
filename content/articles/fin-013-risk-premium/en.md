---
lang: en
title: Risk Premium
slug: risk-premium
summary: A risk premium is the expected return above the risk-free rate; it compensates non-diversifiable risk, not every kind of volatility.
---


> By the end of this article, you can separate a quoted spread, a risk premium, and a realized excess return, and use CAPM to calculate a required return instead of treating a high yield as a high premium.

## Definition

A risk premium is the part of a risky asset’s expected return above the risk-free rate; it compensates for bearing risk[1][3]. The market risk premium is the expected return on the market portfolio minus the risk-free rate, and an asset’s risk premium is scaled to its systematic risk[3].

## Intuition

Suppose that, in one currency, a one-year government bond yields 4.0% and a corporate bond of the same maturity yields 6.5%; this article takes the same-maturity government bond as the risk-free reference, while the textbook's usual proxy is the three-month US Treasury bill rate[1]. Part of the 2.5-point spread compensates default and liquidity risk[2], so only the remainder is closer to an expected premium. Equity risk premiums compensate market risk that cannot be diversified away, not firm-specific risk.

## Formal expression

Asset risk premium:

<div class="formula" role="math" aria-label="Asset risk premium equals expected asset return minus the risk-free rate">RP_i = E[R_i] - R_f</div>

Market risk premium:

<div class="formula" role="math" aria-label="Market risk premium equals expected market return minus the risk-free rate">MRP = E[R_m] - R_f</div>

Capital asset pricing model (CAPM):

<div class="formula" role="math" aria-label="Expected return equals the risk-free rate plus beta times the market risk premium">E[R_i] = R_f + β_i × MRP</div>

Here `E[R_i]` is expected return, `R_f` is the risk-free rate, `E[R_m]` is the expected market return, and `β_i = Cov(R_i, R_m) / Var(R_m)` measures systematic risk: `Cov` and `Var` are covariance and variance, whose sample estimators and units are set out in the main article on covariance and correlation (RES-010), and the textbook defines beta as the slope of a regression on market returns, so this formula is the same slope written in different notation[3]. A quoted yield can be roughly split into the risk-free rate, credit, liquidity and term premiums[2]; this is an analytical framework, not an accounting identity.

## Conditions and limits

- The risk premium is expected, not realized; ex-post excess returns can be negative.
- Match currency, horizon, tax, liquidity and default characteristics.
- The risk-free rate is only low-default-risk; inflation, duration and reinvestment risk remain, so match its maturity to the cash flows.
- Under the CAPM assumptions it is systematic risk that is compensated and diversifiable idiosyncratic risk that does not raise the required return[3]; this is a result of the model, not a claim about every market.
- A quoted spread contains expected default losses and a liquidity compensation, and the textbook also lists the taxability of bond interest and the likelihood of a call among the factors behind yields[2] (a call feature is one kind of embedded option), so the spread usually exceeds the expected premium.
- This article holds the market risk premium fixed only to work the example; in practice it varies with the economic regime and the estimation window, so it is not a constant. That scope note is this article’s own convention, not a sourced result.

## Worked example

All numbers are hypothetical teaching assumptions; every rate is quoted in the same currency and on the same maturity basis, and MRP, required return and risk premium are annual percentages (differences in percentage points). Let `R_f = 4.0%` and `E[R_m] = 9.0%`, so `MRP = 9.0% - 4.0% = 5.0%`.

- `β = 0.8`: `E[R_i] = 4.0% + 0.8 × 5.0% = 8.0%`; asset risk premium `4.0%`.
- `β = 1.2`: `E[R_i] = 4.0% + 1.2 × 5.0% = 10.0%`; asset risk premium `6.0%`.

A same-maturity corporate bond yielding 6.5% over a 4.0% government bond has a 2.5-point spread. With 1.0 point of expected default loss, the remaining 1.5 points are closer to an expected excess return (before liquidity and taxes).

## Figure

Table 1: Required return and risk premium by beta (percentage per year, hypothetical)

| β | Market risk premium | Asset risk premium | Required return |
| ---: | ---: | ---: | ---: |
| 0.0 | 5.0% | 0.0% | 4.0% |
| 0.8 | 5.0% | 4.0% | 8.0% |
| 1.0 | 5.0% | 5.0% | 9.0% |
| 1.2 | 5.0% | 6.0% | 10.0% |

A higher beta raises the asset risk premium; this is a model relationship, not a guarantee about realized returns.

<figure>
  <svg role="img" aria-labelledby="fig-rp-title fig-rp-desc" viewBox="0 0 420 210" width="100%">
    <title id="fig-rp-title">Required return rises linearly with beta</title>
    <desc id="fig-rp-desc">The vertical axis is required return in percent on a zero baseline, the horizontal axis is beta. Four points: beta 0 at 4 percent, 0.8 at 8 percent, 1.0 at 9 percent and 1.2 at 10 percent, all on one straight line whose slope is five percentage points per unit of beta.</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <polyline points="70,125.5 253,70.9 299,57.3 344,43.6" fill="none" stroke="var(--accent)" stroke-width="2.5"></polyline>
    <g fill="var(--gold)">
      <circle cx="70" cy="125.5" r="5"></circle>
      <circle cx="253" cy="70.9" r="5"></circle>
      <circle cx="299" cy="57.3" r="5"></circle>
      <circle cx="344" cy="43.6" r="5"></circle>
    </g>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">Required return (%, zero baseline)</text>
      <text x="82" y="145">risk-free 4.0%</text>
      <text x="255" y="62">8.0%</text>
      <text x="301" y="48">9.0%</text>
      <text x="336" y="36">10.0%</text>
      <text x="64" y="198">β = 0</text>
      <text x="241" y="198">0.8</text>
      <text x="291" y="198">1.0</text>
      <text x="336" y="198">1.2</text>
      <text x="170" y="150">slope = market premium 5.0%</text>
    </g>
  </svg>
  <figcaption>Figure 1: with `required return = risk-free rate + β × market risk premium`, a 4.0% risk-free rate and a 5.0% market premium give 4.0%, 8.0%, 9.0% and 10.0% at β of 0, 0.8, 1.0 and 1.2 - five percentage points per unit of beta. The axis starts at zero and the line is drawn from the table values; the numbers are teaching assumptions.</figcaption>
</figure>

## Common misconceptions

- **Risk premium equals historical excess return.** No. It is an ex-ante expectation; history reflects luck and valuation changes.
- **The whole high-yield spread is a risk premium.** No. It also contains expected default losses, liquidity, taxes and covenants.
- **Higher volatility always means a higher premium.** Not necessarily. Systematic risk is what the model prices; diversifiable idiosyncratic risk earns no premium, and the definitions of diversification and idiosyncratic risk are in the main article on diversification and common risk (INV-017).
- **The risk-free rate is truly riskless.** No. It usually means only very low default risk; inflation, duration and reinvestment risk remain.

## Figures in plain language

The three figures decompose a quoted spread, put expected and realized excess returns side by side, and trace the CAPM chain; all rates remain the article's illustrative assumptions.

<figure>
  <svg role="img" aria-labelledby="fig-spread-stack-title-en fig-spread-stack-desc-en" viewBox="0 0 440 220" width="100%">
    <title id="fig-spread-stack-title-en">Only part of a 2.5-point spread is close to a risk premium</title>
    <desc id="fig-spread-stack-desc-en">Stacked bar: the spread between a 6.5% corporate bond and a 4.0% government bond is 2.5 percentage points; expected default loss is 1.0 point, and the remaining 1.5 points also include liquidity, tax, and covenant compensation, so it is not all risk premium.</desc>
    <text x="20" y="24" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">6.5% − 4.0% = 2.5 points, not 2.5 points of risk premium</text>
    <rect x="60" y="76" width="128" height="44" fill="var(--gold)" opacity="0.65"/>
    <rect x="188" y="76" width="192" height="44" fill="var(--accent)" opacity="0.55"/>
    <text x="124" y="103" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Expected default 1.0</text>
    <text x="284" y="103" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Remaining 1.5: liquidity, tax, terms</text>
    <text x="60" y="64" font-size="9" fill="var(--muted)" font-family="inherit">Quoted spread 2.5 percentage points</text>
    <text x="60" y="146" font-size="9" fill="var(--muted)" font-family="inherit">After default loss, the rest is closer to excess return (still includes liquidity/tax).</text>
    <text x="60" y="166" font-size="9" fill="var(--muted)" font-family="inherit">So “all spread is risk premium” is false; 2.5 is not the required-return increment.</text>
    <text x="20" y="202" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">Unit: percentage points/year; figures are illustrative.</text>
  </svg>
  <figcaption>Figure 2: Comparison of a 6.5% corporate bond and a 4.0% government bond: within the 2.5-point spread, expected default loss is 1.0 point; the remaining 1.5 points also include liquidity, tax, and covenant compensation, so it is not all risk premium. Unit: percentage points per year; figures are illustrative.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-realized-excess-title-en fig-realized-excess-desc-en" viewBox="0 0 440 240" width="100%">
    <title id="fig-realized-excess-title-en">Expected excess 5.0%, realized only 3.0%</title>
    <desc id="fig-realized-excess-desc-en">The left bar is expected market excess return of 5.0 percentage points; the right bar is realized excess return of 3.0 points; the gap is 2.0 points. A risk premium is an ex-ante expectation, and realized results can be lower or negative.</desc>
    <text x="20" y="24" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The same compensation can differ by 2 points before and after the fact</text>
    <line x1="60" y1="190" x2="380" y2="190" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="100" y="90" width="70" height="100" fill="var(--accent)" opacity="0.8"/>
    <rect x="250" y="130" width="70" height="60" fill="var(--gold)" opacity="0.7"/>
    <text x="135" y="82" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">5.0%</text>
    <text x="285" y="122" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">3.0%</text>
    <text x="135" y="210" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Expected excess</text>
    <text x="285" y="210" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Realized excess</text>
    <line x1="170" y1="100" x2="250" y2="100" stroke="var(--muted)" stroke-width="1" stroke-dasharray="3 3"/>
    <text x="210" y="92" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">gap 2.0</text>
    <text x="20" y="230" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">Unit: percentage points/year; figures are illustrative.</text>
  </svg>
  <figcaption>Figure 3: Expected versus realized comparison: with a 4.0% risk-free rate, 9.0% expected market return, and 7.0% realized market return, expected excess is 5.0 points and realized excess is 3.0 points. A risk premium is an ex-ante expectation; it can be lower or negative after the fact. Unit: percentage points per year; figures are illustrative.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-capm-chain-title-en fig-capm-chain-desc-en" viewBox="0 0 440 220" width="100%">
    <title id="fig-capm-chain-title-en">CAPM links the risk-free rate, beta, and market premium into a required return</title>
    <desc id="fig-capm-chain-desc-en">Chain: risk-free rate 4.0% plus beta 1.2 times market risk premium 5.0% gives required return 10.0%; subtracting the risk-free rate leaves an asset risk premium of 6.0 percentage points.</desc>
    <text x="20" y="24" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">4.0% + 1.2 × 5.0% = 10.0% required return</text>
    <rect x="20" y="52" width="120" height="48" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="80" y="72" font-size="9.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Risk-free Rf</text>
    <text x="80" y="88" font-size="12" text-anchor="middle" fill="var(--accent)" font-family="inherit">4.0%</text>
    <text x="146" y="82" font-size="16" fill="var(--muted)" font-family="inherit">+</text>
    <rect x="160" y="52" width="120" height="48" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="220" y="72" font-size="9.5" text-anchor="middle" fill="var(--text)" font-family="inherit">β × market premium</text>
    <text x="220" y="88" font-size="12" text-anchor="middle" fill="var(--accent)" font-family="inherit">1.2 × 5.0%</text>
    <line x1="280" y1="76" x2="314" y2="76" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M307 72 L314 76 L307 80" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="316" y="52" width="104" height="48" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"/>
    <text x="368" y="72" font-size="9.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Required return</text>
    <text x="368" y="88" font-size="12" text-anchor="middle" fill="var(--accent)" font-family="inherit">10.0%</text>
    <text x="20" y="132" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">Asset risk premium = required return 10.0% − risk-free 4.0% = 6.0 percentage points.</text>
    <text x="20" y="152" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">Each extra unit of beta adds one market risk premium (5.0 points here) to the required return.</text>
    <text x="20" y="172" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">This is a CAPM model relation, not a guarantee on realized returns.</text>
    <text x="20" y="202" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">Unit: % per year; Rf 4.0%, MRP 5.0%, β 1.2 are illustrative assumptions.</text>
  </svg>
  <figcaption>Figure 4: The CAPM transmission chain links a 4.0% risk-free rate, beta 1.2, and a 5.0% market risk premium into a 10.0% required return; the asset risk premium is 10.0% − 4.0% = 6.0 percentage points. Each extra unit of beta adds 5.0 points to the required return. Unit: % per year; figures are illustrative.</figcaption>
</figure>

<!-- kp-supplement:start -->
## Knowledge-point review

### no-arbitrage

**Definition**: No-arbitrage means equivalent cash flows should not trade at different prices, since a zero-cost riskless profit would otherwise exist.

**Mechanism**: Arbitrageurs buy the cheap and sell the rich asset until prices converge; transaction costs, financing and short-sale limits can block full arbitrage.

**Example**: For example, if the same stock's cross-exchange gap exceeds costs, arbitrageurs buy low and sell high until it narrows.

**Boundary**: No-arbitrage is a pricing restriction, not a forecast; liquidity droughts, counterparty risk and constraints let deviations persist, and replication conditions matter.

### law of one price

**Definition**: The law of one price says the same good should have one price in competitive markets without transport or trade barriers, or arbitrage removes differences.

**Mechanism**: Cross-market gaps reflect shipping, tariffs, exchange rates, quality and transaction costs; tradable and non-tradable goods converge differently.

**Example**: For example, the dollar price of identical gold in London and New York is usually close, and wider gaps attract arbitrage or hedging flows.

**Boundary**: The law does not hold for all goods; housing, services and regulated products cannot be shipped, and brands, taxes and local supply keep gaps.

### risk premium

**Definition**: A risk premium is the extra expected return investors demand for holding a risky asset instead of a risk-free one.

**Mechanism**: It reflects risk size, correlation, liquidity, leverage and risk appetite; equity, credit and term premia have different sources.

**Example**: For example, stocks are expected to earn more than government bonds over time, partly compensating earnings uncertainty and drawdowns.

**Boundary**: A risk premium is not guaranteed return; expectations can fail, historical premia depend on samples and valuations, and low volatility can coexist with rich prices and weak future returns.

### asset pricing and market efficiency

**Definition**: Asset pricing studies the link between risk and expected return, while market efficiency studies how quickly prices absorb information.

**Mechanism**: CAPM, multi-factor models and DCF offer different frameworks; weak, semi-strong and strong efficiency correspond to different information sets.

**Example**: For example, prices adjust quickly after an earnings release, suggesting public information is absorbed; persistent insider profits would contradict strong efficiency.

**Boundary**: Efficiency does not mean prices are always right; noise, arbitrage limits, behavioural biases and frictions create mispricing, and models can omit risk factors.
### Data and institutional check: risk premium

Before using "risk premium" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns market risk premium.

Third, the institutional boundary. credit spread is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: risk premium

Learning "risk premium" should not stop at a definition. The real exercise is to separate it from "market risk premium": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "credit spread" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of risk premium still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind market risk premium reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "risk premium" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "market risk premium" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: no-arbitrage, law of one price, risk premium

| Check | Question | Failure signal |
| --- | --- | --- |
| no-arbitrage | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| law of one price | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| risk premium | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Review question

Give “no-arbitrage”, “law of one price”, “risk premium” to two readers unfamiliar with the topic and ask each for one observable proxy and one counterexample. If their proxies point to different objects, the definition is not yet operational; if neither can produce a counterexample, the boundary is not understood. Review is not a vote; it tests whether the conclusion can be rebuilt independently.

### Point-by-point knowledge check (FIN-M09)

This module registers 4 knowledge points: no-arbitrage; law of one price; risk premium; asset pricing and market efficiency. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- no-arbitrage (linked articles: FIN-013, FIN-014, FIN-015): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- law of one price (linked articles: FIN-013, FIN-014, FIN-015): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- risk premium (linked articles: FIN-013, FIN-014, FIN-015): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- asset pricing and market efficiency (linked articles: FIN-013, FIN-014, FIN-015): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

### Knowledge check record (FIN-M09)

For each point below, record the definition source, its link to neighbouring points and one reproducible example, then compare wording across the linked articles (FIN-013, FIN-014, FIN-015, FIN-013, FIN-014, FIN-015). If the wording differs, state whether the gap comes from period, sample or indicator definition before revising the text or narrowing the claim, and keep the record for the next update. Steps: (1) around "no-arbitrage", record the definition source, link to adjacent points and a reproducible example; (2) around "law of one price", record the definition source, link to adjacent points and a reproducible example; (3) around "risk premium", record the definition source, link to adjacent points and a reproducible example; (4) around "asset pricing and market efficiency", record the definition source, link to adjacent points and a reproducible example; cross-check the wording in the linked articles; if definitions differ, state the period, sample or indicator definition causing the gap, then revise or narrow the claim.

## Related

- Continue with: Risk Premium: Advanced Topic on "No Arbitrage" and "Law of One Price" (FIN-067), Credit Risk and Default Models: Probability of Default, Loss Given Default and Credit Premia (FIN-074).
- Prerequisite: The Time Value of Money (FIN-009).
- Applications: The Law of One Price and No-Arbitrage (FIN-014), Introduction to Asset Pricing Models (FIN-015), Cost of Capital (FIN-016), Return, Risk and Cost Trade-offs (INV-002), Bond Rights and Cash Flows (MKT-004).
- Conventions: Interest-Rate Types and Conventions (FIN-012) covers nominal versus real, pre-tax versus after-tax and annualization conventions.
- Contexts: credit spreads, equity required returns and project discount rates.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. **Concept.** A government bond yields 4.0% and equity is expected to return 9.0%. What is the market risk premium?
2. **Calculation.** `R_f = 4.0%`, `MRP = 5.0%`, `β = 1.2`. What are the required return and asset risk premium?
3. **Conditions.** A corporate bond yields 6.5% and a same-maturity government bond 4.0%. Can the whole 2.5-point spread be called a risk premium?
4. In 100 words, state the core metric in "Risk Premium", including its denominator and unit.
5. Write "risk premium" and "market risk premium" as observable variables and name the time gap between them.
6. Find one rule change in "credit spread" and explain how it changes sample coverage.
7. In "Risk Premium": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Risk Premium": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Risk Premium": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Misreading repair.** Choose one common misreading about "risk premium" from the boundaries section, and show with a counterexample or an order-of-magnitude estimate why it fails.
11. **Counterfactual arithmetic.** Choose one key parameter in "Risk Premium", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
12. **Source check (advanced).** In "Risk Premium", which claim does registered core source [1] ("Principles of Finance 2e, 3.4 Interest Rates") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite: The Time Value of Money (FIN-009). Using the core concepts of "Risk Premium", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** `9.0%-4.0% = 5.0` percentage points.

**2.** Required return `4.0% + 1.2 × 5.0% = 10.0%`; risk premium `6.0%`.

**3.** No. It also contains expected default loss, liquidity, taxes and covenants; use the same maturity, currency and tax basis, and deduct expected losses before comparing.

**12.** Reference answer: source [1] is OpenStax, "Principles of Finance 2e, 3.4 Interest Rates" (https://openstax.org/books/principles-finance-2e/pages/3-4-interest-rates, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Prerequisite: The Time Value of Money (FIN-009). In light of the article's core idea: A risk premium is the part of a risky asset’s expected return above the risk-free rate; it compensates for bearing risk[1][3].  Also state the boundary or counterexample: Example: For example, if the same stock's cross-exchange gap exceeds costs, arbitrageurs buy low and sell high until it narrows. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-013-01"></div>

<div data-photo="PH-FIN-013-02"></div>

<div data-photo="PH-FIN-013-03"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Lenders charge a risk premium for higher default risk; the three-month US Treasury rate is often treated as the risk-free reference. |
| [2] OpenStax | Credit risk and liquidity risk lead investors to demand a higher yield; term risk is usually measured by a special indicator referred to as the term premium. The same page also lists the taxability of bond interest and call likelihood among the factors behind yields verbatim ("Prevailing interest rates are among the most critical of these, but also important are factors such as maturity periods, the taxability of bond interest, the credit standing of bond issuers, and the likelihood of bond call, or issuers paying off their debt early."; "Call risk is the risk of bonds being redeemed or called by the issuing firm before their maturity dates."). |
| [3] OpenStax | Risk premium is "the extra return that you will earn for taking on risk" and "your reward for being willing to bear risk"; the CAPM equation is Re = Rf + Beta × Market Risk Premium = Rf + Beta × (Rm − Rf), with Rm the expected return of the market, so the market risk premium is Rm − Rf. The page also states verbatim that only systematic risk is rewarded ("Because investors can eliminate firm-specific risk through diversification, they will not be rewarded for that risk. Investors are rewarded for the amount of systematic risk they incur.") and defines beta as the slope of the regression line ("The slope of this line, 1.39, is DAL’s beta."); it never uses the words covariance or variance. |
| [4] BIS | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Firms that are fully credit constrained (% of firms)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “110110:FOOD” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “1101100:FOOD” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “110111:Bread and cereals (Class)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “1101110:Bread and cereals” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Self-Employed-Top 60 Percent (%), Female” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “3.4 Interest Rates.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/3-4-interest-rates> (accessed 2026-10-30)
2. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “10.4 Risks of Interest Rates and Default.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/10-4-risks-of-interest-rates-and-default> (accessed 2026-10-30)
3. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “15.3 The Capital Asset Pricing Model (CAPM).” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/15-3-the-capital-asset-pricing-model-capm> (accessed 2026-10-30)
4. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/> (accessed 2026-11-25)
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
7. World Bank. *Firms that are fully credit constrained (% of firms) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.CRDC.FL.ZS> (accessed 2026-12-19)
8. World Bank. *110110:FOOD — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110110> (accessed 2026-12-19)
9. World Bank. *1101100:FOOD — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1101100> (accessed 2026-12-19)
10. World Bank. *110111:Bread and cereals (Class) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110111> (accessed 2026-12-19)
11. World Bank. *1101110:Bread and cereals — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1101110> (accessed 2026-12-19)
12. World Bank. *Self-Employed-Top 60 Percent (%), Female — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.2.SelfEmp.T60> (accessed 2026-12-19)
