---
lang: en
title: 'Bank Runs, Leverage and Contagion: A Financial-Stability Stress Test'
slug: bank-runs-leverage-and-contagion
summary: >-
  Financial stability is not the absence of volatility; it is the system’s
  ability to keep payments and funding going under stress. A run is a liquidity
  problem, leverage amplifies losses, and contagion turns one failure into a
  network event. A stress test separates the three layers and puts them back on
  one balance sheet.
---


## Definition

**Financial stability** is a state in which the financial system keeps providing payments, credit and risk transfer under stress. A **run** is simultaneous withdrawal by depositors or short-term creditors; **leverage** is the degree of debt financing; **contagion** is the transmission of one institution’s loss through balance sheets, common assets or confidence[1].

The **liquidity coverage ratio (LCR)** divides high-quality liquid assets by 30-day stressed net outflows; **capital buffers** absorb losses, not liquidity[2].

## Intuition

A bank is a long bridge held up by short ladders: deposits are the ladders, loans are the bridge. In normal times the ladders are enough; when everyone pulls them away at once, the bridge remains but nobody can cross. Leverage raises the bridge’s pivot: a small asset fall becomes a large equity fall.

Contagion is not “everyone becomes bad”; it is “balance sheets are connected”. One institution sells assets at a discount, depressing prices of similar assets; price falls hurt other institutions’ capital; damaged capital forces more sales. That loop is more dangerous than a single loss.

## Formal expression

Leverage:

$$
L=\frac{A}{E}
$$

\(A\) is assets and \(E\) is equity. If asset prices fall by \(x\), the equity change is approximately:

$$
\frac{\Delta E}{E}=-L\,x
$$

Liquidity coverage:

$$
LCR=\frac{HQLA}{\text{30-day stressed net outflow}}
$$

Fire-sale loss:

$$
\text{Loss}=h\,A_{\text{sold}}
$$

\(h\) is the discount. If \(LCR<100\%\), the institution faces a short-term liquidity gap under stress.

| Item | Role | Convention in this article |
|---|---|---|
| Leverage | Amplifies asset moves | Assets/equity |
| LCR | Short-term liquidity buffer | HQLA/outflows |
| Discount | Fire-sale loss | Haircut × assets sold |
| Capital | Absorbs losses | Equity/risk assets |

## When it applies

- LCR outflow assumptions must cover uninsured deposits, interbank funding and off-balance-sheet commitments; retail deposits alone understate stress.
- Leverage must use a consistent risk-weighted or exposure basis; different measures are not directly comparable.
- Fire-sale discounts depend on market depth and asset homogeneity; liquid assets have small discounts, homogeneous assets large ones in stress.
- Contagion channels include interbank lending, derivatives, common assets and confidence; looking at one institution misses network exposure.
- Capital and liquidity buffers are not substitutes: capital absorbs losses, liquidity buys time.
- Stress scenarios need feedback loops; they cannot assume asset prices and funding conditions stay fixed at once.

## Example and calculation

A bank has assets 100 and equity 8; leverage is \(100/8=12.5\). If assets fall 5%, equity loses about \(12.5×5\%=62.5\%\), falling from 8 to 3; leverage rises to \(95/3=31.7\). If high-quality liquid assets are 15 and 30-day stressed outflows are 20, LCR is \(15/20=75\%\), a gap of 5.

| Item | Value | Note |
|---|---|---|
| Assets | 100 | Opening |
| Equity | 8 | Opening |
| Leverage | 12.5 | 100/8 |
| Asset fall | 5% | Stress |
| Equity loss | 62.5% | 12.5×5% |
| LCR | 75% | 15/20 |

If the bank must sell 60 of assets at a 10% discount, the loss is 6 and equity falls from 8 to 2; leverage becomes \(90/2=45\). If several banks hold similar assets, the first sale marks down the second bank’s book, amplifying the loss.

## Putting the model to work

This section does not repeat the definition. It turns "run、Leverage and contagion：Financial Stability Stress Tests" into a judgement sheet a colleague can audit. First, stratify bank liabilities: how much are insured deposits, uninsured deposits, wholesale financing, and capital. The speed of the run is determined by the layer on which escape is easiest.

1. **Fix the object and the convention.** First, stratify bank liabilities: how much are insured deposits, uninsured deposits, wholesale financing, and capital. The speed of the run is determined by the layer on which escape is easiest. Write the entity, period, unit and control group at the top; every later number must trace back to those four fields.
2. **Keep the middle of the chain.** Then layer the assets: cash, HQLA, marketable securities, HTM, and loans. Sufficient book capital does not mean that it can be realized within a few days. Do not keep only the final value; list each multiplier, haircut and timing separately and cite [5][6] here. List each multiplier, haircut and timing separately so the sensitive step is visible.
3. **Stress the assumptions.** Finally, simulated selling at a discount: falling asset prices trigger margin and rating downgrades, further forcing selling, forming positive feedback. Change at least one price, one time window and one institutional assumption, then record whether the conclusion flips.

## Data and institutional check

Before comparing "Runs and liquidity coverage" with "Leverage and fire sales", check four things: whether units and denominators match; whether nominal and real, adjusted and unadjusted series have been reconciled; whether the sample is bound by one legal and accounting regime; and whether an independent source can reproduce the order of magnitude.

## Three counterexamples

1. **Counterexample 1.** Use capital adequacy ratios alone to judge safety: liquidity coverage ratios and uninsured deposit ratios may precede capital exhaustion. Its value is not to reject the whole article but to show where the conclusion starts to need extra evidence.
2. **Counterexample 2.** Assume that all depositors wait rationally at the same time: once a queuing signal appears, running first becomes the individual optimal, but the collective result is a run. Its value is not to reject the whole article but to show where the conclusion starts to need extra evidence.
3. **Counterexample 3.** Equating bailouts to free: The systemic risk exception protects depositors, but resolution costs go back to the deposit insurance fund and industry assessments. Its value is not to reject the whole article but to show where the conclusion starts to need extra evidence.

All three point to the same thing: the model is a conditional statement, not an unconditional forecast. State the conditions and the reader knows when to use it and when to stop.

## Decision checklist

The checklist does not replace judgement, but it stops an abstract conclusion from being pasted into a different setting.

## Interfaces with other articles

- Read in conjunction with FIN-055 and use SVB’s timeline to verify the three-step chain of “HTM loss – uninsured deposit – sale at discount”.
- Reading in conjunction with FIN-058, compare bank runs and LDI margin spirals: one is a flight on the liability side, and the other is additional collateral on the derivatives side.
- Read together with FIN-042 to understand why central bank liquidity tools cannot replace capital and solvency.

Write these interfaces into your notes. A module's knowledge points should cross-check one another, not each hold in isolation and contradict each other when read together.

## Figures

<figure>
  <svg role="img" aria-labelledby="fig-fin-038-1-title fig-fin-038-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-038-1-title">The chain from run to leverage and contagion</title>
    <desc id="fig-fin-038-1-desc">Run: 20 outflow 20, Leverage 12.5 12.5, Equity falls to 2 2. An LCR of 75% means a gap of 5; a 5% asset fall lifts leverage from 12.5 to 31.7. Units: funding units, multiples and percent; numbers are teaching assumptions. Teaching mechanism figure.</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">L=A/E；LCR=HQLA/outflow；Loss=h×A</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Run: 20 outflow</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">20</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">short liabilities</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">HQLA 15</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Leverage 12.5</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">12.5</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">assets 100</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">equity 8</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Equity falls to 2</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">2</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">sell 60</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">loss 6</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Liquidity gaps and capital losses amplify each other</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">An LCR of 75% means a gap of 5; a 5% asset fall lifts leverage from 12.5 to 31.7. Units: funding units, multiples and percent; numbers are teaching assumptions.</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 1:Run: 20 outflow 20, Leverage 12.5, Equity falls to 2. An LCR of 75% means a gap of 5; a 5% asset fall lifts leverage from 12.5 to 31.7. Units: funding units, multiples and percent; numbers are teaching assumptions. Teaching mechanism figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-038-2-title fig-fin-038-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-038-2-title">Leverage and fire-sale example</title>
    <desc id="fig-fin-038-2-desc">Leverage and fire-sale example. Opening: Assets 100, Equity 8, Leverage 12.5; After stress: Assets 90, Equity 2, Leverage 45. Selling 60 of assets at a 10% discount loses 6; equity falls from 8 to 2 and leverage rises to 45. Units: funding units and multiples; numbers are teaching assumptions. Numbers are teaching assumptions.</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">100/8=12.5；90/2=45</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Opening</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Assets</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">100</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Equity</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">8</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Leverage</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">12.5</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">After stress</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Assets</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">90</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Equity</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">2</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Leverage</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">45</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">Selling 60 of assets at a 10% discount loses 6; equity falls from 8 to 2 and leverage rises to 45. Units: funding units and multiples; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 2:Leverage and fire-sale example. Opening: Assets 100, Equity 8, Leverage 12.5; After stress: Assets 90, Equity 2, Leverage 45. Selling 60 of assets at a 10% discount loses 6; equity falls from 8 to 2 and leverage rises to 45. Units: funding units and multiples; numbers are teaching assumptions. Numbers are teaching assumptions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-038-3-title fig-fin-038-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-038-3-title">Capital buffer versus liquidity buffer</title>
    <desc id="fig-fin-038-3-desc">Capital buffer versus liquidity buffer. Capital buffer: Absorbs losses, Horizon medium to long term, Shortfall  insolvency; Liquidity buffer: Absorbs outflows, Horizon 30 days, Shortfall illiquidity. Capital absorbs losses, liquidity buys time; they are not substitutes. Units: qualitative comparison; numbers are teaching assumptions. Teaching comparison figure.</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Capital buffer</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Absorbs</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">losses</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Horizon</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">medium to long term</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Shortfall</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit"> insolvency</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Liquidity buffer</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Absorbs</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">outflows</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Horizon</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">30 days</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Shortfall</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">illiquidity</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">Capital absorbs losses, liquidity buys time; they are not substitutes. Units: qualitative comparison; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 3:Capital buffer versus liquidity buffer. Capital buffer: Absorbs losses, Horizon medium to long term, Shortfall  insolvency; Liquidity buffer: Absorbs outflows, Horizon 30 days, Shortfall illiquidity. Capital absorbs losses, liquidity buys time; they are not substitutes. Units: qualitative comparison; numbers are teaching assumptions. Teaching comparison figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-038-4-title fig-fin-038-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-038-4-title">6 conditions for a stability stress test</title>
    <desc id="fig-fin-038-4-desc">6 conditions for a stability stress test. Liabilities can run; Assets can be sold; Consistent leverage; Contagion channels; Feedback loops; Tools available. If one condition fails, the stress test may understate runs and contagion; stability depends on these conditions. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Cover liabilities, assets, networks and feedback</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Liabilities can run</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">uninsured and interbank</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Assets can be sold</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">depth and homogeneity</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Consistent leverage</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">risk-weighted/exposure</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Contagion channels</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">interbank, derivatives, common assets</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Feedback loops</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">prices and capital</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Tools available</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">capital, liquidity, provisions</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">If one condition fails, the stress test may understate runs and contagion; stability depends on these conditions. Units: condition checklist; numbers are teaching assumptions.</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 4:6 conditions for a stability stress test. Liabilities can run; Assets can be sold; Consistent leverage; Contagion channels; Feedback loops; Tools available. If one condition fails, the stress test may understate runs and contagion; stability depends on these conditions. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</figcaption>
</figure>

## Common mistakes

**“Adequate capital prevents runs.”** Capital is a loss buffer, not cash; with concentrated short-term liabilities, a well-capitalised bank can still run out of liquidity[2].

**“High LCR is safe.”** LCR depends on outflow assumptions; uninsured deposits and interbank funding can leave faster than the model.

**“Contagion is only between banks.”** Common assets, derivatives, money funds and cross-border links transmit shocks; network structure determines the path[3].

## Deeper note: the run timeline and the policy sequence

A run is not instantaneous; it has an observable timeline. **Stage 1** is an information shock: loss announcements, downgrades or interbank defaults make creditors reassess. **Stage 2** is short-term funding flight: repos are not rolled, certificates find no buyers and uninsured deposits leave. **Stage 3** is asset sales: the bank sells its most liquid assets, prices fall and discounts widen. **Stage 4** is contagion: other banks hold similar assets, their capital is impaired and they sell too.

Policy tools map to stages. **Deposit insurance** reduces retail run incentives but does not cover wholesale funding or offshore deposits; a **central-bank lender of last resort** provides liquidity for 'good assets that cannot be sold now' but does not fix solvency; **capital injection and orderly resolution** handle insolvency; **redemption suspension and capital controls** stop the bleeding but damage confidence and long-run market access.

Leverage amplifies every stage. With 100 of assets and 10 of equity, leverage is 10; a 5% asset fall cuts equity 50%. At 20x, a 5% fall wipes equity out. Capital ratios, leverage ratios and LCR limit leverage and maturity mismatch but cannot remove run incentives; transparency and debt-structure management matter too.

**A counter-intuitive point**: the most liquid assets are sold first. Under stress banks sell Treasuries rather than loans because Treasuries settle quickly; but heavy sales depress Treasury prices and impair other banks' high-quality liquid assets. This is the **liquidity illusion**: salable in normal times, unsalable when everyone sells[3][4].

<figure>
  <svg role="img" aria-labelledby="fin-038-en-fig5-title fin-038-en-fig5-desc" viewBox="0 0 460 300" width="100%">
    <title id="fin-038-en-fig5-title">Sensitivity to parameter changes</title>
    <desc id="fin-038-en-fig5-desc">Four teaching scenarios for Runs and liquidity coverage: base 100, higher haircut, higher cost and longer lag reduce the result to 74, 88 and 61. Numbers are teaching assumptions, not measurements.</desc>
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
  <svg role="img" aria-labelledby="fin-038-en-fig6-title fin-038-en-fig6-desc" viewBox="0 0 460 300" width="100%">
    <title id="fin-038-en-fig6-title">Usability matrix for the conclusion</title>
    <desc id="fin-038-en-fig6-desc">Four boundary conditions: Use capital adequacy ratios alone to judge safety:…; Assume that all depositors wait rationally at the …; Equating bailouts to free: The systemic risk excep…. Extrapolate only when most hold; otherwise downgrade to scenario analysis.</desc>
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
  <svg role="img" aria-labelledby="wbf-fin-038-npl-7-en-t wbf-fin-038-npl-7-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-038-npl-7-en-t">Bank nonperforming loans to total gross loans: five countries (2011–2024)</title>
<desc id="wbf-fin-038-npl-7-en-d">World Bank bank nonperforming loans as a share of total gross loans; complete annual observations for five countries from 2011 to 2024 (14 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.2 71.2,215.3 100.5,214.5 129.7,210.1 158.9,202.6 188.2,201.4 217.4,201.4 246.6,199.9 275.8,199.3 305.1,199.7 334.3,201.7 363.5,203.4 392.8,204.1 422.0,205.6"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,185.1 71.2,172.8 100.5,161.3 129.7,155.7 158.9,128.6 188.2,70.6 217.4,56.7 246.6,65.7 275.8,69.7 305.1,92.5 334.3,117.0 363.5,147.5 392.8,173.0 422.0,188.1"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,171.1 71.2,171.5 100.5,181.8 129.7,192.5 158.9,182.0 188.2,177.9 217.4,181.5 246.6,186.4 275.8,185.4 305.1,199.2 334.3,195.5 363.5,185.6 392.8,182.1 422.0,184.3"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,196.8 71.2,202.6 100.5,203.8 129.7,197.4 158.9,191.3 188.2,183.3 217.4,189.1 246.6,193.3 275.8,190.9 305.1,185.6 334.3,185.7 363.5,194.3 392.8,197.7 422.0,198.0"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,189.1 71.2,187.6 100.5,173.0 129.7,177.0 158.9,186.3 188.2,194.3 217.4,194.3 246.6,195.0 275.8,193.4 305.1,187.0 334.3,196.1 363.5,195.4 392.8,195.6 422.0,196.6"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">10.7 % of total gross loans</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">0.2 % of total gross loans</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2011</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">India</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Brazil</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Indonesia</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">Mexico</text>
</svg>
  <figcaption>Figure 7: Bank nonperforming loans to total gross loans: five countries (2011–2024). Unit: % of total gross loans; sample: 5 countries, complete annual series from 2011 to 2024, 14 annual observations (China, India, Brazil, Indonesia, Mexico); Source: World Bank Open Data (FB.AST.NPER.ZS), see source [12]; reproducible data table: docs/data-verification/wb-fin-038-npl.csv.</figcaption>
</figure>

<!-- flagship-topup-2026-11-25 -->
## Evidence grades: who can check this claim

For "Runs and liquidity coverage", the source can usually support what it is, who publishes it and how it is measured. It cannot automatically support "the same happens in another market". Pull out the third-layer sentences and the reader can see where the risk sits.

For replication, give one person the raw numbers and assumptions and ask them to reach the same order of magnitude. If they cannot, the article is missing a step, not the reader.

<!-- flagship-topup-2026-11-25 -->
## Timeline and actors: a traceable chain

<!-- flagship-topup-2026-11-25 -->
## Orders of magnitude: rule out arithmetic error first

Before the mechanism, run three checks. First, convert ratios into absolute amounts: 5% of 1,000 and 5% of a trillion are different objects. Second, convert annualised figures into period values: multiplying a quarterly number by four amplifies seasonality and one-offs. Third, convert nominal into real: high inflation can hide a real contraction behind nominal growth.

None of these needs a complex model, only paper and a calculator. They block the common failure of a plausible story with a wrong order of magnitude. Teaching numbers in the article are labelled assumptions; formal citation follows the date, unit and footnote of the source.

<!-- flagship-topup-2026-11-25 -->
## Compress the conclusion into three lines

Line one is the conclusion: one sentence with the entity, direction and condition. Line two is the condition: which assumption must hold. Line three is the counterevidence: what data would make you abandon it.

If the three lines cannot be written, the article is still wrapped in background, significance and implications rather than a testable judgement. Hand it to a reader who disagrees and ask them to attack only lines two and three; that is more useful than asking them to repeat the whole text.

This is the house style: checkable facts first, conditional judgement second, and the unknown left on the table rather than covered by a longer explanation.

<!-- flagship-topup-2026-11-25 -->
## Related

- Relationship to **FIN-030 Financial Stability**:The parent article gives the module's overall frame; this article isolates “how liquidity, leverage and contagion stack under stress” and turns it into a worked example and explicit conditions.
- Relationship to **FIN-031 Regulation, Law and Ethics**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “how liquidity, leverage and contagion stack under stress”.
- Relationship to **FIN-028 The International Financial System**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “how liquidity, leverage and contagion stack under stress”.

## Exercises

1. Leverage question: assets 120, equity 10. What is leverage? If assets fall 4%, what is the approximate equity loss?
2. LCR question: HQLA 18, 30-day stressed outflows 24. What is LCR? If outflows rise to 30, what is the gap?
3. Contagion question: why does one bank’s discounted sale of similar assets hurt another bank’s capital? List two feedback channels.
4. Timeline question: what are the four stages of a run, and where do deposit insurance and the lender of last resort work best?
5. Deeper question: assets 100, equity 5. What is leverage? If assets fall 4%, how much does equity fall, and what does it mean for regulatory capital?
6. **Convention stress test.** Replace "Runs and liquidity coverage" with another source's definition, list two differences and say whether the conclusion still holds.
7. **Counterfactual.** If Leverage and fire sales moved in the opposite direction, which intermediate quantity changes first and what happens to the conclusion?
8. In "Bank Runs, Leverage and Contagion: A Financial-Stability Stress Test": **Data check.** Take one number, find its denominator and base period; if the source omits them, say how you would handle the gap.
9. In "Bank Runs, Leverage and Contagion: A Financial-Stability Stress Test": **Writing exercise.** Explain the conclusion to a non-specialist in three sentences, with one condition and one counterexample.
10. **Review checklist.** Design a three-item review checklist for this article: one item checks a date or unit, one checks whether the source on "Runs and liquidity coverage" really supports the sentence, and one checks whether a counterfactual is falsifiable.
11. In "Bank Runs, Leverage and Contagion: A Financial-Stability Stress Test": **Source comparison.** Compare source [1], Basel III: international regulatory framework for banks, with source [2] on the same event: how do their definitions, periods or emphases differ, and which difference would change your judgment?
12. **Source check (advanced).** In "Bank Runs, Leverage and Contagion: A Financial-Stability Stress Test", which claim does registered core source [1] ("Basel III: international regulatory framework for banks") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Relationship to FIN-030 Financial Stability:The parent article gives the module's overall frame; this article isolates “how liquidity, leverage and contagion stack under stress” and turns it into a worked example and ex…. Using the core concepts of "Bank Runs, Leverage and Contagion: A Financial-Stability Stress Test", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**12.** Reference answer: source [1] is Bank for International Settlements, "Basel III: international regulatory framework for banks" (https://www.bis.org/bcbs/basel3.htm, accessed 2026-11-24), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Relationship to FIN-030 Financial Stability:The parent article gives the module's overall frame; this article isolates “how liquidity, leverage and contagion stack under stress” and turns it into a worked example and explicit conditions. In light of the article's core idea: Financial stability is a state in which the financial system keeps providing payments, credit and risk transfer under stress.  Also state the boundary or counterexample: LCR outflow assumptions must cover uninsured deposits, interbank funding and off-balance-sheet commitments; retail deposits alone understate stress.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-038-01"></div>

<div data-photo="PH-FIN-038-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Bank for International Settlements | Used to check the public concept, institutional or historical background for “bank runs, leverage and contagion”; numerical examples are teaching assumptions, not statistics. |
| [2] Bank for International Settlements | Used to check the public concept, institutional or historical background for “bank runs, leverage and contagion”; numerical examples are teaching assumptions, not statistics. |
| [3] Bank of England | Used to check the public concept, institutional or historical background for “bank runs, leverage and contagion”; numerical examples are teaching assumptions, not statistics. |
| [4] Financial Stability Board | Used to check the public record on the March 2020 dash for cash, liquidity mismatch and concentrated selling in open-ended funds and core bond markets; all numbers here remain teaching assumptions. |
| [5] European Central Bank | Background check for "Runs and liquidity coverage"; the article cites only the definition, institution or data entry point, with exact numbers left to the original. |
| [6] OpenStax | Background check for "Runs and liquidity coverage"; the article cites only the definition, institution or data entry point, with exact numbers left to the original. |
| [7] World Bank | The World Bank World Development Indicators series “Coverage of social insurance programs in 2nd quintile (% of population)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Coverage: Mathematics Proficiency Level 2” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Coverage: Mathematics Proficiency Level 3” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Coverage: Reading Proficiency Level 2” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Coverage: Reading Proficiency Level 3” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | Used to show contemporaneous differences in bank asset quality; nonperforming loan ratios depend on classification, write-offs and forbearance, are lagging indicators and cannot measure systemic risk alone. |

## Sources

1. Basel Committee on Banking Supervision, Bank for International Settlements, *Basel III: international regulatory framework for banks*, Bank for International Settlements. https://www.bis.org/bcbs/basel3.htm
2. Basel Committee on Banking Supervision, Bank for International Settlements, *Basel III: The Liquidity Coverage Ratio and liquidity risk monitoring tools*, Bank for International Settlements. https://www.bis.org/publ/bcbs238.htm
3. Bank of England, *Financial stability*, Bank of England. https://www.bankofengland.co.uk/financial-stability
4. Financial Stability Board, *Holistic Review of the March Market Turmoil*, Financial Stability Board. https://www.fsb.org/2020/11/holistic-review-of-the-march-market-turmoil/
5. European Central Bank. *What is money?*. European Central Bank. <https://www.ecb.europa.eu/explainers/tell-me-more/html/what_is_money.en.html> (accessed 2026-11-25)
6. Steven A. Greenlaw; David Shapiro; Daniel MacDonald. *Principles of Economics 3e, 27.1 Defining Money by Its Functions*. OpenStax. <https://openstax.org/books/principles-economics-3e/pages/27-1-defining-money-by-its-functions> (accessed 2026-11-25)
7. World Bank. *Coverage of social insurance programs in 2nd quintile (% of population) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/per_si_allsi.cov_q2_tot> (accessed 2026-12-19)
8. World Bank. *Coverage: Mathematics Proficiency Level 2 — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Math.pl_2.all> (accessed 2026-12-19)
9. World Bank. *Coverage: Mathematics Proficiency Level 3 — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Math.pl_3.all> (accessed 2026-12-19)
10. World Bank. *Coverage: Reading Proficiency Level 2 — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Read.pl_2.all> (accessed 2026-12-19)
11. World Bank. *Coverage: Reading Proficiency Level 3 — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Read.pl_3.all> (accessed 2026-12-19)
12. World Bank. *World Bank Open Data indicator FB.AST.NPER.ZS: Bank nonperforming loans to total gross loans (%)*. World Bank. <https://data.worldbank.org/indicator/FB.AST.NPER.ZS> (accessed 2026-12-21)
