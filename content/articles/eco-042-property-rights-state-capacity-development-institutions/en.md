---
lang: en
title: >-
  Property Rights, State Capacity and the Institutional Conditions for
  Development
slug: property-rights-state-capacity-development-institutions
summary: >-
  Property rights lower the risk that an investment will be seized, while state
  capacity determines whether rules are enforced and whether taxes become public
  goods. Institutions are not abstract labels but a checklist: registration,
  contract enforcement, revenue collection, commitment and accountability.
---

## Definition

**Institutions** are the rules, organisations and enforcement mechanisms that constrain repeated interaction, including property rights, contracts, taxation, regulation and public services[1]. **Property rights** are enforceable rights to use, earn from and transfer an asset; registration, boundaries and court enforcement are needed before those rights reduce seizure risk[2]. **State capacity** is the practical ability of the state to make rules, collect taxes, enforce law and provide public goods; it is not the same as government size or the number of statutes on paper[3].

This article defines development as a sustained rise in income, investment and productivity. It does not treat one year's growth rate as proof of institutional quality.

## Intuition

A farmer plans to invest CNY 1 million in irrigation. If the land is unregistered and contracts cannot be enforced, a local power has a 20% chance of seizing the return. The expected payoff may fall below cost, so the farmer does not invest. If registration and court enforcement cut the seizure probability to 5%, the same project becomes worthwhile. The value of property rights is not the paper title but the conversion of an unpredictable seizure risk into a small, calculable probability.

State capacity sits on the other side. Even a well-written title does not help if taxes cannot be collected, court judgments cannot be executed and roads and power grids are not maintained. State capacity turns paper rules into public services that can actually be delivered.

## Formal expression

Let investment cost be \(K\), gross return if successful \(R\), the probability of seizure \(p\), and the return when seized 0. Expected net value is:

\[
E[V] = (1-p)R - K
\]

The break-even seizure probability is:

\[
p^* = 1 - \frac{K}{R}
\]

With \(K=1{,}000\) and \(R=1{,}200\), \(p^*=16.7\%\). Property protection that cuts \(p\) from 20% to 5% raises expected net value from \(-40\) to \(+140\). If registration, surveying and legal fees total 20, net value falls by another 20; a property-rights tool pays only when the benefit from lower risk exceeds the enforcement cost.

State capacity can be described through tax execution. Let the tax base be \(B\), the statutory rate \(\tau\), the execution rate \(e\), collection cost \(C\) and leakage \(L\):

\[
T = \tau B e
\]

\[
G = T - C - L
\]

\(G\) is the net revenue available for public goods. A high statutory rate does not guarantee high actual revenue when execution is weak; collection cost, corruption and leakage absorb part of the yield.

## Conditions

1. Property rights must be enforceable: registration, boundaries, collateral and court judgments must work. A statute without an enforcement apparatus leaves only a nominal right[2].
2. State capacity is about actual collection and enforcement, not the statutory rate; the tax base, collection cost and leakage determine available public resources[3].
3. Commitment must be credible: frequent policy reversals and reopenable contracts raise the risk premium and depress long-term investment (author's assessment, following the commitment and coordination framework in WDR 2017[1]).
4. Institutions must fit local informal rules; transplanting an external model without local legitimacy raises enforcement cost[1].
5. Power asymmetries distort rules: formal legal equality does not guarantee equal access, enforcement or budget allocation[1].
6. External shocks and initial conditions change the effect of the same institution; institutions are not a single variable separate from technology, geography and the global environment (author's assessment).

## Example and calculation

Assume a farmer invests CNY 1 million, with a gross return of CNY 1.2 million if successful. The seizure probability and registration cost are:

| Case | Seizure probability | Registration and enforcement cost | Expected net value |
| --- | ---: | ---: | ---: |
| No registration | 20% | 0 | −CNY 40,000 |
| Registration cuts risk to 5% | 5% | CNY 20,000 | +CNY 120,000 |
| Registration but risk stays 20% | 20% | CNY 20,000 | −CNY 60,000 |

Without registration: \(0.8 \times 120 = 96\), and \(96 - 100 = -4\) ten-thousand CNY. With registration: \(0.95 \times 120 = 114\), and \(114 - 100 - 2 = 12\) ten-thousand CNY. If registration costs money but does not reduce risk: \(0.8 \times 120 = 96\), and \(96 - 100 - 2 = -6\) ten-thousand CNY. The key is that the risk reduction must exceed the enforcement cost.

Now consider state capacity. The tax base is CNY 1 million, the statutory rate is 20%, and execution is 60%:

\[
T = 0.20 \times 100 \times 0.60 = 12
\]

With collection cost 2.5 ten-thousand CNY and leakage 1 ten-thousand CNY, net public-goods revenue is \(G = 12 - 2.5 - 1 = 8.5\) ten-thousand CNY. If execution rises to 90%, \(T=18\); with cost 3 ten-thousand CNY and leakage 1.5 ten-thousand CNY, \(G=13.5\) ten-thousand CNY. The statutory rate is unchanged, but usable revenue rises by 5 ten-thousand CNY. All figures are teaching assumptions, not fiscal data.

## Charts

<figure>
  <svg role="img" aria-labelledby="fig-inst-mech-title fig-inst-mech-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inst-mech-title">How property risk transmits to investment</title>
    <desc id="fig-inst-mech-desc">Investment CNY 1 million, gross return CNY 1.2 million; at a 20% seizure probability expected net value is −CNY 40,000 and investment does not occur; registration cuts the probability to 5%, expected net value is CNY 120,000 and investment occurs. Teaching transmission mechanism chain.</desc>
    <rect x="14" y="42" width="128" height="78" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="66" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Insecure property</text>
    <text x="26" y="88" font-size="10" fill="var(--muted)" font-family="inherit">Seizure risk 20%</text>
    <text x="26" y="106" font-size="10" fill="var(--muted)" font-family="inherit">Contracts hard to enforce</text>
    <rect x="166" y="42" width="128" height="78" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="178" y="66" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Expected net value</text>
    <text x="178" y="88" font-size="10" fill="var(--muted)" font-family="inherit">0.8 × 120 − 100</text>
    <text x="178" y="106" font-size="10" fill="var(--muted)" font-family="inherit">= −40 thousand</text>
    <rect x="318" y="42" width="128" height="78" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="330" y="66" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Enforceable property</text>
    <text x="330" y="88" font-size="10" fill="var(--muted)" font-family="inherit">Risk falls to 5%</text>
    <text x="330" y="106" font-size="10" fill="var(--muted)" font-family="inherit">Net value +120 thousand</text>
    <line x1="142" y1="81" x2="166" y2="81" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="294" y1="81" x2="318" y2="81" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="148" width="432" height="52" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="172" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Lower risk → higher expected return → investment occurs</text>
    <text x="28" y="191" font-size="10" fill="var(--muted)" font-family="inherit">Registration, parcel lines and court enforcement are one chain, not three files.</text>
    <rect x="14" y="216" width="432" height="56" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="240" font-size="10.5" fill="var(--text)" font-family="inherit">State capacity enters: taxes → public goods → lower enforcement cost</text>
    <text x="28" y="259" font-size="10" fill="var(--muted)" font-family="inherit">Without revenue and execution, property protection cannot be supplied.</text>
  </svg>
  <figcaption>Figure 1: The mechanism chain from property risk to investment. A seizure probability falling from 20% to 5% lifts expected net value from −CNY 40,000 to CNY 120,000; teaching mechanism diagram with hypothetical investment and returns.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inst-calc-title fig-inst-calc-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inst-calc-title">Four cases of registration and enforcement cost</title>
    <desc id="fig-inst-calc-desc">Investment CNY 1 million, gross return CNY 1.2 million: no registration and 20% risk gives −CNY 40,000; registration with risk still 20% and cost CNY 20,000 gives −CNY 60,000; risk 5% with cost CNY 20,000 gives CNY 120,000. Unit: CNY thousand; teaching example.</desc>
    <line x1="70" y1="222" x2="430" y2="222" stroke="var(--border)" stroke-width="1.2"></line>
    <line x1="70" y1="160" x2="430" y2="160" stroke="var(--border)" stroke-dasharray="3 4"></line>
    <rect x="96" y="170" width="56" height="52" fill="var(--muted)" opacity="0.7"></rect>
    <rect x="190" y="182" width="56" height="40" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <rect x="284" y="114" width="56" height="108" fill="var(--accent)" opacity="0.8"></rect>
    <rect x="378" y="166" width="30" height="56" fill="var(--surface)" stroke="var(--border)"></rect>
    <g fill="var(--text)" font-size="10" font-family="inherit" text-anchor="middle">
      <text x="124" y="162">−40</text>
      <text x="218" y="174">−60</text>
      <text x="312" y="106">+120</text>
      <text x="393" y="158">+120</text>
      <text x="124" y="242">No title</text>
      <text x="218" y="242">Title, risk 20%</text>
      <text x="312" y="242">Risk 5%</text>
      <text x="393" y="242">Risk 5%</text>
    </g>
    <text x="70" y="24" font-size="10.5" fill="var(--muted)" font-family="inherit">CNY thousand; investment 1,000, gross return 1,200; registration cost 20</text>
    <text x="70" y="286" font-size="10" fill="var(--muted)" font-family="inherit">Registration creates positive net value only when the risk reduction exceeds its cost. Teaching example.</text>
  </svg>
  <figcaption>Figure 2: Registration and enforcement cost. Without registration and with 20% risk, net value is −CNY 40,000; with registration but unchanged risk and a CNY 20,000 cost, it is −CNY 60,000; with risk at 5% it is +CNY 120,000. Unit: CNY thousand; numbers are teaching assumptions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inst-compare-title fig-inst-compare-desc" viewBox="0 0 460 330" width="100%">
    <title id="fig-inst-compare-title">Four combinations of property protection and state capacity</title>
    <desc id="fig-inst-compare-desc">Strong property and high capacity support long-term investment and public goods; strong property with low capacity has private investment but weak services; weak property with high capacity can enforce rules but leaves rights unstable; weak on both leaves investment and trust low. Teaching comparison.</desc>
    <rect x="92" y="42" width="170" height="110" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="104" y="66" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Strong property + high capacity</text>
    <text x="104" y="90" font-size="10" fill="var(--muted)" font-family="inherit">Long-term investment</text>
    <text x="104" y="110" font-size="10" fill="var(--muted)" font-family="inherit">Taxes→public goods→reinvestment</text>
    <text x="104" y="132" font-size="10" fill="var(--muted)" font-family="inherit">Broad development conditions</text>
    <rect x="278" y="42" width="170" height="110" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="290" y="66" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Strong property + low capacity</text>
    <text x="290" y="90" font-size="10" fill="var(--muted)" font-family="inherit">Private investment can occur</text>
    <text x="290" y="110" font-size="10" fill="var(--muted)" font-family="inherit">Public goods and enforcement weak</text>
    <text x="290" y="132" font-size="10" fill="var(--muted)" font-family="inherit">Growth limited by infrastructure</text>
    <rect x="92" y="170" width="170" height="110" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="104" y="194" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Weak property + high capacity</text>
    <text x="104" y="218" font-size="10" fill="var(--muted)" font-family="inherit">Rules enforced, rights unstable</text>
    <text x="104" y="238" font-size="10" fill="var(--muted)" font-family="inherit">Seizure and coercion risk high</text>
    <text x="104" y="260" font-size="10" fill="var(--muted)" font-family="inherit">Weak investment appetite</text>
    <rect x="278" y="170" width="170" height="110" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="290" y="194" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Weak property + low capacity</text>
    <text x="290" y="218" font-size="10" fill="var(--muted)" font-family="inherit">Contracts and taxes both weak</text>
    <text x="290" y="238" font-size="10" fill="var(--muted)" font-family="inherit">Public services insufficient</text>
    <text x="290" y="260" font-size="10" fill="var(--muted)" font-family="inherit">Low investment and trust</text>
    <text x="276" y="34" font-size="10" fill="var(--muted)" font-family="inherit">High capacity</text>
    <text x="452" y="34" font-size="10" fill="var(--muted)" font-family="inherit" text-anchor="end">Low capacity</text>
    <text x="74" y="106" font-size="10" fill="var(--muted)" font-family="inherit" text-anchor="end">Strong</text>
    <text x="74" y="234" font-size="10" fill="var(--muted)" font-family="inherit" text-anchor="end">Weak</text>
    <rect x="14" y="296" width="432" height="26" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="314" font-size="10" fill="var(--muted)" font-family="inherit">Teaching comparison: reality is a continuum, not four fixed country types.</text>
  </svg>
  <figcaption>Figure 3: Four combinations of property protection and state capacity compared. Strong property and high capacity reinforce investment and public goods; one without the other limits growth; weak on both leaves investment and trust low. Teaching comparison, not a country ranking.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inst-boundary-title fig-inst-boundary-desc" viewBox="0 0 460 340" width="100%">
    <title id="fig-inst-boundary-title">Six boundaries of institutional conditions</title>
    <desc id="fig-inst-boundary-desc">Check enforceable property, actual tax capacity, credible commitment, local legitimacy, power asymmetry and external shocks; if any is missing, the effect of property rights or state capacity changes. Teaching boundary checklist.</desc>
    <rect x="14" y="34" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="58" font-size="10.3" fill="var(--text)" font-family="inherit">1. Are property rights enforceable? Registration, boundaries, collateral, courts</text>
    <rect x="14" y="80" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="104" font-size="10.3" fill="var(--text)" font-family="inherit">2. Is tax capacity real? Tax base, collection cost and leakage, not just the rate</text>
    <rect x="14" y="126" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="150" font-size="10.3" fill="var(--text)" font-family="inherit">3. Is commitment credible? Frequent reversals raise the risk premium</text>
    <rect x="14" y="172" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="196" font-size="10.3" fill="var(--text)" font-family="inherit">4. Do institutions fit local rules? Lack of legitimacy raises enforcement cost</text>
    <rect x="14" y="218" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="242" font-size="10.3" fill="var(--text)" font-family="inherit">5. Is power symmetric? Legal equality is not equal access or enforcement</text>
    <rect x="14" y="264" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="288" font-size="10.3" fill="var(--text)" font-family="inherit">6. Do external shocks change the result? Technology, geography, global environment</text>
    <text x="28" y="326" font-size="10" fill="var(--muted)" font-family="inherit">All six shape the result; one statute cannot substitute for enforcement capacity.</text>
  </svg>
  <figcaption>Figure 4: Six boundaries of institutional conditions. Enforceable property, actual tax capacity, credible commitment, local legitimacy, power symmetry and external shocks all change the conclusion; teaching boundary checklist, not a country rating.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-042-tax-5-en-t wbf-eco-042-tax-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-042-tax-5-en-t">Tax revenue (% of GDP): five countries (2005–2018)</title>
<desc id="wbf-eco-042-tax-5-en-d">World Bank annual tax revenue as a share of GDP; complete annual observations for five countries from 2005 to 2018 (14 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,188.4 71.2,182.4 100.5,182.6 129.7,192.4 158.9,215.3 188.2,208.9 217.4,199.5 246.6,197.3 275.8,190.6 305.1,186.3 334.3,183.6 363.5,186.8 392.8,180.5 422.0,195.7"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,188.2 71.2,186.0 100.5,180.8 129.7,179.3 158.9,177.3 188.2,182.4 217.4,178.1 246.6,176.6 275.8,174.9 305.1,175.4 334.3,176.1 363.5,177.6 392.8,176.4 422.0,176.7"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,75.1 71.2,72.6 100.5,76.9 129.7,78.2 158.9,91.1 188.2,79.2 217.4,80.7 246.6,73.1 275.8,67.4 305.1,67.8 334.3,66.5 363.5,67.9 392.8,61.8 422.0,56.7"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,210.0 71.2,205.4 100.5,198.7 129.7,195.6 158.9,193.7 188.2,194.7 217.4,193.6 246.6,194.2 275.8,197.6 305.1,199.9 334.3,202.8 363.5,205.2 392.8,202.3 422.0,205.8"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,194.3 71.2,184.1 100.5,174.7 129.7,185.6 158.9,196.9 188.2,191.3 217.4,193.3 246.6,186.9 275.8,185.4 305.1,195.2 334.3,189.5 363.5,183.9 392.8,181.6 422.0,175.5"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">25.6 % of GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">6.6 % of GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2005</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2018</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">United States</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">Germany</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">France</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">China</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 5: Tax revenue (% of GDP): five countries (2005–2018). Unit: % of GDP; sample: 5 countries, complete annual series from 2005 to 2018, 14 annual observations (United States, Germany, France, China, India); Source: World Bank Open Data (GC.TAX.TOTL.GD.ZS), see source [13]; reproducible data table: docs/data-verification/wb-eco-042-tax.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-042-govt-effectiveness-6-en-t wbf-eco-042-govt-effectiveness-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-042-govt-effectiveness-6-en-t">Government effectiveness governance estimate: five countries (2002–2025)</title>
<desc id="wbf-eco-042-govt-effectiveness-6-en-d">Government effectiveness governance estimate from the World Bank Worldwide Governance Indicators (approx. -2.5 to +2.5); complete annual observations for five countries from 2002 to 2025 (24 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.3 58.5,214.5 75.0,204.3 91.6,210.3 108.1,206.9 124.6,199.0 141.1,186.7 157.7,187.1 174.2,186.0 190.7,184.9 207.2,187.0 223.7,187.6 240.3,155.9 256.8,153.3 273.3,152.7 289.8,150.1 306.3,153.7 322.9,148.0 339.4,144.5 355.9,148.1 372.4,154.9 389.0,144.3 405.5,138.7 422.0,143.5"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,64.3 58.5,83.8 75.0,85.3 91.6,85.8 108.1,89.5 124.6,89.6 141.1,89.8 157.7,94.4 174.2,94.3 190.7,94.2 207.2,90.5 223.7,89.3 240.3,86.5 256.8,87.8 273.3,88.0 289.8,87.9 306.3,85.8 322.9,90.7 339.4,100.4 355.9,100.1 372.4,97.6 389.0,103.4 405.5,102.7 422.0,109.4"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,102.8 58.5,103.2 75.0,102.5 91.6,97.4 108.1,94.8 124.6,103.6 141.1,101.0 157.7,99.2 174.2,98.9 190.7,98.9 207.2,99.9 223.7,92.8 240.3,75.1 256.8,78.5 273.3,72.4 289.8,78.2 306.3,71.8 322.9,71.1 339.4,68.7 355.9,76.2 372.4,57.6 389.0,59.1 405.5,56.7 422.0,58.3"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,74.1 58.5,83.5 75.0,85.0 91.6,79.5 108.1,76.6 124.6,73.3 141.1,78.2 157.7,76.7 174.2,92.9 190.7,86.2 207.2,80.5 223.7,78.7 240.3,67.2 256.8,67.2 273.3,70.3 289.8,72.2 306.3,76.2 322.9,71.2 339.4,81.5 355.9,76.0 372.4,78.1 389.0,86.4 405.5,90.5 422.0,91.5"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,209.9 58.5,207.0 75.0,193.5 91.6,191.8 108.1,188.9 124.6,183.1 141.1,177.2 157.7,173.7 174.2,174.2 190.7,174.6 207.2,175.4 223.7,174.6 240.3,171.9 256.8,152.1 273.3,152.6 289.8,155.5 306.3,147.8 322.9,147.6 339.4,153.7 355.9,159.4 372.4,154.6 389.0,150.4 405.5,150.5 422.0,150.8"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">2.3 governance estimate (-2.5 to +2.5)</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-0.8 governance estimate (-2.5 to +2.5)</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2002</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 6: Government effectiveness governance estimate: five countries (2002–2025). Unit: governance estimate (-2.5 to +2.5); sample: 5 countries, complete annual series from 2002 to 2025, 24 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (GOV_WGI_GE_EST), see source [14]; reproducible data table: docs/data-verification/wb-eco-042-govt-effectiveness.csv.</figcaption>
</figure>

## Common mistakes

**"If the law grants property rights, investment will rise."** Property needs registration, boundaries, collateral and court enforcement; paper rights do not automatically reduce seizure risk[2].

**"State capacity means more government spending."** Capacity is actual collection, enforcement and service delivery; high spending with weak execution is not high capacity[3].

**"Institutions can be copied."** Institutions must fit local informal rules, power structures and administrative capacity; copying a statute without enforcement is costly[1].

### Decision sheet: Property protection and seizure risk, State capacity and tax execution and Institutional complementarity and boundaries on one table

This sheet does not repeat the definition of “>-”. It puts “Property protection and seizure risk”, “State capacity and tax execution” and “Institutional complementarity and boundaries” on one table. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion. Start with a testable question: within one observable quarter to a year, which change in Property protection and seizure risk would move Institutional complementarity and boundaries? Without a constraint, a horizon and an observable result, any ranking is only an opinion.

Pin down the scope of Property protection and seizure risk first. Is it a level, a ratio, an index or a nominal amount? Is the denominator output, population, assets or turnover; which base year; where is the line between Property protection and seizure risk and State capacity and tax execution? “"If the law grants property rights, investment will rise."” is usually not a factual error but two scopes compressed into one word. Write the denominator before comparing highs and lows.

Then write the transmission from State capacity and tax execution to Institutional complementarity and boundaries. A set of decisions comes first, then a price, quantity or institutional channel, and only then the outcome the article cares about. Each step must say who changed what under which constraint and how long it takes to appear; an arrow without nodes is not a mechanism.

ECO-042: Put the worked example back on the sheet: copy the original values, units and base period, recompute once, then change one parameter and see whether the result flips. If the direction contradicts the text, check the denominator and the timing before changing the conclusion; if a different parameter set reverses it, record the switch as the boundary.

ECO-042: Write the refutation. If Property protection and seizure risk rises and Institutional complementarity and boundaries does not move as expected, State capacity and tax execution may be blocked by institutions, lags or measurement error; if a key number in the example crosses a threshold, downgrade the ranking to a scenario.

ECO-042: Bring the institution back. Property protection and seizure risk is not a natural constant: its statistical scope, coverage and enforcement rules change with the regime, and the same number can imply different incentives. Before a cross-market comparison, confirm that numerator, denominator and rules are the same; otherwise present the cases side by side, not as a ranking.

ECO-042: If only one line can survive, keep the threshold for Institutional complementarity and boundaries: name an observable number or date and say what result would make you rewrite the judgment. Compress the rest, but not this line; it is what turns the sheet into a decision tool rather than an after-the-fact summary.

ECO-042: This sheet is not a one-off exercise. Whenever a new number appears, return to the Property protection and seizure risk or Institutional complementarity and boundaries cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

ECO-042: When archiving the sheet for “>-”, write the Property protection and seizure risk and Institutional complementarity and boundaries headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

ECO-042: How to use the source: see the full citation at the end of the article. It supports the definition or scope at that point, not the worked example. Cite author, title, year and access date in full, and do not treat a background source as evidence.

## Related

- **ECO-024 Income distribution and inequality** covers income distribution and redistribution; this article covers how property, state capacity and institutions affect investment and public-goods supply.
- **ECO-020 Fiscal policy** connects because tax capacity determines fiscal space, while collection cost and leakage change the public resources actually available.
- **ECO-017 Growth and productivity** connects because institutions affect productivity through investment, contracts and public goods; they are not a separate growth input.
- **HIS-024 Institutions and history** shows how historical paths shape property and state capacity, while institutions also change through political choice.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. Concept check: What problems do property rights and state capacity each solve? Why is land registration alone insufficient to protect investment?
2. Calculation: An investment costs CNY 800,000 and returns CNY 1,000,000 if successful; the seizure probability is 25%. What is expected net value? If registration costs CNY 30,000 and cuts the probability to 10%, what is net value then?
3. Conditions: A country passes a new land-property law, but courts are backlogged and registration fees are high. Which two institutional conditions should be checked first, and how do they affect the law's practical effect?
4. In 100 words, state the core metric in "Property rights, state capabilities and institutional conditions for development", including its denominator and unit.
5. Write "Property protection and seizure risk" and "State capacity and tax execution" as observable variables and name the time gap between them.
6. Find one rule change in "Institutional complementarity and boundaries" and explain how it changes sample coverage.
7. In "Property Rights, State Capacity and the Institutional Conditions for Development": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Property Rights, State Capacity and the Institutional Conditions for Development": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Property Rights, State Capacity and the Institutional Conditions for Development": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Figure reading.** Examine Figure 1, "the figure": explain in your own words what the two compared items or variables mean, and identify the detail most likely to be misread as causation.
11. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "Property protection and seizure risk".
12. **Source check (advanced).** In "Property Rights, State Capacity and the Institutional Conditions for Development", which claim does registered core source [1] ("World Development Report 2017: Governance and the Law") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: ECO-024 Income distribution and inequality covers income distribution and redistribution; this article covers how property, state capacity and institutions affect investment and public-goods supply. Using the core concepts of "Property Rights, State Capacity and the Institutional Conditions for Development", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**12.** Reference answer: source [1] is World Bank, "World Development Report 2017: Governance and the Law" (https://www.worldbank.org/en/publication/wdr2017, accessed 2026-11-23), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: ECO-024 Income distribution and inequality covers income distribution and redistribution; this article covers how property, state capacity and institutions affect investment and public-goods supply. In light of the article's core idea: Institutions are the rules, organisations and enforcement mechanisms that constrain repeated interaction, including property rights, contracts, taxation, regulation and public services[1].  Also state the boundary or counterexample: "If the law grants property rights, investment will rise." Property needs registration, boundaries, collateral and court enforcement; paper rights do not automatically reduce seizure risk[2… The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-042-01"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] World Bank | Used to check that governance is a political and social process, that credible commitment, coordination and cooperation matter for policy effectiveness, and that power asymmetries can produce exclusion, capture and clientelism; investment numbers are teaching assumptions. |
| [2] World Bank | Used to check that formal property rights require state legal backing and enforcement institutions, and that registration makes rights enforceable against third parties and supports collateral and investment; the text does not treat registration alone as sufficient. |
| [3] International Monetary Fund | Used to check that institutional capacity includes tax collection, legal systems, governance and statistics, and affects policy effectiveness and economic stability; the tax rates and collection costs are teaching assumptions. |
| [4] OECD | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Commercial service exports (current US$)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “CPIA property rights and rule-based governance rating (1=low to 6=high)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Benefit incidence of social protection and labor programs to poorest quintile (% of total SPL benefits)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Coverage of social protection and labor programs (% of population)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Generosity of social protection and labor programs (% of total welfare of beneficiary households)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Cause of death, by communicable diseases and maternal, prenatal and nutrition conditions (% of total)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [13] World Bank | Used to show differences in tax-extraction capacity; the measure excludes social contributions and other non-tax revenue, and the sample covers 2005–2018 only. |
| [14] World Bank | Used to show the long-run position of five countries on government effectiveness; the estimate draws on expert and survey perceptions with wide margins of error and cannot replace verifiable institutional variables such as registry coverage or contract enforcement. |

## Sources

1. World Bank, *World Development Report 2017: Governance and the Law*. https://www.worldbank.org/en/publication/wdr2017
2. Klaus Deininger; World Bank, *Land Policies for Growth and Poverty Reduction*. https://openknowledge.worldbank.org/server/api/core/bitstreams/e2a263a5-307c-563e-b431-51a42583d446/content
3. International Monetary Fund, *Capacity Development*. https://www.imf.org/en/about/factsheets/imf-capacity-development
4. OECD. *GDP and spending*. OECD. <https://www.oecd.org/en/topics/sub-issues/gdp-and-spending.html> (accessed 2026-11-25)
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/> (accessed 2026-11-25)
7. World Bank. *Commercial service exports (current US$) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/TX.VAL.SERV.CD.WT> (accessed 2026-12-19)
8. World Bank. *CPIA property rights and rule-based governance rating (1=low to 6=high) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IQ.CPA.PROP.XQ> (accessed 2026-12-19)
9. World Bank. *Benefit incidence of social protection and labor programs to poorest quintile (% of total SPL benefits) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/allsp.bi_q1> (accessed 2026-12-19)
10. World Bank. *Coverage of social protection and labor programs (% of population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/allsp.cov_pop> (accessed 2026-12-19)
11. World Bank. *Generosity of social protection and labor programs (% of total welfare of beneficiary households) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/allsp.gen_pop> (accessed 2026-12-19)
12. World Bank. *Cause of death, by communicable diseases and maternal, prenatal and nutrition conditions (% of total) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.DTH.COMM.ZS> (accessed 2026-12-19)
13. World Bank. *World Bank Open Data indicator GC.TAX.TOTL.GD.ZS: GC.TAX.TOTL.GD.ZS*. World Bank. <https://data.worldbank.org/indicator/GC.TAX.TOTL.GD.ZS> (accessed 2026-12-21)
14. World Bank. *World Bank Open Data indicator GOV_WGI_GE_EST: Government Effectiveness - Governance estimate (approx. -2.5 to +2.5)*. World Bank. <https://data.worldbank.org/indicator/GOV_WGI_GE_EST> (accessed 2026-12-21)
