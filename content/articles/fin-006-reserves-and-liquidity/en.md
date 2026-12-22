---
lang: en
title: Reserves and Liquidity
slug: reserves-and-liquidity
summary: >-
  Reserves are balances that banks hold at the central bank, while liquidity is
  a bank's ability to pay on time without unacceptable losses; reserves are only
  one layer of liquidity, and reserve requirements are no substitute for
  liquidity regulation.
---

## Definition

Reserves usually mean the balances that banks hold at the central bank, used for interbank payments and reserve requirements. For compliance purposes the Board's Regulation D provides that reserve requirements must be satisfied by holding vault cash and, if vault cash is insufficient, by maintaining a balance at a Federal Reserve Bank [1]; elsewhere in this article "reserves" means those balances, and whether vault cash counts depends on the rule being cited. Liquidity is a bank's ability to pay maturing obligations and meet withdrawals on time without incurring unacceptable losses.

## Intuition

All amounts in this article are in units of RMB 100 million. A bank holding 12 of reserves can still fail to cover 30 of deposit outflows. Reserves are the first buffer, but securities must be sold at a discount, loans are hard to sell quickly, and wholesale funding may not roll over. Liquidity is the match between all available funds and outflows as they fall due.

## Formal expression

Table 1: Simplified bank balance sheet (units: RMB 100 million, teaching assumptions)

| Assets | Amount | Liabilities and equity | Amount |
| --- | ---: | --- | ---: |
| Reserves | 12 | Deposits | 90 |
| Securities | 30 | Wholesale funding | 10 |
| Loans | 66 | **Total liabilities** | **100** |
|  |  | **Equity** | **8** |
| **Total assets** | **108** | **Total liabilities and equity** | **108** |

The Basel framework uses two ratios to measure liquidity:

<div class="formula" role="math" aria-label="Liquidity coverage ratio equals high-quality liquid assets HQLA divided by thirty-day net cash outflows">Liquidity coverage ratio = high-quality liquid assets (HQLA) ÷ 30-day net cash outflows ≥ 100%</div>

<div class="formula" role="math" aria-label="Net stable funding ratio equals available stable funding divided by required stable funding">Net stable funding ratio = available stable funding ÷ required stable funding ≥ 100%</div>

The first requires enough unencumbered high-quality liquid assets to cover net cash outflows in a 30-day stress scenario[2]; the second requires a stable funding profile over a one-year horizon relative to assets and off-balance-sheet activities[3]. Jurisdictions set the detailed scope.

## Conditions and limits

1. **One bank versus the system.** Interbank reserve payments only shift balances and leave the system total unchanged; that total is a Federal Reserve liability and moves with the central bank's own balance-sheet operations and the public's currency holdings. This article does not claim the list is exhaustive: transactions between the central bank and sectors outside the banking system, such as movements of government deposits, also change the total, and that addition is this article's own framing rather than a claim supported sentence by sentence by the registered sources.
2. **Reserve requirements are not liquidity requirements.** The Federal Reserve's reserve requirement ratios are now zero, but the three liability types reached zero at different dates: net transaction accounts from March 26, 2020, and nonpersonal time deposits and Eurocurrency liabilities from December 27, 1990[1]; zero does not mean no liquidity need.
3. **The LCR is a stress metric.** Haircuts, outflow rates and funding assumptions are set by rules, not forecasts; check the basis across jurisdictions.
4. **Central bank liquidity is not solvency.** Lending against collateral is limited by haircuts, quotas and stigma; an insolvent bank needs capital.
5. **Foreign currency liquidity is separate.** Foreign liabilities need foreign assets or swap lines; domestic liquidity cannot cover a currency mismatch.

## Example and calculation

Using Table 1 (teaching assumptions), deposits fall by 30 and wholesale funding of 10 is not renewed, so net cash outflows total `30 + 10 = 40` over 30 days. Reserves are usable in full and provide 12; securities realize `30 × (1 - 40%) = 18` after a 40% haircut, so the high-quality assets available total `12 + 18 = 30`. The LCR is `30 ÷ 40 = 75%`, a shortfall of `40 - 30 = 10`. The bank must add 10 of high-quality assets or cut outflows to 30 to reach 100%; selling loans may realize a discount and erode equity.

## Figure

Table 2: Sources and uses of funds in a 30-day stress (units: RMB 100 million, teaching assumptions)

| Uses | Amount | Sources | Amount |
| --- | ---: | --- | ---: |
| Deposit outflow | 30 | Reserves | 12 |
| Wholesale funding not renewed | 10 | Securities sold (40% haircut) | 18 |
|  |  | **Shortfall** | **10** |
| **Total** | **40** | **Total** | **40** |

Table 2 turns stocks into flows: reserves cover 12, securities 18, and the remaining 10 must come from new funding, asset sales or central bank facilities. The numbers are assumptions.

<figure>
  <svg role="img" aria-labelledby="fig-liq-title fig-liq-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-liq-title">Cash uses stacked against available funding sources</title>
    <desc id="fig-liq-desc">Two zero-based stacked bars at three pixels per unit. The left bar is uses of funds: deposit outflow 30 (90 pixels) plus non-rollover of wholesale funding 10 (30 pixels), totalling 40. The right bar is available sources: reserves 12 (36 pixels) plus securities sold at a discount worth 18 (54 pixels) plus a gap of 10 shown in gold (30 pixels), also totalling 40.</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="110" y="90" width="70" height="90" fill="var(--accent)" opacity="0.8"></rect>
    <rect x="110" y="60" width="70" height="30" fill="var(--accent)" opacity="0.5"></rect>
    <rect x="250" y="144" width="70" height="36" fill="var(--accent)" opacity="0.8"></rect>
    <rect x="250" y="90" width="70" height="54" fill="var(--accent)" opacity="0.5"></rect>
    <rect x="250" y="60" width="70" height="30" fill="var(--gold)"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">Amount (same unit as the table, zero baseline, 3 px per unit)</text>
      <text x="116" y="82">no rollover 10</text>
      <text x="116" y="136">deposit outflow 30</text>
      <text x="330" y="82">gap 10</text>
      <text x="330" y="122">securities 18</text>
      <text x="330" y="166">reserves 12</text>
      <text x="100" y="200">uses total 40</text>
      <text x="238" y="200">sources 30 + gap 10</text>
    </g>
  </svg>
  <figcaption>Figure 1: in the stress scenario, uses of funds (deposit outflow 30 plus non-rollover 10 = 40) exceed available sources (reserves 12 plus discounted securities 18 = 30) by a gap of 10; the bars are equal height only because the gap is added to the right-hand total. Three pixels per unit on a zero baseline, so segment heights match the table exactly; amounts are teaching assumptions.</figcaption>
</figure>

## Common mistakes

- **Large reserves mean no liquidity risk.** Reserves cover only part of outflows; a funding stop and fire-sale discounts can exhaust the buffer.
- **A zero reserve ratio means no reserves are needed.** Payments still require balances, and liquidity rules remain.
- **Liquidity equals capital.** Capital absorbs losses; liquidity meets payment timing. They are not substitutes.
- **The central bank can supply unlimited liquidity.** Lending requires eligible collateral and does not fix insolvency.

## Reading checklist

A final check is the difference between a ratio and a return. A high current ratio can hide slow inventory and weak receivables; a low ratio can reflect efficient working capital. Decompose liquidity into cash, receivables and inventory quality before drawing a conclusion.

## Further check

Before applying “Reserves and Liquidity”, test the weakest link between “reserves” and “liquidity”. Write down the observable proxy, the direction of the causal link and the condition under which the link reverses. Then ask whether the data are measured at the same frequency and definition as the decision, and whether a cost or lag sits between the signal and the outcome. If the chain cannot be stated without hand-waving, the result is a description, not a usable claim. Run one counterexample and one stress case before extending the conclusion to another market, period or population.


### Decision sheet: reserves, liquidity and liquidity coverage ratio on one table

This reconciliation sheet does not start with “worth it” or “not worth it”. Ask when the cash flows occur, who bears which risk, and whether “reserves” and “liquidity” share the same scope. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion.

The first line is reserves: nominal or real, before or after tax, annualised or period value? Is the denominator principal, assets or income? “Large reserves mean no liquidity risk.” often comes from mixing two denominators. Write the interest basis, the fee convention and the start date before comparing yields.

The second line is the transmission from liquidity to liquidity coverage ratio: fees, tenor, liquidity or credit conditions change one cash flow first, then the result. Order the statement by date, not by percentage; cash arriving today and cash arriving in two days can be two different trades.

FIN-006: The third line is the worked example: copy the dates, amounts, interest basis and fee convention into one cash-flow table and recompute, then change one parameter to see whether the terminal value flips. If a cent is missing, find the date it belongs to; if the fee is charged on the gross balance rather than deducted from the net rate, the terminal value will be lower still.

FIN-006: The fourth line is the refutation: if the fee is charged on assets, the tenor is shortened, the credit spread widens or the liquidity discount grows, does the conclusion reverse? The switch point is the product boundary, not a slogan about the long run.

FIN-006: Put taxes and rights back in. Tax changes the ranking, fees change the terminal value, and early redemption, penalties and guarantees change executability. On one statement, nominal yield, after-tax yield and redemption value must be separate lines.

FIN-006: If only one line can survive, keep the date and amount of the liquidity coverage ratio cash flow: when it comes in, when it goes out, and who bears the loss first. Compress the rest, but not this line; it decides whether the trade can actually be executed.

FIN-006: This sheet is not a one-off exercise. Whenever a new number appears, return to the reserves or liquidity coverage ratio cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

FIN-006: When archiving the sheet for “Reserves and Liquidity”, write the reserves and liquidity coverage ratio headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

FIN-006: How to use the source: see the full citation at the end of the article. It supports the product definition or calculation convention, not a return promise. Cite author, title, year and access date in full, and do not treat an example number as a market quote.

## Boundary case: The same reserves can leave very different liquidity gaps

Over 30 days, deposits outflow 3 billion yuan and 1 billion yuan of interbank funding is not renewed, for a net outflow of 4 billion. Reserves are 1.2 billion; 3 billion of securities can be converted at a 40% haircut into 1.8 billion, so high-quality liquid assets total 3 billion. The LCR is 75%, leaving a 1 billion gap. If the haircut rises to 60%, only 1.2 billion can be raised, HQLA falls to 2.4 billion, the LCR falls to 60% and the gap widens to 1.6 billion. If outflows are reduced to 2.5 billion, the LCR is 120% and the same portfolio passes.

The conclusion reverses when outflow maturity lengthens: if the 3 billion of deposits matures in 90 days, the 30-day net outflow is only 1 billion and the LCR improves sharply. The boundary is that reserves are a stock, while liquidity is a cash-flow match under stress. Judging liquidity safety by the statutory reserve ratio misses haircuts, maturity and funding concentration.

All numbers are teaching assumptions, not bank statements.

## Related

- Prerequisite: Bank balance sheets (FIN-003); Central bank balance sheets (FIN-005).
- Follow-up: Payment, clearing and settlement (FIN-007).
- Related: Deposits, lending and credit creation (FIN-004); Cash and Money-Market Instruments (MKT-002).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Reserves and Liquidity: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Reserves and Liquidity — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reserves and Liquidity: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reserves are</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">balances that…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reserves are</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">balances that</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">banks hold at</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the central</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">bank, while…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reserves usually…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reserves usually</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> mean the</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">balances that</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">banks hold at…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Example and calculation</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Using Table 1</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">(teaching assumpt…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Using Table 1</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">(teaching</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">assumptions),</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">deposits fall</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">by 30 and…</text>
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
  <figcaption>Figure 2: Reserves and Liquidity — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Reserves and Liquidity: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reserves and Liquidity: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">One bank versus the system.</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Large reserves mean no</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">liquidity risk.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Reserves and Liquidity — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Reserves and Liquidity: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reserves and Liquidity: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reserves are</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">balances that banks…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">One bank versus the</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">system.…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Large reserves mean no</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">liquidity risk.…</text>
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
  <figcaption>Figure 4: Reserves and Liquidity — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Concept check.** Which is a liquidity requirement, not a capital requirement? A. Common Equity Tier 1; B. Liquidity coverage ratio; C. Leverage ratio; D. Large exposure limit.
2. **Calculation.** HQLA are 48 and 30-day net cash outflows are 60 (RMB 100 million). What is the LCR, and how much more HQLA is needed to reach 100%?
3. **Conditions.** A bank faces a zero reserve requirement and holds large reserves. Can it still suffer a liquidity crisis?
4. In 100 words, state the core metric in "Reserves and Liquidity", including its denominator and unit.
5. Write "reserves" and "liquidity" as observable variables and name the time gap between them.
6. Find one rule change in "liquidity coverage ratio" and explain how it changes sample coverage.
7. In "Reserves and Liquidity": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Reserves and Liquidity": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Reserves and Liquidity": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "reserves".
11. **Review checklist.** Design a three-item review checklist for this article: one item checks a date or unit, one checks whether the source on "reserves" really supports the sentence, and one checks whether a counterfactual is falsifiable.
12. **Source check (advanced).** In "Reserves and Liquidity", which claim does registered core source [1] ("Reserve Requirements") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite: Bank balance sheets (FIN-003); Central bank balance sheets (FIN-005). Using the core concepts of "Reserves and Liquidity", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** B. The other three are capital or exposure constraints.

**2.** `48 ÷ 60 = 80%`, a shortfall of `60 - 48 = 12`; adding 12 of HQLA reaches 100%.

**3.** Yes. The reserve ratio only sets a legal requirement; concentrated withdrawals, a funding stop and asset discounts can still cause a crisis.

**12.** Reference answer: source [1] is Board of Governors of the Federal Reserve System, "Reserve Requirements" (https://www.federalreserve.gov/monetarypolicy/reservereq.htm, accessed 2026-11-04), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Prerequisite: Bank balance sheets (FIN-003); Central bank balance sheets (FIN-005). In light of the article's core idea: Reserves usually mean the balances that banks hold at the central bank, used for interbank payments and reserve requirements.  Also state the boundary or counterexample: Large reserves mean no liquidity risk.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-006-01"></div>

<div data-photo="PH-FIN-006-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Board of Governors of the Federal Reserve System | The Federal Reserve sets reserve requirements on transaction accounts, nonpersonal time deposits and Eurocurrency liabilities; net transaction accounts have been zero since March 26, 2020, while nonpersonal time deposits and Eurocurrency liabilities have been zero since December 27, 1990. Verbatim record: vault cash and a Federal Reserve balance may satisfy requirements; the three liability types are transaction accounts, nonpersonal time deposits and Eurocurrency liabilities; the table rows are 0/2020-03-26, 0/1990-12-27 and 0/1990-12-27. |
| [2] Bank for International Settlements | The liquidity coverage ratio requires banks to hold an adequate stock of unencumbered high-quality liquid assets to meet net cash outflows in a 30-day stress scenario and promotes short-term liquidity resilience. |
| [3] Bank for International Settlements | The net stable funding ratio requires banks to maintain a stable funding profile in relation to their assets and off-balance-sheet activities over a one-year horizon. |
| [4] SEC | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Broad money to total reserves ratio” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Coverage: Mobile Phone” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Coverage: Electricity” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Coverage: Finished Primary School” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Coverage: Internet” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Coverage of social safety net programs in richest quintile (% of population)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Board of Governors of the Federal Reserve System. "Reserve Requirements." U.S. Government work (public domain), 17 U.S.C. §105. <https://www.federalreserve.gov/monetarypolicy/reservereq.htm> (accessed 2026-10-30)
2. Basel Committee on Banking Supervision. "Basel III: The Liquidity Coverage Ratio and liquidity risk monitoring tools." Bank for International Settlements, 2013. BIS terms: non-commercial download, display and redistribution allowed with attribution. <https://www.bis.org/publ/bcbs238.htm> (accessed 2026-10-30)
3. Basel Committee on Banking Supervision. "Basel III: the net stable funding ratio." Bank for International Settlements, 2014. BIS terms: non-commercial download, display and redistribution allowed with attribution. <https://www.bis.org/bcbs/publ/d295.htm> (accessed 2026-10-30)
4. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.sec.gov/> (accessed 2026-11-25)
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
7. World Bank. *Broad money to total reserves ratio — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FM.LBL.BMNY.IR.ZS> (accessed 2026-12-19)
8. World Bank. *Coverage: Mobile Phone — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Cel> (accessed 2026-12-19)
9. World Bank. *Coverage: Electricity — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Ele> (accessed 2026-12-19)
10. World Bank. *Coverage: Finished Primary School — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.FPS> (accessed 2026-12-19)
11. World Bank. *Coverage: Internet — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Int> (accessed 2026-12-19)
12. World Bank. *Coverage of social safety net programs in richest quintile (% of population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/per_sa_allsa.cov_q5_tot> (accessed 2026-12-19)
