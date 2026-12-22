---
lang: en
title: 'Performance Attribution: Where the Return Came From'
slug: performance-attribution-allocation-selection
summary: >-
  Performance attribution splits portfolio-minus-benchmark returns into
  allocation, selection and interaction: right sectors, right stocks, and their
  combination. Without attribution, performance is a story; with it, you can
  judge whether it is repeatable.
---


## Problem

A portfolio beats its benchmark by 2.5 percentage points: is it overweight in a strong sector, stock selection, or both? Performance attribution splits the total gap; otherwise “the manager is skilled” is an unfalsifiable story. Attribution also explains underperformance: wrong allocation or weak selection[1].

## Inputs

Portfolio and benchmark sector weights, stock weights, sector and stock returns, cash and fees, period length. Factor attribution also needs factor returns and exposures. Data must be consistent: sector classification, return calculation (time-weighted or money-weighted) and fee treatment[2].

## Assumptions

First, the benchmark represents the portfolio’s normal exposure; second, sector and stock returns add up; third, weights are stable or rebuilt daily/monthly; fourth, fees and cash drag are separated; fifth, residual is not skill but the unexplained model part[3].

## Steps

Step 1, total excess: \(R_p - R_b\). Step 2, allocation: \((w_p - w_b) \times R_b\), summed across sectors. Step 3, selection: \(w_b \times (R_{p,i} - R_{b,i})\). Step 4, interaction: \((w_p - w_b) \times (R_{p,i} - R_{b,i})\). Step 5, sum and reconcile residual. Step 6, list fees, cash and FX separately.

## Interpreting results

Suppose total excess is 2.5%, allocation 1.2%, selection 0.9%, interaction 0.4%. The manager overweighted strong sectors and picked better stocks within them. If allocation is negative and selection positive, stock picking is strong but sector bets are wrong. Attribution explains, it does not forecast.

## Failure conditions

First, benchmark and portfolio styles differ too much; second, sector classification changes; third, weights change frequently without rebuilding; fourth, fees and cash are not separated; fifth, the sample is too short; sixth, residual is treated as alpha. Under these conditions, attribution can mislead.

## Reproduction

Recompute the three effects with the same weights and returns, and check that they sum to total excess; test robustness with another benchmark and sector classification; reconcile fees, cash and FX item by item. Record data versions and calculation frequency.

## Figures

<figure>
  <svg role="img" aria-labelledby="fig-inv-033-1-title fig-inv-033-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-033-1-title">Three-way split of excess return</title>
    <desc id="fig-inv-033-1-desc">Allocation 1.2% 1.2%, Selection 0.9% 0.9%, Interaction 0.4% 0.4%. 1.2+0.9+0.4=2.5 percentage points; reconcile the residual separately. Units: percent; numbers are teaching assumptions. Teaching mechanism figure.</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Rp-Rb=A+S+I</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Allocation 1.2%</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">1.2%</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">sector weights</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">benchmark</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Selection 0.9%</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">0.9%</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">stocks</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">within sector</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Interaction 0.4%</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">0.4%</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">weight×selection</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit"></text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Excess return is not one skill but three layers</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">1.2+0.9+0.4=2.5 percentage points; reconcile the residual separately. Units: percent; numbers are teaching assumptions.</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 1:Allocation 1.2%, Selection 0.9%, Interaction 0.4%. 1.2+0.9+0.4=2.5 percentage points; reconcile the residual separately. Units: percent; numbers are teaching assumptions. Teaching mechanism figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-033-2-title fig-inv-033-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-033-2-title">Brinson attribution example</title>
    <desc id="fig-inv-033-2-desc">Brinson attribution example. Portfolio: Sector weight 60%, Sector return 10%, Total 8.5%; Benchmark: Sector weight 50%, Sector return 8%, Total 6%. Overweighting a strong sector plus within-sector selection gives 2.5% excess. Units: percent; numbers are teaching assumptions. Numbers are teaching assumptions.</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">2.5%=1.2%+0.9%+0.4%</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Portfolio</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Sector weight</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">60%</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Sector return</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">10%</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Total</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">8.5%</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Benchmark</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Sector weight</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">50%</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Sector return</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">8%</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Total</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">6%</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">Overweighting a strong sector plus within-sector selection gives 2.5% excess. Units: percent; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 2:Brinson attribution example. Portfolio: Sector weight 60%, Sector return 10%, Total 8.5%; Benchmark: Sector weight 50%, Sector return 8%, Total 6%. Overweighting a strong sector plus within-sector selection gives 2.5% excess. Units: percent; numbers are teaching assumptions. Numbers are teaching assumptions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-033-3-title fig-inv-033-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-033-3-title">Brinson versus factor attribution</title>
    <desc id="fig-inv-033-3-desc">Brinson versus factor attribution. Brinson: Dimension sector/stock, Output allocation/selection, Use active equity; Factor: Dimension factor exposure, Output beta/alpha, Use multi-asset/quant. Brinson is closer to sector and stock decisions; factor attribution to risk exposures; they can cross-check. Units: qualitative comparison; numbers are teaching assumptions. Teaching comparison figure.</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Brinson</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Dimension</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">sector/stock</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Output</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">allocation/selection</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Use</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">active equity</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Factor</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Dimension</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">factor exposure</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Output</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">beta/alpha</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Use</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">multi-asset/quant</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">Brinson is closer to sector and stock decisions; factor attribution to risk exposures; they can cross-check. Units: qualitative comparison; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 3:Brinson versus factor attribution. Brinson: Dimension sector/stock, Output allocation/selection, Use active equity; Factor: Dimension factor exposure, Output beta/alpha, Use multi-asset/quant. Brinson is closer to sector and stock decisions; factor attribution to risk exposures; they can cross-check. Units: qualitative comparison; numbers are teaching assumptions. Teaching comparison figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-033-4-title fig-inv-033-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-033-4-title">6 conditions for performance attribution</title>
    <desc id="fig-inv-033-4-desc">6 conditions for performance attribution. Reasonable benchmark; Stable classification; Weight rebuild; Fees separated; Enough sample; Residual explained. If one of the 6 conditions fails, attribution may mistake residual for skill; credibility depends on these conditions. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Check benchmark, classification, weights and fees</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Reasonable benchmark</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">style match</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Stable classification</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">sector definition</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Weight rebuild</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">daily/monthly</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Fees separated</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">management+trading</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Enough sample</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">across cycles</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Residual explained</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">not alpha</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">If one of the 6 conditions fails, attribution may mistake residual for skill; credibility depends on these conditions. Units: condition checklist; numbers are teaching assumptions.</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 4:6 conditions for performance attribution. Reasonable benchmark; Stable classification; Weight rebuild; Fees separated; Enough sample; Residual explained. If one of the 6 conditions fails, attribution may mistake residual for skill; credibility depends on these conditions. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</figcaption>
</figure>

## Deeper note: multi-period linking, interaction and the limits of attribution

Single-period attribution adds up, but multi-period attribution cannot simply sum each period's effects. If the portfolio rises 20% then falls 10%, arithmetic addition gives 10% while geometric return is `1.2×0.9−1=8%`; allocation, selection and interaction effects also distort as the compounding base changes. Multi-period attribution uses **geometric linking** or **smoothing algorithms** that reweight each period along the portfolio and benchmark compounding paths.

**Interaction is not a residual.** Allocation asks which sector was overweight, selection asks whether stocks were picked well within sectors, and interaction asks whether the overweight sectors happened to be the ones with strong selection. Interaction can be positive or negative: overweighting a strong sector with strong selection is positive; overweighting a strong sector with weak selection is negative. Assigning all interaction to 'stock-picking skill' overstates the manager; assigning it all to 'allocation luck' understates the manager.

**Brinson attribution has three conventions**: BHB reports interaction separately; Brinson-Fachler adjusts allocation by the benchmark sector return minus total benchmark return; Brinson 1986 folds interaction into selection. The numbers for allocation and selection change with the convention; state which one is used and never compare across conventions.

**Attribution cannot prove causation.** It explains where returns came from, not that the manager intended it. A post-hoc claim of 'I always liked that sector' cannot be tested by attribution; use holdings changes, trade records and prior memos.

**Boundary**: attribution depends on the benchmark and classification. A wrong benchmark, changing sector definitions or unreconstructed weights create fake allocation or selection; combine attribution with risk models, fee analysis and qualitative review, not as a standalone appraisal[1][2][3].

**Attribution frequency must match the appraisal horizon.** Daily attribution is dominated by single-day noise and suits trading review; monthly or quarterly suits appraisal but has fewer observations and weaker significance. Judging a manager on 12 quarters may leave standard errors so wide that skill and luck cannot be separated. Report frequency, sample length and confidence intervals.

**Benchmark choice drives the conclusion.** A broad index, a style index or the peer average gives different allocation and selection effects. If the benchmark holds assets the portfolio cannot buy (small caps, overseas markets), attribution creates fake 'allocation skill'. Match the benchmark to the portfolio's mandate, style and risk exposure, and fix it ex ante rather than choosing it after the fact.

**Attribution should end in actionable questions.** If allocation comes mainly from overweighting one sector, ask whether that was a research conclusion or accidental drift; if selection is negative, ask whether the stock logic failed or trading costs dragged. The value of attribution is the next question, not a manager score[2][3].

**Attribution is not the only evidence.** Cross-check it against holdings, trade logs, risk exposures and prior research; one attribution table cannot separate skill, style and luck. Compare several periods for the same manager; a single period cannot establish stable skill.

### Decision sheet: Allocation, selection and interaction, Brinson and factor attribution and Benchmark, fees and residual on one table

This portfolio sheet starts with constraints, not views. For “Performance Attribution: Where the Return Came From”, ask what the liabilities, horizon, tax base and tradable universe are, and in which account and horizon “Allocation, selection and interaction” and “Brinson and factor attribution” are compared. This is a method article: write the inputs, steps and failure conditions in full.

First, the scope of Allocation, selection and interaction: total return or price return, before or after tax, local currency or foreign currency? “treating correlation as causation” usually puts returns from different accounts and horizons into one table. Align currency, fees and rebalancing frequency before ranking.

Next, the relationship between Brinson and factor attribution and Benchmark, fees and residual: how much risk budget, correlation, liquidity and trading cost change, and which portfolio line absorbs the effect. If a link is only an assumption, mark it; do not present it as a realised fact.

INV-033: Then, the worked example: copy the currency, fees, rebalancing frequency and original values into one table and recompute, then change one parameter to see whether the result flips. If the result holds only under one assumption, put that assumption in the header; a conclusion that flips with the assumption is a scenario, not an allocation rule.

INV-033: Finally, the refutation: if correlation rises, liquidity falls or after-tax return is eaten by fees, does the advantage of Allocation, selection and interaction survive? Write the switch condition into the sheet, so you know when to trim, switch or do nothing.

INV-033: Bring liabilities and horizon back. Long liabilities with short-duration assets, or floating liabilities with fixed income, can make an “average return” fail at the wrong moment. The sheet needs a cash-flow maturity ladder, not only expected return and volatility.

INV-033: If only one line can survive, keep the rebalancing rule for Benchmark, fees and residual: which signal triggers, how often to check, and the trading-cost cap. Compress the rest, but not this line; it decides whether the allocation can be executed consistently.

INV-033: This sheet is not a one-off exercise. Whenever a new number appears, return to the Allocation, selection and interaction or Benchmark, fees and residual cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

INV-033: When archiving the sheet for “Performance Attribution: Where the Return Came From”, write the Allocation, selection and interaction and Benchmark, fees and residual headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

INV-033: How to use the source: see the full citation at the end of the article. It supports the method or scope, not an investment recommendation. Cite author, title, year and access date in full, and do not treat a historical example as future return.

## Related

- Relationship to **INV-021 Performance Evaluation and Attribution**:The parent article gives the module's overall frame; this article isolates “how allocation, selection and interaction separate, and what residual means” and turns it into a worked example and explicit conditions.
- Relationship to **INV-031 Where Strategy Returns Come From: Beta, Factors and Capacity**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “how allocation, selection and interaction separate, and what residual means”.
- Relationship to **INV-025 Investment Strategies**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “how allocation, selection and interaction separate, and what residual means”.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. Attribution question: total excess 2.5%, allocation 1.2%, selection 0.9%. What is the interaction effect?
2. Interpretation question: negative allocation and positive selection. Which layer shows skill? One sentence.
3. Conditions question: list three failure conditions for performance attribution and explain how each affects the conclusion.
4. Multi-period question: 20% gain then 10% loss; what are the arithmetic and geometric returns, and why can't attribution effects be summed directly?
5. Interaction question: overweighting a strong sector with strong selection gives what sign? With weak selection?
6. In 100 words, state the core metric in "Performance attribution: where benefits come from", including its denominator and unit.
7. Write "Allocation, selection and interaction" and "Brinson and factor attribution" as observable variables and name the time gap between them.
8. Find one rule change in "Benchmark, fees and residual" and explain how it changes sample coverage.
9. In "Performance Attribution: Where the Return Came From": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
10. In "Performance Attribution: Where the Return Came From": If you switched to an independent source, which order of magnitude would move most, and why?
11. In "Performance Attribution: Where the Return Came From": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
12. **Evidence grades.** Identify one factual statement, one teaching inference and one counterfactual in "Performance Attribution: Where the Return Came From". Explain what evidence each type of claim would need to stand.
13. **Transfer.** Apply the mechanism of "Allocation, selection and interaction" from "Performance Attribution: Where the Return Came From" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
14. **Source check (advanced).** In "Performance Attribution: Where the Return Came From", which claim does registered core source [1] ("Global Investment Performance Standards (GIPS)") support? State the claim and give two checks for the source's currency and definition.
15. **Cross-article synthesis (advanced).** The Related section notes: Relationship to INV-021 Performance Evaluation and Attribution:The parent article gives the module's overall frame; this article isolates “how allocation, selection and interaction separate, and what residual means” and…. Using the core concepts of "Performance Attribution: Where the Return Came From", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**14.** Reference answer: source [1] is CFA Institute, "Global Investment Performance Standards (GIPS)" (https://rpc.cfainstitute.org/gips-standards, accessed 2026-11-24), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**15.** Reference answer: Relationship to INV-021 Performance Evaluation and Attribution:The parent article gives the module's overall frame; this article isolates “how allocation, selection and interaction separate, and what residual means” and turns it into a wor…. In light of the article's core idea: Performance attribution splits portfolio-minus-benchmark returns into allocation, selection and interaction: right sectors, right stocks, and their combination.  Also state the boundary or counterexample: Performance attribution splits portfolio-minus-benchmark returns into allocation, selection and interaction: right sectors, right stocks, and their combination.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-INV-033-01"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] CFA Institute | Used to check the public concept, institutional or historical background for “performance attribution”; numerical examples are teaching assumptions, not statistics. |
| [2] OpenStax, Rice University | Used to check the public concept, institutional or historical background for “performance attribution”; numerical examples are teaching assumptions, not statistics. |
| [3] OpenStax, Rice University | Used to check the public concept, institutional or historical background for “performance attribution”; numerical examples are teaching assumptions, not statistics. |
| [4] SEC | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] CFA Institute | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] FINRA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “Urban population living in areas where elevation is below 5 meters (% of total population)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Population living in areas where elevation is below 5 meters (% of total population)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Firms where largest owner is also the top manager (% of firms)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, UNICEF to Kyrgyzstan (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. CFA Institute, *Global Investment Performance Standards (GIPS)*, CFA Institute. https://rpc.cfainstitute.org/gips-standards
2. Julie Dahlquist; Rainford Knight, *Principles of Finance, 15.2 Risk and Return to Multiple Assets*, OpenStax, Rice University. https://openstax.org/books/principles-finance/pages/15-2-risk-and-return-to-multiple-assets
3. Julie Dahlquist; Rainford Knight, *Principles of Finance, 15.4 Applications in Performance Measurement*, OpenStax, Rice University. https://openstax.org/books/principles-finance/pages/15-4-applications-in-performance-measurement
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed 2026-11-25)
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors> (accessed 2026-11-25)
7. World Bank. *Urban population living in areas where elevation is below 5 meters (% of total population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EN.POP.EL5M.UR.ZS> (accessed 2026-12-19)
8. World Bank. *Population living in areas where elevation is below 5 meters (% of total population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EN.POP.EL5M.ZS> (accessed 2026-12-19)
9. World Bank. *Firms where largest owner is also the top manager (% of firms) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.LOTM.ZS> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to total education, UNICEF to Kyrgyzstan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.3_KGZ.TOTA.AID.ADPP.UNICEF> (accessed 2026-12-19)
