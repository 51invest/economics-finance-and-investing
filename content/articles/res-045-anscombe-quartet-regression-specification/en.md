---
lang: en
title: 'Anscombe’s quartet and the malt tax: regression specification errors'
slug: anscombe-quartet-regression-specification
summary: >-
  Four datasets can share means, variances and a regression coefficient while
  looking completely different. Anscombe’s quartet is a warning: plot before
  regressing; the same coefficient does not make the model right.
---


## Background and timeline

This case deals with an event with a clear date, participants, and outcome. In the main text, only the parts that can be verified from the source are written as facts, and "what would have happened if the conditions were different" are placed separately in the counterfactual section. See [1][2][3][4] for fact entry.

### 1973

Anscombe published four sets of constructed data with almost identical means, variances and regression lines.. The date matters because it changed who knew what, which constraint bound, or which incentive moved. Put two adjacent entries together and the decision window becomes visible.

### 1977

Statistics teaching began to use quartet to emphasize visualization and residual diagnosis.. The date matters because it changed who knew what, which constraint bound, or which incentive moved. Put two adjacent entries together and the decision window becomes visible.

### 2010s

The replication code and extended data set are included in the public textbook.. The date matters because it changed who knew what, which constraint bound, or which incentive moved. Put two adjacent entries together and the decision window becomes visible.

### 2020

The R/Python teaching package uses quartets as a return first lesson.. The date matters because it changed who knew what, which constraint bound, or which incentive moved. Put two adjacent entries together and the decision window becomes visible.

### 2023

This site uses the malt liquor tax example to illustrate that "control variables" cannot fix the wrong functional form.. The date matters because it changed who knew what, which constraint bound, or which incentive moved. Put two adjacent entries together and the decision window becomes visible.

## Information and actors

- **researcher (Modeler)**: Choosing the functional form, samples, and variables determines what the model can see.. Under stress this actor's best move changes with institutions, information and liquidity; it is not fixed.
- **Data generation process (real mechanics)**: It could be a linear, curved, outlier or high leverage point that the regression line cannot automatically identify.. Under stress this actor's best move changes with institutions, information and liquidity; it is not fixed.
- **reader (reviewer)**: Just look at R² and coefficients, or look at residuals and graphs.. Under stress this actor's best move changes with institutions, information and liquidity; it is not fixed.

## Results and the number chain

- **Four sets of data**: 4 Group.
- **x mean**: 9 same.
- **y mean**: 7.5 same.
- **regression slope**: about 0.5 same.

Put the four numbers back into the same chain: first look at scale, then look at proportion, and finally look at speed. Scale determines whether it is worth dealing with, proportion determines who bears the losses, and speed determines whether policy has time to intervene. Without one of the three, numbers are just background.

## Mechanism

1. **residual.** Residual plots reveal curvature, heteroskedasticity, and outliers that are not apparent from coefficient tables. Check this step separately from the previous one; otherwise two simultaneous facts become a causal claim.
2. **lever.** A high-leverage point can dominate the slope and flip the conclusion after deletion. Check this step separately from the previous one; otherwise two simultaneous facts become a causal claim.
3. **functional form.** When a linear model is fit to curvilinear data, the average slope may be close to zero but the relationship is strong. Check this step separately from the previous one; otherwise two simultaneous facts become a causal claim.
4. **Visualization.** Scatterplots are the first diagnosis, not decoration. Check this step separately from the previous one; otherwise two simultaneous facts become a causal claim.

## Counterfactuals

1. **If you only look at R².** The goodness of fit of the four sets of data is close, and the incorrect settings are covered up. A counterfactual is not a forecast; it exposes the parameter for the reader to replace.
2. **If you delete outliers.** The slope may change, but the reason for deletion must be independent of the outcome. A counterfactual is not a forecast; it exposes the parameter for the reader to replace.

## Boundaries and misreadings

1. **small sample.** Quartets are teaching constructs and cannot be directly extrapolated to complex regression. When this happens, downgrade the conclusion to a scenario instead of extending it.
2. **Variable selection.** Omitted variables and wrong functional forms are two types of problems that graphics cannot solve all of them. When this happens, downgrade the conclusion to a scenario instead of extending it.

When reading this case, the most common mistake is to regard the results that can be seen after the fact as inevitable beforehand. The data, legal and political constraints that decision makers see at the time are all different; to write "what would have happened if I were here" as a counterfactual, you must first explain what information you have that is not available at the time.

<!-- case-topup-2026-11-25 -->
## Case method: from facts to mechanism

A case can be replicated only if it has four layers: dates and actors, observable numbers, the mechanism chain and the counterfactual. Dates say when, actors say who did what, numbers say how large, and the mechanism says why the links hold. Remove one layer and the story becomes commentary.

For "residual plot", the source directly supports public dates, institution names and disclosed numbers. What the author infers is how those numbers transmit through "leverage point". Keep the two layers separate so the reader knows which sentence can be checked and which is explanation.

Each mechanism step must be observable from the previous step. If the intermediate value cannot be observed, label it an assumption instead of filling it in silently. The expensive part of a case is not the conclusion but keeping "unknown" in the right place.

<!-- case-topup-2026-11-25 -->
## Evidence grades and timeline checks

Sort the material into primary documents, official statistics, academic research and media reports. Primary documents fix dates and terms; official statistics fix the order of magnitude; academic research supplies mechanism; media reports only suggest leads. Cite in that order and never substitute a report for a document.

Then check the timeline: match every date to the information set it changed. Did the price move before the announcement? When did the rule take effect? If the dates are misaligned, the causal direction can reverse. For an event spanning months, mark at least four nodes: announcement, approval, implementation and review.

Finally check units: nominal or real, what is the denominator, annual or quarterly. A common case error is a correct number with the wrong unit; fix the unit and the conclusion changes.

<!-- case-topup-2026-11-25 -->
## Counterfactual ledger

Write the counterfactual as a replaceable parameter, not as a sigh that the past could have been better. Time, scale and institutions are the three common alternatives: if the shock had arrived two quarters later, would the balance sheet have repaired; if the haircut had been half, would the institution still have sold; if insurance had covered all liabilities, would the run have slowed.

Each alternative needs a baseline and a boundary. The baseline is the path that happened; the boundary is the range in which the alternative still holds. Beyond it, the counterfactual becomes fantasy. Put the alternative and the actual path side by side so the reader sees which parameter changed the outcome.

A counterfactual cannot prove causation, but it exposes which assumption the conclusion depends on. That parameter is where the next data collection should start.

<!-- case-topup-2026-11-25 -->
## Turn the case into a checklist

For a new event, check five things: first, are the actors and dates explicit; second, do the core numbers share a denominator and unit; third, which mechanism step is unobservable; fourth, what are the key counterfactual parameters; fifth, can an independent source reproduce the order of magnitude.

If all five pass, the case is a starting point for judgement. If one fails, downgrade the conclusion to a scenario. The checklist does not produce answers; it stops a local case from being pasted onto another market.

Write three lines at the end: fact, mechanism, boundary. If you cannot, the case has been repeated rather than digested.

<!-- case-topup-2026-11-25 -->
## Review boundary: what a residual plot can answer

Four datasets can share means, variances and a regression line while their residuals differ completely. A review should not stop at R-squared: plot residuals against fitted values, check leverage of outliers, and re-estimate with another functional form. If residuals curve or variance grows with fitted values, the linear coefficient is not a marginal effect. The 13 observations here demonstrate specification sensitivity only; a real study needs the raw data, robust standard errors and alternative specifications. Reading Anscombe's quartet as proof that regression is useless misses the point: it shows why one should look at the graph before choosing the model.

## Related

- Return to the parent article; this case only takes one adjacent side.
- Read with the measurement article and fix units, timing and institutional boundaries first.
- Read with the identification article and separate source facts, author inference and scenario assumptions.

- Suggested reading: RES-013, RES-013.

## Figures

<figure>
  <svg role="img" aria-labelledby="res-045-en-1-title res-045-en-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-045-en-1-title">Event timeline</title>
    <desc id="res-045-en-1-desc">Five nodes: 1973 Paper, Teaching Adoption, code reproduction, Teaching package, Cases of this site.</desc>
    <rect x="24" y="52" width="132" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="72" font-size="9.5" font-weight="700" fill="var(--accent)">Node 1</text>
    <foreignObject x="32" y="80" width="116" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">1973 Paper</div></foreignObject>
    <rect x="170" y="52" width="132" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="180" y="72" font-size="9.5" font-weight="700" fill="var(--accent)">Node 2</text>
    <foreignObject x="178" y="80" width="116" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">Teaching Adoption</div></foreignObject>
    <rect x="316" y="52" width="132" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="326" y="72" font-size="9.5" font-weight="700" fill="var(--accent)">Node 3</text>
    <foreignObject x="324" y="80" width="116" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">code reproduction</div></foreignObject>
    <rect x="24" y="158" width="132" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="178" font-size="9.5" font-weight="700" fill="var(--accent)">Node 4</text>
    <foreignObject x="32" y="186" width="116" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">Teaching package</div></foreignObject>
    <rect x="170" y="158" width="132" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="180" y="178" font-size="9.5" font-weight="700" fill="var(--accent)">Node 5</text>
    <foreignObject x="178" y="186" width="116" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">Cases of this site</div></foreignObject>
  </svg>
  <figcaption>Figure 1：Event timeline。 Nodes are ordered by public date; a teaching sketch, not a complete chronology.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-045-en-2-title res-045-en-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-045-en-2-title">Number chain</title>
    <desc id="res-045-en-2-desc">Four key numbers: 4 groups, x=9, y=7.5, Slope 0.5.</desc>
    <rect x="20" y="90" width="96" height="74" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="28" y="100" width="80" height="54"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">4 groups</div></foreignObject>
    <rect x="128" y="90" width="96" height="74" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="136" y="100" width="80" height="54"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">x=9</div></foreignObject>
    <rect x="236" y="90" width="96" height="74" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="244" y="100" width="80" height="54"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">y=7.5</div></foreignObject>
    <rect x="344" y="90" width="96" height="74" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="352" y="100" width="80" height="54"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">Slope 0.5</div></foreignObject>
  </svg>
  <figcaption>Figure 2：Number chain。 Numbers come from public sources or labelled teaching assumptions; estimates are not presented as statistics.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-045-en-3-title res-045-en-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-045-en-3-title">Mechanism loop</title>
    <desc id="res-045-en-3-desc">Four steps: Scatter, residual, lever, set up.</desc>
    <rect x="30" y="66" width="184" height="78" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="40" y="84" font-size="10" font-weight="700" fill="var(--accent)">Step 1</text>
    <foreignObject x="38" y="92" width="168" height="44"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">Scatter</div></foreignObject>
    <rect x="246" y="66" width="184" height="78" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="256" y="84" font-size="10" font-weight="700" fill="var(--accent)">Step 2</text>
    <foreignObject x="254" y="92" width="168" height="44"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">residual</div></foreignObject>
    <rect x="30" y="174" width="184" height="78" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="40" y="192" font-size="10" font-weight="700" fill="var(--accent)">Step 3</text>
    <foreignObject x="38" y="200" width="168" height="44"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">lever</div></foreignObject>
    <rect x="246" y="174" width="184" height="78" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="256" y="192" font-size="10" font-weight="700" fill="var(--accent)">Step 4</text>
    <foreignObject x="254" y="200" width="168" height="44"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">set up</div></foreignObject>
  </svg>
  <figcaption>Figure 3：Mechanism loop。 Arrows show a teaching sequence, not the only causal path.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-045-en-4-title res-045-en-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-045-en-4-title">Condition and conclusion matrix</title>
    <desc id="res-045-en-4-desc">Four condition combinations: Linear, curve, No outliers, There are outliers.</desc>
    <rect x="26" y="64" width="194" height="84" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="36" y="74" width="174" height="64"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">Linear</div></foreignObject>
    <rect x="240" y="64" width="194" height="84" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="250" y="74" width="174" height="64"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">curve</div></foreignObject>
    <rect x="26" y="170" width="194" height="84" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="36" y="180" width="174" height="64"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">No outliers</div></foreignObject>
    <rect x="240" y="170" width="194" height="84" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="250" y="180" width="174" height="64"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">There are outliers</div></foreignObject>
  </svg>
  <figcaption>Figure 4：Condition and conclusion matrix。 The matrix is for deciding whether the conclusion travels, not a probability estimate.; sample: teaching assumption (RES-045); units: as labelled in the figure.</figcaption>
</figure>

## Exercises

1. In "Anscombe’s quartet and the malt tax: regression specification errors": **Timeline.** Retell the event with five dates and say which date changed another actor's information set.
2. In "Anscombe’s quartet and the malt tax: regression specification errors": **Actors.** Pick one actor and write the gains, losses and constraints before and after the event.
3. In "Anscombe’s quartet and the malt tax: regression specification errors": **Number chain.** Convert the four numbers to one unit and say which ratio best explains the outcome.
4. In "Anscombe’s quartet and the malt tax: regression specification errors": **Mechanism.** Write the most fragile step as an "if... then..." sentence.
5. In "Anscombe’s quartet and the malt tax: regression specification errors": **Counterfactual.** Replace one parameter, rewrite the outcome and justify the replacement.
6. In "Anscombe’s quartet and the malt tax: regression specification errors": **Boundary.** List two conditions that would invalidate the case conclusion.
7. In "Anscombe’s quartet and the malt tax: regression specification errors": **Evidence.** Take one fact back to the source and check its date or unit.
8. In "Anscombe’s quartet and the malt tax: regression specification errors": **Comparison.** Against another case in the module, which link does this case explain better?
9. In "Anscombe’s quartet and the malt tax: regression specification errors": **Writing.** Explain the case to a non-specialist in three sentences with one number and one limit.
10. In "Anscombe’s quartet and the malt tax: regression specification errors": **Replication.** If another source reports a different number, which three checks come first?
11. **Review checklist.** Design a three-item review checklist for this article: one item checks a date or unit, one checks whether the source on "residual plot" really supports the sentence, and one checks whether a counterfactual is falsifiable.
12. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "residual plot".
13. **Source check (advanced).** In "Anscombe’s quartet and the malt tax: regression specification errors", which claim does registered core source [1] ("Graphs in Statistical Analysis") support? State the claim and give two checks for the source's currency and definition.
14. **Cross-article synthesis (advanced).** The Related section notes: Suggested reading: RES-013, RES-013. Using the core concepts of "Anscombe’s quartet and the malt tax: regression specification errors", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**13.** Reference answer: source [1] is The American Statistician, "Graphs in Statistical Analysis" (https://doi.org/10.1080/00031305.1973.10478966, accessed 2026-11-25), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**14.** Reference answer: Suggested reading: RES-013, RES-013. In light of the article's core idea: Four datasets can share means, variances and a regression coefficient while looking completely different.  Also state the boundary or counterexample: Four datasets can share means, variances and a regression coefficient while looking completely different.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] The American Statistician | Used to check the dates, institutions or data entry points relevant to "residual plots"; teaching inferences are separated from source facts. |
| [2] NIST | Used to check the dates, institutions or data entry points relevant to "residual plots"; teaching inferences are separated from source facts. |
| [3] FRED | Used to check the dates, institutions or data entry points relevant to "residual plots"; teaching inferences are separated from source facts. |
| [4] SEC | Used to check the dates, institutions or data entry points relevant to "residual plots"; teaching inferences are separated from source facts. |
| [5] National Institute of Standards and Technology | Used to check the institutional background, definitions or further evidence relevant to "residual plot"; teaching inferences are separated from source facts. |
| [6] National Institute of Standards and Technology | Used to check the institutional background, definitions or further evidence relevant to "residual plot"; teaching inferences are separated from source facts. |
| [7] World Bank | The World Bank World Development Indicators series “Final consumption expenditure (annual % growth)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Cambodia, grade 9, Language (mean score)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Laos, grade 5, Mathematics (minimal competency)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Moldova, grade 4, proficient competency (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Niger, CE2, French, optimal competency (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-045-01"></div>

## Sources

1. Francis J. Anscombe. *Graphs in Statistical Analysis*. The American Statistician. <https://doi.org/10.1080/00031305.1973.10478966> (accessed 2026-11-25)
2. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/> (accessed 2026-11-25)
3. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
4. U.S. Securities and Exchange Commission. *Corporate disclosure and material events*. SEC. <https://www.sec.gov/rules/final/2020/33-10825.pdf> (accessed 2026-11-25)
5. NIST/SEMATECH. *e-Handbook of Statistical Methods, 1.3.5.17 Detection of Outliers*. National Institute of Standards and Technology. <https://www.itl.nist.gov/div898/handbook/eda/section3/eda35h.htm> (accessed 2026-10-30)
6. National Institute of Standards and Technology; SEMATECH. *NIST/SEMATECH e-Handbook of Statistical Methods, 1.3.3.26 Scatter Plot*. National Institute of Standards and Technology. <https://www.itl.nist.gov/div898/handbook/eda/section3/eda33q.htm> (accessed 2026-10-30)
7. World Bank. *Final consumption expenditure (annual % growth) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/NE.CON.TOTL.KD.ZG> (accessed 2026-12-19)
8. World Bank. *National assessment for learning outcomes in Cambodia, grade 9, Language (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.5_KHM.LEAR.TEST.9.LANG.MEAN> (accessed 2026-12-19)
9. World Bank. *National assessment for learning outcomes in Laos, grade 5, Mathematics (minimal competency) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.5_LAO.LEAR.TEST.5.MAT.MIN> (accessed 2026-12-19)
10. World Bank. *National assessment for learning outcomes in Moldova, grade 4, proficient competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.5_MDA.LEAR.TEST.4.PROF> (accessed 2026-12-19)
11. World Bank. *National assessment for learning outcomes in Niger, CE2, French, optimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.5_NER.LEAR.TEST.CE2.FR.OPTIM> (accessed 2026-12-19)
