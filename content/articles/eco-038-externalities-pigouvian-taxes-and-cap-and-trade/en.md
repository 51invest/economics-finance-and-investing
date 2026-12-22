---
lang: en
title: "Externalities, Pigouvian Taxes and Cap-and-Trade: When Price Tools Work"
slug: externalities-pigouvian-taxes-and-cap-and-trade
summary: "Externalities let private cost omit social cost. A Pigouvian tax puts a price on the damage and feeds it back into decisions, while cap-and-trade fixes the quantity of emissions and lets the permit price adjust. Both can correct overproduction, but price certainty and quantity certainty cannot both be guaranteed; damage measurement, leakage and transaction cost decide when they work."
---

> By the end of this article, you can use marginal external damage to set a starting Pigouvian tax, compare a tax with tradable permits under uncertainty, and judge when putting a price on pollution fails.

## Definition

An **externality** is a cost or benefit imposed on a third party that is not settled through a price. A negative externality makes private marginal cost lower than social marginal cost, so the market produces too much [1]. A **Pigouvian tax** is a corrective tax per unit of external damage that makes private cost include social cost. **Cap-and-trade** sets an emissions ceiling and lets regulated entities trade permits; the price is set by scarcity rather than by a tax authority [2].

This article uses “price tools” for two families: a tax that prices damage directly, and a permit system that prices emissions indirectly through a quantity limit. Neither is merely “making firms pay”. Both change the marginal decision: how much social cost does one more unit of output carry?

## Intuition

A factory emits 100,000 tonnes of carbon dioxide a year. Each tonne causes 40 yuan of damage, but the emission itself is free. The factory sees fuel, equipment and labour, not the 4 million yuan of external damage, so output and emissions exceed the social optimum.

If the government taxes each tonne at 40 yuan, every extra tonne costs the factory 40 yuan. It can reduce emissions, change the process, or keep emitting and pay. Whenever abatement costs less than 40 yuan, abatement is cheaper than the tax; above 40 yuan, paying is cheaper. The tax turns “what society would pay to avoid one tonne” into a marginal price for the firm.

Cap-and-trade takes another route: the government issues permits for 60,000 tonnes, and the factory cannot emit more. Firms with cheap abatement cut first; firms with expensive abatement buy permits. The permit price ends up near the cost of the last tonne abated [2]. A tax fixes the price and lets quantity respond; a cap fixes quantity and lets the market discover the price.

## Formal expression

Let private marginal cost be `MPC`, marginal external damage `MEC`, and social marginal cost:

`MSC = MPC + MEC`

Without correction, the firm sets `MPC = price`, so output is above the social optimum where `MSC = price`. A Pigouvian tax `t` starts at marginal external damage at the target quantity:

`t* = MEC(Q*)`

If marginal damage rises with emissions, `t*` is not a constant; a fixed tax is only approximately optimal in a target range. Cap-and-trade fixes `Q` at `Q_cap`, and the permit price `p` in a competitive market approaches marginal abatement cost:

`p ≈ MAC(Q_cap)`

where `MAC` is marginal abatement cost. Tax revenue is `t × Q`; auction revenue is `p × Q_cap`. If permits are given away free, the revenue goes to permit holders rather than the government, but the quantity constraint remains.

Under uncertainty there is a key difference: if marginal damage is steeper than marginal abatement cost, a quantity instrument is closer to the optimum; if marginal abatement cost is steeper, a price instrument is closer. This is why price and quantity tools are not interchangeable, and why the practical argument is often “estimate damage first” versus “estimate cost first”.

The damage estimate itself is not a single number. EPA's social-cost work shows that estimates depend on the discount rate, the damage function and the emissions scenario [3].

## When it applies

1. **Damage can be measured per unit.** A Pigouvian tax needs an estimate of marginal damage per tonne. If damage is threshold-based or highly non-linear, a fixed tax can miss badly.
2. **Marginal damage is relatively stable.** Firms respond to the tax; if damage varies sharply by location, time or exposed population, one uniform rate misallocates abatement.
3. **Emission points can be defined and measured.** Point sources fit taxes or permits. Non-point sources such as farm runoff or traffic congestion may have monitoring and enforcement costs above the benefit.
4. **Leakage is contained.** If dirty production moves to an unregulated region, global emissions may not fall; border adjustment, coverage and cross-border agreements determine whether total damage falls.
5. **Transaction cost does not eat the saving.** Permit markets need registries, monitoring, penalties and secondary trading. With few participants, market power can distort the permit price.
6. **Revenue use is stated.** Tax or auction revenue can cut other distorting taxes, be rebated, or fund abatement. The use changes distribution, not the marginal abatement incentive.

## Worked example

A plant emits 100,000 tonnes of carbon dioxide a year, and marginal external damage is 40 yuan per tonne. Abatement options are shown below (teaching assumptions):

| Abatement (10,000 tonnes) | Marginal abatement cost (yuan/tonne) | Cumulative abatement cost (10,000 yuan) |
| ---: | ---: | ---: |
| 0–2 | 20 | 40 |
| 2–4 | 40 | 80 |
| 4–6 | 60 | 120 |
| 6–8 | 90 | 180 |

With no policy, emissions are 100,000 tonnes, external damage is `40 × 100,000 = 4 million yuan`, and abatement cost is zero.

With a 40 yuan Pigouvian tax, the factory abates the first 40,000 tonnes: the first 20,000 cost 20 yuan, below the tax; the next 20,000 cost 40 yuan, equal to the tax; further abatement costs 60 yuan, above the tax, so the factory pays instead. Emissions fall to 60,000 tonnes. Tax paid is `40 × 60,000 = 2.4 million yuan`; abatement cost is `20 × 20,000 + 40 × 20,000 = 1.2 million yuan`. Social cost is abatement plus external damage: `1.2 + 40 × 60,000 = 3.6 million yuan`, below the 4 million yuan without policy.

A cap of 60,000 tonnes puts marginal abatement cost at 40 yuan, so the permit price is about 40 yuan; abatement and social cost match the 40 yuan tax. If the cap is tightened to 40,000 tonnes, the last 20,000 tonnes cost 60 yuan to abate and the permit price rises to 60 yuan. Abatement cost becomes `400,000 + 800,000 + 1.2 million = 2.4 million yuan`; external damage is `40 × 40,000 = 1.6 million yuan`; social cost is 4 million yuan. The cap is too tight: marginal abatement cost exceeds marginal damage, and society pays more than the last tonnes are worth.

Conversely, if actual marginal damage is 60 yuan rather than 40, the 40 yuan tax abates too little, while a 40,000 tonne cap is close to optimal. Which instrument is closer depends on the true damage and cost curves, not on the label.

These are teaching assumptions, not real firm or carbon-market data.

## Figures

<figure>
  <svg role="img" aria-labelledby="fig-ext-mech-title fig-ext-mech-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-ext-mech-title">The mechanism from omitted external cost to policy correction</title>
    <desc id="fig-ext-mech-desc">The factory emits 100,000 tonnes and each tonne causes 40 yuan of external damage, so the private accounts omit 4 million yuan. A 40 yuan tax or a 60,000 tonne cap puts marginal damage back into the decision and cuts emissions to 60,000 tonnes. Teaching diagram, not real firm data.</desc>
    <rect x="16" y="52" width="124" height="96" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="30" y="76" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">Emissions 100k t</text>
    <text x="30" y="98" font-size="10" fill="var(--muted)" font-family="inherit">Fuel, equipment, labour</text>
    <text x="30" y="118" font-size="10" fill="var(--muted)" font-family="inherit">Private cost misses damage</text>
    <rect x="168" y="52" width="124" height="96" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="182" y="76" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">Damage CNY 4m</text>
    <text x="182" y="98" font-size="10" fill="var(--muted)" font-family="inherit">CNY 40/t × 100k t</text>
    <text x="182" y="118" font-size="10" fill="var(--muted)" font-family="inherit">Third parties bear it</text>
    <rect x="320" y="52" width="124" height="96" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="334" y="76" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">Output too high</text>
    <text x="334" y="98" font-size="10" fill="var(--muted)" font-family="inherit">Social cost &gt; private cost</text>
    <text x="334" y="118" font-size="10" fill="var(--muted)" font-family="inherit">Market is not optimal</text>
    <line x1="140" y1="100" x2="168" y2="100" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="292" y1="100" x2="320" y2="100" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="16" y="182" width="428" height="52" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="30" y="204" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">Correction: CNY 40/t tax, or a 60k tonne cap</text>
    <text x="30" y="224" font-size="10" fill="var(--muted)" font-family="inherit">Each extra tonne now costs CNY 40 or one permit</text>
    <rect x="16" y="250" width="428" height="36" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="30" y="273" font-size="10.5" fill="var(--accent)" font-family="inherit">Result: 60k t; abatement CNY 1.2m + damage CNY 2.4m = social cost CNY 3.6m</text>
  </svg>
  <figcaption>Figure 1: the externality chain. Private accounts omit CNY 4m of damage; a tax or cap puts marginal damage back into the decision and cuts emissions from 100k to 60k tonnes. Teaching numbers.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-ext-mac-title fig-ext-mac-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-ext-mac-title">Marginal abatement cost steps and a CNY 40 Pigouvian tax</title>
    <desc id="fig-ext-mac-desc">Four abatement blocks cost 20, 40, 60 and 90 yuan per tonne, 20,000 tonnes each. A 40 yuan tax accepts the first two blocks, 40,000 tonnes in total, and emissions fall to 60,000 tonnes. Teaching example, not real abatement data.</desc>
    <line x1="90" y1="236" x2="420" y2="236" stroke="var(--border)" stroke-width="1.2"></line>
    <line x1="90" y1="236" x2="90" y2="38" stroke="var(--border)" stroke-width="1.2"></line>
    <rect x="100" y="196" width="64" height="40" fill="var(--accent)" opacity="0.82"></rect>
    <rect x="176" y="156" width="64" height="80" fill="var(--accent)" opacity="0.82"></rect>
    <rect x="252" y="116" width="64" height="120" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <rect x="328" y="66" width="64" height="170" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <line x1="90" y1="156" x2="420" y2="156" stroke="var(--gold)" stroke-width="2"></line>
    <text x="426" y="160" font-size="10" fill="var(--gold)" font-family="inherit" text-anchor="end">tax CNY 40</text>
    <g fill="var(--text)" font-size="10" font-family="inherit" text-anchor="middle">
      <text x="132" y="188">CNY 20</text>
      <text x="208" y="148">CNY 40</text>
      <text x="284" y="108">CNY 60</text>
      <text x="360" y="58">CNY 90</text>
      <text x="132" y="256">0–20k t</text>
      <text x="208" y="256">20–40k t</text>
      <text x="284" y="256">40–60k t</text>
      <text x="360" y="256">60–80k t</text>
    </g>
    <text x="92" y="30" font-size="10.5" fill="var(--muted)" font-family="inherit">Abatement cost (CNY/t)</text>
    <text x="32" y="150" font-size="10" fill="var(--accent)" font-family="inherit">Abated</text>
    <text x="32" y="166" font-size="10" fill="var(--muted)" font-family="inherit">40k t</text>
  </svg>
  <figcaption>Figure 2: a CNY 40 tax accepts only abatement blocks costing CNY 40 or less, 40,000 tonnes in total; blocks at CNY 60 and 90 pay the tax instead. Teaching assumptions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-ext-compare-title fig-ext-compare-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-ext-compare-title">Five comparison dimensions for a tax and a cap</title>
    <desc id="fig-ext-compare-desc">A tax fixes price and lets quantity respond; revenue goes to government. A cap fixes quantity and lets price respond; auction revenue goes to government or permits are given away. They differ in uncertainty, distribution and transaction cost. Teaching comparison, not a policy recommendation.</desc>
    <rect x="16" y="44" width="208" height="236" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <rect x="236" y="44" width="208" height="236" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="30" y="68" font-size="12" font-weight="650" fill="var(--accent)" font-family="inherit">Pigouvian tax</text>
    <text x="250" y="68" font-size="12" font-weight="650" fill="var(--accent)" font-family="inherit">Cap-and-trade</text>
    <g fill="var(--text)" font-size="10" font-family="inherit">
      <text x="30" y="96">Price is fixed</text><text x="250" y="96">Quantity is fixed</text>
      <text x="30" y="126">Quantity responds</text><text x="250" y="126">Price responds</text>
      <text x="30" y="156">Tax revenue to government</text><text x="250" y="156">Auction to government; free allocation to firms</text>
      <text x="30" y="186">Better when damage is stable</text><text x="250" y="186">Better when the cap is firm</text>
      <text x="30" y="216">Rate changes are political</text><text x="250" y="216">Allocation is political</text>
      <text x="30" y="246">A price floor cannot guarantee quantity</text><text x="250" y="246">A price ceiling cannot guarantee delivery</text>
    </g>
    <text x="16" y="24" font-size="10.5" fill="var(--muted)" font-family="inherit">Same goal: put marginal damage into the firm's decision; the difference is whether price or quantity is fixed first.</text>
  </svg>
  <figcaption>Figure 3: tax versus cap. A tax fixes price and lets quantity respond; a cap fixes quantity and lets price respond. Both internalise marginal damage, but price certainty and quantity certainty cannot both be guaranteed. Teaching comparison.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-ext-boundary-title fig-ext-boundary-desc" viewBox="0 0 460 320" width="100%">
    <title id="fig-ext-boundary-title">Five checks before pricing an externality</title>
    <desc id="fig-ext-boundary-desc">Check whether damage can be measured per unit, whether marginal damage is stable, whether emission points can be monitored, whether leakage occurs, and whether transaction and enforcement costs are manageable. If any check fails, a price tool may turn abatement into an accounting game. Teaching checklist.</desc>
    <rect x="16" y="40" width="428" height="44" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="30" y="67" font-size="10.5" fill="var(--text)" font-family="inherit">1. Can damage be measured per unit? No → assess damage first</text>
    <rect x="16" y="94" width="428" height="44" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="30" y="121" font-size="10.5" fill="var(--text)" font-family="inherit">2. Is marginal damage stable? No → zone, time or threshold tools</text>
    <rect x="16" y="148" width="428" height="44" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="30" y="175" font-size="10.5" fill="var(--text)" font-family="inherit">3. Can emission points be monitored? Non-point → input tax or joint governance</text>
    <rect x="16" y="202" width="428" height="44" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="30" y="229" font-size="10.5" fill="var(--text)" font-family="inherit">4. Will production leak? Yes → border adjustment or wider coverage</text>
    <rect x="16" y="256" width="428" height="44" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="30" y="283" font-size="10.5" fill="var(--text)" font-family="inherit">5. Are trading and enforcement costs manageable? No → simplify or regulate</text>
  </svg>
  <figcaption>Figure 4: the boundary of price tools. Damage measurement, marginal stability, point monitoring, leakage and transaction cost all have to pass; this is a teaching checklist, not a policy template.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-038-pm25-5-en-t wbf-eco-038-pm25-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-038-pm25-5-en-t">PM2.5 annual mean exposure: five countries (1990–2023)</title>
<desc id="wbf-eco-038-pm25-5-en-d">World Bank population-weighted annual mean exposure to PM2.5 in micrograms per cubic metre; complete annual observations for five countries from 1990 to 2023 (34 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,100.1 53.5,100.8 65.0,100.1 76.5,99.4 88.1,98.7 99.6,100.8 111.1,97.3 122.6,96.5 134.1,95.8 145.6,95.1 157.2,93.0 168.7,91.7 180.2,90.4 191.7,91.6 203.2,93.1 214.7,90.3 226.2,78.2 237.8,72.7 249.3,74.5 260.8,78.2 272.3,81.4 283.8,69.3 295.3,82.3 306.8,72.4 318.4,70.0 329.9,79.7 341.4,93.1 352.9,100.0 364.4,114.7 375.9,118.8 387.5,130.0 399.0,135.7 410.5,135.8 422.0,135.5"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,186.8 53.5,186.7 65.0,187.1 76.5,187.6 88.1,188.0 99.6,187.3 111.1,188.9 122.6,189.4 134.1,189.8 145.6,190.3 157.2,191.3 168.7,193.7 180.2,194.0 191.7,195.0 203.2,197.4 214.7,195.0 226.2,200.1 237.8,202.8 249.3,204.6 260.8,207.6 272.3,207.9 283.8,207.4 295.3,209.7 306.8,210.7 318.4,210.7 329.9,211.9 341.4,214.0 352.9,213.0 364.4,212.8 375.9,214.3 387.5,212.9 399.0,211.3 410.5,213.8 422.0,215.3"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,197.4 53.5,197.4 65.0,197.4 76.5,197.4 88.1,197.4 99.6,197.5 111.1,197.3 122.6,197.3 134.1,197.3 145.6,197.2 157.2,197.1 168.7,198.0 180.2,198.8 191.7,199.8 203.2,200.4 214.7,199.5 226.2,193.6 237.8,190.0 249.3,191.1 260.8,192.7 272.3,196.8 283.8,196.4 295.3,194.9 306.8,196.2 318.4,193.8 329.9,194.6 341.4,198.3 352.9,198.6 364.4,198.0 375.9,199.3 387.5,201.7 399.0,200.7 410.5,197.9 422.0,201.0"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,166.2 53.5,166.6 65.0,167.8 76.5,169.0 88.1,170.1 99.6,169.8 111.1,172.5 122.6,173.7 134.1,174.8 145.6,176.0 157.2,177.9 168.7,181.5 180.2,179.4 191.7,177.2 203.2,184.2 214.7,183.2 226.2,187.3 237.8,190.0 249.3,191.2 260.8,188.5 272.3,187.0 283.8,188.2 295.3,196.2 306.8,194.3 318.4,194.7 329.9,198.8 341.4,199.9 352.9,199.6 364.4,198.4 375.9,205.8 387.5,208.6 399.0,205.9 410.5,206.8 422.0,209.4"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,74.2 53.5,77.5 65.0,77.6 76.5,77.8 88.1,77.9 99.6,84.4 111.1,78.2 122.6,78.3 134.1,78.5 145.6,78.6 157.2,75.6 168.7,76.6 180.2,74.0 191.7,70.0 203.2,75.3 214.7,73.7 226.2,80.4 237.8,79.8 249.3,74.0 260.8,70.8 272.3,72.5 283.8,62.0 295.3,68.4 306.8,70.8 318.4,72.6 329.9,73.4 341.4,63.9 352.9,61.5 364.4,56.7 375.9,66.5 387.5,71.0 399.0,60.1 410.5,75.9 422.0,65.1"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">60.7 micrograms per cubic metre (annual mean)</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">3 micrograms per cubic metre (annual mean)</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2023</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 5: PM2.5 annual mean exposure: five countries (1990–2023). Unit: micrograms per cubic metre (annual mean); sample: 5 countries, complete annual series from 1990 to 2023, 34 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (EN.ATM.PM25.MC.M3), see source [13]; reproducible data table: docs/data-verification/wb-eco-038-pm25.csv.</figcaption>
</figure>

## Common mistakes

**“A Pigouvian tax equals total external damage.”** The optimal rate equals marginal external damage at the target quantity, not total damage divided by every tonne. Total damage includes stock effects; marginal damage is the last tonne.

**“A cap is always greener than a tax.”** A tighter cap does emit less, but if it is too tight, marginal abatement cost exceeds marginal damage and society pays too much for the last tonnes. A quantity tool guarantees the cap, not efficiency.

**“Tax revenue is a free bonus.”** The tax is a transfer, not a resource. The real costs are abatement and damage. Revenue use affects distribution and other tax burdens, but the transfer itself is not a social gain.

**“Free permits and auctions are equivalent.”** The marginal abatement incentive may be the same, but distribution is not: free allocation gives scarcity rents to incumbent emitters; auction keeps them in the public budget.

**“Every externality can be priced.”** Non-point sources, damage thresholds, severe leakage and high enforcement cost can defeat price tools. Direct regulation, standards or public investment may work better.

## Related

- **ECO-005 Demand, Supply and Market Equilibrium** provides the no-policy benchmark: an externality puts the social cost curve above the private cost curve, and equilibrium quantity and price have to be read on the same supply-and-demand diagram.
- **ECO-010 Externalities and Public Goods** defines externalities, positive and negative spillovers and public goods; this article focuses on policy tools and the tax-versus-cap comparison.
- **ECO-009 Competition and Monopoly** matters because permit markets can also suffer from market power; competition and environmental policy have to be read together.
- **ECO-029 Environment, Energy and Agriculture** is the application layer: carbon pricing, energy transition and farm runoff.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. Concept check: which instrument fixes price and which fixes quantity? Which is more suitable when the damage ceiling must not be breached?
2. Calculation: marginal damage is CNY 30/t and abatement options cost CNY 10, 30 and 50 per tonne, 10,000 tonnes each. How much does a firm abate under a CNY 30 tax, and what is the social cost?
3. Boundary: farm runoff is hard to measure. Is a tax on nitrogen content or a permit for each field more feasible? Explain.
4. In 100 words, state the core metric in "Externalities, Pigouvian taxes and aggregate controls: when do price instruments work?", including its denominator and unit.
5. Write "Externalities and Pigouvian taxes" and "Cap-and-trade and permit markets" as observable variables and name the time gap between them.
6. Find one rule change in "Boundaries of price tools" and explain how it changes sample coverage.
7. In "Externalities, Pigouvian Taxes and Cap-and-Trade: When Price Tools Work": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Externalities, Pigouvian Taxes and Cap-and-Trade: When Price Tools Work": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Externalities, Pigouvian Taxes and Cap-and-Trade: When Price Tools Work": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Transfer.** Apply the mechanism of "Externalities and Pigouvian taxes" from "Externalities, Pigouvian Taxes and Cap-and-Trade: When Price Tools Work" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
11. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "Externalities and Pigouvian taxes".
12. **Source check (advanced).** In "Externalities, Pigouvian Taxes and Cap-and-Trade: When Price Tools Work", which claim does registered core source [1] ("Principles of Economics 3e, 12.1 The Economics of Pollution") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: ECO-005 Demand, Supply and Market Equilibrium provides the no-policy benchmark: an externality puts the social cost curve above the private cost curve, and equilibrium quantity and price have to be read on the same supp…. Using the core concepts of "Externalities, Pigouvian Taxes and Cap-and-Trade: When Price Tools Work", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**12.** Reference answer: source [1] is OpenStax, "Principles of Economics 3e, 12.1 The Economics of Pollution" (https://openstax.org/books/principles-economics-3e/pages/12-1-the-economics-of-pollution, accessed 2026-11-23), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: ECO-005 Demand, Supply and Market Equilibrium provides the no-policy benchmark: an externality puts the social cost curve above the private cost curve, and equilibrium quantity and price have to be read on the same supply-and-demand diagram. In light of the article's core idea: An externality is a cost or benefit imposed on a third party that is not settled through a price.  Also state the boundary or counterexample: Damage can be measured per unit.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-038-01"></div>

<div data-photo="PH-ECO-038-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Used to check the definitions of negative externality, social cost as private cost plus external cost, and market output above the social optimum; firm numbers are teaching examples. |
| [2] OpenStax | Used to check the distinction between Pigouvian taxes, tradable permits, quantity caps and price tools; the text does not treat tax revenue or free allocation as a net social gain. |
| [3] U.S. Environmental Protection Agency | Used to check that social-cost estimates depend on the discount rate, damage function and emissions scenario rather than a single fixed number; the teaching tax rate is not presented as an official social cost. |
| [4] IMF | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “B-READY: International Trade Pillar 1: Quality of Regulations for International Trade” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Taxes on international trade (% of revenue)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Producer Price for Millet (per tonne, current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Producer Price for Millet (per tonne, current LCU)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Producer Price for Maize (per tonne, current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Firms filling taxes electronically (% of firms)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [13] World Bank | Used to show the long-run level of air pollution as a classic negative externality; the population-weighted concentration is fused satellite and ground-monitoring estimates, not the reading of a single city or station. |

## Sources

1. OpenStax, *Principles of Economics 3e*, 12.1 The Economics of Pollution. https://openstax.org/books/principles-economics-3e/pages/12-1-the-economics-of-pollution
2. OpenStax, *Principles of Economics 3e*, 12.3 Market-Oriented Environmental Tools. https://openstax.org/books/principles-economics-3e/pages/12-3-market-oriented-environmental-tools
3. U.S. Environmental Protection Agency, *EPA's Report on the Social Cost of Greenhouse Gases: Estimates Incorporating Recent Scientific Advances*. https://www.epa.gov/environmental-economics
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm> (accessed 2026-11-25)
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/> (accessed 2026-11-25)
7. World Bank. *B-READY: International Trade Pillar 1: Quality of Regulations for International Trade — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.IT.P1> (accessed 2026-12-19)
8. World Bank. *Taxes on international trade (% of revenue) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.TAX.INTT.RV.ZS> (accessed 2026-12-19)
9. World Bank. *Producer Price for Millet (per tonne, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.CRP.MLT.CD> (accessed 2026-12-19)
10. World Bank. *Producer Price for Millet (per tonne, current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.CRP.MLT.CN> (accessed 2026-12-19)
11. World Bank. *Producer Price for Maize (per tonne, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.CRP.MZE.CD> (accessed 2026-12-19)
12. World Bank. *Firms filling taxes electronically (% of firms) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.TAXE.ZS> (accessed 2026-12-19)
13. World Bank. *World Bank Open Data indicator EN.ATM.PM25.MC.M3: PM2.5 air pollution, mean annual exposure (micrograms per cubic meter)*. World Bank. <https://data.worldbank.org/indicator/EN.ATM.PM25.MC.M3> (accessed 2026-12-21)
