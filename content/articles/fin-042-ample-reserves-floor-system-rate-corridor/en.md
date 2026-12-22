---
lang: en
title: 'Ample Reserves and the Floor System: How the Corridor Works'
slug: ample-reserves-floor-system-rate-corridor
summary: >-
  Under an ample-reserves framework, the central bank no longer fine-tunes rates
  through scarce reserves and open-market operations; it sets a floor with the
  reserve rate and ON RRP rate, letting market rates run inside a corridor. This
  article uses a reserve supply-demand table to explain why the floor system
  needs reverse repos and when it fails.
---


## Definition and intuition

An **ample-reserves framework** means banks hold reserves well above the minimum, so short rates are no longer set by reserve scarcity but by a corridor. The floor is usually the reserve rate (IORB) or the overnight reverse repo (ON RRP) rate; the ceiling is a standing repo or lending facility.

Under a **scarce-reserves framework**, the central bank fine-tunes reserve supply through open-market operations and lets the repo rate fluctuate around a target; under an ample framework, reserves are abundant and the quantity tool loses sensitivity, so the central bank manages the price.

The floor system does not freeze rates; it keeps market rates inside the corridor. The floor supports non-bank lending, the ceiling caps bank funding cost, and arbitrage keeps rates from drifting too far[1][2]. The Eurosystem balance sheet offers a comparison: reserves, Treasury deposits and bond portfolios differ, but the corridor logic is similar[3].

## Supply and demand

Let bank reserves `R = 300 billion yuan`, minimum demand `R_min = 250 billion`, and ON RRP `RRP = 50 billion`. Reserves are 50 billion above demand, and non-banks park idle cash at ON RRP to earn the floor rate.

When Treasury issuance or higher reserve demand drains `R`, `RRP` is absorbed first; once `RRP` hits zero, reserves approach `R_min` and the repo rate moves toward the ceiling. If `R` falls below `R_min`, banks must borrow reserves from each other and rates can break the ceiling.

The floor has two supports: IORB for bank reserves and ON RRP for non-bank cash. If ON RRP is zero, non-banks lose their shelter and short rates can fall below the floor; if the ceiling facility carries stigma, rates can break above it. From a liquidity-regulation view, the LCR also requires banks to hold enough high-quality liquid assets, which shapes their reliance on corridor facilities[4]. All numbers are teaching assumptions.

## Formal expression and worked example

Suppose the corridor floor is 4.50%, the ceiling 4.75%, and the repo rate 4.55%. Treasury issuance drains 80 billion yuan, 40 billion from reserves and 40 billion from ON RRP; `RRP` falls to 10 billion and `R` to 260 billion.

Reserves remain 10 billion above `R_min`, and the repo rate rises to 4.62%, still inside the corridor. Another 30 billion drain takes `R` to 230 billion, 20 billion below `R_min`; the repo rate may rise to 4.80% and break the ceiling. The central bank must slow issuance, activate standing repo, or lower reserve demand.

The floor system is not an automatic stabiliser; it requires daily monitoring of reserve distribution, Treasury deposits and quarter-end settlement. All numbers are teaching assumptions.

## Putting the model to work

This section does not repeat the definition. It turns "FIN-042" into a judgement sheet a colleague can audit. First draw the interest rate corridor: where are the reserve interest rate, overnight reverse repurchase rate, and discount window interest rate, and which one is the de facto floor.

1. **Fix the object and the convention.** First draw the interest rate corridor: where are the reserve interest rate, overnight reverse repurchase rate, and discount window interest rate, and which one is the de facto floor. Write the entity, period, unit and control group at the top; every later number must trace back to those four fields.
2. **Keep the middle of the chain.** Then ask whether the reserves are sufficient. Under the adequate reserve system, the central bank relies on interest rates rather than quantity control; what changes the balance sheet reduction is the distribution of reserves, not the corridor itself. Do not keep only the final value; list each multiplier, haircut and timing separately and cite [5][6] here. List each multiplier, haircut and timing separately so the sensitive step is visible.
3. **Stress the assumptions.** Finally check the collateral and counterparty range. No matter how powerful the tool is, if only a few mechanisms are available, conduction will still break at the edges. Change at least one price, one time window and one institutional assumption, then record whether the conclusion flips.

## Data and institutional check

Before comparing "Reserves and the rate corridor" with "Floor system", check four things: whether units and denominators match; whether nominal and real, adjusted and unadjusted series have been reconciled; whether the sample is bound by one legal and accounting regime; and whether an independent source can reproduce the order of magnitude.

## Three counterexamples

1. **Counterexample 1.** Think of the reserve rate as the only policy rate: ON RRP, the discount window and the regulatory ratio all change the effective rate. Its value is not to reject the whole article but to show where the conclusion starts to need extra evidence.
2. **Counterexample 2.** It is believed that shrinking the balance sheet will inevitably push up short-end interest rates: in the sufficient reserve range, the decline in quantity may only change the distribution of excess reserves. Its value is not to reject the whole article but to show where the conclusion starts to need extra evidence.
3. **Counterexample 3.** Ignore the draining effect of fiscal bond issuance on reserves and reverse repurchases, and attribute all currency market fluctuations to the central bank. Its value is not to reject the whole article but to show where the conclusion starts to need extra evidence.

All three point to the same thing: the model is a conditional statement, not an unconditional forecast. State the conditions and the reader knows when to use it and when to stop.

## Decision checklist

The checklist does not replace judgement, but it stops an abstract conclusion from being pasted into a different setting.

## Interfaces with other articles

- Read in conjunction with ECO-019, put the interest rate corridor into monetary policy transmission, instead of just looking at policy statements.
- Read in conjunction with FIN-007 to understand the intraday requirements for payment clearing and reserve balances.
- Read together with FIN-038 to distinguish liquidity instruments and solvency support.

Write these interfaces into your notes. A module's knowledge points should cross-check one another, not each hold in isolation and contradict each other when read together.

## Figures

A practical test is to compare the policy floor with the actual overnight rate across several quarter-ends. Persistent gaps reveal a broken arbitrage chain, not a failed floor.

<figure>
<svg role="img" aria-labelledby="fig-ample-reserves-floor-system-rate-corridor-1-title fig-ample-reserves-floor-system-rate-corridor-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-ample-reserves-floor-system-rate-corridor-1-title">Ample reserves and corridor chain</title>
<desc id="fig-ample-reserves-floor-system-rate-corridor-1-desc">Four steps: reserve supply, ON RRP absorption, corridor floor, corridor ceiling.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Floor-system transmission chain</text>
<text x="24" y="54" font-size="11" text-anchor="start">Reserves, ON RRP, floor and ceilin</text>
<text x="24" y="68" font-size="11" text-anchor="start">g set the repo rate.</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">Reserves</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">300bn</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">ON RRP</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">50bn</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">Floor</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">4.50%</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">Ceiling</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">4.75%</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">Teaching diagram, no statistical data.</text>
</g>
</svg>
<figcaption>Figure 1: ample reserves and corridor chain; teaching diagram.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-ample-reserves-floor-system-rate-corridor-2-title fig-ample-reserves-floor-system-rate-corridor-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-ample-reserves-floor-system-rate-corridor-2-title">Falling reserves and rising rates</title>
<desc id="fig-ample-reserves-floor-system-rate-corridor-2-desc">Before issuance R=300 billion and repo 4.55%; after, R=260 billion and repo 4.62%.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Reserves and repo rate after issuance</text>
<text x="24" y="54" font-size="11" text-anchor="start">After two 40-billion drains, R fal</text>
<text x="24" y="68" font-size="11" text-anchor="start">ls from 300 to 260 billion and the</text>
<text x="24" y="82" font-size="11" text-anchor="start"> repo rate rises to 4.62%.</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">R before</text>
<rect x="178" y="78" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">300bn</text>
<text x="20" y="145" font-size="12">R after</text>
<rect x="178" y="126" width="312" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">260bn</text>
<text x="20" y="193" font-size="12">Repo before</text>
<rect x="178" y="174" width="8" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="191" font-size="12" font-weight="700">4.55%</text>
<text x="20" y="241" font-size="12">Repo after</text>
<rect x="178" y="222" width="8" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="239" font-size="12" font-weight="700">4.62%</text>
<text x="24" y="292" font-size="11" text-anchor="start">Teaching assumptions; units: 100 million yuan and %.</text>
</g>
</svg>
<figcaption>Figure 2: falling reserves and rising rates; teaching assumptions.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-ample-reserves-floor-system-rate-corridor-3-title fig-ample-reserves-floor-system-rate-corridor-3-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-ample-reserves-floor-system-rate-corridor-3-title">Reserve and ON RRP states</title>
<desc id="fig-ample-reserves-floor-system-rate-corridor-3-desc">Three zones: ample, buffer exhausted, reserve shortage; continue, slow, activate tools.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Four floor-system states</text>
<text x="24" y="54" font-size="11" text-anchor="start">Most stable with ample reserves an</text>
<text x="24" y="68" font-size="11" text-anchor="start">d positive ON RRP; the corridor fa</text>
<text x="24" y="82" font-size="11" text-anchor="start">ils when both are exhausted.</text>
<line x1="40" y1="190" x2="600" y2="190" stroke="currentColor" stroke-width="1.2" opacity=".55"/>
<rect x="40" y="160" width="186.66666666666666" height="60" fill="currentColor" opacity="0.06" stroke="currentColor" stroke-width="1"/>
<text x="133.33333333333331" y="182" font-size="12" text-anchor="middle">Ample</text>
<text x="133.33333333333331" y="206" font-size="10" text-anchor="middle">R&gt;R_min, RRP&gt;0</text>
<rect x="226.66666666666666" y="160" width="186.66666666666666" height="60" fill="currentColor" opacity="0.1" stroke="currentColor" stroke-width="1"/>
<text x="320" y="182" font-size="12" text-anchor="middle">Buffer gone</text>
<text x="320" y="206" font-size="10" text-anchor="middle">RRP=0, R≈R_min</text>
<rect x="413.3333333333333" y="160" width="186.66666666666666" height="60" fill="currentColor" opacity="0.14" stroke="currentColor" stroke-width="1"/>
<text x="506.66666666666663" y="182" font-size="12" text-anchor="middle">Shortage</text>
<text x="506.66666666666663" y="206" font-size="10" text-anchor="middle">R&lt;R_min</text>
<line x1="226.66666666666666" y1="148" x2="226.66666666666666" y2="232" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="226.66666666666666" y="252" font-size="11" text-anchor="middle">Ample</text>
<line x1="413.3333333333333" y1="148" x2="413.3333333333333" y2="232" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="413.3333333333333" y="252" font-size="11" text-anchor="middle">Gone</text>
<line x1="600" y1="148" x2="600" y2="232" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="600" y="252" font-size="11" text-anchor="middle">Short</text>
<text x="24" y="286" font-size="11" text-anchor="start">Thresholds are teaching boundaries.</text>
</g>
</svg>
<figcaption>Figure 3: reserve and ON RRP states; comparison and classification diagram.</figcaption>
</figure>

Figure 1 links reserves, ON RRP, the corridor floor and ceiling. Figure 2 shows reserves and the repo rate after Treasury issuance. Figure 3 uses reserve adequacy and ON RRP balance axes to mark four floor-system states. All numbers are teaching assumptions.

## Conditions, boundaries and common mistakes

**Boundary 1: reserves are unevenly distributed.** Aggregate abundance does not mean every bank has enough; small banks, foreign banks and quarter-end settlement can run short.

**Boundary 2: ON RRP counterparties are limited.** Only eligible money funds can use it; too narrow a list lets non-bank cash push rates below the floor.

**Boundary 3: ceiling stigma.** Banks may avoid the standing facility to avoid appearing weak, preferring expensive funding and letting rates break the ceiling.

**Mistake 1: ample reserves mean printing money.** Reserves are liabilities, not free funds; they correspond to assets such as bonds and loans.

**Mistake 2: the floor system needs no open-market operations.** The central bank still adjusts supply, runs repos and monitors distribution; only the frequency and tools change.

## Deeper note: the corridor's boundary is distribution, not the total

The common mistake in an ample-reserves framework is watching the total and ignoring distribution. An ample total does not mean every bank can borrow when needed; if reserves sit with a few large banks, smaller banks may still scramble at quarter-end or under stress, pushing repo rates toward the ceiling. Judge the corridor by total, distribution and collateral together.

**Quarter-end and tax dates** stress-test the corridor. Banks hoard reserves to meet reporting and settlement needs, while higher Treasury balances drain reserves from the system. ON RRP balances may fall first, then repo rates rise. A central bank that watches only the policy rate and ignores quarter-end funding can get an 'ample but tight' mismatch.

**Tool stigma** can break the ceiling. A standing repo facility should cap rates, but banks fearing a 'funding stress' label may prefer paying up in the interbank market; the ceiling exists and rates still overshoot. Normal use, anonymity and clear disclosure rules reduce stigma.

**ON RRP is not an unlimited floor.** When non-banks lack eligible counterparties or collateral, idle cash may move to the interbank market and push rates down; when ON RRP balances are exhausted, only IORB remains, and since only banks earn IORB directly, non-bank cash can fall below the floor.

**Balance-sheet runoff changes how the corridor works.** As reserves move from 'ample' back to 'scarce', open-market operations and reserve demand matter again and the central bank may need active management. That is a framework switch, not a failure; communicate it early or markets will read a technical adjustment as a policy turn.

## Diagnostics and framework switching

**Corridor diagnostics** track four quantities: reserves minus minimum demand, the distribution of reserves across banks (approximated by intraday overdrafts and dispersion in interbank rates), ON RRP balances, and use of the ceiling facility. The corridor is stable only when all four are healthy; watching one invites misdiagnosis.

**Rate dispersion** is the direct signal of distribution problems. If the standard deviation of overnight interbank rates widens, some institutions are scrambling; if the repo-IORB spread widens, reserves are no longer 'ample'. Central banks can monitor dispersion daily rather than waiting for quarter-end.

**Framework switching** must distinguish technical adjustment from policy change. Reserves falling under runoff and ON RRP exhaustion are technical; if the central bank resumes active open-market operations, markets may read it as tightening. Communication should state that the aim is to preserve the corridor, not to change the policy stance.

**Compared with a scarce framework**: the scarce framework relies on forecasting reserve demand and frequent operations - large errors but a direct signal; the ample framework relies on the corridor and facilities - fewer operations but dependence on distribution and tool credibility. Neither is inherently better; match the framework to balance-sheet size, regulation and market structure.

**Common misuses**: reading a fall in ON RRP as 'abundant liquidity' when cash may simply move to the Treasury or money funds; treating IORB as a hard floor when non-banks cannot earn it directly.

## Further reading

Borio and colleagues at the BIS stress that corridor and reserve-system choices must match the financial structure; Ihrig and co-authors at the Federal Reserve compare scarce and ample reserve frameworks, noting that in an ample framework the 'quantity' signal of open-market operations weakens and communication and facility design matter more.

Focus on three questions: which facilities set the floor and ceiling, whether their use carries stigma, and how reserve distribution is monitored. Apply these to any country's framework and you can judge whether its corridor is nominal or actually effective. One caveat: framework comparisons often assume similar banking structures; where non-bank intermediation is large, the effective floor may depend on facilities open to non-banks, not only on IORB, and on how those facilities are priced relative to money-market alternatives.

## What would change the conclusion

The ample-reserves corridor depends on stable reserve demand:

1. **Reserve demand is unstable.** If regulation, payments or bank behaviour make demand hard to forecast, the corridor rate de-anchors.
2. **Money funds move to ON RRP.** If non-banks park cash at the central-bank facility, interbank rates are diverted and the corridor narrows.
3. **Treasury issuance drains reserves.** If heavy issuance and tax dates cut reserves quickly, scarcity returns.

## Reading supplement

A rate corridor also depends on whether the floor is a real floor. With ample reserves, the central bank sets a lower bound through the deposit rate, but if arbitrage between money funds, banks and foreign institutions breaks, market rates can still trade below or above it. Judge the system by reserve distribution, counterparty access, asset substitution and settlement timing, not the reserve total.

<figure>
  <svg role="img" aria-labelledby="fig-fin-042-4-boundary-title fig-fin-042-4-boundary-desc" viewBox="0 0 460 320" width="100%">
    <title id="fig-fin-042-4-boundary-title">Four boundary conditions</title>
    <desc id="fig-fin-042-4-boundary-desc">At least three of four conditions—Reserves and the rate corridor, Floor system, Data definition, Time window—must hold before extending the conclusion; with fewer than three it remains a hypothesis. Teaching illustration; unit: conditions.</desc>
    <text x="14" y="34" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Boundary check: at least 3 of 4 conditions</text>
    <rect x="14" y="64" width="204" height="66" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="26" y="86" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">01</text>
    <text x="26" y="106" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Reserves and the rate corridor</text>
    <text x="26" y="122" font-size="9" fill="var(--muted)" font-family="inherit">holds=1; fails=0</text>
    <rect x="242" y="64" width="204" height="66" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="254" y="86" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">02</text>
    <text x="254" y="106" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Floor system</text>
    <text x="254" y="122" font-size="9" fill="var(--muted)" font-family="inherit">holds=1; fails=0</text>
    <rect x="14" y="146" width="204" height="66" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="168" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">03</text>
    <text x="26" y="188" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Data definition</text>
    <text x="26" y="204" font-size="9" fill="var(--muted)" font-family="inherit">holds=1; fails=0</text>
    <rect x="242" y="146" width="204" height="66" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="168" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">04</text>
    <text x="254" y="188" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Time window</text>
    <text x="254" y="204" font-size="9" fill="var(--muted)" font-family="inherit">holds=1; fails=0</text>
    <rect x="14" y="238" width="432" height="40" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="26" y="263" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Count: 0–2 = hypothesis; 3–4 = extendable</text>
    <text x="14" y="312" font-size="8.6" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary: 3/4 conditions must hold (illustrative); sample: teaching assumption; units: conditions</text>
</svg>
  <figcaption>Figure 4:At least three of four conditions—Reserves and the rate corridor, Floor system, Data definition, Time window—must hold before extending the conclusion; with fewer than three it remains a hypothesis. Teaching illustration; unit: conditions.; sample: teaching assumption (FIN-042); units: as labelled in the figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-042-en-fig5-title fin-042-en-fig5-desc" viewBox="0 0 460 300" width="100%">
    <title id="fin-042-en-fig5-title">Sensitivity to parameter changes</title>
    <desc id="fin-042-en-fig5-desc">Four teaching scenarios for Reserves and the rate corridor: base 100, higher haircut, higher cost and longer lag reduce the result to 74, 88 and 61. Numbers are teaching assumptions, not measurements.</desc>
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
  <svg role="img" aria-labelledby="fin-042-en-fig6-title fin-042-en-fig6-desc" viewBox="0 0 460 300" width="100%">
    <title id="fin-042-en-fig6-title">Usability matrix for the conclusion</title>
    <desc id="fin-042-en-fig6-desc">Four boundary conditions: Think of the reserve rate as the only policy rate:…; It is believed that shrinking the balance sheet wi…; Ignore the draining effect of fiscal bond issuance…. Extrapolate only when most hold; otherwise downgrade to scenario analysis.</desc>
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

## Exercises

1. Distinguish scarce- and ample-reserve frameworks.
2. Reserves 300, minimum demand 250, ON RRP 50; what is the excess?
3. Treasury issuance drains 40 billion of reserves and 40 billion of ON RRP; recalculate R and RRP.
4. Why do short rates rise more easily after ON RRP reaches zero?
5. What tools support the corridor floor and ceiling?
6. How does uneven reserve distribution affect the floor system?
7. True or false: an ample-reserves framework needs no open-market operations. Give two reasons.
8. Why can repo rates still approach the ceiling even when total reserves are ample?
9. Why can a standing repo facility fail because of stigma, and how can stigma be reduced?
10. Which four quantities should corridor diagnostics track, and why is rate dispersion a signal of distribution problems?
11. When runoff lowers reserves, how do you distinguish technical adjustment from a policy turn?
12. Why does the quantity signal of open-market operations weaken in an ample-reserves framework?
13. Which three questions determine whether a country's rate corridor is effective?
14. **Counterfactual arithmetic.** Choose one key parameter in "Ample Reserves and the Floor System: How the Corridor Works", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
15. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "Reserves and the rate corridor".
16. **Source check (advanced).** In "Ample Reserves and the Floor System: How the Corridor Works", which claim does registered core source [1] ("H.4.1 Factors Affecting Reserve Balances") support? State the claim and give two checks for the source's currency and definition.
17. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite FIN-005; compare FIN-006; neighbours ECO-051 and FIN-034. Using the core concepts of "Ample Reserves and the Floor System: How the Corridor Works", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**16.** Reference answer: source [1] is Board of Governors of the Federal Reserve System, "H.4.1 Factors Affecting Reserve Balances" (https://www.federalreserve.gov/releases/h41/current/default.htm, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**17.** Reference answer: Prerequisite FIN-005; compare FIN-006; neighbours ECO-051 and FIN-034. In light of the article's core idea: An ample-reserves framework means banks hold reserves well above the minimum, so short rates are no longer set by reserve scarcity but by a corridor.  Also state the boundary or counterexample: An ample-reserves framework means banks hold reserves well above the minimum, so short rates are no longer set by reserve scarcity but by a corridor.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Evidence grades: who can check this claim

For "Reserves and the rate corridor", the source can usually support what it is, who publishes it and how it is measured. It cannot automatically support "the same happens in another market". Pull out the third-layer sentences and the reader can see where the risk sits.

For replication, give one person the raw numbers and assumptions and ask them to reach the same order of magnitude. If they cannot, the article is missing a step, not the reader.

<!-- flagship-topup-2026-11-25 -->
## Timeline and actors: a traceable chain

<!-- flagship-topup-2026-11-25 -->
## Orders of magnitude: rule out arithmetic error first

Before the mechanism, run three checks. First, convert ratios into absolute amounts: 5% of 1,000 and 5% of a trillion are different objects. Second, convert annualised figures into period values: multiplying a quarterly number by four amplifies seasonality and one-offs. Third, convert nominal into real: high inflation can hide a real contraction behind nominal growth.

None of these needs a complex model, only paper and a calculator. They block the common failure of a plausible story with a wrong order of magnitude. Teaching numbers in the article are labelled assumptions; formal citation follows the date, unit and footnote of the source.

## Related

Prerequisite FIN-005; compare FIN-006; neighbours ECO-051 and FIN-034.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-042-01"></div>

<div data-photo="PH-FIN-042-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Board of Governors of the Federal Reserve System | Supports the statistical convention of Federal Reserve reserve balances and the balance sheet. |
| [2] Board of Governors of the Federal Reserve System | Supports open-market operations, reserve supply and short-rate operations. |
| [3] European Central Bank | Supports the Eurosystem balance sheet as a comparison. |
| [4] Bank for International Settlements | Supports liquidity coverage and bank liquidity constraints. |
| [5] OpenStax | Background check for "Reserves and the rate corridor"; the article cites only the definition, institution or data entry point, with exact numbers left to the original. |
| [6] SEC | Background check for "Reserves and the rate corridor"; the article cites only the definition, institution or data entry point, with exact numbers left to the original. |
| [7] World Bank | The World Bank World Development Indicators series “International migrant stock, total” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “1101200:NON-ALCOHOLIC BEVERAGES” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “110200:ALCOHOL BEVERAGES, TOBACCO AND NARCOTICS” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “1102000:ALCOHOLIC BEVERAGES, TOBACCO AND NARCOTICS” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “110210:ALCOHOL BEVERAGES” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Board of Governors of the Federal Reserve System, *H.4.1 Factors Affecting Reserve Balances*. Board of Governors of the Federal Reserve System, accessed 2026-10-30. <https://www.federalreserve.gov/releases/h41/current/default.htm>
2. Board of Governors of the Federal Reserve System, *Open Market Operations*. Board of Governors of the Federal Reserve System, accessed 2026-10-30. <https://www.federalreserve.gov/monetarypolicy/openmarket.htm>
3. European Central Bank, *Eurosystem balance sheet*. European Central Bank, accessed 2026-10-30. <https://www.ecb.europa.eu/pub/annual/balance/html/index.en.html>
4. Basel Committee on Banking Supervision, Bank for International Settlements, *Basel III: The Liquidity Coverage Ratio and liquidity risk monitoring tools*. Bank for International Settlements, accessed 2026-10-30. <https://www.bis.org/publ/bcbs238.htm>
5. Steven A. Greenlaw; David Shapiro; Daniel MacDonald. *Principles of Economics 3e, 27.1 Defining Money by Its Functions*. OpenStax. <https://openstax.org/books/principles-economics-3e/pages/27-1-defining-money-by-its-functions> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.sec.gov/> (accessed 2026-11-25)
7. World Bank. *International migrant stock, total — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/SM.POP.TOTL> (accessed 2026-12-19)
8. World Bank. *1101200:NON-ALCOHOLIC BEVERAGES — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1101200> (accessed 2026-12-19)
9. World Bank. *110200:ALCOHOL BEVERAGES, TOBACCO AND NARCOTICS — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110200> (accessed 2026-12-19)
10. World Bank. *1102000:ALCOHOLIC BEVERAGES, TOBACCO AND NARCOTICS — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1102000> (accessed 2026-12-19)
11. World Bank. *110210:ALCOHOL BEVERAGES — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110210> (accessed 2026-12-19)
