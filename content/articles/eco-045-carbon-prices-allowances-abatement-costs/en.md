---
lang: en
title: >-
  Carbon Prices, Allowances and Abatement Costs: The Allocation Ledger of
  Climate Policy
slug: carbon-prices-allowances-abatement-costs
summary: >-
  A carbon tax fixes the emissions price; an emissions trading system fixes the
  emissions total. Both push firms to abate where it is cheapest, but how
  allowances are allocated, how revenue is used and whether emissions leak
  decide who bears the cost behind the same carbon price. Climate policy is not
  a choice of tool name; it is an alignment of marginal abatement cost, coverage
  and complementary policy.
---


## Definition

**Carbon pricing** puts a price on greenhouse-gas emissions, mainly through a **carbon tax** and an **emissions trading system (ETS)**. A carbon tax sets a levy per tonne of carbon-dioxide equivalent; an ETS sets a cap on total emissions and issues or auctions **allowances**, with the allowance price formed by supply and demand[1][2]. **Marginal abatement cost (MAC)** is the incremental cost of reducing one more tonne; **free allocation** gives allowances to regulated firms based on historical emissions or output benchmarks, while an **auction** sells allowances to bidders[1][2].

The question here is not "carbon tax or trading", but three separate ledgers: abatement cost, public revenue, and emissions leakage. Even with the same tool name, different allowance allocation and revenue use change who pays and who benefits.

## Intuition

A firm has several abatement options: first swapping in efficient lighting at low cost, then changing processes at medium cost, and finally relocating or shutting capacity at high cost. As the carbon price rises, the firm starts with the cheapest options and stops where "the cost of one more tonne" equals the carbon price. That ordering is the marginal abatement cost curve.

A carbon tax tells firms "pay this much per tonne", but total emissions then depend on economic activity and abatement response. An ETS tells firms "only this many tonnes may be emitted", but the allowance price moves with economic conditions. The former fixes price and leaves quantity uncertain; the latter fixes quantity and leaves price uncertain. If the tax rate is set at the allowance price corresponding to the target cap, the two can be equivalent under ideal conditions; in practice, coverage, free allocation, offset rules and market regulation make them differ (author's assessment).

## Formal expression

Let baseline emissions be \(E_0\), abatement be \(R\), and remaining emissions be \(E=E_0-R\). Under a linear simplification, the marginal abatement cost curve is:

\[
MAC(R)=a+bR,\qquad b>0
\]

With a carbon tax \(t\), the firm abates until:

\[
a+bR=t\quad\Rightarrow\quad R=\frac{t-a}{b}
\]

With an emissions cap \(R=\bar R\), the allowance price is:

\[
p=MAC(\bar R)=a+b\bar R
\]

Total abatement cost is the area under the marginal cost curve from 0 to \(R\):

\[
C(R)=aR+\tfrac{1}{2}bR^2
\]

If all allowances are auctioned, government revenue is:

\[
G=p(E_0-R)
\]

With free allocation, the same scarcity rent goes to allowance holders rather than the public budget. The marginal abatement incentive still comes from the allowance price, but average cost and distribution differ[1][2].

Emissions leakage can be written as:

\[
L=\frac{\Delta E_{\text{import}}}{\Delta E_{\text{domestic}}}
\]

where \(\Delta E_{\text{import}}\) is emissions shifted abroad through imports and \(\Delta E_{\text{domestic}}\) is domestic abatement. If domestic emissions fall 10 Mt while imports add 2 Mt, global net abatement is only 8 Mt and the leakage rate is 20% (author's simplified calculation).

## Conditions

1. When a carbon price covers only part of emissions, uncovered sectors may expand; coverage and offset rules determine the actual reduction[1][3].
2. Emissions trading requires reliable monitoring, reporting and verification (MRV); otherwise the cap and actual emissions diverge[1].
3. Both carbon taxes and trading can include price floors, price ceilings or cost-control mechanisms, which change price and quantity uncertainty[2][3].
4. Free allowances may protect trade-exposed firms, but they also give scarcity rent to incumbent emitters; auction revenue can fund tax cuts, transfers or public investment[1][2].
5. Carbon pricing cannot carry the whole abatement task alone: standards, public investment, R&D support and grid planning can lower abatement cost and address lock-in and network bottlenecks[3].
6. Distributional outcomes depend on household energy spending, regional employment and revenue use; a uniform carbon price is not a uniform burden (author's assessment).

## Example and calculation

Take a teaching economy with baseline emissions \(E_0=100\) Mt per year and a marginal abatement cost curve \(MAC(R)=20+4R\), where \(R\) is measured in Mt and cost in CNY per tonne.

With a carbon tax \(t=60\) CNY per tonne, the firm abates until:

\[
20+4R=60\quad\Rightarrow\quad R=10\text{ Mt}
\]

Remaining emissions are 90 Mt. Auction revenue is \(60\times90=5{,}400\) million CNY (CNY 5.4 billion). Abatement cost is:

\[
20\times10+\tfrac{1}{2}\times4\times10^2=200+200=400\text{ million CNY}
\]

or CNY 400 million. These are teaching assumptions, not data for an actual economy.

If the cap is 10 Mt, the allowance price is \(20+4\times10=60\) CNY per tonne, the same as the 60 CNY tax. If the cap is tightened to 15 Mt, the allowance price rises to \(20+4\times15=80\) CNY per tonne, auction revenue is \(80\times85=6{,}800\) million CNY (CNY 6.8 billion), and abatement cost is:

\[
20\times15+\tfrac{1}{2}\times4\times15^2=300+450=750\text{ million CNY}
\]

or CNY 750 million. With free allocation, firms still face an opportunity cost of 80 CNY per tonne, but the 6,800 million CNY of rent stays with allowance holders. If allowances are auctioned and revenue lowers other distortionary taxes, the net fiscal cost must be calculated separately.

If domestic abatement is 10 Mt and industrial relocation raises imported emissions by 2 Mt, global net abatement is 8 Mt and the leakage rate is \(2\div10=0.20\), or 20%. A fall in domestic emissions is not the same as an equal fall in global emissions.

## Figures

<figure>
  <svg role="img" aria-labelledby="fig-carbon-mech-title fig-carbon-mech-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-carbon-mech-title">How the marginal abatement cost curve determines abatement</title>
    <desc id="fig-carbon-mech-desc">Marginal abatement cost rises with abatement; a carbon tax of 60 CNY per tonne corresponds to 10 Mt, and a 15 Mt cap to an allowance price of 80 CNY per tonne. Firms start with low-cost options and move to higher-cost ones. Teaching mechanism figure.</desc>
    <line x1="70" y1="238" x2="420" y2="238" stroke="var(--border)" stroke-width="1.2"></line>
    <line x1="70" y1="238" x2="70" y2="52" stroke="var(--border)" stroke-width="1.2"></line>
    <polyline points="70,188 150,164 230,140 310,116 390,92" fill="none" stroke="var(--accent)" stroke-width="2.5"></polyline>
    <line x1="70" y1="140" x2="420" y2="140" stroke="var(--muted)" stroke-width="1" stroke-dasharray="5 4"></line>
    <line x1="230" y1="140" x2="230" y2="238" stroke="var(--muted)" stroke-width="1" stroke-dasharray="5 4"></line>
    <text x="70" y="42" font-size="10" fill="var(--muted)" font-family="inherit">Cost (CNY/tonne)</text>
    <text x="360" y="262" font-size="10" fill="var(--muted)" font-family="inherit">Abatement R (Mt)</text>
    <text x="236" y="132" font-size="10" fill="var(--text)" font-family="inherit">60 CNY → 10 Mt</text>
    <text x="318" y="106" font-size="10" fill="var(--text)" font-family="inherit">80 CNY → 15 Mt</text>
    <text x="76" y="158" font-size="9.5" fill="var(--muted)" font-family="inherit">Low-cost options first</text>
    <text x="240" y="208" font-size="9.5" fill="var(--muted)" font-family="inherit">More abatement, higher marginal cost</text>
    <rect x="298" y="42" width="148" height="50" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="310" y="62" font-size="9.5" fill="var(--text)" font-family="inherit">MAC(R)=20+4R</text>
    <text x="310" y="80" font-size="9" fill="var(--muted)" font-family="inherit">Teaching function, R in Mt</text>
  </svg>
  <figcaption>Figure 1: How the marginal abatement cost curve determines abatement. Firms start with low-cost options; a 60 CNY tax corresponds to 10 Mt, and a 15 Mt cap to 80 CNY per tonne. More abatement means higher marginal cost. Teaching mechanism, with assumed numbers.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-carbon-example-title fig-carbon-example-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-carbon-example-title">Worked example: 60 CNY tax versus a 15 Mt cap</title>
    <desc id="fig-carbon-example-desc">A 60 CNY tax delivers 10 Mt abatement, 5,400 million CNY auction revenue and 400 million CNY abatement cost; a 15 Mt cap implies 80 CNY per tonne, 6,800 million CNY revenue and 750 million CNY cost. Units: Mt, million CNY and CNY per tonne; teaching example.</desc>
    <rect x="14" y="38" width="204" height="150" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="62" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Carbon tax: 60 CNY/tonne</text>
    <text x="28" y="86" font-size="10" fill="var(--muted)" font-family="inherit">Abatement 10 Mt; remaining 90 Mt</text>
    <text x="28" y="108" font-size="10" fill="var(--muted)" font-family="inherit">Auction revenue 5,400 million CNY</text>
    <text x="28" y="130" font-size="10" fill="var(--muted)" font-family="inherit">Abatement cost 400 million CNY</text>
    <text x="28" y="158" font-size="10" fill="var(--muted)" font-family="inherit">Price fixed; quantity follows response</text>
    <rect x="242" y="38" width="204" height="150" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="62" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Cap: 15 Mt</text>
    <text x="256" y="86" font-size="10" fill="var(--muted)" font-family="inherit">Allowance price 80 CNY/tonne</text>
    <text x="256" y="108" font-size="10" fill="var(--muted)" font-family="inherit">Auction revenue 6,800 million CNY</text>
    <text x="256" y="130" font-size="10" fill="var(--muted)" font-family="inherit">Abatement cost 750 million CNY</text>
    <text x="256" y="158" font-size="10" fill="var(--muted)" font-family="inherit">Quantity fixed; price follows supply and demand</text>
    <rect x="14" y="208" width="432" height="54" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="232" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Same carbon pricing family, different ledgers</text>
    <text x="28" y="251" font-size="10" fill="var(--muted)" font-family="inherit">Keep revenue, cost, allowance allocation and leakage separate; numbers are teaching assumptions.</text>
  </svg>
  <figcaption>Figure 2: Worked example of a 60 CNY carbon tax versus a 15 Mt cap. The tax delivers 10 Mt abatement, 5,400 million CNY revenue and 400 million CNY cost; the cap implies 80 CNY per tonne, 6,800 million CNY revenue and 750 million CNY cost. Units: Mt, million CNY and CNY per tonne; numbers are teaching assumptions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-carbon-compare-title fig-carbon-compare-desc" viewBox="0 0 460 320" width="100%">
    <title id="fig-carbon-compare-title">Carbon tax versus emissions trading</title>
    <desc id="fig-carbon-compare-desc">A carbon tax fixes price and leaves quantity uncertain; trading fixes quantity and leaves price uncertain; auctioning puts rent in the public budget while free allocation gives it to holders; both need coverage, MRV and complementary policy. Teaching comparison table.</desc>
    <rect x="14" y="34" width="136" height="52" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="26" y="56" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Carbon tax</text>
    <text x="26" y="76" font-size="9.6" fill="var(--muted)" font-family="inherit">Price fixed / quantity uncertain</text>
    <rect x="162" y="34" width="136" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="174" y="56" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Emissions trading</text>
    <text x="174" y="76" font-size="9.6" fill="var(--muted)" font-family="inherit">Quantity fixed / price uncertain</text>
    <rect x="310" y="34" width="136" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="322" y="56" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Shared conditions</text>
    <text x="322" y="76" font-size="9.6" fill="var(--muted)" font-family="inherit">Coverage, MRV, complementary policy</text>
    <rect x="14" y="104" width="136" height="86" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="126" font-size="10" fill="var(--muted)" font-family="inherit">Revenue to government</text>
    <text x="26" y="148" font-size="10" fill="var(--muted)" font-family="inherit">Predictable rate</text>
    <text x="26" y="170" font-size="10" fill="var(--muted)" font-family="inherit">Easier tax-system integration</text>
    <rect x="162" y="104" width="136" height="86" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="174" y="126" font-size="10" fill="var(--muted)" font-family="inherit">Auction: revenue to budget</text>
    <text x="174" y="148" font-size="10" fill="var(--muted)" font-family="inherit">Free: rent to holders</text>
    <text x="174" y="170" font-size="10" fill="var(--muted)" font-family="inherit">Can set cap and price corridor</text>
    <rect x="310" y="104" width="136" height="86" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="322" y="126" font-size="10" fill="var(--muted)" font-family="inherit">Limit leakage</text>
    <text x="322" y="148" font-size="10" fill="var(--muted)" font-family="inherit">Protect vulnerable households</text>
    <text x="322" y="170" font-size="10" fill="var(--muted)" font-family="inherit">Invest in substitutes</text>
    <rect x="14" y="208" width="432" height="54" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="232" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Tool choice depends on the objective: cap, price, or competitiveness</text>
    <text x="28" y="251" font-size="10" fill="var(--muted)" font-family="inherit">The same "carbon price" can come from different tools and allocation rules.</text>
    <rect x="14" y="276" width="432" height="34" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="297" font-size="10" fill="var(--muted)" font-family="inherit">A carbon tax and an ETS are not the same policy under two names.</text>
  </svg>
  <figcaption>Figure 3: Carbon tax versus emissions trading. A tax fixes price and trading fixes quantity; auctioning puts rent in the budget while free allocation gives it to holders; both need coverage, MRV and complementary policy. Teaching comparison, not a policy recommendation.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-carbon-boundary-title fig-carbon-boundary-desc" viewBox="0 0 460 340" width="100%">
    <title id="fig-carbon-boundary-title">Six boundaries of carbon pricing</title>
    <desc id="fig-carbon-boundary-desc">Check coverage, MRV, price versus quantity uncertainty, allowance allocation, leakage and revenue use, and distributional consequences; any change alters the carbon-price result and who bears the cost. Teaching boundary list.</desc>
    <rect x="14" y="34" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="58" font-size="10.3" fill="var(--text)" font-family="inherit">1. Is coverage broad enough? Uncovered sectors can expand; offsets change net abatement</text>
    <rect x="14" y="80" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="104" font-size="10.3" fill="var(--text)" font-family="inherit">2. Is MRV reliable? The cap and actual emissions must match</text>
    <rect x="14" y="126" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="150" font-size="10.3" fill="var(--text)" font-family="inherit">3. Which is uncertain, price or quantity? Tax and trading carry different risks</text>
    <rect x="14" y="172" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="196" font-size="10.3" fill="var(--text)" font-family="inherit">4. How are allowances allocated? Auction, free allocation and benchmark updates shift rent</text>
    <rect x="14" y="218" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="242" font-size="10.3" fill="var(--text)" font-family="inherit">5. Will emissions leak? Relocation can move emissions abroad and shrink global net abatement</text>
    <rect x="14" y="264" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="288" font-size="10.3" fill="var(--text)" font-family="inherit">6. How is revenue used? Tax cuts, transfers, public investment and household rebates differ</text>
    <text x="28" y="326" font-size="10" fill="var(--muted)" font-family="inherit">All six change the conclusion; the carbon price level is not the whole of climate policy.</text>
  </svg>
  <figcaption>Figure 4: Six boundaries of carbon pricing. Coverage, MRV, price/quantity uncertainty, allowance allocation, leakage and revenue use, and distributional consequences change the result and who bears the cost; teaching boundary list, not a policy recommendation table.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-045-renewable-5-en-t wbf-eco-045-renewable-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-045-renewable-5-en-t">Renewable energy (% of final energy consumption, 1990–2021)</title>
<desc id="wbf-eco-045-renewable-5-en-d">World Bank annual renewable energy as a share of final energy consumption; complete annual observations for five countries from 1990 to 2021 (32 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,116.1 54.3,118.6 66.5,119.5 78.8,123.6 91.0,124.8 103.3,130.1 115.5,126.7 127.8,128.2 140.1,129.8 152.3,127.3 164.6,129.5 176.8,133.2 189.1,137.6 201.4,147.2 213.6,158.7 225.9,167.4 238.1,170.5 250.4,175.2 262.6,177.7 274.9,179.9 287.2,183.3 299.4,186.4 311.7,185.8 323.9,185.8 336.2,184.5 348.5,183.6 360.7,182.3 373.0,180.8 385.2,179.5 397.5,177.1 409.7,175.2 422.0,174.3"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,208.5 54.3,207.5 66.5,206.6 78.8,208.2 91.0,208.8 103.3,206.9 115.5,206.6 127.8,207.5 140.1,207.5 152.3,203.8 164.6,204.7 176.8,206.9 189.1,206.6 201.4,205.0 213.6,204.4 225.9,203.5 238.1,201.6 250.4,201.9 262.6,200.4 274.9,198.8 287.2,198.5 299.4,195.4 311.7,195.1 323.9,193.8 336.2,193.5 348.5,193.8 360.7,192.6 373.0,191.4 385.2,190.7 397.5,189.8 409.7,187.3 422.0,187.6"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,215.0 54.3,215.3 66.5,215.0 78.8,215.0 91.0,214.4 103.3,214.4 115.5,214.7 127.8,212.8 140.1,212.2 152.3,211.3 164.6,210.0 176.8,209.4 189.1,207.8 201.4,204.7 213.6,201.9 225.9,198.8 238.1,194.8 250.4,188.9 262.6,189.8 274.9,188.3 287.2,185.5 299.4,182.7 311.7,179.2 323.9,179.2 336.2,178.0 348.5,176.1 360.7,177.4 373.0,174.3 385.2,171.8 397.5,168.3 409.7,164.0 422.0,166.8"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,66.6 54.3,69.4 66.5,70.1 78.8,71.6 91.0,71.3 103.3,78.2 115.5,83.1 127.8,85.6 140.1,85.3 152.3,84.7 164.6,88.7 176.8,93.1 189.1,88.1 201.4,81.3 213.6,80.9 225.9,78.2 238.1,76.3 250.4,74.7 262.6,75.4 274.9,69.4 287.2,76.0 299.4,80.9 311.7,86.2 323.9,90.0 336.2,91.8 348.5,85.6 360.7,80.3 373.0,80.6 385.2,75.7 397.5,73.8 409.7,66.0 422.0,76.9"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,56.7 54.3,59.8 66.5,61.4 78.8,61.4 91.0,64.5 103.3,67.6 115.5,68.8 127.8,72.6 140.1,72.2 152.3,75.0 164.6,75.7 176.8,75.0 189.1,79.1 201.4,79.7 213.6,81.9 225.9,84.1 238.1,87.2 250.4,92.5 262.6,99.0 274.9,105.2 287.2,108.9 299.4,112.7 311.7,113.3 323.9,113.0 336.2,116.1 348.5,117.6 360.7,118.9 373.0,120.4 385.2,119.2 397.5,117.3 409.7,109.3 422.0,113.0"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">57.1 % of final energy consumption</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-2.1 % of final energy consumption</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2021</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Germany</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Brazil</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 5: Renewable energy (% of final energy consumption, 1990–2021). Unit: % of final energy consumption; sample: 5 countries, complete annual series from 1990 to 2021, 32 annual observations (China, United States, Germany, Brazil, India); Source: World Bank Open Data (EG.FEC.RNEW.ZS), see source [13]; reproducible data table: docs/data-verification/wb-eco-045-renewable.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-045-energy-use-pc-6-en-t wbf-eco-045-energy-use-pc-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-045-energy-use-pc-6-en-t">Energy use per capita: five countries (1990–2024)</title>
<desc id="wbf-eco-045-energy-use-pc-6-en-d">World Bank energy use in kilograms of oil equivalent per capita; complete annual observations for five countries from 1990 to 2024 (35 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,206.1 53.2,206.8 64.4,206.4 75.5,205.7 86.7,205.1 97.9,204.0 109.1,203.8 120.2,204.0 131.4,204.1 142.6,203.9 153.8,203.5 164.9,203.0 176.1,201.9 187.3,199.3 198.5,196.3 209.6,193.8 220.8,191.4 232.0,189.2 243.2,188.5 254.4,186.5 265.5,183.0 276.7,180.4 287.9,179.2 299.1,178.1 310.2,177.3 321.4,177.3 332.6,177.9 343.8,176.5 354.9,174.5 366.1,172.7 377.3,171.3 388.5,168.0 399.6,167.0 410.8,163.3 422.0,161.5"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,64.6 53.2,65.4 64.4,64.5 75.5,63.8 86.7,62.8 97.9,62.7 109.1,61.1 120.2,61.4 131.4,61.9 142.6,59.5 153.8,56.7 164.9,61.4 176.1,61.1 187.3,62.1 198.5,60.3 209.6,61.0 220.8,64.1 232.0,62.8 243.2,68.4 254.4,77.2 265.5,75.0 276.7,78.1 287.9,82.0 299.1,80.6 310.2,80.1 321.4,82.7 332.6,85.2 343.8,86.7 354.9,83.8 366.1,84.5 377.3,95.9 388.5,89.7 399.6,88.3 410.8,91.4 422.0,89.5"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,149.4 53.2,148.9 64.4,147.5 75.5,147.3 86.7,143.5 97.9,141.6 109.1,140.1 120.2,139.4 131.4,141.2 142.6,140.0 153.8,138.5 164.9,140.1 176.1,140.0 187.3,140.8 198.5,138.1 209.6,138.5 220.8,138.6 232.0,139.5 243.2,142.6 254.4,145.9 265.5,141.9 276.7,147.7 287.9,149.4 299.1,148.8 310.2,151.3 321.4,152.2 332.6,152.8 343.8,152.4 354.9,153.4 366.1,155.0 377.3,159.4 388.5,156.4 399.6,157.7 410.8,159.6 422.0,160.3"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,131.2 53.2,133.7 64.4,136.0 75.5,137.4 86.7,138.1 97.9,137.4 109.1,134.8 120.2,135.7 131.4,136.2 142.6,138.2 153.8,138.0 164.9,135.6 176.1,137.7 187.3,137.9 198.5,137.2 209.6,137.6 220.8,135.0 232.0,139.4 243.2,138.2 254.4,143.5 265.5,139.3 276.7,142.1 287.9,141.7 299.1,140.2 310.2,144.1 321.4,144.4 332.6,144.7 343.8,144.7 354.9,146.9 366.1,148.7 377.3,153.2 388.5,150.8 399.6,155.0 410.8,161.9 422.0,163.0"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.3 53.2,215.2 64.4,215.1 75.5,215.0 86.7,214.8 97.9,214.5 109.1,214.4 120.2,214.2 131.4,214.2 142.6,213.9 153.8,213.8 164.9,213.9 176.1,213.8 187.3,213.7 198.5,213.4 209.6,213.2 220.8,212.9 232.0,212.5 243.2,212.1 254.4,211.5 265.5,211.0 276.7,210.7 287.9,210.2 299.1,210.1 310.2,209.4 321.4,209.2 332.6,209.1 343.8,208.7 354.9,208.3 366.1,208.3 377.3,209.1 388.5,208.1 399.6,207.1 410.8,206.3 422.0,206.0"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">8674 kg of oil equivalent per capita</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-295.0 kg of oil equivalent per capita</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 6: Energy use per capita: five countries (1990–2024). Unit: kg of oil equivalent per capita; sample: 5 countries, complete annual series from 1990 to 2024, 35 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (EG.USE.PCAP.KG.OE), see source [14]; reproducible data table: docs/data-verification/wb-eco-045-energy-use-pc.csv.</figcaption>
</figure>

## Common mistakes

**"A carbon tax and an ETS are just different names."** Both price emissions, but a tax fixes price and trading fixes quantity. They can be made equivalent under ideal conditions, but coverage, allowance allocation and price controls make them differ in practice[1][2].

**"Free allowances have no cost."** Free allowances still carry an opportunity cost: the holder could sell them or use them to cover emissions. Free allocation mainly shifts rent; it does not remove the marginal abatement incentive[1][2].

**"Domestic abatement equals global abatement."** If abatement causes relocation or more imports, the domestic fall may be partly offset abroad. Assess leakage and global net abatement, not just the domestic total[1][3].

### Decision sheet: Marginal abatement cost and carbon price, Allowance allocation, auction revenue and cost incidence and Leakage, policy mix and boundaries on one table

This sheet does not repeat the definition of “>-”. It puts “Marginal abatement cost and carbon price”, “Allowance allocation, auction revenue and cost incidence” and “Leakage, policy mix and boundaries” on one table. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion. Start with a testable question: within one observable quarter to a year, which change in Marginal abatement cost and carbon price would move Leakage, policy mix and boundaries? Without a constraint, a horizon and an observable result, any ranking is only an opinion.

Pin down the scope of Marginal abatement cost and carbon price first. Is it a level, a ratio, an index or a nominal amount? Is the denominator output, population, assets or turnover; which base year; where is the line between Marginal abatement cost and carbon price and Allowance allocation, auction revenue and cost incidence? “"A carbon tax and an ETS are just different names."” is usually not a factual error but two scopes compressed into one word. Write the denominator before comparing highs and lows.

Then write the transmission from Allowance allocation, auction revenue and cost incidence to Leakage, policy mix and boundaries. A set of decisions comes first, then a price, quantity or institutional channel, and only then the outcome the article cares about. Each step must say who changed what under which constraint and how long it takes to appear; an arrow without nodes is not a mechanism.

ECO-045: Put the worked example back on the sheet: copy the original values, units and base period, recompute once, then change one parameter and see whether the result flips. If the direction contradicts the text, check the denominator and the timing before changing the conclusion; if a different parameter set reverses it, record the switch as the boundary.

ECO-045: Write the refutation. If Marginal abatement cost and carbon price rises and Leakage, policy mix and boundaries does not move as expected, Allowance allocation, auction revenue and cost incidence may be blocked by institutions, lags or measurement error; if a key number in the example crosses a threshold, downgrade the ranking to a scenario.

ECO-045: Bring the institution back. Marginal abatement cost and carbon price is not a natural constant: its statistical scope, coverage and enforcement rules change with the regime, and the same number can imply different incentives. Before a cross-market comparison, confirm that numerator, denominator and rules are the same; otherwise present the cases side by side, not as a ranking.

ECO-045: If only one line can survive, keep the threshold for Leakage, policy mix and boundaries: name an observable number or date and say what result would make you rewrite the judgment. Compress the rest, but not this line; it is what turns the sheet into a decision tool rather than an after-the-fact summary.

ECO-045: This sheet is not a one-off exercise. Whenever a new number appears, return to the Marginal abatement cost and carbon price or Leakage, policy mix and boundaries cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

ECO-045: When archiving the sheet for “>-”, write the Marginal abatement cost and carbon price and Leakage, policy mix and boundaries headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

ECO-045: How to use the source: see the full citation at the end of the article. It supports the definition or scope at that point, not the worked example. Cite author, title, year and access date in full, and do not treat a background source as evidence.

## Related

- **ECO-029 Environment, Energy and Agriculture** provides the framework of externalities, resources and energy transition; this article turns marginal abatement cost, allowances and leakage into a calculable allocation ledger.
- **ECO-038 Externalities, Pigouvian Taxes and Cap-and-Trade** compares price and quantity instruments; this article separates carbon taxes, emissions trading and allowance allocation further.
- **ECO-043 R&D, Diffusion and Platforms** connects carbon pricing to low-carbon technology, grids and storage; price alone cannot resolve technological lock-in.
- **ECO-040 Fiscal Multipliers** examines how carbon revenue affects demand and distribution, but fiscal stimulus does not substitute for abatement incentives.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. Concept check: which variable does a carbon tax fix, and which does an ETS fix? How do auctioning and free allocation differ in marginal incentive and rent ownership?
2. Calculation: baseline emissions are 80 Mt and \(MAC(R)=10+5R\). With a 50 CNY carbon tax, how much is abated? What are remaining emissions, auction revenue and abatement cost?
3. Conditions: a country adopts a carbon tax with narrow coverage, no border adjustment and revenue spent on universal subsidies. Name three conditions that weaken abatement or worsen distribution, and explain what complementary policy is needed.
4. In 100 words, state the core metric in "Carbon prices, quotas and abatement costs: an allocation account for climate policy", including its denominator and unit.
5. Write "Marginal abatement cost and carbon price" and "Allowance allocation, auction revenue and cost incidence" as observable variables and name the time gap between them.
6. Find one rule change in "Leakage, policy mix and boundaries" and explain how it changes sample coverage.
7. In "Carbon Prices, Allowances and Abatement Costs: The Allocation Ledger of Climate Policy": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Carbon Prices, Allowances and Abatement Costs: The Allocation Ledger of Climate Policy": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Carbon Prices, Allowances and Abatement Costs: The Allocation Ledger of Climate Policy": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Transfer.** Apply the mechanism of "Marginal abatement cost and carbon price" from "Carbon Prices, Allowances and Abatement Costs: The Allocation Ledger of Climate Policy" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
11. **Source check.** Return to source [1], State and Trends of Carbon Pricing 2024, and locate one checkable fact about "Marginal abatement cost and carbon price" used in "Carbon Prices, Allowances and Abatement Costs: The Allocation Ledger of Climate Policy". Record its publication date and definition; if the figure were later revised, identify which conclusion in the article would need rewriting.
12. **Source check (advanced).** In "Carbon Prices, Allowances and Abatement Costs: The Allocation Ledger of Climate Policy", which claim does registered core source [1] ("State and Trends of Carbon Pricing 2024") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: ECO-029 Environment, Energy and Agriculture provides the framework of externalities, resources and energy transition; this article turns marginal abatement cost, allowances and leakage into a calculable allocation ledger. Using the core concepts of "Carbon Prices, Allowances and Abatement Costs: The Allocation Ledger of Climate Policy", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**12.** Reference answer: source [1] is World Bank, "State and Trends of Carbon Pricing 2024" (https://openknowledge.worldbank.org/bitstreams/d14ff4b1-823f-4d70-927c-456449772089/download, accessed 2026-11-23), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: ECO-029 Environment, Energy and Agriculture provides the framework of externalities, resources and energy transition; this article turns marginal abatement cost, allowances and leakage into a calculable allocation ledger. In light of the article's core idea: Carbon pricing puts a price on greenhouse-gas emissions, mainly through a carbon tax and an emissions trading system (ETS).  Also state the boundary or counterexample: "A carbon tax and an ETS are just different names." Both price emissions, but a tax fixes price and trading fixes quantity.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-045-01"></div>

<div data-photo="PH-ECO-045-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] World Bank | Used to check that carbon taxes and emissions trading are the main carbon-pricing instruments, that auctioning generates public revenue while free allocation gives rent to regulated firms, and that coverage and revenue use affect outcomes; tax rates, allowance volumes and amounts are teaching assumptions. |
| [2] OECD Publishing | Used to check that effective carbon rates cover energy and industrial emissions, that carbon prices differ across countries and sectors, and that taxes and trading can coexist; no single country carbon price is presented as a universal level. |
| [3] Intergovernmental Panel on Climate Change | Used to check that carbon pricing is one mitigation instrument, that policy mixes, technology diffusion and demand-side change jointly affect abatement, and that carbon pricing alone cannot remove all sectoral barriers; the text cites no specific global abatement statistic. |
| [4] IMF | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Benefit incidence of unemployment benefits and ALMP to poorest quintile (% of total U/ALMP benefits)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Previous allocation - Approval (year)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Previous allocation - Amount disbursed (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Current allocation - Approval (year)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Current allocation - Total indicative amount (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Incidence of HIV, all (per 1,000 uninfected population)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [13] World Bank | Used to show long-run differences in energy transition; the denominator is final energy consumption and the measure does not capture grid system costs or abatement costs. |
| [14] World Bank | Used to show long-run per-capita energy consumption; the series uses a primary-energy basis and reflects industrial structure, climate and efficiency rather than emissions directly. |

## Sources

1. World Bank, *State and Trends of Carbon Pricing 2024*. https://openknowledge.worldbank.org/bitstreams/d14ff4b1-823f-4d70-927c-456449772089/download
2. OECD, *Effective Carbon Rates 2023: Pricing Greenhouse Gas Emissions through Taxes and Emissions Trading*. https://www.oecd.org/en/publications/effective-carbon-rates-2023_b84d5b36-en.html
3. IPCC, *Climate Change 2022: Mitigation of Climate Change, Summary for Policymakers*. https://www.ipcc.ch/report/ar6/wg3/chapter/summary-for-policymakers/
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm> (accessed 2026-11-25)
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/> (accessed 2026-11-25)
7. World Bank. *Benefit incidence of unemployment benefits and ALMP to poorest quintile (% of total U/ALMP benefits) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/per_lm_alllm.ben_q1_tot> (accessed 2026-12-19)
8. World Bank. *Previous allocation - Approval (year) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/7.3_PREV.ALLOCATION.YEAR> (accessed 2026-12-19)
9. World Bank. *Previous allocation - Amount disbursed (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/7.4_PREV.ALLOCATION.AMOUNT> (accessed 2026-12-19)
10. World Bank. *Current allocation - Approval (year) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/7.5_CURR.ALLOCATION.YEAR> (accessed 2026-12-19)
11. World Bank. *Current allocation - Total indicative amount (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/7.6_CURR.ALLOCATION.AMOUNT> (accessed 2026-12-19)
12. World Bank. *Incidence of HIV, all (per 1,000 uninfected population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.HIV.INCD.TL.P3> (accessed 2026-12-19)
13. World Bank. *World Bank Open Data indicator EG.FEC.RNEW.ZS: Renewable energy consumption (% of total final energy consumption)*. World Bank. <https://data.worldbank.org/indicator/EG.FEC.RNEW.ZS> (accessed 2026-12-21)
14. World Bank. *World Bank Open Data indicator EG.USE.PCAP.KG.OE: Energy use (kg of oil equivalent per capita)*. World Bank. <https://data.worldbank.org/indicator/EG.USE.PCAP.KG.OE> (accessed 2026-12-21)
