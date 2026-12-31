---
lang: en
title: Financial Institution Balance Sheets and Maturity/Credit Transformation
slug: financial-institution-balance-sheets-and-transformation
summary: >-
  Financial institutions turn short-term liabilities into long-term assets,
  bearing maturity, credit and liquidity risk; capital and liquidity buffers
  determine how much shock they can absorb.
---


## Definition

A financial institution's balance sheet has assets on the left (loans, securities, cash and interbank assets) and liabilities plus equity on the right (deposits, borrowings, issued debt). **Maturity transformation** funds long assets with short liabilities; **credit transformation** turns borrowers' credit risk into claims held by depositors or investors. **Net interest margin (NIM)** is net interest income divided by interest-earning assets; it measures the asset-liability spread, not risk-adjusted profit.

## Intuition

A bank is a maturity transformer: it takes deposits that can be withdrawn at any time and makes loans that mature years later. Depositors want daily access, borrowers want long-term money, and the bank connects them, earning a maturity premium and a credit premium. The machine has two weak points: if many depositors withdraw at once, short-term liabilities can run on long-term assets; if borrowers fail to repay, credit losses on the asset side eat capital. The balance sheet is the map that shows where the money comes from, where it goes and how long it takes to return.

## Mechanism

Banks fund long loans with short deposits and earn a term premium; depositors can withdraw at any time while loans are illiquid, creating a liquidity mismatch. Credit transformation puts borrower default risk on the bank, with capital absorbing losses and provisions covering expected loss. Capital adequacy constrains risk-weighted assets, the liquidity coverage ratio requires high-quality liquid assets to cover short-term net outflows, and deposit insurance protects small depositors but not bank capital. Shadow banks and money funds perform similar transformation without the same capital and liquidity requirements [1][2][3].

## Worked example

Suppose a bank has CNY 10 billion of assets: CNY 9 billion of five-year loans and CNY 1 billion cash; liabilities are CNY 9 billion of one-year deposits and CNY 1 billion equity. Loan yield is 6% and deposit cost is 2%, so net interest income is 0.54 − 0.18 = CNY 0.36 billion, or NIM of about 3.6%. If deposit rates reprice to 4%, net interest income falls to CNY 0.18 billion. If 20% of loans default with 50% recovery, the loss is CNY 0.9 billion and equity falls from CNY 1.0 billion to CNY 0.1 billion, nearly exhausting the buffer. If depositors run CNY 3.0 billion and cash is only CNY 1.0 billion, the bank must sell loans at a discount. These are teaching assumptions and exclude fees and tax.

## Second worked example: net interest margin, credit loss and duration gap

Suppose a bank has CNY 10 billion of assets: CNY 9 billion of loans yielding 6% and CNY 1 billion of reserves yielding 1%; CNY 9.2 billion of deposits costing 2% and CNY 0.8 billion of capital. Interest income = 90 × 6% + 10 × 1% = CNY 0.55 billion; interest expense = 92 × 2% = CNY 0.184 billion; net interest income is CNY 0.366 billion, or 3.66% of assets. If 10% of loans, CNY 0.9 billion, are lost, capital falls from CNY 0.8 billion to negative CNY 0.1 billion and the bank is insolvent. If asset duration is five years and liability duration one year, a 1% rate rise changes equity by about −(5 − 1) × 100 × 1% = −CNY 0.4 billion, halving the capital buffer. These are teaching assumptions and exclude fees, tax and off-balance-sheet items.

## Formal expression

The balance-sheet identity for a financial institution is `Assets = Liabilities + Equity`. Net interest margin can be written as `NIM = net interest income / earning assets`, and the duration gap as `DG = D_A − (L/A) × D_L`, where `D_A` is asset duration, `D_L` is liability duration, and `L/A` is the liability-to-asset ratio. A positive gap usually means rising rates depress equity value; a negative gap reverses the direction.

## Boundary and common mistakes

First, a high NIM does not prove a good bank; it may reflect higher credit or liquidity risk. Second, capital adequacy is not a liquidity metric; a well-capitalised bank can still fail in a run. Third, deposit insurance protects depositors, not shareholders or creditors, and does not cover every product. Fourth, off-balance-sheet and shadow-banking activities also transform maturity with different disclosure and regulation. Fifth, market-value and accounting losses can differ, and held-to-maturity accounting can delay recognition.

## Failure modes

The first failure is treating deposits as permanently stable: retail deposits migrate in stress too, and online banking makes runs faster; model demand and term deposits with separate runoff assumptions. The second is looking only at book capital, not risk-weighted assets: the same 8% capital ratio can hide very different real buffers. The third is ignoring the rate effect on capital: held-to-maturity accounting can defer market-value losses, but the duration gap still hits economic value. The fourth is off-balance-sheet and shadow banking: guarantees, wealth products and conduit lending can return to the balance sheet in stress. The fifth is treating the liquidity coverage ratio as a universal shield: high-quality liquid assets can still be discounted in stress, and intraday liquidity is separate.

## Three checks

First, are asset and liability maturities, rates and cash flows matched item by item, and how large is the gap if rates rise or deposits run? Second, is the capital buffer tested against risk-weighted assets and credit-loss stress, and are off-balance-sheet items included? Third, are liquidity sources diversified: deposits, wholesale funding, central-bank facilities and eligible collateral, and can they be used in stress? These three determine whether the bank is a maturity transformer or a leveraged maturity mismatch.

## Adjacent concepts and a counterexample

Banks are easily confused with insurers and asset managers. A bank's core is maturity transformation and credit creation, with loans on the asset side, deposits on the liability side and capital and liquidity regulation; an insurer underwrites risk, holds bonds and carries reserves; an asset manager runs client money without putting assets and liabilities on its own balance sheet. Risk sources differ. A counterexample is 'an 8% capital ratio is safe': the same 8% can hide very different risk-weighted asset quality, off-balance-sheet guarantees and duration gaps; the ratio is a regulatory floor, not a stress test. Another is 'deposits are stable': retail deposits migrate in stress and online banking speeds runs; model demand, term and wholesale funding with separate runoff assumptions. Compare financial institutions on balance sheet, risk source and liquidity source together.

## Scope and limits

This financial-institution balance-sheet framework applies to banks, insurers and asset managers with public statements, separable interest and non-interest income, and identifiable regulatory capital. If off-balance-sheet guarantees, derivatives and related-party deals are opaque, simple asset-liability maturity comparison understates risk. It does not apply to treating book capital as stress-absorbing capacity, nor to cross-institution comparisons that ignore accounting classification. Separate on- and off-balance-sheet items, then check maturity and liquidity, and recompute under rate, credit and redemption scenarios; capital ratios are not stress tests.

Finally, off-balance-sheet items should be listed separately.

### Decision sheet: Balance sheet and net interest margin, Maturity and credit transformation and Capital, liquidity and deposit insurance on one table

This reconciliation sheet does not start with “worth it” or “not worth it”. Ask when the cash flows occur, who bears which risk, and whether “Balance sheet and net interest margin” and “Maturity and credit transformation” share the same scope. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion.

The first line is Balance sheet and net interest margin: nominal or real, before or after tax, annualised or period value? Is the denominator principal, assets or income? “treating correlation as causation” often comes from mixing two denominators. Write the interest basis, the fee convention and the start date before comparing yields.

The second line is the transmission from Maturity and credit transformation to Capital, liquidity and deposit insurance: fees, tenor, liquidity or credit conditions change one cash flow first, then the result. Order the statement by date, not by percentage; cash arriving today and cash arriving in two days can be two different trades.

FIN-032: The third line is the worked example: copy the dates, amounts, interest basis and fee convention into one cash-flow table and recompute, then change one parameter to see whether the terminal value flips. If a cent is missing, find the date it belongs to; if the fee is charged on the gross balance rather than deducted from the net rate, the terminal value will be lower still.

FIN-032: The fourth line is the refutation: if the fee is charged on assets, the tenor is shortened, the credit spread widens or the liquidity discount grows, does the conclusion reverse? The switch point is the product boundary, not a slogan about the long run.

FIN-032: Put taxes and rights back in. Tax changes the ranking, fees change the terminal value, and early redemption, penalties and guarantees change executability. On one statement, nominal yield, after-tax yield and redemption value must be separate lines.

FIN-032: If only one line can survive, keep the date and amount of the Capital, liquidity and deposit insurance cash flow: when it comes in, when it goes out, and who bears the loss first. Compress the rest, but not this line; it decides whether the trade can actually be executed.

FIN-032: This sheet is not a one-off exercise. Whenever a new number appears, return to the Balance sheet and net interest margin or Capital, liquidity and deposit insurance cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

FIN-032: When archiving the sheet for “Financial Institution Balance Sheets and Maturity/Credit Transformation”, write the Balance sheet and net interest margin and Capital, liquidity and deposit insurance headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

FIN-032: How to use the source: see the full citation at the end of the article. It supports the product definition or calculation convention, not a return promise. Cite author, title, year and access date in full, and do not treat an example number as a market quote.

## Related

- Continue with: Bank ROE and Capital Structure: Leverage, Spreads, Costs and Regulatory Constraints (FIN-072).
- FIN-026 Financial Institutions: adjacent main article; read it before this supplement.
- FIN-004 Deposits, Lending and Credit Creation: adjacent main article; read it before this supplement.
- FIN-005 Central Bank Balance Sheets: adjacent main article; read it before this supplement.
- FIN-007 Payment, Clearing and Settlement: adjacent main article; read it before this supplement.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Source note

This article uses Board of Governors of the Federal Reserve System, Bank for International Settlements, European Central Bank to check definitions, institutions or measurement conventions; the exact terms, numbers and dates follow the sources [1][2][3].

The first mistake is looking only at asset size and not at the term and stability of funding; short liabilities funding long-duration assets amplify risk when rates rise or depositors run. The second is treating book value as market value and ignoring securities discounts and credit losses. The third is treating NIM as a fixed spread and ignoring repricing speed and competition.

## Figures in plain language

The four figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Financial Institution Balance Sheets and Maturity/Credit Transformation: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Financial Institution Balance Sheets and Maturity/Credit Transformation — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Financial Institution Balance Sheets and Maturity/Credit Transformation: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Financial institu</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">tions turn…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Financial</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">institutions</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">turn short-term</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">liabilities</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">into long-term…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: A</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">financial institu…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: A</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">financial</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">institution's</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">balance sheet</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">has assets on…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose a bank</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">has CNY 10…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose a bank</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">has CNY 10</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">billion of</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">assets: CNY 9</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">billion of…</text>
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
  <figcaption>Figure 1: Financial Institution Balance Sheets and Maturity/Credit Transformation — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Financial Institution Balance Sheets and Maturity/Credit Transformation: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Financial Institution Balance Sheets and Maturity/Credit Transformation: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, a high NIM does not</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">prove a good bank; it may</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">reflect higher credit or</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">liquidity risk.…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, a high NIM does not</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">prove a good bank; it may</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">reflect higher credit or</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">liquidity risk.…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 2: Financial Institution Balance Sheets and Maturity/Credit Transformation — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Financial Institution Balance Sheets and Maturity/Credit Transformation: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Financial Institution Balance Sheets and Maturity/Credit Transformation: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Financial institution</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">s turn short-term…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, a high NIM</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">does not prove a…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, a high NIM does not</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">prove a good bank; it may…</text>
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
  <figcaption>Figure 3: Financial Institution Balance Sheets and Maturity/Credit Transformation — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-032-financial-institution-balance-sheets-and-transformation-example-title fig-032-financial-institution-balance-sheets-and-transformation-example-desc" viewBox="0 0 460 290" width="100%">
    <title id="fig-032-financial-institution-balance-sheets-and-transformation-example-title">Three-row worked example: Bank balance sheet: NIM, losses and duration</title>
    <desc id="fig-032-financial-institution-balance-sheets-and-transformation-example-desc">Reading path: three rows give the key number, unit and worked-example condition; not market data.</desc>
    <text x="16" y="24" font-size="12.2" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Three-row worked example</text>
    <text x="16" y="40" font-size="9.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Units as labelled; sample is the article’s teaching assumption</text>
    <line x1="12" y1="48" x2="448" y2="48" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="12" y="58" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="76" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Net interest income</text>
      <text x="448" y="80" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">366m CNY</text>
      <text x="24" y="96" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">90bn loans at 6% + 10bn reserves at 1% − 92bn deposits at 2%</text>
    </g>
    <g>
      <rect x="12" y="128" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="146" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Loan loss</text>
      <text x="448" y="150" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">900m CNY</text>
      <text x="24" y="166" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">10% loss on 90bn loans</text>
    </g>
    <g>
      <rect x="12" y="198" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="216" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Equity change for +1% rates</text>
      <text x="448" y="220" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">−400m CNY</text>
      <text x="24" y="236" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">4-year duration gap × 100bn assets</text>
    </g>
    <line x1="12" y1="266" x2="448" y2="266" stroke="var(--border)" stroke-width="1"/>
    <text x="16" y="280" font-size="8.8" fill="var(--muted)" font-family="inherit" text-anchor="start">A relationship illustration only; not a forecast or investment advice</text>
  </svg>
  <figcaption>Figure 4：NIM, credit losses and duration gap all compress equity。Units as labelled; sample is the article’s teaching assumption, not market or statistical data; it only illustrates the quantitative relationship.</figcaption>
</figure>

## Exercises

1. **Concept check:** Concept check: why are capital adequacy and liquidity adequacy different?
2. **Calculation:** Calculation: CNY 9 billion loans at 6%, CNY 9 billion deposits at 2%. What is net interest income?
3. **Boundary:** Boundary: whom does deposit insurance protect, and whom does it not?
4. In 100 words, state the core metric in "Financial institution balance sheets and maturities/credit conversion", including its denominator and unit.
5. Write "Balance sheet and net interest margin" and "Maturity and credit transformation" as observable variables and name the time gap between them.
6. Find one rule change in "Capital, liquidity and deposit insurance" and explain how it changes sample coverage.
7. In "Financial Institution Balance Sheets and Maturity/Credit Transformation": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Financial Institution Balance Sheets and Maturity/Credit Transformation": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Financial Institution Balance Sheets and Maturity/Credit Transformation": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. In "Financial Institution Balance Sheets and Maturity/Credit Transformation": **Figure reading.** Examine Figure 1, "the figure": explain in your own words what the two compared items or variables mean, and identify the detail most likely to be misread as causation.
11. **Three-sentence explanation.** Explain the central conclusion of "Financial Institution Balance Sheets and Maturity/Credit Transformation" to a reader with no background in no more than three sentences. Include one limitation and avoid undefined jargon.
12. **Source check (advanced).** In "Financial Institution Balance Sheets and Maturity/Credit Transformation", which claim does registered core source [1] ("Assets and Liabilities of Commercial Banks in the United States (H.8)") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: FIN-026 Financial Institutions: adjacent main article; read it before this supplement. Using the core concepts of "Financial Institution Balance Sheets and Maturity/Credit Transformation", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** Capital adequacy addresses long-term loss absorption; liquidity addresses short-term cash redemption. A well-capitalised bank can still fail in a concentrated run.

**2.** 9 × 6% = CNY 0.54 billion; 9 × 2% = CNY 0.18 billion; net interest income is CNY 0.36 billion.

**3.** It protects insured depositors within limits; it does not protect shareholders, ordinary creditors or uninsured products, and does not remove bank operating risk.

**12.** Reference answer: source [1] is Board of Governors of the Federal Reserve System, "Assets and Liabilities of Commercial Banks in the United States (H.8)" (https://www.federalreserve.gov/releases/h8/current/default.htm, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: FIN-026 Financial Institutions: adjacent main article; read it before this supplement. In light of the article's core idea: A financial institution's balance sheet has assets on the left (loans, securities, cash and interbank assets) and liabilities plus equity on the right (deposits, borrowings, issued debt).  Also state the boundary or counterexample: A financial institution's balance sheet has assets on the left (loans, securities, cash and interbank assets) and liabilities plus equity on the right (deposits, borrowings, issued debt).  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-032-01"></div>

<div data-photo="PH-FIN-032-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Board of Governors of the Federal Reserve System | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Financial Institution Balance Sheets and Maturity/Credit Transformation"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [2] Bank for International Settlements | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Financial Institution Balance Sheets and Maturity/Credit Transformation"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [3] European Central Bank | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Financial Institution Balance Sheets and Maturity/Credit Transformation"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [4] SEC | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Account ownership at a financial institution or with a mobile-money-service provider, primary education or less (% of population ages 15+)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Gross capital formation (current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Gross capital formation (current LCU)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Gross capital formation (constant 2015 US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Gross capital formation (constant LCU)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Board of Governors of the Federal Reserve System. *Assets and Liabilities of Commercial Banks in the United States (H.8)*. Board of Governors of the Federal Reserve System. U.S. Government work (public domain), 17 U.S.C. §105. <https://www.federalreserve.gov/releases/h8/current/default.htm> (accessed 2026-10-30)
2. Committee on Payments and Market Infrastructures; International Organization of Securities Commissions. *Principles for Financial Market Infrastructures*. Bank for International Settlements. © BIS; linked summary only. <https://www.bis.org/committees/cpmi/pfmi/overview> (accessed 2026-11-21)
3. European Central Bank. *What is money?*. European Central Bank. ECB statistics terms; attribution required. <https://www.ecb.europa.eu/explainers/tell-me-more/html/what_is_money.en.html> (accessed 2026-10-30)
4. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.sec.gov/> (accessed 2026-11-25)
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
7. World Bank. *Account ownership at a financial institution or with a mobile-money-service provider, primary education or less (% of population ages 15+) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FX.OWN.TOTL.PL.ZS> (accessed 2026-12-19)
8. World Bank. *Gross capital formation (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.GDI.TOTL.CD> (accessed 2026-12-19)
9. World Bank. *Gross capital formation (current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.GDI.TOTL.CN> (accessed 2026-12-19)
10. World Bank. *Gross capital formation (constant 2015 US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.GDI.TOTL.KD> (accessed 2026-12-19)
11. World Bank. *Gross capital formation (constant LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.GDI.TOTL.KN> (accessed 2026-12-19)
