---
lang: en
title: 'Insurance Pricing and Pension Liabilities: The Ledger of Risk Sharing'
slug: insurance-pricing-and-pension-liabilities
summary: >-
  Insurance does not abolish risk; it pools many small-probability, large-loss
  exposures into a predictable pool. Premium must cover expected claims,
  expenses and capital, while reserves must cover future benefits. Pensions
  separate current contributions from future promises; a funding gap is
  eventually closed by contributions, investment returns or public money.
---


## Definition

**Insurance** pools many similar but largely independent exposures and exchanges premiums for a promise to pay affected members. The **risk premium** is the present value of expected claims; the **expense loading** covers acquisition, underwriting, administration and capital; **reserves** are obligations for claims already incurred but not settled; **reinsurance** transfers part of the tail risk to another insurer[1][2].

A **pension liability** is the present value of promised future benefits. Pay-as-you-go systems use current contributions to pay current retirees; funded systems invest contributions. Both can run gaps, but the timing and legal bearer of the gap differ[3].

## Intuition

Insurance is a shared water tank: everyone pours in a little, and whoever has a fire draws from it. The tank must be large enough, but not so large that nobody wants to maintain it. Premiums too low drain the tank; premiums too high drive members away. Actuarial work turns “how often, how large, how much buffer” into checkable numbers.

A pension is a bill stretched across decades: contribute while working, receive after retiring. The system must answer three questions: where is the money now, is the return assumption credible, and who pays if it falls short. Separating these questions shows that a pension gap is an intertemporal allocation, not a moral verdict.

## Formal expression

A simplified risk premium is:

$$
P=\frac{E[L]+C}{1-e}
$$

\(E[L]=p\,L\) is expected claims, \(p\) is loss probability, \(L\) is loss size, \(C\) is fixed cost and \(e\) is expense loading. Reserve \(R\) covers incurred-but-not-reported claims and future cash flows:

$$
R=PV(\text{claims})+\text{safety margin}-PV(\text{premiums received})
$$

The pension gap is:

$$
G=PV(\text{future benefits})-PV(\text{future contributions})-A_0
$$

\(A_0\) is current assets. If \(G>0\), the gap must be closed by higher contributions, lower benefits, higher investment returns or public funding.

| Item | Role | Convention in this article |
|---|---|---|
| Risk premium | Covers expected claims | \(pL\) |
| Expense loading | Operations and capital | \(e\) |
| Reserves | Incurred but unsettled | PV of future cash flows |
| Reinsurance | Transfers tail risk | Ceded share of claims |

## When it applies

- Risks in the pool should be relatively independent; otherwise one systemic event damages every member at once.
- Loss probability and size must be estimable; new or extreme tail risks need thicker capital or reinsurance.
- Reserve assumptions must separate reported, incurred-but-not-reported and future business; one discount rate cannot cover all.
- The pension discount rate must match benefit timing and risk; a high-return assumption lowers the liability on paper and pushes the gap into the future.
- Reinsurance reduces one insurer’s tail risk but adds counterparty risk; capital and reinsurance are layers, not substitutes.

## Example and calculation

Suppose 1000 similar policies, each with a 2% loss probability and a 50-unit loss, fixed cost 0.2 units per policy and a 20% expense loading. Expected claims per policy are \(2\%×50=1.0\) unit; the risk premium is \((1.0+0.2)/(1-20\%)=1.5\) units.

| Item | Value | Note |
|---|---|---|
| Policies | 1000 | Pool size |
| Loss probability | 2% | Per policy |
| Loss size | 50 | Claim amount |
| Expected claims per policy | 1.0 | 2% × 50 |
| Premium per policy | 1.5 | (1.0 + 0.2)/0.8 |

If the actual claims rate rises to 3%, expected claims per policy become 1.5 units; the old 1.5 premium covers claims but leaves nothing for expenses and capital. If reinsurance cedes 30% of claims, the insurer’s retained tail falls, but it pays a reinsurance premium; net capital relief need not fall proportionally.

Pension example: present value of future benefits 100, present value of future contributions 70, current assets 20; the gap is \(100-70-20=10\). If the return assumption falls from 4% to 2%, the benefit present value may rise to 110 and the gap to 20. The assets did not “disappear”; the discount rate and the promise horizon changed the ledger.

## Figures

<figure>
  <svg role="img" aria-labelledby="fig-fin-035-1-title fig-fin-035-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-035-1-title">The chain from premium to reserve and pension gap</title>
    <desc id="fig-fin-035-1-desc">Risk pool 1000 1000, Expected claims 1.0 1.0, Premium 1.5 1.5. Premium covers current risk, reserves cover incurred but unsettled claims, and the pension gap covers future benefits. Units: policies, funding units and percent; numbers are teaching assumptions. Teaching mechanism figure.</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">P=(E[L]+C)/(1-e)；G=PV(B)-PV(C)-A0</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Risk pool 1000</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">1000</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">independent</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">law of large numbers</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Expected claims 1.0</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">1.0</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">probability 2%</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">loss 50</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Premium 1.5</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">1.5</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">loading 20%</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">capital buffer</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Reserves and pension gaps are different ledgers</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">Premium covers current risk, reserves cover incurred but unsettled claims, and the pension gap covers future benefits. Units: policies, funding units and percent; numbers are teaching assumptions.</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 1:Risk pool 1000, Expected claims 1.0, Premium 1.5. Premium covers current risk, reserves cover incurred but unsettled claims, and the pension gap covers future benefits. Units: policies, funding units and percent; numbers are teaching assumptions. Teaching mechanism figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-035-2-title fig-fin-035-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-035-2-title">Risk premium for 1000 policies</title>
    <desc id="fig-fin-035-2-desc">Risk premium for 1000 policies. One policy: Size 1, Expected loss 1.0, Premium 1.5; Whole pool: Size 1000, Expected loss 1000, Premium 1500. Expected claims are 1.0 per policy and premium 1.5; for 1000 policies, expected claims are 1000 and premium 1500. Units: policies and funding units; numbers are teaching assumptions. Numbers are teaching assumptions.</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">P=(2%×50+0.2)/(1-20%)=1.5</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">One policy</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Size</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">1</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Expected loss</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">1.0</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Premium</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">1.5</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Whole pool</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Size</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">1000</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Expected loss</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">1000</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Premium</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">1500</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">Expected claims are 1.0 per policy and premium 1.5; for 1000 policies, expected claims are 1000 and premium 1500. Units: policies and funding units; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 2:Risk premium for 1000 policies. One policy: Size 1, Expected loss 1.0, Premium 1.5; Whole pool: Size 1000, Expected loss 1000, Premium 1500. Expected claims are 1.0 per policy and premium 1.5; for 1000 policies, expected claims are 1000 and premium 1500. Units: policies and funding units; numbers are teaching assumptions. Numbers are teaching assumptions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-035-3-title fig-fin-035-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-035-3-title">Pay-as-you-go versus funded pensions</title>
    <desc id="fig-fin-035-3-desc">Pay-as-you-go versus funded pensions. Pay-as-you-go: Funding current contributions, Gap bearer taxpayers/future generation, Key risk demographics; Funded: Funding investment returns, Gap bearer participants/sponsors, Key risk market return. Both systems can run gaps; the difference is when the gap appears and who bears it. Units: institutional comparison; numbers are teaching assumptions. Teaching comparison figure.</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Pay-as-you-go</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Funding</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">current contributions</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Gap bearer</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">taxpayers/future generation</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Key risk</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">demographics</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Funded</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Funding</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">investment returns</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Gap bearer</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">participants/sponsors</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Key risk</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">market return</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">Both systems can run gaps; the difference is when the gap appears and who bears it. Units: institutional comparison; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 3:Pay-as-you-go versus funded pensions. Pay-as-you-go: Funding current contributions, Gap bearer taxpayers/future generation, Key risk demographics; Funded: Funding investment returns, Gap bearer participants/sponsors, Key risk market return. Both systems can run gaps; the difference is when the gap appears and who bears it. Units: institutional comparison; numbers are teaching assumptions. Teaching comparison figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-035-4-title fig-fin-035-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-035-4-title">6 conditions for insurance and pension pricing</title>
    <desc id="fig-fin-035-4-desc">6 conditions for insurance and pension pricing. Risks are independent; Losses are estimable; Expenses are allocable; Capital is adequate; Reinsurance is available; Discount rate matches. If any condition fails, premium or reserves may be understated; whether insurance is the right tool depends on these conditions. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Check the pool, estimates and capital before pricing</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Risks are independent</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">otherwise joint losses</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Losses are estimable</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">probability and size</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Expenses are allocable</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">acquisition and admin</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Capital is adequate</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">tail-risk buffer</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Reinsurance is available</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">counterparty risk</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Discount rate matches</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">horizon and risk</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">If any condition fails, premium or reserves may be understated; whether insurance is the right tool depends on these conditions. Units: condition checklist; numbers are teaching assumptions.</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 4:6 conditions for insurance and pension pricing. Risks are independent; Losses are estimable; Expenses are allocable; Capital is adequate; Reinsurance is available; Discount rate matches. If any condition fails, premium or reserves may be understated; whether insurance is the right tool depends on these conditions. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</figcaption>
</figure>

## Common mistakes

**“Insurance is gambling.”** Insurance handles estimable probabilities and correlations; gambling creates new risk. The only shared feature is uncertainty[1].

**“Reserves are profit.”** Reserves are liabilities, not distributable profit. Releasing reserves raises current profit but shrinks the buffer for future claims.

**“A pension gap can be filled by a higher return assumption.”** A higher assumption changes the present value on paper, not the future return. More risk can make the gap appear later and larger[3].

### Decision sheet: Risk pooling and insurance pricing, Reserves, reinsurance and capital and Pension contributions and benefit liabilities on one table

This reconciliation sheet does not start with “worth it” or “not worth it”. Ask when the cash flows occur, who bears which risk, and whether “Risk pooling and insurance pricing” and “Reserves, reinsurance and capital” share the same scope. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion.

The first line is Risk pooling and insurance pricing: nominal or real, before or after tax, annualised or period value? Is the denominator principal, assets or income? ““Insurance is gambling.”” often comes from mixing two denominators. Write the interest basis, the fee convention and the start date before comparing yields.

The second line is the transmission from Reserves, reinsurance and capital to Pension contributions and benefit liabilities: fees, tenor, liquidity or credit conditions change one cash flow first, then the result. Order the statement by date, not by percentage; cash arriving today and cash arriving in two days can be two different trades.

FIN-035: The third line is the worked example: copy the dates, amounts, interest basis and fee convention into one cash-flow table and recompute, then change one parameter to see whether the terminal value flips. If a cent is missing, find the date it belongs to; if the fee is charged on the gross balance rather than deducted from the net rate, the terminal value will be lower still.

FIN-035: The fourth line is the refutation: if the fee is charged on assets, the tenor is shortened, the credit spread widens or the liquidity discount grows, does the conclusion reverse? The switch point is the product boundary, not a slogan about the long run.

FIN-035: Put taxes and rights back in. Tax changes the ranking, fees change the terminal value, and early redemption, penalties and guarantees change executability. On one statement, nominal yield, after-tax yield and redemption value must be separate lines.

FIN-035: If only one line can survive, keep the date and amount of the Pension contributions and benefit liabilities cash flow: when it comes in, when it goes out, and who bears the loss first. Compress the rest, but not this line; it decides whether the trade can actually be executed.

FIN-035: This sheet is not a one-off exercise. Whenever a new number appears, return to the Risk pooling and insurance pricing or Pension contributions and benefit liabilities cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

FIN-035: When archiving the sheet for “Insurance Pricing and Pension Liabilities: The Ledger of Risk Sharing”, write the Risk pooling and insurance pricing and Pension contributions and benefit liabilities headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

FIN-035: How to use the source: see the full citation at the end of the article. It supports the product definition or calculation convention, not a return promise. Cite author, title, year and access date in full, and do not treat an example number as a market quote.

## Related

- Relationship to **FIN-027 Insurance and Pension Systems**:The parent article gives the module's overall frame; this article isolates “how premiums, reserves and pension gaps are computed and allocated” and turns it into a worked example and explicit conditions.
- Relationship to **FIN-028 The International Financial System**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “how premiums, reserves and pension gaps are computed and allocated”.
- Relationship to **FIN-031 Regulation, Law and Ethics**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “how premiums, reserves and pension gaps are computed and allocated”.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. Premium question: 1000 policies, loss probability 3%, loss size 40, fixed cost 0.3 per policy and 25% expense loading. What is the risk premium per policy?
2. Reserve question: PV of incurred-but-not-reported claims 30, safety margin 5, PV of premiums received 10. What is the reserve? If the discount rate rises, does the reserve rise or fall?
3. Pension question: PV of future benefits 120, PV of future contributions 90, current assets 25. What is the gap? List three ways to close it and the cost of each.
4. In 100 words, state the core metric in "Insurance Pricing and Pension Liabilities: An Account of Risk Sharing", including its denominator and unit.
5. Write "Risk pooling and insurance pricing" and "Reserves, reinsurance and capital" as observable variables and name the time gap between them.
6. Find one rule change in "Pension contributions and benefit liabilities" and explain how it changes sample coverage.
7. In "Insurance Pricing and Pension Liabilities: The Ledger of Risk Sharing": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Insurance Pricing and Pension Liabilities: The Ledger of Risk Sharing": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Insurance Pricing and Pension Liabilities: The Ledger of Risk Sharing": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Misreading repair.** Choose one common misreading about "Risk pooling and insurance pricing" from the boundaries section, and show with a counterexample or an order-of-magnitude estimate why it fails.
11. **Transfer.** Apply the mechanism of "Risk pooling and insurance pricing" from "Insurance Pricing and Pension Liabilities: The Ledger of Risk Sharing" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
12. **Source check (advanced).** In "Insurance Pricing and Pension Liabilities: The Ledger of Risk Sharing", which claim does registered core source [1] ("Insurance") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Relationship to FIN-027 Insurance and Pension Systems:The parent article gives the module's overall frame; this article isolates “how premiums, reserves and pension gaps are computed and allocated” and turns it into a w…. Using the core concepts of "Insurance Pricing and Pension Liabilities: The Ledger of Risk Sharing", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**12.** Reference answer: source [1] is FINRA, "Insurance" (https://www.finra.org/investors/investing/investment-products/insurance, accessed 2026-11-24), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Relationship to FIN-027 Insurance and Pension Systems:The parent article gives the module's overall frame; this article isolates “how premiums, reserves and pension gaps are computed and allocated” and turns it into a worked example and ex…. In light of the article's core idea: Insurance pools many similar but largely independent exposures and exchanges premiums for a promise to pay affected members.  Also state the boundary or counterexample: Risks in the pool should be relatively independent; otherwise one systemic event damages every member at once.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-035-01"></div>

<div data-photo="PH-FIN-035-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] FINRA | Used to check the public concept, institutional or historical background for “insurance pricing and pension liabilities”; numerical examples are teaching assumptions, not statistics. |
| [2] International Association of Insurance Supervisors | Used to check the public concept, institutional or historical background for “insurance pricing and pension liabilities”; numerical examples are teaching assumptions, not statistics. |
| [3] OECD Publishing | Used to check the public concept, institutional or historical background for “insurance pricing and pension liabilities”; numerical examples are teaching assumptions, not statistics. |
| [4] BIS | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Benefit incidence of social insurance programs to poorest quintile (% of total social insurance benefits)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Total reserves in months of imports” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Total reserves minus gold (current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Net incurrence of liabilities, total (current LCU)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Net incurrence of liabilities, total (% of GDP)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. FINRA, *Insurance*, FINRA. https://www.finra.org/investors/investing/investment-products/insurance
2. International Association of Insurance Supervisors, *Insurance Core Principles, ICP 13: Reinsurance and Other Forms of Risk Transfer*, International Association of Insurance Supervisors. https://www.iais.org/uploads/2022/01/171102-Revised-ICP-13-adopted.pdf
3. OECD, *Pensions at a Glance 2025: Architecture of national pension systems*, OECD Publishing. https://www.oecd.org/en/publications/pensions-at-a-glance-2025_e40274c1-en/full-report/architecture-of-national-pension-systems_2850d0fe.html
4. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/> (accessed 2026-11-25)
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
7. World Bank. *Benefit incidence of social insurance programs to poorest quintile (% of total social insurance benefits) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/per_si_allsi.ben_q1_tot> (accessed 2026-12-19)
8. World Bank. *Total reserves in months of imports — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/FI.RES.TOTL.MO> (accessed 2026-12-19)
9. World Bank. *Total reserves minus gold (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/FI.RES.XGLD.CD> (accessed 2026-12-19)
10. World Bank. *Net incurrence of liabilities, total (current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.LBL.TOTL.CN> (accessed 2026-12-19)
11. World Bank. *Net incurrence of liabilities, total (% of GDP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.LBL.TOTL.GD.ZS> (accessed 2026-12-19)
