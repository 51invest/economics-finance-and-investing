---
lang: en
title: 'Factor Crowding: When the Same Alpha Becomes Collective Risk'
slug: factor-crowding-alpha-collective-risk-deleveraging
summary: >-
  Factor crowding is not simply many investors using the same factor; it is many
  using the same trade to express it. When leverage, shorts and liquidity align,
  one redemption or deleveraging can reverse factor returns instantly.
---


## Definition and intuition

A **factor** is a characteristic that explains common returns across stocks: value, size, momentum, profitability, investment. **Factor crowding** means many investors express the same factor in similar ways, concentrating holdings, aligning trades and thinning liquidity.

Factor exposure is the portfolio's sensitivity; crowding is how many investors are on the same side with the same tools. A factor can be popular but uncrowded, or niche but structurally fragile.

Four crowding signals: rising **holdings concentration**, **short interest** concentrated in the same stocks, rising **factor-return correlation**, and rising **turnover and leverage**. More signals mean greater reversal risk[1][2].

## Formal expression and worked example

Suppose a momentum portfolio buys the 100 best 12-month performers and shorts the 100 worst. If 30% of quantitative funds follow similar rules, long and short holdings overlap heavily.

When rates rise or redemptions hit, longs are sold and shorts covered; momentum return flips from +15% to −10% quickly. With 2x leverage, the loss becomes −20%, triggering margin calls and more selling.

Crowding does not remove the long-term factor premium but changes the short-term path and tail risk; when factor valuations and crowding are high, expected returns should be marked down. All numbers are teaching assumptions.

## Three management tools

**Tool 1: crowding monitors.** Track holdings concentration, short interest, volume and factor correlation; set thresholds and cut exposure when breached.

**Tool 2: diversified expression.** Express the same factor through different industries, regions and instruments, avoiding one trade structure.

**Tool 3: liquidity buffer.** Hold cash and low-correlation assets so stress does not force sales at the bottom; control leverage and redemption terms.

Factor investing is not 'buy and hold forever'; crowding, valuation and macro change short-term outcomes. Separate factor exposure from trade structure[3][4].

## Figures

A practical test is to compare factor valuation with the cost of financing the long and short legs. When both deteriorate together, crowding is already priced.

<figure>
<svg role="img" aria-labelledby="fig-factor-crowding-alpha-collective-risk-deleveraging-1-title fig-factor-crowding-alpha-collective-risk-deleveraging-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-factor-crowding-alpha-collective-risk-deleveraging-1-title">From flows to factor reversal</title>
<desc id="fig-factor-crowding-alpha-collective-risk-deleveraging-1-desc">Four steps: factor, fund flows, holdings concentration, reversal.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Factor crowding chain</text>
<text x="24" y="54" font-size="11" text-anchor="start">Factor, fund flows, holdings conce</text>
<text x="24" y="68" font-size="11" text-anchor="start">ntration and reversal.</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">Factor</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">Momentum</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">Flows</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">30% of funds</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">Concentration</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">Overlap</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">Reversal</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">-10%</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">Teaching diagram, no statistical data.</text>
</g>
</svg>
<figcaption>Figure 1: from flows to factor reversal; teaching diagram.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-factor-crowding-alpha-collective-risk-deleveraging-2-title fig-factor-crowding-alpha-collective-risk-deleveraging-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-factor-crowding-alpha-collective-risk-deleveraging-2-title">Factor return reversal</title>
<desc id="fig-factor-crowding-alpha-collective-risk-deleveraging-2-desc">Factor returns across two periods.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Factor returns in normal and crowded periods</text>
<text x="24" y="54" font-size="11" text-anchor="start">Normal +15%; crowded reversal −10%</text>
<text x="24" y="68" font-size="11" text-anchor="start">.</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">Normal</text>
<rect x="178" y="78" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">15%</text>
<text x="20" y="145" font-size="12">Crowded</text>
<rect x="178" y="126" width="240" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">-10%</text>
<text x="24" y="292" font-size="11" text-anchor="start">Teaching assumptions; unit: %.</text>
</g>
</svg>
<figcaption>Figure 2: factor return reversal; teaching assumptions.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-factor-crowding-alpha-collective-risk-deleveraging-3-title fig-factor-crowding-alpha-collective-risk-deleveraging-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-factor-crowding-alpha-collective-risk-deleveraging-3-title">Two-dimensional matrix of factor states</title>
<desc id="fig-factor-crowding-alpha-collective-risk-deleveraging-3-desc">Axes: crowding and leverage; quadrants map to overheated, dangerous, safe and stressed.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Four factor states by crowding and leverage</text>
<text x="24" y="54" font-size="11" text-anchor="start">Low crowding with low leverage is </text>
<text x="24" y="68" font-size="11" text-anchor="start">safest; high crowding with high le</text>
<text x="24" y="82" font-size="11" text-anchor="start">verage is most fragile.</text>
<text x="40" y="68" font-size="11">High crowding</text>
<text x="40" y="286" font-size="11">Low crowding</text>
<text x="110" y="314" font-size="11" text-anchor="middle">Low leverage</text>
<text x="500" y="314" font-size="11" text-anchor="middle">High leverage</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">Overheated</text>
<text x="108" y="130" font-size="11" text-anchor="start">High crowding, low leverage</text>
<text x="108" y="170" font-size="11" font-weight="700">Reversal risk</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">Dangerous</text>
<text x="350" y="130" font-size="11" text-anchor="start">High crowding, high leverage</text>
<text x="350" y="170" font-size="11" font-weight="700">Deleveraging</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">Safe</text>
<text x="108" y="244" font-size="11" text-anchor="start">Low crowding, low leverage</text>
<text x="108" y="284" font-size="11" font-weight="700">Buffer</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">Stressed</text>
<text x="350" y="244" font-size="11" text-anchor="start">Low crowding, high leverage</text>
<text x="350" y="284" font-size="11" font-weight="700">Volatility</text>
</g>
</svg>
<figcaption>Figure 3: two-dimensional matrix of factor states; comparison and classification diagram.</figcaption>
</figure>

Figure 1 links factors, fund flows, holdings concentration and reversal. Figure 2 compares factor returns in normal and crowded periods. Figure 3 uses crowding and leverage axes to mark four factor states. All numbers are teaching assumptions.

## Conditions, boundaries and common mistakes

**Boundary 1: crowding is not factor death.** The long-term premium may persist while short-term drawdowns and correlations rise; separate horizons.

**Boundary 2: data are lagged.** Holdings, short interest and trade data are disclosed with delays; crowding measures are partial and backward-looking, not precise timing tools.

**Boundary 3: factor definitions differ.** Vendors define value, momentum and quality differently, so holdings overlap differs; compare on a consistent basis.

**Mistake 1: many users guarantee a crash.** Crowding is a risk condition, not a certain event; a shock and deleveraging are needed.

**Mistake 2: industry diversification diversifies the factor.** Different industries with the same factor exposure are still one trade; look at factor correlation and holdings overlap.

## Deeper note: crowding, deleveraging and factor risk

**Factor crowding is not just 'many people use the same factor'.** It means large amounts of capital hold similar exposures, use similar leverage and trade on similar triggers; in calm times it adds liquidity and suppresses volatility, under stress it exits together and amplifies drawdowns.

**Crowding indicators** include valuation spreads (factor portfolio versus benchmark), holdings concentration (disclosures, 13F, short interest), fund flows, turnover, factor volatility and correlation. One indicator misleads; a combination separates crowding from popularity.

**The deleveraging spiral**: factor drawdown triggers risk-budget cuts, selling pushes prices down, volatility rises and more cuts follow. Levered funds, risk parity and CTAs act on similar signals and amplify the spiral; illiquid factors suffer more.

**Factor timing** needs caution. Extreme crowding raises reversal odds but timing is hard; conditional signals from valuation spreads, flows and volatility are more robust than calling turning points.

**Risk management**: cap single-factor exposure, diversify factors, hold liquidity buffers, stress-test simultaneous factor drawdowns plus tighter financing, and monitor counterparties and leverage. Do not mistake low correlation for low risk.

**Alpha decay** is linked to crowding: once a factor is discovered, inflows compress the premium; the more public and the larger the capacity, the faster the decay. Evaluate capacity, crowding and exit cost, not just backtest returns.

**Common misuses**: treating factor returns as stable alpha, low volatility as low risk, diversification as unlimited, and ignoring financing and liquidity. Factors are risk sources, not free lunches.

**Finally**, crowding is collective risk, not single-fund risk; regulators and fund governance should watch common exposures and similar leverage, not just one institution.

## Crowding review checklist

Do not judge factor crowding by recent popularity. Split eight questions:

1. **Is ownership concentration rising?** Many funds holding the same stocks thin liquidity on exit; check top-holding overlap and active share.
2. **Is short interest concentrated?** Crowded shorts can trigger squeezes on rallies; examine both legs.
3. **Has factor-return correlation risen abnormally?** Different factors moving together signals a shared risk exposure.
4. **Are turnover and leverage rising?** High turnover, repo funding and derivatives amplify deleveraging speed.
5. **Is the valuation spread extreme?** A crowded factor's valuation gap versus others can borrow future returns.
6. **Do position size and market depth match?** Compare holdings with volume and market-making capacity; stress-period impact costs rise nonlinearly.
7. **What triggers deleveraging?** Volatility, redemptions, margin calls and risk limits can force sales together.
8. **Are hedging and cooling-off rules in place?** Set factor risk budgets, correlation and drawdown thresholds in advance; crisis-time decisions invite stampedes.

Crowding is not 'many people' but the joint risk of same direction, same tools and same exit.

Crowding is dynamic, not a permanent label. The same factor can move from crowded to cheap after capital exits; ask both 'how many are still in' and 'has the exit channel cleared'.

**Minimum action:** track top-ten holding overlap, factor-return correlation and repo funding balances monthly; when all three rise, trigger a risk-budget review.

**Record:** keep historical percentiles for crowding metrics; an absolute rise is not crowding if the whole market expanded.

**In one line:** crowding is about the exit channel, not just the crowd.

**Note:** absolute metrics are distorted by market growth; use historical percentiles.

**Label:** use rolling three-year percentiles to avoid long-run drift.

**Addition:** the percentile table must be reviewed in writing and archived.

## What would change the conclusion

Factor-crowding judgements depend on definition, leverage and liquidity:

1. **Factor definitions change.** If value or momentum construction shifts, holdings and correlations are not comparable and crowding metrics distort.
2. **Financing tightens.** If prime brokers raise haircuts and cut repo, deleveraging is faster than holdings data suggest.
3. **Correlations jump.** If factor correlations rise together in a crisis, diversification fails and crowding becomes systemic.
4. **Short interest is lagged.** If disclosure is delayed, squeeze risk is understated.
5. **Filings are incomplete.** If 13F covers only part of the industry, crowding is underestimated.

**Practical implication:** crowding management needs holding overlap, financing conditions and exit channels; watching factor-return correlation alone detects the problem only after deleveraging starts. Crowding is not permanent: after capital exits, the same factor can move from crowded to cheap.

**Data note:** 13F is lagged and partial; short interest is lower-frequency, so crowding metrics should carry a lag label.

**Scope note:** label every crowding metric by lag and coverage; 13F, short interest and repo data have different frequencies and cannot be compared at one timestamp. Private and foreign holdings sit outside filings, so true crowding may be higher.

**Final note:** private and foreign holdings sit outside filings, so true crowding may exceed 13F data; supplement with prime-broker and fund-level data.

**Check:** adjust 13F crowding for reporting lag and add private and foreign holdings.

**Record:** and note the date.

## Reading supplement

Factor crowding also depends on who supplies liquidity. When the same factor is used long and short, crowding lowers expected return and raises drawdowns; in deleveraging, correlations flip from diversified to same-direction. Judge crowding by holdings concentration, turnover, financing cost and factor valuation, not historical Sharpe alone.

<figure>
  <svg role="img" aria-labelledby="fig-inv-040-4-boundary-title fig-inv-040-4-boundary-desc" viewBox="0 0 460 320" width="100%">
    <title id="fig-inv-040-4-boundary-title">Four boundary conditions</title>
    <desc id="fig-inv-040-4-boundary-desc">At least three of four conditions—Factor investing, Crowding and deleveraging, Data definition, Time window—must hold before extending the conclusion; with fewer than three it remains a hypothesis. Teaching illustration; unit: conditions.</desc>
    <text x="14" y="34" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Boundary check: at least 3 of 4 conditions</text>
    <rect x="14" y="64" width="204" height="66" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="26" y="86" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">01</text>
    <text x="26" y="106" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Factor investing</text>
    <text x="26" y="122" font-size="9" fill="var(--muted)" font-family="inherit">holds=1; fails=0</text>
    <rect x="242" y="64" width="204" height="66" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="254" y="86" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">02</text>
    <text x="254" y="106" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Crowding and deleveraging</text>
    <text x="254" y="122" font-size="9" fill="var(--muted)" font-family="inherit">holds=1; fails=0</text>
    <rect x="14" y="146" width="204" height="66" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="168" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">03</text>
    <text x="26" y="188" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Data definition</text>
    <text x="26" y="204" font-size="9" fill="var(--muted)" font-family="inherit">holds=1; fails=0</text>
    <rect x="242" y="146" width="204" height="66" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="168" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">04</text>
    <text x="254" y="188" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Time window</text>
    <text x="254" y="204" font-size="9" fill="var(--muted)" font-family="inherit">holds=1; fails=0</text>
    <rect x="14" y="238" width="432" height="40" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="26" y="263" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Count: 0–2 = hypothesis; 3–4 = extendable</text>
    <text x="14" y="312" font-size="8.6" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary: 3/4 conditions must hold (illustrative); sample: teaching assumption; units: conditions</text>
</svg>
  <figcaption>Figure 4:At least three of four conditions—Factor investing, Crowding and deleveraging, Data definition, Time window—must hold before extending the conclusion; with fewer than three it remains a hypothesis. Teaching illustration; unit: conditions.; sample: teaching assumption (INV-040); units: as labelled in the figure.</figcaption>
</figure>

## Exercises

1. Distinguish factor exposure from trade crowding.
2. Momentum flips from +15% to −10%; what is the loss at 2x leverage?
3. List four crowding signals.
4. Does crowding change the long-term factor premium?
5. How does diversified expression reduce crowding risk?
6. Why does data lag limit crowding timing?
7. True or false: industry diversification equals factor diversification. Explain.
8. How does factor crowding affect markets in calm and stressed periods?
9. What is the trigger chain of the deleveraging spiral?
10. In "Factor Crowding: When the Same Alpha Becomes Collective Risk": Mark each of the four boundary conditions 0 or 1; if only two hold, write a counterexample that defeats the conclusion.
11. **Evidence grades.** Identify one factual statement, one teaching inference and one counterfactual in "Factor Crowding: When the Same Alpha Becomes Collective Risk". Explain what evidence each type of claim would need to stand.
12. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "Factor investing".
13. **Source check (advanced).** In "Factor Crowding: When the Same Alpha Becomes Collective Risk", which claim does registered core source [1] ("Description of Fama/French 5 Factors (2x3)") support? State the claim and give two checks for the source's currency and definition.
14. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite INV-010; compare INV-042; neighbours INV-004 and MKT-030. Using the core concepts of "Factor Crowding: When the Same Alpha Becomes Collective Risk", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**13.** Reference answer: source [1] is Dartmouth College, Tuck School of Business, "Description of Fama/French 5 Factors (2x3)" (https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/f-f_5_factors_2x3.html, accessed 2026-11-24), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**14.** Reference answer: Prerequisite INV-010; compare INV-042; neighbours INV-004 and MKT-030. In light of the article's core idea: A factor is a characteristic that explains common returns across stocks: value, size, momentum, profitability, investment.  Also state the boundary or counterexample: A factor is a characteristic that explains common returns across stocks: value, size, momentum, profitability, investment.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Suggested answers

1. Factor exposure is sensitivity to a risk factor; crowding is many funds holding, levering and exiting similarly. The first is a risk source, the second a behavioural structure.
2. With 2x leverage and a move from +15% to −10%, equity return is about 2×(−25%) = −50%, before financing cost.
3. Valuation spreads, holdings concentration, fund flows, turnover/volatility; short interest and correlation add colour.
4. Crowding does not change the long-run risk premium but changes the short-run return distribution and drawdowns; extreme crowding can pull the premium forward or reverse it.
5. Cap single-factor exposure, diversify across factors, hold liquidity buffers, use low leverage and set exit rules; diversify by risk contribution, not notional.
6. Disclosure and holdings data lag, so by confirmation the crowding may have reversed; use conditional signals, not precise timing.
7. No. Sector diversification can still concentrate in one factor (value, momentum, size); check factor exposures and correlations.
8. In calm times it adds liquidity and suppresses volatility; under stress it exits together and amplifies drawdowns and correlation.
9. Drawdown, risk-budget cuts, selling, lower prices, higher volatility, more cuts; leverage and similar signals amplify the spiral.

## Related

Prerequisite INV-010; compare INV-042; neighbours INV-004 and MKT-030.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Learning objectives and review path

The registered learning objectives for this entry are collected below so that review can check each one against the text, figures and sources. Every objective should have a corresponding explanation, example or data point in the body rather than a vocabulary definition alone.

- Distinguish factor exposure from trade crowding.
- Identify crowding using holdings concentration, short interest and correlation.
- Explain how deleveraging triggers factor reversals.

For review, tick each objective against its paragraph and supporting figure or source in order; if an objective cannot be matched, tighten the claim or add the missing explanation.

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Dartmouth College, Tuck School of Business | Supports the definition and construction of the Fama-French five factors. |
| [2] Dartmouth College, Tuck School of Business | Supports monthly momentum factor data and construction. |
| [3] OpenStax, Rice University | Supports performance measurement, risk adjustment and factor attribution. |
| [4] CFA Institute | Supports performance reporting, portfolio and benchmark disclosure standards. |
| [5] Investor.gov | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] CFA Institute | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “Firms formally registered when operations started (% of firms)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, UNICEF to Djibouti (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, European Commission to Guinea Bissau (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, European Commission to Cambodia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-INV-040-01"></div>

## Sources

1. Kenneth R. French, *Description of Fama/French 5 Factors (2x3)*. Dartmouth College, Tuck School of Business, accessed 2026-11-24. <https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/f-f_5_factors_2x3.html>
2. Kenneth R. French, *Detail for Monthly Momentum Factor (Mom)*. Dartmouth College, Tuck School of Business, accessed 2026-11-03. <https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/det_mom_factor.html>
3. Julie Dahlquist; Rainford Knight, *Principles of Finance, 15.4 Applications in Performance Measurement*. OpenStax, Rice University, accessed 2026-10-30. <https://openstax.org/books/principles-finance/pages/15-4-applications-in-performance-measurement>
4. CFA Institute, *Global Investment Performance Standards (GIPS)*. CFA Institute, accessed 2026-11-21. <https://rpc.cfainstitute.org/gips-standards>
5. U.S. Securities and Exchange Commission. *Investor.gov*. Investor.gov. <https://www.investor.gov/> (accessed 2026-11-25)
6. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed 2026-11-25)
7. World Bank. *Firms formally registered when operations started (% of firms) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.FREG.ZS> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to total education, UNICEF to Djibouti (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.4_GHA.TOTA.AID.UNICEF> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to total education, European Commission to Guinea Bissau (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.4_GNB.TOTA.AID.EU> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to total education, European Commission to Cambodia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.4_KHM.TOTA.AID.EC> (accessed 2026-12-19)
