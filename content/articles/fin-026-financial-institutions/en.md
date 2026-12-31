---
lang: en
title: "Financial Institutions"
slug: financial-institutions
summary: "Financial institutions differ not by sign but by balance sheet, maturity transformation, revenue source and regulatory perimeter."
---


## Definition

**Financial institutions** are organizations that take deposits, make loans, manage assets, underwrite risk, operate payment and settlement systems or provide other financial services. They fall into depository and nondepository groups and differ not by name but by balance sheet, maturity transformation, revenue source and regulatory perimeter[2][3]. Understanding an institution starts with what it owns, whom it owes and what it charges for.

## Intuition

A bank funds loans with deposits and earns a spread; an asset manager runs money for clients and earns a management fee; an insurer collects premiums, pays claims later and holds reserves; a clearing house holds no customer deposits but bears counterparty risk through margin and default funds. Their revenue and risk structures are entirely different.

## Formal expression

### Banks

**Banks** fund themselves with deposits, wholesale funding and capital, and hold loans, securities and reserves. Lending expands the bank balance sheet and creates deposit money, which disappears as the loan is repaid[1]. Their core function is maturity transformation and credit creation; their core risks are runs, credit losses and liquidity mismatch.

### Securities firms

**Securities firms** underwrite, broker, trade for their own account and make markets. Revenue comes from commissions, underwriting fees, spreads and investment gains; risks from inventory, leverage, client default and market swings.

### Asset management

**Asset management** runs client portfolios under fiduciary duty, earning management and performance fees. Client assets usually sit off the manager's balance sheet, but duties of loyalty, care, suitability and conflict-of-interest management remain[4].

### Insurance and pensions

**Insurance** manages risk through underwriting, reserves and reinsurance; **pensions** accumulate long-term liabilities through contributions and investment[3]. Both rely on long-horizon liabilities and actuarial assumptions; they differ in risk pools and benefit promises.

### Trading and clearing

**Trading and clearing institutions** operate exchanges, central counterparties (CCPs) and settlement systems. A CCP manages counterparty risk through multilateral netting, margin and default waterfalls; margin should cover potential exposure over the close-out interval and be stress-tested regularly[5].

### Shadow banking

**Shadow banking** refers to institutions and activities that perform credit intermediation, maturity transformation or leverage outside traditional bank supervision[6]. It is not a synonym for illegal; the risks come from opacity, run vulnerability and regulatory arbitrage, not the label.

## Conditions and limits

1. Classification must follow legal entities and functions, not licence names; one group may run several businesses.
2. Balance-sheet analysis must separate on- from off-balance-sheet and client from own assets; mixing them misstates risk.
3. Clearing risk management depends on margin models, collateral liquidity and default funds; changing stress assumptions changes conclusions.
4. The shadow-banking boundary moves with regulation; calling every non-bank activity shadow banking loses precision.

## Worked example

Suppose bank A and asset manager B have the following simplified structures; the numbers are teaching assumptions.

| Item | Bank A | Asset manager B |
| --- | --- | --- |
| Own assets | Loans 90, reserves 10 | Own cash 5 |
| Client assets | None | 200 under management |
| Main liabilities | Deposits 100 | No client deposits; fiduciary duty |
| Main revenue | Net interest margin | Management fee |
| Main risk | Runs, credit loss | Fiduciary duty, conflicts |

Bank A funds 90 of loans with 100 of deposits, so risk sits on its balance sheet; asset manager B runs 200 of client assets, so risk sits more in fiduciary and governance duties. Both are financial institutions, but applying the same capital-adequacy tool to both would mismatch risk and instrument.

## Chart

<figure>
  <svg role="img" aria-labelledby="fig-fin-026-chain-title fig-fin-026-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-fin-026-chain-title">Financial Institutions: three-stage chain</title>
    <desc id="fig-fin-026-chain-desc">Institutional balance sheets: Banks, securities firms, asset managers and insurers carry different risks; Maturity and credit transformation: Short funding meets long assets; credit risk stays on the sheet; Function-matched regulation: Tools follow risk, not only licence type</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">START</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Institutional balance sheets</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">Banks, securities firms, asset managers and insurers carry different risks</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">MECHANISM</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Maturity and credit transformation</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">Short funding meets long assets; credit risk stays on the sheet</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">CHECK</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Function-matched regulation</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">Tools follow risk, not only licence type</text>
  </svg>
  <figcaption>Figure 1: a three-stage chain in Financial Institutions — Institutional balance sheets → Maturity and credit transformation → Function-matched regulation. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.</figcaption>
</figure>

## Common mistakes

**All financial institutions are banks.** Banks, brokers, asset managers, insurers, pensions and clearing houses have different balance sheets and risk structures, and different regulatory tools.

**Shadow banking means illegal finance.** It describes credit-intermediation functions outside the supervisory perimeter; legality depends on the activity and jurisdiction.

<!-- kp-supplement:start -->
## Knowledge-point review

### banks

**Definition**: Banks take deposits, make loans, provide payments and perform maturity transformation as regulated financial intermediaries.

**Mechanism**: They earn spreads, fees and capital-market income; capital, liquidity and deposit insurance constrain risk.

**Example**: For example, a commercial bank gathers household deposits, writes mortgages and lends working capital to firms.

**Boundary**: Banking is not one business; wholesale, retail and investment banking carry different risks, and shadow and digital banks shift boundaries.

### securities firms

**Definition**: Securities firms handle brokerage, underwriting, proprietary trading, research and asset management, linking issuers and investors.

**Mechanism**: Brokerage earns commissions, underwriting earns spreads and proprietary desks trade capital; net capital, client-asset segregation and suitability rules constrain conduct.

**Example**: For example, an investment bank underwrites an equity issue and runs the roadshow, while its brokerage arm executes client trades.

**Boundary**: Securities firms are not pure pipelines; proprietary trading, market making and asset management create conflicts, and leverage and liquidity mismatch amplify risk.

### asset management

**Definition**: Asset management invests client money under a mandate, charging management and performance fees.

**Mechanism**: It pursues returns through portfolios, research and trading; fiduciary duty, valuation, disclosure and liquidity matching protect investors.

**Example**: For example, a mutual fund pools retail money in stocks and bonds, issues redeemable units at net asset value and discloses daily.

**Boundary**: Asset management is not a bank deposit; NAV swings, redemption pressure and strategy capacity can lose money, and manager incentives may mismatch client horizons.

### insurance

**Definition**: Insurance pools premiums to pay specified claims, converting uncertain individual losses into predictable costs.

**Mechanism**: Insurers underwrite, price, invest and reserve; the law of large numbers, adverse selection, moral hazard and capital constrain sustainability.

**Example**: For example, health insurance pools many premiums to pay for the few with major illness.

**Boundary**: Insurance is not a deposit or guaranteed return; exclusions, waiting periods, deductibles and solvency affect claims, and the underwriting cycle can produce losses.

### pensions

**Definition**: Pensions provide retirement income through pay-as-you-go, funded or hybrid arrangements.

**Mechanism**: Contributions, investment returns, longevity and demographics determine sustainability; DB promises benefits while DC shifts investment risk to individuals.

**Example**: For example, an employer DC plan contributes a share of wages to funds, and the account balance determines retirement income.

**Boundary**: Pensions are not simple saving; eligibility, portability, fees, longevity risk and intergenerational fairness matter, and fund failure hits members.

### trading and clearing infrastructure

**Definition**: Trading and clearing infrastructure provides matching, registry, clearing and settlement services as market utilities.

**Mechanism**: Exchanges, central counterparties and depositories manage risk through rules, margin and default funds; access and governance shape competition.

**Example**: For example, a stock exchange matches orders and a central counterparty becomes counterparty to every trade, cutting bilateral credit risk.

**Boundary**: Infrastructure is not neutral; monopoly, outages, governance conflicts and interconnectedness create single points of failure, and cross-border coordination is incomplete.

### shadow banking

**Definition**: Shadow banking covers lightly regulated credit intermediation and maturity transformation, such as money funds, trust loans, securitisation and repos.

**Mechanism**: It fills bank credit gaps and adds leverage and mismatch but lacks deposit insurance and routine central-bank support.

**Example**: For example, a money fund invests in short-term paper and offers deposit-like liquidity, though its NAV can fluctuate.

**Boundary**: Shadow banking is not necessarily illegal; it results from regulatory boundaries, and runs, rollover risk and implicit guarantees create systemic risk that is hard to monitor.
### Data and institutional check: banks

Before using "banks" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns securities firms.

Third, the institutional boundary. asset management is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: banks

Learning "banks" should not stop at a definition. The real exercise is to separate it from "securities firms": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "asset management" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of banks still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind securities firms reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "banks" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "securities firms" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

### Review questions: banks

1. State the numerator, denominator and unit of "banks" in one sentence, then explain why it is not the same metric as "securities firms".
2. Give an example where a change in "asset management" reverses the conclusion, and name the rule that changed.
3. Find a time series and show how seasonal adjustment, base period or revision changes its direction.
4. Design a transfer test: from firm to household, or bank to fund; which parameters must be re-estimated?
5. Write a falsifiable claim: which observable signal would make you abandon this article's conclusion?

Short answers are enough, but each must leave a number, date or source location. If you cannot answer, the module is still at the noun level; if you can, you have the minimum condition for transferring the concept to new data.

<!-- kp-supplement:end -->

### Point-by-point knowledge check (FIN-M06)

This module registers 7 knowledge points: banks; securities firms; asset management; insurance; pensions; trading and clearing infrastructure; shadow banking. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- banks (linked articles: FIN-026, FIN-032): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- securities firms (linked articles: FIN-026, FIN-032): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- asset management (linked articles: FIN-026, FIN-032): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- insurance (linked articles: FIN-026, FIN-032): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- pensions (linked articles: FIN-026, FIN-032): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- trading and clearing infrastructure (linked articles: FIN-026, FIN-032): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- shadow banking (linked articles: FIN-026, FIN-032): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Numerical boundary

A bank has 100 of assets: loans 45, securities 25 and cash 30; revenue is interest 50, fees 30 and trading 20. A broker has trading assets 60 and interest revenue only 10; an asset manager has investment assets 30 and fees 60. The sign on the door matters less than the balance sheet and revenue mix.

The boundary is maturity transformation, leverage and regulation; the same activity sits in different legal entities and capital rules. These are teaching assumptions.

## Related

- Continue with: Bank ALM: HTM securities, uninsured deposits and interest rate shocks (FIN-054), SVB 2023: HTM Securities, Uninsured Deposits and a Rate Shock (FIN-055).
| Knowledge ID | Title | Relation |
| --- | --- | --- |
| FIN-003 | Bank Balance Sheets | Prerequisite |
| FIN-004 | Deposits, Lending and Credit Creation | Recommended |
| FIN-005 | Central Bank Balance Sheets | Recommended |
| FIN-007 | Payment, Clearing and Settlement | Recommended |
- Background entry points: [7][8]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Financial Institutions: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Financial Institutions — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Financial Institutions: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Financial institu</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">tions differ not…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Financial</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">institutions</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">differ not by</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">sign but by</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">balance sheet…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Financial institu…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Financial</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">institutions</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">are organization</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">s that take…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose bank A</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">and asset manager…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose bank A</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and asset</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">manager B have</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the following</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">simplified…</text>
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
  <figcaption>Figure 2: Financial Institutions — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Financial Institutions: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Financial Institutions: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Classification must follow</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">legal entities and</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">functions, not licence</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">names; one group may run…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">All financial institutions</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">are banks.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Financial Institutions — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Financial Institutions: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Financial Institutions: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Financial institution</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">s differ not by sign…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Classification must</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">follow legal…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">All financial institutions are</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">banks.…</text>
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
  <figcaption>Figure 4: Financial Institutions — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

The next two figures put the article's key numbers on axes to test the boundary; all numbers are teaching assumptions.

<figure>
  <svg role="img" aria-labelledby="fig-fin-026-financial-institutions-en-5-title fig-fin-026-financial-institutions-en-5-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-026-financial-institutions-en-5-title">Balance-sheet mix (teaching assumption)</title>
    <desc id="fig-fin-026-financial-institutions-en-5-desc">Balance-sheet mix. All are 'finance', but asset mix and maturity transformation differ. Numbers are teaching assumptions, not official statistics.</desc>
    <rect x="0.5" y="0.5" width="459" height="299" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <text x="22" y="27" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">Balance-sheet mix</text>
    <text x="22" y="43" font-size="8.2" fill="var(--muted)" font-family="inherit">Bank, broker, asset manager, insurer, clearer</text>
    <text x="438" y="27" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">%</text>
    <line x1="54" y1="236" x2="430" y2="236" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92" x2="54" y2="236" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92.0" x2="430" y2="92.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="95.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">60</text>
<line x1="54" y1="139.5" x2="430" y2="139.5" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="142.5" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">40.2</text>
<line x1="54" y1="187.0" x2="430" y2="187.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="190.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">20.4</text>
<line x1="54" y1="236.0" x2="430" y2="236.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="239.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">0</text>
    <rect x="70.5" y="128.0" width="42.1" height="108.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="91.6" y="123.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">45</text><text x="91.6" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">Bank</text>
<rect x="145.7" y="92.0" width="42.1" height="144.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="166.8" y="87.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">60</text><text x="166.8" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">Broker</text>
<rect x="220.9" y="164.0" width="42.1" height="72.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="242.0" y="159.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">30</text><text x="242.0" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">Asset mgr</text>
<rect x="296.1" y="104.0" width="42.1" height="132.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="317.2" y="99.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">55</text><text x="317.2" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">Insurer</text>
<rect x="371.3" y="188.0" width="42.1" height="48.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="392.4" y="183.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">20</text><text x="392.4" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">Clearer</text>
  </svg>
  <figcaption>Figure 5: Balance-sheet mix (teaching assumption). All are 'finance', but asset mix and maturity transformation differ; unit: %. Sample: teaching example in this article.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-026-financial-institutions-en-6-title fig-fin-026-financial-institutions-en-6-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-026-financial-institutions-en-6-title">Revenue mix (teaching assumption)</title>
    <desc id="fig-fin-026-financial-institutions-en-6-desc">Revenue mix. Banks earn interest, asset managers fees, brokers and clearers trading; revenue mix drives risk exposure. Numbers are teaching assumptions, not official statistics.</desc>
    <rect x="0.5" y="0.5" width="459" height="299" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <text x="22" y="27" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">Revenue mix</text>
    <text x="22" y="43" font-size="8.2" fill="var(--muted)" font-family="inherit">Interest, fees, trading</text>
    <text x="438" y="27" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">%</text>
    <line x1="54" y1="64" x2="72" y2="64" stroke="var(--accent)" stroke-width="2.2"/><text x="77" y="67" font-size="8" fill="var(--text)" font-family="inherit">Interest</text>
<line x1="204" y1="64" x2="222" y2="64" stroke="var(--muted)" stroke-width="2.2"/><text x="227" y="67" font-size="8" fill="var(--text)" font-family="inherit">Fees</text>
    <line x1="54" y1="230" x2="430" y2="230" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92" x2="54" y2="230" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92.0" x2="430" y2="92.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="95.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">60</text>
<line x1="54" y1="137.5" x2="430" y2="137.5" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="140.5" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">40.2</text>
<line x1="54" y1="183.1" x2="430" y2="183.1" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="186.1" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">20.4</text>
<line x1="54" y1="230.0" x2="430" y2="230.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="233.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">0</text>
    
    <path d="M54.0 115.0 L148.0 207.0 L242.0 218.5 L336.0 184.0 L430.0 218.5" fill="none" stroke="var(--accent)" stroke-width="2.2"/>
<circle cx="54.0" cy="115.0" r="3.2" fill="var(--accent)"/><text x="54.0" y="108.0" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">50</text>
<circle cx="148.0" cy="207.0" r="3.2" fill="var(--accent)"/><text x="148.0" y="200.0" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">10</text>
<circle cx="242.0" cy="218.5" r="3.2" fill="var(--accent)"/><text x="242.0" y="211.5" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">5</text>
<circle cx="336.0" cy="184.0" r="3.2" fill="var(--accent)"/><text x="336.0" y="177.0" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">20</text>
<circle cx="430.0" cy="218.5" r="3.2" fill="var(--accent)"/><text x="430.0" y="211.5" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">5</text>
<path d="M54.0 161.0 L148.0 138.0 L242.0 92.0 L336.0 195.5 L430.0 184.0" fill="none" stroke="var(--muted)" stroke-width="2.2"/>
<circle cx="54.0" cy="161.0" r="3.2" fill="var(--muted)"/><text x="54.0" y="154.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">30</text>
<circle cx="148.0" cy="138.0" r="3.2" fill="var(--muted)"/><text x="148.0" y="131.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">40</text>
<circle cx="242.0" cy="92.0" r="3.2" fill="var(--muted)"/><text x="242.0" y="85.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">60</text>
<circle cx="336.0" cy="195.5" r="3.2" fill="var(--muted)"/><text x="336.0" y="188.5" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">15</text>
<circle cx="430.0" cy="184.0" r="3.2" fill="var(--muted)"/><text x="430.0" y="177.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">20</text>
    <text x="54.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">Bank</text>
<text x="148.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">Broker</text>
<text x="242.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">Asset mgr</text>
<text x="336.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">Insurer</text>
<text x="430.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">Clearer</text>
  </svg>
  <figcaption>Figure 6: Revenue mix (teaching assumption). Banks earn interest, asset managers fees, brokers and clearers trading; revenue mix drives risk exposure; unit: %. Sample: teaching example in this article.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-026-bank-branches-7-en-t wbf-fin-026-bank-branches-7-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-026-bank-branches-7-en-t">Commercial bank branches per 100,000 adults: five countries (2012–2023)</title>
<desc id="wbf-fin-026-bank-branches-7-en-d">World Bank commercial bank branches per 100,000 adults; complete annual observations for five countries from 2012 to 2023 (12 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,209.3 76.5,208.9 111.1,207.6 145.6,204.9 180.2,203.3 214.7,203.3 249.3,202.9 283.8,203.0 318.4,203.4 352.9,203.4 387.5,203.3 422.0,203.5"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,56.7 76.5,63.6 111.1,70.4 145.6,68.8 180.2,72.1 214.7,77.1 249.3,79.1 283.8,81.6 318.4,86.1 352.9,93.5 387.5,99.7 422.0,103.4"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,61.1 76.5,61.4 111.1,61.5 145.6,60.2 180.2,60.7 214.7,61.5 249.3,61.5 283.8,62.2 318.4,62.3 352.9,61.9 387.5,62.1 422.0,62.2"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,172.7 76.5,168.8 111.1,170.7 145.6,173.5 180.2,176.4 214.7,179.7 249.3,189.9 283.8,191.0 318.4,200.1 352.9,210.0 387.5,213.3 422.0,215.3"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,190.2 76.5,186.5 111.1,180.8 145.6,177.0 180.2,173.2 214.7,171.8 249.3,172.2 283.8,171.5 318.4,170.7 352.9,171.6 387.5,172.3 422.0,171.5"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">37 branches per 100,000 adults</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">4.4 branches per 100,000 adults</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2012</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2023</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 7: Commercial bank branches per 100,000 adults: five countries (2012–2023). Unit: branches per 100,000 adults; sample: 5 countries, complete annual series from 2012 to 2023, 12 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (FB.CBK.BRCH.P5), see source [14]; reproducible data table: docs/data-verification/wb-fin-026-bank-branches.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-026-atm-density-8-en-t wbf-fin-026-atm-density-8-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-026-atm-density-8-en-t">Automated teller machines (per 100,000 adults): five countries (2006–2024)</title>
<desc id="wbf-fin-026-atm-density-8-en-d">World Bank automated teller machines per 100,000 adults; complete annual observations for five countries from 2006 to 2024 (19 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,206.0 63.1,202.8 84.2,197.9 105.3,192.2 126.4,185.4 147.6,177.9 168.7,168.2 189.8,155.8 210.9,144.7 232.0,114.9 253.1,108.6 274.2,104.9 295.3,87.7 316.4,89.9 337.6,100.4 358.7,108.7 379.8,115.3 400.9,121.7 422.0,127.2"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,215.3 63.1,214.4 84.2,213.2 105.3,211.8 126.4,209.2 147.6,207.1 168.7,204.2 189.8,201.7 210.9,195.2 232.0,192.6 253.1,190.6 274.2,189.5 295.3,190.1 316.4,191.0 337.6,190.3 358.7,190.4 379.8,185.8 400.9,185.4 422.0,185.9"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,73.1 63.1,70.1 84.2,66.6 105.3,62.9 126.4,57.7 147.6,59.9 168.7,61.0 189.8,56.7 210.9,57.3 232.0,61.2 253.1,65.1 274.2,70.7 295.3,72.3 316.4,59.6 337.6,61.8 358.7,67.4 379.8,65.4 400.9,82.7 422.0,97.3"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,205.2 63.1,203.9 84.2,201.8 105.3,200.5 126.4,201.9 147.6,197.4 168.7,171.9 189.8,163.6 210.9,153.9 232.0,148.7 253.1,146.7 274.2,145.5 295.3,146.2 316.4,147.3 337.6,149.5 358.7,154.0 379.8,154.9 400.9,157.4 422.0,157.2"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,171.6 63.1,166.0 84.2,162.5 105.3,160.5 126.4,157.4 147.6,157.8 168.7,152.4 189.8,152.5 210.9,150.0 232.0,146.6 253.1,144.2 274.2,142.6 295.3,138.1 316.4,134.3 337.6,133.3 358.7,132.8 379.8,129.0 400.9,125.8 422.0,124.3"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">129.2 ATMs per 100,000 adults</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-6.6 ATMs per 100,000 adults</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2006</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">India</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Brazil</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Indonesia</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">Mexico</text>
</svg>
  <figcaption>Figure 8: Automated teller machines (per 100,000 adults): five countries (2006–2024). Unit: ATMs per 100,000 adults; sample: 5 countries, complete annual series from 2006 to 2024, 19 annual observations (China, India, Brazil, Indonesia, Mexico); Source: World Bank Open Data (FB.ATM.TOTL.P5), see source [15]; reproducible data table: docs/data-verification/wb-fin-026-atm-density.csv.</figcaption>
</figure>

## Exercises

1. Concept check: distinguish a bank, an asset manager and a clearing house by balance sheet and revenue source.
2. Calculation: if bank A's deposits rise to 120 while loans stay at 90 and reserves at 30, how does maturity mismatch change?
3. Conditions: explain when a central counterparty may amplify rather than reduce systemic risk.
4. In "Financial Institutions": **Boundary test.** List two conditions that would invalidate the article's conclusion and the data you would use to detect them.
5. In "Financial Institutions": **Comparison.** Against the other main article in this module, what question does this piece answer better, and what does it leave out?
6. In "Financial Institutions": **Decision case.** Take a real situation you know; list three data checks and one counterexample required before deciding.
7. **Concept check.** Explain "banks" in no more than three sentences and give a small case where it does not apply.
8. **Mechanism chain.** Write the transmission from "banks" to "securities firms" in three steps and name the step most dependent on an unstated assumption.
9. **Review checklist.** Design a three-item review checklist for this article: one item checks a date or unit, one checks whether the source on "banks" really supports the sentence, and one checks whether a counterfactual is falsifiable.
10. **Misreading repair.** Choose one common misreading about "banks" from the boundaries section, and show with a counterexample or an order-of-magnitude estimate why it fails.
11. **Source check (advanced).** In "Financial Institutions", which claim does registered core source [1] ("What is money?") support? State the claim and give two checks for the source's currency and definition.
12. **Cross-article synthesis (advanced).** The Related section notes: | FIN-003 | Bank Balance Sheets | Prerequisite |. Using the core concepts of "Financial Institutions", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**11.** Reference answer: source [1] is European Central Bank, "What is money?" (https://www.ecb.europa.eu/explainers/tell-me-more/html/what_is_money.en.html, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**12.** Reference answer: | FIN-003 | Bank Balance Sheets | Prerequisite |. In light of the article's core idea: Financial institutions are organizations that take deposits, make loans, manage assets, underwrite risk, operate payment and settlement systems or provide other financial services.  Also state the boundary or counterexample: All financial institutions are banks.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-026-01"></div>

<div data-photo="PH-FIN-026-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] European Central Bank | Modern money includes central-bank money and commercial-bank money; commercial banks create deposit money by expanding their balance sheets when they lend, and that money disappears as loans are repaid; money serves as a medium of exchange, unit of account and store of value. |
| [2] Board of Governors of the Federal Reserve System | The Federal Reserve's H.8 release reports commercial bank assets and liabilities by categories such as bank credit, securities, loans and leases, cash assets, deposits and borrowings. |
| [3] OpenStax | Financial institutions are divided into depository institutions (commercial banks, thrifts, credit unions) and nondepository institutions (insurance companies, pension funds, brokerage firms, finance companies); they intermediate savers’ funds into loans and other assets; insurers collect premiums and invest in stocks, bonds, real estate and loans. |
| [4] U.S. Securities and Exchange Commission | An investment adviser is a fiduciary with a fundamental obligation to act in clients’ best interests, owing duties of loyalty and care; it must avoid or fully disclose conflicts that could affect the independence of advice and may not use client assets for its own or another’s benefit. |
| [5] Bank for International Settlements | A CCP should cover its credit exposures through a risk-based, regularly reviewed margin system; initial margin should cover potential future exposure over the close-out interval at a single-tailed confidence level of at least 99 percent; positions should be marked to market and variation margin collected at least daily. |
| [6] Financial Stability Board | Shadow banking can broadly be described as credit intermediation involving entities and activities fully or partially outside the regular banking system; when such intermediation uses short-term funding for longer-term credit and leverage, it can create bank-like risks, at entity level or through chains of transactions that feed back into the banking system. |
| [7] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [8] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [9] World Bank | The World Bank World Development Indicators series “Account ownership at a financial institution or with a mobile-money-service provider, poorest 40% (% of population ages 15+)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Firms adopting energy management measures to reduce emissions (% of firms)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Firms experiencing electrical outages (% of firms)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Firms competing against unregistered firms (% of firms)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [13] World Bank | The World Bank Open Data indicator “Firms monitoring own CO2 emissions (% of firms)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [14] World Bank | Used to show differences in physical branch density; branches capture only one channel, mobile payments and agents can substitute for them, and the count alone does not represent financial access. |
| [15] World Bank | Used to show the spread of cash self-service channels; ATM counts reflect physical infrastructure that mobile payments can substitute for and do not equal overall payment convenience. |

## Sources

1. European Central Bank. *What is money?*. European Central Bank. https://www.ecb.europa.eu/explainers/tell-me-more/html/what_is_money.en.html (accessed 2026-10-30)
2. Board of Governors of the Federal Reserve System. *Assets and Liabilities of Commercial Banks in the United States (H.8)*. Board of Governors of the Federal Reserve System. https://www.federalreserve.gov/releases/h8/current/default.htm (accessed 2026-10-30)
3. Lawrence J. Gitman; Carl McDaniel; Amit Shah; Monique Reece; Linda K. B. Pankratz. *Introduction to Business, 15.3 U.S. Financial Institutions*. OpenStax. https://openstax.org/books/introduction-business/pages/15-3-u-s-financial-institutions (accessed 2026-11-21)
4. U.S. Securities and Exchange Commission. *Information for Newly-Registered Investment Advisers*. U.S. Securities and Exchange Commission. https://www.sec.gov/resources-small-businesses/capital-raising-building-blocks/investment-advisers (accessed 2026-11-21)
5. Committee on Payments and Market Infrastructures; International Organization of Securities Commissions. *Principles for Financial Market Infrastructures*. Bank for International Settlements. https://www.bis.org/committees/cpmi/pfmi/overview (accessed 2026-11-21)
6. Financial Stability Board. *Transforming Shadow Banking into Resilient Market-based Finance*. Financial Stability Board. https://www.financialstabilityboard.org/2015/11/fsb-publishes-reports-on-transforming-shadow-banking-into-resilient-market-based-finance/ (accessed 2026-11-21)
7. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
8. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
9. World Bank. *Account ownership at a financial institution or with a mobile-money-service provider, poorest 40% (% of population ages 15+) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FX.OWN.TOTL.40.ZS> (accessed 2026-12-19)
10. World Bank. *Firms adopting energy management measures to reduce emissions (% of firms) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.ENGM.ZS> (accessed 2026-12-19)
11. World Bank. *Firms experiencing electrical outages (% of firms) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.ELC.OUTG.ZS> (accessed 2026-12-19)
12. World Bank. *Firms competing against unregistered firms (% of firms) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.CMPU.ZS> (accessed 2026-12-19)
13. World Bank. *Firms monitoring own CO2 emissions (% of firms) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.CO2.ZS> (accessed 2026-12-19)
14. World Bank. *World Bank Open Data indicator FB.CBK.BRCH.P5: Commercial bank branches (per 100,000 adults)*. World Bank. <https://data.worldbank.org/indicator/FB.CBK.BRCH.P5> (accessed 2026-12-21)
15. World Bank. *World Bank Open Data indicator FB.ATM.TOTL.P5: Automated teller machines (ATMs) (per 100,000 adults)*. World Bank. <https://data.worldbank.org/indicator/FB.ATM.TOTL.P5> (accessed 2026-12-21)
