---
lang: en
title: 'Tariffs, Quotas and Trade Agreements: The Welfare Ledger of Trade Barriers'
slug: tariffs-quotas-trade-agreements-welfare-ledger
summary: >-
  Tariffs and quotas both raise domestic prices, but tariff revenue goes to the
  government while quota rents go to licence holders. Trade agreements lower
  barriers among members while retaining rules costs. The welfare ledger must
  separate consumer losses, producer gains, fiscal revenue and efficiency
  losses.
---


## Definition

A **tariff** is a tax on imported goods, levied as a percentage of value (ad valorem) or per unit (specific)[1]. An **import quota** limits the quantity that may be imported; the resulting price gap creates **quota rent**, whose recipient depends on how licences are allocated[1]. A **trade agreement** is a reciprocal arrangement in which two or more economies lower tariffs and non-tariff barriers; the World Trade Organization calls these regional trade agreements and requires members to notify them[2][3].

All three change the domestic price and quantity of imports, but the destination of the income and the administrative cost differ. This article uses "trade barrier" as the umbrella term and does not treat a tariff, a quota and an agreement as the same instrument.

## Intuition

An imported appliance lands at CNY 100. A 25% tariff raises the domestic price to CNY 125. At the free-trade price, domestic producers supply 200,000 units; at CNY 125 they supply 350,000. Consumers buy 850,000 instead of 1,000,000, and imports fall from 800,000 to 500,000. The extra money consumers pay does not vanish. It becomes producer gain, tariff revenue and an efficiency loss from distorted production and consumption.

A quota can also push the price to CNY 125, but it does not automatically generate government revenue. A quota licence worth CNY 25 per unit transfers that rent to whoever holds the licence. A trade agreement lowers tariffs among members, so the price may return to CNY 100; rules of origin, standards and customs procedures still impose costs.

## Formal expression

Under an ad valorem tariff, the domestic price is:

\[
P_d = P_w(1+t)
\]

where \(P_w\) is the landed price and \(t\) is the ad valorem rate. Imports equal domestic demand minus domestic supply:

\[
M = Q_d(P_d) - Q_s(P_d)
\]

Tariff revenue is:

\[
R_t = t P_w M
\]

A quota fixes imports at \(M_q\); the domestic price solves \(Q_d(P_d)-Q_s(P_d)=M_q\), and quota rent is:

\[
R_q = (P_d-P_w)M_q
\]

For a small country, competitive markets and linear supply and demand, the net welfare change of a tariff can be written as:

\[
\Delta W = \Delta PS + \Delta CS + R_t = -(A+B)
\]

where A is the production distortion and B the consumption distortion. Producer gain, consumer loss and tariff revenue net out as transfers, leaving the two triangles.

## Conditions

1. The effect depends on market structure and domestic competition. If domestic firms have market power, part of the tariff may become higher profit rather than more output (author's assessment).
2. The key quota issue is not the quantity cap itself but who receives the licences, whether they are tradable and where the rent goes[1].
3. Trade-agreement gains come from lower barriers among members, but rules of origin, sanitary standards and customs procedures change the effective cost[2][3].
4. Under the small-country assumption, domestic policy does not change the world price. A large country can affect the world price and gain or lose terms-of-trade benefits (author's assessment).
5. Adjustment costs are real: job losses, regional decline and retraining needs in import-competing sectors are not automatically offset by aggregate gains[1].
6. Tariffs and quotas can be replaced by non-tariff barriers; looking only at the tariff rate misses standards, licensing and state trading[1].

## Example and calculation

Assume a linear domestic market for small appliances with a landed price of CNY 100 per unit. Under free trade:

| Item | Free trade | 25% tariff |
| --- | ---: | ---: |
| Domestic price (CNY/unit) | 100 | 125 |
| Domestic supply (million units) | 20 | 35 |
| Domestic demand (million units) | 100 | 85 |
| Imports (million units) | 80 | 50 |

For a linear market with quantities in million units and prices in CNY per unit, the consumer-surplus loss is:

\[
25 \times 0.85 + \tfrac{1}{2}\times 25 \times 0.15 = 23.125
\]

The producer-surplus gain is:

\[
25 \times 0.20 + \tfrac{1}{2}\times 25 \times 0.15 = 6.875
\]

Tariff revenue is:

\[
25 \times 0.50 = 12.5
\]

The net welfare change is \(-23.125 + 6.875 + 12.5 = -3.75\) million CNY per year. The production and consumption distortions are CNY 1.875 million each, so their sum equals the net loss. These are teaching assumptions, not industry data.

With a 500,000-unit quota, the price is also CNY 125 and quota rent is \(25 \times 0.50 = 12.5\) million CNY. If licences are auctioned and the revenue enters the public budget, the ledger resembles the tariff. If licences are given free to domestic importers, the rent becomes private income. If foreign exporters administer a "voluntary export restraint", the rent goes abroad and the domestic net loss rises to CNY 16.25 million under the same supply-and-demand assumptions (author's calculation).

## Charts

<figure>
  <svg role="img" aria-labelledby="fig-tariff-mech-title fig-tariff-mech-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-tariff-mech-title">Mechanism chain from a 25% tariff to quantity changes</title>
    <desc id="fig-tariff-mech-desc">Landed price CNY 100; a 25% tariff raises the domestic price to CNY 125; domestic supply rises from 0.20 to 0.35 million units, demand falls from 1.00 to 0.85 million, and imports fall from 0.80 to 0.50 million. Teaching mechanism diagram.</desc>
    <rect x="14" y="48" width="120" height="74" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="26" y="72" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Landed price 100</text>
    <text x="26" y="94" font-size="10" fill="var(--muted)" font-family="inherit">Import cost basis</text>
    <text x="26" y="110" font-size="10" fill="var(--muted)" font-family="inherit">Before the tariff</text>
    <rect x="170" y="48" width="120" height="74" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="182" y="72" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Tariff 25%</text>
    <text x="182" y="94" font-size="10" fill="var(--muted)" font-family="inherit">Price wedge 25</text>
    <text x="182" y="110" font-size="10" fill="var(--muted)" font-family="inherit">Domestic price 125</text>
    <rect x="326" y="48" width="120" height="74" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="338" y="72" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Quantity response</text>
    <text x="338" y="94" font-size="10" fill="var(--muted)" font-family="inherit">Supply 0.20→0.35m</text>
    <text x="338" y="110" font-size="10" fill="var(--muted)" font-family="inherit">Demand 1.00→0.85m</text>
    <line x1="134" y1="85" x2="170" y2="85" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="290" y1="85" x2="326" y2="85" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="154" width="432" height="54" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="178" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Imports = demand − domestic supply</text>
    <text x="28" y="198" font-size="10" fill="var(--muted)" font-family="inherit">0.85 − 0.35 = 0.50m units; free trade: 1.00 − 0.20 = 0.80m</text>
    <rect x="14" y="226" width="432" height="52" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="28" y="250" font-size="10.5" fill="var(--text)" font-family="inherit">Welfare: consumer loss − producer gain − tariff revenue = net loss</text>
    <text x="28" y="268" font-size="10" fill="var(--muted)" font-family="inherit">A price wedge changes production, consumption and fiscal revenue at once.</text>
  </svg>
  <figcaption>Figure 1: The mechanism chain of a 25% tariff. A CNY 25 tariff on a CNY 100 landed price raises the domestic price to CNY 125; supply rises, demand falls and imports shrink. Teaching diagram with hypothetical numbers.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-tariff-welfare-title fig-tariff-welfare-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-tariff-welfare-title">Welfare decomposition in the 25% tariff example</title>
    <desc id="fig-tariff-welfare-desc">Consumer loss CNY 23.125 million, producer gain CNY 6.875 million, tariff revenue CNY 12.5 million, net welfare loss CNY 3.75 million; production and consumption distortions are CNY 1.875 million each. Units: million CNY per year; teaching example.</desc>
    <line x1="70" y1="224" x2="430" y2="224" stroke="var(--border)" stroke-width="1.2"></line>
    <rect x="92" y="46" width="58" height="178" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="184" y="171" width="58" height="53" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <rect x="276" y="128" width="58" height="96" fill="var(--surface)" stroke="var(--border)"></rect>
    <rect x="368" y="195" width="58" height="29" fill="var(--accent)" opacity="0.55"></rect>
    <g fill="var(--text)" font-size="10" font-family="inherit" text-anchor="middle">
      <text x="121" y="38">−23.125</text>
      <text x="213" y="163">+6.875</text>
      <text x="305" y="120">+12.5</text>
      <text x="397" y="187">−3.75</text>
      <text x="121" y="244">Consumer loss</text>
      <text x="213" y="244">Producer gain</text>
      <text x="305" y="244">Tariff revenue</text>
      <text x="397" y="244">Net welfare</text>
    </g>
    <text x="70" y="24" font-size="10.5" fill="var(--muted)" font-family="inherit">Million CNY per year; price 100→125, imports 0.80→0.50m units</text>
    <text x="70" y="286" font-size="10" fill="var(--muted)" font-family="inherit">Production distortion 1.875 + consumption distortion 1.875 = net loss 3.75. Teaching example.</text>
  </svg>
  <figcaption>Figure 2: Welfare decomposition in the 25% tariff example. The consumer loss is CNY 23.125 million, the producer gain CNY 6.875 million and tariff revenue CNY 12.5 million; the net loss is CNY 3.75 million, made up of two distortion triangles of CNY 1.875 million each. Units are million CNY per year; numbers are teaching assumptions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-tariff-compare-title fig-tariff-compare-desc" viewBox="0 0 460 320" width="100%">
    <title id="fig-tariff-compare-title">Tariffs, quotas and trade agreements compared</title>
    <desc id="fig-tariff-compare-desc">A 25% tariff and a 0.50 million-unit quota both raise the domestic price to CNY 125 and cut imports to 0.50 million; tariff revenue goes to the government, quota rent to licence holders, and a trade agreement lowers the member price to CNY 100 while retaining rules-of-origin and customs costs. Teaching comparison.</desc>
    <rect x="14" y="34" width="136" height="52" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="26" y="56" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">25% tariff</text>
    <text x="26" y="76" font-size="9.6" fill="var(--muted)" font-family="inherit">Price 125 / imports 0.50</text>
    <rect x="162" y="34" width="136" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="174" y="56" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">0.50m quota</text>
    <text x="174" y="76" font-size="9.6" fill="var(--muted)" font-family="inherit">Price 125 / imports 0.50</text>
    <rect x="310" y="34" width="136" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="322" y="56" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Agreement</text>
    <text x="322" y="76" font-size="9.6" fill="var(--muted)" font-family="inherit">Price 100 / imports 0.80</text>
    <rect x="14" y="104" width="136" height="86" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="126" font-size="10" fill="var(--muted)" font-family="inherit">Revenue to government</text>
    <text x="26" y="148" font-size="10" fill="var(--muted)" font-family="inherit">Tariff 12.5</text>
    <text x="26" y="170" font-size="10" fill="var(--muted)" font-family="inherit">Lower administrative cost</text>
    <rect x="162" y="104" width="136" height="86" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="174" y="126" font-size="10" fill="var(--muted)" font-family="inherit">Rent to licence holder</text>
    <text x="174" y="148" font-size="10" fill="var(--muted)" font-family="inherit">Quota rent 12.5</text>
    <text x="174" y="170" font-size="10" fill="var(--muted)" font-family="inherit">Allocation rule matters</text>
    <rect x="310" y="104" width="136" height="86" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="322" y="126" font-size="10" fill="var(--muted)" font-family="inherit">Zero tariff among members</text>
    <text x="322" y="148" font-size="10" fill="var(--muted)" font-family="inherit">Rules of origin</text>
    <text x="322" y="170" font-size="10" fill="var(--muted)" font-family="inherit">Customs and standards cost</text>
    <rect x="14" y="208" width="432" height="54" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="232" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">All restrict imports, but income destination and cost differ</text>
    <text x="28" y="251" font-size="10" fill="var(--muted)" font-family="inherit">If quota rent goes abroad, the domestic loss exceeds an equivalent tariff.</text>
    <rect x="14" y="276" width="432" height="34" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="297" font-size="10" fill="var(--muted)" font-family="inherit">An agreement lowers member barriers, not all non-tariff measures or adjustment costs.</text>
  </svg>
  <figcaption>Figure 3: Tariffs, quotas and trade agreements compared. A tariff and a quota can be equivalent in price and import volume but differ in who receives the income; an agreement lowers prices among members while retaining rules-of-origin, customs and standards costs. Teaching comparison; units are CNY per unit, million units and million CNY per year.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-tariff-boundary-title fig-tariff-boundary-desc" viewBox="0 0 460 340" width="100%">
    <title id="fig-tariff-boundary-title">Six boundaries for trade instruments</title>
    <desc id="fig-tariff-boundary-desc">Check market structure, quota-rent allocation, rules of origin, country size, adjustment costs and alternative non-tariff barriers; a change in any one alters the welfare conclusion of a tariff or quota. Teaching boundary checklist.</desc>
    <rect x="14" y="34" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="58" font-size="10.3" fill="var(--text)" font-family="inherit">1. Is domestic competition strong? With market power, a tariff may become profit</text>
    <rect x="14" y="80" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="104" font-size="10.3" fill="var(--text)" font-family="inherit">2. Who gets the quota rent? Auction, licence holder or foreign exporter</text>
    <rect x="14" y="126" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="150" font-size="10.3" fill="var(--text)" font-family="inherit">3. How strict are rules of origin? Stricter rules mean less real liberalisation</text>
    <rect x="14" y="172" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="196" font-size="10.3" fill="var(--text)" font-family="inherit">4. Is the country small? A large country shifts world prices and terms of trade</text>
    <rect x="14" y="218" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="242" font-size="10.3" fill="var(--text)" font-family="inherit">5. Are adjustment costs compensated? Job and regional losses are real</text>
    <rect x="14" y="264" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="288" font-size="10.3" fill="var(--text)" font-family="inherit">6. Is the barrier replaced by standards, licensing or customs procedures?</text>
    <text x="28" y="326" font-size="10" fill="var(--muted)" font-family="inherit">All six change the conclusion; the tariff rate is only one variable in trade policy.</text>
  </svg>
  <figcaption>Figure 4: Six boundaries for trade instruments. Market structure, quota-rent allocation, rules of origin, country size, adjustment costs and non-tariff barriers change the welfare conclusion; teaching boundary checklist, not a policy recommendation table.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-041-tariff-weighted-5-en-t wbf-eco-041-tariff-weighted-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-041-tariff-weighted-5-en-t">Weighted mean applied tariff, all products: five countries (2000–2011)</title>
<desc id="wbf-eco-041-tariff-weighted-5-en-d">World Bank trade-weighted average applied tariff rate on all products; complete annual observations for five countries from 2000 to 2011 (12 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,131.9 76.5,135.5 111.1,176.1 145.6,184.0 180.2,187.3 214.7,194.2 249.3,198.2 283.8,192.9 318.4,196.8 352.9,200.1 387.5,195.6 422.0,187.1"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,211.8 76.5,211.8 111.1,211.4 145.6,212.7 180.2,213.8 214.7,214.0 249.3,214.4 283.8,215.3 318.4,215.1 352.9,214.3 387.5,214.6 422.0,214.5"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,196.6 76.5,188.6 111.1,190.1 145.6,191.9 180.2,199.7 214.7,202.4 249.3,207.2 283.8,207.7 318.4,209.3 352.9,206.7 387.5,211.2 422.0,210.1"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,209.8 76.5,203.7 111.1,209.6 145.6,209.1 180.2,210.9 214.7,209.5 249.3,210.5 283.8,210.9 318.4,214.2 352.9,213.4 387.5,211.6 422.0,215.1"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,76.7 76.5,56.7 111.1,78.5 145.6,88.8 180.2,79.2 214.7,136.8 249.3,168.0 283.8,149.0 318.4,187.2 352.9,181.7 387.5,186.4 422.0,178.6"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">28.5 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-0.4 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2000</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2011</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 5: Weighted mean applied tariff, all products: five countries (2000–2011). Unit: %; sample: 5 countries, complete annual series from 2000 to 2011, 12 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (TM.TAX.MRCH.WM.AR.ZS), see source [13]; reproducible data table: docs/data-verification/wb-eco-041-tariff-weighted.csv.</figcaption>
</figure>

## Common mistakes

**"Foreign exporters always pay the tariff."** Only a large country that can push down the world price, or foreign firms that absorb the cost, bear part of it. In a small country, importers and consumers usually bear most of the tariff (author's assessment based on incidence logic).

**"A quota and an equivalent tariff are identical."** Price and quantity can match, but quota rent goes to a different recipient; free allocation gives the scarcity rent to licence holders[1].

**"A trade agreement means zero barriers."** An agreement lowers tariffs among members, but rules of origin, standards, customs procedures and exclusion lists still determine effective access[2][3].

### Decision sheet: Tariff price wedge and welfare decomposition, Allocation of quota rents and Rules cost of trade agreements on one table

This sheet does not repeat the definition of “Tariffs, Quotas and Trade Agreements: The Welfare Ledger of Trade Barriers”. It puts “Tariff price wedge and welfare decomposition”, “Allocation of quota rents” and “Rules cost of trade agreements” on one table. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion. Start with a testable question: within one observable quarter to a year, which change in Tariff price wedge and welfare decomposition would move Rules cost of trade agreements? Without a constraint, a horizon and an observable result, any ranking is only an opinion.

Pin down the scope of Tariff price wedge and welfare decomposition first. Is it a level, a ratio, an index or a nominal amount? Is the denominator output, population, assets or turnover; which base year; where is the line between Tariff price wedge and welfare decomposition and Allocation of quota rents? “"Foreign exporters always pay the tariff."” is usually not a factual error but two scopes compressed into one word. Write the denominator before comparing highs and lows.

Then write the transmission from Allocation of quota rents to Rules cost of trade agreements. A set of decisions comes first, then a price, quantity or institutional channel, and only then the outcome the article cares about. Each step must say who changed what under which constraint and how long it takes to appear; an arrow without nodes is not a mechanism.

ECO-041: Put the worked example back on the sheet: copy the original values, units and base period, recompute once, then change one parameter and see whether the result flips. If the direction contradicts the text, check the denominator and the timing before changing the conclusion; if a different parameter set reverses it, record the switch as the boundary.

ECO-041: Write the refutation. If Tariff price wedge and welfare decomposition rises and Rules cost of trade agreements does not move as expected, Allocation of quota rents may be blocked by institutions, lags or measurement error; if a key number in the example crosses a threshold, downgrade the ranking to a scenario.

ECO-041: Bring the institution back. Tariff price wedge and welfare decomposition is not a natural constant: its statistical scope, coverage and enforcement rules change with the regime, and the same number can imply different incentives. Before a cross-market comparison, confirm that numerator, denominator and rules are the same; otherwise present the cases side by side, not as a ranking.

ECO-041: If only one line can survive, keep the threshold for Rules cost of trade agreements: name an observable number or date and say what result would make you rewrite the judgment. Compress the rest, but not this line; it is what turns the sheet into a decision tool rather than an after-the-fact summary.

ECO-041: This sheet is not a one-off exercise. Whenever a new number appears, return to the Tariff price wedge and welfare decomposition or Rules cost of trade agreements cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

ECO-041: When archiving the sheet for “Tariffs, Quotas and Trade Agreements: The Welfare Ledger of Trade Barriers”, write the Tariff price wedge and welfare decomposition and Rules cost of trade agreements headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

ECO-041: How to use the source: see the full citation at the end of the article. It supports the definition or scope at that point, not the worked example. Cite author, title, year and access date in full, and do not treat a background source as evidence.

## Related

- **ECO-023 Comparative advantage and trade** explains opportunity cost and the gains from specialisation; this article explains how tariffs, quotas and agreements redistribute those gains.
- **ECO-009 Competition and monopoly** matters because domestic market power changes tariff incidence; the competitive-market assumption cannot be taken for granted.
- **ECO-032 China and the global economy** provides real-world context for trade friction, value chains and regional agreements.
- **ECO-040 Fiscal multipliers** connects because tariff revenue is a fiscal source, but efficiency losses and distributional effects cannot be read from revenue alone.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. Concept check: Does a tariff set a price or a quantity? Does a quota set a price or a quantity? How do quota rent and tariff revenue differ in who receives them?
2. Calculation: A landed price is CNY 80 and a 20% tariff applies. What is the domestic price? If domestic supply rises by 0.10 million units and demand falls by 0.12 million, how much do imports change? Use a linear approximation to estimate the net welfare loss.
3. Conditions: A country joins a customs union with very strict rules of origin and cumbersome customs procedures. Which costs can offset the price reduction from lower tariffs? Name two conditions that must be assessed together.
4. In 100 words, state the core metric in "Tariffs, Quotas and Trade Agreements: The Welfare Account of Trade Barriers", including its denominator and unit.
5. Write "Tariff price wedge and welfare decomposition" and "Allocation of quota rents" as observable variables and name the time gap between them.
6. Find one rule change in "Rules cost of trade agreements" and explain how it changes sample coverage.
7. In "Tariffs, Quotas and Trade Agreements: The Welfare Ledger of Trade Barriers": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Tariffs, Quotas and Trade Agreements: The Welfare Ledger of Trade Barriers": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Tariffs, Quotas and Trade Agreements: The Welfare Ledger of Trade Barriers": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Review checklist.** Design a three-item review checklist for this article: one item checks a date or unit, one checks whether the source on "Tariff price wedge and welfare decomposition" really supports the sentence, and one checks whether a counterfactual is falsifiable.
11. **Figure reading.** Examine Figure 1, "the figure": explain in your own words what the two compared items or variables mean, and identify the detail most likely to be misread as causation.
12. **Source check (advanced).** In "Tariffs, Quotas and Trade Agreements: The Welfare Ledger of Trade Barriers", which claim does registered core source [1] ("Principles of Economics 3e, 34.1 Protectionism: An Indirect Subsidy from Consumers to Producers") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: ECO-023 Comparative advantage and trade explains opportunity cost and the gains from specialisation; this article explains how tariffs, quotas and agreements redistribute those gains. Using the core concepts of "Tariffs, Quotas and Trade Agreements: The Welfare Ledger of Trade Barriers", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**12.** Reference answer: source [1] is OpenStax, "Principles of Economics 3e, 34.1 Protectionism: An Indirect Subsidy from Consumers to Producers" (https://openstax.org/books/principles-economics-3e/pages/34-1-protectionism-an-indirect-subsidy-from-consumers-to-producers, accessed 2026-11-23), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: ECO-023 Comparative advantage and trade explains opportunity cost and the gains from specialisation; this article explains how tariffs, quotas and agreements redistribute those gains. In light of the article's core idea: A tariff is a tax on imported goods, levied as a percentage of value (ad valorem) or per unit (specific)[1].  Also state the boundary or counterexample: "Foreign exporters always pay the tariff." Only a large country that can push down the world price, or foreign firms that absorb the cost, bear part of it.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-041-01"></div>

<div data-photo="PH-ECO-041-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Used to check the definitions of protectionism, tariffs, import quotas and non-tariff barriers, and how tariffs and quotas raise domestic prices, reduce imports and change surplus distribution; numbers are teaching examples. |
| [2] World Trade Organization | Used to check that tariffs are customs duties on imports, give local products a price advantage and raise government revenue, and to distinguish bound from applied rates; the text does not present one member rate as a universal level. |
| [3] World Trade Organization | Used to check that regional trade agreements are reciprocal preferential arrangements between two or more partners, constitute an exception to most-favoured-nation treatment and must be notified to the WTO; the text does not equate an agreement with zero barriers. |
| [4] IMF | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Adequacy of unemployment benefits and ALMP (% of total welfare of beneficiary households)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Current allocation - Supervising or managing entity (1=text in notes)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Current allocation - Modality (1=text in notes)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Current allocation - Total disbursements as of 12/2011 (USD millions)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Current allocation - Annual disbursements (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Oil rents (% of GDP)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [13] World Bank | Used to show changes in tariff levels around WTO accession; the weighted mean uses import weights and does not capture non-tariff barriers, rules of origin or effective protection. |

## Sources

1. OpenStax, *Principles of Economics 3e*, 34.1 Protectionism: An Indirect Subsidy from Consumers to Producers. https://openstax.org/books/principles-economics-3e/pages/34-1-protectionism-an-indirect-subsidy-from-consumers-to-producers
2. World Trade Organization, *Tariffs*. https://www.wto.org/english/tratop_e/tariffs_e/tariffs_e.htm
3. World Trade Organization, *Regional Trade Agreements*. https://www.wto.org/english/tratop_e/region_e/region_e.htm
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm> (accessed 2026-11-25)
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/> (accessed 2026-11-25)
7. World Bank. *Adequacy of unemployment benefits and ALMP (% of total welfare of beneficiary households) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/per_lm_alllm.adq_pop_tot> (accessed 2026-12-19)
8. World Bank. *Current allocation - Supervising or managing entity (1=text in notes) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/7.1_CURR.ALLOCATION.SE> (accessed 2026-12-19)
9. World Bank. *Current allocation - Modality (1=text in notes) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/7.11_CURR.ALLOCATION.MODALITY> (accessed 2026-12-19)
10. World Bank. *Current allocation - Total disbursements as of 12/2011 (USD millions) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/7.12_CURR.ALLOCATION.2011.DISB> (accessed 2026-12-19)
11. World Bank. *Current allocation - Annual disbursements (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/7.13_CURR.ALLOCATION.DISB> (accessed 2026-12-19)
12. World Bank. *Oil rents (% of GDP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.GDP.PETR.RT.ZS> (accessed 2026-12-19)
13. World Bank. *World Bank Open Data indicator TM.TAX.MRCH.WM.AR.ZS: Tariff rate, applied, weighted mean, all products (%)*. World Bank. <https://data.worldbank.org/indicator/TM.TAX.MRCH.WM.AR.ZS> (accessed 2026-12-21)
