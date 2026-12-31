---
lang: en
title: Monetary Policy Transmission
slug: monetary-policy-transmission
summary: Monetary policy affects aggregate demand through interest rates, credit, asset prices, exchange rates, and expectations, with lags and leakages from the policy rate to output and inflation.
---


## Definition

**Monetary policy transmission** is the process by which a central bank uses its tools to change financial conditions and thereby affect aggregate demand, output, employment, and inflation. Tools include the policy rate, reserve remuneration, asset purchases, and forward guidance; channels include interest rates, credit, asset prices, exchange rates, and expectations [1].

## Intuition

A policy-rate cut first changes what banks pay for overnight reserves [1][2], and the move then passes through to loan, bond, and deposit rates [2]. Lower financing costs make marginal projects viable; higher asset prices raise wealth; a weaker currency aids exports [1]. These effects support demand [3] but take time and can be weakened by bank risk appetite, debt, and supply constraints.

## Formal expression

The real rate is approximately `r ≈ i - π^e`, where `i` is the nominal rate and `π^e` expected inflation.

The chain is:

`policy rate i_p → market rate i_m → lending rate i_l` [2]; `investment I, consumption C, net exports NX → aggregate demand AD → output Y, price level P` [3].

`AD = C + I + G + NX`; investment and durable consumption are more sensitive to the real rate. In the short run, output responds to demand, and inflation usually responds more slowly.

## When it applies

1. **Incomplete pass-through.** Bank markups, fixed-rate contracts, and segmented markets prevent one-for-one lending-rate moves; weak bank capital or credit rationing can also blunt rate cuts.
2. **Zero bound and lags.** Near zero, conventional cuts have little room [1][3], and policy takes time to affect output and inflation.
3. **Supply shocks.** Tightening can reduce demand and inflation, but cannot add energy, food, or labor supply, and it sacrifices output.
4. **Open economy.** Exchange rates, capital flows, and foreign policy change the direction and strength of transmission.

Scope note: the approximation r≈i−π^e, the identity AD=C+I+G+NX, policy lags, and incomplete pass-through with credit rationing lie outside the supports of the registered sources; asset purchases and forward guidance are supported by [1]. They are presented as textbook convention and model assumptions: a methodological statement, not a conclusion quoted from the registered sources.

## Worked example

Suppose a central bank cuts its policy rate from 4.50% to 4.00% (-50 basis points, that is 0.50 percentage points). This is a teaching model with no currency implied, and every rate in the table below is an annualized percentage; expected inflation is 2.00%, and the average bank lending spread is 1.50 percentage points. A project has an expected nominal return of 5.75% (annualized). The example assumes an unchanged lending spread and one-for-one pass-through from the policy rate to the lending rate.

| Stage | Before cut | After cut |
| --- | ---: | ---: |
| Policy rate | 4.50% | 4.00% |
| Expected inflation | 2.00% | 2.00% |
| Real policy rate | 2.50% | 2.00% |
| Lending rate | 6.00% | 5.50% |
| Project nominal return | 5.75% | 5.75% |
| Project viable? | No | Yes |

Before the cut, the 6.00% lending rate exceeds the 5.75% return, so the project is not financed; after the cut, 5.50% is below 5.75%, so it becomes viable. The viability test here compares the nominal lending rate with the nominal project return. All figures are teaching assumptions, not actual data.

<figure>
  <svg role="img" aria-labelledby="fig-trans-title fig-trans-desc" viewBox="0 0 420 210" width="100%">
    <title id="fig-trans-title">The lending rate falls below the project return, making it viable</title>
    <desc id="fig-trans-desc">A zero-based percentage scale, forty-five point seven pixels per point. The upper bar is the pre-cut lending rate of 6.00 percent, 274.3 pixels long; the lower bar is 5.50 percent after the cut, 251.4 pixels. A dashed vertical line marks the project's 5.75 percent nominal return: the first bar passes it, the second stops short.</desc>
    <line x1="60" y1="170" x2="380" y2="170" stroke="var(--border)" stroke-width="2"></line>
    <rect x="60" y="80" width="274.3" height="26" fill="var(--accent)" opacity="0.7"></rect>
    <rect x="60" y="130" width="251.4" height="26" fill="var(--gold)" opacity="0.85"></rect>
    <line x1="322.9" y1="55" x2="322.9" y2="165" stroke="var(--muted)" stroke-width="2" stroke-dasharray="5 3"></line>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">Percent (zero baseline, 45.714 px per point)</text>
      <text x="62" y="74">before: lending rate 6.00% → not viable</text>
      <text x="62" y="124">after: lending rate 5.50% → viable</text>
      <text x="222" y="50">project return 5.75%</text>
      <text x="60" y="192">policy rate 4.50%→4.00%; real policy rate 2.50%→2.00% (inflation 2.00%)</text>
    </g>
  </svg>
  <figcaption>Figure 1: where transmission ends - the project's nominal return stays at 5.75% (dashed line) while the lending rate moves from 6.00% to 5.50%, crossing from above to below and flipping viability (zero-based bars, 45.714 pixels per percentage point). Upstream, the policy rate falls from 4.50% to 4.00% and the real policy rate from 2.50% to 2.00%. Numbers are teaching assumptions.</figcaption>
</figure>

Figure 1 zooms in on the end of the chain. Figure 2 connects the baseline chain: a lower policy rate first moves funding and market rates, then lending rates, and only then project viability; each link can leak.

## Diagram: from policy rate to project

<figure id="figure-trans-chain">
  <svg role="img" aria-labelledby="fig-trans-chain-title-en fig-trans-chain-desc-en" viewBox="0 0 380 300" width="100%">
    <title id="fig-trans-chain-title-en">The baseline chain of monetary transmission</title>
    <desc id="fig-trans-chain-desc-en">Four links: policy and market rates fall from 4.50 to 4.00 percent; the loan rate falls from 6.00 to 5.50 percent; the project return stays at 5.75 percent; the project moves from not viable to viable. The dashed box lists leakages: weak pass-through, credit rationing, weak demand, expectations and supply constraints.</desc>
    <g font-family="inherit">
      <rect x="4" y="44" width="88" height="84" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <rect x="98" y="44" width="88" height="84" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <rect x="192" y="44" width="88" height="84" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <rect x="286" y="44" width="88" height="84" rx="9" fill="var(--accent-soft)" stroke="var(--accent)"/>
      <g text-anchor="middle">
        <text x="48" y="66" font-size="10.2" font-weight="650" fill="var(--text)">Policy → market</text>
        <text x="48" y="88" font-size="11.2" font-weight="600" fill="var(--accent)">4.50→4.00%</text>
        <text x="48" y="106" font-size="9.8" fill="var(--secondary)">real 2.50→2.00%</text>
        <text x="48" y="120" font-size="9.8" fill="var(--muted)">−50 bp</text>
        <text x="142" y="66" font-size="11.2" font-weight="650" fill="var(--text)">Loan rate</text>
        <text x="142" y="88" font-size="11.2" font-weight="600" fill="var(--accent)">6.00→5.50%</text>
        <text x="142" y="106" font-size="9.8" fill="var(--secondary)">spread 1.50pp</text>
        <text x="142" y="120" font-size="9.2" fill="var(--muted)">bank pass-through</text>
        <text x="236" y="66" font-size="10.6" font-weight="650" fill="var(--text)">Project return</text>
        <text x="236" y="88" font-size="11.2" font-weight="600" fill="var(--accent)">5.75% fixed</text>
        <text x="236" y="106" font-size="9.8" fill="var(--secondary)">nominal, annual</text>
        <text x="236" y="120" font-size="9.8" fill="var(--muted)">before financing</text>
        <text x="330" y="66" font-size="11.2" font-weight="650" fill="var(--text)">Viable?</text>
        <text x="330" y="88" font-size="11.2" font-weight="600" fill="var(--gold)">No → Yes</text>
        <text x="330" y="106" font-size="9.2" fill="var(--secondary)">loan below return</text>
        <text x="330" y="120" font-size="9.2" fill="var(--muted)">threshold flips</text>
      </g>
      <g stroke="var(--muted)" stroke-width="1.5">
        <line x1="92" y1="86" x2="95" y2="86"/>
        <path d="M95 82 L98 86 L95 90 z" fill="var(--muted)" stroke="none"/>
        <line x1="186" y1="86" x2="189" y2="86"/>
        <path d="M189 82 L192 86 L189 90 z" fill="var(--muted)" stroke="none"/>
        <line x1="280" y1="86" x2="283" y2="86"/>
        <path d="M283 82 L286 86 L283 90 z" fill="var(--muted)" stroke="none"/>
      </g>
      <rect x="4" y="154" width="372" height="72" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-dasharray="5 4"/>
      <text x="18" y="176" font-size="11.2" font-weight="650" fill="var(--gold)">Leakages shorten the chain</text>
      <text x="18" y="196" font-size="9.8" fill="var(--secondary)">weak pass-through · credit rationing · demand · expectations · supply</text>
      <text x="18" y="214" font-size="9.8" fill="var(--muted)">They change size and timing, and can even break the chain.</text>
      <text x="4" y="254" font-size="10.4" fill="var(--text)">The endpoint turns on one comparison: loan rate below project return?</text>
      <text x="4" y="276" font-size="9.8" fill="var(--muted)">Real rates, growth, lags and credit set the speed and reach.</text>
    </g>
  </svg>
  <figcaption>Figure 2: the baseline chain from policy rate to project viability. The numbers match Table 1 and are teaching assumptions; the arrows describe a baseline, not a certainty. Lags and leakages can lengthen or weaken the chain.</figcaption>
</figure>

## Common mistakes

**The central bank sets mortgage or credit-card rates directly.** It mainly influences short-term funding through the policy rate and reserve operations [2]; market, term, and credit risk also set other rates.

**A cut raises GDP immediately.** Transmission takes time and can be offset by credit conditions, expectations, and supply constraints.

**Monetary policy controls inflation precisely.** Inflation also depends on energy, food, exchange rates, wages, and supply shocks.

**Transmission works only through interest rates.** Credit, asset prices, exchange rates, and expectations are channels as well.

**A low policy rate means loose policy.** With lower inflation, a low nominal rate can still be tight in real terms; judge the stance by the real rate `r ≈ i - π^e`.

<!-- kp-supplement:start -->
## Knowledge-point review

### interest-rate channel

**Definition**: The interest-rate channel is how monetary policy changes short-term rates, borrowing costs and asset prices to affect demand.

**Mechanism**: Rate cuts lower financing costs and lift valuations, stimulating investment and durable consumption; hikes do the reverse, with lags.

**Example**: For example, a cut makes factory loans cheaper and lowers mortgage payments, potentially raising investment and spending.

**Boundary**: The channel can fail near the zero bound, under high debt or pessimistic expectations; a nominal cut with a high real rate may stimulate little.

### credit channel

**Definition**: The credit channel is how monetary policy affects firm financing through bank loan supply, spreads and collateral terms, not only the risk-free rate.

**Mechanism**: Banks fund themselves with deposits and wholesale money, so policy changes alter lendable funds, risk appetite and credit standards, amplifying or dampening policy.

**Example**: For example, a rate cut may fail to reach small firms if banks tighten approvals over bad loans.

**Boundary**: The channel depends on bank capital, regulation and borrower quality; economies with more direct finance rely less on bank credit.

### balance-sheet channel

**Definition**: The balance-sheet channel is how policy changes asset prices, collateral values and debt burdens, altering borrowers' financing capacity.

**Mechanism**: Rate cuts lift asset prices and reduce floating-rate debt, improving net worth and loan-to-value; asset falls trigger deleveraging and credit contraction.

**Example**: For example, falling house prices leave households with less collateral, banks lend less and families cut spending even when rates are low.

**Boundary**: The channel can amplify cycles and inequality; asset holders gain more, non-holders feel little, and valuations need not reflect cash flow.

### policy tools

**Definition**: Monetary tools include policy rates, reserve requirements, open-market operations, lending facilities and forward guidance, used to adjust liquidity and financing conditions.

**Mechanism**: Conventional tools set short-rate prices and quantities; unconventional tools buy assets, lend to targeted sectors or guide expectations, but exit is harder.

**Example**: For example, a central bank injects short-term funds through repos or buys government bonds to lower long rates and support credit.

**Boundary**: Tool effects depend on transmission, fiscal coordination and regulation; prolonged unconventional use can distort pricing and build risk.

### expectations and constraints

**Definition**: Expectations and constraints mean policy works through beliefs about future policy, inflation and risk, within legal, exchange-rate, fiscal and financial-stability limits.

**Mechanism**: Credible, persistent and clearly communicated policy anchors expectations; abrupt reversals, vague rules or political interference raise uncertainty and weaken transmission.

**Example**: For example, a clear long-run inflation target can reduce front-loading in wage talks and require less tightening.

**Boundary**: Central banks are not unconstrained; exchange-rate goals, debt sustainability, financial stability and independence limit options, and communication cannot replace real adjustment.
### Data and institutional check: monetary policy transmission

Before using "monetary policy transmission" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns policy rate.

Third, the institutional boundary. interest rate channel is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: monetary policy transmission

Learning "monetary policy transmission" should not stop at a definition. The real exercise is to separate it from "policy rate": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "interest rate channel" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of monetary policy transmission still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind policy rate reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "monetary policy transmission" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "policy rate" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: interest-rate channel, credit channel, balance-sheet channel

| Check | Question | Failure signal |
| --- | --- | --- |
| interest-rate channel | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| credit channel | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| balance-sheet channel | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Point-by-point knowledge check (ECO-M11)

This module registers 5 knowledge points: interest-rate channel; credit channel; balance-sheet channel; policy tools; expectations and constraints. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- interest-rate channel (linked articles: ECO-019, ECO-039, ECO-051): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- credit channel (linked articles: ECO-019, ECO-039, ECO-051): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- balance-sheet channel (linked articles: ECO-019, ECO-039, ECO-051): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- policy tools (linked articles: ECO-019, ECO-039, ECO-051): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- expectations and constraints (linked articles: ECO-019, ECO-039, ECO-051): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: Monetary Policy Transmission: Interest-Rate, Credit, Asset-Price and Expectations Channels (ECO-087).
- Required prerequisite: GDP and National Accounts (ECO-011), Price Indices and Inflation (ECO-013), The Business Cycle (ECO-018).
- Related reading: Central Bank Balance Sheets (FIN-005), Fiscal Policy and the Multiplier (ECO-020).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Monetary Policy Transmission: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Monetary Policy Transmission — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Monetary Policy Transmission: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Monetary policy</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">affects aggregate…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Monetary policy</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">affects aggregat</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">e demand through</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> interest</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">rates, credit…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Monetary policy…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Monetary policy</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">transmission is</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the process by</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">which a central…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose a central</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start"> bank cuts its…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose a</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">central bank</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">cuts its policy</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">rate from 4.50%</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">to 4.00% (-50…</text>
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
  <figcaption>Figure 3: Monetary Policy Transmission — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Monetary Policy Transmission: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Monetary Policy Transmission: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Monetary policy transmission</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> is the process by which a</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">central bank uses its tools</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">to change financial…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The central bank sets</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">mortgage or credit-card</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">rates directly.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 4: Monetary Policy Transmission — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Monetary Policy Transmission: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Monetary Policy Transmission: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Monetary policy</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">affects aggregate…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Monetary policy</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">transmission is the…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The central bank sets mortgage</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">or credit-card rates directly.…</text>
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
  <figcaption>Figure 5: Monetary Policy Transmission — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-019-realrate-6-en-t wbf-eco-019-realrate-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-019-realrate-6-en-t">Real interest rate (GDP-deflator basis): five countries (1997–2021)</title>
<desc id="wbf-eco-019-realrate-6-en-d">World Bank annual real interest rate (lending rate adjusted by the GDP deflator); complete annual observations for five countries from 1997 to 2021 (25 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,197.0 57.8,196.2 73.7,196.4 89.5,203.4 105.3,203.5 121.2,201.4 137.0,205.5 152.8,213.2 168.7,207.1 184.5,206.6 200.3,211.4 216.2,215.3 232.0,199.9 247.8,212.7 263.7,213.3 279.5,203.7 295.3,203.4 311.2,201.8 327.0,202.3 342.8,205.0 358.7,210.2 374.5,208.9 390.3,204.7 406.2,203.1 422.0,210.9"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,197.5 57.8,196.4 73.7,197.8 89.5,197.1 105.3,201.6 121.2,204.5 137.0,206.4 152.8,207.4 168.7,204.8 184.5,201.2 200.3,200.3 216.2,204.5 232.0,205.4 247.8,206.6 263.7,208.3 279.5,207.9 295.3,207.6 311.2,207.7 327.0,206.0 342.8,205.6 358.7,206.1 374.5,205.6 390.3,203.5 406.2,206.3 422.0,213.1"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,80.9 57.8,56.7 73.7,77.6 89.5,114.4 105.3,120.1 121.2,114.8 137.0,118.5 152.8,123.8 168.7,122.1 184.5,128.8 200.3,141.2 216.2,140.5 232.0,141.6 247.8,152.9 263.7,145.5 279.5,157.9 295.3,173.9 311.2,166.2 327.0,143.5 342.8,129.9 358.7,127.9 374.5,145.0 390.3,147.4 406.2,168.6 422.0,180.9"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,196.9 57.8,200.5 73.7,192.4 89.5,194.1 105.3,193.6 121.2,194.9 137.0,196.1 152.8,200.9 168.7,201.0 184.5,205.5 200.3,199.4 216.2,203.1 232.0,201.1 247.8,214.6 263.7,208.0 279.5,205.7 295.3,203.0 311.2,197.3 327.0,195.6 342.8,198.3 358.7,200.1 374.5,200.0 390.3,197.0 406.2,202.4 422.0,210.0"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,188.9 57.8,185.5 73.7,190.0 89.5,201.0 105.3,199.6 121.2,205.0 137.0,194.7 152.8,200.8 168.7,201.2 184.5,201.1 200.3,201.6 216.2,197.2 232.0,205.1 247.8,203.7 263.7,204.1 279.5,202.9 295.3,205.6 311.2,203.6 327.0,203.4 342.8,204.1 358.7,201.4 374.5,206.1 390.3,201.3 406.2,208.4 422.0,210.1"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">84 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-8.8 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1997</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2021</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Brazil</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">India</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">South Africa</text>
</svg>
  <figcaption>Figure 6: Real interest rate (GDP-deflator basis): five countries (1997–2021). Unit: %; sample: 5 countries, complete annual series from 1997 to 2021, 25 annual observations (China, United States, Brazil, India, South Africa); Source: World Bank Open Data (FR.INR.RINR), see source [13]; reproducible data table: docs/data-verification/wb-eco-019-realrate.csv.</figcaption>
</figure>

## Exercises

1. **Concept check.** Name three transmission channels and one intermediate variable for each.
2. **Calculation.** The policy rate falls from 3.00% to 2.75%, expected inflation is 2.00%, and the lending spread is 1.20 percentage points. Find the real policy and lending rates. Is a 4.10% project viable before and after?
3. **Conditions.** Why might investment fail to rise after a rate cut?
4. In 100 words, state the core metric in "Monetary Policy Transmission", including its denominator and unit.
5. Write "monetary policy transmission" and "policy rate" as observable variables and name the time gap between them.
6. Find one rule change in "interest rate channel" and explain how it changes sample coverage.
7. In "Monetary Policy Transmission": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Monetary Policy Transmission": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Monetary Policy Transmission": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. In "Monetary Policy Transmission": **Source comparison.** Compare source [1], Monetary Policy: What Are Its Goals? How Does It Work?, with source [2] on the same event: how do their definitions, periods or emphases differ, and which difference would change your judgment?
11. **Evidence grades.** Identify one factual statement, one teaching inference and one counterfactual in "Monetary Policy Transmission". Explain what evidence each type of claim would need to stand.
12. **Source check (advanced).** In "Monetary Policy Transmission", which claim does registered core source [1] ("Monetary Policy: What Are Its Goals? How Does It Work?") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: GDP and National Accounts (ECO-011), Price Indices and Inflation (ECO-013), The Business Cycle (ECO-018). Using the core concepts of "Monetary Policy Transmission", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** Interest-rate channel: lending rate; credit channel: lending standards; asset-price channel: equity or house prices; exchange-rate channel: the currency; expectations channel: expected future policy rates. Any three.

**2.** Real policy: `3.00%-2.00% = 1.00%` to `2.75%-2.00% = 0.75%`; lending: `3.00% + 1.20% = 4.20%` to `2.75% + 1.20% = 3.95%`. Before, 4.20% > 4.10%, no; after, 3.95% < 4.10%, yes.

**3.** Banks may not pass through the cut, firms may be pessimistic, demand may be weak, credit may be rationed, the zero bound may bind, supply may be constrained, or transmission may take time.

**12.** Reference answer: source [1] is Board of Governors of the Federal Reserve System, "Monetary Policy: What Are Its Goals? How Does It Work?" (https://www.federalreserve.gov/monetarypolicy/monetary-policy-what-are-its-goals-how-does-it-work.htm, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisite: GDP and National Accounts (ECO-011), Price Indices and Inflation (ECO-013), The Business Cycle (ECO-018). In light of the article's core idea: Monetary policy transmission is the process by which a central bank uses its tools to change financial conditions and thereby affect aggregate demand, output, employment, and inflation.  Also state the boundary or counterexample: Incomplete pass-through.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-019-01"></div>

<div data-photo="PH-ECO-019-02"></div>

<div data-photo="PH-ECO-019-03"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Board of Governors of the Federal Reserve System | The Fed's goals are maximum employment and stable prices, with a 2 percent annual PCE inflation goal; the federal funds rate is the overnight rate banks pay to borrow reserve balances; policy affects household and business spending, and thus aggregate demand, through interest rates, asset prices, exchange rates, credit conditions, and expectations; near-zero nominal rates limit conventional cuts; large-scale asset purchases and forward guidance are additional crisis-era tools, the former lowering longer-term rates and raising asset valuations, the latter guiding expectations about future policy through communication. |
| [2] OpenStax | Open market operations buy or sell Treasury bonds to influence the quantity of bank reserves and the level of interest rates, targeting the federal funds rate; higher reserves can support lending and expand the money supply; the IORB is the rate paid on excess reserves; when the federal funds rate changes, most other interest rates eventually change too. |
| [3] OpenStax | Expansionary monetary policy lowers interest rates and stimulates borrowing, while contractionary policy raises rates and reduces borrowing; policy affects investment and consumption through interest rates and shifts aggregate demand; the short-run result is a change in the price level and real GDP; near zero, open market operations cannot push rates much lower. |
| [4] IMF | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Domestic credit provided by financial sector (% of GDP)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “CPIA debt policy rating (1=low to 6=high)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “CPIA policy and institutions for environmental sustainability rating (1=low to 6=high)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Poverty Severity ($4 a day)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Access to electricity (% of total population)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Unemployed-Top 60 Percent (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [13] World Bank | Used to compare long-run real interest-rate levels and volatility; the indicator reflects the macro price of funds, not the contractual rate on any specific loan. |

## Sources

The bracketed numbers in the text refer to the sources below.

1. Board of Governors of the Federal Reserve System. "Monetary Policy: What Are Its Goals? How Does It Work?" <https://www.federalreserve.gov/monetarypolicy/monetary-policy-what-are-its-goals-how-does-it-work.htm> (accessed 2026-10-30)
2. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "28.3 How a Central Bank Executes Monetary Policy." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/28-3-how-a-central-bank-executes-monetary-policy> (accessed 2026-10-30)
3. Same book, "28.4 Monetary Policy and Economic Outcomes." <https://openstax.org/books/principles-economics-3e/pages/28-4-monetary-policy-and-economic-outcomes> (accessed 2026-10-30)
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm> (accessed 2026-11-25)
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/> (accessed 2026-11-25)
7. World Bank. *Domestic credit provided by financial sector (% of GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FS.AST.DOMS.GD.ZS> (accessed 2026-12-19)
8. World Bank. *CPIA debt policy rating (1=low to 6=high) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IQ.CPA.DEBT.XQ> (accessed 2026-12-19)
9. World Bank. *CPIA policy and institutions for environmental sustainability rating (1=low to 6=high) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IQ.CPA.ENVR.XQ> (accessed 2026-12-19)
10. World Bank. *Poverty Severity ($4 a day) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.0.PSev.Poor4uds> (accessed 2026-12-19)
11. World Bank. *Access to electricity (% of total population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.1_ACCESS.ELECTRICITY.TOT> (accessed 2026-12-19)
12. World Bank. *Unemployed-Top 60 Percent (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.0.Unemp.T60> (accessed 2026-12-19)
13. World Bank. *World Bank Open Data indicator FR.INR.RINR: Real interest rate (%)*. World Bank. <https://data.worldbank.org/indicator/FR.INR.RINR> (accessed 2026-12-21)
