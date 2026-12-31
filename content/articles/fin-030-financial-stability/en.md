---
lang: en
title: "Financial Stability"
slug: financial-stability
summary: "Financial stability is the system's ability to keep payments, saving, borrowing and investment working through a shock without cascading failures, not the absence of volatility."
---


## Definition

**Financial stability** is a state in which the financial system provides households and businesses with crucial services—paying, saving, borrowing and investing—in good times and bad, without cascading failures[3]. This article defines **systemic risk** as the risk that a failure of one institution or market spreads through balance sheets, collateral, common investors or payment networks and disrupts services at scale. Stability is not the absence of volatility; it is volatility that does not stop the system.

## Intuition

A bank with insufficient capital after loan losses faces depositor withdrawals; to raise cash it sells assets at a discount, prices fall, other banks holding similar assets lose value, and more depositors run. One institution's problem becomes a system problem through common assets and confidence.

## Formal expression

### Systemic risk

**Systemic risk** comes from size, interconnectedness, substitutability and common exposure. “Too big to fail” is one case; payment systems, clearing houses, funds and collateral markets can also be transmission nodes.

### Runs

A **bank run** is concentrated withdrawal driven by doubt about solvency. Banks fund long-term assets with short-term liabilities and are inherently run-prone; deposit insurance, central bank liquidity and asset discounts change the speed.

### Contagion

**Contagion** spreads through direct exposures, common collateral, common investors, information asymmetry and payment interruptions. Assessment must map networks and common exposures, not only individual capital ratios.

### Leverage

**Leverage** magnifies the effect of asset-price moves on capital. Highly levered institutions sell assets under stress, potentially triggering a discount spiral; leverage, maturity structure and collateral haircuts determine fragility.

### Regulatory capital and macroprudential policy

**Regulatory capital** requires banks to absorb losses with own funds, lowering failure probability[1]; the **liquidity coverage ratio (LCR)** requires enough high-quality liquid assets to meet short-term stress[2]. **Macroprudential** tools—countercyclical buffers, loan-to-income caps and stress tests—target the system rather than one institution[4].

## Conditions and limits

1. Stability assessment must separate solvency from liquidity: a capitalised bank with no liquidity can still run.
2. Stress tests depend on scenarios and correlation assumptions; benign assumptions understate tail losses.
3. Macroprudential tools can be procyclical; timing and exit need pre-design.
4. Cross-border institutions divide responsibility between home and host; coordination failure is itself a risk.

## Worked example

Suppose a bank has assets of 100, liabilities of 95 and capital of 5, a 5% capital ratio. An 8 yuan loan loss cuts assets to 92 while liabilities stay at 95, so capital becomes -3. These are teaching assumptions.

| Item | Before shock | After shock |
| --- | ---: | ---: |
| Assets | 100 | 92 |
| Liabilities | 95 | 95 |
| Capital | 5 | -3 |
| Capital/assets | 5% | -3.3% |

A loss equal to 8% of assets wipes out a 5% capital ratio and turns it negative. If the bank must sell assets, discounts cut capital further; if depositors withdraw at the same time, liquidity pressure may arrive before solvency failure. Capital and liquidity are two different lines of defence.

## Chart

<figure>
  <svg role="img" aria-labelledby="fig-fin-030-chain-title fig-fin-030-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-fin-030-chain-title">Financial Stability: three-stage chain</title>
    <desc id="fig-fin-030-chain-desc">Loss at one institution: Runs, fire sales of common assets and leverage amplify it; Systemic contagion: Losses travel through balance sheets and funding chains; Capital and liquidity defences: Micro- and macroprudential rules constrain together</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">START</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Loss at one institution</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">Runs, fire sales of common assets and leverage amplify it</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">MECHANISM</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Systemic contagion</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">Losses travel through balance sheets and funding chains</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">CHECK</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Capital and liquidity defences</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">Micro- and macroprudential rules constrain together</text>
  </svg>
  <figcaption>Figure 1: a three-stage chain in Financial Stability — Loss at one institution → Systemic contagion → Capital and liquidity defences. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.</figcaption>
</figure>

## Common mistakes

**Financial stability means no market volatility.** Stability means services do not stop; price volatility is normal, cascading failure is the concern.

**Capital adequacy equals safety.** Capital absorbs losses, liquidity handles runs; both are needed and both depend on asset quality and maturity structure.

<!-- kp-supplement:start -->
## Knowledge-point review

### systemic risk

**Definition**: Systemic risk is the danger that a shock propagates through institutions, markets and infrastructure and threatens the financial system's functions.

**Mechanism**: Size, interconnectedness, substitutability and complexity define systemic importance; leverage, maturity mismatch and common exposures amplify shocks.

**Example**: For example, failure of a large clearing bank could halt countless payments and trades, hitting the real economy.

**Boundary**: Systemic risk is not the sum of individual risks; linkages and confidence feedback amplify nonlinearly, and warning indicators can lag.

### bank runs

**Definition**: A bank run is a mass withdrawal by depositors or investors fearing insolvency, becoming self-fulfilling.

**Mechanism**: Runs force asset fire sales, drain liquidity and spread confidence loss; deposit insurance, lender-of-last-resort and liquidity rules can stop them.

**Example**: For example, a rumour of losses brings depositors to withdraw, the bank sells bonds at a loss, and the loss feeds more withdrawals.

**Boundary**: Runs are not limited to banks; money funds, shadow banks and stablecoins can face redemptions, and insurance and rescue create moral hazard.

### contagion

**Definition**: Contagion is the spread of risk beyond direct exposures across institutions, markets or countries.

**Mechanism**: It travels through balance sheets, common assets, information asymmetry and confidence; cross-border and derivative chains accelerate it.

**Example**: For example, a forced fund sale depresses prices, hurting holders of similar assets and triggering deleveraging.

**Boundary**: Contagion is not inevitable; firewalls, capital buffers and diversification limit it, but correlations and liquidity can jump under stress.

### leverage

**Definition**: Leverage uses borrowed funds or derivatives to magnify asset exposure, scaling gains and losses.

**Mechanism**: It arises through debt, repos, margin and off-sheet structures; haircuts and margin calls force deleveraging under stress.

**Example**: For example, 10 yuan of equity borrowing 90 to hold 100 of assets loses all capital if assets fall 10 percent.

**Boundary**: Leverage is not simply risk-taking; moderate leverage can raise returns and liquidity, but procyclical deleveraging amplifies systemic risk, and accounting leverage can hide derivative exposure.

### regulatory capital and macroprudential policy

**Definition**: Regulatory capital is loss-absorbing capacity required by supervisors; macroprudential policy uses buffers, loan-to-value limits and liquidity tools to contain systemic risk.

**Mechanism**: Capital is risk-weighted, and countercyclical buffers build in booms and release in stress; macroprudential policy watches aggregate credit and asset prices.

**Example**: For example, a hot housing market may face higher loan-to-value limits and a countercyclical capital buffer to curb leverage.

**Boundary**: Tighter regulation is not always better; risk weights, models and cross-border coordination can fail, and capital rules may push risk into shadow banking.
### Data and institutional check: financial stability

Before using "financial stability" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns systemic risk.

Third, the institutional boundary. bank run is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: financial stability

Learning "financial stability" should not stop at a definition. The real exercise is to separate it from "systemic risk": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "bank run" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of financial stability still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind systemic risk reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "financial stability" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "systemic risk" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: systemic risk, bank runs, contagion

| Check | Question | Failure signal |
| --- | --- | --- |
| systemic risk | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| bank runs | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| contagion | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Point-by-point knowledge check (FIN-M17)

This module registers 5 knowledge points: systemic risk; bank runs; contagion; leverage; regulatory capital and macroprudential policy. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- systemic risk (linked articles: FIN-030, FIN-038, FIN-050): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- bank runs (linked articles: FIN-030, FIN-038, FIN-050): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- contagion (linked articles: FIN-030, FIN-038, FIN-050): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- leverage (linked articles: FIN-030, FIN-038, FIN-050): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- regulatory capital and macroprudential policy (linked articles: FIN-030, FIN-038, FIN-050): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

### Knowledge check record (FIN-M17)

For each point below, record the definition source, its link to neighbouring points and one reproducible example, then compare wording across the linked articles (FIN-030, FIN-038, FIN-050, FIN-030, FIN-038, FIN-050). If the wording differs, state whether the gap comes from period, sample or indicator definition before revising the text or narrowing the claim, and keep the record for the next update. Steps: (1) around "systemic risk", record the definition source, link to adjacent points and a reproducible example; (2) around "bank runs", record the definition source, link to adjacent points and a reproducible example; (3) around "contagion", record the definition source, link to adjacent points and a reproducible example; (4) around "leverage", record the definition source, link to adjacent points and a reproducible example; (5) around "regulatory capital and macroprudential policy", record the definition source, link to adjacent points and a reproducible example; cross-check the wording in the linked articles; if definitions differ, state the period, sample or indicator definition causing the gap, then revise or narrow the claim.

## Related

- Continue with: The 2022 UK LDI Crisis: Margin Spirals and Pensions (FIN-058), Deposit Insurance, Bank Runs and the Lender of Last Resort: Coordination Failure, Moral Hazard and Resolution (FIN-068), Shadow Banking and Non-Bank Leverage: Maturity Mismatch and Regulatory Boundaries (FIN-090).
| Knowledge ID | Title | Relation |
| --- | --- | --- |
| FIN-006 | Reserves and Liquidity | Prerequisite |
| FIN-003 | Bank Balance Sheets | Recommended |
| FIN-013 | Risk Premium | Recommended |
| FIN-024 | Corporate Governance and Conflicts of Interest | Recommended |
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Financial Stability: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Financial Stability — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Financial Stability: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Financial stabili</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">ty is the system'…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Financial</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">stability is</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the system's</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ability to keep</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">payments…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Financial stabili…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Financial</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">stability is a</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">state in which</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the financial…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose a bank</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">has assets of…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose a bank</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">has assets of</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">100, liabilities</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> of 95 and</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">capital of 5, a…</text>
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
  <figcaption>Figure 2: Financial Stability — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Financial Stability: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Financial Stability: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Stability assessment must</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">separate solvency from</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">liquidity: a capitalised</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">bank with no liquidity can…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Financial stability means</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">no market volatility.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Financial Stability — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Financial Stability: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Financial Stability: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Financial stability</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">is the system's…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Stability assessment</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">must separate…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Financial stability means no</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">market volatility.…</text>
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
  <figcaption>Figure 4: Financial Stability — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-030-en-key-num-5-title fin-030-en-key-num-5-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-030-en-key-num-5-title">Key-number check for &quot;Financial Stability&quot;</title>
    <desc id="fin-030-en-key-num-5-desc">Values taken from the article text and captions for recomputation and definition checks; teaching example, not official statistics. Figure values: 5%, -3.3%, 8%.</desc>
    <text x="230" y="26" font-size="12.5" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">Key-number check for &quot;Financial Stability&quot;</text>
    <text x="230" y="46" font-size="8.4" fill="var(--muted)" text-anchor="middle" font-family="inherit">Shared values from text and captions · units shown on cards</text>
    <g>
      <rect x="14" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="24" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">Key value 1</text>
      <text x="24" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">5%</text>
      <text x="24" y="146" font-size="8" fill="var(--text)" font-family="inherit">capital ratio</text>
      <text x="24" y="162" font-size="8" fill="var(--text)" font-family="inherit">. An 8 yuan l</text>
      <text x="24" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">definition and unit</text>
      <text x="24" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">see matching paragraph</text>
    </g>
    <g>
      <rect x="162" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="172" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">Key value 2</text>
      <text x="172" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">-3.3%</text>
      <text x="172" y="146" font-size="8" fill="var(--text)" font-family="inherit">3% A loss equ</text>
      <text x="172" y="162" font-size="8" fill="var(--text)" font-family="inherit">al to 8% of a</text>
      <text x="172" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">definition and unit</text>
      <text x="172" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">see matching paragraph</text>
    </g>
    <g>
      <rect x="310" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="320" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">Key value 3</text>
      <text x="320" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">8%</text>
      <text x="320" y="146" font-size="8" fill="var(--text)" font-family="inherit">f assets wipe</text>
      <text x="320" y="162" font-size="8" fill="var(--text)" font-family="inherit">s out a 5% ca</text>
      <text x="320" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">definition and unit</text>
      <text x="320" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">see matching paragraph</text>
    </g>
    <text x="14" y="248" font-size="7.8" fill="var(--muted)" font-family="inherit">Check: confirm units, denominators and base periods, then recompute from the worked example.</text>
    <text x="14" y="268" font-size="7.8" fill="var(--muted)" font-family="inherit">Source: article text and captions; assumption: as stated in the article; teaching example, not official statistics.</text>
  </svg>
  <figcaption>Figure 5: Key-number check for "Financial Stability". Values come from the article text and captions; units are shown on the cards (percent, currency, or index points); teaching example, not official statistics; source: article text and captions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-030-privcredit-6-en-t wbf-fin-030-privcredit-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-030-privcredit-6-en-t">Domestic credit to private sector (% of GDP, 2001–2023)</title>
<desc id="wbf-fin-030-privcredit-6-en-d">World Bank annual domestic credit to private sector as a share of GDP; complete annual observations for five countries from 2001 to 2023 (23 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,148.1 59.3,142.2 76.5,135.6 93.8,141.4 111.1,146.8 128.4,149.1 145.6,151.9 162.9,155.1 180.2,136.9 197.5,135.2 214.7,137.9 232.0,133.2 249.3,128.9 266.5,124.2 283.8,114.3 301.1,111.3 318.4,112.2 335.6,109.8 352.9,103.9 370.2,89.9 387.5,94.5 404.7,87.6 422.0,81.1"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,96.7 59.3,103.7 76.5,91.3 93.8,85.1 111.1,82.0 128.4,74.0 145.6,67.3 162.9,84.9 180.2,82.9 197.5,87.5 214.7,93.7 232.0,92.9 249.3,85.7 266.5,85.1 283.8,86.1 301.1,83.9 318.4,77.4 335.6,86.6 352.9,76.9 370.2,58.2 387.5,56.7 404.7,83.2 422.0,79.9"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,91.1 59.3,93.0 76.5,92.9 93.8,98.1 111.1,97.9 128.4,99.4 145.6,104.4 162.9,106.2 180.2,100.2 197.5,106.9 214.7,107.5 232.0,107.4 249.3,104.6 266.5,105.0 283.8,106.2 301.1,105.2 318.4,101.2 335.6,102.1 352.9,95.6 370.2,81.3 387.5,82.5 404.7,83.7 422.0,83.8"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,146.1 59.3,147.0 76.5,148.3 93.8,151.2 111.1,152.3 128.4,155.1 145.6,159.1 162.9,159.2 180.2,158.0 197.5,166.4 214.7,169.3 232.0,170.2 249.3,171.5 266.5,173.9 283.8,174.9 301.1,175.5 318.4,175.5 335.6,175.1 352.9,174.0 370.2,169.3 387.5,170.3 404.7,171.4 422.0,174.8"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,214.2 59.3,213.7 76.5,215.3 93.8,213.9 111.1,211.9 128.4,208.9 145.6,204.5 162.9,200.3 180.2,198.9 197.5,194.5 214.7,190.1 232.0,186.4 249.3,185.0 266.5,183.5 283.8,182.9 301.1,186.7 318.4,189.0 335.6,188.4 352.9,186.2 370.2,181.3 387.5,181.2 404.7,179.7 422.0,179.4"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">234.4 % of GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">12.4 % of GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2001</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2023</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">Brazil</text>
</svg>
  <figcaption>Figure 6: Domestic credit to private sector (% of GDP, 2001–2023). Unit: % of GDP; sample: 5 countries, complete annual series from 2001 to 2023, 23 annual observations (China, United States, Japan, Germany, Brazil); Source: World Bank Open Data (FS.AST.PRVT.GD.ZS), see source [12]; reproducible data table: docs/data-verification/wb-fin-030-privcredit.csv.</figcaption>
</figure>

## Exercises

1. Concept check: distinguish solvency risk from liquidity risk, giving one trigger for each.
2. Calculation: if the loss is 3 yuan in the example, what are capital and the capital ratio?
3. Conditions: explain when tightening a macroprudential tool could deepen a downturn.
4. In "Financial Stability": **Boundary test.** List two conditions that would invalidate the article's conclusion and the data you would use to detect them.
5. In "Financial Stability": **Comparison.** Against the other main article in this module, what question does this piece answer better, and what does it leave out?
6. In "Financial Stability": **Decision case.** Take a real situation you know; list three data checks and one counterexample required before deciding.
7. **Concept check.** Explain "financial stability" in no more than three sentences and give a small case where it does not apply.
8. **Mechanism chain.** Write the transmission from "financial stability" to "systemic risk" in three steps and name the step most dependent on an unstated assumption.
9. In "Financial Stability": **Source comparison.** Compare source [1], Basel III: international regulatory framework for banks, with source [2] on the same event: how do their definitions, periods or emphases differ, and which difference would change your judgment?
10. **Three-sentence explanation.** Explain the central conclusion of "Financial Stability" to a reader with no background in no more than three sentences. Include one limitation and avoid undefined jargon.
11. **Source check (advanced).** In "Financial Stability", which claim does registered core source [1] ("Basel III: international regulatory framework for banks") support? State the claim and give two checks for the source's currency and definition.
12. **Cross-article synthesis (advanced).** The Related section notes: | FIN-006 | Reserves and Liquidity | Prerequisite |. Using the core concepts of "Financial Stability", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**11.** Reference answer: source [1] is Bank for International Settlements, "Basel III: international regulatory framework for banks" (https://www.bis.org/bcbs/basel3.htm, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**12.** Reference answer: | FIN-006 | Reserves and Liquidity | Prerequisite |. In light of the article's core idea: Financial stability is a state in which the financial system provides households and businesses with crucial services—paying, saving, borrowing and investing—in good times and bad, without… Also state the boundary or counterexample: Financial stability means no market volatility.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-030-01"></div>

<div data-photo="PH-FIN-030-02"></div>

<div data-photo="PH-FIN-030-03"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Bank for International Settlements | Basel III sets minimum capital standards for banks and requires them to maintain a stable funding profile in relation to their on- and off-balance sheet activities. |
| [2] Bank for International Settlements | The liquidity coverage ratio requires banks to hold an adequate stock of unencumbered high-quality liquid assets to meet net cash outflows in a 30-day stress scenario and promotes short-term liquidity resilience. |
| [3] Bank of England | Financial stability means the financial system can provide crucial services to households and businesses in good times and bad; people use it to pay, save, borrow and invest; the Financial Policy Committee identifies, monitors and acts to reduce systemic risks. |
| [4] Bank of England | The FPC sets the UK countercyclical capital buffer rate quarterly, raising it when risks build and releasing it in stress; it runs annual stress tests of the UK banking sector and maintains mortgage-market measures such as loan-to-income limits. |
| [5] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “CPIA financial sector rating (1=low to 6=high)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, World Bank to Albania (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, World Bank (IDA) to Djibouti (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid to basic education executed by World Bank (GPE funds) in Madagascar (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, World Bank to Laos (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | Used to show differences in financial depth; credit scale does not equal financial stability or efficient allocation and must be read with leverage and asset quality. |

## Sources

1. Basel Committee on Banking Supervision, Bank for International Settlements. *Basel III: international regulatory framework for banks*. Bank for International Settlements. https://www.bis.org/bcbs/basel3.htm (accessed 2026-10-30)
2. Basel Committee on Banking Supervision, Bank for International Settlements. *Basel III: The Liquidity Coverage Ratio and liquidity risk monitoring tools*. Bank for International Settlements. https://www.bis.org/publ/bcbs238.htm (accessed 2026-10-30)
3. Bank of England. *Financial stability*. Bank of England. https://www.bankofengland.co.uk/financial-stability (accessed 2026-11-21)
4. Bank of England. *The Financial Policy Committee’s medium-term priorities (2023–2026)*. Bank of England. https://www.bankofengland.co.uk/about/people/financial-policy-committee/priorities (accessed 2026-11-21)
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
7. World Bank. *CPIA financial sector rating (1=low to 6=high) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IQ.CPA.FINS.XQ> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to basic education, World Bank to Albania (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.1_ALB.BAS.AID.WB> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to basic education, World Bank (IDA) to Djibouti (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.1_DJI.BAS.AID.WB> (accessed 2026-12-19)
10. World Bank. *International aid to basic education executed by World Bank (GPE funds) in Madagascar (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.1_MDG.BAS.AID.WB> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to basic education, World Bank to Laos (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.10_LAO.BAS.AID.WB> (accessed 2026-12-19)
12. World Bank. *World Bank Open Data indicator FS.AST.PRVT.GD.ZS: Domestic credit to private sector (% of GDP)*. World Bank. <https://data.worldbank.org/indicator/FS.AST.PRVT.GD.ZS> (accessed 2026-12-21)
