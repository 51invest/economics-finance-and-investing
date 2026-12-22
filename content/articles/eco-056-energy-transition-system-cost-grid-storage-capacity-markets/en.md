---
lang: en
title: 'System Costs of the Energy Transition: Grids, Storage and Capacity Markets'
slug: energy-transition-system-cost-grid-storage-capacity-markets
summary: >-
  Falling levelised costs of wind and solar do not make the whole power system
  cheaper. Intermittent supply needs grid expansion, storage, balancing and
  capacity backup, and these system costs are not in the module price. This
  article puts LCOE, system cost and capacity markets into one account and
  calculates the true cost of a 60% renewable system.
---


## Definition and intuition

**LCOE** (levelised cost of electricity) folds construction, fuel, operation and decommissioning into a cost per kWh, used to compare generation technologies. It excludes grid expansion, storage, balancing and capacity backup, and the system cost of managing intermittency.

**System cost** is the full cost of running a reliable power system: generation, transmission and distribution, storage, balancing plants, capacity backup, ancillary services and curtailment. A low-LCOE renewable may raise the total bill through system costs; a high-LCOE peaker may be indispensable for reliability.

A **capacity market** pays for available capacity, not just energy. The rationale is that energy-market prices are capped in scarcity and cannot recover the fixed cost of backup plants; without capacity remuneration, the system may lack reliable capacity[1][2].

## The system-cost account

A high-renewable system has at least five incremental costs:

1. **Grid expansion**: transmission, substations and distribution upgrades to move remote wind and solar to demand centres.
2. **Storage**: batteries, pumped hydro or compressed air to shift midday solar to the evening.
3. **Balancing and flexibility**: gas, hydro or demand response to fill periods of low wind and solar output.
4. **Capacity backup**: reliable capacity for extreme weather and low-probability peaks.
5. **Curtailment**: generation forgone when grids or storage are insufficient.

These costs substitute for one another. More storage can reduce peakers, more grid can reduce curtailment, and more demand response can reduce backup. System-cost optimisation is not choosing the cheapest source but choosing the least-cost portfolio[3][4].

## Formal expression and worked example

Suppose a system peaks at 100 GW and targets 60% of energy from wind and solar. Their LCOE is 0.25 yuan/kWh; a gas peaker's LCOE is 0.55 yuan/kWh. On LCOE alone, more renewables look cheaper.

But the system needs 80 billion yuan of grid expansion (0.03 yuan/kWh), 30 GW of four-hour storage (0.06), 20 GW of peakers (0.04) and 15 GW of capacity backup (0.02). System costs total 0.15 yuan/kWh, raising the renewable portfolio from 0.25 to 0.40 yuan/kWh. Gas, though expensive per kWh, supplies only 20% of energy and may lower the total system cost.

This does not make renewables bad; it says comparisons must hold reliability constant. If storage costs fall 40% and grid expansion is deferred, system cost drops sharply. All numbers are teaching assumptions, not actual grid data.

## Figures

<figure>
<svg role="img" aria-labelledby="fig-energy-transition-system-cost-grid-storage-capacity-markets-1-title fig-energy-transition-system-cost-grid-storage-capacity-markets-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-energy-transition-system-cost-grid-storage-capacity-markets-1-title">Power-system cost chain</title>
<desc id="fig-energy-transition-system-cost-grid-storage-capacity-markets-1-desc">Five steps: generation LCOE, grid expansion, storage, balancing/backup, curtailment.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Five system costs beyond LCOE</text>
<text x="24" y="54" font-size="11" text-anchor="start">Grids, storage, balancing, backup </text>
<text x="24" y="68" font-size="11" text-anchor="start">and curtailment set the total cost</text>
<text x="24" y="82" font-size="11" text-anchor="start">.</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">Generation LCOE</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">0.25 yuan</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">Grid</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">+0.03</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">Storage</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">+0.06</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">Balancing/backup</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">+0.06</text>
<rect x="502" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="557" y="140" font-size="12" text-anchor="middle">System total</text>
<text x="557" y="184" font-size="12" text-anchor="middle" font-weight="700">0.40 yuan</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="491" y1="160" x2="501" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">Teaching diagram, no statistical data.</text>
</g>
</svg>
<figcaption>Figure 1: power-system cost chain; teaching diagram.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-energy-transition-system-cost-grid-storage-capacity-markets-2-title fig-energy-transition-system-cost-grid-storage-capacity-markets-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-energy-transition-system-cost-grid-storage-capacity-markets-2-title">Cost comparison of generation portfolios</title>
<desc id="fig-energy-transition-system-cost-grid-storage-capacity-markets-2-desc">Three portfolios: high renewable, high gas and mixed, compared on LCOE and total cost including system costs.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">LCOE and system cost of three portfolios</text>
<text x="24" y="54" font-size="11" text-anchor="start">60% renewables total 0.40; 80% gas</text>
<text x="24" y="68" font-size="11" text-anchor="start"> total 0.47; 50% mix total 0.38.</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">High renewable</text>
<rect x="178" y="78" width="144" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">0.40</text>
<text x="20" y="145" font-size="12">High gas</text>
<rect x="178" y="126" width="169.2" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">0.47</text>
<text x="20" y="193" font-size="12">Mixed</text>
<rect x="178" y="174" width="136.8" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="191" font-size="12" font-weight="700">0.38</text>
<text x="20" y="241" font-size="12">Lowest LCOE</text>
<rect x="178" y="222" width="90" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="239" font-size="12" font-weight="700">0.25</text>
<text x="24" y="292" font-size="11" text-anchor="start">Teaching assumptions; unit: yuan/kWh.</text>
</g>
</svg>
<figcaption>Figure 2: worked example of 3 generation portfolios; teaching assumptions, unit yuan/kWh.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-energy-transition-system-cost-grid-storage-capacity-markets-3-title fig-energy-transition-system-cost-grid-storage-capacity-markets-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-energy-transition-system-cost-grid-storage-capacity-markets-3-title">Four risk zones in the power system</title>
<desc id="fig-energy-transition-system-cost-grid-storage-capacity-markets-3-desc">Axes: renewable share and flexibility adequacy; quadrants map to low risk, storage-constrained, balancing-constrained and high risk.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Renewable share and flexibility adequacy</text>
<text x="24" y="54" font-size="11" text-anchor="start">High share with low flexibility is</text>
<text x="24" y="68" font-size="11" text-anchor="start"> the high-risk zone; high flexibil</text>
<text x="24" y="82" font-size="11" text-anchor="start">ity supports a higher share.</text>
<text x="40" y="68" font-size="11">High renewable share</text>
<text x="40" y="286" font-size="11">Low renewable share</text>
<text x="110" y="314" font-size="11" text-anchor="middle">Low flexibility</text>
<text x="500" y="314" font-size="11" text-anchor="middle">High flexibility</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">High risk</text>
<text x="108" y="130" font-size="11" text-anchor="start">High share, low flexibility</text>
<text x="108" y="170" font-size="11" font-weight="700">Missing storage/backup</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">Storage-constrained</text>
<text x="350" y="130" font-size="11" text-anchor="start">High share, flexible but</text>
<text x="350" y="144" font-size="11" text-anchor="start">storage short</text>
<text x="350" y="170" font-size="11" font-weight="700">Long-duration gap</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">Balancing-constrained</text>
<text x="108" y="244" font-size="11" text-anchor="start">Low share, low flexibility</text>
<text x="108" y="284" font-size="11" font-weight="700">Peak tightness</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">Low risk</text>
<text x="350" y="244" font-size="11" text-anchor="start">Low share, high flexibility</text>
<text x="350" y="284" font-size="11" font-weight="700">Adequate system</text>
</g>
</svg>
<figcaption>Figure 3: four risk zones in the power system; comparison and classification diagram.</figcaption>
</figure>

Figure 1 links the five system costs beyond LCOE. Figure 2 compares LCOE and system cost for three portfolios. Figure 3 uses renewable share and flexibility adequacy axes to mark four system-risk zones. All numbers are teaching assumptions.

## Conditions and boundaries

**Boundary 1: system costs are local.** Resource endowment, grid structure, load shape and interconnection capacity differ, so the same technology has very different system costs across regions.

**Boundary 2: capacity markets can overpay.** If demand forecasts are too high and auctions are uncompetitive, backup plants earn too much; too little capacity risks blackouts.

**Boundary 3: storage is not universal.** Four-hour batteries shift daily energy, not seasonal deficits; long-duration storage, hydrogen, hydro and demand response suit different time scales.

**Boundary 4: policy changes relative costs.** Carbon prices, quotas and subsidies alter competitiveness; state the policy baseline when comparing system costs.

## Common mistakes

**Mistake 1: low LCOE means a cheap system.** LCOE covers the plant, not grids, storage and backup.

**Mistake 2: a higher renewable share is always harder.** Difficulty depends on flexibility; with enough storage, grid and demand response, a high share can run reliably.

**Mistake 3: capacity markets are fossil-fuel subsidies.** They can buy reliability neutrally, with storage, demand response and flexible load participating; poor design turns them into fossil-fuel subsidies.

## Deeper note: system cost, storage and capacity markets

**Levelised cost of electricity (LCOE) is not system cost.** LCOE covers generation capital and operating costs but not grid connection, backup, storage and curtailment. Wind and solar have low LCOE, but their variable output needs backup and storage, so total system cost can exceed that of baseload plants.

**System cost** includes generation, transmission, distribution, reserve capacity, storage, peaking and curtailment. As renewables' share rises, cost shifts from energy to capacity and flexibility. Compare resources on system LCOE or value-to-cost, not standalone LCOE.

**Storage economics** depend on price spreads, cycle life and capacity cost. Markets with wide daily spreads, curtailment and high ancillary-service prices reward storage; markets with narrow spreads and high capacity costs need capacity payments. Storage is not free peaking; it has losses and degradation.

**Capacity markets** pay for dispatchable capacity to prevent underinvestment in energy-only markets. Design questions: how to define available capacity, how to treat renewables' capacity credit and how to avoid overpayment. Energy-plus-capacity versus scarcity pricing depends on market structure and reliability preferences.

**Grid and permitting** are overlooked bottlenecks. Transmission lines, interconnection queues and land permits decide whether renewables can deliver; grid investment is slow, and without it generation is built but cannot connect.

**Common misuses**: comparing LCOE across resources with different dispatchability; treating storage as lossless; ignoring grid and curtailment. Transition cost must be counted at system level, not per plant.

## Cases: the duck curve and capacity markets

**California's duck curve** is typical of high renewable penetration: solar output is high at midday and net load low, then solar falls in the evening as demand rises, so net load ramps fast. The system needs flexibility: storage, demand response, fast-ramping plants and inter-regional transmission. More solar without flexibility means midday curtailment and evening shortages.

**Texas** uses an energy-only market with scarcity pricing, relying on price spikes to reward dispatchable capacity; **the UK** uses a capacity market that pays for reliable capacity. Both can maintain reliability but distribute risk and investment incentives differently: scarcity pricing exposes consumers to high prices, capacity markets charge a fixed capacity fee.

**Storage revenue** has three parts: energy arbitrage, ancillary services and capacity payments. With arbitrage alone, markets with narrow spreads struggle to recover investment; capacity markets or long-term contracts lower financing cost.

**Conclusion**: the transition policy mix must cover generation, grid, storage and demand together; no single LCOE or market design can judge success.

## System-cost checklist

When assessing the system cost of the energy transition, separate 'cheap generation' from 'reliable supply' and check each item:

1. **Does the cost include grids and storage?** Comparing LCOE alone omits transmission, balancing and reserve capacity; system cost is a portfolio cost.
2. **Who pays for capacity?** Energy markets, capacity markets, strategic reserves and demand response each cover part; without a capacity price, peak investment is missing.
3. **Which spread does storage earn?** Intraday arbitrage, ancillary services and capacity payments have different revenue structures; a project relying only on peak-valley spreads is policy-sensitive.
4. **Where is the grid congestion?** Corridors, interconnection queues and local opposition decide whether projects connect; a good resource is not automatically deliverable.
5. **Do policy tools conflict?** Subsidies, carbon prices, capacity markets and priority dispatch can overbuild or suppress flexible resources when stacked.
6. **Who bears distributional costs?** Power bills, taxes, jobs and community compensation determine whether the transition keeps political support.

System cost is not a single price tag but an account of assets, contracts and reserve capability.

## What would change the conclusion

System-cost conclusions depend on technology costs and grid conditions:

1. **Storage costs fall faster.** If long-duration storage and demand response get much cheaper, system cost is below the static estimate.
2. **Transmission bottlenecks persist.** If interconnection queues and corridors lag, cheap generation cannot be delivered and congestion raises system cost.
3. **Capacity markets overpay.** If capacity mechanisms reward existing units rather than new flexible resources, costs rise without reliability gains.
4. **Demand flexibility is underestimated.** If industrial load, EVs and heat pumps shift at scale, peak capacity needs fall.
5. **Policies stack.** If subsidies, carbon prices and priority dispatch all favour the same resource, overbuilding or distorted signals follow.

System cost is not static LCOE addition but the joint result of learning, grid constraints, capacity rules and demand elasticity.

## What would change the conclusion (continued)

One more: **the amortisation horizon.** If grids and storage are depreciated over 30 years and generators over 15, comparisons must use consistent capital costs and lifetimes, or they systematically favour short-lived assets.

<figure>
  <svg role="img" aria-labelledby="eco-056-en-fig4-title eco-056-en-fig4-desc" viewBox="0 0 460 300" width="100%">
    <title id="eco-056-en-fig4-title">Boundary check card</title>
    <desc id="eco-056-en-fig4-desc">Four conditions check Energy transition, Grids, storage and capacity markets, Consistent definitions, Enough time window; at least three of four must hold before extending the conclusion to a new setting.</desc>
    <rect x="14" y="8" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="12" font-weight="700" fill="var(--text)">At least three of four before extrapolating</text>
  <rect x="14" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="74" font-size="10" font-weight="700" fill="var(--accent)">Check 1</text>
    <foreignObject x="24" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Energy transition</div></foreignObject>
  <rect x="244" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="74" font-size="10" font-weight="700" fill="var(--accent)">Check 2</text>
    <foreignObject x="254" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Grids, storage and capacity markets</div></foreignObject>
  <rect x="14" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="194" font-size="10" font-weight="700" fill="var(--accent)">Check 3</text>
    <foreignObject x="24" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Consistent definitions</div></foreignObject>
  <rect x="244" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="194" font-size="10" font-weight="700" fill="var(--accent)">Check 4</text>
    <foreignObject x="254" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Enough time window</div></foreignObject>
  </svg>
  <figcaption>Figure 4：Boundary check card。 Four conditions check Energy transition, Grids, storage and capacity markets, Consistent definitions, Enough time window; at least three of four must hold before extending the conclusion to a new setting. Teaching decision diagram.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-056-renewable-electricity-5-en-t wbf-eco-056-renewable-electricity-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-056-renewable-electricity-5-en-t">Renewable electricity output (% of total): five countries (1990–2021)</title>
<desc id="wbf-eco-056-renewable-electricity-5-en-d">World Bank renewable electricity output as a share of total electricity output; complete annual observations for five countries from 1990 to 2021 (32 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,149.6 54.3,157.0 66.5,160.4 78.8,158.3 91.0,158.5 103.3,154.2 115.5,160.5 127.8,160.7 140.1,158.6 152.3,163.8 164.6,164.0 176.8,155.2 189.1,160.3 201.4,170.1 213.6,165.6 225.9,165.8 238.1,168.1 250.4,169.2 262.6,160.2 274.9,159.5 287.2,155.8 299.4,163.2 311.7,150.8 323.9,150.7 336.2,143.4 348.5,136.5 360.7,132.0 373.0,132.0 385.2,129.1 397.5,125.0 409.7,120.3 422.0,119.1"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,183.6 54.3,186.6 66.5,189.8 78.8,187.6 91.0,190.4 103.3,186.5 115.5,183.5 127.8,185.8 140.1,191.0 152.3,193.0 164.6,193.8 176.8,199.0 189.1,192.3 201.4,191.2 213.6,192.2 225.9,192.6 238.1,190.0 250.4,193.4 262.6,191.0 274.9,186.3 287.2,186.9 299.4,179.0 311.7,180.1 323.9,177.7 336.2,176.4 348.5,175.4 360.7,169.2 373.0,161.5 385.2,162.0 397.5,159.0 409.7,151.5 422.0,150.2"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,184.4 54.3,182.0 66.5,188.4 78.8,183.6 91.0,196.7 103.3,191.1 115.5,192.2 127.8,189.5 140.1,188.9 152.3,191.5 164.6,188.2 176.8,188.6 189.1,189.8 201.4,184.6 213.6,185.7 225.9,190.8 238.1,187.0 250.4,192.0 262.6,191.3 274.9,190.5 287.2,190.5 299.4,187.3 311.7,188.9 323.9,186.0 336.2,180.3 348.5,173.3 360.7,171.4 373.0,165.7 385.2,162.4 397.5,156.6 409.7,150.1 422.0,147.0"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,214.1 54.3,215.3 66.5,213.3 78.8,212.4 91.0,210.4 103.3,208.9 115.5,209.1 127.8,211.4 140.1,210.3 152.3,207.6 164.6,201.1 176.8,199.8 189.1,195.4 201.4,195.3 213.6,188.1 225.9,184.4 238.1,180.2 250.4,170.2 262.6,167.8 274.9,162.5 287.2,160.2 299.4,146.7 311.7,137.0 323.9,133.1 336.2,125.2 348.5,113.0 360.7,113.1 373.0,97.9 385.2,91.7 397.5,72.9 409.7,56.7 422.0,75.7"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,133.1 54.3,139.5 66.5,147.3 78.8,151.9 91.0,145.5 103.3,160.7 115.5,166.4 127.8,165.5 140.1,162.9 152.3,168.2 164.6,173.9 176.8,175.5 189.1,178.6 201.4,183.5 213.6,178.3 225.9,172.6 238.1,166.5 250.4,163.0 262.6,162.1 274.9,168.8 287.2,170.4 299.4,169.0 311.7,165.4 323.9,169.0 336.2,166.9 348.5,170.6 360.7,175.5 373.0,173.4 385.2,170.2 397.5,163.3 409.7,152.1 422.0,154.5"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">48.2 % of total electricity output</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-0.2 % of total electricity output</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2021</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 5: Renewable electricity output (% of total): five countries (1990–2021). Unit: % of total electricity output; sample: 5 countries, complete annual series from 1990 to 2021, 32 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (EG.ELC.RNEW.ZS), see source [13]; reproducible data table: docs/data-verification/wb-eco-056-renewable-electricity.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-056-td-losses-6-en-t wbf-eco-056-td-losses-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-056-td-losses-6-en-t">Electric power transmission and distribution losses: five countries (1990–2024)</title>
<desc id="wbf-eco-056-td-losses-6-en-d">World Bank electric power transmission and distribution losses as a share of output; complete annual observations for five countries from 1990 to 2024 (35 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,187.1 53.2,185.9 64.4,185.7 75.5,184.8 86.7,190.6 97.9,184.8 109.1,186.4 120.2,186.9 131.4,188.5 142.6,187.4 153.8,187.7 164.9,187.2 176.1,186.7 187.3,189.5 198.5,190.4 209.6,188.2 220.8,190.2 232.0,191.4 243.2,192.1 254.4,192.7 265.5,192.5 276.7,194.8 287.9,194.3 299.1,194.5 310.2,197.2 321.4,198.5 332.6,199.5 343.8,200.6 354.9,201.0 366.1,202.5 377.3,204.2 388.5,206.5 399.6,208.7 410.8,210.1 422.0,210.9"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,173.8 53.2,187.3 64.4,185.8 75.5,184.7 86.7,187.5 97.9,187.4 109.1,188.0 120.2,193.9 131.4,193.3 142.6,195.2 153.8,195.2 164.9,202.9 176.1,192.2 187.3,195.7 198.5,190.9 209.6,191.5 220.8,192.0 232.0,192.3 243.2,195.3 254.4,191.8 265.5,192.9 276.7,194.0 287.9,192.4 299.1,193.5 310.2,195.5 321.4,195.1 332.6,195.6 343.8,197.3 354.9,199.2 366.1,199.8 377.3,200.9 388.5,201.2 399.6,201.8 410.8,203.4 422.0,201.5"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,201.1 53.2,200.6 64.4,200.7 75.5,201.1 86.7,201.6 97.9,201.6 109.1,202.8 120.2,201.6 131.4,201.3 142.6,202.0 153.8,202.8 164.9,203.3 176.1,201.3 187.3,201.0 198.5,202.2 209.6,203.1 220.8,203.3 232.0,203.6 243.2,202.6 254.4,202.6 265.5,205.0 276.7,203.9 287.9,205.6 299.1,203.3 310.2,205.0 321.4,206.2 332.6,203.6 343.8,206.6 354.9,203.9 366.1,203.7 377.3,201.9 388.5,201.0 399.6,204.6 410.8,200.0 422.0,201.5"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,203.5 53.2,213.9 64.4,215.3 75.5,210.0 86.7,203.2 97.9,200.9 109.1,201.5 120.2,205.4 131.4,203.1 142.6,204.1 153.8,193.7 164.9,195.2 176.1,201.1 187.3,202.6 198.5,201.7 209.6,200.9 220.8,202.6 232.0,201.7 243.2,201.0 254.4,204.0 265.5,206.5 276.7,204.9 287.9,205.7 299.1,206.2 310.2,206.1 321.4,205.5 332.6,205.4 343.8,204.4 354.9,204.2 366.1,202.0 377.3,201.1 388.5,202.3 399.6,201.9 410.8,199.6 422.0,198.7"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,111.7 53.2,112.1 64.4,117.9 75.5,119.4 86.7,120.6 97.9,115.0 109.1,103.7 120.2,102.7 131.4,94.2 142.6,72.0 153.8,62.8 164.9,56.7 176.1,66.5 187.3,65.6 198.5,72.8 209.6,76.2 220.8,85.6 232.0,91.0 243.2,100.7 254.4,100.9 265.5,108.7 276.7,110.7 287.9,114.5 299.1,115.8 310.2,122.5 321.4,122.4 332.6,124.5 343.8,125.8 354.9,128.1 366.1,130.3 377.3,122.5 388.5,129.0 399.6,139.3 410.8,140.6 422.0,141.7"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">30.8 % of electricity output</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">0.2 % of electricity output</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 6: Electric power transmission and distribution losses: five countries (1990–2024). Unit: % of electricity output; sample: 5 countries, complete annual series from 1990 to 2024, 35 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (EG.ELC.LOSS.ZS), see source [14]; reproducible data table: docs/data-verification/wb-eco-056-td-losses.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-056-electricity-access-7-en-t wbf-eco-056-electricity-access-7-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-056-electricity-access-7-en-t">Access to electricity (% of population): five countries (2000–2024)</title>
<desc id="wbf-eco-056-electricity-access-7-en-d">World Bank share of the population with access to electricity; complete annual observations for five countries from 2000 to 2024 (25 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,69.9 57.8,68.7 73.7,67.9 89.5,67.1 105.3,65.9 121.2,65.1 137.0,63.9 152.8,62.7 168.7,61.5 184.5,60.3 200.3,57.9 216.2,57.1 232.0,57.1 247.8,56.7 263.7,56.7 279.5,56.7 295.3,56.7 311.2,56.7 327.0,56.7 342.8,56.7 358.7,56.7 374.5,56.7 390.3,56.7 406.2,56.7 422.0,56.7"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,56.7 57.8,56.7 73.7,56.7 89.5,56.7 105.3,56.7 121.2,56.7 137.0,56.7 152.8,56.7 168.7,56.7 184.5,56.7 200.3,56.7 216.2,56.7 232.0,56.7 247.8,56.7 263.7,56.7 279.5,56.7 295.3,56.7 311.2,56.7 327.0,56.7 342.8,56.7 358.7,56.7 374.5,56.7 390.3,56.7 406.2,56.7 422.0,56.7"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,56.7 57.8,56.7 73.7,56.7 89.5,56.7 105.3,56.7 121.2,56.7 137.0,56.7 152.8,56.7 168.7,56.7 184.5,56.7 200.3,56.7 216.2,56.7 232.0,56.7 247.8,56.7 263.7,56.7 279.5,56.7 295.3,56.7 311.2,56.7 327.0,56.7 342.8,56.7 358.7,56.7 374.5,56.7 390.3,56.7 406.2,56.7 422.0,56.7"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,56.7 57.8,56.7 73.7,56.7 89.5,56.7 105.3,56.7 121.2,56.7 137.0,56.7 152.8,56.7 168.7,56.7 184.5,56.7 200.3,56.7 216.2,56.7 232.0,56.7 247.8,56.7 263.7,56.7 279.5,56.7 295.3,56.7 311.2,56.7 327.0,56.7 342.8,56.7 358.7,56.7 374.5,56.7 390.3,56.7 406.2,56.7 422.0,56.7"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.3 57.8,208.5 73.7,207.3 89.5,194.9 105.3,198.9 121.2,181.3 137.0,184.9 152.8,167.4 168.7,160.2 184.5,156.6 200.3,151.4 216.2,138.6 232.0,137.0 247.8,124.2 263.7,116.2 279.5,104.6 295.3,98.2 311.2,89.5 327.0,73.9 342.8,73.1 358.7,70.7 374.5,58.3 390.3,59.9 406.2,58.7 422.0,57.1"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">103.2 % of population</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">57.1 % of population</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2000</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 7: Access to electricity (% of population): five countries (2000–2024). Unit: % of population; sample: 5 countries, complete annual series from 2000 to 2024, 25 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (EG.ELC.ACCS.ZS), see source [15]; reproducible data table: docs/data-verification/wb-eco-056-electricity-access.csv.</figcaption>
</figure>

## Exercises

1. Distinguish LCOE and system cost; list three items each includes and excludes.
2. Renewable LCOE 0.25 and system cost 0.15: what is the total?
3. If storage cost falls 40%, from 0.06 to 0.036, recalculate the total.
4. Compare more storage versus more grid: what conditions suit each?
5. When is a capacity market necessary, and when can it overpay?
6. What time scales suit four-hour batteries versus long-duration storage?
7. True or false: a 60% renewable share always needs 20 GW of peakers. State the conditions.
8. Why can wind and solar have low LCOE but higher system cost?
9. What problem do capacity markets solve, and where is the design difficulty?
10. What resources does the duck curve show are needed under high renewable penetration?
11. How do scarcity pricing and capacity markets differ in risk allocation?
12. **Figure reading.** Examine Figure 1, "Power-system cost chain": explain in your own words what the two compared items or variables mean, and identify the detail most likely to be misread as causation.
13. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "Energy transition".
14. **Source check (advanced).** In "System Costs of the Energy Transition: Grids, Storage and Capacity Markets", which claim does registered core source [1] ("Climate Change 2022: Mitigation of Climate Change, Summary for Policymakers") support? State the claim and give two checks for the source's currency and definition.
15. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite ECO-029; compare ECO-045; neighbours MKT-040 and FIN-036. Using the core concepts of "System Costs of the Energy Transition: Grids, Storage and Capacity Markets", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**14.** Reference answer: source [1] is Intergovernmental Panel on Climate Change, "Climate Change 2022: Mitigation of Climate Change, Summary for Policymakers" (https://www.ipcc.ch/report/ar6/wg3/chapter/summary-for-policymakers/, accessed 2026-11-23), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**15.** Reference answer: Prerequisite ECO-029; compare ECO-045; neighbours MKT-040 and FIN-036. In light of the article's core idea: LCOE (levelised cost of electricity) folds construction, fuel, operation and decommissioning into a cost per kWh, used to compare generation technologies.  Also state the boundary or counterexample: Mistake 1: low LCOE means a cheap system.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Related

Prerequisite ECO-029; compare ECO-045; neighbours MKT-040 and FIN-036.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-056-01"></div>

<div data-photo="PH-ECO-056-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Intergovernmental Panel on Climate Change | Supports the overall assessment of renewables, system integration and mitigation pathways. |
| [2] Intergovernmental Panel on Climate Change | Supports system-cost discussion of grids, storage, flexibility and policy instruments. |
| [3] World Bank | Supports the policy context of carbon pricing, quotas and power-sector abatement. |
| [4] OECD Publishing | Supports comparison of effective carbon rates, taxes and emissions trading in the power sector. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Adjusted net savings, excluding particulate emission damage (% of GNI)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Renewable energy consumption(% in TFEC)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Renewable energy consumption (TJ)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Renewable energy electricity output (GWh)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Energy intensity level of primary energy (MJ/$2005 PPP)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Combustible renewables and waste (% of total energy)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [13] World Bank | Used to show long-run progress in electricity decarbonisation; the measure includes hydropower, does not separate intermittent sources and does not capture system costs or storage needs. |
| [14] World Bank | Used to show differences in grid efficiency; the loss rate combines technical losses with non-technical losses such as theft and is one component of the system cost of the energy transition. |
| [15] World Bank | Used to show long-run changes in electricity access; the indicator records whether a connection exists and does not reflect reliability, affordability or the clean-energy share. |

## Sources

1. IPCC, *Climate Change 2022: Mitigation of Climate Change, Summary for Policymakers*. Intergovernmental Panel on Climate Change, accessed 2026-11-23. <https://www.ipcc.ch/report/ar6/wg3/chapter/summary-for-policymakers/>
2. IPCC, *AR6 Climate Change 2022: Mitigation of Climate Change, Chapter 13: National and Sub-national Policies and Institutions*. Intergovernmental Panel on Climate Change, accessed 2026-11-21. <https://www.ipcc.ch/report/ar6/wg3/chapter/chapter-13/>
3. World Bank, *State and Trends of Carbon Pricing 2024*. World Bank, accessed 2026-11-23. <https://openknowledge.worldbank.org/bitstreams/d14ff4b1-823f-4d70-927c-456449772089/download>
4. OECD, *Effective Carbon Rates 2023: Pricing Greenhouse Gas Emissions through Taxes and Emissions Trading*. OECD Publishing, accessed 2026-11-23. <https://www.oecd.org/en/publications/effective-carbon-rates-2023_b84d5b36-en.html>
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/> (accessed 2026-11-25)
7. World Bank. *Adjusted net savings, excluding particulate emission damage (% of GNI) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/NY.ADJ.SVNX.GN.ZS> (accessed 2026-12-19)
8. World Bank. *Renewable energy consumption(% in TFEC) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.1_SHARE.TOTAL.RE.IN.TFEC> (accessed 2026-12-19)
9. World Bank. *Renewable energy consumption (TJ) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/3.1_RE.CONSUMPTION> (accessed 2026-12-19)
10. World Bank. *Renewable energy electricity output (GWh) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/4.1.2_REN.ELECTRICITY.OUTPUT> (accessed 2026-12-19)
11. World Bank. *Energy intensity level of primary energy (MJ/$2005 PPP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/6.1_PRIMARY.ENERGY.INTENSITY> (accessed 2026-12-19)
12. World Bank. *Combustible renewables and waste (% of total energy) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EG.USE.CRNW.ZS> (accessed 2026-12-19)
13. World Bank. *World Bank Open Data indicator EG.ELC.RNEW.ZS: Renewable electricity output (% of total electricity output)*. World Bank. <https://data.worldbank.org/indicator/EG.ELC.RNEW.ZS> (accessed 2026-12-21)
14. World Bank. *World Bank Open Data indicator EG.ELC.LOSS.ZS: Electric power transmission and distribution losses (% of output)*. World Bank. <https://data.worldbank.org/indicator/EG.ELC.LOSS.ZS> (accessed 2026-12-21)
15. World Bank. *World Bank Open Data indicator EG.ELC.ACCS.ZS: Access to electricity (% of population)*. World Bank. <https://data.worldbank.org/indicator/EG.ELC.ACCS.ZS> (accessed 2026-12-21)
