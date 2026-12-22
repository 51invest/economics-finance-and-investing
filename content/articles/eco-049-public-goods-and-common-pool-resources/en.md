---
lang: en
title: 'Public Goods and Common-Pool Resources: Why Voluntary Provision Fails'
slug: public-goods-and-common-pool-resources
summary: >-
  Public goods are non-excludable and non-rival; common-pool resources are rival
  but hard to exclude. Both make free riding and overuse the default. This
  article puts the Samuelson condition, the voluntary-provision gap and
  common-pool quotas into one account, and shows which part government, clubs
  and community rules can each solve.
---


## Definition

A **public good** is non-excludable and non-rival: one person's consumption does not stop another's, and non-payers cannot easily be excluded[1]. A **common-pool resource** is rival but hard to exclude: one boat's catch reduces what others can catch, yet access is difficult to deny[2]. A **club good** is excludable but non-rival up to capacity, such as a toll road or a membership database.

The four categories are often conflated. Excludability asks whether a provider can charge and exclude non-payers; rivalry asks whether one person's use leaves less for others. Crossing the two dimensions yields private goods, club goods, public goods and common-pool resources. A public good is not simply something the government produces, and a common-pool resource is not a public good.

## Intuition

Four households share a flood wall. Once the wall is built, no household can be excluded, and protecting one more household does not reduce protection for the other three. That is non-excludability plus non-rivalry.

Now ask each household to pay voluntarily. Each reasons: if the others pay, I can enjoy the wall anyway; if the others do not, my contribution alone will not build it. Waiting for others becomes the rational move, so nobody pays and the wall is not built. The problem is not that the households do not want the wall; it is that the benefit cannot be captured by the payer. A fishery reverses the sign: access is hard to deny, but each extra tonne caught leaves fewer fish for others. First-come, first-served becomes the default until the stock collapses.

## Formal expression

Let `MB_i(G)` be household `i`'s marginal benefit from public-good quantity `G`, and let `MC(G)` be the marginal cost. The Samuelson condition requires the sum of all beneficiaries' marginal benefits to equal marginal cost:

`Σ MB_i(G) = MC(G)`

If the summed marginal benefit exceeds marginal cost, more of the public good is efficient[1]. Under voluntary provision, each household decides using only its own `MB_i` and ignores others' benefits. If each expects the others to free ride, the Nash equilibrium can sit at `G = 0` or far below the Samuelson level. The voluntary-provision gap is:

`Gap = G* − G_voluntary`

For a common-pool resource, the relevant variable is extraction, not provision. Let regeneration be `R` and total harvest `H`; sustainability requires approximately `H ≤ R`. When each user maximizes short-run pay-off, `H` overshoots `R`, the stock falls, and the arithmetic version of the tragedy of the commons appears[2].

## When it applies

The Samuelson condition and the provision gap have explicit premises:

1. **Marginal benefits can be summed.** If beneficiaries are unknown or benefits cannot be monetized, `Σ MB_i` is only an approximation.
2. **Non-excludability holds.** If technology or institutions can exclude non-payers, a club charge may dominate general taxation.
3. **Non-rivalry holds.** If use causes congestion, the good becomes a club good or common-pool resource and needs a capacity rule.
4. **Government provision has costs.** Taxation, administration and rent-seeking consume part of the surplus. Public provision does not mean central-government production of every public good.
5. **Common-pool rules must be enforceable.** Quotas, property rights and community rules all need monitoring, punishment and exit rules[3][4].

## Example and calculation

Four households have marginal benefits of 80, 60, 40 and 20 yuan per year for a flood wall (teaching assumptions); marginal cost is 120 yuan per year. The summed benefit is 200 yuan, above 120, so the Samuelson condition says build it.

Under voluntary provision, each household still faces the full 120 yuan cost. The household with 80 yuan benefit will not carry it alone, and the one with 20 yuan benefit will not either. If all four promise, a free rider can still enjoy the wall; the equilibrium easily falls to nobody paying. The 80 yuan net surplus between the 200 yuan total benefit and the 120 yuan cost is the efficiency space that collective action fails to capture automatically.

For the fishery, let regeneration be `R = 100` tonnes per year. Ten users catch 12 tonnes each, so `H = 120` tonnes, 20 tonnes above regeneration. A quota of 10 tonnes per user brings total harvest back to 100 tonnes, but the quota must be monitored at the boat level and backed by a credible penalty. Without monitoring and enforcement, the quota is only a number on paper. All figures are teaching assumptions, not observed fishery data.

## Institutional comparison

There is no single correct institution for public goods and common-pool resources. Four common arrangements have different boundaries:

| Institution | Who pays | What it solves | Typical failure |
| --- | --- | --- | --- |
| General taxation | Taxpayers share by tax rules | Non-excludable, non-rival public goods | Weak preference revelation, spending waste |
| Club charging | Users share via membership fees | Excludable, non-rival up to capacity | High exclusion cost, congestion |
| Community rules | Members share by agreed contributions | Small common-pool resources with clear boundaries | Monitoring breaks down at scale |
| Property and markets | Owners pay or trade | Resources that can be demarcated and traded | High demarcation cost, residual externalities |

General taxation suits defence and basic research, where beneficiaries cannot be excluded, but a tax cannot reveal each household's true marginal benefit; budget size is easily driven by political visibility rather than measured benefit. Club charging suits toll roads and databases once exclusion technology is reliable; the fee recovers fixed cost, but as traffic approaches capacity, non-rivalry disappears and the membership fee must give way to congestion pricing. Community rules suit small fisheries and irrigation systems when members know one another, monitoring is cheap and penalties are credible; once membership grows and outsiders enter, monitoring and enforcement costs rise and the rule decays into first-come, first-served. Property and markets suit demarcated water bodies and forests, but demarcation itself costs money and may exclude poor users.

The table does not rank institutions from best to worst. It says: first establish excludability, rivalry and monitoring cost, then choose the institution. Institutional mismatch is more common than the vague question of whether government should be larger or smaller.

## Figures

<figure>
<svg role="img" aria-labelledby="fig-public-goods-and-common-pool-resources-1-title fig-public-goods-and-common-pool-resources-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-public-goods-and-common-pool-resources-1-title">The free-rider chain in public-good provision</title>
<desc id="fig-public-goods-and-common-pool-resources-1-desc">Five-step chain: non-excludability, no charging, free riding, insufficient voluntary contribution, provision gap.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Where public-good provision breaks</text>
<text x="24" y="54" font-size="11" text-anchor="start">Non-excludability prevents chargin</text>
<text x="24" y="68" font-size="11" text-anchor="start">g; free riding drives voluntary co</text>
<text x="24" y="82" font-size="11" text-anchor="start">ntributions to zero.</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">Non-excludable</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">Cannot exclude</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">No charge</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">Revenue = 0</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">Free ride</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">Wait for others</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">Voluntary pay</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">40 yuan</text>
<rect x="502" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="557" y="140" font-size="12" text-anchor="middle">Gap</text>
<text x="557" y="184" font-size="12" text-anchor="middle" font-weight="700">60 yuan</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="491" y1="160" x2="501" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">Teaching assumptions; unit: yuan per year.</text>
</g>
</svg>
<figcaption>Figure 1: the free-rider chain in public-good provision; teaching assumptions, unit: yuan per year.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-public-goods-and-common-pool-resources-2-title fig-public-goods-and-common-pool-resources-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-public-goods-and-common-pool-resources-2-title">Four households' benefits and the public-good cost</title>
<desc id="fig-public-goods-and-common-pool-resources-2-desc">Household benefits are 80, 60, 40 and 20 yuan; total 200 yuan; cost 120 yuan.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Summed benefits clear cost, voluntary supply</text>
<text x="24" y="49" font-size="16" text-anchor="start">does not</text>
<text x="24" y="54" font-size="11" text-anchor="start">Total benefit is 200 yuan against </text>
<text x="24" y="68" font-size="11" text-anchor="start">120 yuan cost; every single househ</text>
<text x="24" y="82" font-size="11" text-anchor="start">old benefit is below cost.</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">Household 1</text>
<rect x="178" y="78" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">80 yuan</text>
<text x="20" y="145" font-size="12">Household 2</text>
<rect x="178" y="126" width="270" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">60 yuan</text>
<text x="20" y="193" font-size="12">Household 3</text>
<rect x="178" y="174" width="180" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="191" font-size="12" font-weight="700">40 yuan</text>
<text x="20" y="241" font-size="12">Household 4</text>
<rect x="178" y="222" width="90" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="239" font-size="12" font-weight="700">20 yuan</text>
<text x="24" y="292" font-size="11" text-anchor="start">Teaching assumptions; unit: yuan per year.</text>
</g>
</svg>
<figcaption>Figure 2: worked example of four households' benefits and public-good cost; teaching assumptions, unit: yuan per year.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-public-goods-and-common-pool-resources-3-title fig-public-goods-and-common-pool-resources-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-public-goods-and-common-pool-resources-3-title">Excludability-rivalry matrix for four good types</title>
<desc id="fig-public-goods-and-common-pool-resources-3-desc">Two-dimensional matrix: excludable and rival is private; excludable and non-rival is club; non-excludable and rival is common-pool; non-excludable and non-rival is public.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Excludability and rivalry separate four good</text>
<text x="24" y="49" font-size="16" text-anchor="start">types</text>
<text x="24" y="54" font-size="11" text-anchor="start">Horizontal axis: excludability; ve</text>
<text x="24" y="68" font-size="11" text-anchor="start">rtical axis: rivalry. The four cel</text>
<text x="24" y="82" font-size="11" text-anchor="start">ls are private, club, common-pool </text>
<text x="24" y="96" font-size="11" text-anchor="start">and public goods.</text>
<text x="40" y="68" font-size="11">Non-rival</text>
<text x="40" y="286" font-size="11">Rival</text>
<text x="110" y="314" font-size="11" text-anchor="middle">Hard to exclude</text>
<text x="500" y="314" font-size="11" text-anchor="middle">Excludable</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">Public good</text>
<text x="108" y="130" font-size="11" text-anchor="start">Non-excludable, non-rival;</text>
<text x="108" y="144" font-size="11" text-anchor="start">free riding</text>
<text x="108" y="170" font-size="11" font-weight="700">Streetlight, flood wall</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">Club good</text>
<text x="350" y="130" font-size="11" text-anchor="start">Excludable, non-rival;</text>
<text x="350" y="144" font-size="11" text-anchor="start">membership fee</text>
<text x="350" y="170" font-size="11" font-weight="700">Toll road, database</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">Common pool</text>
<text x="108" y="244" font-size="11" text-anchor="start">Hard to exclude, rival;</text>
<text x="108" y="258" font-size="11" text-anchor="start">overuse</text>
<text x="108" y="284" font-size="11" font-weight="700">Fishery, groundwater</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">Private good</text>
<text x="350" y="244" font-size="11" text-anchor="start">Excludable, rival; price</text>
<text x="350" y="258" font-size="11" text-anchor="start">allocation</text>
<text x="350" y="284" font-size="11" font-weight="700">Apple, car</text>
</g>
</svg>
<figcaption>Figure 3: excludability-rivalry matrix for four good types; classification diagram, no statistical data.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-public-goods-and-common-pool-resources-4-title fig-public-goods-and-common-pool-resources-4-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-public-goods-and-common-pool-resources-4-title">Enforceability boundary for a common-pool quota</title>
<desc id="fig-public-goods-and-common-pool-resources-4-desc">Three-zone decision diagram: monitoring cost below 10% supports community rules, 10% to 30% requires joint monitoring, above 30% requires state enforcement.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">When a quota becomes a rule rather than a</text>
<text x="24" y="49" font-size="16" text-anchor="start">number</text>
<text x="24" y="54" font-size="11" text-anchor="start">Three zones by monitoring cost: lo</text>
<text x="24" y="68" font-size="11" text-anchor="start">w cost permits community rules; me</text>
<text x="24" y="82" font-size="11" text-anchor="start">dium cost requires joint monitorin</text>
<text x="24" y="96" font-size="11" text-anchor="start">g; high cost requires state enforc</text>
<text x="24" y="110" font-size="11" text-anchor="start">ement.</text>
<line x1="40" y1="190" x2="600" y2="190" stroke="currentColor" stroke-width="1.2" opacity=".55"/>
<rect x="40" y="160" width="186.66666666666666" height="60" fill="currentColor" opacity="0.06" stroke="currentColor" stroke-width="1"/>
<text x="133.33333333333331" y="182" font-size="12" text-anchor="middle">Community</text>
<text x="133.33333333333331" y="206" font-size="10" text-anchor="middle">Clear boundary, few</text>
<text x="133.33333333333331" y="219" font-size="10" text-anchor="middle">members</text>
<rect x="226.66666666666666" y="160" width="186.66666666666666" height="60" fill="currentColor" opacity="0.1" stroke="currentColor" stroke-width="1"/>
<text x="320" y="182" font-size="12" text-anchor="middle">Joint monitor</text>
<text x="320" y="206" font-size="10" text-anchor="middle">Record by</text>
<text x="320" y="219" font-size="10" text-anchor="middle">boat/household</text>
<rect x="413.3333333333333" y="160" width="186.66666666666666" height="60" fill="currentColor" opacity="0.14" stroke="currentColor" stroke-width="1"/>
<text x="506.66666666666663" y="182" font-size="12" text-anchor="middle">State enforce</text>
<text x="506.66666666666663" y="206" font-size="10" text-anchor="middle">Cross-jurisdiction,</text>
<text x="506.66666666666663" y="219" font-size="10" text-anchor="middle">many exiters</text>
<line x1="226.66666666666666" y1="148" x2="226.66666666666666" y2="232" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="226.66666666666666" y="252" font-size="11" text-anchor="middle">10%</text>
<line x1="413.3333333333333" y1="148" x2="413.3333333333333" y2="232" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="413.3333333333333" y="252" font-size="11" text-anchor="middle">30%</text>
<text x="24" y="286" font-size="11" text-anchor="start">The 10%/30% thresholds are teaching assumptions, not</text>
<text x="24" y="300" font-size="11" text-anchor="start">measurements.</text>
</g>
</svg>
<figcaption>Figure 4: enforceability boundary for a common-pool quota; 10%/30% monitoring-cost thresholds are teaching assumptions.</figcaption>
</figure>

The four figures answer four questions: where public-good provision breaks at free riding; how four households' benefits exceed cost while voluntary supply still falls short; how excludability and rivalry separate the four good types; and when a quota becomes an enforceable rule rather than a paper number. All numbers are teaching assumptions.

## Failure modes

Even a well-chosen institution can fail in execution. Four failure modes recur:

**Preference mismatch under government provision.** Household marginal benefits are hard to measure one by one, so budgets follow political visibility rather than measured benefit. The result can be a low-use landmark project funded while maintenance is cut.

**Club exclusion and congestion.** A toll road uses price to exclude non-payers, but as traffic approaches capacity, non-rivalry disappears. If the membership fee is not converted into a congestion charge, the road jams.

**The scale limit of community rules.** A small fishery can sustain a quota through peer monitoring; with hundreds of members and outside boats, monitoring and punishment costs rise, and the rule decays into whoever catches first.

**The exclusion effect of property rights.** Dividing a common-pool resource into private parcels can strengthen investment and stewardship, but it can also exclude low-income users who depend on the resource. Higher efficiency is not the same as acceptable distribution.

These failures are not proof that government always fails or markets always fail. They show that institutional comparison must weigh efficiency, distribution and monitoring cost together, not just the ownership label.

## Common mistakes

**Mistake 1: a public good is whatever government provides.** Public goods are defined by excludability and rivalry. Governments also produce private goods; communities, clubs and charities can provide public goods.

**Mistake 2: a common-pool resource is a public good.** Common-pool resources are rival: one user leaves less for another. Treating a fishery as a public good understates overfishing; treating a public good as a common-pool resource imposes a quota where none is needed.

**Mistake 3: voluntary provision always fails.** Small groups, strong reciprocity and monitorable community rules can solve part of the common-pool problem. Ostrom's cases document such successes, but they depend on boundaries, rules, monitoring and graduated sanctions, not on good intentions alone[4].

## Exercises

1. Classification: place a streetlight, a toll highway, a deep-sea fishery and an apple into private, club, public and common-pool categories; state excludability and rivalry for each.
2. Calculation: four households have marginal benefits 90, 70, 50 and 30, and marginal cost is 150. Reproduce the summed benefit, test the Samuelson condition and state the net surplus.
3. Calculation: if only the 90-benefit household is willing to pay the full 150 in the previous question, what is the net surplus? Why do the other three refuse to share?
4. Boundary: under what conditions does a public good become a club good? Give a congestion or capacity example.
5. Comparison: public-good under-provision and common-pool overuse lack, respectively, willingness to pay or extraction constraints. Explain each in one sentence.
6. Rule design: write a quota rule for a fishery with ten users that includes monitoring, penalties for overharvest and a rule-adjustment mechanism.
7. Reading: use the excludability-rivalry matrix to classify a resource you know, identify the category it is most often mistaken for, and state the policy error that mistake creates.
8. **Mechanism chain.** Write the transmission from "Public goods and common-pool resources" to "Voluntary provision and collective action" in three steps and name the step most dependent on an unstated assumption.
9. **Figure reading.** Examine Figure 1, "The free-rider chain in public-good provision": explain in your own words what the two compared items or variables mean, and identify the detail most likely to be misread as causation.
10. **Source check.** Return to source [1], Principles of Economics 3e, 13.3 Public Goods, and locate one checkable fact about "Public goods and common-pool resources" used in "Public Goods and Common-Pool Resources: Why Voluntary Provision Fails". Record its publication date and definition; if the figure were later revised, identify which conclusion in the article would need rewriting.
11. **Source check (advanced).** In "Public Goods and Common-Pool Resources: Why Voluntary Provision Fails", which claim does registered core source [1] ("Principles of Economics 3e, 13.3 Public Goods") support? State the claim and give two checks for the source's currency and definition.
12. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite ECO-010; depth ECO-038; application ECO-045; neighbour ECO-030. Using the core concepts of "Public Goods and Common-Pool Resources: Why Voluntary Provision Fails", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**11.** Reference answer: source [1] is OpenStax, "Principles of Economics 3e, 13.3 Public Goods" (https://openstax.org/books/principles-economics-3e/pages/13-3-public-goods, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**12.** Reference answer: Prerequisite ECO-010; depth ECO-038; application ECO-045; neighbour ECO-030. In light of the article's core idea: A public good is non-excludable and non-rival: one person's consumption does not stop another's, and non-payers cannot easily be excluded[1].  Also state the boundary or counterexample: The Samuelson condition and the provision gap have explicit premises: The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Related

Prerequisite ECO-010; depth ECO-038; application ECO-045; neighbour ECO-030.

- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-049-01"></div>

<div data-photo="PH-ECO-049-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Supports the definitions of non-excludability, non-rivalry and free riding for public goods. |
| [2] OpenStax | Supports the basic mechanism of externalities, overuse of common-pool resources and market failure. |
| [3] OpenStax | Supports the conditions under which quotas, property rights and price tools work in environmental resource governance. |
| [4] World Bank | Supports how collective action, governance rules and enforcement capacity shape public-resource outcomes. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Access to electricity, rural (% of rural population)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “140000:COLLECTIVE CONSUMPTION EXPENDITURE BY GOVERNMENT” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “1400000:COLLECTIVE CONSUMPTION EXPENDITURE BY GOVERNMENT” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “HOI: Science Proficiency Level 2, Public schools” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “HOI: Science Proficiency Level 3, Public schools” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Renewable internal freshwater resources, total (billion cubic meters)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 13.3 Public Goods*. OpenStax, accessed 2026-10-30. <https://openstax.org/books/principles-economics-3e/pages/13-3-public-goods>
2. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 12.1 The Economics of Pollution*. OpenStax, accessed 2026-10-30. <https://openstax.org/books/principles-economics-3e/pages/12-1-the-economics-of-pollution>
3. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 12.3 Market-Oriented Environmental Tools*. OpenStax, accessed 2026-10-30. <https://openstax.org/books/principles-economics-3e/pages/12-3-market-oriented-environmental-tools>
4. World Bank, *World Development Report 2017: Governance and the Law*. World Bank, accessed 2026-11-21. <https://www.worldbank.org/en/publication/wdr2017>
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/> (accessed 2026-11-25)
7. World Bank. *Access to electricity, rural (% of rural population) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/EG.ELC.ACCS.RU.ZS> (accessed 2026-12-19)
8. World Bank. *140000:COLLECTIVE CONSUMPTION EXPENDITURE BY GOVERNMENT — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/140000> (accessed 2026-12-19)
9. World Bank. *1400000:COLLECTIVE CONSUMPTION EXPENDITURE BY GOVERNMENT — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1400000> (accessed 2026-12-19)
10. World Bank. *HOI: Science Proficiency Level 2, Public schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.hoi.Scie.pl_2.pub> (accessed 2026-12-19)
11. World Bank. *HOI: Science Proficiency Level 3, Public schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.hoi.Scie.pl_3.pub> (accessed 2026-12-19)
12. World Bank. *Renewable internal freshwater resources, total (billion cubic meters) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ER.H2O.INTR.K3> (accessed 2026-12-19)
