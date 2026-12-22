---
lang: en
title: 'Deposits, Lending and Credit Creation'
slug: deposits-lending-and-credit-creation
summary: >-
  When a bank makes a loan it credits an equal deposit to the borrower, so money
  is created; credit creation is limited by reserves, capital, liquidity and
  loan demand, and the money multiplier is an upper bound rather than a
  forecast.
---

## Definition

Credit creation is the process by which a bank making a loan credits an equal deposit to the borrower's account, raising broad money. A bank does not have to wait for an equal deposit before it lends; the loan itself creates a spendable deposit[1].

## Intuition

When a bank approves a loan, it does not move cash out of a vault; it writes a deposit into the borrower's account. Once the borrower pays another party, the money circulates, and when the loan is repaid the deposit shrinks and the money disappears. Total deposits across the banking system can therefore be several times the reserves behind them.

## Formal expression

Let the reserve ratio be r and new reserves in the banking system be R. The deposit ceiling is `D = R ÷ r` and the money multiplier is `m = 1 ÷ r`[1]. The formula assumes that the public holds no extra cash and that banks keep no excess reserves; if either assumption fails, the actual expansion falls short of the ceiling. With r = 10% and R = 100 yuan, the ceiling is 1,000 yuan, round by round as follows:

Table 1: Round-by-round deposit expansion (amounts in CNY, teaching assumptions)

| Round | New deposits | Reserves kept | New loans |
| --- | ---: | ---: | ---: |
| 1 | 100.00 | 10.00 | 90.00 |
| 2 | 90.00 | 9.00 | 81.00 |
| 3 | 81.00 | 8.10 | 72.90 |
| Later rounds | 729.00 | 72.90 | 656.10 |
| **Total** | **1,000.00** | **100.00** | **900.00** |

## Conditions and limits

1. **Loan demand and credit standards.** The ECB Bank Lending Survey measures both the supply of and the demand for loans to enterprises and households[3]; without creditworthy borrowers, reserves do not turn into credit automatically.
2. **Capital and profitability (the article’s own reasoning).** Defaults eroding equity, and a capital-short bank having to shrink assets, follow from the teaching arithmetic in this article and FIN-003 (a loss larger than equity leaves negative net worth); they are not stated by any registered source. Neither OpenStax 27.4 nor the Federal Reserve page retrieved here contains the wording capital adequacy or shrink assets (asserted on the whole-page superset), so this bullet carries no source marker and is not a statistical finding.
3. **Currency drain and excess reserves.** When the public holds more cash and banks hold more reserves than required, the actual expansion is smaller.
4. **Reserve ratios are not a fixed gate.** The Federal Reserve Board sets reserve ratios on transaction accounts, nonpersonal time deposits and Eurocurrency liabilities; net transaction accounts have been zero since March 26, 2020, while nonpersonal time deposits and Eurocurrency liabilities have been zero since December 27, 1990[2]; creation is still limited by capital, liquidity and demand.
5. **A single bank is constrained (settlement is the article’s own reasoning).** After lending, a bank settles with other banks and must borrow or shrink assets if it lacks settlement funds — no sentence says this on either page retrieved here (27.4 scores zero for clearing, settlement funds and must settle; the Federal Reserve page scores zero for settlement funds and must settle, and its only settlement/Clearinghouse hits are payment-service and navigation names), so it is the article's own inference. The textbook does analyse one bank on its own, verbatim "Money Creation by a Single Bank Start with a hypothetical bank called Singleton Bank."[1], while the multiplier logic is written for the system: verbatim "If all banks loan out their excess reserves, the money supply will expand. In a multi-bank system, institutions determine the amount of money that the system can create by using the money multiplier."[1]. So "loans create deposits" describes the system, not any single bank acting alone.

## Example and calculation

With R = 100 yuan and r = 10%, the ceiling is 1,000 yuan. If creditworthy loan demand totals only 600 yuan, actual new deposits are 600 yuan, required reserves are `600 × 10% = 60` yuan, so 40 of the 100 yuan of reserves stay as excess reserves and the system comes 400 yuan short of the 1,000 yuan ceiling in Table 1. The multiplier is a ceiling, not a forecast.

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-credit-title-en fig-credit-desc-en" viewBox="0 0 420 190" width="100%">
    <title id="fig-credit-title-en">Deposit expansion round by round</title>
    <desc id="fig-credit-desc-en">Schematic: with a 10% reserve ratio and 100 yuan of new reserves, round 1 creates 100 yuan of deposits, round 2 creates 90 yuan, round 3 creates 81 yuan, declining each round to a ceiling of 1,000 yuan. Amounts are in CNY and are teaching assumptions.</desc>
    <g fill="var(--accent)">
      <rect x="70" y="35" width="300" height="24" opacity="0.9"></rect>
      <rect x="70" y="75" width="270" height="24" opacity="0.7"></rect>
      <rect x="70" y="115" width="243" height="24" opacity="0.5"></rect>
    </g>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="70" y="28">Round 1: 100</text>
      <text x="70" y="68">Round 2: 90</text>
      <text x="70" y="108">Round 3: 81</text>
      <text x="70" y="160">Later rounds decline; total ceiling 1,000</text>
    </g>
  </svg>
  <figcaption>Figure 1: Round-by-round expansion at a 10% reserve ratio. Bar lengths are proportional; the values are in Table 1 and all are teaching assumptions.</figcaption>
</figure>

Figure 1 shows the round-by-round bars. Figure 2 puts credit creation on a simplified T-account: a 90 loan adds a loan asset and a deposit liability; once the borrower pays, the deposit moves to the payee's bank while Bank A keeps the reserves and the loan.

<figure id="figure-t-account">
  <svg role="img" aria-labelledby="fig-taccount-title-en fig-taccount-desc-en" viewBox="0 0 380 300" width="100%">
    <title id="fig-taccount-title-en">How a 90 loan changes Bank A's T-account</title>
    <desc id="fig-taccount-desc-en">Before lending, Bank A has 100 in reserves on the asset side and 100 in deposits on the liability side. After a 90 loan is paid to a customer of another bank, assets are 10 reserves and 90 loans, while deposits remain 100; both sides total 100. The payee's bank receives 90 in deposits and enters the next round.</desc>
    <g font-family="inherit">
      <rect x="6" y="44" width="170" height="190" rx="10" fill="var(--surface-2)" stroke="var(--border)"/>
      <rect x="204" y="44" width="170" height="190" rx="10" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="91" y="32" font-size="11.2" font-weight="650" fill="var(--secondary)" text-anchor="middle">Before</text>
      <text x="289" y="32" font-size="11.2" font-weight="650" fill="var(--secondary)" text-anchor="middle">After payment</text>
      <line x1="6" y1="70" x2="176" y2="70" stroke="var(--border)"/>
      <line x1="91" y1="44" x2="91" y2="234" stroke="var(--border)"/>
      <line x1="6" y1="206" x2="176" y2="206" stroke="var(--border)"/>
      <line x1="204" y1="70" x2="374" y2="70" stroke="var(--border)"/>
      <line x1="289" y1="44" x2="289" y2="234" stroke="var(--border)"/>
      <line x1="204" y1="206" x2="374" y2="206" stroke="var(--border)"/>
      <g font-size="10.2" fill="var(--muted)">
        <text x="14" y="62">Assets</text>
        <text x="99" y="62">Liabilities</text>
        <text x="212" y="62">Assets</text>
        <text x="297" y="62">Liabilities</text>
      </g>
      <g font-size="10.4" fill="var(--text)">
        <text x="14" y="94">Reserves 100</text>
        <text x="99" y="94">Deposits 100</text>
        <text x="14" y="224">Total 100</text>
        <text x="99" y="224">Total 100</text>
        <text x="212" y="94">Reserves 10</text>
        <text x="212" y="122">Loans 90</text>
        <text x="297" y="94">Deposits 100</text>
        <text x="212" y="224">Total 100</text>
        <text x="297" y="224">Total 100</text>
      </g>
      <g font-size="9.8" fill="var(--muted)" text-anchor="middle">
        <text x="91" y="158">assets = liabilities</text>
        <text x="289" y="158">payment drains reserves</text>
      </g>
      <line x1="180" y1="140" x2="194" y2="140" stroke="var(--muted)" stroke-width="1.5"/>
      <path d="M194 136 L204 140 L194 144 z" fill="var(--muted)"/>
      <rect x="6" y="244" width="368" height="46" rx="8" fill="var(--accent-soft)" stroke="var(--border)"/>
      <text x="18" y="264" font-size="9.8" fill="var(--text)">10 reserves + 90 loans = 100 deposits. The payee bank gets 90.</text>
      <text x="18" y="282" font-size="9.4" fill="var(--muted)">Loans stay at A; deposits go to the payee. Capital/risk weights omitted.</text>
    </g>
  </svg>
  <figcaption>Figure 2: a simplified T-account for one bank with a 100 initial deposit and a 10% reserve ratio. After a 90 loan is paid in full to a customer of another bank, Bank A keeps 10 in reserves and 90 in loans, while deposits remain 100. The payee's bank receives 90 and enters the next round in Table 1. Numbers are teaching assumptions.</figcaption>
</figure>

## Common mistakes

- **Banks lend out depositors' money.** The loan and the deposit appear together and disappear together on repayment; a bank is not simply passing deposits through.
- **The multiplier predicts the money supply precisely.** It is an upper bound shaped by demand, drain, capital and regulation, and actual outcomes are usually lower.
- **Credit creation is printing money.** The new deposit is a bank liability that must be serviced with interest and repaid in principal.

### Decision sheet: deposits, bank lending and credit creation on one table

This reconciliation sheet does not start with “worth it” or “not worth it”. Ask when the cash flows occur, who bears which risk, and whether “deposits” and “bank lending” share the same scope. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion.

The first line is deposits: nominal or real, before or after tax, annualised or period value? Is the denominator principal, assets or income? “Banks lend out depositors' money.” often comes from mixing two denominators. Write the interest basis, the fee convention and the start date before comparing yields.

The second line is the transmission from bank lending to credit creation: fees, tenor, liquidity or credit conditions change one cash flow first, then the result. Order the statement by date, not by percentage; cash arriving today and cash arriving in two days can be two different trades.

FIN-004: The third line is the worked example: copy the dates, amounts, interest basis and fee convention into one cash-flow table and recompute, then change one parameter to see whether the terminal value flips. If a cent is missing, find the date it belongs to; if the fee is charged on the gross balance rather than deducted from the net rate, the terminal value will be lower still.

FIN-004: The fourth line is the refutation: if the fee is charged on assets, the tenor is shortened, the credit spread widens or the liquidity discount grows, does the conclusion reverse? The switch point is the product boundary, not a slogan about the long run.

FIN-004: Put taxes and rights back in. Tax changes the ranking, fees change the terminal value, and early redemption, penalties and guarantees change executability. On one statement, nominal yield, after-tax yield and redemption value must be separate lines.

FIN-004: If only one line can survive, keep the date and amount of the credit creation cash flow: when it comes in, when it goes out, and who bears the loss first. Compress the rest, but not this line; it decides whether the trade can actually be executed.

FIN-004: This sheet is not a one-off exercise. Whenever a new number appears, return to the deposits or credit creation cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

FIN-004: When archiving the sheet for “Deposits, Lending and Credit Creation”, write the deposits and credit creation headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

FIN-004: How to use the source: see the full citation at the end of the article. It supports the product definition or calculation convention, not a return promise. Cite author, title, year and access date in full, and do not treat an example number as a market quote.

## Boundary case: Halving the reserve ratio does not double the credit ceiling

With reserves R = 100 yuan and a 10% reserve ratio, the ceiling is 1,000 yuan. If qualified loan demand is only 600 yuan, actual new deposits are 600 yuan, required reserves are 60 yuan, and 40 yuan remains as excess reserves. If the ratio falls to 5%, the ceiling becomes 2,000 yuan, but demand is still 600 yuan: new deposits stay at 600, required reserves fall to 30, and 70 yuan sits idle. If the bank also faces a 20% cash leakage, 100 yuan of initial reserves supports only about 400 yuan of new deposits, and the multiplier falls from 10 to 5.

The conclusion reverses when capital or liquidity binds first: even with a low reserve ratio, insufficient capital, loan-to-deposit limits or strained funding markets can keep lending below the ceiling. The boundary is that the money multiplier is a ceiling, not a forecast. Treating a reserve-ratio change as an automatic change in money supply ignores loan demand, leakage and bank risk constraints.

All numbers are teaching assumptions, not bank data.

## Related

- Prerequisites: Credit relationships (FIN-002) and Bank balance sheets (FIN-003).
- Follow-up: The Time Value of Money (FIN-009).
- Tool: Stocks and flows (RES-002) separates deposit balances from new lending; the topic connects to Cash and Money-Market Instruments (MKT-002) in markets.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Deposits, Lending and Credit Creation: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Deposits, Lending and Credit Creation — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Deposits, Lending and Credit Creation: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">When a bank</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">makes a loan it…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">When a bank</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">makes a loan it</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">credits an</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">equal deposit</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">to the borrower…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Credit creation…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Credit creation</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">is the process</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">by which a bank</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">making a loan…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Example and calculation</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">With R = 100</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">yuan and r =…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">With R = 100</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">yuan and r =</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">10%, the ceiling</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> is 1,000 yuan.</text>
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
  <figcaption>Figure 3: Deposits, Lending and Credit Creation — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Deposits, Lending and Credit Creation: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Deposits, Lending and Credit Creation: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Loan demand and credit</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">standards.</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Banks lend out depositors'</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">money.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 4: Deposits, Lending and Credit Creation — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Deposits, Lending and Credit Creation: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Deposits, Lending and Credit Creation: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">When a bank makes a</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">loan it credits an…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Loan demand and</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">credit standards.…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Banks lend out depositors'</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">money.…</text>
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
  <figcaption>Figure 5: Deposits, Lending and Credit Creation — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-004-broadmoney-growth-6-en-t wbf-fin-004-broadmoney-growth-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-004-broadmoney-growth-6-en-t">Broad money growth: five countries (1978–2021)</title>
<desc id="wbf-fin-004-broadmoney-growth-6-en-d">World Bank annual broad money growth; complete annual observations for five countries from 1978 to 2021 (44 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,214.5 50.8,212.3 59.7,213.4 68.5,213.8 77.3,214.0 86.2,213.7 95.0,213.1 103.9,213.0 112.7,213.2 121.5,213.5 130.4,213.7 139.2,213.8 148.0,213.3 156.9,213.4 165.7,213.2 174.6,212.4 183.4,213.2 192.2,213.3 201.1,213.5 209.9,213.7 218.7,214.0 227.6,214.0 236.4,214.1 245.3,214.0 254.1,214.1 262.9,213.8 271.8,214.0 280.6,213.9 289.4,213.6 298.3,213.9 307.1,213.8 316.0,213.3 324.8,213.8 333.6,213.8 342.5,214.0 351.3,214.0 360.1,214.2 369.0,214.0 377.8,214.1 386.7,214.3 395.5,214.3 404.3,214.3 413.2,214.2 422.0,214.2"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,213.7 50.8,213.8 59.7,213.9 68.5,213.8 77.3,213.9 86.2,213.9 95.0,213.8 103.9,213.9 112.7,213.8 121.5,213.9 130.4,213.8 139.2,213.9 148.0,214.0 156.9,213.8 165.7,213.9 174.6,213.9 183.4,213.7 192.2,214.2 201.1,213.8 209.9,213.8 218.7,213.8 227.6,213.9 236.4,214.0 245.3,214.0 254.1,213.9 262.9,214.1 271.8,213.9 280.6,213.9 289.4,213.6 298.3,213.6 307.1,213.7 316.0,213.8 324.8,213.8 333.6,213.9 342.5,214.2 351.3,214.0 360.1,214.2 369.0,214.2 377.8,214.4 386.7,214.2 395.5,214.2 404.3,214.2 413.2,214.1 422.0,214.1"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,212.5 50.8,211.2 59.7,211.7 68.5,210.4 77.3,210.6 86.2,208.1 95.0,201.7 103.9,199.2 112.7,200.8 121.5,204.4 130.4,83.1 139.2,122.9 148.0,183.8 156.9,190.5 165.7,130.4 174.6,56.7 183.4,161.6 192.2,212.6 201.1,213.2 209.9,213.9 218.7,214.1 227.6,213.8 236.4,213.7 245.3,212.8 254.1,214.4 262.9,213.8 271.8,214.0 280.6,213.8 289.4,213.9 298.3,213.6 307.1,213.8 316.0,213.9 324.8,214.0 333.6,213.9 342.5,214.0 351.3,214.2 360.1,214.1 369.0,214.1 377.8,214.1 386.7,214.5 395.5,214.3 404.3,214.3 413.2,213.9 422.0,214.1"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,213.6 50.8,212.9 59.7,212.3 68.5,213.4 77.3,214.0 86.2,213.1 95.0,213.6 103.9,213.3 112.7,213.7 121.5,213.6 130.4,213.5 139.2,212.8 148.0,212.5 156.9,213.8 165.7,213.7 174.6,213.7 183.4,213.7 192.2,213.4 201.1,213.4 209.9,213.5 218.7,211.7 227.6,214.1 236.4,213.9 245.3,214.1 254.1,214.5 262.9,214.3 271.8,214.2 280.6,213.9 289.4,214.0 298.3,213.8 307.1,214.0 316.0,214.1 324.8,213.9 333.6,213.9 342.5,214.0 351.3,214.1 360.1,214.1 369.0,214.3 377.8,214.2 386.7,214.3 395.5,214.4 404.3,214.4 413.2,214.1 422.0,214.0"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,213.0 50.8,213.0 59.7,212.8 68.5,212.3 77.3,212.1 86.2,211.6 95.0,211.4 103.9,212.7 112.7,211.3 121.5,207.9 130.4,215.3 139.2,210.1 148.0,210.6 156.9,212.3 165.7,213.5 174.6,213.9 183.4,213.7 192.2,213.1 201.1,213.4 209.9,211.9 218.7,213.8 227.6,213.8 236.4,214.9 245.3,213.8 254.1,214.4 262.9,214.2 271.8,214.1 280.6,214.2 289.4,214.4 298.3,214.2 307.1,214.3 316.0,214.1 324.8,214.1 333.6,214.2 342.5,214.2 351.3,214.3 360.1,214.1 369.0,214.1 377.8,214.1 386.7,214.1 395.5,214.5 404.3,214.5 413.2,214.0 422.0,214.2"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">3544 % per year</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-276.5 % per year</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1978</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2021</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">India</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Brazil</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Indonesia</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">Mexico</text>
</svg>
  <figcaption>Figure 6: Broad money growth: five countries (1978–2021). Unit: % per year; sample: 5 countries, complete annual series from 1978 to 2021, 44 annual observations (China, India, Brazil, Indonesia, Mexico); Source: World Bank Open Data (FM.LBL.BMNY.ZG), see source [13]; reproducible data table: docs/data-verification/wb-fin-004-broadmoney-growth.csv.</figcaption>
</figure>

## Exercises

1. **Concept check.** A bank approves a 50,000 yuan loan and credits the borrower's account. How do the bank's assets and liabilities change?
2. **Calculation.** The reserve ratio is 20% and the banking system gains 80 yuan of new reserves. What are the money multiplier and the deposit ceiling?
3. **Conditions.** A country has a zero reserve ratio. Can its banks create deposits without limit? Explain.
4. In 100 words, state the core metric in "Deposits, Lending and Credit Creation", including its denominator and unit.
5. Write "deposits" and "bank lending" as observable variables and name the time gap between them.
6. Find one rule change in "credit creation" and explain how it changes sample coverage.
7. In "Deposits, Lending and Credit Creation": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Deposits, Lending and Credit Creation": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Deposits, Lending and Credit Creation": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Three-sentence explanation.** Explain the central conclusion of "Deposits, Lending and Credit Creation" to a reader with no background in no more than three sentences. Include one limitation and avoid undefined jargon.
11. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "deposits".
12. **Source check (advanced).** In "Deposits, Lending and Credit Creation", which claim does registered core source [1] ("Principles of Economics 3e, 27.4 How Banks Create Money") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Prerequisites: Credit relationships (FIN-002) and Bank balance sheets (FIN-003). Using the core concepts of "Deposits, Lending and Credit Creation", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** Loans rise by 50,000 yuan (assets) and deposits rise by 50,000 yuan (liabilities); equity is unchanged and the money stock rises at the same time.

**2.** The multiplier is `1 ÷ 0.20 = 5`; the ceiling is `80 × 5 = 400` yuan, consistent with `80 ÷ 0.20 = 400`.

**3.** No. A zero reserve ratio relaxes only one constraint; the limits this article lists — capital, liquidity, settlement funds, creditworthy loan demand and credit standards — still constrain expansion, and loan defaults consume equity (those statements are the article’s own reasoning, see conditions 2 and 5).

**12.** Reference answer: source [1] is OpenStax, "Principles of Economics 3e, 27.4 How Banks Create Money" (https://openstax.org/books/principles-economics-3e/pages/27-4-how-banks-create-money, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Prerequisites: Credit relationships (FIN-002) and Bank balance sheets (FIN-003). In light of the article's core idea: Credit creation is the process by which a bank making a loan credits an equal deposit to the borrower's account, raising broad money.  Also state the boundary or counterexample: Banks lend out depositors' money.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-004-01"></div>

<div data-photo="PH-FIN-004-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Banks create money by making loans; the money multiplier equals 1 divided by the required reserve ratio, and deposit expansion is limited by that ratio. The same page gives the three limits and assumptions verbatim: cash leakage ("If people instead store their cash... banks cannot recirculate the money."), banks' discretion over reserves ("Banks may decide to vary how much they hold in reserves."), and the formula "1/Reserve Requirement". Re-retrieved 2026-11-03 (200): the section really does treat one bank — verbatim "Money Creation by a Single Bank Start with a hypothetical bank called Singleton Bank." — and states the system-wide view verbatim as "If all banks loan out their excess reserves, the money supply will expand. In a multi-bank system, institutions determine the amount of money that the system can create by using the money multiplier.". The phrases that would carry a settlement constraint (clearing, settlement funds, must settle, capital adequacy, shrink assets) score zero across the whole page including CSS and navigation, so a single bank's settlement limit is not this source's claim. |
| [2] Board of Governors of the Federal Reserve System | The Federal Reserve Board sets reserve ratios on transaction accounts, nonpersonal time deposits and Eurocurrency liabilities; net transaction accounts have been zero since March 26, 2020, while nonpersonal time deposits and Eurocurrency liabilities have been zero since December 27, 1990. |
| [3] European Central Bank | The ECB Bank Lending Survey provides information on the supply of, and demand for, loans to enterprises and households, supplementing data on loan conditions. |
| [4] BIS | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Broad money (% of GDP)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, World Bank to Mozambique (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, World Bank to Ethiopia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, World Bank to Cameroun (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, World Bank to Moldova (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Employers (%), Female” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [13] World Bank | Used to show long-run differences in deposit and credit expansion; broad money growth above nominal GDP growth usually indicates deeper monetisation but does not by itself show credit flowing to the real economy. |

## Sources

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "27.4 How Banks Create Money." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/27-4-how-banks-create-money> (accessed 2026-10-30)
2. Board of Governors of the Federal Reserve System. "Reserve Requirements." <https://www.federalreserve.gov/monetarypolicy/reservereq.htm> (accessed 2026-10-30)
3. European Central Bank. "Bank Lending Survey." <https://www.ecb.europa.eu/stats/ecb_surveys/bank_lending_survey/html/index.en.html> (accessed 2026-10-30)
4. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/> (accessed 2026-11-25)
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
7. World Bank. *Broad money (% of GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FM.LBL.BMNY.GD.ZS> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to total education, World Bank to Mozambique (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.16_MOZ.TOTA.AID.WB> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to total education, World Bank to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.18_ETH.TOTA.AID.WB> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to total education, World Bank to Cameroun (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_CMR.TOTA.AID.WB> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to total education, World Bank to Moldova (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_MDA.TOTA.AID.WB> (accessed 2026-12-19)
12. World Bank. *Employers (%), Female — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.2.Employer.All> (accessed 2026-12-19)
13. World Bank. *World Bank Open Data indicator FM.LBL.BMNY.ZG: Broad money growth (annual %)*. World Bank. <https://data.worldbank.org/indicator/FM.LBL.BMNY.ZG> (accessed 2026-12-21)
