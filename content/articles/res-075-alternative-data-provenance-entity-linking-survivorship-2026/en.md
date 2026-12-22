---
lang: en
title: "Alternative-Data Provenance, Entity Linking and Survivorship Bias"
slug: alternative-data-provenance-entity-linking-survivorship-2026
summary: "Satellite imagery, transaction records, job postings and web text can complement traditional data, yet selection and matching problems fill the path from collection to backtest."
---

## Definition

Satellite imagery, transaction records, job postings and web text can complement traditional data, yet selection and matching problems fill the path from collection to backtest. This article follows source, coverage, entity mapping and surviving samples to assess whether alternative data are usable.

This article builds the discussion around Alternative Data, Entity Linking and Survivorship Bias. Source determines the sampling mechanism: sensor coverage, platform user composition, voluntary disclosure and scrape frequency can make a sample unrepresentative of the target population, so first ask who is recorded and who is omitted. [1][2]

Putting the three on one concept map avoids replacing analysis with a slogan. Alternative Data answers what object, scope and measurement convention are being discussed; Entity Linking explains through which mechanism conditions affect outcomes; Survivorship Bias reminds the reader to check the institutional, sample and time conditions under which a conclusion holds. This is a methodological article: it explains core concepts and shows how to separate primary evidence, measurement conventions and the author’s inference rather than offering context-free conclusions.

A useful reading routine records factual claims, conditional inferences and teaching calculations in three separate columns. Factual claims should rest on a registered authoritative source or primary institutional document; conditional inferences should state the period, population and definition; teaching calculations only demonstrate substitution and comparison, not official statistics, realised returns or forecasts. This separation also helps locate which paragraph needs updating when data are revised or institutions change.

## Intuition

Think of Alternative Data as the legend on a map: it does not replace the roads, but it determines how distance and direction are read. Entity Linking resembles the rules connecting roads, shaping how a change travels from one node to the next; Survivorship Bias is like a road-condition warning that says when a route remains usable. For “Alternative-Data Provenance, Entity Linking and Survivorship Bias”, separating object, mechanism and constraint is more useful than memorising one conclusion.

In everyday debate people often treat things that happen together as cause and effect. A useful intuitive guardrail is to ask three questions: first, what changed, when and under which definition; second, whether an observable behaviour or price channel links the change to the result; third, whether the result would appear even if that channel did not operate. [1][3]

The analogy does not make institutional detail irrelevant. On the contrary, the map’s boundaries, scale and date affect conclusions; likewise, the legal, incentive, information and enforcement differences inside Survivorship Bias require primary-source checking. The formal section turns the intuition into a testable relation, and the worked example shows how numbers enter it.

## Formal expression

To make the logic auditable, write the core relationship as a conditional expression: $R = B(1+r)$, where $B$ is the base state, $r$ the relative change and $R$ the resulting value. In the teaching example, the low scenario is 88, the base is 100, the high scenario is 112 and the stress scenario is 71, all in index points. The numbers only show how to substitute, compare and recompute; they are not measured data.

Structurally, Alternative Data corresponds to variable definition and measurement, Entity Linking to the transmission from conditions to outcomes, and Survivorship Bias to the domain, boundary and error sources. When reading “Alternative-Data Provenance, Entity Linking and Survivorship Bias”, record the numerator and denominator, nominal versus real values, stocks versus flows, sample period and comparison base. If one of these changes, two similar-looking numbers can mean different things.

Distinguish accounting identities from behavioural causation. An identity shows how variables are defined, such as a gap and percentage calculated from a base and an outcome; a causal claim requires ruling out simultaneous shocks, reverse causation and selection. Keeping the two separate avoids both substituting a formula for evidence and dismissing a conditional mechanism simply because other factors exist. The registered sources [1][2][3][4][5] support definitions, mechanisms or institutional background, with their division of labour shown in the final table.

## Conditions

Vendors often withhold collection details as proprietary, leaving outside researchers to judge quality indirectly through coverage, cross-validation against official data and sample stability.

Entity linking maps unstructured records to firms, stores or places, and name variants, mergers, renamings and geocoding errors create false and missed matches that directly alter factor exposures and return estimates. [2][3]

The statements above hold only where definitions agree, units agree and the sample covers the target object. If coverage, base period, policy rules or market structure change, direct comparison mistakes a definitional difference for behavioural change. When conditions fail, downgrade a definite claim to a conditional statement saying for which definition, period and population it holds, add a comparison, robustness check or new verifiable material, and label inferences beyond registered sources as hypotheses to test.

External validity also needs checking. Before moving a relation observed in one sample or period to another country, group or institutional setting, compare whether the key variables remain in the same range, whether enforcement and incentives are comparable, and whether data collection definitions match. With spillovers, general-equilibrium effects or long-run adaptation, the local estimate may no longer apply, so report alternative specifications and boundary conditions instead of presenting the result as a universal law.

## Worked example

Use the same teaching assumptions: base 100, low 88, high 112 and stress 71, in index points. Check that these numbers match figures 1, 2 and 3, then recompute: the high-minus-base gap is 112 − 100 = 12 index points, and the percentage change is (12 ÷ 100) × 100% = 12.0%; the stress-minus-base gap is 71 − 100 = -29 index points, and the percentage change is (-29 ÷ 100) × 100% = -29.0%.

| Scenario | Value (index points) | Difference vs base | Percent vs base |
| --- | --- | --- | --- |
| Low | 88 | -12 | -12.0% |
| Base | 100 | 0 | 0.0% |
| High | 112 | 12 | 12.0% |
| Stress | 71 | -29 | -29.0% |

The point is not memorising four results but seeing why each step is set up: $B$ is the base, $r$ the relative change and $R$ the result. For “Alternative-Data Provenance, Entity Linking and Survivorship Bias”, 88, 112 and 71 are teaching assumptions used to display deviations; read together with the mechanism chain in figure 1 and the scenario comparison in figure 2, they help check whether definitions agree, whether the direction is plausible and which intermediate links need separate empirical evidence.

If the assumptions are replaced in a research note, state the source, unit and period of the new numbers first, then recompute gaps and percentages. Do not label the stress scenario as a forecast or an official scenario: it only demonstrates sensitivity. When comparing data from two sources, align definitions, base periods and currencies and record revision vintages; otherwise a gap may reflect statistical treatment more than economic mechanism.

## Common misreadings

Equating a large data market or high update frequency with quality, or keeping only matched records while ignoring systematic omissions.

A historical panel containing only firms still listed or stores still open suffers survivorship bias; recover delisted, closed and failed units, or apply an explicit survival adjustment and disclose coverage gaps. [4][5]

Common misreadings also include treating correlation as causation, nominal changes as real changes, teaching examples as measured data, or ignoring that a source supports only what it explicitly states. [1][5] The fix is not more assertions but separating layers of evidence: what the source directly states, what the formula assumes, what the teaching example demonstrates and what the author infers. For Alternative Data, Entity Linking and Survivorship Bias, if these layers are mixed, separate them first; if sources cover definitions but not current data, add verifiable material instead of hiding the gap in complex wording.

When reviewing “Alternative-Data Provenance, Entity Linking and Survivorship Bias”, turn each step into a checkable question: does the definition match a registered source? What are the unit, base period and denominator? Which link in the mechanism is only the author’s inference? Would the conclusion hold under another sample, period or institutional setting? Registered sources can be updated or revised, so keep access dates and versions; judgements beyond the five registered sources should be stated as hypotheses rather than hidden behind “research shows”.

## Related

- Prerequisite and related reading: RES-001 (Data Units and Statistical Definitions).

## Figures

The three figures check the mechanism, comparison and numeric review in this article; all numbers are one set of teaching assumptions, not measured data.

<figure>
  <svg role="img" aria-labelledby="res-075-en-1-title res-075-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-075-en-1-title">Alternative-Data Provenance, Entity Linking and Survivorship Bias Figure 1</title>
    <desc id="res-075-en-1-desc">Figure 1: Mechanism chain (Alternative Data–Entity Linking–Survivorship Bias). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</desc>
    <rect x="14" y="92" width="92" height="62" rx="8" fill="var(--accent)" opacity="0.23"/><text x="60" y="115" font-size="9.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Alterna…</text><text x="60" y="137" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">Start 88</text>
    <line x1="106" y1="123" x2="136" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="136" y="92" width="92" height="62" rx="8" fill="var(--accent)" opacity="0.40"/><text x="182" y="115" font-size="9.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Entity …</text><text x="182" y="137" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">Mechanism 100</text>
    <line x1="228" y1="123" x2="258" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="258" y="92" width="92" height="62" rx="8" fill="var(--accent)" opacity="0.58"/><text x="304" y="115" font-size="9.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Survivo…</text><text x="304" y="137" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">Transmission 112</text>
    <line x1="350" y1="123" x2="374" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="374" y="92" width="72" height="62" rx="8" fill="var(--border)" opacity="0.55"/><text x="410" y="115" font-size="9.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Outcome</text><text x="410" y="137" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">71</text>
    <text x="230" y="196" font-size="10" text-anchor="middle" fill="var(--muted)" font-family="inherit">Alternat… → Entity L… → Survivor…</text>
    <text x="230" y="232" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">All values are one teaching assumption, not measured data</text>
  </svg>
  <figcaption>Figure 1: Mechanism chain (Alternative Data–Entity Linking–Survivorship Bias). Unit: index points; sample: teaching example; source: article example and registered source list; values are teaching assumptions, not official statistics.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-075-en-2-title res-075-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-075-en-2-title">Alternative-Data Provenance, Entity Linking and Survivorship Bias Figure 2</title>
    <desc id="res-075-en-2-desc">Figure 2: Scenario comparison (low, base, high and stress). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</desc>
    <text x="24" y="80" font-size="10" fill="var(--text)" font-family="inherit">Low 88</text><rect x="140" y="68" width="150" height="18" rx="4" fill="var(--accent)" opacity="0.35"/><text x="298" y="82" font-size="10" fill="var(--muted)" font-family="inherit">88 index points</text>
    <text x="24" y="124" font-size="10" fill="var(--text)" font-family="inherit">Base 100</text><rect x="140" y="112" width="176" height="18" rx="4" fill="var(--accent)" opacity="0.50"/><text x="324" y="126" font-size="10" fill="var(--muted)" font-family="inherit">100 index points</text>
    <text x="24" y="168" font-size="10" fill="var(--text)" font-family="inherit">High 112</text><rect x="140" y="156" width="200" height="18" rx="4" fill="var(--accent)" opacity="0.65"/><text x="348" y="170" font-size="10" fill="var(--muted)" font-family="inherit">112 index points</text>
    <text x="24" y="212" font-size="10" fill="var(--text)" font-family="inherit">Stress 71</text><rect x="140" y="200" width="124" height="18" rx="4" fill="var(--accent)" opacity="0.80"/><text x="272" y="214" font-size="10" fill="var(--muted)" font-family="inherit">71 index points</text>
    <text x="230" y="258" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: base, deviation, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison (low, base, high and stress), comparing relative changes under alternative assumptions. Unit: index points; sample: teaching example; source: article example and registered source list; values are teaching assumptions, not official statistics.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-075-en-3-title res-075-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-075-en-3-title">Alternative-Data Provenance, Entity Linking and Survivorship Bias Figure 3</title>
    <desc id="res-075-en-3-desc">Figure 3: Numeric review of the teaching example (four scenarios). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</desc>
    <line x1="34" y1="218" x2="426" y2="218" stroke="var(--border)" stroke-width="1"/><rect x="58" y="133" width="52" height="85" rx="4" fill="var(--accent)" opacity="0.55"/><text x="84" y="126" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">88</text><text x="84" y="238" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Low 88</text><rect x="150" y="121" width="52" height="97" rx="4" fill="var(--accent)" opacity="0.65"/><text x="176" y="114" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text><text x="176" y="238" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Base 100</text><rect x="242" y="109" width="52" height="109" rx="4" fill="var(--accent)" opacity="0.75"/><text x="268" y="102" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">112</text><text x="268" y="238" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">High 112</text><rect x="334" y="149" width="52" height="69" rx="4" fill="var(--accent)" opacity="0.85"/><text x="360" y="142" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">71</text><text x="360" y="238" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Stress 71</text><text x="230" y="266" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Check order: definition → unit → scenario → source</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (four scenarios), checking base, gaps and percentages. Unit: index points; sample: teaching example; source: article example and registered source list; values are teaching assumptions, not official statistics.</figcaption>
</figure>

## Exercises

1. **Concept check.** Define Alternative Data and Entity Linking in two sentences each and explain why the article adds Survivorship Bias as a boundary condition.
2. **Mechanism chain.** Write the chain from condition to outcome through Alternative Data, Entity Linking and Survivorship Bias in four steps, and add one falsification condition that would break the chain.
3. **Numeric recomputation (high case).** The teaching example gives base 100, low 88, high 112 and stress 71 (unit: index points). Compute the high-minus-base gap and percentage change to one decimal place, and explain whether it can be called measured growth.
4. **Numeric recomputation (stress case).** Compute the gap and ratio between stress 71 and low 88 to two decimals, then compute the stress percentage change versus base to one decimal place.
5. **Role of a source.** What role does source [1], Seasonal adjustment, play in this article? Can it alone establish every causal or historical judgement?
6. **Figure check.** Compare 88, 100, 112 and 71 in figures 2 and 3, state their evidence type and correct the claim that the stress scenario is a forecast.
7. **Definition checklist.** Which four pieces of measurement information are needed to audit any key number here? State one evidence limitation made explicit in the article.
8. **Alternative explanations.** For Entity Linking, list two alternative explanations that could remove or reverse the apparent relation, and give one testable implication for each.
9. **Paired reading.** When reading this article beside RES-001, if one uses nominal values and the other real values, what conversion is required before comparison, and why is direct comparison misleading?
10. **Transport boundary.** Before moving the conclusion on Survivorship Bias to another institutional setting, which three conditions should be checked? Rewrite the original claim as one conditional hypothesis.
11. **Review workflow.** Design a minimal four-step workflow from primary material to figures and tables for this article, and identify the step where a teaching example is most easily mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** Alternative Data sets object and definition, Entity Linking links conditions to outcomes and Survivorship Bias limits the domain; they are not interchangeable (4 points). **Scoring guide:** complete points, separating source facts from teaching assumptions. **Common mistake:** treating the teaching example as measured data or ignoring definitions and boundaries.
2. **Model answer:** a condition changes through Entity Linking, altering incentives, prices or information, producing a directional outcome bounded by Survivorship Bias; the falsifier should name which link can fail (5 points). **Scoring guide:** complete points, separating source facts from teaching assumptions. **Common mistake:** treating the teaching example as measured data or ignoring definitions and boundaries.
3. **Model answer:** gap 112 − 100 = 12 index points; percentage (12 ÷ 100) × 100% = 12.0%. This is a teaching assumption, not measured growth (4 points). **Scoring guide:** complete points, separating source facts from teaching assumptions. **Common mistake:** treating the teaching example as measured data or ignoring definitions and boundaries.
4. **Model answer:** gap 71 − 88 = -17 index points; ratio 71 ÷ 88 ≈ 0.81; percentage versus base (71 − 100) ÷ 100 × 100% = -29.0% (4 points). **Scoring guide:** complete points, separating source facts from teaching assumptions. **Common mistake:** treating the teaching example as measured data or ignoring definitions and boundaries.
5. **Model answer:** source [1] is used to check definitions, measurement conventions or institutional background; it cannot alone prove every causal or historical claim, which needs primary data, counterfactuals and cross-sources (4 points). **Scoring guide:** complete points, separating source facts from teaching assumptions. **Common mistake:** treating the teaching example as measured data or ignoring definitions and boundaries.
6. **Model answer:** the numbers in figures 2 and 3 are one set of teaching assumptions in index points, not official statistics or forecasts; describe them as stress-scenario teaching assumptions with unit and base (4 points). **Scoring guide:** complete points, separating source facts from teaching assumptions. **Common mistake:** treating the teaching example as measured data or ignoring definitions and boundaries.
7. **Model answer:** unit (index points), denominator or base (100), time range and frequency, and coverage; the article explicitly limits the numbers to a teaching assumption (5 points). **Scoring guide:** complete points, separating source facts from teaching assumptions. **Common mistake:** treating the teaching example as measured data or ignoring definitions and boundaries.
8. **Model answer:** alternatives include definition change, sample selection or reverse causation; each needs a testable implication such as differences shrinking after harmonising definitions or becoming unstable under an external shock (4 points). **Scoring guide:** complete points, separating source facts from teaching assumptions. **Common mistake:** treating the teaching example as measured data or ignoring definitions and boundaries.
9. **Model answer:** convert nominal values into real values with the same price index or a common base period, and name the index and base; direct comparison mistakes price changes for quantity differences (4 points). **Scoring guide:** complete points, separating source facts from teaching assumptions. **Common mistake:** treating the teaching example as measured data or ignoring definitions and boundaries.
10. **Model answer:** check information availability, comparability of incentives and constraints, and legal or institutional enforcement, then rewrite as “under … conditions, it may …” (4 points). **Scoring guide:** complete points, separating source facts from teaching assumptions. **Common mistake:** treating the teaching example as measured data or ignoring definitions and boundaries.
11. **Model answer:** minimal workflow: source and claim → definition, unit and denominator → recompute four scenarios → compare captions and source table → record versions; captions and body labels are most error-prone (5 points). **Scoring guide:** complete points, separating source facts from teaching assumptions. **Common mistake:** treating the teaching example as measured data or ignoring definitions and boundaries.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] Seasonal adjustment（Office for National Statistics (UK)） | Used to check the definition, convention or institutional background for claim 1; not an endorsement of every conclusion in the article. |
| [2] The Office for National Statistics' Revisions Policy and Correction of Errors Policy（Office for National Statistics (UK)） | Used to check the definition, convention or institutional background for claim 2; not an endorsement of every conclusion in the article. |
| [3] Benchmarking and related techniques (Statistics Canada Quality Guidelines, Catalogue 12-539-X)（Statistics Canada） | Used to check the definition, convention or institutional background for claim 3; not an endorsement of every conclusion in the article. |
| [4] Engineering Statistics Handbook（NIST） | Used to check the definition, convention or institutional background for claim 4; not an endorsement of every conclusion in the article. |
| [5] Dissemination Standards Bulletin Board: Special Data Dissemination Standard, introduction（International Monetary Fund） | Used to check the definition, convention or institutional background for claim 5; not an endorsement of every conclusion in the article. |

The sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

The documentary photograph below supplements the objects, institutions or historical background discussed here; all photographs come from open licences that allow commercial reuse and adaptation, and they support explanation without replacing the text or data figures.

<div data-photo="PH-RES-027-01"></div>

## Sources

1. Office for National Statistics. *Seasonal adjustment*. Office for National Statistics (UK). <https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/seasonaladjustment> (accessed 2026-12-22)
2. Office for National Statistics. *The Office for National Statistics' Revisions Policy and Correction of Errors Policy*. Office for National Statistics (UK). <https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/revisions/guidetostatisticalrevisions> (accessed 2026-12-22)
3. Statistics Canada. *Benchmarking and related techniques (Statistics Canada Quality Guidelines, Catalogue 12-539-X)*. Statistics Canada. <https://www150.statcan.gc.ca/n1/pub/12-539-x/2009001/benchmarking-etalonnage-eng.htm> (accessed 2026-12-22)
4. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/> (accessed 2026-12-22)
5. International Monetary Fund. *Dissemination Standards Bulletin Board: Special Data Dissemination Standard, introduction*. International Monetary Fund. <https://dsbb.imf.org/sdds/introduction> (accessed 2026-12-22)
