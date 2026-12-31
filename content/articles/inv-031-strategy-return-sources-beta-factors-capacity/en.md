---
lang: en
title: 'Where Strategy Returns Come From: Beta, Factors and Capacity'
slug: strategy-return-sources-beta-factors-capacity
summary: >-
  Any strategy return can be split into market beta, identifiable factors,
  genuine alpha and luck. Decomposing the sources shows whether it is replicable
  and whether capacity and fees will eat it; high return does not equal high
  skill.
---


## Definition

**Return attribution** is the process of splitting a strategy’s return into explainable sources. The basic three layers are market beta, style or factor exposures, and residual alpha[1]. **Beta** measures sensitivity to market moves; **factors** are systematic exposures such as size, value, profitability, investment and momentum; **alpha** is what remains unexplained after those exposures.

## Intuition

Think of a strategy as a restaurant: beta is foot traffic on the street, factors are local taste, and alpha is the kitchen’s own skill. When traffic is good, every restaurant earns money, which does not prove the chef is skilled; only after removing street and taste effects does skill remain. Capacity is seating: too many guests and service breaks down; hedge-fund capacity and disclosure issues belong here too[3].

## Formal expression

Run a multi-factor regression on strategy excess returns:

$$
R_p - R_f = \alpha + \beta (R_m - R_f) + \sum_k \beta_k F_k + \varepsilon
$$

where \(R_p\) is strategy return, \(R_f\) the risk-free rate, \(F_k\) factor returns and \(\varepsilon\) the residual. A significantly positive \(\alpha\) that is stable across samples and regimes may be skill; an insignificant \(\alpha\) with high factor exposure is more like “repackaged beta”[2].

## When it applies

First, factor definitions and data are consistent; second, the sample covers different market regimes; third, trading costs and fees are deducted; fourth, capacity constraints are included; fifth, the benchmark is reasonable; sixth, multiple testing is corrected. Without one, alpha may be data mining or risk exposure.

## Example

Suppose market excess return is 6%, strategy beta 1.2, value exposure 0.3 with factor return 4%, alpha 2%, and risk-free 2%. Expected total return is about \(2\% + 1.2 \times 6\% + 0.3 \times 4\% + 2\% = 11.2\%\). Of that, 7.2 points come from market beta, 1.2 from value, and 2 from alpha.

## Common mistakes

First, “high return means high alpha”: it may be high beta or small-cap exposure. Second, “a good backtest works live”: capacity, turnover and crowding change returns. Third, “more factors are more accurate”: overfitting and collinearity create fake alpha. Fourth, “alpha is stable”: once copied, it decays.

## Figures

<figure>
  <svg role="img" aria-labelledby="fig-inv-031-1-title fig-inv-031-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-031-1-title">Three layers of strategy return</title>
    <desc id="fig-inv-031-1-desc">Market beta 7.2%, Factor exposure 1.2%, Residual alpha 2%. With market excess 6% and beta 1.2, contribution is 7.2%; value 0.3×4% adds 1.2%; alpha is 2%. Units: percent; numbers are teaching assumptions. Teaching mechanism figure.</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Rp-Rf=α+β(Rm-Rf)+ΣβkFk+ε</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Market beta</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">7.2%</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">market exposure</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">beta</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Factor exposure</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">1.2%</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">value/size</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">style</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Residual alpha</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">2%</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">unexplained</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">skill</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Subtract beta and factors first; what remains is alpha</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">With market excess 6% and beta 1.2, contribution is 7.2%; value 0.3×4% adds 1.2%; alpha is 2%. Units: percent; numbers are teaching assumptions.</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 1:Market beta 7.2%, Factor exposure 1.2%, Residual alpha 2%. With market excess 6% and beta 1.2, contribution is 7.2%; value 0.3×4% adds 1.2%; alpha is 2%. Units: percent; numbers are teaching assumptions. Teaching mechanism figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-031-2-title fig-inv-031-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-031-2-title">Strategy attribution example</title>
    <desc id="fig-inv-031-2-desc">Strategy attribution example. High-beta strategy: Beta 1.5, Alpha 0%, Total 11%; High-alpha strategy: Beta 0.8, Alpha 4%, Total 10.8%. The two strategies have similar total returns but different sources; high beta depends on the market, high alpha on skill. Units: percent; numbers are teaching assumptions. Numbers are teaching assumptions.</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">2%+1.2×6%+0.3×4%+2%=11.2%</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">High-beta strategy</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Beta</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">1.5</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Alpha</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">0%</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Total</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">11%</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">High-alpha strategy</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Beta</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">0.8</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Alpha</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">4%</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Total</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">10.8%</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">The two strategies have similar total returns but different sources; high beta depends on the market, high alpha on skill. Units: percent; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 2:Strategy attribution example. High-beta strategy: Beta 1.5, Alpha 0%, Total 11%; High-alpha strategy: Beta 0.8, Alpha 4%, Total 10.8%. The two strategies have similar total returns but different sources; high beta depends on the market, high alpha on skill. Units: percent; numbers are teaching assumptions. Numbers are teaching assumptions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-031-3-title fig-inv-031-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-031-3-title">Beta versus alpha</title>
    <desc id="fig-inv-031-3-desc">Beta versus alpha. Beta: Source market, Capacity large, Decay market-driven; Alpha: Source stock selection/trading, Capacity small, Decay decays after replication. Beta is easy to replicate and has large capacity; alpha has small capacity and decays fast; they are not the same. Units: qualitative comparison; numbers are teaching assumptions. Teaching comparison figure.</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Beta</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Source</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">market</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Capacity</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">large</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Decay</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">market-driven</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Alpha</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Source</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">stock selection/trading</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Capacity</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">small</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Decay</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">decays after replication</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">Beta is easy to replicate and has large capacity; alpha has small capacity and decays fast; they are not the same. Units: qualitative comparison; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 3:Beta versus alpha. Beta: Source market, Capacity large, Decay market-driven; Alpha: Source stock selection/trading, Capacity small, Decay decays after replication. Beta is easy to replicate and has large capacity; alpha has small capacity and decays fast; they are not the same. Units: qualitative comparison; numbers are teaching assumptions. Teaching comparison figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-031-4-title fig-inv-031-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-031-4-title">6 conditions for strategy attribution</title>
    <desc id="fig-inv-031-4-desc">6 conditions for strategy attribution. Consistent factors; Sample coverage; Fees deducted; Capacity included; Reasonable benchmark; Multiple testing. If one of the 6 conditions fails, alpha may be risk exposure or data mining; credibility depends on these conditions. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Check factors, samples, fees and capacity</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Consistent factors</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">data and definitions</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Sample coverage</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">bull/bear and rates</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Fees deducted</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">management+trading</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Capacity included</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">size and turnover</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Reasonable benchmark</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">style match</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Multiple testing</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">data mining</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">If one of the 6 conditions fails, alpha may be risk exposure or data mining; credibility depends on these conditions. Units: condition checklist; numbers are teaching assumptions.</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 4:6 conditions for strategy attribution. Consistent factors; Sample coverage; Fees deducted; Capacity included; Reasonable benchmark; Multiple testing. If one of the 6 conditions fails, alpha may be risk exposure or data mining; credibility depends on these conditions. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</figcaption>
</figure>

## Deeper note: how capacity, turnover and fees eat alpha

The final layer of attribution is not 'how much alpha' but 'how much survives capacity and fees'. **Capacity** is the assets a strategy can manage without materially worsening returns; it depends on market liquidity, turnover, holdings concentration and market impact.

A rough capacity estimate: a stock trades 500 million yuan a day, the strategy takes 10% of volume and turns the portfolio 200% a year, so the position supports `500×10%/200% = 25 million yuan`; with 40 similar stocks, capacity is about 1 billion. Beyond that, impact and slippage rise quickly.

**Market impact** is non-linear in trade size: small trades pay the spread, large trades move prices. If the strategy trades 1% of the portfolio a day, impact may be 10 basis points; at 10% a day, it may exceed 100 basis points. High-turnover strategies usually have lower capacity because they pay impact many times a year.

**Fees** include management, performance, custody, audit and trading costs. With a 2% management fee and 20% performance fee, a 10% gross return leaves investors about `10%−2%−0.2×(10%−2%)=6.4%`; at a 6% gross return, about 3.2%, more than half eaten by fees. Fee drag on alpha is non-linear: the lower the return, the higher the share.

**Alpha decay** comes from competition and crowding. Once a factor is discovered, inflows compress the premium; slow decay with small capacity and low turnover, fast decay with large capacity and high visibility. Attribution should report gross alpha, net alpha, capacity utilisation and fee ratio; otherwise 'high alpha' may be a small-scale illusion[2][3].

**Sample bias** makes alpha look higher. Backtests often drop delisted stocks, keep only survivors, or report only successful strategies; **survivorship bias** and **backfill bias** erase losers' negative returns, so the surviving average is too high. If a fund database lists only operating products, the distribution of historical performance is truncated. Before attributing, ask whether the sample contains accounts, products and strategies that disappeared. Lock the sample definition ex ante; never adjust it just because dropping observations improves the result.

**Factor definitions drift.** The construction of value, quality and momentum (book-to-market, gross margin, 12-month momentum) differs across data providers; changing the definition changes exposures and alpha. State the factor source, construction method and update frequency; do not treat 'the factor' as a fixed entity.

**Attribution frequency must match the appraisal horizon.** Daily attribution is noisy; monthly or quarterly is more stable, but lower frequency means fewer observations and weaker significance. Judging a quarterly strategy on three years gives only 12 observations, easily noise. Report frequency, sample length and confidence intervals together[1][2][3].

**Attribution must separate gross and net.** The same strategy may show 4% gross alpha but only 1% net after management fees, trading costs and impact; investors receive net returns, not the gross number in the attribution table. Fix the reporting convention and update it consistently so results stay comparable across periods. If the convention changes, historical attribution is not directly comparable; recompute all periods on the new basis and disclose the differences.

### Decision sheet: Beta and factor exposures, Alpha, luck and samples and Capacity, turnover and crowding on one table

This portfolio sheet starts with constraints, not views. For “Where Strategy Returns Come From: Beta, Factors and Capacity”, ask what the liabilities, horizon, tax base and tradable universe are, and in which account and horizon “Beta and factor exposures” and “Alpha, luck and samples” are compared. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion.

First, the scope of Beta and factor exposures: total return or price return, before or after tax, local currency or foreign currency? “treating correlation as causation” usually puts returns from different accounts and horizons into one table. Align currency, fees and rebalancing frequency before ranking.

Next, the relationship between Alpha, luck and samples and Capacity, turnover and crowding: how much risk budget, correlation, liquidity and trading cost change, and which portfolio line absorbs the effect. If a link is only an assumption, mark it; do not present it as a realised fact.

INV-031: Then, the worked example: copy the currency, fees, rebalancing frequency and original values into one table and recompute, then change one parameter to see whether the result flips. If the result holds only under one assumption, put that assumption in the header; a conclusion that flips with the assumption is a scenario, not an allocation rule.

INV-031: Finally, the refutation: if correlation rises, liquidity falls or after-tax return is eaten by fees, does the advantage of Beta and factor exposures survive? Write the switch condition into the sheet, so you know when to trim, switch or do nothing.

INV-031: Bring liabilities and horizon back. Long liabilities with short-duration assets, or floating liabilities with fixed income, can make an “average return” fail at the wrong moment. The sheet needs a cash-flow maturity ladder, not only expected return and volatility.

INV-031: If only one line can survive, keep the rebalancing rule for Capacity, turnover and crowding: which signal triggers, how often to check, and the trading-cost cap. Compress the rest, but not this line; it decides whether the allocation can be executed consistently.

INV-031: This sheet is not a one-off exercise. Whenever a new number appears, return to the Beta and factor exposures or Capacity, turnover and crowding cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

INV-031: When archiving the sheet for “Where Strategy Returns Come From: Beta, Factors and Capacity”, write the Beta and factor exposures and Capacity, turnover and crowding headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

INV-031: How to use the source: see the full citation at the end of the article. It supports the method or scope, not an investment recommendation. Cite author, title, year and access date in full, and do not treat a historical example as future return.

## Related

- Continue with: Value vs Growth Styles: Valuation, Duration and Style Rotation (INV-071).
- Relationship to **INV-025 Investment Strategies**:The parent article gives the module's overall frame; this article isolates “how to separate beta, factors and alpha, and judge capacity constraints” and turns it into a worked example and explicit conditions.
- Relationship to **INV-006 Macro Scenario Analysis**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “how to separate beta, factors and alpha, and judge capacity constraints”.
- Relationship to **INV-020 Hedging: Purpose and Cost**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “how to separate beta, factors and alpha, and judge capacity constraints”.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. Attribution question: market excess 6%, beta 1.2, alpha 2%, risk-free 2%. What is expected total return, and how much comes from beta?
2. Capacity question: a strategy has capacity 1 billion and scales to 5 billion, raising turnover cost. How should returns change?
3. Conditions question: list three conditions for judging whether alpha is real and what evidence each needs.
4. Fee question: gross return 8%, management fee 2%, performance fee 20%. What is the approximate net return?
5. Capacity question: daily turnover 400 million, participation 10%, annual turnover 250%. How much can one stock support, and what is capacity with 40 stocks?
6. In 100 words, state the core metric in "Sources of income for strategies: beta, factors, and capacity", including its denominator and unit.
7. Write "Beta and factor exposures" and "Alpha, luck and samples" as observable variables and name the time gap between them.
8. Find one rule change in "Capacity, turnover and crowding" and explain how it changes sample coverage.
9. In "Where Strategy Returns Come From: Beta, Factors and Capacity": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
10. In "Where Strategy Returns Come From: Beta, Factors and Capacity": If you switched to an independent source, which order of magnitude would move most, and why?
11. In "Where Strategy Returns Come From: Beta, Factors and Capacity": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
12. **Source check.** Return to source [1], Description of Fama/French 5 Factors (2x3), and locate one checkable fact about "Beta and factor exposures" used in "Where Strategy Returns Come From: Beta, Factors and Capacity". Record its publication date and definition; if the figure were later revised, identify which conclusion in the article would need rewriting.
13. **Three-sentence explanation.** Explain the central conclusion of "Where Strategy Returns Come From: Beta, Factors and Capacity" to a reader with no background in no more than three sentences. Include one limitation and avoid undefined jargon.
14. **Source check (advanced).** In "Where Strategy Returns Come From: Beta, Factors and Capacity", which claim does registered core source [1] ("Description of Fama/French 5 Factors (2x3)") support? State the claim and give two checks for the source's currency and definition.
15. **Cross-article synthesis (advanced).** The Related section notes: Relationship to INV-025 Investment Strategies:The parent article gives the module's overall frame; this article isolates “how to separate beta, factors and alpha, and judge capacity constraints” and turns it into a work…. Using the core concepts of "Where Strategy Returns Come From: Beta, Factors and Capacity", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**14.** Reference answer: source [1] is Dartmouth College, Tuck School of Business, "Description of Fama/French 5 Factors (2x3)" (https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/f-f_5_factors_2x3.html, accessed 2026-11-24), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**15.** Reference answer: Relationship to INV-025 Investment Strategies:The parent article gives the module's overall frame; this article isolates “how to separate beta, factors and alpha, and judge capacity constraints” and turns it into a worked example and expli…. In light of the article's core idea: Return attribution is the process of splitting a strategy’s return into explainable sources.  Also state the boundary or counterexample: First, factor definitions and data are consistent; second, the sample covers different market regimes; third, trading costs and fees are deducted; fourth, capacity constraints are included;… The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-INV-031-01"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Dartmouth College, Tuck School of Business | Used to check the public concept, institutional or historical background for “sources of strategy returns”; numerical examples are teaching assumptions, not statistics. |
| [2] The Journal of Portfolio Management 44(1), 2017 | Used to check the public concept, institutional or historical background for “sources of strategy returns”; numerical examples are teaching assumptions, not statistics. |
| [3] U.S. Securities and Exchange Commission | Used to check the public concept, institutional or historical background for “sources of strategy returns”; numerical examples are teaching assumptions, not statistics. |
| [4] SEC | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] CFA Institute | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] FINRA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “Electricity production from oil, gas and coal sources (% of total)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Electricity production from hydroelectric sources (% of total)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Electricity production from natural gas sources (% of total)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Electricity production from nuclear sources (% of total)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Kenneth R. French, *Description of Fama/French 5 Factors (2x3)*, Dartmouth College, Tuck School of Business. https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/f-f_5_factors_2x3.html
2. Brian Hurst, Yao Hua Ooi and Lasse Heje Pedersen, *A Century of Evidence on Trend-Following Investing*, The Journal of Portfolio Management 44(1), 2017. https://www.efficient.com/pdfs/AQR_JPM_Fall_2017_A_Century_of_Evidence.pdf
3. U.S. Securities and Exchange Commission, Office of Investor Education and Advocacy, *Investor Bulletin: Hedge Funds*, U.S. Securities and Exchange Commission. https://www.sec.gov/files/ib_hedgefunds.pdf
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed 2026-11-25)
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors> (accessed 2026-11-25)
7. World Bank. *Electricity production from oil, gas and coal sources (% of total) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EG.ELC.FOSL.ZS> (accessed 2026-12-19)
8. World Bank. *Electricity production from hydroelectric sources (% of total) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EG.ELC.HYRO.ZS> (accessed 2026-12-19)
9. World Bank. *Electricity production from natural gas sources (% of total) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EG.ELC.NGAS.ZS> (accessed 2026-12-19)
10. World Bank. *Electricity production from nuclear sources (% of total) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EG.ELC.NUCL.ZS> (accessed 2026-12-19)
