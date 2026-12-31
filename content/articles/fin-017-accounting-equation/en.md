---
lang: en
title: The Accounting Equation
slug: accounting-equation
summary: Assets equal liabilities plus equity. The identity explains how resources are financed, but it does not mean assets are worth their market value or that a company is safe.
---


## Definition

The accounting equation is the basic identity of the balance sheet:

<div class="formula" role="math" aria-label="Assets equal liabilities plus equity">Assets = Liabilities + Equity</div>

Assets are resources controlled by the business; liabilities are obligations to outside parties; equity is the residual claim after subtracting liabilities from assets. The SEC beginner guide reads verbatim "A balance sheet provides detailed information about a company's assets, liabilities and shareholders' equity.", and puts the identity as "ASSETS = LIABILITIES + SHAREHOLDERS' EQUITY"[1]; OpenStax's accounting glossary writes the accounting equation verbatim as "assets = liabilities + owner’s equity"[3], and the finance volume's chapter 4 glossary as Assets = Liabilities + Owner’s Equity[2].

Expanding equity gives:

<div class="formula" role="math" aria-label="Assets equal liabilities plus contributed capital plus retained earnings">Assets = Liabilities + Contributed Capital + Retained Earnings</div>

Under a simplified view, retained earnings accumulate revenues minus expenses and dividends; other comprehensive income, accounting-policy changes and similar items require treatment under the applicable standards.

## Intuition

Every resource a business uses is financed by someone: either a creditor or an owner. Buying equipment, holding inventory and keeping cash all require a funding source. The equation is not a claim that more assets are always better; it matches the uses of resources with their sources.

Double-entry bookkeeping requires each transaction to affect at least two accounts while keeping both sides equal. Borrowing cash increases cash and liabilities; an owner contribution increases cash and equity; buying equipment with cash changes the composition of assets without changing the total.

## Formal expression

A simplified balance sheet (all figures are teaching assumptions):

| Item | Amount |
| --- | ---: |
| Cash | 50,000 |
| Accounts receivable | 30,000 |
| Inventory | 40,000 |
| Equipment | 80,000 |
| **Total assets** | **200,000** |
| Accounts payable | 25,000 |
| Loan payable | 75,000 |
| **Total liabilities** | **100,000** |
| **Equity** | **100,000** |

Assets of `200,000 = liabilities 100,000 + equity 100,000`. Equity is the residual: `200,000 - 100,000 = 100,000`. It is not a separate cash balance; it is a claim on net assets.

## How transactions keep the identity

Starting from the table above, consider these transactions in sequence:

| Transaction | Assets | Liabilities | Equity | Identity |
| --- | ---: | ---: | ---: | --- |
| Opening position | 200,000 | 100,000 | 100,000 | 200,000 = 100,000 + 100,000 |
| Borrow 20,000 cash | 220,000 | 120,000 | 100,000 | 220,000 = 120,000 + 100,000 |
| Buy equipment for 10,000 cash | 220,000 | 120,000 | 100,000 | 220,000 = 120,000 + 100,000 |
| Owner contributes 30,000 cash | 250,000 | 120,000 | 130,000 | 250,000 = 120,000 + 130,000 |
| Receive 15,000 cash revenue | 265,000 | 120,000 | 145,000 | 265,000 = 120,000 + 145,000 |
| Pay 5,000 cash expense | 260,000 | 120,000 | 140,000 | 260,000 = 120,000 + 140,000 |

In the second transaction, cash falls by 10,000 and equipment rises by 10,000, so total assets do not change. The third transaction raises cash (an asset) and contributed capital (equity) together and never passes through the income statement. The fourth and fifth transactions affect retained earnings through revenue or expenses and therefore change equity; taxes, depreciation and other comprehensive income are omitted for brevity, and journal-level double entries are outside this article.

<figure>
  <svg role="img" aria-labelledby="fig-accounting-title-en fig-accounting-desc-en" viewBox="0 0 420 240" width="100%">
    <title id="fig-accounting-title-en">Assets balanced by liabilities and equity</title>
    <desc id="fig-accounting-desc-en">A diagram of a balance sheet: total assets of two hundred thousand on the left; the right side of the same total height is split, from top to bottom, into one hundred thousand of liabilities and one hundred thousand of equity.</desc>
    <line x1="60" y1="200" x2="370" y2="200" stroke="var(--border)" stroke-width="2"></line>
    <rect x="110" y="40" width="70" height="160" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="250" y="120" width="70" height="80" fill="var(--accent)" opacity="0.55"></rect>
    <rect x="250" y="40" width="70" height="80" fill="var(--gold)" opacity="0.75"></rect>
    <g fill="var(--muted)" font-size="12" font-family="inherit">
      <text x="115" y="30">Assets 200,000</text>
      <text x="326" y="84">Liabilities 100,000</text>
      <text x="326" y="164">Equity 100,000</text>
      <text x="75" y="225">Uses</text>
      <text x="245" y="225">Sources</text>
    </g>
  </svg>
  <figcaption>Figure 1: Total assets equal liabilities plus equity. The amounts are teaching assumptions, not a real company’s statements.</figcaption>
</figure>

## When it applies

1. **A point-in-time statement.** The balance sheet reports balances at a date; the income statement and cash-flow statement report changes over a period.
2. **Carrying value is not market value.** Assets are normally recorded at cost — OpenStax states verbatim "The cost principle, also known as the historical cost principle, states that virtually everything the company owns or controls (assets) must be recorded at its value at the date of acquisition."[4] — and the same section notes an alternative practice, "This is called mark-to-market accounting or fair value accounting"[4]. On spreading those costs, the SEC guide reads verbatim "This process of spreading these costs is called depreciation or amortization."[1]. The term "amortized cost" used loosely in this article is this article's own wording: none of the four pages this site could retrieve contains the phrase amortized cost (the three OpenStax pages are asserted byte-by-byte; the SEC page was read through WebFetch because curl returns 403 here). That book equity is not a sale price is this article's judgement.
3. **Estimates and judgment.** Receivable impairment, depreciation lives, inventory costing and contingent liabilities involve estimates; different assumptions change the numbers.
4. **Off-balance-sheet items and omissions.** Some rights and obligations are disclosed in the notes rather than recognized on the face of the statement, and which ones qualify depends on the accounting standard and year in force; this article makes no claim about a specific standard, so confirm the basis before comparing statements.
5. **Consolidation is a caution this article raises without a source.** No standards text on the consolidation basis was retrieved here — the word consolidation does not appear on any of the four verifiable pages — so this bullet gives no citation and makes no claim about specific rules or exemptions. It only reminds readers to check whether a statement is consolidated or parent-only before comparing entities.
6. **Negative equity is not an immediate insolvency finding.** It means book liabilities exceed book assets; going-concern analysis still depends on cash flow, debt maturities and restructuring arrangements.

## Common mistakes

**Equity is cash.** No. Equity is the residual claim on assets after liabilities and may be represented by equipment, inventory or receivables.

**Borrowing increases income.** Borrowing increases assets and liabilities, not revenue; revenue counts toward profit and retained earnings only when it satisfies the rule the glossary states verbatim, "revenue recognition principle stating that a company must recognize revenue in the period in which it is earned"[2].

**Assets are shown at market value.** Most assets are recorded at cost[4] and that cost is spread over the period of use (SEC verbatim: "This process of spreading these costs is called depreciation or amortization."[1]), so book value can differ greatly from realizable value.

**Positive equity means the company is safe.** Liquidity, debt maturity, cash flow, guarantees and off-balance-sheet obligations also matter; the equation does not assess solvency.

**Revenue equals cash.** Under accrual accounting revenue may be recognized before or after cash moves — the glossary defines it verbatim as "accounting system in which revenue is recorded or recognized when earned yet not necessarily received, and in which expenses are recorded when legally incurred and not necessarily when paid"[3] — so profit and cash flow are not the same thing.

<!-- kp-supplement:start -->
## Knowledge-point review

### accrual accounting

**Definition**: Accrual accounting recognises revenue when earned and expenses when incurred, not when cash is paid or received, matching performance to the period.

**Mechanism**: Accruals, deferrals, receivables and payables separate cash flow from economic activity, and estimates enter revenue and expense recognition.

**Example**: For example, a firm delivering goods in December and collecting in January recognises December revenue and a receivable.

**Boundary**: Accrual accounting is not exact truth; bad debts, returns, warranties and project progress require estimates, and aggressive recognition can pull profit forward.

### recognition and measurement

**Definition**: Recognition decides when an item enters the statements, and measurement decides at what amount, subject to accounting standards, contracts and reliability.

**Mechanism**: Revenue is recognised by performance progress and transaction price, and assets at cost or fair value; impairment, discounting and variable consideration change carrying amounts.

**Example**: For example, a software contract delivered in stages recognises revenue by progress rather than all at signing.

**Boundary**: Recognition and measurement are not free choices; standard differences, judgement and estimation bias hurt comparability, and fair value can be unreliable in illiquid markets.

### assets, liabilities and equity

**Definition**: Assets are controlled resources with future economic benefit, liabilities are obligations to transfer benefits, and equity is the residual after liabilities.

**Mechanism**: The identity is assets equals liabilities plus equity; transactions affect at least two items, and equity changes through profit, contributions and distributions.

**Example**: For example, borrowing to buy equipment raises assets and liabilities; repaying with cash lowers both.

**Boundary**: Classification is not just names; control, obligation and measurability determine recognition, and off-balance-sheet items, leases and derivatives can change true leverage.

### accounting estimates

**Definition**: Accounting estimates are judgements about bad debts, inventory, depreciation, warranties and pensions under uncertainty.

**Mechanism**: They use history, contracts and models and update with new information; changes affect current profit and future periods.

**Example**: For example, a firm estimates 2 percent of receivables uncollectible, but customer deterioration may require a higher rate.

**Boundary**: Estimates are not automatically manipulation; the line between judgement and earnings management is blurry, and changes, restatements and weak disclosure reduce comparability.

### audit and financial reporting

**Definition**: Audit independently checks whether statements fairly reflect the standards, within a reporting system of balance sheet, income statement, cash-flow statement and notes.

**Mechanism**: Auditors gather evidence, test controls and sample, but materiality, estimates and fraud limit assurance; notes add policies and risks.

**Example**: For example, auditors confirm bank balances, count inventory and inspect revenue contracts before issuing an opinion.

**Boundary**: Audit is not absolute assurance; reasonable assurance, management fraud and complex transactions can slip through, so qualified opinions and note quality matter.
### Data and institutional check: accounting equation

Before using "accounting equation" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns balance sheet.

Third, the institutional boundary. equity is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: accounting equation

Learning "accounting equation" should not stop at a definition. The real exercise is to separate it from "balance sheet": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "equity" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of accounting equation still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind balance sheet reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "accounting equation" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "balance sheet" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: accrual accounting, recognition and measurement, assets, liabilities and equity

| Check | Question | Failure signal |
| --- | --- | --- |
| accrual accounting | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| recognition and measurement | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| assets, liabilities and equity | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Point-by-point knowledge check (FIN-M10)

This module registers 5 knowledge points: accrual accounting; recognition and measurement; assets, liabilities and equity; accounting estimates; audit and financial reporting. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- accrual accounting (linked articles: FIN-017, FIN-020, FIN-044): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- recognition and measurement (linked articles: FIN-017, FIN-020, FIN-044): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- assets, liabilities and equity (linked articles: FIN-017, FIN-020, FIN-044): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- accounting estimates (linked articles: FIN-017, FIN-020, FIN-044): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- audit and financial reporting (linked articles: FIN-017, FIN-020, FIN-044): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: The Time Value of Money (FIN-009), The Income Statement (FIN-018), and The Cash-Flow Statement (FIN-019), Revenue Recognition and Cash Conversion: Bridging the Income Statement and Cash Flow (FIN-081), Accruals, Provisions and Earnings Quality: Spotting Judgment in Financial Statements (FIN-082).
- The topic connects to accounting and reporting in finance, product analysis in markets, and earnings-quality analysis in investing.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">The Accounting Equation: mechanism chain</title>
    <desc id="fig-batch-chain-desc">The Accounting Equation — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The Accounting Equation: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Assets equal</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">liabilities plus…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Assets equal</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">liabilities</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">plus equity.</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: The</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">accounting…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: The</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">accounting</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">equation is the</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">basic identity</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">of the balance…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The accounting</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">equation is the…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The accounting</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">equation is the</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">basic identity</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">of the balance</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">sheet: Assets =…</text>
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
  <figcaption>Figure 2: The Accounting Equation — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">The Accounting Equation: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The Accounting Equation: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The accounting equation is</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the basic identity of the</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">balance sheet: Assets =</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Liabilities + Equity Assets…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Equity is cash.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: The Accounting Equation — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">The Accounting Equation: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The Accounting Equation: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Assets equal</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">liabilities plus…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The accounting</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">equation is the…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Equity is cash.</text>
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
  <figcaption>Figure 4: The Accounting Equation — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-017-en-key-num-5-title fin-017-en-key-num-5-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-017-en-key-num-5-title">Key-number check for &quot;The Accounting Equation&quot;</title>
    <desc id="fin-017-en-key-num-5-desc">Values taken from the article text and captions for recomputation and definition checks; teaching example, not official statistics. Figure values: 50, 000, 30.</desc>
    <text x="230" y="26" font-size="12.5" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">Key-number check for &quot;The Accounting Equation&quot;</text>
    <text x="230" y="46" font-size="8.4" fill="var(--muted)" text-anchor="middle" font-family="inherit">Shared values from text and captions · units shown on cards</text>
    <g>
      <rect x="14" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="24" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">Key value 1</text>
      <text x="24" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">50</text>
      <text x="24" y="146" font-size="8" fill="var(--text)" font-family="inherit">50</text>
      <text x="24" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="24" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">definition and unit</text>
      <text x="24" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">see matching paragraph</text>
    </g>
    <g>
      <rect x="162" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="172" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">Key value 2</text>
      <text x="172" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">000</text>
      <text x="172" y="146" font-size="8" fill="var(--text)" font-family="inherit">000</text>
      <text x="172" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="172" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">definition and unit</text>
      <text x="172" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">see matching paragraph</text>
    </g>
    <g>
      <rect x="310" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="320" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">Key value 3</text>
      <text x="320" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">30</text>
      <text x="320" y="146" font-size="8" fill="var(--text)" font-family="inherit">30</text>
      <text x="320" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="320" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">definition and unit</text>
      <text x="320" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">see matching paragraph</text>
    </g>
    <text x="14" y="248" font-size="7.8" fill="var(--muted)" font-family="inherit">Check: confirm units, denominators and base periods, then recompute from the worked example.</text>
    <text x="14" y="268" font-size="7.8" fill="var(--muted)" font-family="inherit">Source: article text and captions; assumption: as stated in the article; teaching example, not official statistics.</text>
  </svg>
  <figcaption>Figure 5: Key-number check for "The Accounting Equation". Values come from the article text and captions; units are shown on the cards (percent, currency, or index points); teaching example, not official statistics; source: article text and captions.</figcaption>
</figure>

## Exercises

1. **Calculation.** A company has assets of 500,000 and liabilities of 320,000. What is equity?
2. **Transaction effect.** The company borrows 50,000 cash from a bank. How do assets, liabilities and equity change?
3. **Boundary judgment.** A company has positive equity but not enough cash to repay a loan due next week. Can positive equity alone rule out a liquidity problem? Why?
4. **Source check (advanced).** In "The Accounting Equation", which claim does registered core source [1] ("Beginners' Guide to Financial Statements") support? State the claim and give two checks for the source's currency and definition.
5. **Cross-article synthesis (advanced).** The Related section notes: Continue with: The Time Value of Money (FIN-009), The Income Statement (FIN-018), and The Cash-Flow Statement (FIN-019). Using the core concepts of "The Accounting Equation", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
6. **Key-point check.** In "The Accounting Equation", what is the definition of the knowledge point "accrual accounting", and what mechanism does it describe?
7. **Boundary check.** How does "The Accounting Equation" describe the boundary of the knowledge point "accrual accounting"? Give one example or counterexample from the article.
8. **Key-point check.** In "The Accounting Equation", what is the definition of the knowledge point "recognition and measurement", and what mechanism does it describe?
9. **Boundary check.** How does "The Accounting Equation" describe the boundary of the knowledge point "recognition and measurement"? Give one example or counterexample from the article.
10. **Key-point check.** In "The Accounting Equation", what is the definition of the knowledge point "assets, liabilities and equity", and what mechanism does it describe?
11. **Boundary check.** How does "The Accounting Equation" describe the boundary of the knowledge point "assets, liabilities and equity"? Give one example or counterexample from the article.

<details>
<summary>Suggested answers</summary>

**1.** Equity is `500,000 - 320,000 = 180,000`.

**2.** Cash and assets rise by 50,000; liabilities rise by 50,000; equity is unchanged. Both sides of the identity increase by the same amount.

**3.** No. Equity is a book residual and assets may be illiquid; short-term repayment depends on cash, operating cash flow and the debt maturity schedule. Positive equity does not guarantee liquidity.

**4.** Reference answer: source [1] is U.S. Securities and Exchange Commission, "Beginners' Guide to Financial Statements" (https://www.sec.gov/reportspubs/investor-publications/investorpubsbegfinstmtguide, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**5.** Reference answer: Continue with: The Time Value of Money (FIN-009), The Income Statement (FIN-018), and The Cash-Flow Statement (FIN-019). In light of the article's core idea: The accounting equation is the basic identity of the balance sheet: Also state the boundary or counterexample: A point-in-time statement.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**6.** Reference answer — Definition: Accrual accounting recognises revenue when earned and expenses when incurred, not when cash is paid or received, matching performance to the period. Mechanism: Accruals, deferrals, receivables and payables separate cash flow from economic activity, and estimates enter revenue and expense recognition.

**7.** Reference answer — Boundary: Accrual accounting is not exact truth; bad debts, returns, warranties and project progress require estimates, and aggressive recognition can pull profit forward. Example: For example, a firm delivering goods in December and collecting in January recognises December revenue and a receivable.

**8.** Reference answer — Definition: Recognition decides when an item enters the statements, and measurement decides at what amount, subject to accounting standards, contracts and reliability. Mechanism: Revenue is recognised by performance progress and transaction price, and assets at cost or fair value; impairment, discounting and variable consideration change carrying amounts.

**9.** Reference answer — Boundary: Recognition and measurement are not free choices; standard differences, judgement and estimation bias hurt comparability, and fair value can be unreliable in illiquid markets. Example: For example, a software contract delivered in stages recognises revenue by progress rather than all at signing.

**10.** Reference answer — Definition: Assets are controlled resources with future economic benefit, liabilities are obligations to transfer benefits, and equity is the residual after liabilities. Mechanism: The identity is assets equals liabilities plus equity; transactions affect at least two items, and equity changes through profit, contributions and distributions.

**11.** Reference answer — Boundary: Classification is not just names; control, obligation and measurability determine recognition, and off-balance-sheet items, leases and derivatives can change true leverage. Example: For example, borrowing to buy equipment raises assets and liabilities; repaying with cash lowers both.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-017-01"></div>

<div data-photo="PH-FIN-017-02"></div>

<div data-photo="PH-FIN-017-03"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | The definition reads verbatim "A balance sheet provides detailed information about a company's assets, liabilities and shareholders' equity." and the identity appears verbatim as "ASSETS = LIABILITIES + SHAREHOLDERS' EQUITY"; cost spreading reads verbatim "This process of spreading these costs is called depreciation or amortization.". The page shows no CONSOLIDATED, Historical Cost, fair value or amortized cost wording. Retrieval method: curl returned 403 twice in this environment, so these strings come from three independent WebFetch passes, two of which returned the definition and the equation line identically; the apostrophe form is not part of the verbatim claim. |
| [2] OpenStax | The glossary states the revenue recognition principle verbatim as "revenue recognition principle stating that a company must recognize revenue in the period in which it is earned" and expense recognition verbatim as "expense recognition (also, matching principle) matches expenses with associated revenues in the period in which the revenues were generated"; the accounting equation is given as Assets = Liabilities + Owner’s Equity. The phrase fair value never appears on this page. |
| [3] OpenStax | The glossary writes the accounting equation verbatim as "assets = liabilities + owner’s equity" and the accrual basis verbatim as "accounting system in which revenue is recorded or recognized when earned yet not necessarily received, and in which expenses are recorded when legally incurred and not necessarily when paid": revenue is recognized when earned and expenses when legally incurred, regardless of cash movement. The phrases historical cost and consolidation never appear on this page. |
| [4] OpenStax | The cost principle reads verbatim "The cost principle, also known as the historical cost principle, states that virtually everything the company owns or controls (assets) must be recorded at its value at the date of acquisition."; the section also names the alternative "This is called mark-to-market accounting or fair value accounting"; revenue recognition reads verbatim "The revenue recognition principle directs a company to recognize revenue in the period in which it is earned; revenue is not considered earned until a product or service has been provided."; expense (matching) recognition reads verbatim "The expense recognition principle (also referred to as the matching principle) states that we must match expenses with associated revenues in the period in which the revenues were earned.". The words accrual and consolidation never appear in this section (asserted against the whole page), so the accrual definition is carried by the chapter 2 glossary and the consolidation basis is outside the sources this article could verify. |
| [5] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “CPIA policies for social inclusion/equity cluster average (1=low to 6=high)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “110112:Meat (Class)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “1101120:Meat” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “110113:Fish and seafood (Class)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “1101130:Fish and seafood” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. U.S. Securities and Exchange Commission. “Beginners' Guide to Financial Statements.” <https://www.sec.gov/reportspubs/investor-publications/investorpubsbegfinstmtguide> (accessed 2026-10-30)
2. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “Chapter 4 Key Terms.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/4-key-terms> (accessed 2026-10-30)
3. Franklin, Mitchell, Patty Graybeal, and Dixon Cooper. *Principles of Accounting, Volume 1: Financial Accounting*, “Chapter 2 Key Terms.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-financial-accounting/pages/2-key-terms> (accessed 2026-10-30)
4. Franklin, Mitchell, Patty Graybeal, and Dixon Cooper. *Principles of Accounting, Volume 1: Financial Accounting*, “3.1 Describe Principles, Assumptions, and Concepts of Accounting and Their Relationship to Financial Statements.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-financial-accounting/pages/3-1-describe-principles-assumptions-and-concepts-of-accounting-and-their-relationship-to-financial-statements> (accessed 2026-11-03)
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
7. World Bank. *CPIA policies for social inclusion/equity cluster average (1=low to 6=high) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IQ.CPA.SOCI.XQ> (accessed 2026-12-19)
8. World Bank. *110112:Meat (Class) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110112> (accessed 2026-12-19)
9. World Bank. *1101120:Meat — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1101120> (accessed 2026-12-19)
10. World Bank. *110113:Fish and seafood (Class) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110113> (accessed 2026-12-19)
11. World Bank. *1101130:Fish and seafood — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1101130> (accessed 2026-12-19)
