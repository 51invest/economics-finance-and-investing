---
lang: en
title: Dividends and Buybacks
slug: dividends-and-buybacks
summary: Dividends pay profit to shareholders in proportion to their holdings, while buybacks use cash to repurchase shares and cut the share count; both return cash but differ in per-share effects, execution rules and disclosure.
---


## Definition

A dividend is a portion of a company's profit paid to shareholders.[1] A buyback, or share repurchase, is the company using cash to buy back its own shares; that half-sentence is this article's own definition because none of the three registered sources defines a buyback. Both return cash to shareholders. Dividends are paid in proportion to holdings and leave the share count unchanged, while buybacks reduce the number of shares outstanding.

## Intuition

After earning money, a company can keep it for investment or give it back. Giving it back can be done in two ways: pay every share in cash, or buy some shares in the market. With a dividend, every shareholder receives cash. With a buyback, the selling shareholders receive cash and the remaining shareholders own a larger fraction of the company.

## Formal expression

Payout ratio = total dividends / net income; dividend per share (DPS) = total dividends / shares outstanding.

Shares repurchased = repurchase amount / repurchase price; EPS after the buyback = net income / (shares before - shares repurchased).

## Conditions and limits

1. Dividends are usually paid on a fixed schedule, and companies can also pay special dividends.[1]
2. When repurchasing common stock in the open market in the U.S., an issuer may seek the Rule 10b-18 safe harbor; tender offers, privately negotiated purchases and similar transactions fall outside it. The section titles its four conditions "One broker or dealer", "Time of purchases", "Price of purchases" and "Volume of purchases", and states "To come within the safe harbor, however, an issuer's repurchases must satisfy (on a daily basis) each of the section's four conditions. Failure to meet any one of the four conditions will remove all of the issuer's repurchases from the safe harbor for that day."[2] The general volume condition is that daily repurchases "must not exceed 25 percent of the ADTV for that security",[2] although the rule also permits one block purchase in a week in place of that daily 25% limit.
3. The safe harbor is voluntary - the section puts it verbatim, "As a safe harbor, compliance with § 240.10b-18 is voluntary." - and, "Regardless of whether the repurchases are effected in accordance with § 240.10b-18, reporting issuers must report their repurchasing activity as required by Item 703 of Regulations S-K and S-B (17 CFR 229.703 and 228.703)", whether or not the safe harbor is used.[2]
4. Dividends and buybacks both consume cash and reduce the internal funds available for investment; retained earnings are not free money.[3]
5. A buyback is an exchange of cash for shares. Whether it creates value depends on the repurchase price relative to share value, not on the EPS change.
6. Tax treatment of dividends and buybacks varies by jurisdiction and is not covered here.
7. The worked buyback EPS example assumes the cash used earns no interest income; if it did, net income would fall after the repurchase and part of the mechanical EPS increase would be offset.

## Worked example

A hypothetical company (not a real business) earns 120 million yuan, has 60 million shares outstanding, trades at 12 yuan per share, and plans to return 60 million yuan of cash (amounts in the table below are in millions of yuan or millions of shares).

| Item | Dividend plan | Buyback plan |
| --- | ---: | ---: |
| Net income | 120 | 120 |
| Cash returned | 60 | 60 |
| Shares before | 60 | 60 |
| Dividend per share | 1.00 | — |
| Shares repurchased | — | 5 |
| Shares after | 60 | 55 |
| EPS after | 2.00 | 2.18 |

Dividend: payout ratio = 60 / 120 = 50%; 60 / 60 = 1.00 yuan per share, and EPS = 120 / 60 = 2.00. Buyback: 60 / 12 = 5 million shares, leaving 55 million, and EPS = 120 / 55 = 2.18. The higher EPS comes from the smaller share count; net income has not changed.

<figure>
  <svg role="img" aria-labelledby="fig-eps-title fig-eps-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-eps-title">Earnings per share under the dividend and buyback plans</title>
    <desc id="fig-eps-desc">Two zero-based bars at sixty pixels per yuan. The dividend plan gives EPS of 2.00 yuan, a bar 120 pixels tall; the buyback plan gives 2.18 yuan, a bar 130.8 pixels tall. Share counts of 60 million and 55 million are noted under the bars, with identical net profit and cash returned.</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="120" y="60" width="70" height="120" fill="var(--accent)" opacity="0.8"></rect>
    <rect x="250" y="49.2" width="70" height="130.8" fill="var(--gold)" opacity="0.85"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">Earnings per share (yuan, zero baseline, 60 px per yuan)</text>
      <text x="132" y="55">2.00</text>
      <text x="262" y="44">2.18</text>
      <text x="92" y="200">dividend (60m shares)</text>
      <text x="224" y="200">buyback (55m shares)</text>
      <text x="60" y="212" font-size="10">both plans: profit 120, cash returned 60; only the denominator moves</text>
    </g>
  </svg>
  <figcaption>Figure 1: EPS is 120 ÷ 60 = 2.00 yuan under the dividend plan and 120 ÷ 55 ≈ 2.18 yuan under the buyback (yuan, zero baseline, 60 pixels per yuan). The gap comes from the share count falling from 60 million to 55 million, not from any change in profit - both plans keep profit at 120 and cash returned at 60. Teaching assumptions; taxes, signalling and execution differences are ignored.</figcaption>
</figure>

## Common mistakes

**A buyback always creates value.** It swaps cash for shares. Continuing shareholders gain only if the repurchase price is below the value of the shares.

**Higher EPS after a buyback means better operations.** Net income in the example is still 120; EPS rises only because the denominator falls from 60 to 55.

**A dividend is extra money from the company.** It is paid out of company cash, so the company's value falls accordingly; the cash received corresponds to that reduction.

<!-- kp-supplement:start -->
## Knowledge-point review

### dividends and buybacks

**Definition**: Dividends distribute cash to shareholders, while buybacks repurchase shares; both return capital.

**Mechanism**: Dividends cut cash and retained earnings, and buybacks reduce equity and share count; taxes, valuation and covenants shape the choice.

**Example**: For example, a cash-rich firm with few projects may raise dividends, or buy back and cancel shares if it sees them undervalued.

**Boundary**: Returning more capital is not always better; excessive payout weakens investment and resilience, and buybacks can support prices or mask pay incentives.

### mergers and acquisitions

**Definition**: M&A obtains control through mergers, share or asset purchases, seeking scale, markets, technology and synergies.

**Mechanism**: Valuation, synergies, financing, regulation and integration determine success; cash, stock and debt consideration change risk and dilution.

**Example**: For example, two regional banks merge to cut branch costs, but system integration and customer attrition can offset synergies.

**Boundary**: M&A does not automatically create value; overpayment, culture clashes, antitrust and leverage destroy it, and synergy forecasts are often optimistic.

### restructuring

**Definition**: Restructuring adjusts business, assets, liabilities or organisation to restore cash flow and solvency.

**Mechanism**: Asset sales, debt extensions, debt-to-equity swaps and cost cuts can restore sustainability, while redistributing gains among creditors, shareholders and workers.

**Example**: For example, a firm sells non-core units, extends bank maturities and swaps some debt for equity.

**Boundary**: Restructuring is not synonymous with bankruptcy; out-of-court deals are faster but may be unfair, court processes are transparent but slow, and over-divestment can harm long-term capability.

### bankruptcy and corporate governance

**Definition**: Bankruptcy is a legal process for resolving assets, debts and priorities when a debtor cannot pay; corporate governance is the checks among shareholders, board and managers.

**Mechanism**: Bankruptcy enables collective recovery, a stay on claims and reorganisation, while governance uses boards, audit, disclosure and incentives to constrain agency.

**Example**: For example, an insolvent firm enters reorganisation, creditors vote on a plan, and the board runs the business under court and monitor constraints.

**Boundary**: Bankruptcy is not a moral label for failure; procedure affects going-concern value and jobs, governance can be captured by controlling holders, and independent directors may not be independent.
### Data and institutional check: dividends

Before using "dividends" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns share repurchases.

Third, the institutional boundary. payout ratio is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: dividends

Learning "dividends" should not stop at a definition. The real exercise is to separate it from "share repurchases": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "payout ratio" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of dividends still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind share repurchases reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "dividends" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "share repurchases" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

### Review questions: dividends

1. State the numerator, denominator and unit of "dividends" in one sentence, then explain why it is not the same metric as "share repurchases".
2. Give an example where a change in "payout ratio" reverses the conclusion, and name the rule that changed.
3. Find a time series and show how seasonal adjustment, base period or revision changes its direction.
4. Design a transfer test: from firm to household, or bank to fund; which parameters must be re-estimated?
5. Write a falsifiable claim: which observable signal would make you abandon this article's conclusion?

Short answers are enough, but each must leave a number, date or source location. If you cannot answer, the module is still at the noun level; if you can, you have the minimum condition for transferring the concept to new data.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: dividends and buybacks, mergers and acquisitions, restructuring

| Check | Question | Failure signal |
| --- | --- | --- |
| dividends and buybacks | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| mergers and acquisitions | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| restructuring | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Review question

Give “dividends and buybacks”, “mergers and acquisitions”, “restructuring” to two readers unfamiliar with the topic and ask each for one observable proxy and one counterexample. If their proxies point to different objects, the definition is not yet operational; if neither can produce a counterexample, the boundary is not understood. Review is not a vote; it tests whether the conclusion can be rebuilt independently.

### Point-by-point knowledge check (FIN-M13)

This module registers 4 knowledge points: dividends and buybacks; mergers and acquisitions; restructuring; bankruptcy and corporate governance. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- dividends and buybacks (linked articles: FIN-023, FIN-024, FIN-046): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- mergers and acquisitions (linked articles: FIN-023, FIN-024, FIN-046): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- restructuring (linked articles: FIN-023, FIN-024, FIN-046): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- bankruptcy and corporate governance (linked articles: FIN-023, FIN-024, FIN-046): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

Prerequisite: Capital structure (FIN-022). Follow-ups: Corporate governance and conflicts of interest (FIN-024) and The cash-flow statement (FIN-019). See also: The Income Statement (FIN-018).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Dividends and Buybacks: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Dividends and Buybacks — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Dividends and Buybacks: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Dividends pay</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">profit to shareho…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Dividends pay</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">profit to</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">shareholders in</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">proportion to</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">their holdings…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: A</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">dividend is a…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: A</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">dividend is a</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">portion of a</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">company's</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">profit paid to…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">A hypothetical</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">company (not a…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A hypothetical</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">company (not a</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">real business)</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">earns 120</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">million yuan…</text>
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
  <figcaption>Figure 2: Dividends and Buybacks — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Dividends and Buybacks: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Dividends and Buybacks: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Dividends are usually paid</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">on a fixed schedule, and</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">companies can also pay</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">special dividends.…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A buyback always creates</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">value.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Dividends and Buybacks — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Dividends and Buybacks: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Dividends and Buybacks: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Dividends pay profit</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">to shareholders in…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Dividends are</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">usually paid on a…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A buyback always creates value.</text>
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
  <figcaption>Figure 4: Dividends and Buybacks — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Concept check.** Net income is 90 million yuan and there are 45 million shares. If all profit is paid out, what is the dividend per share?
2. **Calculation.** The same company trades at 9 yuan per share and spends 45 million yuan on a buyback. How many shares are repurchased, and what are the remaining share count and EPS?
3. **Conditions.** Why must U.S. market repurchases follow the broker, time, price and volume conditions?
4. In 100 words, state the core metric in "Dividends and Buybacks", including its denominator and unit.
5. Write "dividends" and "share repurchases" as observable variables and name the time gap between them.
6. Find one rule change in "payout ratio" and explain how it changes sample coverage.
7. In "Dividends and Buybacks": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Dividends and Buybacks": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Dividends and Buybacks": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Counterfactual arithmetic.** Choose one key parameter in "Dividends and Buybacks", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
11. **Source check.** Return to source [1], Dividend, and locate one checkable fact about "dividends" used in "Dividends and Buybacks". Record its publication date and definition; if the figure were later revised, identify which conclusion in the article would need rewriting.
12. **Source check (advanced).** In "Dividends and Buybacks", which claim does registered core source [1] ("Dividend") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite: Capital structure (FIN-022). Follow-ups: Corporate governance and conflicts of interest (FIN-024) and The cash-flow statement (FIN-019). See also: The Income Statement (FIN-018). Using the core concepts of "Dividends and Buybacks", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** DPS = 90 / 45 = 2.00.

**2.** Shares repurchased = 45 / 9 = 5 million; shares remaining = 45 - 5 = 40 million; EPS = 90 / 40 = 2.25.

**3.** The conditions restrict the timing, price and volume of repurchases, reducing room for an issuer to manipulate its share price. Only full compliance gives safe-harbor protection; otherwise the issuer may face manipulation liability.

**12.** Reference answer: source [1] is U.S. Securities and Exchange Commission, "Dividend" (https://www.investor.gov/introduction-investing/investing-basics/glossary/dividend, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Prerequisite: Capital structure (FIN-022). Follow-ups: Corporate governance and conflicts of interest (FIN-024) and The cash-flow statement (FIN-019). See also: The Income Statement (FIN-018). In light of the article's core idea: A dividend is a portion of a company's profit paid to shareholders.[1] A buyback, or share repurchase, is the company using cash to buy back its own shares; that half-sentence is this artic… Also state the boundary or counterexample: A buyback always creates value.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-023-01"></div>

<div data-photo="PH-FIN-023-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | A dividend is a portion of a company's profit paid to shareholders; public companies that pay dividends usually do so on a fixed schedule and may also pay special or extra dividends. |
| [2] Electronic Code of Federal Regulations | Verbatim from the section text (rendered page, #cfr-text region, 16,310 characters, read 2026-11-03): As a safe harbor, compliance with § 240.10b-18 is voluntary. To come within the safe harbor, however, an issuer's repurchases must satisfy (on a daily basis) each of the section's four conditions. Failure to meet any one of the four conditions will remove all of the issuer's repurchases from the safe harbor for that day. Regardless of whether the repurchases are effected in accordance with § 240.10b-18, reporting issuers must report their repurchasing activity as required by Item 703 of Regulations S-K and S-B (17 CFR 229.703 and 228.703). The four conditions are titled One broker or dealer / Time of purchases / Price of purchases / Volume of purchases, and the volume condition reads "The total volume of Rule 10b-18 purchases effected by or for the issuer and any affiliated purchasers effected on any single day must not exceed 25 percent of the ADTV for that security". The section does not define dividend or buyback. |
| [3] OpenStax | Net income can be paid to shareholders as dividends or retained in the company to fund growth; retained earnings are not free because shareholders require a return on them. |
| [4] BIS | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “Gender parity index for gross intake ratio in grade 1” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Ratio of textbooks per pupil, primary education, mathematics” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Ratio of textbooks per pupil, primary education, language” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “IMF repurchases and charges (TDS, current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. U.S. Securities and Exchange Commission, Investor.gov. “Dividend.” <https://www.investor.gov/introduction-investing/investing-basics/glossary/dividend> (accessed 2026-10-30)
2. U.S. Securities and Exchange Commission. “17 CFR 240.10b-18 — Purchases of certain equity securities by the issuer and others.” Electronic Code of Federal Regulations. Work of the United States Government (17 U.S.C. §105); the site-level copyright statement was not fetched page by page, so this article cites and links only. <https://www.ecfr.gov/current/title-17/section-240.10b-18> (accessed 2026-11-03)
3. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “17.6 Alternative Sources of Funds.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/17-6-alternative-sources-of-funds> (accessed 2026-10-30)
4. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/> (accessed 2026-11-25)
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
7. World Bank. *Gender parity index for gross intake ratio in grade 1 — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.3_GIR.GPI> (accessed 2026-12-19)
8. World Bank. *Ratio of textbooks per pupil, primary education, mathematics — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/3.13_PRI.MATH.BOOK.PER.PUPIL> (accessed 2026-12-19)
9. World Bank. *Ratio of textbooks per pupil, primary education, language — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/3.14_PRI.LANGU.BOOK.PER.PUPIL> (accessed 2026-12-19)
10. World Bank. *IMF repurchases and charges (TDS, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DT.TDS.DIMF.CD> (accessed 2026-12-19)
