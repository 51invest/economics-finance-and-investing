---
lang: en
title: 'Tokenized Deposits and Stablecoins: The Ledger of Payment Infrastructure'
slug: tokenized-deposits-and-stablecoin-infrastructure
summary: >-
  Stablecoins and tokenized deposits both move “deposits” onto programmable
  ledgers, but the obligor, reserve assets and redemption rights differ. Safety
  cannot be read from the on-chain price alone; it depends on reserve cover,
  redemption order, settlement finality and who bears a run.
---

## Definition

A **stablecoin** is usually a private issuer’s promise to redeem at par, backed by reserve assets. A **tokenized deposit** is a bank deposit represented on a distributed ledger; the liability remains the bank’s. A **central bank digital currency (CBDC)** is a direct central-bank liability. All three can use the same cryptography, but their legal obligations differ[1].

**Reserve cover** is the market value of reserve assets divided by outstanding tokens; **settlement finality** is the point at which a transfer cannot be reversed. On-chain confirmation is not legal finality; the issuer, custodian and bank can still fail[3].

## Intuition

A stablecoin is like a redeemable locker ticket: the ticket circulates, and the locker holds cash and short-term bonds. If everyone comes at once, whether the assets can be sold at par and in what order decides whether the ticket is truly stable. A tokenized deposit is more like an electronic key to a bank account: the key can change hands, but the account liability stays with the bank.

Technology changes the booking and transfer method, not three old questions: who owes you, can the assets be liquidated, and who stands first in line if something fails.

## Formal expression

Let outstanding tokens be \(T\) and reserve assets \(R\). Reserve cover is:

$$
C=\frac{R}{T}
$$

If redemptions of size \(r\) occur and liquid assets are sold at haircut \(h\), post-run cover is:

$$
C'=\frac{R(1-h)-r}{T-r}
$$

Settlement cost can be written as:

$$
\text{Cost}=F+v\,Q
$$

\(F\) is fixed access cost, \(v\) is variable cost per payment and \(Q\) is the number of payments. On-chain transfer lowers some variable costs, but compliance, custody and liquidity costs remain.

| Item | Stablecoin | Tokenized deposit | CBDC |
|---|---|---|---|
| Obligor | Private issuer | Bank | Central bank |
| Reserve | Issuer assets | Bank balance sheet | Central-bank liability |
| Redemption | Against issuer | Against bank | Against central bank |
| Main risk | Reserves and run | Bank credit | Privacy and policy |

## When it applies

- Reserve assets must be liquid, transparent and auditable; short-term bonds can still trade at a discount in stress.
- Redemption order and legal priority must be clear; the same token can represent different rights in different jurisdictions.
- Settlement finality must be guaranteed by law and systems, not only by block confirmations.
- Responsibility across issuer, custodian, bank and wallet provider must be traceable; a technical failure is not an excuse.
- Cross-border payments still face FX, sanctions compliance and local licensing; on-chain speed is not cross-border legality.
- Privacy and anti-money-laundering requirements must be designed with payment efficiency, not bolted on afterwards.

## Example and calculation

A stablecoin has 100 units outstanding and 100 units of reserves, of which 102 units are quickly realizable; coverage is 102%. If 30 units are redeemed, remaining reserves are 72 and remaining tokens 70, so coverage is about 102.9%. If liquid assets take a 10% haircut in stress, realizable value is 64.8 and coverage against 70 falls to 92.6%.

| Item | Value | Note |
|---|---|---|
| Outstanding tokens | 100 | Liability |
| Reserve assets | 102 | Quickly realizable |
| Initial cover | 102% | 102/100 |
| Redemption | 30 | Stress scenario |
| Post-run cover | 92.6% | 64.8/70 |

If 20% of reserves take more than three months to realize, initial cover may still look like 102%, but stress cover can fall below 90%. That is the difference between “fully backed on paper” and “redeemable under stress”.

## Figures

<figure>
  <svg role="img" aria-labelledby="fig-fin-037-1-title fig-fin-037-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-037-1-title">The chain from reserves to redemption cover</title>
    <desc id="fig-fin-037-1-desc">Issue 100 tokens 100, Reserves 102 102, Stress cover 92.6% 92.6%. Initial cover is 102%; after 30 redemptions and a 10% haircut it falls to 92.6%. Units: token units and percent; numbers are teaching assumptions. Teaching mechanism figure.</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">C=R/T；C’=(R(1-h)-r)/(T-r)</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Issue 100 tokens</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">100</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">private liability</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">on-chain</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Reserves 102</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">102</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">cash and bills</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">auditable</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Stress cover 92.6%</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">92.6%</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">run 30</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">haircut 10%</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Fully backed on paper is not redeemable in stress</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">Initial cover is 102%; after 30 redemptions and a 10% haircut it falls to 92.6%. Units: token units and percent; numbers are teaching assumptions.</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 1:Issue 100 tokens, Reserves 102, Stress cover 92.6%. Initial cover is 102%; after 30 redemptions and a 10% haircut it falls to 92.6%. Units: token units and percent; numbers are teaching assumptions. Teaching mechanism figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-037-2-title fig-fin-037-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-037-2-title">Stablecoin redemption stress example</title>
    <desc id="fig-fin-037-2-desc">Stablecoin redemption stress example. Initial state: Tokens 100, Reserves 102, Cover 102%; After stress: Tokens 70, Reserves 64.8, Cover 92.6%. After 30 redemptions and a 10% liquid-asset haircut, 70 tokens remain against 64.8 realizable reserves. Units: token units and percent; numbers are teaching assumptions. Numbers are teaching assumptions.</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">C=102/100；C’=64.8/70=92.6%</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Initial state</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Tokens</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">100</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Reserves</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">102</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Cover</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">102%</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">After stress</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Tokens</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">70</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Reserves</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">64.8</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Cover</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">92.6%</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">After 30 redemptions and a 10% liquid-asset haircut, 70 tokens remain against 64.8 realizable reserves. Units: token units and percent; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 2:Stablecoin redemption stress example. Initial state: Tokens 100, Reserves 102, Cover 102%; After stress: Tokens 70, Reserves 64.8, Cover 92.6%. After 30 redemptions and a 10% liquid-asset haircut, 70 tokens remain against 64.8 realizable reserves. Units: token units and percent; numbers are teaching assumptions. Numbers are teaching assumptions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-037-3-title fig-fin-037-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-037-3-title">Stablecoin versus tokenized deposit</title>
    <desc id="fig-fin-037-3-desc">Stablecoin versus tokenized deposit. Stablecoin: Obligor issuer, Protection reserve assets, Failure order issuer’s creditors; Tokenized deposit: Obligor bank, Protection deposit insurance, Failure order bank’s creditors. Both can run on a ledger, but the claimant and protection differ; on-chain price does not replace legal rights. Units: qualitative comparison; numbers are teaching assumptions. Teaching comparison figure.</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Stablecoin</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Obligor</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">issuer</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Protection</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">reserve assets</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Failure order</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">issuer’s creditors</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Tokenized deposit</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Obligor</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">bank</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Protection</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">deposit insurance</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Failure order</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">bank’s creditors</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">Both can run on a ledger, but the claimant and protection differ; on-chain price does not replace legal rights. Units: qualitative comparison; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 3:Stablecoin versus tokenized deposit. Stablecoin: Obligor issuer, Protection reserve assets, Failure order issuer’s creditors; Tokenized deposit: Obligor bank, Protection deposit insurance, Failure order bank’s creditors. Both can run on a ledger, but the claimant and protection differ; on-chain price does not replace legal rights. Units: qualitative comparison; numbers are teaching assumptions. Teaching comparison figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-037-4-title fig-fin-037-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-037-4-title">6 conditions for payment infrastructure</title>
    <desc id="fig-fin-037-4-desc">6 conditions for payment infrastructure. Auditable reserves; Clear redemption; Settlement finality; Traceable liability; Cross-border compliant; Acceptable privacy. If one condition fails, payment efficiency may come at legal or credit risk; whether to use a ledger depends on these conditions. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Check reserves, redemption, finality and compliance</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Auditable reserves</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">transparent and verified</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Clear redemption</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">order and limits</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Settlement finality</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">law and systems</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Traceable liability</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">issuer/custodian/bank</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Cross-border compliant</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">licensing and sanctions</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Acceptable privacy</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">AML and data</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">If one condition fails, payment efficiency may come at legal or credit risk; whether to use a ledger depends on these conditions. Units: condition checklist; numbers are teaching assumptions.</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 4:6 conditions for payment infrastructure. Auditable reserves; Clear redemption; Settlement finality; Traceable liability; Cross-border compliant; Acceptable privacy. If one condition fails, payment efficiency may come at legal or credit risk; whether to use a ledger depends on these conditions. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</figcaption>
</figure>

## Common mistakes

**“A 1:1 market price means safe.”** Market price reflects marginal trades, not large-redemption liquidity and legal order[2].

**“A stablecoin is a digital deposit.”** Deposits carry deposit insurance and bank supervision; a stablecoin is a private liability with a different claimant[1].

**“On-chain settlement removes cross-border cost.”** On-chain settlement is fast, but FX, compliance, licensing and custody still cost money; total cost is the whole chain[3].

## Reading checklist

A final check is the sensitivity of the result to the discount rate and terminal value. If a one-point change in the discount rate flips the recommendation, the conclusion is a rate view, not a business view. Report the range and the assumptions that would have to hold for the base case to survive.

## Further check

Before applying “Tokenized Deposits and Stablecoins: The Ledger of Payment Infrastructure”, test the weakest link between “Stablecoins, tokenized deposits and CBDCs” and “Reserve cover and redemption order”. Write down the observable proxy, the direction of the causal link and the condition under which the link reverses. Then ask whether the data are measured at the same frequency and definition as the decision, and whether a cost or lag sits between the signal and the outcome. If the chain cannot be stated without hand-waving, the result is a description, not a usable claim. Run one counterexample and one stress case before extending the conclusion to another market, period or population.


### Decision sheet: Stablecoins, tokenized deposits and CBDCs, Reserve cover and redemption order and Settlement finality and payment infrastructure on one table

This reconciliation sheet does not start with “worth it” or “not worth it”. Ask when the cash flows occur, who bears which risk, and whether “Stablecoins, tokenized deposits and CBDCs” and “Reserve cover and redemption order” share the same scope. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion.

The first line is Stablecoins, tokenized deposits and CBDCs: nominal or real, before or after tax, annualised or period value? Is the denominator principal, assets or income? ““A 1:1 market price means safe.”” often comes from mixing two denominators. Write the interest basis, the fee convention and the start date before comparing yields.

The second line is the transmission from Reserve cover and redemption order to Settlement finality and payment infrastructure: fees, tenor, liquidity or credit conditions change one cash flow first, then the result. Order the statement by date, not by percentage; cash arriving today and cash arriving in two days can be two different trades.

FIN-037: The third line is the worked example: copy the dates, amounts, interest basis and fee convention into one cash-flow table and recompute, then change one parameter to see whether the terminal value flips. If a cent is missing, find the date it belongs to; if the fee is charged on the gross balance rather than deducted from the net rate, the terminal value will be lower still.

FIN-037: The fourth line is the refutation: if the fee is charged on assets, the tenor is shortened, the credit spread widens or the liquidity discount grows, does the conclusion reverse? The switch point is the product boundary, not a slogan about the long run.

FIN-037: Put taxes and rights back in. Tax changes the ranking, fees change the terminal value, and early redemption, penalties and guarantees change executability. On one statement, nominal yield, after-tax yield and redemption value must be separate lines.

FIN-037: If only one line can survive, keep the date and amount of the Settlement finality and payment infrastructure cash flow: when it comes in, when it goes out, and who bears the loss first. Compress the rest, but not this line; it decides whether the trade can actually be executed.

FIN-037: This sheet is not a one-off exercise. Whenever a new number appears, return to the Stablecoins, tokenized deposits and CBDCs or Settlement finality and payment infrastructure cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

FIN-037: When archiving the sheet for “Tokenized Deposits and Stablecoins: The Ledger of Payment Infrastructure”, write the Stablecoins, tokenized deposits and CBDCs and Settlement finality and payment infrastructure headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

FIN-037: How to use the source: see the full citation at the end of the article. It supports the product definition or calculation convention, not a return promise. Cite author, title, year and access date in full, and do not treat an example number as a market quote.

## Related

- Relationship to **FIN-029 Foundations of Digital Finance**:The parent article gives the module's overall frame; this article isolates “reserves, redemption and settlement finality for on-chain deposits” and turns it into a worked example and explicit conditions.
- Relationship to **FIN-028 The International Financial System**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “reserves, redemption and settlement finality for on-chain deposits”.
- Relationship to **MKT-024 Digital Assets and Digital Finance**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “reserves, redemption and settlement finality for on-chain deposits”.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. Structure question: who is the obligor for a stablecoin, a tokenized deposit and a CBDC? If the issuer fails, who does the holder claim against?
2. Cover question: 120 tokens outstanding, reserves 126, liquid-asset haircut 8%, redemptions 40. What is post-run coverage?
3. Conditions question: a firm wants to use a stablecoin for cross-border payments. List three reserve and legal conditions to check, and explain why “on-chain confirmation” is not “legal finality”.
4. In 100 words, state the core metric in "Tokenized Deposits and Stablecoins: Accounts for Payment Infrastructure", including its denominator and unit.
5. Write "Stablecoins, tokenized deposits and CBDCs" and "Reserve cover and redemption order" as observable variables and name the time gap between them.
6. Find one rule change in "Settlement finality and payment infrastructure" and explain how it changes sample coverage.
7. In "Tokenized Deposits and Stablecoins: The Ledger of Payment Infrastructure": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Tokenized Deposits and Stablecoins: The Ledger of Payment Infrastructure": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Tokenized Deposits and Stablecoins: The Ledger of Payment Infrastructure": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Misreading repair.** Choose one common misreading about "Stablecoins, tokenized deposits and CBDCs" from the boundaries section, and show with a counterexample or an order-of-magnitude estimate why it fails.
11. **Source check.** Return to source [1], Central bank digital currencies: foundational principles and core features, and locate one checkable fact about "Stablecoins, tokenized deposits and CBDCs" used in "Tokenized Deposits and Stablecoins: The Ledger of Payment Infrastructure". Record its publication date and definition; if the figure were later revised, identify which conclusion in the article would need rewriting.
12. **Source check (advanced).** In "Tokenized Deposits and Stablecoins: The Ledger of Payment Infrastructure", which claim does registered core source [1] ("Central bank digital currencies: foundational principles and core features") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Relationship to FIN-029 Foundations of Digital Finance:The parent article gives the module's overall frame; this article isolates “reserves, redemption and settlement finality for on-chain deposits” and turns it into a…. Using the core concepts of "Tokenized Deposits and Stablecoins: The Ledger of Payment Infrastructure", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**12.** Reference answer: source [1] is Bank for International Settlements, "Central bank digital currencies: foundational principles and core features" (https://www.bis.org/publ/othp33.htm, accessed 2026-11-24), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Relationship to FIN-029 Foundations of Digital Finance:The parent article gives the module's overall frame; this article isolates “reserves, redemption and settlement finality for on-chain deposits” and turns it into a worked example and e…. In light of the article's core idea: A stablecoin is usually a private issuer’s promise to redeem at par, backed by reserve assets.  Also state the boundary or counterexample: Reserve assets must be liquid, transparent and auditable; short-term bonds can still trade at a discount in stress.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-037-01"></div>

<div data-photo="PH-FIN-037-02"></div>

<div data-photo="PH-FIN-037-03"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Bank for International Settlements | Used to check the public concept, institutional or historical background for “tokenized deposits and stablecoins”; numerical examples are teaching assumptions, not statistics. |
| [2] U.S. Securities and Exchange Commission | Used to check the public concept, institutional or historical background for “tokenized deposits and stablecoins”; numerical examples are teaching assumptions, not statistics. |
| [3] Financial Stability Board | Used to check the public concept, institutional or historical background for “tokenized deposits and stablecoins”; numerical examples are teaching assumptions, not statistics. |
| [4] Federal Reserve | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] BIS | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Interest rate spread (lending rate minus deposit rate, %)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “1101180:Sugar, jam, honey, chocolate and confectionery” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “110119:Food products nec (Class)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “1101190:Food products n.e.c. (Class)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “110120:NON-ALCOHOLIC BEVERAGES” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Bank for International Settlements, *Central bank digital currencies: foundational principles and core features*, Bank for International Settlements. https://www.bis.org/publ/othp33.htm
2. U.S. Securities and Exchange Commission, *Crypto Assets*, U.S. Securities and Exchange Commission. https://www.sec.gov/securities-topics/crypto-assets
3. Financial Stability Board, *Regulation, Supervision and Oversight of Crypto-Asset Activities and Markets*, Financial Stability Board. https://fsb.org/wp-content/uploads/P111022-3.pdf
4. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
5. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
6. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/> (accessed 2026-11-25)
7. World Bank. *Interest rate spread (lending rate minus deposit rate, %) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FR.INR.LNDP> (accessed 2026-12-19)
8. World Bank. *1101180:Sugar, jam, honey, chocolate and confectionery — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1101180> (accessed 2026-12-19)
9. World Bank. *110119:Food products nec (Class) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110119> (accessed 2026-12-19)
10. World Bank. *1101190:Food products n.e.c. (Class) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1101190> (accessed 2026-12-19)
11. World Bank. *110120:NON-ALCOHOLIC BEVERAGES — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110120> (accessed 2026-12-19)
