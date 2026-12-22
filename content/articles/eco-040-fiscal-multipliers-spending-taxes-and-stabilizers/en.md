---
lang: en
title: "Fiscal Multipliers: Spending, Taxes and Automatic Stabilizers"
slug: fiscal-multipliers-spending-taxes-and-stabilizers
summary: "The fiscal multiplier is not a fixed constant. It is the feedback chain from a first-round shock to income, consumption and further income, reduced by leakages. Government purchases, tax cuts and transfers have different multipliers; automatic stabilizers cushion downturns, while openness, debt constraints and supply bottlenecks change the result."
---


> By the end of this article, you can compute a spending multiplier from the marginal propensity to consume, the tax rate and the import propensity; distinguish the first-round effects of purchases, tax cuts and transfers; and explain why “multiplier 1.6” is not true at every moment.

## Definition

A **fiscal multiplier** is the change in equilibrium output for a one-unit change in government purchases, taxes or transfers. Government purchases enter aggregate demand directly; tax cuts and transfers raise disposable income first and then become consumption according to the marginal propensity to consume [1]. **Automatic stabilizers** are tax and transfer changes that respond to the cycle without new legislation, such as progressive income tax, unemployment insurance and low-income support [2].

These are not the same multiplier. The first round of purchases is demand; the first round of a tax cut is income, and only the consumed part becomes demand; transfers resemble tax cuts but may reach households with higher or lower spending propensities. The effect of fiscal stimulus on output and inflation also depends on policy design and the state of the economy, so a single multiplier is not a fixed forecast [3].

## Intuition

Suppose the government spends an extra CNY 100 billion on roads. Contractors receive the money and pay wages, materials and profits; workers and suppliers spend part of it, which becomes someone else's income; that income is spent again. Each round leaks through saving, taxes and imports.

If the marginal propensity to consume is 0.6, the tax rate is 0.2 and the import propensity is 0.1, each round's consumption is `0.6 × (1 − 0.2) = 0.48`, imports leak 0.1, and 0.38 enters the next round. The multiplier is:

`k = 1 / (1 − 0.48 + 0.1) = 1 / 0.62 ≈ 1.61`

CNY 100 billion of purchases eventually produces about CNY 161 billion of output. A CNY 50 billion tax cut raises disposable income by CNY 50 billion in the first round and consumption by `0.6 × 50 = CNY 30 billion`; the same feedback chain then yields about `30 / 0.62 ≈ CNY 48.4 billion`. The tax-cut multiplier is about 0.97, clearly below the purchases multiplier.

Automatic stabilizers work more quietly. If a downturn cuts pre-tax income by CNY 100 billion, a 20% tax rate automatically reduces tax by CNY 20 billion, transfers rise by CNY 5 billion, disposable income falls only CNY 75 billion and consumption falls CNY 45 billion; without stabilizers, consumption would fall CNY 60 billion. No new policy is enacted, but the downturn is cushioned.

## Formal expression

In a simplified closed-economy model with a proportional tax and linear consumption, the government-purchases multiplier is:

`k_G = 1 / (1 − c(1 − t) + m)`

where `c` is the marginal propensity to consume, `t` the tax rate and `m` the marginal import propensity. A change in purchases `ΔG` changes output by `ΔY = k_G × ΔG`.

The tax-cut multiplier is:

`k_T = −c / (1 − c(1 − t) + m)`

so a tax cut `ΔT` (a negative number) changes output by `ΔY = k_T × ΔT`. A CNY 50 billion cut is `ΔT = −50`, so `ΔY = −0.6 / 0.62 × (−50) ≈ CNY 48.4 billion`.

The transfer multiplier equals the tax-cut multiplier if transfers are fully treated as disposable income and spent at the same propensity. If transfers reach liquidity-constrained households, the marginal propensity may be higher and the multiplier larger; if they reach high-saving households, it is smaller.

The balanced-budget multiplier in the simplified model is:

`k_B = (1 − c) / (1 − c(1 − t) + m)`

If purchases and taxes both rise by CNY 100 billion, output rises about `0.4 / 0.62 × 100 ≈ CNY 64.5 billion`, not CNY 100 billion.

The strength of automatic stabilizers can be written as follows: when income falls by `ΔY`, tax falls automatically by `t × ΔY` and transfers rise by `s × ΔY`, so disposable income changes by `(1 − t + s) × ΔY`. Larger stabilizers make the first consumption decline smaller.

## When it applies

1. **There is spare capacity.** Multipliers are larger when demand is weak and resources idle; near full employment, purchases raise prices and rates, and the multiplier shrinks.
2. **Households spend out of income.** Liquidity-constrained, low-saving households have high spending propensities and larger multipliers; high-saving households may save a tax cut or repay debt.
3. **Tax and import leakages are stable.** Higher tax rates and import propensities reduce the multiplier; small open economies usually have smaller multipliers.
4. **Monetary policy does not offset.** If fiscal expansion raises rates and crowds out investment, the net multiplier falls; near the lower bound, fiscal multipliers are usually larger.
5. **Debt is sustainable.** High-debt countries may face higher risk premia, and households and firms may expect future tax rises and cut current spending.
6. **Supply bottlenecks are loose.** When construction, equipment or labour is scarce, spending turns more into prices than real output.

## Worked example

Assume `c = 0.6`, `t = 0.2` and `m = 0.1`. The denominator is `1 − 0.6 × 0.8 + 0.1 = 0.62`, so the purchases multiplier is `k_G = 1.61`.

CNY 100 billion of purchases raises output by about `1.61 × 100 = CNY 161 billion`. A CNY 50 billion tax cut raises first-round consumption by CNY 30 billion and total output by about `30 / 0.62 = CNY 48.4 billion`, a multiplier near 0.97. If CNY 50 billion is paid as transfers and recipients also spend 0.6, the effect is close to the tax cut; if recipients spend 0.8, first-round consumption rises CNY 40 billion and output about `40 / 0.62 = CNY 64.5 billion`.

Automatic stabilizers: a downturn cuts pre-tax income by CNY 100 billion. Tax falls CNY 20 billion and transfers rise CNY 5 billion, so disposable income falls CNY 75 billion and consumption falls `0.6 × 75 = CNY 45 billion`. Without stabilizers, disposable income falls CNY 100 billion and consumption CNY 60 billion. Stabilizers reduce the first-round consumption decline from CNY 60 billion to CNY 45 billion.

If the import propensity rises from 0.1 to 0.2, the denominator becomes 0.72 and the purchases multiplier falls to 1.39, so CNY 100 billion of spending produces only about CNY 139 billion. Near full employment, the multiplier falls further.

These are teaching assumptions, not real fiscal data.

## Putting the model to work

This section does not repeat the definition. It turns "fiscal multiplier：expenditure、Taxes and Automatic Stabilizers" into a judgement sheet a colleague can audit. First ask whether the expenditure has been absorbed by idle resources. When the output gap approaches zero, the same government spending manifests itself more in prices and imports than in real output.

1. **Fix the object and the convention.** First ask whether the expenditure has been absorbed by idle resources. When the output gap approaches zero, the same government spending manifests itself more in prices and imports than in real output. Write the entity, period, unit and control group at the top; every later number must trace back to those four fields.
2. **Keep the middle of the chain.** Then break down the expenditure structure: government procurement goes directly to demand, transfer payments first pass through household balance sheets, and tax cuts depend on the marginal propensity to consume and the beneficiaries. Do not keep only the final value; list each multiplier, haircut and timing separately and cite [5][6] here. List each multiplier, haircut and timing separately so the sensitive step is visible.
3. **Stress the assumptions.** Finally, list the automatic stabilizer separately. Unemployment benefits and progressive taxes expand automatically in recessions without requiring a re-vote in parliament, but also tighten automatically in recovery. Change at least one price, one time window and one institutional assumption, then record whether the conclusion flips.

## Data and institutional check

Before comparing "Fiscal multiplier formula" with "Spending, tax cuts and transfers", check four things: whether units and denominators match; whether nominal and real, adjusted and unadjusted series have been reconciled; whether the sample is bound by one legal and accounting regime; and whether an independent source can reproduce the order of magnitude.

## Three counterexamples

1. **Counterexample 1.** Moving the estimated multiplier from one country directly to another: import dependence, tax regime, exchange rate regime and central bank reaction function are all different. Its value is not to reject the whole article but to show where the conclusion starts to need extra evidence.
2. **Counterexample 2.** Looking only at federal spending and ignoring simultaneous retrenchment by state and local governments; the net impulse from the combined budget is likely close to zero. Its value is not to reject the whole article but to show where the conclusion starts to need extra evidence.
3. **Counterexample 3.** Using a devastated post-war sample to estimate normal-period multipliers mistook the need for reconstruction for a general rule. Its value is not to reject the whole article but to show where the conclusion starts to need extra evidence.

All three point to the same thing: the model is a conditional statement, not an unconditional forecast. State the conditions and the reader knows when to use it and when to stop.

## Decision checklist

The checklist does not replace judgement, but it stops an abstract conclusion from being pasted into a different setting.

## Interfaces with other articles

- Read together with ECO-020 to distinguish between the "multiplier formula" and the "policy implementation time lag"; the formula gives direction, and the time lag determines which year the effect falls.
- Read in conjunction with ECO-024 to examine the distribution of benefits from the stimulus; a high total multiplier does not mean that every household benefits equally.
- Read together with FIN-042 to understand the interaction between central bank interest rates and fiscal bond issuance, and avoid treating fiscal and monetary issues as two independent knobs.

Write these interfaces into your notes. A module's knowledge points should cross-check one another, not each hold in isolation and contradict each other when read together.

## Figures

<figure>
  <svg role="img" aria-labelledby="fig-fm-mech-title fig-fm-mech-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fm-mech-title">Government spending creates a multiplier through the income-consumption loop</title>
    <desc id="fig-fm-mech-desc">CNY 100 billion of government purchases becomes firm revenue, then wages and profits, then household income. Households consume at 0.6, pay 20% tax and import 10%, leaving 0.38 for the next round. The total is about CNY 161 billion. Teaching diagram.</desc>
    <rect x="14" y="46" width="118" height="74" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="26" y="70" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Government</text>
    <text x="26" y="92" font-size="10" fill="var(--muted)" font-family="inherit">CNY 100bn</text>
    <text x="26" y="110" font-size="10" fill="var(--muted)" font-family="inherit">first-round demand</text>
    <rect x="156" y="46" width="118" height="74" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="168" y="70" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Firm revenue</text>
    <text x="168" y="92" font-size="10" fill="var(--muted)" font-family="inherit">wages, materials, profit</text>
    <text x="168" y="110" font-size="10" fill="var(--muted)" font-family="inherit">becomes household income</text>
    <rect x="298" y="46" width="148" height="74" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="310" y="70" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Disposable income</text>
    <text x="310" y="92" font-size="10" fill="var(--muted)" font-family="inherit">consume 0.6 × 0.8 = 0.48</text>
    <text x="310" y="110" font-size="10" fill="var(--muted)" font-family="inherit">tax 0.2, imports 0.1</text>
    <line x1="132" y1="82" x2="156" y2="82" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="274" y1="82" x2="298" y2="82" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="164" width="432" height="58" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="188" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Next round: 0.48 consumption − 0.10 imports = 0.38 enters income</text>
    <text x="28" y="210" font-size="10" fill="var(--muted)" font-family="inherit">Total = 1 / (1 − 0.38) ≈ 1.61</text>
    <rect x="14" y="238" width="432" height="40" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="28" y="263" font-size="10.5" fill="var(--text)" font-family="inherit">CNY 100bn spending → about CNY 161bn output; taxes, saving and imports leak</text>
  </svg>
  <figcaption>Figure 1: the spending multiplier mechanism chain. The first round is direct demand; later rounds roll through consumption, with taxes, saving and imports as leakages. Under teaching assumptions, CNY 100bn of spending produces about CNY 161bn of output.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fm-calc-title fig-fm-calc-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fm-calc-title">Output from CNY 100bn purchases, CNY 50bn tax cuts and transfers</title>
    <desc id="fig-fm-calc-desc">With c=0.6, t=0.2 and m=0.1, the purchases multiplier is 1.61, so CNY 100bn produces about CNY 161bn. A CNY 50bn tax cut produces about CNY 48.4bn; CNY 50bn of transfers produces about CNY 48.4bn at a 0.6 spending propensity and CNY 64.5bn at 0.8. Teaching bar chart.</desc>
    <line x1="90" y1="230" x2="420" y2="230" stroke="var(--border)" stroke-width="1.2"></line>
    <rect x="108" y="78" width="56" height="152" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="196" y="184" width="56" height="46" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <rect x="284" y="169" width="56" height="61" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <rect x="372" y="169" width="40" height="61" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <g fill="var(--text)" font-size="10" font-family="inherit" text-anchor="middle">
      <text x="136" y="70">161</text>
      <text x="224" y="176">48.4</text>
      <text x="312" y="161">64.5</text>
      <text x="392" y="161">48.4</text>
      <text x="136" y="250">Purchases</text>
      <text x="136" y="266">CNY 100bn</text>
      <text x="224" y="250">Tax cut</text>
      <text x="224" y="266">CNY 50bn</text>
      <text x="312" y="250">Transfers</text>
      <text x="312" y="266">c=0.8</text>
      <text x="392" y="250">Transfers</text>
      <text x="392" y="266">c=0.6</text>
    </g>
    <text x="90" y="30" font-size="10.5" fill="var(--muted)" font-family="inherit">Output increase (CNY bn), c=0.6, t=0.2, m=0.1</text>
    <text x="90" y="292" font-size="10" fill="var(--muted)" font-family="inherit">For the same fiscal cost, direct first-round demand sets the multiplier.</text>
  </svg>
  <figcaption>Figure 2: output comparison of three tools. Purchases enter demand directly and have the largest multiplier; tax cuts and transfers pass through disposable income and depend on spending propensities. Teaching assumptions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fm-stab-title fig-fm-stab-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fm-stab-title">How automatic stabilizers cushion an income decline</title>
    <desc id="fig-fm-stab-desc">When pre-tax income falls CNY 100bn, a 20% tax rate cuts tax by CNY 20bn and transfers rise CNY 5bn, so disposable income falls only CNY 75bn; consumption falls CNY 45bn at a 0.6 propensity, versus CNY 60bn without stabilizers. Teaching example.</desc>
    <rect x="14" y="46" width="204" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="70" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">No stabilizers</text>
    <text x="28" y="94" font-size="10" fill="var(--muted)" font-family="inherit">income −CNY 100bn</text>
    <text x="28" y="116" font-size="10" fill="var(--muted)" font-family="inherit">consumption −CNY 60bn</text>
    <text x="28" y="134" font-size="10" fill="var(--muted)" font-family="inherit">demand falls directly</text>
    <rect x="240" y="46" width="206" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="254" y="70" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">With stabilizers</text>
    <text x="254" y="94" font-size="10" fill="var(--muted)" font-family="inherit">tax −20 / transfers +5</text>
    <text x="254" y="116" font-size="10" fill="var(--muted)" font-family="inherit">disposable income −75</text>
    <text x="254" y="134" font-size="10" fill="var(--muted)" font-family="inherit">consumption −CNY 45bn</text>
    <rect x="14" y="170" width="432" height="54" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="194" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Cushion = CNY 15bn of consumption, with no new legislation</text>
    <text x="28" y="214" font-size="10" fill="var(--muted)" font-family="inherit">Progressive tax and unemployment insurance move automatically with income.</text>
    <rect x="14" y="246" width="432" height="34" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="268" font-size="10" fill="var(--muted)" font-family="inherit">Note: stabilizers cushion demand, not supply; structural unemployment needs other tools.</text>
  </svg>
  <figcaption>Figure 3: the automatic-stabilizer cushion. Taxes fall and transfers rise automatically, shrinking the first decline in disposable income and consumption. Teaching example, not actual fiscal scale.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fm-boundary-title fig-fm-boundary-desc" viewBox="0 0 460 320" width="100%">
    <title id="fig-fm-boundary-title">Six boundary conditions for the fiscal multiplier</title>
    <desc id="fig-fm-boundary-desc">The multiplier depends on spare capacity, household spending propensities, tax and import leakages, the monetary response, debt sustainability and supply bottlenecks. A change in any one can make the same CNY 100bn of spending produce a very different output effect. Teaching checklist.</desc>
    <rect x="14" y="38" width="432" height="40" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="63" font-size="10.5" fill="var(--text)" font-family="inherit">1. Spare capacity? Yes → larger multiplier; near full employment → small</text>
    <rect x="14" y="88" width="432" height="40" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="113" font-size="10.5" fill="var(--text)" font-family="inherit">2. Liquidity-constrained households? Yes → high propensity, larger multiplier</text>
    <rect x="14" y="138" width="432" height="40" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="163" font-size="10.5" fill="var(--text)" font-family="inherit">3. High tax and import leakages? Yes → smaller multiplier</text>
    <rect x="14" y="188" width="432" height="40" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="213" font-size="10.5" fill="var(--text)" font-family="inherit">4. Will monetary policy offset? Yes → higher rates crowd out investment</text>
    <rect x="14" y="238" width="432" height="40" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="263" font-size="10.5" fill="var(--text)" font-family="inherit">5. Is debt sustainable? High debt → risk premia and expected tax rises</text>
    <rect x="14" y="288" width="432" height="28" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="307" font-size="10.5" fill="var(--text)" font-family="inherit">6. Tight supply bottlenecks? Yes → spending becomes prices, not output</text>
  </svg>
  <figcaption>Figure 4: the boundary of the multiplier. Spare capacity, spending propensities, taxes and imports, monetary policy, debt and supply bottlenecks jointly set the multiplier; teaching checklist, not a fixed coefficient table.</figcaption>
</figure>

## Common mistakes

**“The multiplier is a fixed constant.”** It varies with the state of the economy. It is larger when resources are idle and smaller near full employment, with high import leakage or high debt risk. Treating 1.6 as a permanent parameter overstates stimulus.

**“A CNY 100bn tax cut equals CNY 100bn of purchases.”** A tax cut raises disposable income first, and only the consumed part becomes demand; purchases enter demand in the first round. The multipliers differ, and transfers also depend on recipient spending propensities.

**“Automatic stabilizers widen the deficit, so they are bad.”** A wider deficit in a downturn is the design function of stabilizers; forcing a balanced budget deepens the recession. Read the structural balance, not the cyclical deficit alone.

**“Fiscal expansion always crowds out investment.”** Crowding out depends on the rate response and spare capacity. When demand is weak and rates are insensitive, crowding out is small; near full employment it is larger.

**“Multiplier arithmetic can forecast output precisely.”** The model gives direction and policy ranking, not a precise forecast. Expectations, supply bottlenecks, financial conditions and measurement all create error.

<figure>
  <svg role="img" aria-labelledby="eco-040-en-fig5-title eco-040-en-fig5-desc" viewBox="0 0 460 300" width="100%">
    <title id="eco-040-en-fig5-title">Sensitivity to parameter changes</title>
    <desc id="eco-040-en-fig5-desc">Four teaching scenarios for Fiscal multiplier formula: base 100, higher haircut, higher cost and longer lag reduce the result to 74, 88 and 61. Numbers are teaching assumptions, not measurements.</desc>
    <rect x="14" y="10" width="432" height="30" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="11.5" font-weight="650" fill="var(--text)">One model, four assumptions</text>
    <line x1="40" y1="236" x2="430" y2="236" stroke="var(--border)"></line>
    <rect x="54" y="94" width="58" height="142" fill="var(--accent)" opacity="0.55"></rect>
    <text x="83" y="86" text-anchor="middle" font-size="10" fill="var(--text)">100</text>
    <text x="83" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">Base</text>
    <rect x="152" y="131" width="58" height="105" fill="var(--accent)" opacity="0.65"></rect>
    <text x="181" y="123" text-anchor="middle" font-size="10" fill="var(--text)">74</text>
    <text x="181" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">Haircut +10%</text>
    <rect x="250" y="111" width="58" height="125" fill="var(--accent)" opacity="0.75"></rect>
    <text x="279" y="103" text-anchor="middle" font-size="10" fill="var(--text)">88</text>
    <text x="279" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">Cost +10%</text>
    <rect x="348" y="150" width="58" height="86" fill="var(--accent)" opacity="0.8500000000000001"></rect>
    <text x="377" y="142" text-anchor="middle" font-size="10" fill="var(--text)">61</text>
    <text x="377" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">Lag +2q</text>
  </svg>
  <figcaption>Figure 5：Sensitivity to parameter changes。 Four scenarios share one teaching model; bar heights show direction and scale, not statistical estimates.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="eco-040-en-fig6-title eco-040-en-fig6-desc" viewBox="0 0 460 300" width="100%">
    <title id="eco-040-en-fig6-title">Usability matrix for the conclusion</title>
    <desc id="eco-040-en-fig6-desc">Four boundary conditions: Moving the estimated multiplier from one country d…; Looking only at federal spending and ignoring simu…; Using a devastated post-war sample to estimate nor…. Extrapolate only when most hold; otherwise downgrade to scenario analysis.</desc>
    <text x="230" y="40" text-anchor="middle" font-size="11.5" font-weight="650" fill="var(--text)">Boundaries before conclusions</text>
    <rect x="24" y="66" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="86" font-size="10.5" font-weight="700" fill="var(--accent)">Mostly holds</text>
    <foreignObject x="34" y="94" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">Extend, record version</div></foreignObject>
    <rect x="238" y="66" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="248" y="86" font-size="10.5" font-weight="700" fill="var(--accent)">One key gap</text>
    <foreignObject x="248" y="94" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">Downgrade to scenario</div></foreignObject>
    <rect x="24" y="172" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="192" font-size="10.5" font-weight="700" fill="var(--accent)">Definitions differ</text>
    <foreignObject x="34" y="200" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">Recalculate first</div></foreignObject>
    <rect x="238" y="172" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="248" y="192" font-size="10.5" font-weight="700" fill="var(--accent)">Mechanism reverses</text>
    <foreignObject x="248" y="200" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">Conclusion unusable</div></foreignObject>
  </svg>
  <figcaption>Figure 6：Usability matrix for the conclusion。 The matrix is a decision tool, not a probability estimate; any cell in the right or bottom row sends you back to the data check.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-040-centraldebt-7-en-t wbf-eco-040-centraldebt-7-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-040-centraldebt-7-en-t">Central government debt (% of GDP): four countries (1990–2025)</title>
<desc id="wbf-eco-040-centraldebt-7-en-d">World Bank annual central government debt as a share of GDP; complete annual observations for four countries from 1990 to 2025 (36 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,172.0 52.9,167.0 63.7,164.2 74.6,160.3 85.4,159.6 96.3,158.4 107.1,157.8 118.0,160.5 128.9,162.7 139.7,168.1 150.6,174.6 161.4,175.8 172.3,178.7 183.1,181.2 194.0,185.1 204.9,185.7 215.7,188.1 226.6,191.7 237.4,186.4 248.3,179.5 259.1,179.5 270.0,178.7 280.9,177.3 291.7,179.4 302.6,181.0 313.4,177.1 324.3,177.0 335.1,178.4 346.0,179.5 356.9,179.3 367.7,160.8 378.6,165.9 389.4,174.0 400.3,173.1 411.1,169.9 422.0,168.2"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,215.3 52.9,214.7 63.7,212.8 74.6,210.0 85.4,208.7 96.3,206.6 107.1,206.2 118.0,204.5 128.9,202.5 139.7,204.4 150.6,203.7 161.4,204.6 172.3,200.3 183.1,201.1 194.0,200.6 204.9,200.6 215.7,203.8 226.6,205.6 237.4,206.0 248.3,207.3 259.1,207.9 270.0,207.7 280.9,207.6 291.7,208.6 302.6,208.3 313.4,208.4 324.3,209.3 335.1,208.5 346.0,209.9 356.9,209.7 367.7,208.0 378.6,209.0 389.4,211.1 400.3,209.2 411.1,206.5 422.0,207.3"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,199.5 52.9,200.4 63.7,199.4 74.6,195.1 85.4,190.6 96.3,148.6 107.1,149.5 118.0,148.6 128.9,147.0 139.7,149.4 150.6,149.4 161.4,152.3 172.3,150.4 183.1,150.2 194.0,146.9 204.9,145.4 215.7,145.5 226.6,144.1 237.4,134.2 248.3,118.5 259.1,112.0 270.0,101.0 280.9,98.3 291.7,103.1 302.6,95.5 313.4,97.6 324.3,90.2 335.1,86.4 346.0,89.4 356.9,87.8 367.7,56.7 378.6,66.3 389.4,105.9 400.3,107.8 411.1,112.6 422.0,111.1"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,190.2 52.9,187.5 63.7,185.7 74.6,183.8 85.4,184.6 96.3,184.7 107.1,185.1 118.0,187.4 128.9,190.0 139.7,193.0 150.6,196.9 161.4,180.0 172.3,178.7 183.1,176.7 194.0,176.3 204.9,176.4 215.7,177.4 226.6,177.2 237.4,170.1 248.3,159.6 259.1,151.6 270.0,147.6 280.9,144.0 291.7,142.6 302.6,142.4 313.4,142.0 324.3,140.3 335.1,141.1 346.0,139.8 356.9,138.4 367.7,117.2 378.6,122.7 389.4,127.5 400.3,125.8 411.1,124.5 422.0,123.3"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">208.4 % of GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-2.4 % of GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">Canada</text>
<text x="138" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">Switzerland</text>
<text x="228" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">United Kingdom</text>
<text x="318" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">United States</text>
</svg>
  <figcaption>Figure 7: Central government debt (% of GDP): four countries (1990–2025). Unit: % of GDP; sample: 4 countries, complete annual series from 1990 to 2025, 36 annual observations (Canada, Switzerland, United Kingdom, United States); Source: World Bank Open Data (GC.DOD.TOTL.GD.ZS), see source [15]; reproducible data table: docs/data-verification/wb-eco-040-centraldebt.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-040-gov-revenue-8-en-t wbf-eco-040-gov-revenue-8-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-040-gov-revenue-8-en-t">Government revenue excluding grants (% of GDP): five countries (1995–2024)</title>
<desc id="wbf-eco-040-gov-revenue-8-en-d">World Bank government revenue excluding grants as a share of GDP; complete annual observations for five countries from 1995 to 2024 (30 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,172.4 55.1,174.3 68.2,174.2 81.3,176.2 94.4,171.3 107.5,172.4 120.6,179.6 133.7,180.5 146.8,176.3 159.9,185.7 173.0,186.8 186.1,188.6 199.2,190.4 212.3,188.2 225.4,180.4 238.6,187.7 251.7,184.1 264.8,182.2 277.9,181.0 291.0,181.0 304.1,181.6 317.2,182.2 330.3,181.1 343.4,179.0 356.5,177.2 369.6,178.0 382.7,180.3 395.8,184.6 408.9,186.5 422.0,180.3"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,70.5 55.1,62.7 68.2,63.6 81.3,66.1 94.4,61.8 107.5,69.3 120.6,66.5 133.7,71.6 146.8,76.2 159.9,75.8 173.0,74.8 186.1,72.7 199.2,76.6 212.3,76.9 225.4,81.8 238.6,70.7 251.7,72.9 264.8,65.9 277.9,59.4 291.0,57.9 304.1,60.0 317.2,61.6 330.3,56.7 343.4,59.4 356.5,70.0 369.6,72.8 382.7,75.9 395.8,69.4 408.9,83.9 422.0,81.2"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,91.9 55.1,89.8 68.2,79.0 81.3,106.3 94.4,103.0 107.5,118.5 120.6,119.7 133.7,122.6 146.8,124.0 159.9,127.5 173.0,129.7 186.1,121.3 199.2,113.2 212.3,110.9 225.4,103.8 238.6,105.4 251.7,107.9 264.8,97.2 277.9,93.7 291.0,95.7 304.1,96.6 317.2,96.0 330.3,99.6 343.4,100.6 356.5,94.4 369.6,90.4 382.7,92.5 395.8,98.7 408.9,102.7 422.0,95.8"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,173.0 55.1,175.0 68.2,177.1 81.3,173.7 94.4,172.5 107.5,174.3 120.6,173.1 133.7,182.6 146.8,186.5 159.9,184.5 173.0,178.8 186.1,175.0 199.2,169.8 212.3,197.5 225.4,215.3 238.6,199.9 251.7,203.8 264.8,204.2 277.9,188.4 291.0,185.4 304.1,191.4 317.2,194.5 330.3,195.2 343.4,189.7 356.5,189.1 369.6,178.4 382.7,171.5 395.8,174.5 408.9,174.9 422.0,175.6"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,104.2 55.1,65.0 68.2,118.6 81.3,127.0 94.4,129.6 107.5,141.8 120.6,138.6 133.7,137.4 146.8,138.4 159.9,153.4 173.0,147.7 186.1,144.6 199.2,140.9 212.3,145.9 225.4,161.4 238.6,157.4 251.7,153.0 264.8,151.3 277.9,153.7 291.0,154.9 304.1,153.4 317.2,150.9 330.3,145.4 343.4,141.0 356.5,140.7 369.6,136.3 382.7,127.5 395.8,142.8 408.9,129.1 422.0,128.1"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">46.7 % of GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">22.8 % of GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1995</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">Germany</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">France</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Italy</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Spain</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">Poland</text>
</svg>
  <figcaption>Figure 8: Government revenue excluding grants (% of GDP): five countries (1995–2024). Unit: % of GDP; sample: 5 countries, complete annual series from 1995 to 2024, 30 annual observations (Germany, France, Italy, Spain, Poland); Source: World Bank Open Data (GC.REV.XGRT.GD.ZS), see source [16]; reproducible data table: docs/data-verification/wb-eco-040-gov-revenue.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbd-eco-040-fiscal-balance-9-en-t wbd-eco-040-fiscal-balance-9-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbd-eco-040-fiscal-balance-9-en-t">General government revenue minus expense as % of GDP: five euro-area economies (2004–2022)</title>
<desc id="wbd-eco-040-fiscal-balance-9-en-d">General government revenue as % of GDP minus general government expense as % of GDP; positive values are surpluses and negative values are deficits.</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,105.5 63.1,107.2 84.2,96.0 105.3,86.1 126.4,86.0 147.6,103.1 168.7,116.3 189.8,85.7 210.9,79.1 232.0,77.8 253.1,72.7 274.2,72.4 295.3,72.4 316.4,72.3 337.6,67.4 358.7,70.1 379.8,115.1 400.9,123.4 422.0,114.8"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,120.4 63.1,119.3 84.2,111.2 105.3,113.0 126.4,116.8 147.6,156.7 168.7,155.1 189.8,139.6 210.9,136.5 232.0,133.2 253.1,131.5 274.2,127.4 295.3,126.4 316.4,123.1 337.6,112.5 358.7,114.2 379.8,181.9 400.9,165.4 422.0,144.6"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,117.5 63.1,123.9 84.2,118.5 105.3,101.7 126.4,114.2 147.6,140.9 168.7,129.7 189.8,123.9 210.9,126.9 232.0,124.8 253.1,125.8 274.2,126.6 295.3,122.4 316.4,124.6 337.6,121.4 358.7,110.8 379.8,190.2 400.9,185.6 422.0,179.5"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,92.3 63.1,67.6 84.2,61.4 105.3,56.7 126.4,107.1 147.6,171.4 168.7,140.5 189.8,142.9 210.9,215.3 232.0,165.5 253.1,152.9 274.2,141.3 295.3,143.3 316.4,133.0 337.6,129.3 358.7,132.5 379.8,204.7 400.9,174.1 422.0,146.3"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,143.7 63.1,126.7 84.2,119.4 105.3,97.8 126.4,112.2 147.6,143.1 168.7,137.6 189.8,111.7 210.9,111.7 232.0,124.0 253.1,116.8 274.2,104.9 295.3,108.4 316.4,95.2 337.6,76.6 358.7,84.2 379.8,148.6 400.9,99.5 422.0,110.6"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">4.1 % of GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-13.4 % of GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2004</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2022</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">Germany</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">France</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Italy</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Spain</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">Poland</text>
</svg>
  <figcaption>Figure 9: General government revenue minus expense as % of GDP: five euro-area economies (2004–2022). Unit: % of GDP; sample: 5 countries (Germany, France, Italy, Spain, Poland), complete annual series from 2004 to 2022, 19 annual observations; calculation: general government revenue (% of GDP, GC.REV.XGRT.GD.ZS) minus general government expense (% of GDP, GC.XPN.TOTL.GD.ZS); Source: World Bank Open Data (GC.REV.XGRT.GD.ZS, GC.XPN.TOTL.GD.ZS), see sources [16] [17]; reproducible data table: docs/data-verification/wb-eco-040-fiscal-balance.csv.</figcaption>
</figure>

<!-- flagship-topup-2026-11-25 -->
## Evidence grades: who can check this claim

For "Fiscal multiplier formula", the source can usually support what it is, who publishes it and how it is measured. It cannot automatically support "the same happens in another market". Pull out the third-layer sentences and the reader can see where the risk sits.

For replication, give one person the raw numbers and assumptions and ask them to reach the same order of magnitude. If they cannot, the article is missing a step, not the reader.

<!-- flagship-topup-2026-11-25 -->
## Related

- **ECO-020 Fiscal Policy and the Multiplier** covers budgets, deficits and stabilization; this article separates the multiplier formula, three tools and automatic stabilizers.
- **ECO-019 Monetary Policy Transmission** matters because fiscal expansion depends on whether monetary policy offsets it; interest-rate, credit and exchange-rate channels change the net multiplier.
- **ECO-011 Public Finance and Taxation** matters because tax structure shapes disposable income, spending propensities and the strength of automatic stabilizers.

## Exercises

1. Concept check: what is the first-round demand difference between purchases, tax cuts and transfers? Which multiplier is usually largest?
2. Calculation: with c=0.7, t=0.2 and m=0.1, what is the purchases multiplier? How much output does CNY 50bn of spending produce?
3. Boundary: an economy is near full employment, has a high import propensity and the central bank is raising rates. Why might the multiplier from CNY 100bn of spending be far below 1.6?
4. **Convention stress test.** Replace "Fiscal multiplier formula" with another source's definition, list two differences and say whether the conclusion still holds.
5. **Counterfactual.** If Spending, tax cuts and transfers moved in the opposite direction, which intermediate quantity changes first and what happens to the conclusion?
6. In "Fiscal Multipliers: Spending, Taxes and Automatic Stabilizers": **Data check.** Take one number, find its denominator and base period; if the source omits them, say how you would handle the gap.
7. In "Fiscal Multipliers: Spending, Taxes and Automatic Stabilizers": **Writing exercise.** Explain the conclusion to a non-specialist in three sentences, with one condition and one counterexample.
8. **Source check.** Return to source [1], Principles of Economics 3e, 30.4 Using Fiscal Policy to Fight Recession, Unemployment, and Inflation, and locate one checkable fact about "Fiscal multiplier formula" used in "Fiscal Multipliers: Spending, Taxes and Automatic Stabilizers". Record its publication date and definition; if the figure were later revised, identify which conclusion in the article would need rewriting.
9. **Three-sentence explanation.** Explain the central conclusion of "Fiscal Multipliers: Spending, Taxes and Automatic Stabilizers" to a reader with no background in no more than three sentences. Include one limitation and avoid undefined jargon.
10. **Source check (advanced).** In "Fiscal Multipliers: Spending, Taxes and Automatic Stabilizers", which claim does registered core source [1] ("Principles of Economics 3e, 30.4 Using Fiscal Policy to Fight Recession, Unemployment, and Infl…") support? State the claim and give two checks for the source's currency and definition.
11. **Cross-article synthesis (advanced).** The Related section notes: ECO-020 Fiscal Policy and the Multiplier covers budgets, deficits and stabilization; this article separates the multiplier formula, three tools and automatic stabilizers. Using the core concepts of "Fiscal Multipliers: Spending, Taxes and Automatic Stabilizers", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**10.** Reference answer: source [1] is OpenStax, "Principles of Economics 3e, 30.4 Using Fiscal Policy to Fight Recession, Unemployment, and Inflation" (https://openstax.org/books/principles-economics-3e/pages/30-4-using-fiscal-policy-to-fight-recession-unemployment-and-inflation, accessed 2026-11-23), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**11.** Reference answer: ECO-020 Fiscal Policy and the Multiplier covers budgets, deficits and stabilization; this article separates the multiplier formula, three tools and automatic stabilizers. In light of the article's core idea: A fiscal multiplier is the change in equilibrium output for a one-unit change in government purchases, taxes or transfers.  Also state the boundary or counterexample: There is spare capacity.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-040-01"></div>

<div data-photo="PH-ECO-040-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Used to check that expansionary fiscal policy shifts aggregate demand through higher spending or tax cuts, and that spending and tax tools differ; numbers are teaching examples. |
| [2] OpenStax | Used to check the basic structure of the marginal propensity to consume, expenditure multiplier and aggregate-demand feedback; the text adds tax and import leakages as extensions, not as the original model. |
| [3] Board of Governors of the Federal Reserve System | Used to check that the effect of fiscal stimulus on output and inflation depends on policy design and the state of the economy, so a single multiplier is not a fixed forecast; the text cites no unverified specific estimate. |
| [4] IMF | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] World Bank Data | Background check for "Fiscal multiplier formula"; the article cites only the definition, institution or data entry point, with exact numbers left to the original. |
| [6] Federal Reserve Bank of St. Louis (FRED) | Background check for "Fiscal multiplier formula"; the article cites only the definition, institution or data entry point, with exact numbers left to the original. |
| [7] World Bank | The World Bank World Development Indicators series “Control of Corruption - Governance score (0-100)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank World Development Indicators series “Regulatory Quality - Governance score (0-100)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank World Development Indicators series “Political Stability - Governance estimate (approx. -2.5 to +2.5)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Taxes on exports (% of tax revenue)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Public spending on total education (% of total public spending)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Public spending on basic education (% of public spending on total education)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [13] World Bank | The World Bank Open Data indicator “Public recurrent spending on total education (% of total public recurrent spending)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [14] World Bank | The World Bank Open Data indicator “Subsidies and other transfers (current LCU)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [15] World Bank | Used to show long-run changes in central-government debt burdens; the series excludes subnational debt and is not general-government debt. |
| [16] World Bank | Used to show the long-run scale and cyclical movement of government revenue; the series is general government revenue excluding grants and differs from itemised revenue tables. |
| [17] World Bank | Used to check the World Bank fiscal revenue series; the revenue-minus-expense figure in this article uses this series as the positive term and subtracts general government expense (GC.XPN.TOTL.GD.ZS), with the overlapping-year window stated in the caption. |

## Sources

1. OpenStax, *Principles of Economics 3e*, 30.4 Using Fiscal Policy to Fight Recession, Unemployment, and Inflation. https://openstax.org/books/principles-economics-3e/pages/30-4-using-fiscal-policy-to-fight-recession-unemployment-and-inflation
2. OpenStax, *Principles of Economics 3e*, 25.2 The Building Blocks of Keynesian Analysis. https://openstax.org/books/principles-economics-3e/pages/25-2-the-building-blocks-of-keynesian-analysis
3. Board of Governors of the Federal Reserve System, *FEDS 2010-43, The Effect of Fiscal Stimulus on Output and Inflation*. https://www.federalreserve.gov/pubs/feds/2010/201043/
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm> (accessed 2026-11-25)
5. World Bank. *GDP (current US$), indicator NY.GDP.MKTP.CD, metadata definition*. World Bank Data. <https://data.worldbank.org/indicator/NY.GDP.MKTP.CD> (accessed 2026-11-25)
6. Federal Reserve Bank of St. Louis. *Real Potential Gross Domestic Product (GDPPOT), series notes*. Federal Reserve Bank of St. Louis (FRED). <https://fred.stlouisfed.org/series/GDPPOT> (accessed 2026-11-25)
7. World Bank. *Control of Corruption - Governance score (0-100) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/GOV_WGI_CC_SC> (accessed 2026-12-19)
8. World Bank. *Regulatory Quality - Governance score (0-100) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/GOV_WGI_RQ_SC> (accessed 2026-12-19)
9. World Bank. *Political Stability - Governance estimate (approx. -2.5 to +2.5) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/GOV_WGI_PV_EST> (accessed 2026-12-19)
10. World Bank. *Taxes on exports (% of tax revenue) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.TAX.EXPT.ZS> (accessed 2026-12-19)
11. World Bank. *Public spending on total education (% of total public spending) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/4.1_TOTAL.EDU.SPENDING> (accessed 2026-12-19)
12. World Bank. *Public spending on basic education (% of public spending on total education) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/4.2_BASIC.EDU.SPENDING> (accessed 2026-12-19)
13. World Bank. *Public recurrent spending on total education (% of total public recurrent spending) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/4.3_TOTAL.EDU.RECURRENT> (accessed 2026-12-19)
14. World Bank. *Subsidies and other transfers (current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.XPN.TRFT.CN> (accessed 2026-12-19)
15. World Bank. *World Bank Open Data indicator GC.DOD.TOTL.GD.ZS: Central government debt, total (% of GDP)*. World Bank. <https://data.worldbank.org/indicator/GC.DOD.TOTL.GD.ZS> (accessed 2026-12-21)
16. World Bank. *World Bank Open Data indicator GC.REV.XGRT.GD.ZS: Revenue, excluding grants (% of GDP)*. World Bank. <https://data.worldbank.org/indicator/GC.REV.XGRT.GD.ZS> (accessed 2026-12-21)
17. World Bank. *World Bank Open Data indicator GC.XPN.TOTL.GD.ZS: Expense (% of GDP)*. World Bank. <https://data.worldbank.org/indicator/GC.XPN.TOTL.GD.ZS> (accessed 2026-12-21)
