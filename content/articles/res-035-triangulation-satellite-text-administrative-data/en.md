---
lang: en
title: 'Triangulation across Sources: Satellite, Text and Administrative Data'
slug: triangulation-satellite-text-administrative-data
summary: >-
  Every single source has blind spots: satellites miss underground activity,
  text has selection bias and administrative data reflect reporting incentives.
  Triangulation is not 'using more sources' but cross-checking independent error
  structures to bound the true value.
---


## Research problem and question

**Triangulation** measures one phenomenon with multiple independent sources so that complementary error structures narrow uncertainty. It is not 'using more sources' but requiring **uncorrelated errors** across sources.

Blind spots: **satellites** (night lights, crop remote sensing) offer broad, high-frequency coverage but miss underground activity, services and income distribution; **text** (news, contracts, social media) is rich but selected and platform-biased; **administrative data** (tax, social security, registries) cover specific populations but reflect reporting incentives and definition changes.

The core: if three sources point to the same interval, confidence rises; if they diverge, explain the divergence rather than averaging it away[1][2].

## Data and worked example

Suppose we estimate regional economic growth. Night lights suggest 4%, text sentiment 6% and tax registrations 3%. The gap is large; averaging to 4.3% is wrong.

Check errors: lights may reflect electrification and prices; text may reflect media bias; tax records may miss the informal sector. If lights and tax records cover the same formal sector, their errors are correlated and do not triangulate.

If the three are independent and each gives a 3%-6% range, report a 4%-5% intersection or weighted median with uncertainty. The goal is a credible interval, not a precise point. All numbers are teaching assumptions.

## Inputs and assumptions

Triangulation needs three input families: satellite imagery (night lights, NDVI, built-up footprints), text corpora (news, contracts, social platforms) and administrative records (tax, social security, business registers). Each input carries a geocode, timestamp, unit, coverage and collection rule; align administrative boundaries, firm identifiers and person identifiers before claiming mutual verification. Three assumptions matter: the sources measure the same economic construct, their errors are independent, and reporting definitions are stable over the comparison window. If any fails, triangulation degenerates into collecting more numbers.

## Method and steps

**Check 1: independence.** Do sources share underlying data, collection processes or stakeholders? More sharing means less validation value.

**Check 2: coverage consistency.** Do they measure the same population, period and definition? Align definitions first.

**Check 3: error direction.** Is each source biased up or down? If all bias up, averaging amplifies it; correct separately.

Record data versions, cleaning rules and uncertainty; reproducibility matters more than the number of sources[3][4].

## Figures

<figure>
<svg role="img" aria-labelledby="fig-triangulation-satellite-text-administrative-data-1-title fig-triangulation-satellite-text-administrative-data-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-triangulation-satellite-text-administrative-data-1-title">From sources to interval</title>
<desc id="fig-triangulation-satellite-text-administrative-data-1-desc">Four steps: satellite, text, administrative data, interval estimate.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Multi-source triangulation chain</text>
<text x="24" y="54" font-size="11" text-anchor="start">Satellite, text, administrative da</text>
<text x="24" y="68" font-size="11" text-anchor="start">ta and interval estimation.</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">Satellite</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">Lights 4%</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">Text</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">Sentiment 6%</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">Administrative</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">Registrations 3%</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">Interval</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">4%-5%</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">Teaching diagram, no statistical data.</text>
</g>
</svg>
<figcaption>Figure 1: from sources to interval; teaching diagram.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-triangulation-satellite-text-administrative-data-2-title fig-triangulation-satellite-text-administrative-data-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-triangulation-satellite-text-administrative-data-2-title">Multi-source estimate comparison</title>
<desc id="fig-triangulation-satellite-text-administrative-data-2-desc">Point estimates from three sources and the overall range.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Three source estimates and ranges</text>
<text x="24" y="54" font-size="11" text-anchor="start">Satellite 4%, text 6%, administrat</text>
<text x="24" y="68" font-size="11" text-anchor="start">ive 3%; range 3%-6%.</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">Satellite</text>
<rect x="178" y="78" width="240" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">4%</text>
<text x="20" y="145" font-size="12">Text</text>
<rect x="178" y="126" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">6%</text>
<text x="20" y="193" font-size="12">Administrative</text>
<rect x="178" y="174" width="180" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="191" font-size="12" font-weight="700">3%</text>
<text x="20" y="241" font-size="12">Upper bound</text>
<rect x="178" y="222" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="239" font-size="12" font-weight="700">6%</text>
<text x="24" y="292" font-size="11" text-anchor="start">Teaching assumptions; unit: %.</text>
</g>
</svg>
<figcaption>Figure 2: multi-source estimate comparison; teaching assumptions.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-triangulation-satellite-text-administrative-data-3-title fig-triangulation-satellite-text-administrative-data-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-triangulation-satellite-text-administrative-data-3-title">Two-dimensional matrix of multi-source combinations</title>
<desc id="fig-triangulation-satellite-text-administrative-data-3-desc">Axes: independence and coverage consistency; quadrants map to strong validation, weak validation, definition conflict and pseudo-validation.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Four multi-source combinations by</text>
<text x="24" y="49" font-size="16" text-anchor="start">independence and coverage</text>
<text x="24" y="54" font-size="11" text-anchor="start">Independent with consistent covera</text>
<text x="24" y="68" font-size="11" text-anchor="start">ge is most credible; shared source</text>
<text x="24" y="82" font-size="11" text-anchor="start">s with inconsistent coverage is le</text>
<text x="24" y="96" font-size="11" text-anchor="start">ast credible.</text>
<text x="40" y="68" font-size="11">Independent</text>
<text x="40" y="286" font-size="11">Shared sources</text>
<text x="110" y="314" font-size="11" text-anchor="middle">Inconsistent coverage</text>
<text x="500" y="314" font-size="11" text-anchor="middle">Consistent coverage</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">Definition conflict</text>
<text x="108" y="130" font-size="11" text-anchor="start">Independent, inconsistent</text>
<text x="108" y="170" font-size="11" font-weight="700">Align first</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">Strong validation</text>
<text x="350" y="130" font-size="11" text-anchor="start">Independent, consistent</text>
<text x="350" y="170" font-size="11" font-weight="700">Credible</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">Pseudo-validation</text>
<text x="108" y="244" font-size="11" text-anchor="start">Shared, inconsistent</text>
<text x="108" y="284" font-size="11" font-weight="700">Not credible</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">Weak validation</text>
<text x="350" y="244" font-size="11" text-anchor="start">Shared, consistent</text>
<text x="350" y="284" font-size="11" font-weight="700">Reference</text>
</g>
</svg>
<figcaption>Figure 3: two-dimensional matrix of multi-source combinations; classification diagram.</figcaption>
</figure>

Figure 1 links satellite, text, administrative data and interval estimation. Figure 2 compares three source estimates and ranges. Figure 3 uses independence and coverage consistency axes to mark four multi-source combinations. All numbers are teaching assumptions.

## Failure conditions and boundaries

**Boundary 1: multiple sources are not independent.** If all three cite the same statistic, they are not independent validation; check collection.

**Boundary 2: satellites are not universal.** Lights and remote sensing measure activity and land change, not income distribution, service quality or institutions; combine with other sources.

**Boundary 3: text has narrative bias.** News and social media reflect platforms, language and events; popularity is not fact.

**Mistake 1: averaging three sources is triangulation.** Averaging hides disagreement; check independence and error direction first.

**Mistake 2: administrative data are most accurate.** They cover specific populations, and under-reporting and incentives create systematic bias; they are not truth.

## Interpreting the results: triangulation, satellite data and administrative data

**Triangulation is not 'find more data sources'** but validating one construct with independent measurements. Satellite imagery, text, administrative records and surveys each carry different errors; if three point to the same conclusion, confidence rises; if they diverge, explain why.

**Satellite data** offer broad coverage, high frequency and history; weaknesses are resolution, clouds, algorithms and ground truth. Night lights, crop NDVI, building footprints and ship AIS need calibration; lights and economic activity are non-linear, not a direct GDP proxy.

**Text data** (news, filings, social media) capture expectations and sentiment but are shaped by platform selection, language, censorship and algorithms; word frequency is not an economic variable and needs human labels, topic models and external validation.

**Administrative data** (tax, social security, customs, registers) cover the population with clear definitions but may lag, change definitions or be access-restricted; differences from survey definitions make them incomparable.

**Matching and privacy**: micro-matching needs identifiers and is restricted by privacy law; differential privacy, aggregation and synthetic data reduce risk but lose precision.

**Triangulation design**: define the construct and error structure first, then choose independent sources; sources derived from the same survey are not independent validation.

**Measurement**: coverage, frequency, error, definition consistency and match rate. Precision of one source is not overall credibility.

**Common misuses**: night lights as GDP, word frequency as sentiment, administrative data as error-free, and related sources as independent validation.

**Finally**, triangulation works when errors are uncorrelated; if errors share a source, more data only repeats the same bias.

## Reproduction and checklist

A reproduction checklist should record data versions and download dates, image cloud cover and preprocessing, text keywords and deduplication, administrative reporting rules and revisions, geographic and temporal alignment, missing-data handling, interval-combination rules, and sources of uncertainty. Code should regenerate the same interval table from raw files; where judgement is involved, state the rule and the reviewer. Reproduction does not demand an identical point estimate; it lets readers inspect how each source entered the final interval.

## Multi-source checklist

When handed a 'multi-source verification' conclusion, ask five questions:

1. **Are the sources truly independent?** Shared underlying data, one collection agency or one stakeholder turns 'multiple sources' into copies of the same error.
2. **Do they measure the same construct?** Night lights, text sentiment and tax records may proxy activity, confidence and the formal sector; without alignment, intersection is meaningless.
3. **Is the error direction known?** Which way and under what conditions each source is biased; if all bias upward, averaging amplifies it.
4. **How is the interval combined?** Intersection, weighted median and Bayesian updating carry different assumptions; report uncertainty sources and weights.
5. **Can it be reproduced?** Data versions, cleaning rules, geographic alignment and code; an unreproducible multi-source claim is several stories.

Triangulation is independent errors checking each other, not a count of sources.

## What would change the conclusion

Triangulation conclusions depend on independence and definitions:

1. **Sources share underlying data.** If satellite, text and administrative data come from one collection system or agency, errors are highly correlated and verification adds little.
2. **Constructs do not align.** If lights proxy activity, text proxies sentiment and tax records proxy the formal sector, they do not measure the same thing and intersection is meaningless.
3. **Error direction is unknown.** If all three sources bias upward, averaging amplifies rather than reduces error.
4. **Interval combination is wrong.** If independent intervals are simply averaged without weights and correlation, uncertainty is understated.
5. **It cannot be reproduced.** If data versions, cleaning rules and code are closed, a multi-source conclusion is several stories.

**Practical implication:** multi-source verification should establish independence, then construct alignment, then combine intervals; the number of sources is not information, independent errors are what counts.

**Data note:** report missingness, coverage and error direction for each source; when missingness is not random, interval combination is biased.

**Scope note:** report missingness and coverage by group; an overall rate hides bias in small regions and high-income groups.

**Final note:** report missingness by group; an overall rate hides bias in small regions and high-income groups.

## Exercises

1. Explain the blind spots of satellite, text and administrative data.
2. Three estimates of 4%, 6% and 3%: can they be averaged directly?
3. Why do lights and tax data fail as independent validation if they share a source?
4. How do you report an interval intersection?
5. What are the three triangulation checks?
6. Why are administrative data not truth?
7. True or false: more sources always mean more credible conclusions. Explain.
8. Why can night lights not serve directly as GDP?
9. When are multiple data sources not independent for triangulation?
10. **Counterfactual arithmetic.** Choose one key parameter in "Triangulation across Sources: Satellite, Text and Administrative Data", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
11. **Three-sentence explanation.** Explain the central conclusion of "Triangulation across Sources: Satellite, Text and Administrative Data" to a reader with no background in no more than three sentences. Include one limitation and avoid undefined jargon.
12. **Source check (advanced).** In "Triangulation across Sources: Satellite, Text and Administrative Data", which claim does registered core source [1] ("Data-Driven Innovation: Big Data for Growth and Well-Being") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite RES-004; compare RES-010; neighbours RES-031 and ECO-025. Using the core concepts of "Triangulation across Sources: Satellite, Text and Administrative Data", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**12.** Reference answer: source [1] is OECD Publishing, 2015, "Data-Driven Innovation: Big Data for Growth and Well-Being" (https://www.oecd-ilibrary.org/content/dam/oecd/en/publications/reports/2015/10/data-driven-innovation_g1g503d8/9789264229358-en.pdf, accessed 2026-11-21), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Prerequisite RES-004; compare RES-010; neighbours RES-031 and ECO-025. In light of the article's core idea: Every single source has blind spots: satellites miss underground activity, text has selection bias and administrative data reflect reporting incentives.  Also state the boundary or counterexample: Every single source has blind spots: satellites miss underground activity, text has selection bias and administrative data reflect reporting incentives.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Further reading: satellite, text and administrative-data research

**Satellite economics**: Henderson and co-authors validated night lights against GDP and urbanisation; Chen and Nordhaus calibrated regional output with lights; crop NDVI, ship AIS and building footprints are used for trade, activity and infrastructure.

**Text as data**: Gentzkow, Kelly and Taddy survey text in economics; word counts, topic models and embeddings need human validation and cannot treat 'sentiment' directly as a variable.

**Administrative data**: Chetty and co-authors use tax records to study mobility, neighbourhoods and intergenerational transmission; administrative data offer full samples but raise definition, access and privacy issues.

**Triangulation**: mixed-methods research stresses independent errors and construct consistency; multi-source estimates should report ranges, disagreement and explanations, not simple averages.

**Reading suggestion**: read one classic application each of satellite, text and administrative data, then design your own triangulation around error structure, not data quantity.

## Chapter takeaways

- Triangulation requires independent errors; more sources is not automatically better.
- Satellite data cover widely but are limited by resolution, clouds, algorithms and ground truth.
- Text data are shaped by platform, language, censorship and algorithms; word counts are not variables.
- Administrative data cover populations but may lag, change definitions or restrict access.
- Report ranges, disagreement and explanations rather than simple averages.

<figure>
  <svg role="img" aria-labelledby="res-035-en-fig4-title res-035-en-fig4-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-035-en-fig4-title">Boundary check card</title>
    <desc id="res-035-en-fig4-desc">Four conditions check Multi-source measurement, Triangulation, Consistent definitions, Enough time window; at least three of four must hold before extending the conclusion to a new setting.</desc>
    <rect x="14" y="8" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="12" font-weight="700" fill="var(--text)">At least three of four before extrapolating</text>
  <rect x="14" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="74" font-size="10" font-weight="700" fill="var(--accent)">Check 1</text>
    <foreignObject x="24" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Multi-source measurement</div></foreignObject>
  <rect x="244" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="74" font-size="10" font-weight="700" fill="var(--accent)">Check 2</text>
    <foreignObject x="254" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Triangulation</div></foreignObject>
  <rect x="14" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="194" font-size="10" font-weight="700" fill="var(--accent)">Check 3</text>
    <foreignObject x="24" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Consistent definitions</div></foreignObject>
  <rect x="244" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="194" font-size="10" font-weight="700" fill="var(--accent)">Check 4</text>
    <foreignObject x="254" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Enough time window</div></foreignObject>
  </svg>
  <figcaption>Figure 4：Boundary check card。 Four conditions check Multi-source measurement, Triangulation, Consistent definitions, Enough time window; at least three of four must hold before extending the conclusion to a new setting. Teaching decision diagram.</figcaption>
</figure>

### Decision sheet: Multi-source measurement, Triangulation and the institutional boundary on one table

This research sheet starts with whether the question can be falsified. For “Triangulation across Sources: Satellite, Text and Administrative Data”, write “Multi-source measurement”, “Triangulation” and “the institutional boundary” as question, identification strategy and observable result; if the three do not close, do not start collecting data. This is a method article: write the inputs, steps and failure conditions in full.

First, the definition and measurement of Multi-source measurement: unit, sample, window, and how missing values are handled. “treating correlation as causation” often turns correlation into causation. Ask whether the indicator can be measured independently, and whether it and Triangulation sit at the same level.

Next, the scope relationship between Triangulation and the institutional boundary: are they at the same level, in the same unit and at the same point in time? Then ask about the sample, the control group and confounders. Without an identification strategy, a regression coefficient is a description, not a causal effect.

RES-035: Then, the example or reproduction: copy the original values, units, sample and steps into one table, recompute once, then change one parameter. If the result holds only under one coding choice, the measurement is more important than the conclusion; keep the data version, code and filter rules.

RES-035: Finally, the refutation: if the institutional boundary disappears under another sample, period or measure, what remains of the mechanism? Write the failure condition into the sheet so readers know where the conclusion can travel.

RES-035: Bring sample selection back. Survivorship bias, missing values, definition changes and multiple comparisons can inflate significance. Write how the data entered, then how the model was chosen, and only then the coefficient and interval.

RES-035: If only one line can survive, keep the reproduction condition for the institutional boundary: which data, which steps, which magnitude. Compress the rest, but not this line; it decides whether a reader can independently redo the study.

RES-035: This sheet is not a one-off exercise. Whenever a new number appears, return to the Multi-source measurement or the institutional boundary cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

RES-035: When archiving the sheet for “Triangulation across Sources: Satellite, Text and Administrative Data”, write the Multi-source measurement and the institutional boundary headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

RES-035: How to use the source: see the full citation at the end of the article. It supports the method or definition, not your identification or reproduction. Cite author, title, year and access date in full, and do not treat a secondary review as raw data.

## Related

Prerequisite RES-004; compare RES-010; neighbours RES-031 and ECO-025.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OECD Publishing, 2015 | Supports big data, data-driven innovation and measurement opportunities. |
| [2] World Bank | Supports measurement issues in land, property rights and geographic information. |
| [3] Board of Governors of the Federal Reserve System | Supports household wealth, income and survey sampling methods. |
| [4] OpenStax | Supports income-inequality measurement, definitions and limitations. |
| [5] NIST | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] OECD | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Child employment in services, male (% of male economically active children ages 7-14)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Niger, CE2, Mathematics, under minimal competency (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “National assessment at the end of lower secondary (BEPC) in Guinea, 10 grade, success rate (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Niger, CM2, Mathematics, under minimal competency (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “National assessment at the end of secondary (BAC) in Guinea, success rate (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-035-01"></div>

## Sources

1. OECD, *Data-Driven Innovation: Big Data for Growth and Well-Being*. OECD Publishing, 2015, accessed 2026-11-21. <https://www.oecd-ilibrary.org/content/dam/oecd/en/publications/reports/2015/10/data-driven-innovation_g1g503d8/9789264229358-en.pdf>
2. Klaus Deininger; World Bank, *Land Policies for Growth and Poverty Reduction*. World Bank, accessed 2026-11-23. <https://openknowledge.worldbank.org/server/api/core/bitstreams/e2a263a5-307c-563e-b431-51a42583d446/content>
3. Board of Governors of the Federal Reserve System, *Survey of Consumer Finances (SCF)*. Board of Governors of the Federal Reserve System, accessed 2026-10-30. <https://www.federalreserve.gov/econres/scfindex.htm>
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 15.4 Income Inequality: Measurement and Causes*. OpenStax, accessed 2026-11-03. <https://openstax.org/books/principles-economics-3e/pages/15-4-income-inequality-measurement-and-causes>
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/> (accessed 2026-11-25)
6. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-11-25)
7. World Bank. *Child employment in services, male (% of male economically active children ages 7-14) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/SL.SRV.0714.MA.ZS> (accessed 2026-12-19)
8. World Bank. *National assessment for learning outcomes in Niger, CE2, Mathematics, under minimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.23_NER.LEAR.TEST.CE2.MATH.UNDERMIN> (accessed 2026-12-19)
9. World Bank. *National assessment at the end of lower secondary (BEPC) in Guinea, 10 grade, success rate (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.24_GIN.LEAR.TEST.BEPC.SUCC> (accessed 2026-12-19)
10. World Bank. *National assessment for learning outcomes in Niger, CM2, Mathematics, under minimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.24_NER.LEAR.TEST.CM2.MATH.UNDERMIN> (accessed 2026-12-19)
11. World Bank. *National assessment at the end of secondary (BAC) in Guinea, success rate (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.25_GIN.LEAR.TEST.BAC.SUCC> (accessed 2026-12-19)
