---
lang: en
title: Externalities and Public Goods
slug: externalities-and-public-goods
summary: Externalities are effects on third parties that prices do not reflect, while public goods are nonexcludable and non-rival; both make market provision diverge from the efficient quantity.
---


## Definition

**Externalities** are effects of a market exchange on third parties that prices do not reflect. A **negative externality** harms third parties; a **positive externality** benefits them [1]. A **public good** is both nonexcludable and non-rival: no one can prevent others from using it, and one person's use does not reduce what others can use [3].

## Intuition

A factory discharges wastewater, and downstream residents bear the cleanup cost. The factory counts materials and wages but not the pollution, so output exceeds the social optimum [1]. Vaccination lowers others' infection risk, a positive externality, so the market may provide too little. A flood barrier cannot protect only those who pay, and protecting one more household costs almost nothing. If each household decides alone and hopes others will pay, the barrier may never be built even when total benefits exceed the cost.

## Formal expression

Let Q be output, P price, PMC private marginal cost, and MEC marginal external cost. Then `SMC = PMC + MEC`. Market equilibrium satisfies `P = PMC`, while the optimum satisfies `P = SMC`; with a negative externality the market produces too much [1]. A Pigouvian tax equal to MEC at the optimal quantity aligns private and social costs [2]. The efficiency condition for a public good is `Σ MRS_i = MC`: the sum of users' marginal rates of substitution equals marginal cost. With voluntary payment, free riding pushes provision lower [3].

## When it applies

1. **The effect does not pass through prices.** Effects transmitted through input prices or wages are pecuniary externalities, not the externalities discussed here.
2. **External cost can be measured.** A Pigouvian tax needs an estimate of marginal external damage; error moves the tax from the optimum.
3. **Both public-good properties hold.** Nonexcludable but rival goods are common resources [3]; non-rival but excludable goods are closer to club goods.
4. **Distribution and administrative cost are set aside.** The efficiency condition does not say who bears the pollution or the tax.
5. **The comparison is static.** Curves are stable; accumulated pollution or technical change alters the optimal tax.

Scope note: the Samuelson condition ΣMRS=MC, the phrases “monetary externality” and “club good”, and the precise rule that a Pigouvian tax should equal the marginal external cost at the optimum are all outside the supports of the three OpenStax sources registered here (the 13.3 review found no term “club good”, and 12.3 does not state the precise rule). They are presented as textbook convention and model assumptions: a methodological statement, not a conclusion quoted from the registered sources.

## Worked example

All numbers are teaching assumptions. Demand is `P = 110 - Q`, `PMC = 20 + Q` (yuan per unit), and each unit imposes `MEC = 30` yuan, so `SMC = 50 + Q`.

Market: `110 - Q = 20 + Q` gives Q = 45 and P = 65 yuan.
Social optimum: `110 - Q = 50 + Q` gives Q = 30 and P = 80 yuan.

| Case | Output Q | Price P | Private cost PMC | Social cost SMC |
| --- | ---: | ---: | ---: | ---: |
| Market equilibrium | 45 | 65 | 65 | 95 |
| Social optimum | 30 | 80 | 50 | 80 |

The market overproduces by 45 − 30 = 15 units. The gap between SMC and demand widens linearly from 0 yuan at Q = 30 to 30 yuan at Q = 45, so the deadweight loss is the triangle between the two curves, `0.5 × 30 × 15 = 225` yuan. A tax of 30 yuan per unit, equal to MEC, raises effective private marginal cost to `50 + Q`, the same as SMC; consumers pay 80 yuan, producers net 80 − 30 = 50 yuan per unit, and output returns to 30 units. Public-good example: a flood barrier costs 100 yuan and two households each value it at 60 yuan. Total value, 120 yuan, exceeds the cost, so building it is efficient [3], but neither household gains by paying alone (100 yuan of cost for 60 yuan of benefit).

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-externality-title fig-externality-desc" viewBox="0 0 440 280" width="100%">
    <title id="fig-externality-title">Market equilibrium and social optimum under a negative externality</title>
    <desc id="fig-externality-desc">Axes: output and price. Demand slopes down; private and social marginal cost slope up. Market equilibrium: 45 units at 65 yuan; social optimum: 30 at 80; shaded triangle: deadweight loss 225 yuan.</desc>
    <g stroke="var(--border)" stroke-width="1">
      <line x1="60" y1="230" x2="400" y2="230"></line>
      <line x1="60" y1="230" x2="60" y2="40"></line>
    </g>
    <line x1="60" y1="40" x2="380" y2="144" stroke="var(--accent)" stroke-width="2.2"></line>
    <line x1="60" y1="195" x2="380" y2="92" stroke="var(--muted)" stroke-width="2"></line>
    <line x1="60" y1="144" x2="380" y2="40" stroke="var(--gold)" stroke-width="2.2"></line>
    <polygon points="220,92 300,118 300,66" fill="var(--accent)" opacity="0.18"></polygon>
    <g stroke="var(--border)" stroke-width="1" stroke-dasharray="3 3">
      <line x1="300" y1="118" x2="300" y2="230"></line>
      <line x1="220" y1="92" x2="220" y2="230"></line>
      <line x1="60" y1="118" x2="300" y2="118"></line>
      <line x1="60" y1="92" x2="220" y2="92"></line>
    </g>
    <circle cx="300" cy="118" r="4" fill="var(--accent)"></circle>
    <circle cx="220" cy="92" r="4" fill="var(--gold)"></circle>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="352" y="248">output Q</text>
      <text x="16" y="38">price P</text>
      <text x="40" y="250">0</text>
      <text x="212" y="248">30</text>
      <text x="292" y="248">45</text>
      <text x="38" y="121">65</text>
      <text x="38" y="96">80</text>
      <text x="38" y="70">95</text>
      <text x="330" y="162" fill="var(--accent)">demand D</text>
      <text x="350" y="114" fill="var(--muted)">PMC</text>
      <text x="338" y="48" fill="var(--gold)">SMC</text>
      <text x="281" y="97" fill="var(--accent)">DWL</text>
    </g>
  </svg>
  <figcaption>Figure 1: market output 45 exceeds the social optimum 30; the shaded area is a deadweight loss of 225 yuan. A teaching model, not real industry data.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

## Common mistakes

**Any side effect is an externality.** Lost profit from competition is price transmission, not an externality.

**Public goods are whatever government provides.** The test is the two properties, not the provider.

**Positive externalities cause overproduction.** They cause underprovision; negative externalities cause overproduction.

**A Pigouvian tax bans pollution.** It makes firms bear the external cost and usually leaves some output.

<!-- kp-supplement:start -->
## Knowledge-point review

### externality

**Definition**: An externality is an uncompensated cost or unpaid benefit imposed on parties outside a transaction, either negative or positive.

**Mechanism**: It makes private costs and benefits diverge from social ones, so output is too high or low; Pigouvian taxes, subsidies, property rights and regulation can internalise it.

**Example**: For example, factory pollution imposes health costs on downstream residents not reflected in steel prices, so output tends to be too high.

**Boundary**: Externalities require causal impact and welfare relevance; identifying affected parties, measuring costs and avoiding double counting are hard, and Coasean solutions need clear rights and low transaction costs.

### public goods

**Definition**: Public goods are non-excludable and non-rival: one person's use does not exclude others or reduce what they can use.

**Mechanism**: Non-excludability invites free riding and underprovision; public provision, tax finance, club goods and co-production are common responses.

**Example**: For example, street lighting illuminates the whole street and cannot be limited to payers, so voluntary funding often falls short.

**Boundary**: Pure public goods are rare and many are quasi-public; exclusion technology, congestion and community boundaries change publicness, and public provision is not automatically efficient.

### common-pool resources

**Definition**: Common-pool resources are non-excludable but rival, such as fisheries, pastures and groundwater, and overuse can exhaust them.

**Mechanism**: Each user bears only part of the cost, so collective action tends toward over-extraction; quotas, property rights, community rules and pricing can restrain use.

**Example**: For example, each boat in an open fishery catches a little more until the stock collapses, with short-term gain and shared long-term cost.

**Boundary**: Tragedy of the commons is not inevitable; Ostrom-style community governance can work with clear boundaries, cheap monitoring and participatory rules, though scale and mobility weaken it.

### efficiency and equity

**Definition**: Efficiency means achieving goals with minimal waste under given resources and technology; equity concerns how benefits, opportunities and burdens are distributed.

**Mechanism**: Efficiency gains can widen inequality and redistribution can weaken incentives; compensation principles, opportunity fairness and maximin criteria offer different standards.

**Example**: For example, removing a subsidy may allocate resources better yet sharply raise low-income households' burdens, requiring offsetting transfers.

**Boundary**: There is no unique aggregation of efficiency and equity; welfare functions, rights and procedural justice carry different weights, so a Pareto improvement is not automatically acceptable.

### general equilibrium and social choice

**Definition**: General equilibrium studies how prices and quantities clear across many markets at once; social choice studies how individual preferences aggregate into collective decisions.

**Mechanism**: General equilibrium stresses budgets, relative prices and cross-market feedback; social choice uses Arrow conditions, voting rules and welfare functions to aggregate preferences.

**Example**: For example, an energy price rise affects transport, food and wages at once, so partial-market analysis misses the chain.

**Boundary**: General equilibrium relies on strong assumptions such as perfect competition, no externalities and stable preferences; social choice faces disputes over intensity, capability and procedural legitimacy.
### Data and institutional check: externality

Before using "externality" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns negative externality.

Third, the institutional boundary. public good is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: externality

Learning "externality" should not stop at a definition. The real exercise is to separate it from "negative externality": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "public good" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of externality still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind negative externality reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "externality" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "negative externality" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: externality, public goods, common-pool resources

| Check | Question | Failure signal |
| --- | --- | --- |
| externality | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| public goods | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| common-pool resources | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Point-by-point knowledge check (ECO-M06)

This module registers 5 knowledge points: externality; public goods; common-pool resources; efficiency and equity; general equilibrium and social choice. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- externality (linked articles: ECO-010, ECO-038, ECO-049): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- public goods (linked articles: ECO-010, ECO-038, ECO-049): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- common-pool resources (linked articles: ECO-010, ECO-038, ECO-049): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- efficiency and equity (linked articles: ECO-010, ECO-038, ECO-049): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- general equilibrium and social choice (linked articles: ECO-010, ECO-038, ECO-049): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: Public Goods and Common-Pool Resources: Why Voluntary Provision Fails (ECO-049), Externalities and Public Goods: Case Study on "Externalities" and "Public Goods" (ECO-078), Public Goods and Common-Pool Resources: Non-rivalry, Non-excludability and Governance Boundaries (ECO-084).
- Prerequisites: supply, demand, and equilibrium (ECO-005); competition and monopoly (ECO-009).
- Related: production and cost (ECO-008); GDP and national accounts (ECO-011).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Externalities and Public Goods: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Externalities and Public Goods — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Externalities and Public Goods: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Externalities</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">are effects on…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Externalities</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">are effects on</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">third parties</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">that prices do</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">not reflect…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Externalities…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Externalities</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">are effects of</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a market exchang</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">e on third…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">All numbers are</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">teaching assumpti…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">All numbers are</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">teaching assumpt</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ions.</text>
    </g>
    <line x1="108" y1="144" x2="123" y2="144" stroke="var(--border)" stroke-width="1.1"/>
    <path d="M120 140 L125 144 L120 148" fill="none" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="217" y1="144" x2="232" y2="144" stroke="var(--border)" stroke-width="1.1"/>
    <path d="M229 140 L234 144 L229 148" fill="none" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="14" y1="250" x2="326" y2="250" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="266" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reading order: test the problem, then the mechanism, then whether the judgment overreaches.</text>
    <text x="14" y="280" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">If a middle step lacks evidence, later conclusions are hypotheses, not facts.</text>
    <text x="14" y="294" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Structural illustration, not a new data chart; sample is the article's own argument.</text>
  </svg>
  <figcaption>Figure 2: Externalities and Public Goods — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Externalities and Public Goods: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Externalities and Public Goods: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Externalities are effects</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">of a market exchange on</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">third parties that prices</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">do not reflect.…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Any side effect is an</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">externality.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Externalities and Public Goods — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Externalities and Public Goods: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Externalities and Public Goods: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Externalities are</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">effects on third…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Externalities are</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">effects of a market…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Any side effect is an</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">externality.…</text>
    </g>
    <g>
      <rect x="14" y="168" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="188" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Check</text>
      <text x="82" y="188" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Define first, then compare; never judge</text>
      <text x="82" y="204" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">labels only</text>
      <text x="200" y="188" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Correlation is not causation; a local case is not universal</text>
    </g>
    <text x="14" y="244" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Comparison illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 4: Externalities and Public Goods — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Concept check.** Which is closest to a public good? A. A toll road; B. National defense; C. Bread; D. Pay television.
2. **Calculation.** If `MEC` rises to 40 yuan with demand and `PMC` unchanged, what are the social optimum quantity and price?
3. **Conditions.** Why should the Pigouvian tax equal MEC at the optimal quantity rather than at the market quantity?
4. In 100 words, state the core metric in "Externalities and Public Goods", including its denominator and unit.
5. Write "externality" and "negative externality" as observable variables and name the time gap between them.
6. Find one rule change in "public good" and explain how it changes sample coverage.
7. In "Externalities and Public Goods": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Externalities and Public Goods": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Externalities and Public Goods": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Three-sentence explanation.** Explain the central conclusion of "Externalities and Public Goods" to a reader with no background in no more than three sentences. Include one limitation and avoid undefined jargon.
11. **Counterfactual arithmetic.** Choose one key parameter in "Externalities and Public Goods", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
12. **Source check (advanced).** In "Externalities and Public Goods", which claim does registered core source [1] ("Principles of Economics 3e, 12.1 The Economics of Pollution") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Prerequisites: supply, demand, and equilibrium (ECO-005); competition and monopoly (ECO-009). Using the core concepts of "Externalities and Public Goods", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** B. Defense is hard to exclude and one more user does not reduce protection. The other options are excludable, so they are not pure public goods (toll roads and pay TV are closer to club goods).

**2.** `SMC = 60 + Q`; `110 - Q = 60 + Q` gives Q = 25 units and P = 85 yuan. MEC is a constant 40 yuan per unit, so the Pigouvian tax should be 40 yuan per unit.

**3.** The policy target is the social optimum, so the tax is set at the optimal quantity; if external cost varies with output, taxing the market-quantity value yields a different equilibrium.

**12.** Reference answer: source [1] is OpenStax, "Principles of Economics 3e, 12.1 The Economics of Pollution" (https://openstax.org/books/principles-economics-3e/pages/12-1-the-economics-of-pollution, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Prerequisites: supply, demand, and equilibrium (ECO-005); competition and monopoly (ECO-009). In light of the article's core idea: Externalities are effects of a market exchange on third parties that prices do not reflect.  Also state the boundary or counterexample: The effect does not pass through prices.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-010-01"></div>

<div data-photo="PH-ECO-010-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | A negative externality is the effect of a market exchange on a third party outside the exchange; social cost equals private cost plus external pollution cost; the market produces more than the socially optimal quantity. |
| [2] OpenStax | Pollution charges and marketable permits are market-oriented tools that let firms choose lower-cost ways to reduce emissions. |
| [3] OpenStax | Public goods are nonexcludable and non-rival; free riding leads to underprovision, with national defense and broadcast as common examples. |
| [4] IMF | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “Coverage: Mathematics Proficiency Level 2, Public schools” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Coverage: Mathematics Proficiency Level 3, Public schools” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Coverage: Reading Proficiency Level 2, Public schools” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Coverage: Reading Proficiency Level 3, Public schools” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Goods exports (BoP, current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Greenlaw, Shapiro, and MacDonald. *Principles of Economics 3e*, "12.1 The Economics of Pollution." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/12-1-the-economics-of-pollution> (accessed 2026-10-30)
2. Greenlaw, Shapiro, and MacDonald. *Principles of Economics 3e*, "12.3 Market-Oriented Environmental Tools." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/12-3-market-oriented-environmental-tools> (accessed 2026-10-30)
3. Greenlaw, Shapiro, and MacDonald. *Principles of Economics 3e*, "13.3 Public Goods." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/13-3-public-goods> (accessed 2026-10-30)
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm> (accessed 2026-11-25)
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/> (accessed 2026-11-25)
7. World Bank. *Coverage: Mathematics Proficiency Level 2, Public schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Math.pl_2.pub> (accessed 2026-12-19)
8. World Bank. *Coverage: Mathematics Proficiency Level 3, Public schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Math.pl_3.pub> (accessed 2026-12-19)
9. World Bank. *Coverage: Reading Proficiency Level 2, Public schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Read.pl_2.pub> (accessed 2026-12-19)
10. World Bank. *Coverage: Reading Proficiency Level 3, Public schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Read.pl_3.pub> (accessed 2026-12-19)
11. World Bank. *Goods exports (BoP, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/BX.GSR.MRCH.CD> (accessed 2026-12-19)
