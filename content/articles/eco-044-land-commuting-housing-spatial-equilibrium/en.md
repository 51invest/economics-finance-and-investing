---
lang: en
title: 'Land, Commuting and Housing: The Price Ledger of Spatial Equilibrium'
slug: land-commuting-housing-spatial-equilibrium
summary: >-
  Urban space is priced by three ledgers at once: access to jobs, the cost of
  commuting and congestion, and how housing supply responds to price. Put rent
  gradients, commuting costs and supply elasticity together, and the same urban
  growth can show up as higher prices in one city and longer commutes and lower
  density in another.
---


## Definition

**Spatial equilibrium** describes how households and firms choose locations, housing size and travel modes so that the net utility of different sites is roughly equalised: land near employment centres commands higher rent, while distant sites carry higher commuting costs. A **rent gradient** is the rate at which land price falls with distance from the centre; **commuting cost** includes money, time and congestion discomfort; **housing supply elasticity** measures how much new housing appears when prices rise[1][2].

This article does not ask how large a city "should" be. It separates a calculable price ledger: how accessibility is capitalised into land rent, how commuting cost limits city radius, and how supply and land-use regulation decide whether new population shows up in prices or in space. Because countries define urban and rural areas differently, comparisons of urban population shares should start by checking the definition[3].

## Intuition

Picture a city with one employment centre. Households near the centre can walk to work but pay high rent; households at the edge pay lower rent but spend more time and money commuting. If the edge is cheap enough, households move out; if commuting is too expensive, they prefer to pay higher rent near the centre. Their choices bring the rent saved and the extra commute into balance. That balance determines the city radius and the shape of the rent curve.

When population grows, the same land must hold more households. If housing can be built quickly, new demand mostly becomes more housing and prices rise modestly. If land and construction are constrained, new demand mostly becomes higher rents and more intense bidding. The same growth can therefore appear as "higher housing prices" in one place and "outward expansion plus longer commutes" in another. This is not a moral judgement; it is a difference in supply conditions.

## Formal expression

In a monocentric city with commuting cost rising linearly with distance, land rent can be written as:

\[
R(d)=R_0-gd
\]

where \(R_0\) is central rent, \(g\) is the fall in rent per kilometre, and \(d\) is distance from the centre. If edge rent is \(R_{\text{edge}}\), the city radius is:

\[
d^*=\frac{R_0-R_{\text{edge}}}{g}
\]

For a household at distance \(d\), the daily round-trip money cost is:

\[
C(d)=2cd
\]

where \(c\) is the one-way cost per kilometre and the factor 2 accounts for the return trip. A fuller version adds time value \(vT(d)\), where \(T(d)\) is one-way travel time and \(v\) is the value of time per hour. Combining the parts gives net locational cost:

\[
\text{NetCost}(d)=R(d)h+2cd+2vT(d)
\]

where \(h\) is housing floor area. Spatial equilibrium means this net cost tends to equalise across sites that households consider comparable.

Housing supply responds to price according to:

\[
\frac{\Delta H}{H}=\varepsilon_s\frac{\Delta P}{P}
\]

where \(\varepsilon_s\) is housing supply elasticity. When demand rises by \(\Delta H_d\), a low elasticity requires a large price increase to produce a small supply response; a high elasticity produces more housing for a smaller price increase.

Road congestion can be approximated by average travel time rising with vehicle volume:

\[
T(N)=t_0+\kappa N
\]

where \(t_0\) is free-flow time, \(\kappa\) is the average delay added per vehicle, and \(N\) is the number of vehicles. If each entering vehicle raises everyone else's travel time, marginal social cost exceeds average cost. That gap is the congestion externality and the analytical case for congestion pricing (author's derivation).

## Conditions

1. The monocentric model assumes most jobs are downtown. Polycentric employment, suburban jobs and remote work change commute directions and rent gradients (author's assessment).
2. Rent gradients require tradable land and enforceable property rights. When land is allocated administratively, rationing rules replace the price signal[1].
3. Commuting cost is more than fuel: reliability, transfers, walking safety and crowding discomfort all matter. Counting only out-of-pocket cash understates the cost[2].
4. Housing supply elasticity depends on land availability, floor-area limits, construction lags, infrastructure and community opposition. It can differ by neighbourhood within the same city[2].
5. Transport investment changes accessibility, and therefore rents and migration. New road capacity can induce additional driving; it should not be judged only by short-run congestion relief (author's assessment).
6. Spatial equilibrium does not guarantee distributive fairness. Low-income households may end up with longer commutes or worse housing; an efficiency gain is not automatically an equity gain[1][2].

## Example and calculation

Take a teaching city with central rent \(R_0=4{,}000\) CNY per square metre, edge rent \(R_{\text{edge}}=500\), and a rent gradient \(g=350\) CNY per kilometre. The city radius is:

\[
d^*=\frac{4{,}000-500}{350}=10\text{ km}
\]

For a 50-square-metre dwelling, central land value is \(4{,}000\times50=200{,}000\) CNY and edge land value is \(500\times50=25{,}000\) CNY, a difference of 175,000 CNY. This is land value only, excluding construction and locational amenities.

For commuting, assume a one-way money cost of 2 CNY per kilometre. A 10-kilometre round trip costs \(2\times2\times10=40\) CNY per day. If the one-way trip takes 30 minutes and time is valued at 40 CNY per hour, the round-trip time cost is \(2\times0.5\times40=40\) CNY per day, for a total of 80 CNY per day. These are teaching assumptions, not observed commuting statistics for a particular city.

For housing supply, suppose the city has 10,000 households and demand rises 5%, or 500 households. With supply elasticity \(\varepsilon_s=0.5\), price must rise 10% to bring forth 5% more housing. With \(\varepsilon_s=0.2\), price must rise 25%:

| Supply elasticity | Demand increase | Required price increase | New housing |
| --- | ---: | ---: | ---: |
| 0.5 | 5% | 10% | 5% |
| 0.2 | 5% | 25% | 5% |

For congestion, assume free-flow one-way travel time is 20 minutes and each additional vehicle adds 0.0008 minutes of average delay. At 30,000 vehicles, one-way time is about 44 minutes; at 50,000 vehicles, it is about 60 minutes. More vehicles mean longer average commutes, but each driver bears only their own time, not the delay imposed on others (author's linear congestion calculation).

## Figures

<figure>
  <svg role="img" aria-labelledby="fig-spatial-mech-title fig-spatial-mech-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-spatial-mech-title">Mechanism chain from rent gradient to commuting cost</title>
    <desc id="fig-spatial-mech-desc">An employment centre draws households closer and raises central rent; moving outward lowers rent but raises commuting cost; the two offset at spatial equilibrium, and city radius equals the rent difference divided by the rent gradient. Teaching mechanism figure.</desc>
    <rect x="14" y="44" width="132" height="78" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="26" y="68" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Employment centre</text>
    <text x="26" y="90" font-size="10" fill="var(--muted)" font-family="inherit">Jobs and amenities cluster</text>
    <text x="26" y="108" font-size="10" fill="var(--muted)" font-family="inherit">Households want to be close</text>
    <rect x="164" y="44" width="132" height="78" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="68" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Rent rises</text>
    <text x="176" y="90" font-size="10" fill="var(--muted)" font-family="inherit">Centre: CNY 4,000/m²</text>
    <text x="176" y="108" font-size="10" fill="var(--muted)" font-family="inherit">Edge: CNY 500/m²</text>
    <rect x="314" y="44" width="132" height="78" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="326" y="68" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Commuting cost rises</text>
    <text x="326" y="90" font-size="10" fill="var(--muted)" font-family="inherit">Longer distance, more fare and time</text>
    <text x="326" y="108" font-size="10" fill="var(--muted)" font-family="inherit">Edge households bear more</text>
    <line x1="146" y1="83" x2="164" y2="83" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="83" x2="314" y2="83" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="148" width="432" height="54" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="172" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Spatial equilibrium: net locational cost tends to equalise</text>
    <text x="28" y="192" font-size="10" fill="var(--muted)" font-family="inherit">Rent saved = extra commuting and time cost; households choose locations between them.</text>
    <rect x="14" y="220" width="432" height="54" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="28" y="244" font-size="10.5" fill="var(--text)" font-family="inherit">City radius: centre-edge rent difference ÷ rent gradient</text>
    <text x="28" y="264" font-size="10" fill="var(--muted)" font-family="inherit">(4,000 − 500) ÷ 350 = 10 km; teaching assumptions, not city statistics.</text>
  </svg>
  <figcaption>Figure 1: Mechanism chain from rent gradient to commuting cost. An employment centre raises central rent; moving outward lowers rent but raises commuting cost. The two offset at spatial equilibrium, and city radius equals the rent difference divided by the gradient. Teaching mechanism, with assumed numbers.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-spatial-example-title fig-spatial-example-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-spatial-example-title">Housing supply elasticity worked example</title>
    <desc id="fig-spatial-example-desc">A city of 10,000 households faces a 5% demand increase of 500 households; supply elasticity 0.5 requires a 10% price rise and elasticity 0.2 requires 25%, while both deliver 5% more housing. Units: households and percent; teaching example.</desc>
    <rect x="14" y="40" width="432" height="42" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="66" font-size="10.5" fill="var(--text)" font-family="inherit">Start: 10,000 households; demand +5% = 500 households</text>
    <rect x="14" y="96" width="204" height="122" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="120" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">High elasticity ε = 0.5</text>
    <text x="28" y="144" font-size="10" fill="var(--muted)" font-family="inherit">Price +10%</text>
    <text x="28" y="164" font-size="10" fill="var(--muted)" font-family="inherit">New housing 5% = 500 units</text>
    <text x="28" y="184" font-size="10" fill="var(--muted)" font-family="inherit">More supply absorbs demand</text>
    <rect x="242" y="96" width="204" height="122" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="120" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Low elasticity ε = 0.2</text>
    <text x="256" y="144" font-size="10" fill="var(--muted)" font-family="inherit">Price +25%</text>
    <text x="256" y="164" font-size="10" fill="var(--muted)" font-family="inherit">New housing still 5% = 500 units</text>
    <text x="256" y="184" font-size="10" fill="var(--muted)" font-family="inherit">More demand goes into price</text>
    <text x="70" y="250" font-size="10" fill="var(--muted)" font-family="inherit">The same 500-unit demand increase produces a 15-percentage-point difference in price growth.</text>
    <text x="70" y="274" font-size="10" fill="var(--muted)" font-family="inherit">Units: households and percent; teaching assumptions, not city data.</text>
  </svg>
  <figcaption>Figure 2: Housing supply elasticity worked example. A city of 10,000 households faces a 5% demand increase of 500 households; elasticity 0.5 requires a 10% price rise, elasticity 0.2 requires 25%, and both deliver 5% more housing. Units: households and percent; numbers are teaching assumptions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-spatial-compare-title fig-spatial-compare-desc" viewBox="0 0 460 320" width="100%">
    <title id="fig-spatial-compare-title">Price response under high and low housing supply elasticity</title>
    <desc id="fig-spatial-compare-desc">With the same 5% increase in housing demand, a high-elasticity city raises prices 10% and a low-elasticity city 25%; high elasticity accommodates growth, while low elasticity turns more of it into rent. Teaching comparison.</desc>
    <rect x="14" y="38" width="204" height="160" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="62" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">High supply elasticity</text>
    <text x="28" y="84" font-size="9.6" fill="var(--muted)" font-family="inherit">Looser land and construction constraints</text>
    <line x1="34" y1="168" x2="188" y2="168" stroke="var(--border)" stroke-width="1"></line>
    <rect x="48" y="124" width="34" height="44" fill="var(--accent)" opacity="0.7"></rect>
    <rect x="112" y="108" width="34" height="60" fill="var(--accent)" opacity="0.45"></rect>
    <text x="65" y="116" font-size="9" text-anchor="middle" fill="var(--text)" font-family="inherit">Demand</text>
    <text x="129" y="100" font-size="9" text-anchor="middle" fill="var(--text)" font-family="inherit">Supply</text>
    <text x="28" y="190" font-size="10" fill="var(--muted)" font-family="inherit">Price +10%; new supply +5%</text>
    <rect x="242" y="38" width="204" height="160" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="62" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Low supply elasticity</text>
    <text x="256" y="84" font-size="9.6" fill="var(--muted)" font-family="inherit">Tighter land and construction constraints</text>
    <line x1="262" y1="168" x2="416" y2="168" stroke="var(--border)" stroke-width="1"></line>
    <rect x="276" y="112" width="34" height="56" fill="var(--accent)" opacity="0.7"></rect>
    <rect x="340" y="90" width="34" height="78" fill="var(--accent)" opacity="0.45"></rect>
    <text x="293" y="104" font-size="9" text-anchor="middle" fill="var(--text)" font-family="inherit">Demand</text>
    <text x="357" y="82" font-size="9" text-anchor="middle" fill="var(--text)" font-family="inherit">Supply</text>
    <text x="256" y="190" font-size="10" fill="var(--muted)" font-family="inherit">Price +25%; new supply still +5%</text>
    <rect x="14" y="238" width="432" height="58" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="262" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">The same demand shock splits differently between price and space</text>
    <text x="28" y="282" font-size="10" fill="var(--muted)" font-family="inherit">Low elasticity is not automatic evidence of market failure; it may reflect infrastructure, ecology or community constraints.</text>
  </svg>
  <figcaption>Figure 3: Price response under high and low housing supply elasticity. With the same 5% demand increase, a high-elasticity city raises prices 10% and a low-elasticity city 25%; high elasticity accommodates growth, while low elasticity turns more of it into rent. Teaching comparison, with assumed numbers.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-spatial-boundary-title fig-spatial-boundary-desc" viewBox="0 0 460 340" width="100%">
    <title id="fig-spatial-boundary-title">Six boundaries of the urban spatial model</title>
    <desc id="fig-spatial-boundary-desc">Check whether employment is truly monocentric, land rights are enforceable, commuting cost is complete, housing supply is constrained, transport investment induces new trips, and distributional effects are ignored; any change alters rent and supply conclusions. Teaching boundary list.</desc>
    <rect x="14" y="34" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="58" font-size="10.3" fill="var(--text)" font-family="inherit">1. Is employment really monocentric? Polycentres and remote work change commutes</text>
    <rect x="14" y="80" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="104" font-size="10.3" fill="var(--text)" font-family="inherit">2. Are land rights enforceable? Rationing rules can replace the price signal</text>
    <rect x="14" y="126" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="150" font-size="10.3" fill="var(--text)" font-family="inherit">3. Is commuting cost complete? Time, transfers, reliability and crowding all count</text>
    <rect x="14" y="172" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="196" font-size="10.3" fill="var(--text)" font-family="inherit">4. What constrains housing supply? Land, floor limits, construction lags and opposition</text>
    <rect x="14" y="218" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="242" font-size="10.3" fill="var(--text)" font-family="inherit">5. Can transport investment induce new trips? Short-run relief is not long-run relief</text>
    <rect x="14" y="264" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="288" font-size="10.3" fill="var(--text)" font-family="inherit">6. Are distributional effects visible? Low-income households may bear longer commutes</text>
    <text x="28" y="326" font-size="10" fill="var(--muted)" font-family="inherit">All six change the conclusion; average rent and average commute are not a complete welfare test.</text>
  </svg>
  <figcaption>Figure 4: Six boundaries of the urban spatial model. Employment structure, land rights, commuting-cost measurement, housing constraints, induced transport demand and distributional effects change the conclusion; this is a teaching boundary list, not a planning brief.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-044-urbangrowth-5-en-t wbf-eco-044-urbangrowth-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-044-urbangrowth-5-en-t">Urban population growth: five countries (1990–2024)</title>
<desc id="wbf-eco-044-urbangrowth-5-en-d">World Bank annual urban population growth rate; complete annual observations for five countries from 1990 to 2024 (35 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,180.8 53.2,104.4 64.4,133.0 75.5,135.1 86.7,137.6 97.9,138.7 109.1,56.7 120.2,64.4 131.4,70.9 142.6,79.5 153.8,69.4 164.9,107.9 176.1,98.0 187.3,102.3 198.5,120.6 209.6,123.2 220.8,118.5 232.0,110.4 243.2,140.1 254.4,127.5 265.5,155.9 276.7,62.3 287.9,134.0 299.1,129.9 310.2,139.1 321.4,126.4 332.6,132.0 343.8,138.0 354.9,149.6 366.1,156.1 377.3,177.7 388.5,165.7 399.6,199.2 410.8,209.6 422.0,208.0"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,137.7 53.2,138.1 64.4,139.4 75.5,140.9 86.7,142.8 97.9,143.7 109.1,143.9 120.2,144.3 131.4,144.4 142.6,144.4 153.8,143.8 164.9,142.6 176.1,142.8 187.3,143.4 198.5,143.0 209.6,143.9 220.8,144.7 232.0,145.4 243.2,146.5 254.4,145.6 265.5,144.8 276.7,147.6 287.9,154.1 299.1,155.1 310.2,157.4 321.4,159.6 332.6,160.0 343.8,161.1 354.9,163.2 366.1,165.1 377.3,167.3 388.5,171.8 399.6,173.0 410.8,170.7 422.0,170.8"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,180.7 53.2,172.8 64.4,168.7 75.5,168.6 86.7,170.0 97.9,170.5 109.1,171.4 120.2,171.2 131.4,173.7 142.6,176.4 153.8,179.9 164.9,184.3 176.1,186.0 187.3,188.1 198.5,186.7 209.6,187.5 220.8,187.2 232.0,188.7 243.2,190.1 254.4,193.5 265.5,196.0 276.7,198.2 287.9,198.3 299.1,199.8 310.2,199.2 321.4,199.7 332.6,200.7 343.8,204.1 354.9,207.9 366.1,210.9 377.3,213.3 388.5,215.3 399.6,203.4 410.8,195.8 422.0,191.5"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,147.3 53.2,149.4 64.4,151.9 75.5,155.1 86.7,157.5 97.9,157.8 109.1,157.1 120.2,154.1 131.4,151.2 142.6,153.4 153.8,161.2 164.9,168.6 176.1,172.1 187.3,175.1 198.5,177.7 209.6,179.5 220.8,181.2 232.0,182.9 243.2,184.6 254.4,186.4 265.5,187.7 276.7,188.3 287.9,188.5 299.1,188.7 310.2,189.0 321.4,189.6 332.6,190.6 343.8,191.8 354.9,193.2 366.1,194.3 377.3,196.5 388.5,201.0 399.6,203.2 410.8,200.6 422.0,199.9"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,82.7 53.2,86.0 64.4,87.6 75.5,87.6 86.7,88.4 97.9,89.1 109.1,90.4 120.2,91.3 131.4,91.7 142.6,91.7 153.8,91.3 164.9,90.8 176.1,90.8 187.3,91.1 198.5,91.4 209.6,92.2 220.8,93.8 232.0,97.0 243.2,97.2 254.4,97.9 265.5,98.4 276.7,99.0 287.9,100.5 299.1,102.8 310.2,105.5 321.4,109.1 332.6,111.5 343.8,113.2 354.9,117.1 366.1,120.9 377.3,123.3 388.5,124.8 399.6,125.4 410.8,125.8 422.0,126.7"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">6.3 % per year</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-0.3 % per year</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">India</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">United States</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Brazil</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">Nigeria</text>
</svg>
  <figcaption>Figure 5: Urban population growth: five countries (1990–2024). Unit: % per year; sample: 5 countries, complete annual series from 1990 to 2024, 35 annual observations (China, India, United States, Brazil, Nigeria); Source: World Bank Open Data (SP.URB.GROW), see source [13]; reproducible data table: docs/data-verification/wb-eco-044-urbangrowth.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-044-urban-population-6-en-t wbf-eco-044-urban-population-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-044-urban-population-6-en-t">Urban population: five countries (1960–2025)</title>
<desc id="wbf-eco-044-urban-population-6-en-d">World Bank annual urban population series converted to hundreds of millions of people; complete annual observations for five countries from 1960 to 2025 (66 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,201.5 47.8,202.3 53.7,204.4 59.5,204.5 65.4,202.2 71.2,202.0 77.1,201.5 82.9,201.1 88.8,200.6 94.6,200.1 100.5,199.6 106.3,199.0 112.2,198.6 118.0,197.9 123.8,197.4 129.7,196.6 135.5,196.0 141.4,195.4 147.2,194.3 153.1,192.1 158.9,190.9 164.8,189.1 170.6,187.8 176.5,185.3 182.3,182.2 188.2,180.3 194.0,178.0 199.8,175.7 205.7,173.9 211.5,172.3 217.4,171.5 223.2,169.3 229.1,167.5 234.9,165.7 240.8,163.9 246.6,162.1 252.5,158.2 258.3,154.4 264.2,150.4 270.0,146.6 275.8,142.2 281.7,138.7 287.5,134.9 293.4,130.9 299.2,127.5 305.1,124.0 310.9,120.2 316.8,116.0 322.6,112.8 328.5,109.0 334.3,106.3 340.2,99.3 346.0,95.4 351.8,91.1 357.7,87.1 363.5,82.4 369.4,77.8 375.2,73.3 381.1,69.4 386.9,65.8 392.8,63.3 398.6,60.1 404.5,58.9 410.3,58.3 416.2,57.5 422.0,56.7"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,202.4 47.8,201.9 53.7,201.4 59.5,200.9 65.4,200.4 71.2,199.9 77.1,199.5 82.9,199.1 88.8,198.7 94.6,198.4 100.5,198.0 106.3,197.7 112.2,197.4 118.0,197.1 123.8,196.8 129.7,196.5 135.5,196.3 141.4,196.0 147.2,195.6 153.1,195.3 158.9,195.0 164.8,194.7 170.6,194.3 176.5,194.0 182.3,193.7 188.2,193.3 194.0,193.0 199.8,192.6 205.7,192.2 211.5,191.8 217.4,191.3 223.2,190.7 229.1,190.1 234.9,189.4 240.8,188.8 246.6,188.1 252.5,187.5 258.3,186.8 264.2,186.2 270.0,185.5 275.8,185.0 281.7,184.4 287.5,183.9 293.4,183.5 299.2,183.0 305.1,182.5 310.9,181.9 316.8,181.5 322.6,181.0 328.5,180.6 334.3,180.2 340.2,179.8 346.0,179.5 351.8,179.1 357.7,178.8 363.5,178.4 369.4,178.1 375.2,177.8 381.1,177.6 386.9,177.5 392.8,177.4 398.6,177.3 404.5,177.0 410.3,176.6 416.2,176.1 422.0,175.8"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,214.6 47.8,214.3 53.7,214.1 59.5,213.8 65.4,213.5 71.2,213.3 77.1,213.0 82.9,212.7 88.8,212.4 94.6,212.1 100.5,211.8 106.3,211.4 112.2,211.0 118.0,210.6 123.8,210.3 129.7,210.0 135.5,209.8 141.4,209.6 147.2,209.5 153.1,209.3 158.9,209.2 164.8,209.1 170.6,208.9 176.5,208.8 182.3,208.7 188.2,208.5 194.0,208.4 199.8,208.3 205.7,208.2 211.5,208.1 217.4,208.0 223.2,207.9 229.1,207.8 234.9,207.7 240.8,207.7 246.6,207.6 252.5,207.5 258.3,207.5 264.2,207.4 270.0,207.3 275.8,207.3 281.7,207.1 287.5,206.7 293.4,206.3 299.2,205.8 305.1,205.4 310.9,205.1 316.8,204.9 322.6,204.6 328.5,204.4 334.3,204.3 340.2,204.3 346.0,204.3 351.8,204.3 357.7,204.3 363.5,204.3 369.4,204.3 375.2,204.3 381.1,204.3 386.9,204.3 392.8,204.3 398.6,204.4 404.5,204.5 410.3,204.6 416.2,204.6 422.0,204.7"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,215.3 47.8,215.2 53.7,215.0 59.5,214.8 65.4,214.7 71.2,214.5 77.1,214.4 82.9,214.3 88.8,214.2 94.6,214.1 100.5,214.0 106.3,214.0 112.2,213.9 118.0,213.9 123.8,213.9 129.7,213.9 135.5,214.0 141.4,214.0 147.2,214.0 153.1,214.0 158.9,214.0 164.8,213.9 170.6,214.0 176.5,214.0 182.3,214.0 188.2,214.0 194.0,214.0 199.8,214.0 205.7,214.0 211.5,213.9 217.4,213.8 223.2,213.7 229.1,213.6 234.9,213.5 240.8,213.5 246.6,213.5 252.5,213.4 258.3,213.4 264.2,213.4 270.0,213.4 275.8,213.4 281.7,213.4 287.5,213.3 293.4,213.3 299.2,213.3 305.1,213.3 310.9,213.3 316.8,213.3 322.6,213.4 328.5,213.4 334.3,213.4 340.2,213.6 346.0,213.6 351.8,213.5 357.7,213.5 363.5,213.4 369.4,213.2 375.2,213.2 381.1,213.1 386.9,213.1 392.8,213.0 398.6,213.0 404.5,213.0 410.3,212.9 416.2,212.9 422.0,212.9"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,211.1 47.8,210.7 53.7,210.3 59.5,209.8 65.4,209.3 71.2,208.8 77.1,208.3 82.9,207.7 88.8,207.1 94.6,206.5 100.5,205.8 106.3,205.1 112.2,204.4 118.0,203.5 123.8,202.6 129.7,201.6 135.5,200.5 141.4,199.4 147.2,198.3 153.1,197.2 158.9,196.1 164.8,195.0 170.6,194.0 176.5,193.0 182.3,191.9 188.2,190.9 194.0,189.8 199.8,188.7 205.7,187.6 211.5,186.5 217.4,185.3 223.2,184.1 229.1,182.9 234.9,181.7 240.8,180.4 246.6,179.2 252.5,177.9 258.3,176.6 264.2,175.2 270.0,173.9 275.8,172.4 281.7,170.9 287.5,169.4 293.4,167.8 299.2,166.2 305.1,164.6 310.9,162.9 316.8,161.2 322.6,159.5 328.5,157.7 334.3,155.8 340.2,154.0 346.0,152.3 351.8,150.6 357.7,148.9 363.5,147.2 369.4,145.5 375.2,143.8 381.1,142.1 386.9,140.4 392.8,138.8 398.6,137.3 404.5,135.8 410.3,134.2 416.2,132.5 422.0,130.9"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">10 100 million people</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-0.2 100 million people</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1960</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 6: Urban population: five countries (1960–2025). Unit: 100 million people; sample: 5 countries, complete annual series from 1960 to 2025, 66 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (SP.URB.TOTL), see source [14]; reproducible data table: docs/data-verification/wb-eco-044-urban-population.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-044-largest-city-share-7-en-t wbf-eco-044-largest-city-share-7-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-044-largest-city-share-7-en-t">Population in the largest city (% of urban population): five countries (1960–2025)</title>
<desc id="wbf-eco-044-largest-city-share-7-en-d">World Bank annual share of urban population living in the largest city; complete annual observations for five countries from 1960 to 2025 (66 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,203.2 47.8,202.8 53.7,200.5 59.5,200.9 65.4,204.2 71.2,204.3 77.1,205.0 82.9,205.7 88.8,206.5 94.6,207.3 100.5,208.0 106.3,208.7 112.2,209.3 118.0,210.1 123.8,210.7 129.7,211.5 135.5,212.1 141.4,212.6 147.2,213.1 153.1,213.7 158.9,213.7 164.8,214.0 170.6,214.0 176.5,214.4 182.3,215.0 188.2,215.0 194.0,215.2 199.8,215.3 205.7,215.3 211.5,215.2 217.4,214.8 223.2,214.7 229.1,214.4 234.9,214.1 240.8,213.8 246.6,213.5 252.5,213.6 258.3,213.7 264.2,213.7 270.0,213.7 275.8,213.8 281.7,213.8 287.5,213.9 293.4,214.0 299.2,214.1 305.1,214.1 310.9,214.1 316.8,214.2 322.6,214.1 328.5,214.0 334.3,213.9 340.2,214.3 346.0,214.3 351.8,214.3 357.7,214.4 363.5,214.4 369.4,214.5 375.2,214.5 381.1,214.4 386.9,214.4 392.8,214.2 398.6,214.1 404.5,213.8 410.3,213.5 416.2,213.2 422.0,212.9"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,173.3 47.8,173.8 53.7,174.3 59.5,174.7 65.4,175.0 71.2,175.3 77.1,175.4 82.9,175.5 88.8,175.5 94.6,175.4 100.5,175.6 106.3,176.5 112.2,177.3 118.0,178.0 123.8,178.7 129.7,179.4 135.5,180.0 141.4,180.7 147.2,181.5 153.1,182.2 158.9,182.8 164.8,183.1 170.6,183.5 176.5,183.8 182.3,184.2 188.2,184.5 194.0,184.9 199.8,185.3 205.7,185.7 211.5,186.1 217.4,186.5 223.2,186.8 229.1,187.1 234.9,187.5 240.8,187.8 246.6,188.1 252.5,188.4 258.3,188.7 264.2,188.9 270.0,189.1 275.8,189.4 281.7,189.8 287.5,190.1 293.4,190.5 299.2,190.8 305.1,191.1 310.9,191.5 316.8,191.8 322.6,192.1 328.5,192.3 334.3,192.5 340.2,192.7 346.0,192.9 351.8,193.0 357.7,193.2 363.5,193.3 369.4,193.5 375.2,193.6 381.1,193.6 386.9,193.8 392.8,193.9 398.6,193.9 404.5,194.0 410.3,194.2 416.2,194.4 422.0,194.4"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,88.0 47.8,85.9 53.7,83.8 59.5,81.6 65.4,79.2 71.2,76.9 77.1,75.5 82.9,74.8 88.8,74.1 94.6,73.4 100.5,72.6 106.3,73.7 112.2,73.8 118.0,73.9 123.8,73.4 129.7,72.2 135.5,71.5 141.4,71.0 147.2,70.4 153.1,69.8 158.9,69.0 164.8,68.4 170.6,67.8 176.5,67.2 182.3,66.6 188.2,65.9 194.0,64.8 199.8,63.5 205.7,62.1 211.5,60.7 217.4,59.1 223.2,58.7 229.1,58.6 234.9,58.4 240.8,58.2 246.6,57.9 252.5,57.6 258.3,57.4 264.2,57.2 270.0,56.9 275.8,56.7 281.7,57.2 287.5,59.4 293.4,62.5 299.2,65.3 305.1,67.3 310.9,68.5 316.8,69.6 322.6,70.4 328.5,70.8 334.3,70.6 340.2,70.3 346.0,70.0 351.8,69.7 357.7,69.3 363.5,69.0 369.4,68.8 375.2,68.6 381.1,68.2 386.9,68.3 392.8,68.1 398.6,67.7 404.5,67.5 410.3,67.2 416.2,67.0 422.0,66.8"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,199.7 47.8,200.2 53.7,200.7 59.5,201.2 65.4,201.6 71.2,202.1 77.1,202.5 82.9,202.8 88.8,203.1 94.6,203.4 100.5,203.5 106.3,203.7 112.2,204.0 118.0,204.2 123.8,204.3 129.7,204.4 135.5,204.4 141.4,204.5 147.2,204.6 153.1,204.7 158.9,204.9 164.8,204.9 170.6,204.9 176.5,204.9 182.3,204.8 188.2,204.7 194.0,204.4 199.8,203.0 205.7,203.3 211.5,202.5 217.4,202.4 223.2,202.4 229.1,202.5 234.9,202.6 240.8,202.6 246.6,202.7 252.5,202.9 258.3,203.1 264.2,203.3 270.0,203.5 275.8,203.6 281.7,203.6 287.5,203.6 293.4,203.7 299.2,203.7 305.1,203.6 310.9,203.5 316.8,203.4 322.6,203.3 328.5,203.1 334.3,203.0 340.2,202.4 346.0,202.4 351.8,202.4 357.7,202.5 363.5,202.6 369.4,202.8 375.2,202.9 381.1,202.9 386.9,203.0 392.8,203.0 398.6,203.0 404.5,203.0 410.3,203.1 416.2,203.2 422.0,203.2"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,191.5 47.8,191.7 53.7,192.0 59.5,192.4 65.4,192.8 71.2,193.2 77.1,193.6 82.9,194.0 88.8,194.4 94.6,194.8 100.5,195.2 106.3,195.7 112.2,196.2 118.0,196.8 123.8,197.5 129.7,198.2 135.5,198.9 141.4,199.5 147.2,200.1 153.1,200.7 158.9,200.8 164.8,200.9 170.6,201.0 176.5,201.1 182.3,201.2 188.2,201.2 194.0,201.3 199.8,201.3 205.7,201.3 211.5,201.3 217.4,201.4 223.2,201.4 229.1,201.5 234.9,201.5 240.8,201.6 246.6,201.6 252.5,201.6 258.3,201.6 264.2,201.6 270.0,201.7 275.8,201.7 281.7,201.9 287.5,201.9 293.4,201.7 299.2,201.6 305.1,201.5 310.9,201.3 316.8,201.2 322.6,201.0 328.5,200.8 334.3,200.7 340.2,200.5 346.0,200.2 351.8,200.0 357.7,199.7 363.5,199.4 369.4,199.0 375.2,198.7 381.1,198.3 386.9,198.0 392.8,197.7 398.6,197.3 404.5,196.9 410.3,196.6 416.2,196.4 422.0,196.1"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">37.1 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">0.3 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1960</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 7: Population in the largest city (% of urban population): five countries (1960–2025). Unit: %; sample: 5 countries, complete annual series from 1960 to 2025, 66 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (EN.URB.LCTY.UR.ZS), see source [15]; reproducible data table: docs/data-verification/wb-eco-044-largest-city-share.csv.</figcaption>
</figure>

## Common mistakes

**"High rent is just speculation."** Rent first reflects accessibility and scarcity: land near jobs, schools, transport and public services attracts higher bids. Speculation can amplify swings, but it does not explain the basic shape of a rent gradient[1].

**"Higher supply elasticity is always better."** High elasticity can damp price growth, but it can also push the city toward low-density expansion and raise infrastructure, commuting and ecological costs[2]. Elasticity is a condition, not a single objective.

**"Congestion charging is just another tax."** The external cost comes from the time each vehicle adds to everyone else's trip; charging puts that cost back into the travel decision. How the revenue is used and whether public transport is available determines the equity outcome (author's assessment).

### Decision sheet: Rent gradient and city radius, Commuting cost and congestion externality and Housing supply elasticity and spatial expansion on one table

This sheet does not repeat the definition of “Land, Commuting and Housing: The Price Ledger of Spatial Equilibrium”. It puts “Rent gradient and city radius”, “Commuting cost and congestion externality” and “Housing supply elasticity and spatial expansion” on one table. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion. Start with a testable question: within one observable quarter to a year, which change in Rent gradient and city radius would move Housing supply elasticity and spatial expansion? Without a constraint, a horizon and an observable result, any ranking is only an opinion.

Pin down the scope of Rent gradient and city radius first. Is it a level, a ratio, an index or a nominal amount? Is the denominator output, population, assets or turnover; which base year; where is the line between Rent gradient and city radius and Commuting cost and congestion externality? “"High rent is just speculation."” is usually not a factual error but two scopes compressed into one word. Write the denominator before comparing highs and lows.

Then write the transmission from Commuting cost and congestion externality to Housing supply elasticity and spatial expansion. A set of decisions comes first, then a price, quantity or institutional channel, and only then the outcome the article cares about. Each step must say who changed what under which constraint and how long it takes to appear; an arrow without nodes is not a mechanism.

ECO-044: Put the worked example back on the sheet: copy the original values, units and base period, recompute once, then change one parameter and see whether the result flips. If the direction contradicts the text, check the denominator and the timing before changing the conclusion; if a different parameter set reverses it, record the switch as the boundary.

ECO-044: Write the refutation. If Rent gradient and city radius rises and Housing supply elasticity and spatial expansion does not move as expected, Commuting cost and congestion externality may be blocked by institutions, lags or measurement error; if a key number in the example crosses a threshold, downgrade the ranking to a scenario.

ECO-044: Bring the institution back. Rent gradient and city radius is not a natural constant: its statistical scope, coverage and enforcement rules change with the regime, and the same number can imply different incentives. Before a cross-market comparison, confirm that numerator, denominator and rules are the same; otherwise present the cases side by side, not as a ranking.

ECO-044: If only one line can survive, keep the threshold for Housing supply elasticity and spatial expansion: name an observable number or date and say what result would make you rewrite the judgment. Compress the rest, but not this line; it is what turns the sheet into a decision tool rather than an after-the-fact summary.

ECO-044: This sheet is not a one-off exercise. Whenever a new number appears, return to the Rent gradient and city radius or Housing supply elasticity and spatial expansion cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

ECO-044: When archiving the sheet for “Land, Commuting and Housing: The Price Ledger of Spatial Equilibrium”, write the Rent gradient and city radius and Housing supply elasticity and spatial expansion headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

ECO-044: How to use the source: see the full citation at the end of the article. It supports the definition or scope at that point, not the worked example. Cite author, title, year and access date in full, and do not treat a background source as evidence.

## Related

- **ECO-028 Cities, Regions and Space** provides the broad framework of agglomeration, housing, transport and regional structure; this article turns rent gradients, commuting costs and supply elasticity into a calculable price ledger.
- **ECO-029 Environment, Energy and Agriculture** connects land expansion and commuting to environmental external costs; spatial policy cannot look at housing prices alone.
- **ECO-038 Externalities, Pigouvian Taxes and Cap-and-Trade** treats congestion pricing as an urban case of externality pricing, where road capacity and alternatives shape the result.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. Concept check: what three parts make up net locational cost in spatial equilibrium? Why can central rent be high and edge rent low while households still choose both locations?
2. Calculation: with central rent 5,000 CNY per square metre, edge rent 600, a rent gradient of 400 CNY per kilometre, what is the city radius? If the gradient falls to 300, what is the new radius?
3. Conditions: a city faces a 5% increase in housing demand, but land supply is tightly regulated and construction takes years. How might prices, commuting distance and low-density expansion change? Name two conditions that must be assessed together.
4. In 100 words, state the core metric in "Urban land and commuting: a spatial equilibrium price account", including its denominator and unit.
5. Write "Rent gradient and city radius" and "Commuting cost and congestion externality" as observable variables and name the time gap between them.
6. Find one rule change in "Housing supply elasticity and spatial expansion" and explain how it changes sample coverage.
7. In "Land, Commuting and Housing: The Price Ledger of Spatial Equilibrium": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Land, Commuting and Housing: The Price Ledger of Spatial Equilibrium": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Land, Commuting and Housing: The Price Ledger of Spatial Equilibrium": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Transfer.** Apply the mechanism of "Rent gradient and city radius" from "Land, Commuting and Housing: The Price Ledger of Spatial Equilibrium" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
11. **Source check.** Return to source [1], World Development Report 2009: Reshaping Economic Geography, and locate one checkable fact about "Rent gradient and city radius" used in "Land, Commuting and Housing: The Price Ledger of Spatial Equilibrium". Record its publication date and definition; if the figure were later revised, identify which conclusion in the article would need rewriting.
12. **Source check (advanced).** In "Land, Commuting and Housing: The Price Ledger of Spatial Equilibrium", which claim does registered core source [1] ("World Development Report 2009: Reshaping Economic Geography") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: ECO-028 Cities, Regions and Space provides the broad framework of agglomeration, housing, transport and regional structure; this article turns rent gradients, commuting costs and supply elasticity into a calculable pric…. Using the core concepts of "Land, Commuting and Housing: The Price Ledger of Spatial Equilibrium", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**12.** Reference answer: source [1] is World Bank, "World Development Report 2009: Reshaping Economic Geography" (https://documents.worldbank.org/en/publication/documents-reports/documentdetail/730971468139804495, accessed 2026-11-23), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: ECO-028 Cities, Regions and Space provides the broad framework of agglomeration, housing, transport and regional structure; this article turns rent gradients, commuting costs and supply elasticity into a calculable price ledger. In light of the article's core idea: Spatial equilibrium describes how households and firms choose locations, housing size and travel modes so that the net utility of different sites is roughly equalised: land near employment… Also state the boundary or counterexample: "High rent is just speculation." Rent first reflects accessibility and scarcity: land near jobs, schools, transport and public services attracts higher bids.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-044-01"></div>

<div data-photo="PH-ECO-044-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] World Bank | Used to check that economic geography is the spatial concentration and dispersion of production, people and living standards, and that accessibility, urban expansion and land institutions shape spatial outcomes; no city rent or commuting figure is presented as a statistic. |
| [2] OECD Publishing | Used to check that urban sprawl involves density, land consumption, transport and environmental costs, and that policy assessment must consider housing, commuting and infrastructure together; the text cites no specific city statistic. |
| [3] Our World in Data | Used to check that urbanization is the rising share of population living in urban areas, that countries define urban areas differently, and that comparisons should check definitions first; no global urbanization rate is presented as an observed value for a specific year. |
| [4] IMF | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Commercial service imports (current US$)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “110400:HOUSING, WATER, ELECTRICITY, GAS, AND OTHER FUELS” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “9060000:ACTUAL HOUSING, WATER, ELECTRICITY, GAS AND OTHER FUELS” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “9260000:INDIVIDUAL CONSUMPTION EXPENDITURE BY HOUSEHOLDS WITHOUT HOUSING” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Persons aged 15 to 29 years with adequate housing (% of persons aged 15 to 29 years with disability i.e. at least a lot of functional difficulty)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Persons aged 15 to 29 years with adequate housing (% of persons aged 15 to 29 years with any degree of functional difficulty)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [13] World Bank | Used to show long-run differences in urbanisation speed; urban population growth is not the same as built-up area expansion or housing demand and must be read with definitional and migration data. |
| [14] World Bank | Used to show the scale of urban population in five countries; urban population is a demographic measure and is not equivalent to urban land prices or commuting costs. |
| [15] World Bank | Used to show the share of urban population in the largest city; it reflects urban-system concentration and is not a causal estimate of zoning or commuting costs. |

## Sources

1. World Bank, *World Development Report 2009: Reshaping Economic Geography*. https://documents.worldbank.org/en/publication/documents-reports/documentdetail/730971468139804495
2. OECD, *Rethinking Urban Sprawl: Moving Towards Sustainable Cities*. https://doi.org/10.1787/9789264189881-en
3. Our World in Data, *Urbanization*. https://ourworldindata.org/urbanization
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm> (accessed 2026-11-25)
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/> (accessed 2026-11-25)
7. World Bank. *Commercial service imports (current US$) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/TM.VAL.SERV.CD.WT> (accessed 2026-12-19)
8. World Bank. *110400:HOUSING, WATER, ELECTRICITY, GAS, AND OTHER FUELS — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110400> (accessed 2026-12-19)
9. World Bank. *9060000:ACTUAL HOUSING, WATER, ELECTRICITY, GAS AND OTHER FUELS — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9060000> (accessed 2026-12-19)
10. World Bank. *9260000:INDIVIDUAL CONSUMPTION EXPENDITURE BY HOUSEHOLDS WITHOUT HOUSING — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9260000> (accessed 2026-12-19)
11. World Bank. *Persons aged 15 to 29 years with adequate housing (% of persons aged 15 to 29 years with disability i.e. at least a lot of functional difficulty) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ad_hsng_al_alot_dfcl_1529> (accessed 2026-12-19)
12. World Bank. *Persons aged 15 to 29 years with adequate housing (% of persons aged 15 to 29 years with any degree of functional difficulty) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ad_hsng_any_dfcl_1529> (accessed 2026-12-19)
13. World Bank. *World Bank Open Data indicator SP.URB.GROW: Urban population growth (annual %)*. World Bank. <https://data.worldbank.org/indicator/SP.URB.GROW> (accessed 2026-12-21)
14. World Bank. *World Bank Open Data indicator SP.URB.TOTL: Urban population*. World Bank. <https://data.worldbank.org/indicator/SP.URB.TOTL> (accessed 2026-12-21)
15. World Bank. *World Bank Open Data indicator EN.URB.LCTY.UR.ZS: Population in the largest city (% of urban population)*. World Bank. <https://data.worldbank.org/indicator/EN.URB.LCTY.UR.ZS> (accessed 2026-12-21)
