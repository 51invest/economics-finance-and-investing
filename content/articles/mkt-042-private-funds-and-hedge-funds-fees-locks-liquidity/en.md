---
lang: en
title: 'Private Funds and Hedge Funds: Fees, Lock-ups and Liquidity'
slug: private-funds-and-hedge-funds-fees-locks-liquidity
summary: >-
  Private funds and hedge funds sell not a stock but a strategy, a fee schedule
  and a liquidity arrangement. 2/20 fees, lock-ups, side pockets and redemption
  gates determine net returns and whether investors can exit in a crisis.
---


## What the product is

A **hedge fund** is usually raised privately and uses long-short, leverage and derivatives with lighter public disclosure. **Private funds** include private equity, private credit, real estate and infrastructure, with longer horizons and less transparent valuation. Neither is a daily-redeeming mutual fund[1].

## Rights and cash flows

Investors own fund interests and distribution rights but usually cannot redeem at will; the manager controls investment decisions and charges management and performance fees. The cash-flow table is:

| Date/condition | Cash flow | Amount | Currency | Uncertainty |
|---|---|---|---|---|
| Subscription | Capital contribution | 1 million | CNY | Fundraising and minimum |
| Annual | Management fee | 2% of assets | CNY | Asset size |
| Exit | Performance fee | 20% of excess | CNY | Return and high-water mark |
| After lock-up | Redemption | At NAV | CNY | Gates and side pockets |

Numbers are teaching assumptions, not product quotes. Fee terms follow the fund contract[2].

## Participants

Manager, investors, custodian, auditor, placement agent, lenders (private credit) and regulators. Hedge funds may have prime brokers; private funds often use LP/GP structures.

## Trading, holding and exit

Hedge funds usually have monthly or quarterly redemption windows, lock-ups and gates; private funds hold for 5–10 years and exit through asset sales or secondary transfers. Exit ability depends on terms, not investor intent.

## Costs

Management fee, performance fee, fund administration, trading costs, financing and exit fees. Under 2/20, with 10% gross return, a 2% management fee and 1.6% performance fee leave about 6.4% net.

## Risks

First, liquidity risk; second, opaque valuation; third, leverage and refinancing; fourth, strategy crowding; fifth, key-person risk; sixth, fee erosion. Historical returns may come from leverage or non-replicable strategies.

## Terms and documents

Private placement memorandum, fund contract, high-water mark, lock-up, gate, side pocket, valuation policy and audit report. Check the fee base and clawback terms[3].

## Putting the model to work

This section does not repeat the definition. It turns "Private Equity and Hedge Funds：cost、Lock-up period and liquidity" into a judgement sheet a colleague can audit. First, separate the pre-fee and post-fee benefits. 2/20, management fees, performance commission thresholds and clawback provisions can slice the same alpha into different net results.

1. **Fix the object and the convention.** First, separate the pre-fee and post-fee benefits. 2/20, management fees, performance commission thresholds and clawback provisions can slice the same alpha into different net results. Write the entity, period, unit and control group at the top; every later number must trace back to those four fields.
2. **Keep the middle of the chain.** Let’s look at the liquidity terms: lock-up period, redemption threshold, side pocket account and valuation frequency determine when you can leave and what price you get when you leave. Do not keep only the final value; list each multiplier, haircut and timing separately and cite [5][6] here. List each multiplier, haircut and timing separately so the sensitive step is visible.
3. **Stress the assumptions.** Finally check leverage and valuation methods. Smoothed valuations of illiquid assets can drive down volatility and look like low risk, but may actually be a liquidity premium. Change at least one price, one time window and one institutional assumption, then record whether the conclusion flips.

## Data and institutional check

Before comparing "2/20 fees and net returns" with "Lock-ups, side pockets and gates", check four things: whether units and denominators match; whether nominal and real, adjusted and unadjusted series have been reconciled; whether the sample is bound by one legal and accounting regime; and whether an independent source can reproduce the order of magnitude.

## Three counterexamples

1. **Counterexample 1.** Use monthly net worth volatility to judge private equity risks: infrequent valuations and no revaluation of similar assets will hide the true fluctuations. Its value is not to reject the whole article but to show where the conclusion starts to need extra evidence.
2. **Counterexample 2.** Attribute high-fee returns to manager skill, without deductions for beta, size, and survivorship bias. Its value is not to reject the whole article but to show where the conclusion starts to need extra evidence.
3. **Counterexample 3.** Ignore side pockets and gates: During a crisis, investors do not redeem at the same time. Those who redeem first take away the liquidity, and those who redeem later bear the remainder. Its value is not to reject the whole article but to show where the conclusion starts to need extra evidence.

All three point to the same thing: the model is a conditional statement, not an unconditional forecast. State the conditions and the reader knows when to use it and when to stop.

## Decision checklist

The checklist does not replace judgement, but it stops an abstract conclusion from being pasted into a different setting.

## Interfaces with other articles

- Read in conjunction with INV-021, splitting performance attribution from "yield" into beta, factors, fees and liquidity.
- Read in conjunction with FIN-038 to understand how leveraged fund redemptions turn into discount sales.
- Read together with RES-020 to check backtesting and survivor bias, and do not treat the fund database as the entire sample.

Write these interfaces into your notes. A module's knowledge points should cross-check one another, not each hold in isolation and contradict each other when read together.

## Figures

<figure>
  <svg role="img" aria-labelledby="fig-mkt-042-1-title fig-mkt-042-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-042-1-title">From fees and lock-ups to net return</title>
    <desc id="fig-mkt-042-1-desc">Gross 10% 10%, Fees 3.6% 3.6%, Net 6.4% 6.4%. With 10% gross, 2% management and 20% performance fee, net return is about 6.4%. Units: percent; numbers are teaching assumptions. Teaching mechanism figure.</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">net = 10% − 2% − 20% × 8% = 6.4%</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Gross 10%</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">10%</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">strategy</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">leverage</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Fees 3.6%</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">3.6%</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">2% management</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">20% performance</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Net 6.4%</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">6.4%</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">high-water</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">clawback</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Fees and lock-ups jointly determine what investors get</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">With 10% gross, 2% management and 20% performance fee, net return is about 6.4%. Units: percent; numbers are teaching assumptions.</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 1:Gross 10%, Fees 3.6%, Net 6.4%. With 10% gross, 2% management and 20% performance fee, net return is about 6.4%. Units: percent; numbers are teaching assumptions. Teaching mechanism figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mkt-042-2-title fig-mkt-042-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-042-2-title">2/20 fee example</title>
    <desc id="fig-mkt-042-2-desc">2/20 fee example. Gross 10%: Management 2%, Performance 1.6%, Net 6.4%; Gross 5%: Management 2%, Performance 0.6%, Net 2.4%. The lower the gross return, the larger the fixed fee share; high-water marks affect performance fees. Units: percent; numbers are teaching assumptions. Numbers are teaching assumptions.</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">2%+20%×(10%-2%)=3.6%</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Gross 10%</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Management</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">2%</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Performance</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">1.6%</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Net</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">6.4%</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Gross 5%</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Management</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">2%</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Performance</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">0.6%</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Net</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">2.4%</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">The lower the gross return, the larger the fixed fee share; high-water marks affect performance fees. Units: percent; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 2:2/20 fee example. Gross 10%: Management 2%, Performance 1.6%, Net 6.4%; Gross 5%: Management 2%, Performance 0.6%, Net 2.4%. The lower the gross return, the larger the fixed fee share; high-water marks affect performance fees. Units: percent; numbers are teaching assumptions. Numbers are teaching assumptions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mkt-042-3-title fig-mkt-042-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-042-3-title">Hedge fund versus private fund liquidity</title>
    <desc id="fig-mkt-042-3-desc">Hedge fund versus private fund liquidity. Hedge fund: Redemption monthly/quarterly, Valuation market value, Horizon shorter; Private fund: Redemption 5–10 years, Valuation models/projects, Horizon longer. Hedge funds are more liquid but still gated; private funds are longer and less transparent. Units: qualitative comparison; numbers are teaching assumptions. Teaching comparison figure.</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Hedge fund</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Redemption</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">monthly/quarterly</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Valuation</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">market value</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Horizon</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">shorter</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Private fund</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Redemption</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">5–10 years</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Valuation</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">models/projects</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Horizon</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">longer</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">Hedge funds are more liquid but still gated; private funds are longer and less transparent. Units: qualitative comparison; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 3:Hedge fund versus private fund liquidity. Hedge fund: Redemption monthly/quarterly, Valuation market value, Horizon shorter; Private fund: Redemption 5–10 years, Valuation models/projects, Horizon longer. Hedge funds are more liquid but still gated; private funds are longer and less transparent. Units: qualitative comparison; numbers are teaching assumptions. Teaching comparison figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mkt-042-4-title fig-mkt-042-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-042-4-title">6 risk conditions for private and hedge funds</title>
    <desc id="fig-mkt-042-4-desc">6 risk conditions for private and hedge funds. Clear fees; Lock-up fits; Controllable leverage; Verifiable valuation; Not crowded; Key-person risk. If one of the 6 conditions fails, historical returns may not replicate; investability depends on these conditions. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Check fees, lock-ups, leverage and valuation</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Clear fees</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">base and performance</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Lock-up fits</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">fund horizon</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Controllable leverage</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">refinancing</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Verifiable valuation</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">models/audit</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Not crowded</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">capacity</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Key-person risk</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">team</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">If one of the 6 conditions fails, historical returns may not replicate; investability depends on these conditions. Units: condition checklist; numbers are teaching assumptions.</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 4:6 risk conditions for private and hedge funds. Clear fees; Lock-up fits; Controllable leverage; Verifiable valuation; Not crowded; Key-person risk. If one of the 6 conditions fails, historical returns may not replicate; investability depends on these conditions. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</figcaption>
</figure>

## Deeper note: fees, high-water marks and liquidity terms

**2/20 is not simply '2% a year plus 20%'.**

Performance fees usually carry a **high-water mark**: fees accrue only when net value exceeds the prior peak after fees. If a fund gains 20% then loses 10%, it may still be above the high-water mark and owe no catch-up; if it then gains 15%, fees apply only to the excess above the mark. The mark protects investors from double charging but can push managers to take more risk in underwater years.

**Fee drag on net returns is non-linear.** With a 10% gross return, 2% management fee and 20% performance fee, net is about `10−2−0.2×8=6.4%`; at 5% gross, net is about `5−2−0.2×3=2.4%`, with fees taking 52% of gross. Add 1% each for administration, trading and financing and net may fall below 1%. Compare **net returns and fee ratios**, not gross.

**Lock-ups, redemption windows and gates** transfer liquidity risk to investors. One-to-three-year locks, quarterly windows and 30-90 days' notice are common; gates let managers return only part of capital under stress. **Side pockets** hold hard-to-value assets separately, so redeeming investors may receive 'shares that cannot be sold'.

**Private-fund valuations are more opaque.** Private equity and private credit use model or last-transaction values, smoothing interim volatility; this flatters Sharpe ratios but stress can bring a one-off markdown. Comparing hedge and private funds requires valuation frequency, leverage, liquidity terms and fee structure.

**Boundary**: fees and terms are contractual, not return forecasts; high fees are not automatically bad and low fees not automatically good. Compare net return, liquidity, valuation credibility and strategy capacity on one table[2][3][4].

**Due diligence reads terms, not just returns.** Check at least: strategy capacity and team stability; leverage sources and margin-call terms; independent custody and audit; redemption windows, gates and side-pocket triggers; the performance-fee base and high-water mark; related-party dealings and conflicts. The return curve is the result; the terms determine how much investors recover under stress.

**Fee structure changes behaviour.** A high performance fee encourages tail risk: managers share upside but investors bear downside; without a high-water mark or clawback, a manager may double down after losses. A management fee provides steady income but can make asset gathering outrank returns. The question is not the fee level but whether **fees and risk-taking are symmetric**.

**Liquidity risk is contagious.** When several funds face redemptions at once, they sell the most liquid assets, depressing prices and triggering more redemptions; markdowns in private credit can force margin calls. 2008 and March 2020 showed such chains. Stress-test redemption terms and market liquidity together[2][3][4].

<figure>
  <svg role="img" aria-labelledby="mkt-042-en-fig5-title mkt-042-en-fig5-desc" viewBox="0 0 460 300" width="100%">
    <title id="mkt-042-en-fig5-title">Sensitivity to parameter changes</title>
    <desc id="mkt-042-en-fig5-desc">Four teaching scenarios for 2/20 fees and net returns: base 100, higher haircut, higher cost and longer lag reduce the result to 74, 88 and 61. Numbers are teaching assumptions, not measurements.</desc>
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
  <svg role="img" aria-labelledby="mkt-042-en-fig6-title mkt-042-en-fig6-desc" viewBox="0 0 460 300" width="100%">
    <title id="mkt-042-en-fig6-title">Usability matrix for the conclusion</title>
    <desc id="mkt-042-en-fig6-desc">Four boundary conditions: Use monthly net worth volatility to judge private …; Attribute high-fee returns to manager skill, witho…; Ignore side pockets and gates: During a crisis, in…. Extrapolate only when most hold; otherwise downgrade to scenario analysis.</desc>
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

<!-- flagship-topup-2026-11-25 -->
## Evidence grades: who can check this claim

For "2/20 fees and net returns", the source can usually support what it is, who publishes it and how it is measured. It cannot automatically support "the same happens in another market". Pull out the third-layer sentences and the reader can see where the risk sits.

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

- Relationship to **MKT-022 Private Equity, Private Credit and Hedge Funds**:The parent article gives the module's overall frame; this article isolates “how fees and liquidity terms change net returns and exit ability” and turns it into a worked example and explicit conditions.
- Relationship to **MKT-021 Real Estate and REITs**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “how fees and liquidity terms change net returns and exit ability”.
- Relationship to **MKT-019 Options: Rights, Obligations and Payoffs**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “how fees and liquidity terms change net returns and exit ability”.

## Exercises

1. Fee question: gross return 10%, management fee 2%, performance fee 20%. What is net return?
2. Liquidity question: a fund has a one-year lock-up and quarterly redemption windows. What may an investor face if cash is needed urgently?
3. Conditions question: list three risk conditions for private and hedge funds and explain how each affects net return.
4. Fee question: gross return 5%, management fee 2%, performance fee 20%. What is net return, and what share of gross do fees take?
5. High-water question: the fund gains 20% then loses 10%. Why might no performance fee be clawed back in year two?
6. **Convention stress test.** Replace "2/20 fees and net returns" with another source's definition, list two differences and say whether the conclusion still holds.
7. **Counterfactual.** If Lock-ups, side pockets and gates moved in the opposite direction, which intermediate quantity changes first and what happens to the conclusion?
8. In "Private Funds and Hedge Funds: Fees, Lock-ups and Liquidity": **Data check.** Take one number, find its denominator and base period; if the source omits them, say how you would handle the gap.
9. In "Private Funds and Hedge Funds: Fees, Lock-ups and Liquidity": **Writing exercise.** Explain the conclusion to a non-specialist in three sentences, with one condition and one counterexample.
10. **Review checklist.** Design a three-item review checklist for this article: one item checks a date or unit, one checks whether the source on "2/20 fees and net returns" really supports the sentence, and one checks whether a counterfactual is falsifiable.
11. **Counterfactual arithmetic.** Choose one key parameter in "Private Funds and Hedge Funds: Fees, Lock-ups and Liquidity", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
12. **Source check (advanced).** In "Private Funds and Hedge Funds: Fees, Lock-ups and Liquidity", which claim does registered core source [1] ("Investor Bulletin: Hedge Funds") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Relationship to MKT-022 Private Equity, Private Credit and Hedge Funds:The parent article gives the module's overall frame; this article isolates “how fees and liquidity terms change net returns and exit ability” and tu…. Using the core concepts of "Private Funds and Hedge Funds: Fees, Lock-ups and Liquidity", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**12.** Reference answer: source [1] is U.S. Securities and Exchange Commission, "Investor Bulletin: Hedge Funds" (https://www.sec.gov/files/ib_hedgefunds.pdf, accessed 2026-11-24), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Relationship to MKT-022 Private Equity, Private Credit and Hedge Funds:The parent article gives the module's overall frame; this article isolates “how fees and liquidity terms change net returns and exit ability” and turns it into a worked…. In light of the article's core idea: Private funds and hedge funds sell not a stock but a strategy, a fee schedule and a liquidity arrangement.  Also state the boundary or counterexample: Private funds and hedge funds sell not a stock but a strategy, a fee schedule and a liquidity arrangement.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-MKT-042-01"></div>

<div data-photo="PH-MKT-042-02"></div>

<div data-photo="PH-MKT-042-03"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | Used to check the public concept, institutional or historical background for “private funds and hedge funds”; numerical examples are teaching assumptions, not statistics. |
| [2] U.S. Securities and Exchange Commission | Used to check the public concept, institutional or historical background for “private funds and hedge funds”; numerical examples are teaching assumptions, not statistics. |
| [3] Bank for International Settlements | Used to check the public concept, institutional or historical background for “private funds and hedge funds”; numerical examples are teaching assumptions, not statistics. |
| [4] International Organization of Securities Commissions | Used to check the public framework for liquidity risk management, redemption pressure and liquidity tools in collective investment schemes; fee and term numbers here are teaching assumptions. |
| [5] FINRA | Background check for "2/20 fees and net returns"; the article cites only the definition, institution or data entry point, with exact numbers left to the original. |
| [6] CFTC | Background check for "2/20 fees and net returns"; the article cites only the definition, institution or data entry point, with exact numbers left to the original. |
| [7] World Bank | The World Bank Open Data indicator “School enrollment, secondary, private (% of total secondary)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Domestic private health expenditure (% of current health expenditure)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Domestic private health expenditure per capita (current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Domestic private health expenditure per capita, PPP (current international $)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. U.S. Securities and Exchange Commission, Office of Investor Education and Advocacy, *Investor Bulletin: Hedge Funds*, U.S. Securities and Exchange Commission. https://www.sec.gov/files/ib_hedgefunds.pdf
2. U.S. Securities and Exchange Commission, *Fact Sheet: Private Fund Adviser Reforms: Final Rules*, U.S. Securities and Exchange Commission. https://www.sec.gov/files/ia-6383-fact-sheet.pdf
3. Bank for International Settlements, *The global drivers of private credit (BIS Quarterly Review, March 2025)*, Bank for International Settlements. https://www.bis.org/publ/qtrpdf/r_qt2503b.htm
4. International Organization of Securities Commissions (IOSCO), *Recommendations for Liquidity Risk Management for Collective Investment Schemes: Final Report*, International Organization of Securities Commissions. https://www.iosco.org/library/pubdocs/pdf/IOSCOPD590.pdf
5. FINRA. *Asset Allocation and Diversification*. FINRA. <https://www.finra.org/investors/investing/investing-basics/asset-allocation-diversification> (accessed 2026-11-25)
6. U.S. Commodity Futures Trading Commission. *Basics of Futures Trading*. CFTC. <https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/FuturesMarketBasics/index.htm> (accessed 2026-11-25)
7. World Bank. *School enrollment, secondary, private (% of total secondary) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.SEC.PRIV.ZS> (accessed 2026-12-19)
8. World Bank. *Domestic private health expenditure (% of current health expenditure) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.XPD.PVTD.CH.ZS> (accessed 2026-12-19)
9. World Bank. *Domestic private health expenditure per capita (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.XPD.PVTD.PC.CD> (accessed 2026-12-19)
10. World Bank. *Domestic private health expenditure per capita, PPP (current international $) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.XPD.PVTD.PP.CD> (accessed 2026-12-19)
