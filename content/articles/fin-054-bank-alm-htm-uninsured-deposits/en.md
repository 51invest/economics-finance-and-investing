---
lang: en
title: "Bank ALM: HTM securities, uninsured deposits and interest rate shocks"
slug: bank-alm-htm-uninsured-deposits
summary: "This article puts \"asset liability management\", \"HTM securities\" and \"uninsured deposits\" on the same judgment chain, unifying the caliber first, and then discussing mechanisms and boundaries."
---

## Problem and conclusion

"Bank ALM: HTM securities, uninsured deposits and interest rate shocks" looks like a technical detail, but it decides a larger question: are we comparing the same object, or placing numbers from different conventions side by side? This article uses "Asset Liability Management" as the entry point, moves through "HTM Securities" and "uninsured deposits", and ends with a checkable conclusion. The conclusion is not "bigger is better" or "safer is better"; it is that the metric can support comparison only when unit, time and institutional boundary agree.

State the conclusion in three lines: direction, condition and counterexample. If the three lines cannot be written, the concept is not defined yet, and more data will only amplify the confusion.

## Definitions and boundaries

"Asset Liability Management" has at least three common definitions: a stock, a flow and a ratio. A stock is a balance at a point in time; a flow is a change over a period; a ratio divides one by the other. Change the denominator and the conclusion changes. Treating a stock growth rate as a flow growth rate is one of the most common errors.[1]

"HTM Securities" brings the definition into institutions. Who is included and who is excluded depends on law, supervision and accounting rules. Before a cross-country comparison, confirm that the same rule binds the sample; otherwise the observed gap may be an institutional difference, not a behavioural one.[2]

"uninsured deposits" determines the boundary. A metric can be valid in a normal range and fail in an extreme range. Dropping extreme observations overstates stability; treating them as normal understates risk.[3]

## Mechanism chain

The first chain is "Asset Liability Management to HTM Securities". A change in the first alters the observable value of the second, but valuation, timing and statistical revision sit in between; one cannot jump straight to a conclusion.

The second chain is "HTM Securities to uninsured deposits". Institutions turn a metric into an incentive: the same number implies different behaviour under different rules.

The third chain is feedback. Behaviour changes, and the metric itself is redefined or recollected, producing a metric-behaviour-metric loop. Ignoring the loop turns an endogenous change into an exogenous shock.

The fourth chain is the boundary. If any link leaves its valid range, the whole chain must be downgraded to a scenario analysis.

## Data and conventions

First align the unit: is the level nominal or real, what is the denominator of the ratio, and which year is the base of the index? Then align time: annual, quarterly and monthly series cannot be spliced without a stated conversion, and seasonal adjustment must be described.[4]

Next run a revision check. Advance, revised and final values can point in different directions; backtesting a decision with final data introduces future information. Finally, recompute independently: switch to another source and confirm that the order of magnitude and direction still agree.

The four checks need no complex model. They need a table with denominator, base period, timing and source for every number. If the table cannot be filled, the number does not belong in the conclusion.

## Evidence grades

Evidence about "Asset Liability Management" comes in at least four layers. The first is law, regulation and statistical definition: what is counted, what is excluded. The second is a consistent dataset: how large and in which direction. The third is academic or official evaluation: whether the mechanism is identified. The fourth is a case narrative: how it happened under specific conditions.

The layers cannot substitute for one another. Clear rules do not prove a quantity; a quantity does not prove causation; a vivid case does not prove generalisability. Attach every sentence to one layer so the reader knows how much to trust it.

When two layers conflict, check the convention first, then the timing, and only then the explanation. Most conflicts are not "right versus wrong"; they are two numbers answering different questions.

## Timeline and institutional dates

"HTM Securities" does not change evenly. A rule taking effect, a statistical revision or a change in market structure creates a break. Splicing data across a break into a smooth curve disguises institutional change as a trend.

Handle the timeline with three dates: the rule's effective date, the date the data first became available, and the date of the revision. When the three differ, reconstruct the decision with what was visible then, not with what is known now.

This matters most for "uninsured deposits". After an extreme event, supervision and disclosure usually change; using post-event parameters to simulate the pre-event world systematically overstates or understates the shock. The timeline is not decoration; it is part of identification.

## Orders of magnitude and sensitivity

Calculate the order of magnitude before the precise value. Move "Asset Liability Management" by 10%, 25% and 50%, and see whether the conclusion survives. If a 10% change flips it, the claim depends on a narrow parameter range.

Next test the denominator. The same numerator divided by output, population, assets or transaction volume can produce a different ranking. Then test the sample: drop the top and bottom 5% and see whether the mean, elasticity and correlation remain stable.

Sensitivity analysis is not a collection of scenarios. Its purpose is to identify the assumption the conclusion fears most. Once found, write that assumption as an explicit condition rather than hiding it in a footnote.

## Counterfactual and boundaries

A counterfactual is not "what if the event had not happened". It is "what would change if one operable variable moved while everything else stayed fixed". For "HTM Securities", the operable variable may be a rule, a price, an inventory or a disclosure frequency; do not change three at once.

A valid counterfactual states what changed, what stayed fixed, which metric measures the result and how long the observation lasts. Miss one and the counterfactual becomes a story.

The boundary is simpler: separate the normal, stress and extreme ranges of "uninsured deposits". Normal-range conclusions can guide routine judgement; stress-range conclusions are risk warnings; extreme-range conclusions are scenarios, not baseline forecasts.

## Three misreadings

First, treating "Asset Liability Management" as a single metric. It may be a composite whose components move in opposite directions; the total then hides the mechanism.

Second, treating the institutional difference in "HTM Securities" as a behavioural difference. Different rules create different incentives; without aligning institutions, the comparison is between two worlds.

Third, extrapolating beyond the boundary of "uninsured deposits". Correlations, elasticities and fees that hold in a normal range change in a crisis or at an extreme price. Before extrapolating, ask whether the sample covers the case.

## Application checklist

- What are the entity, period and unit of this number?
- Is the denominator output, population, assets or transaction volume?
- Are nominal and real, adjusted and unadjusted series aligned?
- Which entities does the rule cover, and which are excluded?
- Which assumption, if changed, reverses the conclusion?
- Can an independent source reproduce the order of magnitude?

The checklist turns a concept into an executable judgement; it does not replace thought. Every item needs an evidence location, or it is only a slogan.

## Review and the next judgement

Review is not a restatement of the outcome; it is an audit of the evidence chain. First check whether the convention of "Asset Liability Management" was revised after the fact, then whether the institution behind "HTM Securities" changed, and finally whether the boundary of "uninsured deposits" was crossed.

Write the judgement as a falsifiable sentence: "If A happens, B should appear within C; otherwise the claim fails." Only then can the next similar case distinguish a wrong model from changed conditions.

Keep three records: the sources used, the information unavailable at the time, and the reason the judgement changed afterwards. Separating the three reduces hindsight bias and lets articles in the same module check one another.

## One-page worksheet

- Subject: Asset Liability Management, HTM Securities, uninsured deposits.
- Convention: unit, denominator, base period, seasonal adjustment.
- Institution: covered entities, excluded entities, effective date.
- Quantity: baseline, three sensitivities, the assumption most feared.
- Evidence: one rule, one dataset, one study, one case.
- Conclusion: direction, condition and refutation signal in one sentence each.
- Review: independent source, recomputation, reserved objection.

A full worksheet does not prove the conclusion. It exposes hidden assumptions so the next reader can refute them item by item.

## Interfaces with other articles

- Return to the module parent and confirm that this article answers one adjacent question.
- Read with the measurement article and align unit and base period first.
- Read with the identification article and separate description, correlation and causation.
- Read with the case article and test this article's boundary on a concrete event.

Write the interfaces into your notes; they are more useful than memorising a conclusion. Knowledge points in one module should be able to check one another.

## Related

- Suggested reading: FIN-026, FIN-032.

## Figures

<figure>
  <svg role="img" aria-labelledby="fin-054-en-1-title fin-054-en-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fin-054-en-1-title">Concept map</title>
    <desc id="fin-054-en-1-desc">Asset Liability Management, HTM Securities, uninsured deposits and the conclusion.</desc>
    <rect x="24" y="62" width="194" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="80" font-size="10" font-weight="700" fill="var(--accent)">Step 1</text>
    <foreignObject x="32" y="88" width="178" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">Asset Liability Management</div></foreignObject>
    <rect x="242" y="62" width="194" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="80" font-size="10" font-weight="700" fill="var(--accent)">Step 2</text>
    <foreignObject x="250" y="88" width="178" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">HTM Securities</div></foreignObject>
    <rect x="24" y="168" width="194" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="186" font-size="10" font-weight="700" fill="var(--accent)">Step 3</text>
    <foreignObject x="32" y="194" width="178" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">uninsured deposits</div></foreignObject>
    <rect x="242" y="168" width="194" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="186" font-size="10" font-weight="700" fill="var(--accent)">Step 4</text>
    <foreignObject x="250" y="194" width="178" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">Judgment conclusion</div></foreignObject>
  </svg>
  <figcaption>Figure 1：Concept map。 Four steps in teaching order, not the only path.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-054-en-2-title fin-054-en-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fin-054-en-2-title">Mechanism chain</title>
    <desc id="fin-054-en-2-desc">Asset Liability Management, HTM Securities, uninsured deposits transmit in order.</desc>
    <rect x="18" y="92" width="98" height="70" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="25" y="100" width="84" height="52"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">Asset Liability Management</div></foreignObject>
    <rect x="128" y="92" width="98" height="70" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="135" y="100" width="84" height="52"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">HTM Securities</div></foreignObject>
    <rect x="238" y="92" width="98" height="70" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="245" y="100" width="84" height="52"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">uninsured deposits</div></foreignObject>
    <rect x="348" y="92" width="98" height="70" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="355" y="100" width="84" height="52"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">boundary</div></foreignObject>
  </svg>
  <figcaption>Figure 2：Mechanism chain。 Arrows show a teaching sequence.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-054-en-3-title fin-054-en-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fin-054-en-3-title">Data check table</title>
    <desc id="fin-054-en-3-desc">Four checks: unit, base, timing and source.</desc>
    <rect x="24" y="66" width="412" height="34" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="36" y="87" font-size="10.5" font-weight="700" fill="var(--accent)">Unit</text>
    <text x="150" y="87" font-size="10.5" fill="var(--text)">level/flow/ratio</text>
    <rect x="24" y="111" width="412" height="34" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="36" y="132" font-size="10.5" font-weight="700" fill="var(--accent)">Base</text>
    <text x="150" y="132" font-size="10.5" fill="var(--text)">nominal/real</text>
    <rect x="24" y="156" width="412" height="34" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="36" y="177" font-size="10.5" font-weight="700" fill="var(--accent)">Timing</text>
    <text x="150" y="177" font-size="10.5" fill="var(--text)">adjusted/unadjusted</text>
    <rect x="24" y="201" width="412" height="34" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="36" y="222" font-size="10.5" font-weight="700" fill="var(--accent)">Source</text>
    <text x="150" y="222" font-size="10.5" fill="var(--text)">advance/final</text>
  </svg>
  <figcaption>Figure 3：Data check table。 Miss one check and the conclusion is downgraded.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-054-en-4-title fin-054-en-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fin-054-en-4-title">Usability matrix</title>
    <desc id="fin-054-en-4-desc">Two sets of conditions: measurement and institutions.</desc>
    <rect x="24" y="64" width="194" height="84" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="34" y="76" width="174" height="62"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">Consistent</div></foreignObject>
    <rect x="242" y="64" width="194" height="84" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="252" y="76" width="174" height="62"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">Conflict</div></foreignObject>
    <rect x="24" y="170" width="194" height="84" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="34" y="182" width="174" height="62"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">Comparable</div></foreignObject>
    <rect x="242" y="170" width="194" height="84" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="252" y="182" width="174" height="62"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">Different</div></foreignObject>
  </svg>
  <figcaption>Figure 4：Usability matrix。 A decision tool, not a probability estimate.; sample: teaching assumption (FIN-054); units: as labelled in the figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-054-en-key-num-5-title fin-054-en-key-num-5-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-054-en-key-num-5-title">Key-number check for &quot;Bank ALM: HTM securities, uninsured deposits and interest rate shocks&quot;</title>
    <desc id="fin-054-en-key-num-5-desc">Values taken from the article text and captions for recomputation and definition checks; teaching example, not official statistics. Figure values: 10%, 25%, 50%.</desc>
    <text x="230" y="26" font-size="12.5" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">Key-number check for &quot;Bank ALM: HTM securities, uninsured deposits and interest rate shocks&quot;</text>
    <text x="230" y="46" font-size="8.4" fill="var(--muted)" text-anchor="middle" font-family="inherit">Shared values from text and captions · units shown on cards</text>
    <g>
      <rect x="14" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="24" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">Key value 1</text>
      <text x="24" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">10%</text>
      <text x="24" y="146" font-size="8" fill="var(--text)" font-family="inherit">and 50%, and </text>
      <text x="24" y="162" font-size="8" fill="var(--text)" font-family="inherit">see whether t</text>
      <text x="24" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">definition and unit</text>
      <text x="24" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">see matching paragraph</text>
    </g>
    <g>
      <rect x="162" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="172" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">Key value 2</text>
      <text x="172" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">25%</text>
      <text x="172" y="146" font-size="8" fill="var(--text)" font-family="inherit">50%, and see </text>
      <text x="172" y="162" font-size="8" fill="var(--text)" font-family="inherit">whether the c</text>
      <text x="172" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">definition and unit</text>
      <text x="172" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">see matching paragraph</text>
    </g>
    <g>
      <rect x="310" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="320" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">Key value 3</text>
      <text x="320" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">50%</text>
      <text x="320" y="146" font-size="8" fill="var(--text)" font-family="inherit">see whether t</text>
      <text x="320" y="162" font-size="8" fill="var(--text)" font-family="inherit">he conclusion</text>
      <text x="320" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">definition and unit</text>
      <text x="320" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">see matching paragraph</text>
    </g>
    <text x="14" y="248" font-size="7.8" fill="var(--muted)" font-family="inherit">Check: confirm units, denominators and base periods, then recompute from the worked example.</text>
    <text x="14" y="268" font-size="7.8" fill="var(--muted)" font-family="inherit">Source: article text and captions; assumption: as stated in the article; teaching example, not official statistics.</text>
  </svg>
  <figcaption>Figure 5: Key-number check for "Bank ALM: HTM securities, uninsured deposits and interest rate shocks". Values come from the article text and captions; units are shown on the cards (percent, currency, or index points); teaching example, not official statistics; source: article text and captions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="derv2-fin-054-treasury-10y-3m-spread-6-en-t derv2-fin-054-treasury-10y-3m-spread-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="derv2-fin-054-treasury-10y-3m-spread-6-en-t">U.S. 10-year minus 3-month Treasury spread: monthly averages (2024–2026)</title>
<desc id="derv2-fin-054-treasury-10y-3m-spread-6-en-d">Line chart of the monthly average spread between U.S. 10-year and 3-month Treasury yields, 2024-01 to 2026-10, 34 monthly observations.</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,213.4 53.5,202.3 65.0,204.1 76.5,180.0 88.1,184.6 99.6,200.1 111.1,198.9 122.6,215.3 134.1,200.0 145.6,160.9 157.2,136.5 168.7,118.5 180.2,99.1 191.7,110.5 203.2,122.3 214.7,121.5 226.2,114.3 237.8,121.1 249.3,120.0 260.8,121.3 272.3,114.8 283.8,112.8 295.3,107.9 306.8,87.1 318.4,81.3 329.9,88.8 341.4,82.8 352.9,76.3 364.4,64.3 375.9,73.8 387.5,68.8 399.0,63.7 410.5,57.7 422.0,56.7"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">1.1 percentage points</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-1.6 percentage points</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2024-01</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2026-10</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">10-year minus 3-month</text>
</svg>
  <figcaption>Figure 6: U.S. 10-year minus 3-month Treasury spread: monthly averages (2024–2026). Unit: percentage points; sample: 34 monthly averages from 2024-01 to 2026-10 (707 daily observations averaged by calendar month; the spread is the same-month 10-year minus 3-month average); Source: U.S. Department of the Treasury, Daily Treasury Par Yield Curve Rates (local snapshot 2026-10-30, data/snapshots/2026-10-30/treasury-yield-curve.json), see source [12]; reproducible data table: docs/data-verification/treasury-monthly-yields-2024-2026.csv.</figcaption>
</figure>

## Exercises

1. Explain "Asset Liability Management" in three sentences and give a small case where it does not apply.
2. Convert "Asset Liability Management" to another unit and say how the denominator changes the conclusion.
3. Write the institutional boundary of "HTM Securities" and name two excluded entities.
4. Use "uninsured deposits" to build a counterexample where the normal-range conclusion fails.
5. In "Bank ALM: HTM securities, uninsured deposits and interest rate shocks": Take one number from the article and check its base period and unit at the source.
6. In "Bank ALM: HTM securities, uninsured deposits and interest rate shocks": Turn the four data checks into a table with one example of your own.
7. In "Bank ALM: HTM securities, uninsured deposits and interest rate shocks": If you switch to an independent source, which order of magnitude is most likely to change?
8. In "Bank ALM: HTM securities, uninsured deposits and interest rate shocks": Against another main article in the module, which question does this piece answer better?
9. In "Bank ALM: HTM securities, uninsured deposits and interest rate shocks": Explain the conclusion to a non-specialist in 200 words, including one condition.
10. In "Bank ALM: HTM securities, uninsured deposits and interest rate shocks": List two observable signals that would invalidate the conclusion.
11. **Counterfactual arithmetic.** Choose one key parameter in "Bank ALM: HTM securities, uninsured deposits and interest rate shocks", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
12. **Evidence grades.** Identify one factual statement, one teaching inference and one counterfactual in "Bank ALM: HTM securities, uninsured deposits and interest rate shocks". Explain what evidence each type of claim would need to stand.
13. **Source check (advanced).** In "Bank ALM: HTM securities, uninsured deposits and interest rate shocks", which claim does registered core source [1] ("What is money?") support? State the claim and give two checks for the source's currency and definition.
14. **Cross-article synthesis (advanced).** The Related section notes: Suggested reading: FIN-026, FIN-032. Using the core concepts of "Bank ALM: HTM securities, uninsured deposits and interest rate shocks", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**13.** Reference answer: source [1] is European Central Bank, "What is money?" (https://www.ecb.europa.eu/explainers/tell-me-more/html/what_is_money.en.html, accessed 2026-11-25), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**14.** Reference answer: Suggested reading: FIN-026, FIN-032. In light of the article's core idea: "Asset Liability Management" has at least three common definitions: a stock, a flow and a ratio.  Also state the boundary or counterexample: "Asset Liability Management" has at least three common definitions: a stock, a flow and a ratio.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-054-01"></div>

<div data-photo="PH-FIN-054-02"></div>

## Advanced review note

As an advanced entry, "Bank ALM: HTM securities, uninsured deposits and interest rate shocks" should be reviewed by separating mechanism from evidence: confirm the claims and measurement conventions supported by each source (European Central Bank; Board of Governors of the Federal Reserve System; SEC; BIS; OpenStax), match the figures with the text, and check whether the conclusion exceeds the sample, institutional setting or time window. Record the source version, figure numbers and conditions under which the conclusion could fail so the next editor can reproduce the check. If any source or figure changes, update the corresponding paragraph and refresh the content digest.

## Extended check

For an extended check, compare "Bank ALM: HTM securities, uninsured deposits and interest rate shocks" with the recommended reading (FIN-026, FIN-032) and the topic tags (Asset Liability Management, HTM Securities, uninsured deposits). Check whether the same mechanism receives consistent wording under different institutional settings and record any difference in the review note.

## Learning objectives and review path

The registered learning objectives for this entry are collected below so that review can check each one against the text, figures and sources. Every objective should have a corresponding explanation, example or data point in the body rather than a vocabulary definition alone.

- Explain the definition, unit and denominator of Asset Liability Management.
- Place HTM Securities inside its institutional boundary.
- Use uninsured deposits to decide when the conclusion fails.

For review, tick each objective against its paragraph and supporting figure or source in order; if an objective cannot be matched, tighten the claim or add the missing explanation.

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] European Central Bank | Used to check the definition, institution or measurement convention behind "Asset Liability Management"; the article does not treat material absent from the source as fact. |
| [2] Board of Governors of the Federal Reserve System | Used to check the definition, institution or measurement convention behind "Asset Liability Management"; the article does not treat material absent from the source as fact. |
| [3] SEC | Used to check the definition, institution or measurement convention behind "Asset Liability Management"; the article does not treat material absent from the source as fact. |
| [4] BIS | Used to check the definition, institution or measurement convention behind "Asset Liability Management"; the article does not treat material absent from the source as fact. |
| [5] Board of Governors of the Federal Reserve System | Background further-reading source from the same module (FIN-M06) for comparing institutions, measurement conventions or terminology; it is not used to support new figures or causal claims in this article. |
| [6] OpenStax | Background further-reading source from the same module (FIN-M06) for comparing institutions, measurement conventions or terminology; it is not used to support new figures or causal claims in this article. |
| [7] World Bank | The World Bank World Development Indicators series “Deposit interest rate (%)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, World Bank to Guinea (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, World Bank to Liberia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, World Bank to Georgia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, World Bank to Kyrgyzstan (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] U.S. Department of the Treasury, Daily Treasury Par Yield Curve Rates | Used to check the definition of the 10-year minus 3-month Treasury spread and its monthly averaging; the caption shows historical spreads only and does not estimate bank profit or loss. |

## Sources

1. European Central Bank. *What is money?*. European Central Bank. <https://www.ecb.europa.eu/explainers/tell-me-more/html/what_is_money.en.html> (accessed 2026-11-25)
2. Board of Governors of the Federal Reserve System. *Money Stock Measures (H.6)*. Board of Governors of the Federal Reserve System. <https://www.federalreserve.gov/releases/h6/current/default.htm> (accessed 2026-11-25)
3. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
4. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/> (accessed 2026-11-25)
5. Board of Governors of the Federal Reserve System. *Assets and Liabilities of Commercial Banks in the United States (H.8)*. Board of Governors of the Federal Reserve System. <https://www.federalreserve.gov/releases/h8/current/default.htm> (accessed: 2026-10-30)
6. Lawrence J. Gitman; Carl McDaniel; Amit Shah; Monique Reece; Linda K. B. Pankratz. *Introduction to Business, 15.3 U.S. Financial Institutions*. OpenStax. <https://openstax.org/books/introduction-business/pages/15-3-u-s-financial-institutions> (accessed: 2026-11-21)
7. World Bank. *Deposit interest rate (%) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FR.INR.DPST> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to basic education, World Bank to Guinea (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.3_GIN.BAS.AID.ADPP.WB> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to basic education, World Bank to Liberia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.3_LBR.BAS.AID.WB> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to basic education, World Bank to Georgia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.4_GEO.BAS.AID.WB> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to basic education, World Bank to Kyrgyzstan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.4_KGZ.BAS.AID.ADPP.WB> (accessed 2026-12-19)
12. U.S. Department of the Treasury. *Daily Treasury Par Yield Curve Rates*. U.S. Department of the Treasury. <https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve&field_tdr_date_value=2026> (accessed 2026-12-21)
