---
lang: en
title: "Exchange rate pass-through: Import prices, hedging and the dollar smile"
slug: exchange-rate-pass-through
summary: "This article puts \"exchange rate transmission\", \"import price\" and \"hedging\" on the same judgment chain, unifying the caliber first, and then discussing the mechanism and boundaries."
---

## Problem and conclusion

"Exchange rate pass-through: Import prices, hedging and the dollar smile" looks like a technical detail, but it decides a larger question: are we comparing the same object, or placing numbers from different conventions side by side? This article uses "exchange rate pass-through" as the entry point, moves through "import price" and "Hedging", and ends with a checkable conclusion. The conclusion is not "bigger is better" or "safer is better"; it is that the metric can support comparison only when unit, time and institutional boundary agree.

State the conclusion in three lines: direction, condition and counterexample. If the three lines cannot be written, the concept is not defined yet, and more data will only amplify the confusion.

## Definitions and boundaries

"exchange rate pass-through" has at least three common definitions: a stock, a flow and a ratio. A stock is a balance at a point in time; a flow is a change over a period; a ratio divides one by the other. Change the denominator and the conclusion changes. Treating a stock growth rate as a flow growth rate is one of the most common errors.[1]

"import price" brings the definition into institutions. Who is included and who is excluded depends on law, supervision and accounting rules. Before a cross-country comparison, confirm that the same rule binds the sample; otherwise the observed gap may be an institutional difference, not a behavioural one.[2]

"Hedging" determines the boundary. A metric can be valid in a normal range and fail in an extreme range. Dropping extreme observations overstates stability; treating them as normal understates risk.[3]

## Mechanism chain

The first chain is "exchange rate pass-through to import price". A change in the first alters the observable value of the second, but valuation, timing and statistical revision sit in between; one cannot jump straight to a conclusion.

The second chain is "import price to Hedging". Institutions turn a metric into an incentive: the same number implies different behaviour under different rules.

The third chain is feedback. Behaviour changes, and the metric itself is redefined or recollected, producing a metric-behaviour-metric loop. Ignoring the loop turns an endogenous change into an exogenous shock.

The fourth chain is the boundary. If any link leaves its valid range, the whole chain must be downgraded to a scenario analysis.

## Data and conventions

First align the unit: is the level nominal or real, what is the denominator of the ratio, and which year is the base of the index? Then align time: annual, quarterly and monthly series cannot be spliced without a stated conversion, and seasonal adjustment must be described.[4]

Next run a revision check. Advance, revised and final values can point in different directions; backtesting a decision with final data introduces future information. Finally, recompute independently: switch to another source and confirm that the order of magnitude and direction still agree.

The four checks need no complex model. They need a table with denominator, base period, timing and source for every number. If the table cannot be filled, the number does not belong in the conclusion.

## Evidence grades

Evidence about "exchange rate pass-through" comes in at least four layers. The first is law, regulation and statistical definition: what is counted, what is excluded. The second is a consistent dataset: how large and in which direction. The third is academic or official evaluation: whether the mechanism is identified. The fourth is a case narrative: how it happened under specific conditions.

The layers cannot substitute for one another. Clear rules do not prove a quantity; a quantity does not prove causation; a vivid case does not prove generalisability. Attach every sentence to one layer so the reader knows how much to trust it.

When two layers conflict, check the convention first, then the timing, and only then the explanation. Most conflicts are not "right versus wrong"; they are two numbers answering different questions.

## Timeline and institutional dates

"import price" does not change evenly. A rule taking effect, a statistical revision or a change in market structure creates a break. Splicing data across a break into a smooth curve disguises institutional change as a trend.

Handle the timeline with three dates: the rule's effective date, the date the data first became available, and the date of the revision. When the three differ, reconstruct the decision with what was visible then, not with what is known now.

This matters most for "Hedging". After an extreme event, supervision and disclosure usually change; using post-event parameters to simulate the pre-event world systematically overstates or understates the shock. The timeline is not decoration; it is part of identification.

## Orders of magnitude and sensitivity

Calculate the order of magnitude before the precise value. Move "exchange rate pass-through" by 10%, 25% and 50%, and see whether the conclusion survives. If a 10% change flips it, the claim depends on a narrow parameter range.

Next test the denominator. The same numerator divided by output, population, assets or transaction volume can produce a different ranking. Then test the sample: drop the top and bottom 5% and see whether the mean, elasticity and correlation remain stable.

Sensitivity analysis is not a collection of scenarios. Its purpose is to identify the assumption the conclusion fears most. Once found, write that assumption as an explicit condition rather than hiding it in a footnote.

## Counterfactual and boundaries

A counterfactual is not "what if the event had not happened". It is "what would change if one operable variable moved while everything else stayed fixed". For "import price", the operable variable may be a rule, a price, an inventory or a disclosure frequency; do not change three at once.

A valid counterfactual states what changed, what stayed fixed, which metric measures the result and how long the observation lasts. Miss one and the counterfactual becomes a story.

The boundary is simpler: separate the normal, stress and extreme ranges of "Hedging". Normal-range conclusions can guide routine judgement; stress-range conclusions are risk warnings; extreme-range conclusions are scenarios, not baseline forecasts.

## Three misreadings

First, treating "exchange rate pass-through" as a single metric. It may be a composite whose components move in opposite directions; the total then hides the mechanism.

Second, treating the institutional difference in "import price" as a behavioural difference. Different rules create different incentives; without aligning institutions, the comparison is between two worlds.

Third, extrapolating beyond the boundary of "Hedging". Correlations, elasticities and fees that hold in a normal range change in a crisis or at an extreme price. Before extrapolating, ask whether the sample covers the case.

## Application checklist

- What are the entity, period and unit of this number?
- Is the denominator output, population, assets or transaction volume?
- Are nominal and real, adjusted and unadjusted series aligned?
- Which entities does the rule cover, and which are excluded?
- Which assumption, if changed, reverses the conclusion?
- Can an independent source reproduce the order of magnitude?

The checklist turns a concept into an executable judgement; it does not replace thought. Every item needs an evidence location, or it is only a slogan.

## Review and the next judgement

Review is not a restatement of the outcome; it is an audit of the evidence chain. First check whether the convention of "exchange rate pass-through" was revised after the fact, then whether the institution behind "import price" changed, and finally whether the boundary of "Hedging" was crossed.

Write the judgement as a falsifiable sentence: "If A happens, B should appear within C; otherwise the claim fails." Only then can the next similar case distinguish a wrong model from changed conditions.

Keep three records: the sources used, the information unavailable at the time, and the reason the judgement changed afterwards. Separating the three reduces hindsight bias and lets articles in the same module check one another.

## One-page worksheet

- Subject: exchange rate pass-through, import price, Hedging.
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

- Suggested reading: MKT-017, MKT-033.

## Figures

<figure>
  <svg role="img" aria-labelledby="mkt-056-en-1-title mkt-056-en-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="mkt-056-en-1-title">Concept map</title>
    <desc id="mkt-056-en-1-desc">exchange rate pass-through, import price, Hedging and the conclusion.</desc>
    <rect x="24" y="62" width="194" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="80" font-size="10" font-weight="700" fill="var(--accent)">Step 1</text>
    <foreignObject x="32" y="88" width="178" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">exchange rate pass-through</div></foreignObject>
    <rect x="242" y="62" width="194" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="80" font-size="10" font-weight="700" fill="var(--accent)">Step 2</text>
    <foreignObject x="250" y="88" width="178" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">import price</div></foreignObject>
    <rect x="24" y="168" width="194" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="186" font-size="10" font-weight="700" fill="var(--accent)">Step 3</text>
    <foreignObject x="32" y="194" width="178" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">Hedging</div></foreignObject>
    <rect x="242" y="168" width="194" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="186" font-size="10" font-weight="700" fill="var(--accent)">Step 4</text>
    <foreignObject x="250" y="194" width="178" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">Judgment conclusion</div></foreignObject>
  </svg>
  <figcaption>Figure 1：Concept map。 Four steps in teaching order, not the only path.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-056-en-2-title mkt-056-en-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="mkt-056-en-2-title">Mechanism chain</title>
    <desc id="mkt-056-en-2-desc">exchange rate pass-through, import price, Hedging transmit in order.</desc>
    <rect x="18" y="92" width="98" height="70" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="25" y="100" width="84" height="52"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">exchange rate pass-through</div></foreignObject>
    <rect x="128" y="92" width="98" height="70" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="135" y="100" width="84" height="52"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">import price</div></foreignObject>
    <rect x="238" y="92" width="98" height="70" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="245" y="100" width="84" height="52"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">Hedging</div></foreignObject>
    <rect x="348" y="92" width="98" height="70" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="355" y="100" width="84" height="52"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">boundary</div></foreignObject>
  </svg>
  <figcaption>Figure 2：Mechanism chain。 Arrows show a teaching sequence.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-056-en-3-title mkt-056-en-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="mkt-056-en-3-title">Data check table</title>
    <desc id="mkt-056-en-3-desc">Four checks: unit, base, timing and source.</desc>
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
  <svg role="img" aria-labelledby="mkt-056-en-4-title mkt-056-en-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="mkt-056-en-4-title">Usability matrix</title>
    <desc id="mkt-056-en-4-desc">Two sets of conditions: measurement and institutions.</desc>
    <rect x="24" y="64" width="194" height="84" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="34" y="76" width="174" height="62"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">Consistent</div></foreignObject>
    <rect x="242" y="64" width="194" height="84" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="252" y="76" width="174" height="62"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">Conflict</div></foreignObject>
    <rect x="24" y="170" width="194" height="84" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="34" y="182" width="174" height="62"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">Comparable</div></foreignObject>
    <rect x="242" y="170" width="194" height="84" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="252" y="182" width="174" height="62"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">Different</div></foreignObject>
  </svg>
  <figcaption>Figure 4：Usability matrix。 A decision tool, not a probability estimate.; sample: teaching assumption (MKT-056); units: as labelled in the figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-056-en-key-num-5-title mkt-056-en-key-num-5-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-056-en-key-num-5-title">Key-number check for &quot;Exchange rate pass-through: Import prices, hedging and the dollar smile&quot;</title>
    <desc id="mkt-056-en-key-num-5-desc">Values taken from the article text and captions for recomputation and definition checks; teaching example, not official statistics. Figure values: 10%, 25%, 50%.</desc>
    <text x="230" y="26" font-size="12.5" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">Key-number check for &quot;Exchange rate pass-through: Import prices, hedging and the dollar smile&quot;</text>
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
  <figcaption>Figure 5: Key-number check for "Exchange rate pass-through: Import prices, hedging and the dollar smile". Values come from the article text and captions; units are shown on the cards (percent, currency, or index points); teaching example, not official statistics; source: article text and captions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="snap-mkt-056-rate-differential-6-en-t snap-mkt-056-rate-differential-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="snap-mkt-056-rate-differential-6-en-t">U.S.–euro-area policy rate differential (2024–2026)</title>
<desc id="snap-mkt-056-rate-differential-6-en-d">Monthly average effective federal funds rate minus the month-end euro-area deposit facility rate; positive values mean U.S. rates are higher.</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,203.4 53.9,203.4 65.8,203.4 77.6,203.4 89.5,203.4 101.4,166.7 113.3,166.7 125.1,166.7 137.0,159.4 148.9,166.7 160.8,193.8 172.6,180.7 184.5,203.4 196.4,166.7 208.3,130.1 220.1,93.4 232.0,93.4 243.9,56.7 255.8,56.7 267.6,56.7 279.5,71.9 291.4,93.0 303.3,123.2 315.1,144.6 327.0,157.9 338.9,157.9 350.8,157.9 362.6,157.9 374.5,159.7 386.4,196.8 398.3,196.3 410.1,196.1 422.0,215.3"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">2.4 percentage points</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">1.2 percentage points</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2024-01</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2026-09</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">U.S.–euro-area rate differential</text>
</svg>
  <figcaption>Figure 6: U.S.–euro-area policy rate differential (2024–2026). Unit: percentage points; sample: 33 monthly observations from 2024-01 to 2026-09; Source: Federal Reserve Bank of New York EFFR and ECB deposit facility rate, see source [12] [13]; reproducible data table: data/snapshots/2026-10-30/eurusd-rate-differential.json.</figcaption>
</figure>

## Exercises

1. Explain "exchange rate pass-through" in three sentences and give a small case where it does not apply.
2. Convert "exchange rate pass-through" to another unit and say how the denominator changes the conclusion.
3. Write the institutional boundary of "import price" and name two excluded entities.
4. Use "Hedging" to build a counterexample where the normal-range conclusion fails.
5. In "Exchange rate pass-through: Import prices, hedging and the dollar smile": Take one number from the article and check its base period and unit at the source.
6. In "Exchange rate pass-through: Import prices, hedging and the dollar smile": Turn the four data checks into a table with one example of your own.
7. In "Exchange rate pass-through: Import prices, hedging and the dollar smile": If you switch to an independent source, which order of magnitude is most likely to change?
8. In "Exchange rate pass-through: Import prices, hedging and the dollar smile": Against another main article in the module, which question does this piece answer better?
9. In "Exchange rate pass-through: Import prices, hedging and the dollar smile": Explain the conclusion to a non-specialist in 200 words, including one condition.
10. In "Exchange rate pass-through: Import prices, hedging and the dollar smile": List two observable signals that would invalidate the conclusion.
11. **Evidence grades.** Identify one factual statement, one teaching inference and one counterfactual in "Exchange rate pass-through: Import prices, hedging and the dollar smile". Explain what evidence each type of claim would need to stand.
12. **Source check.** Return to source [1], Asset Allocation and Diversification, and locate one checkable fact about "exchange rate pass-through" used in "Exchange rate pass-through: Import prices, hedging and the dollar smile". Record its publication date and definition; if the figure were later revised, identify which conclusion in the article would need rewriting.
13. **Source check (advanced).** In "Exchange rate pass-through: Import prices, hedging and the dollar smile", which claim does registered core source [1] ("Asset Allocation and Diversification") support? State the claim and give two checks for the source's currency and definition.
14. **Cross-article synthesis (advanced).** The Related section notes: Suggested reading: MKT-017, MKT-033. Using the core concepts of "Exchange rate pass-through: Import prices, hedging and the dollar smile", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**13.** Reference answer: source [1] is FINRA, "Asset Allocation and Diversification" (https://www.finra.org/investors/investing/investing-basics/asset-allocation-diversification, accessed 2026-11-25), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**14.** Reference answer: Suggested reading: MKT-017, MKT-033. In light of the article's core idea: "exchange rate pass-through" has at least three common definitions: a stock, a flow and a ratio.  Also state the boundary or counterexample: "exchange rate pass-through" has at least three common definitions: a stock, a flow and a ratio.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-MKT-056-01"></div>

<div data-photo="PH-MKT-056-02"></div>

## Advanced review note

As an advanced entry, "Exchange rate pass-through: Import prices, hedging and the dollar smile" should be reviewed by separating mechanism from evidence: confirm the claims and measurement conventions supported by each source (FINRA; CFTC; IFRS Foundation; EIA; U.S. Commodity Futures Trading Commission; Bank for International Settlements), match the figures with the text, and check whether the conclusion exceeds the sample, institutional setting or time window. Record the source version, figure numbers and conditions under which the conclusion could fail so the next editor can reproduce the check. If any source or figure changes, update the corresponding paragraph and refresh the content digest.

## Learning objectives and review path

The registered learning objectives for this entry are collected below so that review can check each one against the text, figures and sources. Every objective should have a corresponding explanation, example or data point in the body rather than a vocabulary definition alone.

- Explain the definition, unit and denominator of exchange rate pass-through.
- Place import price inside its institutional boundary.
- Use Hedging to decide when the conclusion fails.

For review, tick each objective against its paragraph and supporting figure or source in order; if an objective cannot be matched, tighten the claim or add the missing explanation.

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] FINRA | Used to check the definition, institution or measurement convention behind "exchange rate pass-through"; the article does not treat material absent from the source as fact. |
| [2] CFTC | Used to check the definition, institution or measurement convention behind "exchange rate pass-through"; the article does not treat material absent from the source as fact. |
| [3] IFRS Foundation | Used to check the definition, institution or measurement convention behind "exchange rate pass-through"; the article does not treat material absent from the source as fact. |
| [4] EIA | Used to check the definition, institution or measurement convention behind "exchange rate pass-through"; the article does not treat material absent from the source as fact. |
| [5] U.S. Commodity Futures Trading Commission | Background further-reading source from the same module (MKT-M12) for comparing institutions, measurement conventions or terminology; it is not used to support new figures or causal claims in this article. |
| [6] Bank for International Settlements | Background further-reading source from the same module (MKT-M12) for comparing institutions, measurement conventions or terminology; it is not used to support new figures or causal claims in this article. |
| [7] World Bank | The World Bank World Development Indicators series “Exports as a capacity to import (constant LCU)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Import unit value index (2015 = 100)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Import value index (2015 = 100)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, European Commission to Tajikistan (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, Australia to Timor-Leste (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] Federal Reserve Bank of New York | Used to check the monthly average effective federal funds rate. |
| [13] European Central Bank | Used to check the month-end euro-area deposit facility rate. |

## Sources

1. FINRA. *Asset Allocation and Diversification*. FINRA. <https://www.finra.org/investors/investing/investing-basics/asset-allocation-diversification> (accessed 2026-11-25)
2. U.S. Commodity Futures Trading Commission. *Basics of Futures Trading*. CFTC. <https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/FuturesMarketBasics/index.htm> (accessed 2026-11-25)
3. IFRS Foundation. *IAS 32 Financial Instruments: Presentation*. IFRS Foundation. <https://www.ifrs.org/issued-standards/list-of-standards/ias-32-financial-instruments-presentation/> (accessed 2026-11-25)
4. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/> (accessed 2026-11-25)
5. U.S. Commodity Futures Trading Commission. *Fraud Advisory: Foreign Currency (Forex) Fraud*. U.S. Commodity Futures Trading Commission. <https://www.cftc.gov/LearnAndProtect/FraudAwarenessPrevention/CFTCFraudAdvisories/fraudadv_forex> (accessed: 2026-10-30)
6. Bank for International Settlements. *OTC foreign exchange turnover in April 2025*. Bank for International Settlements. <https://www.bis.org/statistics/rpfx25_fx.htm> (accessed: 2026-10-30)
7. World Bank. *Exports as a capacity to import (constant LCU) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/NY.EXP.CAPM.KN> (accessed 2026-12-19)
8. World Bank. *Import unit value index (2015 = 100) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/TM.UVI.MRCH.XD.WD> (accessed 2026-12-19)
9. World Bank. *Import value index (2015 = 100) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/TM.VAL.MRCH.XD.WD> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to basic education, European Commission to Tajikistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.3_TJK.BAS.AID.EC> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to total education, Australia to Timor-Leste (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.3_TLS.TOT.AID.AUS> (accessed 2026-12-19)
12. Federal Reserve Bank of New York. *Effective federal funds rate (EFFR)*. Federal Reserve Bank of New York. <https://markets.newyorkfed.org/api/rates/unsecured/effr/search.json> (accessed 2026-11-04)
13. European Central Bank. *Key ECB interest rates — deposit facility rate*. European Central Bank. <https://www.ecb.europa.eu/stats/policy_and_exchange_rates/key_ecb_interest_rates/html/index.en.html> (accessed 2026-11-04)
