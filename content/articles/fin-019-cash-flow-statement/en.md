---
lang: en
title: The Cash-Flow Statement
slug: cash-flow-statement
summary: >-
  The cash-flow statement reports cash receipts and payments over a period in
  operating, investing and financing activities, and reconciles net income to
  operating cash flow under the indirect method; it complements the income
  statement but does not by itself establish a company's value.
---

## Definition

The cash-flow statement reports a company's cash inflows and outflows over a period, classifies them as operating, investing or financing activities, and explains the change in cash from the opening to the closing balance.[1][2]

## Intuition

The income statement recognizes revenue and expenses on an accrual basis, but cash may arrive late or be paid early. The cash-flow statement translates profit into actual cash movement: start with net income, remove non-cash items such as depreciation, and adjust for changes in receivables, inventory and payables.

## Formal expression

<div class="formula" role="math" aria-label="Ending cash equals beginning cash plus operating, investing and financing cash flows">Ending cash = Beginning cash + Operating cash flow + Investing cash flow + Financing cash flow</div>

Under the indirect method, operating cash flow = net income + non-cash expenses - increases in working capital (+ decreases in working capital), with gains and losses on disposal of long-term assets removed (their cash proceeds belong in investing). Investing cash flow mainly covers purchases and sales of long-term assets; financing cash flow mainly covers borrowing, repaying debt, issuing shares and paying dividends.[2][3]

## Conditions and limits

1. A period statement: it shows cash receipts and payments over a period, not the full position at the end.
2. Classification: the OpenStax 16.2 examples classify interest and dividend revenue and interest expense as operating, and dividend distributions as financing.[2] The page does not compare GAAP with IFRS. **This article adds the cross-standard caution**: align the classification of interest and dividends before comparing statements.
3. Non-cash transactions: buying assets with shares or converting debt into equity does not enter the cash totals. 16.3 states verbatim that such transactions may be disclosed "either as a notation at the bottom of the statement of cash flow, or in the notes to the financial statements."[3] The decision case in 16.2 says that the example company's policy is a separate statement after the cash-flow statement.[2]
4. The indirect method reconciles from net income and links naturally to the income statement; the direct method lists cash receipts and payments directly.
5. Cash definition: restricted cash, foreign-currency cash and exchange-rate effects need separate consideration. **This item is the article's own**: neither 16.2 nor 16.3 discusses restricted cash, foreign-currency cash or exchange-rate effects on cash equivalents.
6. Operating cash flow is not free cash flow; the page gives the arithmetic verbatim: "Free cash flow is calculated as cash flow from operating activities, reduced by capital expenditures, the value for which is normally obtained from the investing section of the statement of cash flows." [2], which matches our "deducts capital expenditure".

## Worked example

Continuing the income-statement example (teaching assumptions, amounts in yuan, not a real company):

| Item | Amount (yuan) |
| --- | ---: |
| Net income | 165,000 |
| Add: depreciation | 40,000 |
| Increase in receivables | (20,000) |
| Increase in inventory | (15,000) |
| Increase in payables | 10,000 |
| **Operating cash flow** | **180,000** |
| Purchase of equipment | (70,000) |
| **Investing cash flow** | **(70,000)** |
| Repayment of borrowing | (30,000) |
| Dividends paid | (50,000) |
| **Financing cash flow** | **(80,000)** |
| **Net increase in cash** | **30,000** |
| Beginning cash | 50,000 |
| **Ending cash** | **80,000** |

Calculation: 165,000 + 40,000 - 20,000 - 15,000 + 10,000 = 180,000; 180,000 - 70,000 = 110,000; 110,000 - 30,000 - 50,000 = 30,000; 50,000 + 30,000 = 80,000.

<figure>
  <svg role="img" aria-labelledby="fig-cf-title fig-cf-desc" viewBox="0 0 420 220" width="100%">
    <title id="fig-cf-title">Operating, investing and financing cash flows and the net change in cash</title>
    <desc id="fig-cf-desc">A diverging bar chart measured from a zero line, in thousands of yuan at 0.6 pixels per thousand: operating cash flow plus 180, investing minus 70, financing minus 80, and the net increase in cash plus 30.</desc>
    <g transform="translate(0 10)">
    <line x1="60" y1="120" x2="400" y2="120" stroke="var(--border)" stroke-width="2"></line>
    <rect x="75" y="12" width="56" height="108" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="155" y="120" width="56" height="42" fill="var(--gold)" opacity="0.85"></rect>
    <rect x="235" y="120" width="56" height="48" fill="var(--gold)" opacity="0.85"></rect>
    <rect x="315" y="102" width="56" height="18" fill="var(--accent)" opacity="0.6"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="80" y="8">+180</text>
      <text x="160" y="176">−70</text>
      <text x="240" y="182">−80</text>
      <text x="320" y="98">+30</text>
      <text x="70" y="136">operating</text>
      <text x="152" y="112">investing</text>
      <text x="236" y="112">financing</text>
      <text x="310" y="84">net change</text>
    </g>
    </g>
  </svg>
  <figcaption>Figure 1: the example cash flow statement summarised in thousands of yuan (teaching assumptions): operating +180, investing -70, financing -80 and a net increase of +30, since 180 - 70 - 80 = 30; adding opening cash of 50 gives closing cash of 80, matching the table. Bars are measured from the zero line with lengths exactly proportional to the amounts at 0.6 pixels per thousand.</figcaption>
</figure>

## Common mistakes

**Positive operating cash flow means the company is profitable.** Releasing working capital or delaying payments can lift operating cash flow without any improvement in underlying operations.

**Capital expenditure can be ignored.** Maintenance capital expenditure is a necessary cost of continuing operations.

**Operating cash flow is free cash flow.** The page defines free cash flow verbatim as operating cash flow reduced by capital expenditures, with that figure normally taken from the investing section [2].

**The cash-flow statement cannot be managed.** Payment timing, classification choices and one-off transactions all affect the reported cash flow.

**Cash flow can replace the income statement.** The two are complementary: the income statement shows period performance, while the cash-flow statement shows cash generation and use.

## Reading checklist

Cash flow also separates maintenance from growth capex. Maintenance spending keeps existing capacity; growth spending buys incremental capacity. Mixing them overstates or understates free cash flow. Use operating cash flow minus maintenance capex, then assess growth investment on its own return.

## Further check

Before applying “The Cash-Flow Statement”, test the weakest link between “cash-flow statement” and “operating cash flow”. Write down the observable proxy, the direction of the causal link and the condition under which the link reverses. Then ask whether the data are measured at the same frequency and definition as the decision, and whether a cost or lag sits between the signal and the outcome. If the chain cannot be stated without hand-waving, the result is a description, not a usable claim. Run one counterexample and one stress case before extending the conclusion to another market, period or population.


### Decision sheet: cash-flow statement, operating cash flow and investing activities on one table

This reconciliation sheet does not start with “worth it” or “not worth it”. Ask when the cash flows occur, who bears which risk, and whether “cash-flow statement” and “operating cash flow” share the same scope. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion.

The first line is cash-flow statement: nominal or real, before or after tax, annualised or period value? Is the denominator principal, assets or income? “Positive operating cash flow means the company is profitable.” often comes from mixing two denominators. Write the interest basis, the fee convention and the start date before comparing yields.

The second line is the transmission from operating cash flow to investing activities: fees, tenor, liquidity or credit conditions change one cash flow first, then the result. Order the statement by date, not by percentage; cash arriving today and cash arriving in two days can be two different trades.

FIN-019: The third line is the worked example: copy the dates, amounts, interest basis and fee convention into one cash-flow table and recompute, then change one parameter to see whether the terminal value flips. If a cent is missing, find the date it belongs to; if the fee is charged on the gross balance rather than deducted from the net rate, the terminal value will be lower still.

FIN-019: The fourth line is the refutation: if the fee is charged on assets, the tenor is shortened, the credit spread widens or the liquidity discount grows, does the conclusion reverse? The switch point is the product boundary, not a slogan about the long run.

FIN-019: Put taxes and rights back in. Tax changes the ranking, fees change the terminal value, and early redemption, penalties and guarantees change executability. On one statement, nominal yield, after-tax yield and redemption value must be separate lines.

FIN-019: If only one line can survive, keep the date and amount of the investing activities cash flow: when it comes in, when it goes out, and who bears the loss first. Compress the rest, but not this line; it decides whether the trade can actually be executed.

FIN-019: This sheet is not a one-off exercise. Whenever a new number appears, return to the cash-flow statement or investing activities cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

FIN-019: When archiving the sheet for “The Cash-Flow Statement”, write the cash-flow statement and investing activities headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

FIN-019: How to use the source: see the full citation at the end of the article. It supports the product definition or calculation convention, not a return promise. Cite author, title, year and access date in full, and do not treat an example number as a market quote.

## Boundary case: Positive net income can coexist with negative operating cash flow

Net income is 165,000 yuan, depreciation 40,000, receivables rise 20,000, inventory rises 15,000 and payables rise 10,000, giving operating cash flow of 180,000. Investment is 70,000 and financing is -80,000, so cash rises 30,000 to a closing balance of 80,000. If receivables rise by 60,000 instead of 20,000, operating cash flow falls to 140,000; if inventory also rises by another 30,000, it falls to 110,000 even though net income is still 165,000.

The conclusion reverses when receivables and inventory are seasonal and later collected: if next quarter brings 50,000 of collections and 20,000 of inventory drawdown, operating cash flow rebounds. Reading one quarter alone mistakes seasonality for a quality problem. The boundary is that the cash-flow statement explains sources and uses of cash, while the income statement explains period performance. Substituting net income for cash flow misses working capital and capital spending.

All numbers are teaching assumptions, not company accounts.

Cash-flow quality also depends on capital spending and maintenance investment. Positive operating cash flow can still leave free cash flow negative if maintenance spending is higher; growth built on receivables and inventory lowers cash conversion. Linking operating, investing and financing sections shows whether cash comes from operations or from external funding.

## Related

Prerequisites: The accounting equation (FIN-017) and The income statement (FIN-018). Follow-ups: Accrual accounting (FIN-020), Cash-Flow Valuation: A Research Process (INV-009) and Earnings-Quality Analysis (INV-008).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Reading and review

The cash-flow statement turns profit back into cash, but the three sections must not be mixed. Operating cash flow shows the core business, investing shows long-lived assets and acquisitions, financing shows debt and equity. Positive operating cash flow with heavily negative investing can be expansion; negative operating with positive financing can be dependence on outside money. Check persistence: receivables, inventory and payables can temporarily lift or depress operating cash flow, and maintenance capex must be separated from growth capex. Public references for the institutional definitions are cited [4]; all worked numbers are teaching assumptions.


## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">The Cash-Flow Statement: mechanism chain</title>
    <desc id="fig-batch-chain-desc">The Cash-Flow Statement — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The Cash-Flow Statement: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The cash-flow</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">statement reports…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The cash-flow</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">statement</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">reports cash</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">receipts and</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">payments over a…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: The</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">cash-flow stateme…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: The</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">cash-flow</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">statement</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">reports a</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">company's cash…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Continuing the</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">income-statement…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Continuing the</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">income-statement</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> example (teachi</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ng assumptions,</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">amounts in…</text>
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
  <figcaption>Figure 2: The Cash-Flow Statement — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">The Cash-Flow Statement: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The Cash-Flow Statement: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A period statement: it</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">shows cash receipts and</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">payments over a period, not</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the full position at the…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Positive operating cash</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">flow means the company is</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">profitable.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: The Cash-Flow Statement — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">The Cash-Flow Statement: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The Cash-Flow Statement: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The cash-flow</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">statement reports…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A period statement:</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">it shows cash…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Positive operating cash flow</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">means the company is profitable.…</text>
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
  <figcaption>Figure 4: The Cash-Flow Statement — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-019-en-key-num-5-title fin-019-en-key-num-5-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-019-en-key-num-5-title">Key-number check for &quot;The Cash-Flow Statement&quot;</title>
    <desc id="fin-019-en-key-num-5-desc">Values taken from the article text and captions for recomputation and definition checks; teaching example, not official statistics. Figure values: 16.2, 16.3, 165.</desc>
    <text x="230" y="26" font-size="12.5" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">Key-number check for &quot;The Cash-Flow Statement&quot;</text>
    <text x="230" y="46" font-size="8.4" fill="var(--muted)" text-anchor="middle" font-family="inherit">Shared values from text and captions · units shown on cards</text>
    <g>
      <rect x="14" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="24" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">Key value 1</text>
      <text x="24" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">16.2</text>
      <text x="24" y="146" font-size="8" fill="var(--text)" font-family="inherit">16.2</text>
      <text x="24" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="24" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">definition and unit</text>
      <text x="24" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">see matching paragraph</text>
    </g>
    <g>
      <rect x="162" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="172" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">Key value 2</text>
      <text x="172" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">16.3</text>
      <text x="172" y="146" font-size="8" fill="var(--text)" font-family="inherit">16.3</text>
      <text x="172" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="172" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">definition and unit</text>
      <text x="172" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">see matching paragraph</text>
    </g>
    <g>
      <rect x="310" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="320" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">Key value 3</text>
      <text x="320" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">165</text>
      <text x="320" y="146" font-size="8" fill="var(--text)" font-family="inherit">165</text>
      <text x="320" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="320" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">definition and unit</text>
      <text x="320" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">see matching paragraph</text>
    </g>
    <text x="14" y="248" font-size="7.8" fill="var(--muted)" font-family="inherit">Check: confirm units, denominators and base periods, then recompute from the worked example.</text>
    <text x="14" y="268" font-size="7.8" fill="var(--muted)" font-family="inherit">Source: article text and captions; assumption: as stated in the article; teaching example, not official statistics.</text>
  </svg>
  <figcaption>Figure 5: Key-number check for "The Cash-Flow Statement". Values come from the article text and captions; units are shown on the cards (percent, currency, or index points); teaching example, not official statistics; source: article text and captions.</figcaption>
</figure>

## Exercises

1. **Concept check.** Which activity category includes the purchase of equipment?
2. **Calculation.** Net income is 80,000, depreciation is 20,000, receivables increase by 10,000, and payables increase by 5,000. Find operating cash flow.
3. **Conditions.** A company extends its payable period by 30 days, and operating cash flow rises. Does that prove operating performance improved?
4. Explain the causal chain between “cash-flow statement” and “operating cash flow” with the article's framework, and name one observable indicator.
5. In "The Cash-Flow Statement": Change the base-case number to another value, recompute once, and explain the direction and size of the result.
6. **Counterfactual arithmetic.** Choose one key parameter in "The Cash-Flow Statement", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
7. **Source check.** Return to source [1], Beginners' Guide to Financial Statements, and locate one checkable fact about "cash-flow statement" used in "The Cash-Flow Statement". Record its publication date and definition; if the figure were later revised, identify which conclusion in the article would need rewriting.
8. **Source check (advanced).** In "The Cash-Flow Statement", which claim does registered core source [1] ("Beginners' Guide to Financial Statements") support? State the claim and give two checks for the source's currency and definition.
9. **Cross-article synthesis (advanced).** The Related section notes: Prerequisites: The accounting equation (FIN-017) and The income statement (FIN-018). Follow-ups: Accrual accounting (FIN-020), Cash-Flow Valuation: A Research Process (INV-009) and Earnings-Quality Analysis (INV-008). Using the core concepts of "The Cash-Flow Statement", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
10. **Concept check.** In 2–3 sentences, explain the core concept of "The Cash-Flow Statement" and state one assumption or boundary.
11. **Figure check.** Read Figure 1 of "The Cash-Flow Statement": Operating, investing and financing cash flows and the net change in cash. Describe what it shows (object, unit or sample) and one relationship visible in it.

<details>
<summary>Suggested answers</summary>

**1.** Investing activities.

**2.** 80,000 + 20,000 - 10,000 + 5,000 = 95,000.

**3.** No. Extending payment terms is a one-time use of suppliers' funds and may reverse later; also examine operating profit and trends in receivables and inventory.

**8.** Reference answer: source [1] is U.S. Securities and Exchange Commission, "Beginners' Guide to Financial Statements" (https://www.sec.gov/reportspubs/investor-publications/investorpubsbegfinstmtguide, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**9.** Reference answer: Prerequisites: The accounting equation (FIN-017) and The income statement (FIN-018). Follow-ups: Accrual accounting (FIN-020), Cash-Flow Valuation: A Research Process (INV-009) and Earnings-Quality Analysis (INV-008). In light of the article's core idea: The cash-flow statement reports a company's cash inflows and outflows over a period, classifies them as operating, investing or financing activities, and explains the change in cash from th… Also state the boundary or counterexample: Positive operating cash flow means the company is profitable.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**10.** Reference answer: The cash-flow statement reports a company's cash inflows and outflows over a period, classifies them as operating, investing or financing activities, and explains the change in cash from th… Boundary or assumption: Positive operating cash flow means the company is profitable. 

**11.** Reference answer — Figure 1, "Operating, investing and financing cash flows and the net change in cash". Caption: Figure 1: the example cash flow statement summarised in thousands of yuan (teaching assumptions): operating +180, investing -70, financing -80 and a net increase of +30, since 180 - 70 - 80 = 30; adding opening cash of 50 gives closing cash of 80, matching the table. Bars are measured from the zero line with lengths exactly proportional to the amounts at 0.6 pixels per thousand.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-019-01"></div>

<div data-photo="PH-FIN-019-02"></div>

<div data-photo="PH-FIN-019-03"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | A cash flow statement shows the exchange of money between a company and the outside world over a period; an income statement can tell whether a company made a profit, while a cash flow statement tells whether it generated cash. |
| [2] OpenStax | Operating cash flows arise from activities used to produce net income; investing cash flows relate to long-term assets; financing cash flows relate to raising and repaying debt and equity. Re-read 2026-11-22, verbatim: "Operating cash flows also include cash flows from interest and dividend revenue, interest expense, and income tax."; financing examples include "cash payments for dividend distributions"; free cash flow is "cash flow from operating activities, reduced by capital expenditures, the value for which is normally obtained from the investing section of the statement of cash flows."; and the decision case states "The company’s policy is to report noncash investing and financing activities in a separate statement, after the presentation of the statement of cash flows." The page does not compare GAAP and IFRS treatment of interest or dividends, so the body labels the cross-standard caution as this article’s own. |
| [3] OpenStax | The indirect method starts with net income, adds back noncash expenses, removes gains and losses on disposal of long-term assets, and adjusts for changes in current assets and liabilities; non-cash investing and financing transactions may be shown as a notation below the statement or in the notes. Re-read 2026-11-22, verbatim: "Add back noncash expenses, such as depreciation, amortization, and depletion."; "Remove the effect of gains and/or losses from disposal of long-term assets, as cash from the disposal of long-term assets is shown under investing cash flows."; "Transactions that do not affect cash but do affect long-term assets, long-term debt, and/or equity are disclosed, either as a notation at the bottom of the statement of cash flow, or in the notes to the financial statements." |
| [4] OpenStax | Used to check the public definition or institutional background for “cash-flow statement” and “operating cash flow”; all worked numbers remain teaching assumptions. |
| [5] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “Time required to obtain an operating license (days)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “110114:Milk, cheese and eggs (Class)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “1101140:Milk, cheese and eggs” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “110115:Oils and fats (Class)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. U.S. Securities and Exchange Commission. “Beginners' Guide to Financial Statements.” <https://www.sec.gov/reportspubs/investor-publications/investorpubsbegfinstmtguide> (accessed 2026-11-03)
2. Franklin, Mitchell, Patty Graybeal, and Dixon Cooper. *Principles of Accounting, Volume 1: Financial Accounting*, “16.2 Differentiate between Operating, Investing, and Financing Activities.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-financial-accounting/pages/16-2-differentiate-between-operating-investing-and-financing-activities> (accessed 2026-11-03)
3. Franklin, Mitchell, Patty Graybeal, and Dixon Cooper. *Principles of Accounting, Volume 1: Financial Accounting*, “16.3 Prepare the Statement of Cash Flows Using the Indirect Method.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-financial-accounting/pages/16-3-prepare-the-statement-of-cash-flows-using-the-indirect-method> (accessed 2026-11-03)
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
7. World Bank. *Time required to obtain an operating license (days) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.DURS> (accessed 2026-12-19)
8. World Bank. *110114:Milk, cheese and eggs (Class) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110114> (accessed 2026-12-19)
9. World Bank. *1101140:Milk, cheese and eggs — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1101140> (accessed 2026-12-19)
10. World Bank. *110115:Oils and fats (Class) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110115> (accessed 2026-12-19)
