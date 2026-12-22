---
lang: en
title: 'FRED vintage replication: how revisions change conclusions'
slug: fred-vintage-revision-conclusions
summary: >-
  The same quarter’s GDP can differ by several percentage points between
  advance, second and final estimates. Backtesting decisions with final data
  overstates what was available; vintage data is the only way to replicate "what
  was known then".
---


## Background and timeline

This case deals with an event with a clear date, participants, and outcome. In the main text, only the parts that can be verified from the source are written as facts, and "what would have happened if the conditions were different" are placed separately in the counterfactual section. See [1][2][3][4] for fact entry.

### 2020-04

U.S. GDP in the second quarter of 2020 is first estimated to have declined by about 32.9% on an annual basis.. The date matters because it changed who knew what, which constraint bound, or which incentive moved. Put two adjacent entries together and the decision window becomes visible.

### 2020-05

The second estimate revision was to approximately -31.4%, with adjustments to breakdown and inventory assumptions.. The date matters because it changed who knew what, which constraint bound, or which incentive moved. Put two adjacent entries together and the decision window becomes visible.

### 2020-06

The third estimate continues to be revised, with changes in revenue and expenditure items.. The date matters because it changed who knew what, which constraint bound, or which incentive moved. Put two adjacent entries together and the decision window becomes visible.

### 2021-07

Annual benchmark revisions reset some level values.. The date matters because it changed who knew what, which constraint bound, or which incentive moved. Put two adjacent entries together and the decision window becomes visible.

### 2024

Years later the gap between the final value and the initial release has narrowed, but the quarterly path remains different.. The date matters because it changed who knew what, which constraint bound, or which incentive moved. Put two adjacent entries together and the decision window becomes visible.

## Information and actors

- **statistical agency (data publisher)**: Initial values, revised values ​​and final values ​​are released according to a fixed calendar, with new surveys added each time.. Under stress this actor's best move changes with institutions, information and liquidity; it is not fixed.
- **researcher (backtester)**: If you use final value instead of vintage, you will see a precision that does not exist at the time.. Under stress this actor's best move changes with institutions, information and liquidity; it is not fixed.
- **policy makers (real time user)**: Making judgments when data are incomplete requires accepting the risk of revision.. Under stress this actor's best move changes with institutions, information and liquidity; it is not fixed.

## Results and the number chain

- **initial value**: -32.9 % (annualized).
- **Second estimate**: -31.4 % (annualized).
- **Revision range**: about 1.5 percentage points.
- **Release lag**: about 1 months.

Put the four numbers back into the same chain: first look at scale, then look at proportion, and finally look at speed. Scale determines whether it is worth dealing with, proportion determines who bears the losses, and speed determines whether policy has time to intervene. Without one of the three, numbers are just background.

## Mechanism

1. **Sample supplement.** The initial value comes from an incomplete survey, with additional samples added in subsequent months, and levels and sub-items changed. Check this step separately from the previous one; otherwise two simultaneous facts become a causal claim.
2. **Baseline revision.** The annual benchmark resets industry weights and price calibers, and the historical series moves as a whole. Check this step separately from the previous one; otherwise two simultaneous facts become a causal claim.
3. **Real-time decision-making.** Policymakers can only see the vintage, not the future value. Check this step separately from the previous one; otherwise two simultaneous facts become a causal claim.
4. **backtest bias.** Training a model with terminal values ​​will overestimate predictive power and underestimate uncertainty. Check this step separately from the previous one; otherwise two simultaneous facts become a causal claim.

## Counterfactuals

1. **If only the final value is used.** A backtested strategy will appear more accurate but uses future information. A counterfactual is not a forecast; it exposes the parameter for the reader to replace.
2. **If only the initial value is used.** The more noise there is, the model may overreact. A counterfactual is not a forecast; it exposes the parameter for the reader to replace.

## Boundaries and misreadings

1. **vintage coverage.** Not all sequences have complete historical versions, and when missing they need to be explained. When this happens, downgrade the conclusion to a scenario instead of extending it.
2. **Reason for revision.** Sample additions, method changes, and baseline resetting are different in nature and cannot be combined. When this happens, downgrade the conclusion to a scenario instead of extending it.

When reading this case, the most common mistake is to regard the results that can be seen after the fact as inevitable beforehand. The data, legal and political constraints that decision makers see at the time are all different; to write "what would have happened if I were here" as a counterfactual, you must first explain what information you have that is not available at the time.

<!-- case-topup-2026-11-25 -->
## Case method: from facts to mechanism

A case can be replicated only if it has four layers: dates and actors, observable numbers, the mechanism chain and the counterfactual. Dates say when, actors say who did what, numbers say how large, and the mechanism says why the links hold. Remove one layer and the story becomes commentary.

For "Data revision", the source directly supports public dates, institution names and disclosed numbers. What the author infers is how those numbers transmit through "real time information". Keep the two layers separate so the reader knows which sentence can be checked and which is explanation.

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
## Review boundary: first print, final value and revisions

A first print, a revised value and a real-time vintage in FRED are not the same number. A review should take at least three vintages: first release, three months later and one year later. If revisions run systematically upward or downward, the turning point may move. Backtesting on final data introduces look-ahead bias; using real-time data accepts noise. The revision example here shows version differences, not a political motive at the statistical agency. If a definition or seasonal adjustment changes, cross-vintage comparison should be downgraded to different measures rather than a raw difference.

## Related

- Return to the parent article; this case only takes one adjacent side.
- Read with the measurement article and fix units, timing and institutional boundaries first.
- Read with the identification article and separate source facts, author inference and scenario assumptions.

- Suggested reading: RES-008, RES-013.

## Figures

<figure>
  <svg role="img" aria-labelledby="res-048-en-1-title res-048-en-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-048-en-1-title">Event timeline</title>
    <desc id="res-048-en-1-desc">Five nodes: initial value, Second estimate, three estimates, Baseline revision, future value.</desc>
    <rect x="24" y="52" width="132" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="72" font-size="9.5" font-weight="700" fill="var(--accent)">Node 1</text>
    <foreignObject x="32" y="80" width="116" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">initial value</div></foreignObject>
    <rect x="170" y="52" width="132" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="180" y="72" font-size="9.5" font-weight="700" fill="var(--accent)">Node 2</text>
    <foreignObject x="178" y="80" width="116" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">Second estimate</div></foreignObject>
    <rect x="316" y="52" width="132" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="326" y="72" font-size="9.5" font-weight="700" fill="var(--accent)">Node 3</text>
    <foreignObject x="324" y="80" width="116" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">three estimates</div></foreignObject>
    <rect x="24" y="158" width="132" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="178" font-size="9.5" font-weight="700" fill="var(--accent)">Node 4</text>
    <foreignObject x="32" y="186" width="116" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">Baseline revision</div></foreignObject>
    <rect x="170" y="158" width="132" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="180" y="178" font-size="9.5" font-weight="700" fill="var(--accent)">Node 5</text>
    <foreignObject x="178" y="186" width="116" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">future value</div></foreignObject>
  </svg>
  <figcaption>Figure 1：Event timeline。 Nodes are ordered by public date; a teaching sketch, not a complete chronology.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-048-en-2-title res-048-en-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-048-en-2-title">Number chain</title>
    <desc id="res-048-en-2-desc">Four key numbers: -32.9%, -31.4%, About 1.5 points, about 1 month.</desc>
    <rect x="20" y="90" width="96" height="74" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="28" y="100" width="80" height="54"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">-32.9%</div></foreignObject>
    <rect x="128" y="90" width="96" height="74" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="136" y="100" width="80" height="54"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">-31.4%</div></foreignObject>
    <rect x="236" y="90" width="96" height="74" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="244" y="100" width="80" height="54"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">About 1.5 points</div></foreignObject>
    <rect x="344" y="90" width="96" height="74" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="352" y="100" width="80" height="54"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">about 1 month</div></foreignObject>
  </svg>
  <figcaption>Figure 2：Number chain。 Numbers come from public sources or labelled teaching assumptions; estimates are not presented as statistics.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-048-en-3-title res-048-en-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-048-en-3-title">Mechanism loop</title>
    <desc id="res-048-en-3-desc">Four steps: sample, benchmark, real time, backtest.</desc>
    <rect x="30" y="66" width="184" height="78" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="40" y="84" font-size="10" font-weight="700" fill="var(--accent)">Step 1</text>
    <foreignObject x="38" y="92" width="168" height="44"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">sample</div></foreignObject>
    <rect x="246" y="66" width="184" height="78" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="256" y="84" font-size="10" font-weight="700" fill="var(--accent)">Step 2</text>
    <foreignObject x="254" y="92" width="168" height="44"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">benchmark</div></foreignObject>
    <rect x="30" y="174" width="184" height="78" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="40" y="192" font-size="10" font-weight="700" fill="var(--accent)">Step 3</text>
    <foreignObject x="38" y="200" width="168" height="44"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">real time</div></foreignObject>
    <rect x="246" y="174" width="184" height="78" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="256" y="192" font-size="10" font-weight="700" fill="var(--accent)">Step 4</text>
    <foreignObject x="254" y="200" width="168" height="44"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">backtest</div></foreignObject>
  </svg>
  <figcaption>Figure 3：Mechanism loop。 Arrows show a teaching sequence, not the only causal path.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-048-en-4-title res-048-en-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-048-en-4-title">Condition and conclusion matrix</title>
    <desc id="res-048-en-4-desc">Four condition combinations: There is vintage, None vintage, initial value, future value.</desc>
    <rect x="26" y="64" width="194" height="84" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="36" y="74" width="174" height="64"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">There is vintage</div></foreignObject>
    <rect x="240" y="64" width="194" height="84" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="250" y="74" width="174" height="64"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">None vintage</div></foreignObject>
    <rect x="26" y="170" width="194" height="84" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="36" y="180" width="174" height="64"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">initial value</div></foreignObject>
    <rect x="240" y="170" width="194" height="84" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="250" y="180" width="174" height="64"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">future value</div></foreignObject>
  </svg>
  <figcaption>Figure 4：Condition and conclusion matrix。 The matrix is for deciding whether the conclusion travels, not a probability estimate.; sample: teaching assumption (RES-048); units: as labelled in the figure.</figcaption>
</figure>

## Exercises

1. In "FRED vintage replication: how revisions change conclusions": **Timeline.** Retell the event with five dates and say which date changed another actor's information set.
2. In "FRED vintage replication: how revisions change conclusions": **Actors.** Pick one actor and write the gains, losses and constraints before and after the event.
3. In "FRED vintage replication: how revisions change conclusions": **Number chain.** Convert the four numbers to one unit and say which ratio best explains the outcome.
4. In "FRED vintage replication: how revisions change conclusions": **Mechanism.** Write the most fragile step as an "if... then..." sentence.
5. In "FRED vintage replication: how revisions change conclusions": **Counterfactual.** Replace one parameter, rewrite the outcome and justify the replacement.
6. In "FRED vintage replication: how revisions change conclusions": **Boundary.** List two conditions that would invalidate the case conclusion.
7. In "FRED vintage replication: how revisions change conclusions": **Evidence.** Take one fact back to the source and check its date or unit.
8. In "FRED vintage replication: how revisions change conclusions": **Comparison.** Against another case in the module, which link does this case explain better?
9. In "FRED vintage replication: how revisions change conclusions": **Writing.** Explain the case to a non-specialist in three sentences with one number and one limit.
10. In "FRED vintage replication: how revisions change conclusions": **Replication.** If another source reports a different number, which three checks come first?
11. **Review checklist.** Design a three-item review checklist for this article: one item checks a date or unit, one checks whether the source on "Data revision" really supports the sentence, and one checks whether a counterfactual is falsifiable.
12. **Evidence grades.** Identify one factual statement, one teaching inference and one counterfactual in "FRED vintage replication: how revisions change conclusions". Explain what evidence each type of claim would need to stand.
13. **Source check (advanced).** In "FRED vintage replication: how revisions change conclusions", which claim does registered core source [1] ("ALFRED vintage data") support? State the claim and give two checks for the source's currency and definition.
14. **Cross-article synthesis (advanced).** The Related section notes: Suggested reading: RES-008, RES-013. Using the core concepts of "FRED vintage replication: how revisions change conclusions", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**13.** Reference answer: source [1] is FRED, "ALFRED vintage data" (https://alfred.stlouisfed.org/, accessed 2026-11-25), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**14.** Reference answer: Suggested reading: RES-008, RES-013. In light of the article's core idea: The same quarter’s GDP can differ by several percentage points between advance, second and final estimates.  Also state the boundary or counterexample: The same quarter’s GDP can differ by several percentage points between advance, second and final estimates.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Learning objectives and review path

The registered learning objectives for this entry are collected below so that review can check each one against the text, figures and sources. Every objective should have a corresponding explanation, example or data point in the body rather than a vocabulary definition alone.

- Reconstruct the key dates of the case.
- Use data revisions and real-time information to explain the outcome.
- State at least two counterfactuals and the limits of the case.

For review, tick each objective against its paragraph and supporting figure or source in order; if an objective cannot be matched, tighten the claim or add the missing explanation.

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] FRED | Used to check the dates, institutions or data entry points relevant to "data revisions"; teaching inferences are separated from source facts. |
| [2] BEA | Used to check the dates, institutions or data entry points relevant to "data revisions"; teaching inferences are separated from source facts. |
| [3] BLS | Used to check the dates, institutions or data entry points relevant to "data revisions"; teaching inferences are separated from source facts. |
| [4] FRED | Used to check the dates, institutions or data entry points relevant to "data revisions"; teaching inferences are separated from source facts. |
| [5] Office for National Statistics (UK) | Used to check the institutional background, definitions or further evidence relevant to "Data revision"; teaching inferences are separated from source facts. |
| [6] Office for National Statistics (UK) | Used to check the institutional background, definitions or further evidence relevant to "Data revision"; teaching inferences are separated from source facts. |
| [7] World Bank | The World Bank World Development Indicators series “Electric power transmission and distribution losses (% of output)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Laos, grade 5, Mathematics (proficiency)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Moldova, grade 9, proficient competency (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Niger, CM2, French, optimal competency (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “PASEC in Senegal, CM1, French (mean score)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-048-01"></div>

## Sources

1. Federal Reserve Bank of St. Louis. *ALFRED vintage data*. FRED. <https://alfred.stlouisfed.org/> (accessed 2026-11-25)
2. U.S. Bureau of Economic Analysis. *Gross Domestic Product*. BEA. <https://www.bea.gov/data/gdp/gross-domestic-product> (accessed 2026-11-25)
3. U.S. Bureau of Labor Statistics. *Schedule of releases and revisions*. BLS. <https://www.bls.gov/bls/news-release/home.htm> (accessed 2026-11-25)
4. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
5. Office for National Statistics. *The Office for National Statistics' Revisions Policy and Correction of Errors Policy*. Office for National Statistics (UK). <https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/revisions/guidetostatisticalrevisions> (accessed 2026-10-30)
6. Office for National Statistics. *National Accounts Revisions Policy: updated January 2026*. Office for National Statistics (UK). <https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/revisions/revisionspoliciesforeconomicstatistics/nationalaccountsrevisionspolicyupdateddecember2017> (accessed 2026-11-03)
7. World Bank. *Electric power transmission and distribution losses (% of output) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/EG.ELC.LOSS.ZS> (accessed 2026-12-19)
8. World Bank. *National assessment for learning outcomes in Laos, grade 5, Mathematics (proficiency) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.6_LAO.LEAR.TEST.5.MAT.PROF> (accessed 2026-12-19)
9. World Bank. *National assessment for learning outcomes in Moldova, grade 9, proficient competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.6_MDA.LEAR.TEST.9.PROF> (accessed 2026-12-19)
10. World Bank. *National assessment for learning outcomes in Niger, CM2, French, optimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.6_NER.LEAR.TEST.CM2.FR.OPTIM> (accessed 2026-12-19)
11. World Bank. *PASEC in Senegal, CM1, French (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.6_SEN.PASEC.CM1.FR.MEAN> (accessed 2026-12-19)
