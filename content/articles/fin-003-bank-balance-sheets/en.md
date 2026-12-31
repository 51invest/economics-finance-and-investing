---
lang: en
title: Bank Balance Sheets
slug: bank-balance-sheets
summary: A bank balance sheet lists reserves, loans and securities as assets and deposits and borrowings as liabilities, with equity as the difference; it shows that banks operate mainly with other people's money, and it explains why deposits are not the bank's own funds.
---


> By the end of this article, you can read a bank balance sheet to see where the money comes from, where it goes, and which loss would hit equity first.

## Definition

A bank balance sheet records a bank's assets, liabilities and owners' equity at a point in time and follows `assets = liabilities + equity`. Loans, securities and reserves are assets; deposits and borrowings are liabilities; the difference is equity, or net worth[1].

## Intuition

When a depositor hands money to a bank, the bank owes an amount that can be withdrawn at any time, so deposits sit on the liability side. A loan is a claim the bank will collect in the future, so it sits on the asset side. The bank earns the spread between asset returns and funding costs, while its own equity is only a small share of total assets.

## Formal expression

Table 1: Simplified balance sheet (amounts in CNY, teaching assumptions)

| Item | Amount |
| --- | ---: |
| Cash and reserves | 15 |
| Loans | 760 |
| Securities | 180 |
| Other assets | 45 |
| **Total assets** | **1,000** |
| Deposits | 850 |
| Interbank borrowing and other liabilities | 90 |
| **Total liabilities** | **940** |
| **Equity** | **60** |

Assets `1,000 = liabilities 940 + equity 60`. Two common ratios: the liabilities-to-assets ratio is `940 ÷ 1,000 = 94%`, and the equity multiplier is `1,000 ÷ 60 ≈ 16.7` times. One more scope note, because it is easy to conflate: cash and reserves of 15 are `15 ÷ 850 = 1.76%` of deposits (about 1.8%) and `15 ÷ 1,000 = 1.5%` of assets — that is an accounting outcome. A required reserve is a legislated share of deposits, which the textbook states verbatim: "The Federal Reserve requires that banks keep a certain percentage of depositors’ money on “reserve,” which means either in their vaults or at the Federal Reserve Bank."[1]; the 10% used in FIN-004 is that share turned into a teaching parameter. The two quantities are not comparable, and neither describes a real bank.

## Conditions and limits

1. **Point in time versus period.** A balance sheet is a balance at one date; an income statement covers a period, and the two should not be mixed.
2. **Book value is not market value.** Assets are recorded at cost in principle — OpenStax's accounting text reads verbatim "The cost principle, also known as the historical cost principle, states that virtually everything the company owns or controls (assets) must be recorded at its value at the date of acquisition."[4] — and the exception the same section names reads verbatim "The primary exceptions to this historical cost treatment, at this time, are financial instruments, such as stocks and bonds, which might be recorded at their fair market value."[4], which is why securities can carry market values. How loss estimates are handled follows from conservatism, verbatim "Conservatism states that if there is uncertainty in a potential financial estimate, a company should err on the side of caution and report the most conservative amount. This would mean that any uncertain or estimated expenses/losses should be recorded, but uncertain or estimated revenues/gains should not."[4], so "impairment allowances rely on estimates" is that principle applied to loans rather than this article's guess. The phrase "amortized cost" in the earlier version of this bullet is **this article's own wording**: none of the four pages retrieved here contains amortized cost (asserted page by page), so the specific line-item name belongs to no registered source. That a fall in market prices need not appear at once is this article's inference from the cost principle.
3. **Maturity transformation.** Demand deposits can be withdrawn at any time, while loans are repaid at maturity; banks rely on liquid assets and stable funding to bridge the gap[1].
4. **Regulatory capital.** The Basel III framework of the BIS sets minimum capital standards and requires a stable funding profile covering on- and off-balance sheet activities[3]. Capital is a residual claim, not vault cash.
5. **Measurement conventions.** The Federal Reserve's H.8 release separates bank credit, securities, loans and leases, cash assets, deposits and borrowings[2]; consolidated and parent-only statements also differ, so check the basis before comparing.

## Example and calculation

Using Table 1 (teaching assumptions): assets 1,000 yuan, liabilities 940 yuan, equity 60 yuan. If a 100 yuan loan recovers only 30 yuan, assets fall by 70 yuan to 930 yuan and equity falls by 70 yuan to -10 yuan. A loss of just 7% of assets wipes out all equity, leaving the bank insolvent.

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-bs-title-en fig-bs-desc-en" viewBox="0 0 420 210" width="100%">
    <title id="fig-bs-title-en">Structure of a bank balance sheet</title>
    <desc id="fig-bs-desc-en">Schematic: total assets of 1,000 yuan; the right side consists of deposits of 850 yuan, other liabilities of 90 yuan and equity of 60 yuan, so both sides are equal. Amounts are in CNY and are teaching assumptions.</desc>
    <line x1="50" y1="175" x2="380" y2="175" stroke="var(--border)" stroke-width="2"></line>
    <rect x="80" y="55" width="70" height="120" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="250" y="73" width="70" height="102" fill="var(--accent)" opacity="0.5"></rect>
    <rect x="250" y="62" width="70" height="11" fill="var(--accent)" opacity="0.3"></rect>
    <rect x="250" y="55" width="70" height="7" fill="var(--gold)" opacity="0.9"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="80" y="45">Assets 1,000</text>
      <text x="250" y="45">Liabilities 940 + equity 60</text>
      <text x="80" y="195">Uses</text>
      <text x="240" y="195">Sources</text>
    </g>
  </svg>
  <figcaption>Figure 1: Total assets equal liabilities plus equity, with deposits of 850 yuan, other liabilities of 90 yuan and equity of 60 yuan. The figure and Table 1 are teaching assumptions, not any real bank's accounts.</figcaption>
</figure>

## Common mistakes

- **Deposits are the bank's own money.** Deposits are liabilities owed to depositors and can be withdrawn.
- **Banks lend out every deposit.** Banks keep reserves and liquid assets and must also meet capital and stable-funding requirements[3].
- **Bigger assets mean safer banks.** Equity is only 6% of assets here, so a 7% asset loss would erase all of it.

## Figures in plain language

The three figures separate a point-in-time balance sheet, a loss event, and a maturity mismatch; all amounts still come from the illustrative Table 1.

<figure>
  <svg role="img" aria-labelledby="fig-bank-leverage-title-en fig-bank-leverage-desc-en" viewBox="0 0 440 230" width="100%">
    <title id="fig-bank-leverage-title-en">Of 1,000 yuan of assets, 940 is debt and 60 is equity</title>
    <desc id="fig-bank-leverage-desc-en">A horizontal stacked bar: total assets 1,000 yuan, liabilities 940 or 94%, equity 60 or 6%; equity multiplier 16.7 times. Amounts are illustrative.</desc>
    <text x="20" y="24" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Assets 1,000: 94% funded by liabilities, only 6% by equity</text>
    <rect x="50" y="64" width="282" height="54" fill="var(--accent)" opacity="0.55"/>
    <rect x="332" y="64" width="18" height="54" fill="var(--gold)" opacity="0.85"/>
    <text x="190" y="96" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Liabilities 940 (94%)</text>
    <text x="360" y="86" font-size="9" fill="var(--gold)" font-family="inherit">Equity</text>
    <text x="360" y="101" font-size="9" fill="var(--gold)" font-family="inherit">60 (6%)</text>
    <line x1="50" y1="132" x2="350" y2="132" stroke="var(--border)" stroke-width="1"/>
    <text x="50" y="154" font-size="9" fill="var(--muted)" font-family="inherit">Each yuan of assets: 0.94 liabilities and 0.06 equity.</text>
    <text x="50" y="174" font-size="9" fill="var(--muted)" font-family="inherit">Equity multiplier = 1,000 ÷ 60 ≈ 16.7: a 6% asset shortfall wipes out equity.</text>
    <text x="20" y="216" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">Unit: yuan; Table 1 illustrative assumptions, not any real bank.</text>
  </svg>
  <figcaption>Figure 2: Funding-share data for 1,000 yuan of assets: liabilities are 940 or 94%, and equity is 60 or 6%; the equity multiplier is about 16.7. Unit: yuan; figures are Table 1 illustrative assumptions, not any real bank.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-equity-erosion-title-en fig-equity-erosion-desc-en" viewBox="0 0 440 250" width="100%">
    <title id="fig-equity-erosion-title-en">A 70 yuan loan loss turns 60 yuan of equity into -10</title>
    <desc id="fig-equity-erosion-desc-en">The first bar is equity of 60; the middle bar is a 70 loan loss downward; the last bar is equity of -10. Liabilities stay at 940 while assets fall from 1,000 to 930; a 7% asset loss wipes out all equity.</desc>
    <text x="20" y="24" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Assets fall 7%; equity turns negative</text>
    <line x1="40" y1="180" x2="410" y2="180" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="70" y="120" width="60" height="60" fill="var(--accent)" opacity="0.65"/>
    <rect x="205" y="180" width="60" height="70" fill="var(--gold)" opacity="0.65"/>
    <rect x="340" y="180" width="60" height="10" fill="var(--gold)" opacity="0.9"/>
    <g font-family="inherit" font-size="9.5" fill="var(--text)" text-anchor="middle">
      <text x="100" y="112">Equity 60</text><text x="235" y="174">Loss 70</text><text x="370" y="174">Equity −10</text>
    </g>
    <g font-family="inherit" font-size="9" fill="var(--muted)" text-anchor="middle">
      <text x="100" y="200">Before</text><text x="235" y="200">Loan loss</text><text x="370" y="200">After</text>
      <text x="220" y="235">Assets 1,000 → 930; liabilities stay 940; assets = liabilities + equity ⇒ 930 = 940 − 10</text>
    </g>
    <text x="20" y="248" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">Unit: yuan; Table 1 illustrative assumptions, not any real bank.</text>
  </svg>
  <figcaption>Figure 3: Loss boundary: a 100 yuan loan recovers only 30, a loss of 70; assets fall from 1,000 to 930, liabilities stay at 940, and equity falls from 60 to -10. The asset loss is about 7%, but all equity is wiped out. Unit: yuan; Table 1 illustrative assumptions.</figcaption></figure>

<figure>
  <svg role="img" aria-labelledby="fig-maturity-gap-title-en fig-maturity-gap-desc-en" viewBox="0 0 440 270" width="100%">
    <title id="fig-maturity-gap-title-en">Short deposits, long loans: the maturity gap</title>
    <desc id="fig-maturity-gap-desc-en">Sources on the left: 850 of demand deposits withdrawable at any time and 90 of interbank borrowings and other liabilities. Uses on the right: 15 cash and reserves, 760 loans, and 180 securities. Only 15 of cash stands against 850 of withdrawable deposits, while loans are repaid at maturity.</desc>
    <text x="20" y="24" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">850 of withdrawable deposits against 15 of cash</text>
    <rect x="20" y="52" width="150" height="52" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="32" y="70" font-size="9.5" font-weight="650" fill="var(--text)" font-family="inherit">Funding (short)</text>
    <text x="32" y="86" font-size="8.5" fill="var(--secondary)" font-family="inherit">Deposits 850: withdrawable</text>
    <text x="32" y="99" font-size="8.5" fill="var(--secondary)" font-family="inherit">Borrowings and other 90</text>
    <rect x="270" y="52" width="150" height="52" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="282" y="70" font-size="9.5" font-weight="650" fill="var(--text)" font-family="inherit">Uses (long)</text>
    <text x="282" y="86" font-size="8.5" fill="var(--secondary)" font-family="inherit">Cash and reserves 15</text>
    <text x="282" y="99" font-size="8.5" fill="var(--secondary)" font-family="inherit">Loans 760; securities 180</text>
    <line x1="170" y1="78" x2="270" y2="78" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M262 74 L270 78 L262 82" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <text x="220" y="70" font-size="8.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Maturity transformation</text>
    <rect x="20" y="128" width="400" height="40" rx="7" fill="var(--surface)" stroke="var(--border)"/>
    <text x="220" y="145" font-size="9.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Deposits can leave at any time; loans return only at maturity.</text>
    <text x="220" y="159" font-size="8.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Positive book equity can still coexist with a liquidity run.</text>
    <rect x="20" y="182" width="400" height="36" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"/>
    <text x="220" y="204" font-size="9.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Regulatory capital covers on- and off-balance-sheet activity: capital is a residual, not cash.</text>
    <text x="20" y="255" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">Unit: yuan; Table 1 illustrative assumptions, not any real bank.</text>
  </svg>
  <figcaption>Figure 4: Deposits of 850 can be withdrawn at any time; loans of 760 return only at maturity, while cash and reserves are 15. Positive book equity can still accompany a liquidity crisis caused by the maturity mismatch; regulatory capital covers on- and off-balance-sheet activity. Unit: yuan; Table 1 illustrative assumptions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-003-bank-capital-5-en-t wbf-fin-003-bank-capital-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-003-bank-capital-5-en-t">Bank capital to assets ratio: five countries (2014–2021)</title>
<desc id="wbf-fin-003-bank-capital-5-en-d">World Bank bank capital to assets ratio; complete annual observations for five countries from 2014 to 2021 (8 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,204.8 96.3,200.9 150.6,204.6 204.9,200.5 259.1,194.9 313.4,191.2 367.7,191.8 422.0,187.8"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,215.3 96.3,208.3 150.6,207.9 204.9,201.4 259.1,204.2 313.4,182.6 367.7,186.6 422.0,186.4"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,155.1 96.3,189.0 150.6,175.6 204.9,168.1 259.1,161.9 313.4,153.4 367.7,170.4 422.0,168.4"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,145.6 96.3,130.1 150.6,98.6 204.9,56.7 259.1,91.0 313.4,79.9 367.7,95.9 422.0,84.3"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,156.9 96.3,170.5 150.6,175.7 204.9,162.6 259.1,161.5 313.4,148.6 367.7,150.0 422.0,128.6"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">15.3 % of total assets</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">5.6 % of total assets</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2014</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2021</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">India</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Brazil</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Indonesia</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">Mexico</text>
</svg>
  <figcaption>Figure 5: Bank capital to assets ratio: five countries (2014–2021). Unit: % of total assets; sample: 5 countries, complete annual series from 2014 to 2021, 8 annual observations (China, India, Brazil, Indonesia, Mexico); Source: World Bank Open Data (FB.BNK.CAPA.ZS), see source [7]; reproducible data table: docs/data-verification/wb-fin-003-bank-capital.csv.</figcaption>
</figure>

<!-- kp-supplement:start -->
## Knowledge-point review

### bank balance sheet

**Definition**: A bank balance sheet lists assets, liabilities and capital: loans and securities are assets, deposits and borrowings are liabilities, and capital is the net buffer.

**Mechanism**: Banks fund long assets with short liabilities to earn a spread; asset quality, liquidity and capital adequacy determine solvency.

**Example**: For example, a bank takes 100 yuan of demand deposits, keeps 10 as reserves and lends 90, expanding both sides.

**Boundary**: The sheet is not static; rates, defaults, valuation and off-balance-sheet business change risk, and maturity mismatch can make book capital understate stress losses.

### deposits and loans

**Definition**: Deposits and loans are a bank's core business: deposits fund the bank, while loans create interest-earning assets and credit risk.

**Mechanism**: Banks earn spreads, fees and cross-selling; approval, collateral, maturity and pricing determine risk and return.

**Example**: For example, mortgage rates exceed deposit rates, and the spread covers funding, credit losses and operating costs.

**Boundary**: Deposits and loans are not simple money-moving; lending creates deposits that support further lending, while capital and liquidity rules cap scale and bad loans erode capital.

### credit creation

**Definition**: Credit creation occurs when a bank lends and simultaneously credits the borrower's deposit, expanding broad money.

**Mechanism**: It is constrained by reserves, capital, cash leakage, credit demand and regulation; repayment or securitisation shrinks or shifts money.

**Example**: For example, a 1 million yuan loan raises the borrower's deposit, and recipients' redeposits can support further lending.

**Boundary**: Banks cannot create credit without limit; weak capital, liquidity stress and defaults constrain it, and central banks control base money rather than each loan.

### bank capital

**Definition**: Bank capital is shareholders' equity and eligible capital instruments that absorb losses and keep the bank solvent under stress.

**Mechanism**: Capital adequacy compares capital with risk-weighted assets; retained earnings, issuance, subordinated debt and provisions shape it.

**Example**: For example, a 50 yuan loan loss wipes out a bank with only 40 yuan of capital, while a buffer absorbs it.

**Boundary**: More capital is not always better; excessive capital can constrain lending, risk weights and off-balance-sheet items distort ratios, and accounting and regulatory capital differ.

### maturity and liquidity transformation

**Definition**: Maturity transformation funds long assets with short liabilities; liquidity transformation turns liquid liabilities into less liquid assets.

**Mechanism**: Transformation creates credit and yield but also run and interest-rate risk; deposit insurance, lender-of-last-resort and liquidity rules mitigate it.

**Example**: For example, demand deposits can be withdrawn anytime yet fund 30-year mortgages; a mass withdrawal forces asset sales at discounts.

**Boundary**: Transformation is not risk-free arbitrage; larger mismatches increase stress fragility, and money funds or shadow banks may transform similarly with weaker backstops.
### Data and institutional check: bank balance sheet

Before using "bank balance sheet" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns assets and liabilities.

Third, the institutional boundary. reserves is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: bank balance sheet

Learning "bank balance sheet" should not stop at a definition. The real exercise is to separate it from "assets and liabilities": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "reserves" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of bank balance sheet still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind assets and liabilities reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "bank balance sheet" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "assets and liabilities" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: bank balance sheet, deposits and loans, credit creation

| Check | Question | Failure signal |
| --- | --- | --- |
| bank balance sheet | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| deposits and loans | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| credit creation | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Point-by-point knowledge check (FIN-M03)

This module registers 5 knowledge points: bank balance sheet; deposits and loans; credit creation; bank capital; maturity and liquidity transformation. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- bank balance sheet (linked articles: FIN-003, FIN-004, FIN-041): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- deposits and loans (linked articles: FIN-003, FIN-004, FIN-041): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- credit creation (linked articles: FIN-003, FIN-004, FIN-041): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- bank capital (linked articles: FIN-003, FIN-004, FIN-041): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- maturity and liquidity transformation (linked articles: FIN-003, FIN-004, FIN-041): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: Constraints on Credit Creation: Capital, Liquidity and Loan Demand (FIN-041), Bank Balance Sheets: Case Study on "Bank Balance Sheets" and "Deposits and Loans" (FIN-063), Bank Liquidity Risk and Deposit Runs: Asset Fire Sales, Funding Structure and Lender-of-Last-Resort Support (FIN-085).
- Prerequisite: Credit relationships (FIN-002).
- Follow-up: Deposits, lending and credit creation (FIN-004) and The Time Value of Money (FIN-009).
- Tool: The accounting equation (FIN-017) supplies the bookkeeping rule.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. **Concept check.** A bank takes a 200 yuan deposit and at the same time makes a 200 yuan loan. On which side of the balance sheet does each item appear?
2. **Calculation.** A bank has assets of 500 yuan and liabilities of 470 yuan. What is equity, and what is the equity multiplier? If assets are written down by 40 yuan, what does equity become?
3. **Conditions.** A bank has positive book equity, but depositors withdraw large amounts at the same time. Can the balance sheet alone show that the bank is safe?
4. **Source check (advanced).** In "Bank Balance Sheets", which claim does registered core source [1] ("Principles of Economics 3e, 27.3 The Role of Banks") support? State the claim and give two checks for the source's currency and definition.
5. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite: Credit relationships (FIN-002). Using the core concepts of "Bank Balance Sheets", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
6. **Key-point check.** In "Bank Balance Sheets", what is the definition of the knowledge point "bank balance sheet", and what mechanism does it describe?
7. **Boundary check.** How does "Bank Balance Sheets" describe the boundary of the knowledge point "bank balance sheet"? Give one example or counterexample from the article.
8. **Key-point check.** In "Bank Balance Sheets", what is the definition of the knowledge point "deposits and loans", and what mechanism does it describe?
9. **Boundary check.** How does "Bank Balance Sheets" describe the boundary of the knowledge point "deposits and loans"? Give one example or counterexample from the article.
10. **Key-point check.** In "Bank Balance Sheets", what is the definition of the knowledge point "credit creation", and what mechanism does it describe?
11. **Boundary check.** How does "Bank Balance Sheets" describe the boundary of the knowledge point "credit creation"? Give one example or counterexample from the article.

<details>
<summary>Suggested answers</summary>

**1.** The deposit is a liability (the bank owes the depositor); the loan is an asset (the borrower owes the bank).

**2.** Equity is `500 - 470 = 30` yuan; the equity multiplier is `500 ÷ 30 ≈ 16.7`; after the write-down equity is `30 - 40 = -10` yuan.

**3.** No. Demand deposits can be withdrawn at once while loans cannot be sold quickly, so positive book equity does not rule out a liquidity crisis; liquid assets, the deposit base and funding sources also matter.

**4.** Reference answer: source [1] is OpenStax, "Principles of Economics 3e, 27.3 The Role of Banks" (https://openstax.org/books/principles-economics-3e/pages/27-3-the-role-of-banks, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**5.** Reference answer: Prerequisite: Credit relationships (FIN-002). In light of the article's core idea: A bank balance sheet records a bank's assets, liabilities and owners' equity at a point in time and follows assets = liabilities + equity.  Also state the boundary or counterexample: Deposits are the bank's own money.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**6.** Reference answer — Definition: A bank balance sheet lists assets, liabilities and capital: loans and securities are assets, deposits and borrowings are liabilities, and capital is the net buffer. Mechanism: Banks fund long assets with short liabilities to earn a spread; asset quality, liquidity and capital adequacy determine solvency.

**7.** Reference answer — Boundary: The sheet is not static; rates, defaults, valuation and off-balance-sheet business change risk, and maturity mismatch can make book capital understate stress losses. Example: For example, a bank takes 100 yuan of demand deposits, keeps 10 as reserves and lends 90, expanding both sides.

**8.** Reference answer — Definition: Deposits and loans are a bank's core business: deposits fund the bank, while loans create interest-earning assets and credit risk. Mechanism: Banks earn spreads, fees and cross-selling; approval, collateral, maturity and pricing determine risk and return.

**9.** Reference answer — Boundary: Deposits and loans are not simple money-moving; lending creates deposits that support further lending, while capital and liquidity rules cap scale and bad loans erode capital. Example: For example, mortgage rates exceed deposit rates, and the spread covers funding, credit losses and operating costs.

**10.** Reference answer — Definition: Credit creation occurs when a bank lends and simultaneously credits the borrower's deposit, expanding broad money. Mechanism: It is constrained by reserves, capital, cash leakage, credit demand and regulation; repayment or securitisation shrinks or shifts money.

**11.** Reference answer — Boundary: Banks cannot create credit without limit; weak capital, liquidity stress and defaults constrain it, and central banks control base money rather than each loan. Example: For example, a 1 million yuan loan raises the borrower's deposit, and recipients' redeposits can support further lending.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-003-01"></div>

<div data-photo="PH-FIN-003-02"></div>

<div data-photo="PH-FIN-003-03"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | A bank balance sheet lists assets (loans, bonds, reserves) and liabilities (deposits), with net worth equal to assets minus liabilities; loans are assets and deposits are liabilities owed to customers. The same page states maturity transformation verbatim ("customers can withdraw funds quickly but many of the bank's assets like loans and bonds will only be repaid over years") and that loan losses erode equity ("A bank that is bankrupt will have a negative net worth, meaning its assets will be worth less than its liabilities."). Re-retrieved 2026-11-03 (200) and the reserve requirement is now registered verbatim: "The Federal Reserve requires that banks keep a certain percentage of depositors’ money on “reserve,” which means either in their vaults or at the Federal Reserve Bank." — required reserves are a percentage of deposits held in vaults or at a Federal Reserve Bank. The page never uses amortized, fair value, impairment or consolidation (asserted page by page). |
| [2] Board of Governors of the Federal Reserve System | The Federal Reserve's H.8 release reports commercial bank assets and liabilities by categories such as bank credit, securities, loans and leases, cash assets, deposits and borrowings. |
| [3] Bank for International Settlements | Basel III sets minimum capital standards for banks and requires them to maintain a stable funding profile in relation to their on- and off-balance sheet activities. |
| [4] OpenStax | The cost principle reads verbatim "The cost principle, also known as the historical cost principle, states that virtually everything the company owns or controls (assets) must be recorded at its value at the date of acquisition."; its exception reads verbatim "The primary exceptions to this historical cost treatment, at this time, are financial instruments, such as stocks and bonds, which might be recorded at their fair market value.", i.e. financial instruments such as stocks and bonds may carry fair market values; conservatism reads verbatim "Conservatism states that if there is uncertainty in a potential financial estimate, a company should err on the side of caution and report the most conservative amount. This would mean that any uncertain or estimated expenses/losses should be recorded, but uncertain or estimated revenues/gains should not.", so uncertain expenses and losses are recorded while uncertain gains are not. The words amortized cost, impairment and consolidation never appear in this section (asserted against the whole page), so those specific line-item names are not this source's, and bank regulatory capital and loan-loss allowances are not discussed by it. |
| [5] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Bank capital to assets ratio (%)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, World Bank to Tajikistan (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, World Bank to Cambodia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, World Bank to Malawi (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, World Bank to Afghanistan (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Employees-Top 60 Percent (%), Female” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "27.3 The Role of Banks." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/27-3-the-role-of-banks> (accessed 2026-10-30)
2. Board of Governors of the Federal Reserve System. "Assets and Liabilities of Commercial Banks in the United States (H.8)." <https://www.federalreserve.gov/releases/h8/current/default.htm> (accessed 2026-10-30)
3. Basel Committee on Banking Supervision. "Basel III: international regulatory framework for banks." Bank for International Settlements. <https://www.bis.org/bcbs/basel3.htm> (accessed 2026-10-30)
4. Franklin, Mitchell, Patty Graybeal, and Dixon Cooper. *Principles of Accounting, Volume 1: Financial Accounting*, “3.1 Describe Principles, Assumptions, and Concepts of Accounting and Their Relationship to Financial Statements.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-financial-accounting/pages/3-1-describe-principles-assumptions-and-concepts-of-accounting-and-their-relationship-to-financial-statements> (accessed 2026-11-03)
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
7. World Bank. *Bank capital to assets ratio (%) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FB.BNK.CAPA.ZS> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to total education, World Bank to Tajikistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.10_TJK.TOTA.AID.WB> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to total education, World Bank to Cambodia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.11_KHM.TOTA.AID.WB> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to total education, World Bank to Malawi (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.11_MWI.TOTA.AID.WB> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to total education, World Bank to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.13_AFG.TOTA.AID.WB> (accessed 2026-12-19)
12. World Bank. *Employees-Top 60 Percent (%), Female — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.2.Employee.T60> (accessed 2026-12-19)
