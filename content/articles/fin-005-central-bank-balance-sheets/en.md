---
lang: en
title: Central Bank Balance Sheets
slug: central-bank-balance-sheets
summary: A central bank balance sheet lists securities, lending and foreign reserves as assets and currency in circulation and bank reserves as liabilities; it records how the monetary base is created and shows why a central bank does not need deposits before expanding.
---


## Definition

A central bank balance sheet records its assets, liabilities and capital at a point in time and follows `assets = liabilities + capital`. The liability side is mainly currency in circulation and bank reserves, which together make the monetary base; the asset side is mainly securities, lending to banks and foreign reserves.

## Intuition

A commercial bank must fund its assets with deposits and other liabilities; a central bank does not need deposits before buying assets. When it buys a security, it simply credits the selling bank's reserve account, so assets and liabilities rise together; open market operations adjust the supply of reserve balances exactly this way[2]. Reserves are the central bank's own liability, so expansion is not limited by "cash on hand"; the real constraints are inflation, the exchange rate and credibility.

## Formal expression

Table 1: Simplified central bank balance sheet (units: RMB 100 million, teaching assumptions)

| Assets | Amount | Liabilities and capital | Amount |
| --- | ---: | --- | ---: |
| Securities | 4,200 | Currency in circulation | 2,300 |
| Lending to banks | 600 | Bank reserves | 3,200 |
| Foreign reserves | 800 | Government deposits | 300 |
| Other assets | 400 | Other liabilities | 100 |
|  |  | **Total liabilities** | **5,900** |
|  |  | **Capital** | **100** |
| **Total assets** | **6,000** | **Total liabilities and capital** | **6,000** |

Assets are `6,000 = liabilities 5,900 + capital 100`, all in RMB 100 million. The monetary base is currency 2,300 + reserves 3,200 = 5,500, or `5,500 ÷ 6,000 = 91.7%` of assets. Buying 100 of securities raises securities and reserves by 100 each; selling has the opposite effect. The "capital" used here is the item FIN-017 defines as equity - assets minus liabilities - keeping the word customary on a central bank balance sheet. That is this article's terminology ruling dated 3 November 2026; it does not claim jurisdictions use the same disclosure wording, and it is not a judgement on whether any specific central bank is adequately capitalised.

## Conditions and limits

1. **Domestic liabilities versus foreign assets.** Domestic currency can be created, but foreign reserves cannot; sustained intervention at a fixed exchange rate can exhaust them.
2. **Negative capital does not stop operations at once.** A domestic-currency central bank can still create liabilities, but persistent losses damage independence and credibility.
3. **Book value is not market value.** Securities are carried at amortized cost or fair value; rising rates create unrealized losses that can exceed thin capital.
4. **Measurement differs.** The Fed's H.4.1 Table 1 reports securities held and reserve balances weekly[1]; the ECB's annual balance sheet consolidates the Eurosystem national central banks and the ECB vis-à-vis third parties at year-end[3]. The two are not directly comparable.
5. **Reasons for expansion differ.** Open market purchases[2], lending and FX intervention all enlarge the sheet, but their policy meanings differ; size alone does not reveal the stance.

## Example and calculation

Using Table 1 (teaching assumptions, amounts in RMB 100 million), the central bank buys 100 of securities from a bank: assets rise from 6,000 to 6,100, liabilities from 5,900 to 6,000, and capital stays at 100; the monetary base rises from 5,500 to 5,600 (currency 2,300 plus reserves 3,300). The transaction is between the bank and the central bank; non-bank deposits do not rise.

If securities fall 5% in market value and are revalued to market, the loss is `4,200 × 5% = 210` and it falls on capital: capital drops from 100 to `100 - 210 = -110`, assets become 5,790 while liabilities stay at 5,900, and `5,790 - 5,900 = -110` is capital. Before the loss, capital of 100 was only `100 ÷ 6,000 ≈ 1.7%` of assets.

## Figure

Table 2: Book-value effect of buying 100 of securities (units: RMB 100 million, teaching assumptions)

| Item | Before | After | Change |
| --- | ---: | ---: | ---: |
| Securities | 4,200 | 4,300 | +100 |
| Bank reserves | 3,200 | 3,300 | +100 |
| Total assets | 6,000 | 6,100 | +100 |
| Capital | 100 | 100 | 0 |

Table 2 is a teaching model: assets and liabilities rise by 100 while capital is unchanged, so leverage rises and capital falls from about 1.7% to 1.6% of assets; it is not real data.

<figure>
  <svg role="img" aria-labelledby="fig-cbs-title fig-cbs-desc" viewBox="0 0 420 220" width="100%">
    <title id="fig-cbs-title">Both sides of a central bank balance sheet stacked</title>
    <desc id="fig-cbs-desc">Two equally tall stacked bars, 150 pixels each, representing 600 billion yuan. Left, assets: securities 420, loans to banks 60, foreign reserves 80, other 40 billion. Right, liabilities and capital: currency in circulation 230, bank reserves 320, government deposits 30, other liabilities 10 and capital 10 billion. The two totals match.</desc>
    <line x1="60" y1="190" x2="380" y2="190" stroke="var(--border)" stroke-width="2"></line>
    <rect x="110" y="85" width="80" height="105" fill="var(--accent)" opacity="0.8"></rect>
    <rect x="110" y="70" width="80" height="15" fill="var(--accent)" opacity="0.6"></rect>
    <rect x="110" y="50" width="80" height="20" fill="var(--accent)" opacity="0.45"></rect>
    <rect x="110" y="40" width="80" height="10" fill="var(--accent)" opacity="0.3"></rect>
    <rect x="250" y="132.5" width="80" height="57.5" fill="var(--gold)" opacity="0.7"></rect>
    <rect x="250" y="52.5" width="80" height="80" fill="var(--gold)" opacity="0.95"></rect>
    <rect x="250" y="45" width="80" height="7.5" fill="var(--gold)" opacity="0.55"></rect>
    <rect x="250" y="40" width="80" height="5" fill="var(--muted)" opacity="0.55"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">Billion yuan (zero baseline, 0.025 px each, equal totals)</text>
      <text x="116" y="140">securities 420</text>
      <text x="116" y="84">loans 60</text>
      <text x="256" y="92">reserves 320</text>
      <text x="256" y="164">currency 230</text>
      <text x="100" y="208">assets 600</text>
      <text x="238" y="208">liabilities 590 + capital 10</text>
    </g>
  </svg>
  <figcaption>Figure 1: the example central bank balance sheet stacked on both sides (billion yuan, zero baseline, 0.025 pixels per billion): assets of securities 420, loans to banks 60, foreign reserves 80 and other 40; liabilities and capital of currency 230, reserves 320, government deposits 30, other liabilities 10 and capital 10. Both bars are 150 pixels tall because both sides total 600; the thinnest segments are left unlabelled. Amounts are teaching assumptions.</figcaption>
</figure>

## Common mistakes

- **Expanding the balance sheet is printing money.** It creates reserves, but whether they become broad money depends on bank lending and public cash holdings.
- **A central bank can expand without limit.** The nominal constraint is weak, but inflation, the exchange rate and credibility bind.
- **A larger balance sheet means looser policy.** Size also reflects the economy, cash demand and institutions; asset composition and interest rates matter.

<!-- kp-supplement:start -->
## Knowledge-point review

### central bank balance sheet

**Definition**: A central bank balance sheet lists assets such as government bonds, loans and foreign exchange, and liabilities such as currency, reserves and central-bank bills.

**Mechanism**: Asset purchases expand liabilities and base money, while sales or maturities contract them; foreign-exchange inflows, Treasury balances and rate tools change composition.

**Example**: For example, buying government bonds raises assets and banks' reserve liabilities, expanding base money.

**Boundary**: A central bank sheet is not a corporate one; it can operate with negative capital, asset quality and political constraints matter, and expansion does not guarantee inflation.

### reserves

**Definition**: Reserves are banks' deposits at the central bank plus vault cash, used for settlement, reserve requirements and liquidity buffers.

**Mechanism**: They split into required and excess reserves; open-market operations, reserve ratios and rate corridors adjust quantity and price.

**Example**: For example, a bank must hold a fraction of deposits as reserves and can keep excess reserves at the central bank for interest or payments.

**Boundary**: Reserves are not free cash for lending; capital, credit demand and regulation also constrain, and reserve-ratio changes depend on the regime and liquidity environment.

### settlement

**Definition**: Settlement is the final transfer of funds or securities that discharges obligations, usually through central-bank accounts or a central securities depository.

**Mechanism**: Finality, timing and counterparty risk shape payment-system stability; real-time gross, netting and intraday overdrafts are different arrangements.

**Example**: For example, a large interbank transfer settles individually in a central-bank real-time gross system and becomes irrevocable.

**Boundary**: Settlement is not clearing; clearing computes obligations while settlement moves assets, and outages, liquidity shortfalls and legal finality can cascade.

### open-market operations

**Definition**: Open-market operations are central-bank purchases or sales of securities and repos to adjust reserves, short-term rates and liquidity.

**Mechanism**: Purchases or reverse repos inject funds, while sales or repos withdraw them; maturity, collateral and counterparties shape transmission.

**Example**: For example, a seven-day reverse repo injects short-term funds to primary dealers and lowers money-market rates.

**Boundary**: Open-market operations are not a universal fine-tuner; collateral scarcity, market segmentation and rate corridors limit transmission, and central banks may be forced to offset fiscal or FX flows.

### standing facilities and operating framework

**Definition**: Standing facilities are central-bank lending or deposit windows that financial institutions may use actively, while the operating framework combines rate corridors, reserves and open-market operations.

**Mechanism**: A corridor sets a lending ceiling and deposit floor, with open-market operations managing scarcity; the framework determines short-rate stability.

**Example**: For example, a bank short of liquidity can borrow at the standing lending facility and park excess cash at the deposit facility, keeping market rates inside the corridor.

**Boundary**: The framework is not one tool; collateral, counterparties, Treasury accounts and FX intervention shift the corridor, and crises can move from price to quantity tools.
### Data and institutional check: central bank balance sheet

Before using "central bank balance sheet" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns monetary base.

Third, the institutional boundary. reserves is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: central bank balance sheet

Learning "central bank balance sheet" should not stop at a definition. The real exercise is to separate it from "monetary base": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "reserves" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of central bank balance sheet still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind monetary base reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "central bank balance sheet" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "monetary base" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: central bank balance sheet, reserves, settlement

| Check | Question | Failure signal |
| --- | --- | --- |
| central bank balance sheet | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| reserves | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| settlement | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Point-by-point knowledge check (FIN-M04)

This module registers 5 knowledge points: central bank balance sheet; reserves; settlement; open-market operations; standing facilities and operating framework. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- central bank balance sheet (linked articles: FIN-005, FIN-006, FIN-042): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- reserves (linked articles: FIN-005, FIN-006, FIN-042): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- settlement (linked articles: FIN-005, FIN-006, FIN-042): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- open-market operations (linked articles: FIN-005, FIN-006, FIN-042): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- standing facilities and operating framework (linked articles: FIN-005, FIN-006, FIN-042): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: Ample Reserves and the Floor System: How the Corridor Works (FIN-042), Central Bank Balance Sheets: Case Study on "Central Bank Balance Sheets" and "Reserves" (FIN-064), Central Bank Balance Sheets and Quantitative Easing: Reserves, Term Premia and Exit (FIN-071).
- Prerequisite: Bank balance sheets (FIN-003).
- Follow-up: Reserves and liquidity (FIN-006); Payment, clearing and settlement (FIN-007).
- Tool: The accounting equation (FIN-017); the topic connects to interest rates, bond prices and macroeconomic policy analysis.
- See also: Deposits, Lending and Credit Creation (FIN-004).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Central Bank Balance Sheets: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Central Bank Balance Sheets — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Central Bank Balance Sheets: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">A central bank</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">balance sheet…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A central bank</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">balance sheet</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">lists securities</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">, lending and</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">foreign reserves…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: A</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">central bank…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: A</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">central bank</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">balance sheet</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">records its</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">assets, liabilit…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Example and calculation</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Using Table 1</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">(teaching assumpt…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Using Table 1</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">(teaching</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">assumptions,</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">amounts in RMB</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">100 million)…</text>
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
  <figcaption>Figure 2: Central Bank Balance Sheets — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Central Bank Balance Sheets: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Central Bank Balance Sheets: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Domestic liabilities versus</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">foreign assets.</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Expanding the balance sheet</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">is printing money.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Central Bank Balance Sheets — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Central Bank Balance Sheets: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Central Bank Balance Sheets: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A central bank</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">balance sheet lists…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Domestic liabilities</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">versus foreign…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Expanding the balance sheet is</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">printing money.…</text>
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
  <figcaption>Figure 4: Central Bank Balance Sheets — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Concept check.** After the central bank buys securities, which item rises at the same time? A. Currency in circulation; B. Bank reserves; C. Government deposits; D. Bank capital.
2. **Calculation.** A central bank has assets of 8,000, liabilities of 7,700 and capital of 300 (RMB 100 million). It sells 200 of securities and reserves fall by 200. What do assets and liabilities become, and what happens to the monetary base?
3. **Conditions.** A country fixes its exchange rate and the central bank keeps buying domestic currency and selling foreign exchange. What limits its balance-sheet expansion?
4. In 100 words, state the core metric in "Central Bank Balance Sheets", including its denominator and unit.
5. Write "central bank balance sheet" and "monetary base" as observable variables and name the time gap between them.
6. Find one rule change in "reserves" and explain how it changes sample coverage.
7. In "Central Bank Balance Sheets": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Central Bank Balance Sheets": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Central Bank Balance Sheets": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Counterfactual arithmetic.** Choose one key parameter in "Central Bank Balance Sheets", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
11. **Source comparison.** Compare source [1], H.4.1 Factors Affecting Reserve Balances, with source [2] on the same event: how do their definitions, periods or emphases differ, and which difference would change your judgment?
12. **Source check (advanced).** In "Central Bank Balance Sheets", which claim does registered core source [1] ("H.4.1 Factors Affecting Reserve Balances") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite: Bank balance sheets (FIN-003). Using the core concepts of "Central Bank Balance Sheets", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** B. Securities and reserves both rise; currency, government deposits and capital do not.

**2.** Assets `8,000 - 200 = 7,800`; liabilities `7,700 - 200 = 7,500`; capital remains 300 (`7,500 + 300 = 7,800`). The monetary base falls by 200 because reserves do; the exercise gives no currency figure, so the level of the base cannot be computed.

**3.** Foreign reserves. Domestic currency can be created, but sellable foreign exchange is limited; a fixed exchange rate commitment restricts intervention and can feed depreciation expectations.

**12.** Reference answer: source [1] is Board of Governors of the Federal Reserve System, "H.4.1 Factors Affecting Reserve Balances" (https://www.federalreserve.gov/releases/h41/current/default.htm, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Prerequisite: Bank balance sheets (FIN-003). In light of the article's core idea: A central bank balance sheet records its assets, liabilities and capital at a point in time and follows assets = liabilities + capital.  Also state the boundary or counterexample: Expanding the balance sheet is printing money.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-005-01"></div>

<div data-photo="PH-FIN-005-02"></div>

<div data-photo="PH-FIN-005-03"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Board of Governors of the Federal Reserve System | The Federal Reserve's H.4.1 release is published weekly, and its Table 1, "Factors Affecting Reserve Balances of Depository Institutions," shows items such as securities held outright, reserve balances, currency in circulation and deposits. |
| [2] Board of Governors of the Federal Reserve System | Open market operations adjust the supply of reserve balances through purchases and sales of securities, and since 2019 the Federal Reserve has used repo operations to support an ample reserves framework. |
| [3] European Central Bank | The ECB's annual balance sheet consolidates the assets and liabilities of the Eurosystem national central banks and the ECB vis-à-vis third parties at year-end. |
| [4] BIS | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Bank liquid reserves to bank assets ratio (%)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, World Bank to Côte d'Ivoire (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, World Bank to Guinea (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, World Bank to Liberia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, World Bank to Georgia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “People practicing open defecation (% of population)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Board of Governors of the Federal Reserve System. "H.4.1 Factors Affecting Reserve Balances." U.S. Government work (public domain), 17 U.S.C. §105. <https://www.federalreserve.gov/releases/h41/current/default.htm> (accessed 2026-10-30)
2. Board of Governors of the Federal Reserve System. "Open Market Operations." U.S. Government work (public domain), 17 U.S.C. §105. <https://www.federalreserve.gov/monetarypolicy/openmarket.htm> (accessed 2026-10-30)
3. European Central Bank. "Eurosystem balance sheet." ECB statistics terms; attribution required. <https://www.ecb.europa.eu/pub/annual/balance/html/index.en.html> (accessed 2026-10-30)
4. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/> (accessed 2026-11-25)
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
7. World Bank. *Bank liquid reserves to bank assets ratio (%) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FD.RES.LIQU.AS.ZS> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to total education, World Bank to Côte d'Ivoire (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.3_CIV.TOTA.AID.WB> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to total education, World Bank to Guinea (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.3_GIN.TOTA.AID.ADPP.WB> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to total education, World Bank to Liberia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.3_LBR.TOTA.AID.WB> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to total education, World Bank to Georgia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.4_GEO.TOTA.AID.WB> (accessed 2026-12-19)
12. World Bank. *People practicing open defecation (% of population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.STA.ODFC.ZS> (accessed 2026-12-19)
