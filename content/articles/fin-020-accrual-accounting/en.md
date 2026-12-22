---
lang: en
title: Accrual Accounting
slug: accrual-accounting
summary: >-
  Accrual accounting recognizes revenue when earned and expenses when incurred,
  not when cash changes hands; it improves comparability across periods but
  relies on estimates, so profit and cash flow can diverge.
---

## Definition

Accrual accounting recognizes revenue when it is earned and expenses when they are incurred, rather than waiting for cash to be received or paid. It contrasts with cash-basis accounting; financial statements prepared under US generally accepted accounting principles (GAAP) or International Financial Reporting Standards (IFRS) are required to use the accrual basis.[1]

## Intuition

A service is completed in December but cash arrives in January, so the economic result belongs to December. Wages are incurred in December but paid in January, so that cost also belongs to December. Accrual accounting places transactions in the period where their economic substance occurs, making profit comparable across periods. The price is a need for accruals, deferrals and estimates.

## Formal expression

Revenue is recognized when goods or services are provided and the revenue is earned; expenses are recognized when incurred or matched with revenue.[1][2][3]

Accruals are items already earned or incurred but not yet settled in cash, such as accrued revenue and wages payable. Deferrals are items already settled in cash but not yet earned or incurred, such as unearned revenue and prepaid expenses. Adjusting entries reassign those receipts and payments to the period in which revenue is earned and expenses are incurred, so the books comply with the accrual basis.

## Conditions and limits

1. Reporting framework: this requirement binds only entities that **adopt** GAAP or IFRS - the page states verbatim "However, public or private companies using GAAP or IFRS must prepare their financial statements using the rules of accrual accounting." [1] and gives the basis verbatim as "Accrual-basis accounting prescribes that revenues and expenses must be recorded in the accounting period in which they were earned or incurred, no matter when cash receipts or payments occur." [1]. Companies outside that framework are not bound by the same sentence: firms that do not sell stock publicly are allowed verbatim to "Companies that do not sell stock publicly can use cash-basis instead of accrual-basis accounting for internal management purposes or because they are exempt from such requirements in agreements such as a bank loan." [1], and the cash method itself is described verbatim as "This method is most commonly used by small businesses that deal primarily in cash transactions." [1]. Tax reporting is not uniform either: verbatim "The Internal Revenue Service requires businesses to report using accrual-basis information when preparing tax returns.", and "companies with inventory must use accrual-based accounting for income tax purposes, though there are exceptions to the general rule" [1] - US tax reporting runs on accrual-basis information, inventory holders must use the accrual basis, and the general rule has exceptions.
2. Matching: expenses should be recognized in the same period as the related revenue; costs that cannot be matched directly are recognized when incurred. The page writes verbatim "Using the accrual method, we match cash inflows and the outflows required to generate them. We call this the matching principle." [1] and attributes both recognition principles to the accrual method verbatim as "the revenue recognition principle and the expense recognition principle (also known as the matching principle)" [1].
3. Estimates (**this article's own list**, not that page's claim): bad debts, returns, warranties, depreciation and impairment require estimates, and changes in estimates affect profit. The three retrieved pages (4.1, 4.2, 4.3) contain none of the word faces bad debt, uncollectible, warranty, depreciation, impairment, materiality or going concern once tags are stripped, so this list carries no citation marker.
4. Materiality (**this article's own**): immaterial items may be simplified, but materiality cannot be used to hide a significant misstatement. The three retrieved pages (4.1, 4.2, 4.3) contain none of the word faces bad debt, uncollectible, warranty, depreciation, impairment, materiality or going concern once tags are stripped; the word "material" that does appear on the page belongs to the licence boilerplate and is not a materiality principle.
5. Going concern (**this article's own**): accrual accounting assumes the business will continue operating, so assets are measured on a going-concern basis. The three retrieved pages (4.1, 4.2, 4.3) contain none of the word faces bad debt, uncollectible, warranty, depreciation, impairment, materiality or going concern once tags are stripped.
6. Cash flow still matters: when profit is recognized before cash arrives, receivables and cash-flow risk rise.

<figure>
  <svg role="img" aria-labelledby="fig-acc-title fig-acc-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-acc-title">Profit and cash for the same sale in two periods</title>
    <desc id="fig-acc-desc">Two clusters of zero-based bars at 0.015 pixels per yuan. December: accrual net income 7,000 (105 pixels tall) and net cash flow zero. January: net income zero and net cash flow 7,000 (105 pixels tall).</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="90" y="75" width="52" height="105" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="152" y="178" width="52" height="2" fill="var(--gold)" opacity="0.9"></rect>
    <rect x="250" y="178" width="52" height="2" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="312" y="75" width="52" height="105" fill="var(--gold)" opacity="0.9"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">Yuan (zero baseline, 0.015 px per yuan)</text>
      <text x="96" y="71">7,000</text>
      <text x="158" y="172">0</text>
      <text x="256" y="172">0</text>
      <text x="318" y="71">7,000</text>
      <text x="82" y="200">Dec: income / cash</text>
      <text x="242" y="200">Jan: income / cash</text>
      <text x="60" y="36">both periods total 7,000; only the recognition period differs</text>
    </g>
  </svg>
  <figcaption>Figure 1: a sale recognised in December and collected in January - net income of 7,000 yuan falls in December, the cash of 7,000 in January, and the two-period totals match (zero baseline, 0.015 pixels per yuan; the zero values are drawn as 2-pixel strips for visibility, not as heights). Amounts are teaching assumptions about timing, not any company's books.</figcaption>
</figure>

## Worked example

Teaching assumptions (not a real company; amounts in yuan): a service worth 10,000 is provided in December and collected in January; wages of 3,000 are incurred in December and paid in January.

| Period | Accrual revenue | Accrual expense | Net income | Net cash flow |
| --- | ---: | ---: | ---: | ---: |
| December | 10,000 | 3,000 | 7,000 | 0 |
| January | 0 | 0 | 0 | 7,000 |
| Total | 10,000 | 3,000 | 7,000 | 7,000 |

In December the company recognizes revenue of 10,000 and wage expense of 3,000, for net income of 7,000; it also records a receivable of 10,000 and wages payable of 3,000. In January it collects the cash and pays the wages, reducing the receivable and payable without recognizing revenue or expense again. Total profit and total cash flow are the same over the two months, but their timing differs.

## Common mistakes

**Accrual accounting ignores cash.** It still records cash receipts and payments, but also records accruals and deferrals so revenue and expense land in the right period.

**Revenue is recognized when cash is received.** A customer prepayment is a liability until the obligation is satisfied, not revenue.

**Accrual profit is always more accurate.** It depends on estimates and judgment and can be used to pull revenue forward or push expenses back.

**Every small business must use accrual accounting.** Tax rules and small-business reporting may allow cash basis; public financial statements generally require accrual.

**Profit equals cash flow.** Accruals make the two diverge in the short run, so both should be read together over time.

### Decision sheet: accrual accounting, revenue recognition and matching principle on one table

This reconciliation sheet does not start with “worth it” or “not worth it”. Ask when the cash flows occur, who bears which risk, and whether “accrual accounting” and “revenue recognition” share the same scope. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion.

The first line is accrual accounting: nominal or real, before or after tax, annualised or period value? Is the denominator principal, assets or income? “Accrual accounting ignores cash.” often comes from mixing two denominators. Write the interest basis, the fee convention and the start date before comparing yields.

The second line is the transmission from revenue recognition to matching principle: fees, tenor, liquidity or credit conditions change one cash flow first, then the result. Order the statement by date, not by percentage; cash arriving today and cash arriving in two days can be two different trades.

FIN-020: The third line is the worked example: copy the dates, amounts, interest basis and fee convention into one cash-flow table and recompute, then change one parameter to see whether the terminal value flips. If a cent is missing, find the date it belongs to; if the fee is charged on the gross balance rather than deducted from the net rate, the terminal value will be lower still.

FIN-020: The fourth line is the refutation: if the fee is charged on assets, the tenor is shortened, the credit spread widens or the liquidity discount grows, does the conclusion reverse? The switch point is the product boundary, not a slogan about the long run.

FIN-020: Put taxes and rights back in. Tax changes the ranking, fees change the terminal value, and early redemption, penalties and guarantees change executability. On one statement, nominal yield, after-tax yield and redemption value must be separate lines.

FIN-020: If only one line can survive, keep the date and amount of the matching principle cash flow: when it comes in, when it goes out, and who bears the loss first. Compress the rest, but not this line; it decides whether the trade can actually be executed.

FIN-020: This sheet is not a one-off exercise. Whenever a new number appears, return to the accrual accounting or matching principle cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

FIN-020: When archiving the sheet for “Accrual Accounting”, write the accrual accounting and matching principle headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

FIN-020: How to use the source: see the full citation at the end of the article. It supports the product definition or calculation convention, not a return promise. Cite author, title, year and access date in full, and do not treat an example number as a market quote.

## Boundary case: Accrual accounting puts 7,000 of profit in December and the cash in January

In December, revenue of 10,000 and wage expense of 3,000 produce net income of 7,000, but net cash flow is zero. In January, 10,000 is collected and 3,000 is paid, producing cash flow of 7,000 and profit of zero. If the customer pays only 8,000 and 2,000 becomes bad debt, December profit is still 7,000, but January records a 2,000 impairment and full-year profit falls to 5,000.

The conclusion reverses when collection is probable and the amount can be reliably estimated: December recognition is then appropriate. If consideration is variable or returns are large, both timing and amount must be adjusted. The boundary is that accrual accounting is not a licence to recognise revenue early; it requires matching, collectability and reviewable estimates. A gap between profit and cash flow is not automatically fraud, but it must be explained.

All numbers are teaching assumptions, not company books.

The accrual-cash gap also depends on balance-sheet changes. Recognised revenue raises receivables, lifting profit before cash arrives; accrued expenses raise payables, lowering profit before cash leaves. Linking profit, working capital and cash shows whether the gap is normal timing or a signal of weak revenue quality or understated expenses.

## Related

Prerequisites: The accounting equation (FIN-017) and The income statement (FIN-018). Follow-ups: The cash-flow statement (FIN-019) and earnings-quality analysis (INV-008). See also: Cost of Capital (FIN-016).
- Background: [5] IFRS Foundation; used only to check the concept and institutional convention, not to replace numbers in the body.
- Background entry points: [6][7]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Reading and review

Accrual accounting puts revenue and the costs incurred to earn it in the same period instead of following cash. Revenue recognition requires delivery and reliable measurement; matching pairs inventory cost, depreciation and warranty expense with revenue. Accruals therefore record timing differences: receivables, prepayments, payables and deferred revenue all change the mapping between profit and cash. Judge accrual quality by whether it reverses later and whether a real transaction supports it. Public references for the institutional definitions are cited [4]; all worked numbers are teaching assumptions.


## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Accrual Accounting: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Accrual Accounting — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Accrual Accounting: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Accrual accountin</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">g recognizes…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Accrual accounti</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ng recognizes</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">revenue when</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">earned and</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">expenses when…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Accrual accountin…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Accrual accounti</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ng recognizes</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">revenue when it</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">is earned and…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Teaching assumpti</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">ons (not a real…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Teaching assumpt</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ions (not a</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">real company;</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">amounts in</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">yuan): a service…</text>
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
  <figcaption>Figure 2: Accrual Accounting — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Accrual Accounting: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Accrual Accounting: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reporting framework: this</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">requirement binds only</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">entities that adopt GAAP or</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">IFRS - the page states…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Accrual accounting ignores</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">cash.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Accrual Accounting — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Accrual Accounting: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Accrual Accounting: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Accrual accounting</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">recognizes revenue…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reporting framework:</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">this requirement…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Accrual accounting ignores cash.</text>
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
  <figcaption>Figure 4: Accrual Accounting — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Concept check.** Under accrual accounting, when is revenue recognized?
2. **Calculation.** In December a company earns 50,000 of revenue and collects 40,000; it incurs 30,000 of expenses and pays 25,000. What are accrual net income and net cash flow?
3. **Conditions.** A company's credit sales are growing quickly, but it records no bad-debt allowance. What might be overstated, and what information should be added?
4. Explain the causal chain between “accrual accounting” and “revenue recognition” with the article's framework, and name one observable indicator.
5. In "Accrual Accounting": Change the base-case number to another value, recompute once, and explain the direction and size of the result.
6. **Counterfactual arithmetic.** Choose one key parameter in "Accrual Accounting", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
7. In "Accrual Accounting": **Figure reading.** Examine Figure 1, "the figure": explain in your own words what the two compared items or variables mean, and identify the detail most likely to be misread as causation.
8. **Source check (advanced).** In "Accrual Accounting", which claim does registered core source [1] ("Principles of Finance 2e, 4.1 Cash versus Accrual Accounting") support? State the claim and give two checks for the source's currency and definition.
9. **Cross-article synthesis (advanced).** The Related section notes: Prerequisites: The accounting equation (FIN-017) and The income statement (FIN-018). Follow-ups: The cash-flow statement (FIN-019) and earnings-quality analysis (INV-008). See also: Cost of Capital (FIN-016). Using the core concepts of "Accrual Accounting", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
10. **Concept check.** In 2–3 sentences, explain the core concept of "Accrual Accounting" and state one assumption or boundary.
11. **Figure check.** Read Figure 1 of "Accrual Accounting": Profit and cash for the same sale in two periods. Describe what it shows (object, unit or sample) and one relationship visible in it.

<details>
<summary>Suggested answers</summary>

**1.** In the period when the goods or services are provided and the revenue is earned, not when cash is collected.

**2.** Accrual net income = 50,000 - 30,000 = 20,000; net cash flow = 40,000 - 25,000 = 15,000.

**3.** Revenue, net income and receivables may be overstated. Assess customer credit quality, aging and the bad-debt allowance, and use operating cash flow to judge collection quality.

**8.** Reference answer: source [1] is OpenStax, "Principles of Finance 2e, 4.1 Cash versus Accrual Accounting" (https://openstax.org/books/principles-finance-2e/pages/4-1-cash-versus-accrual-accounting, accessed 2026-11-03), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**9.** Reference answer: Prerequisites: The accounting equation (FIN-017) and The income statement (FIN-018). Follow-ups: The cash-flow statement (FIN-019) and earnings-quality analysis (INV-008). See also: Cost of Capital (FIN-016). In light of the article's core idea: Accrual accounting recognizes revenue when it is earned and expenses when they are incurred, rather than waiting for cash to be received or paid.  Also state the boundary or counterexample: Accrual accounting ignores cash.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**10.** Reference answer: Accrual accounting recognizes revenue when it is earned and expenses when they are incurred, rather than waiting for cash to be received or paid.  Boundary or assumption: Accrual accounting ignores cash. 

**11.** Reference answer — Figure 1, "Profit and cash for the same sale in two periods". Caption: Figure 1: a sale recognised in December and collected in January - net income of 7,000 yuan falls in December, the cash of 7,000 in January, and the two-period totals match (zero baseline, 0.015 pixels per yuan; the zero values are drawn as 2-pixel strips for visibility, not as heights). Amounts are teaching assumptions about timing, not any company's books.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-020-01"></div>

<div data-photo="PH-FIN-020-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Registered verbatim (2026-11-03, curl 200, tag-stripped prose slice): the scope sentence "However, public or private companies using GAAP or IFRS must prepare their financial statements using the rules of accrual accounting."; the accrual basis definition "Accrual-basis accounting prescribes that revenues and expenses must be recorded in the accounting period in which they were earned or incurred, no matter when cash receipts or payments occur."; who typically uses the cash method "This method is most commonly used by small businesses that deal primarily in cash transactions."; the private-company allowance "Companies that do not sell stock publicly can use cash-basis instead of accrual-basis accounting for internal management purposes or because they are exempt from such requirements in agreements such as a bank loan."; the two tax sentences "The Internal Revenue Service requires businesses to report using accrual-basis information when preparing tax returns." and "companies with inventory must use accrual-based accounting for income tax purposes, though there are exceptions to the general rule"; the matching principle "Using the accrual method, we match cash inflows and the outflows required to generate them. We call this the matching principle." and the attribution of both recognition principles "the revenue recognition principle and the expense recognition principle (also known as the matching principle)". The body therefore narrows "GAAP/IFRS must use accrual" to entities that adopt those frameworks, keeping the page's own exceptions and the non-distributed-company allowance. Word-face measurement on 4.1, 4.2 and 4.3 shows none of bad debt, uncollectible, warranty, depreciation, impairment, materiality or going concern, so the estimates list, materiality and going concern are now labelled this article's own and carry no citation marker ("material" on the page is licence boilerplate meaning source material). |
| [2] OpenStax | The income statement elements are revenues, expenses, gains and losses; revenue minus expenses equals net income or net loss; accrual accounting reflects the period transactions affect rather than when cash flows. |
| [3] OpenStax | Revenue is recognized in the period earned; expenses are costs incurred to provide goods or services and reduce the value of the business. |
| [4] OpenStax | Used to check the public definition or institutional background for “accrual accounting” and “revenue recognition”; all worked numbers remain teaching assumptions. |
| [5] IFRS Foundation | Background and institutional entry point only; used to check the historical origin or official convention behind the concept. Numbers in the body still follow the original sources. |
| [6] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [8] World Bank | The World Bank Open Data indicator “Grants and other revenue (current LCU)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Grants and other revenue (% of revenue)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Social contributions (% of revenue)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Revenue, excluding grants (current LCU)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “4.1 Cash versus Accrual Accounting.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/4-1-cash-versus-accrual-accounting> (accessed 2026-11-03)
2. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “4.2 Economic Basis for Accrual Accounting.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/4-2-economic-basis-for-accrual-accounting> (accessed 2026-11-03)
3. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “4.3 How Does a Company Recognize a Sale and an Expense?” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/4-3-how-does-a-company-recognize-a-sale-and-an-expense> (accessed 2026-11-03)
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. IFRS Foundation. *IAS 1: Presentation of Financial Statements*. IFRS Foundation. <https://www.ifrs.org/issued-standards/list-of-standards/ias-1-presentation-of-financial-statements/> (accessed 2026-11-25)
6. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
7. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
8. World Bank. *Grants and other revenue (current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.REV.GOTR.CN> (accessed 2026-12-19)
9. World Bank. *Grants and other revenue (% of revenue) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.REV.GOTR.ZS> (accessed 2026-12-19)
10. World Bank. *Social contributions (% of revenue) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.REV.SOCL.ZS> (accessed 2026-12-19)
11. World Bank. *Revenue, excluding grants (current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.REV.XGRT.CN> (accessed 2026-12-19)
