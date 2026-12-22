---
lang: en
title: 'Client Asset Custody: Segregation, Rehypothecation and Institution Failure'
slug: client-assets-custody-segregation-rehypothecation
summary: >-
  Client assets are not the institution's own assets; custody is about
  segregation and traceability. If client assets are commingled, rehypothecated
  or lent to counterparties, they become general claims in a failure. The longer
  the custody chain, the harder the recovery.
---


## Definition and intuition

**Client assets** are cash and securities that clients entrust to an institution for safekeeping, trading or management; they are not the institution's own assets. **Custody** is the service of holding and recording client assets; **segregation** separates client assets from the institution's own assets and from other clients; **rehypothecation** reuses client assets as collateral.

The purpose of segregation is not to prevent failure but to let clients recover their assets if the institution fails. If assets are commingled, clients become general creditors and queue with others.

The custody chain usually runs client-adviser-broker-custodian bank-central securities depository. Longer chains complicate account control, reconciliation and legal recovery; cross-border custody adds local insolvency law[1][2].

## Formal expression and worked example

Suppose client A gives 10 million yuan of securities to an adviser, who places them with a broker, who deposits them at a custodian bank. If the adviser commingles client assets with its own, A becomes a general creditor in the adviser's insolvency and may recover only 40%, or 4 million.

If the assets are segregated in a client account with complete names and beneficial-owner records, A can claim the securities and recover close to 100%, though after insolvency proceedings, custody fees and legal costs.

If the broker rehypothecates the securities to a counterparty, that counterparty can dispose of the collateral on default; A's claim ranks behind it. Deeper rehypothecation makes recovery harder. All numbers are teaching assumptions.

## Three checks

**Check 1: account segregation.** Are client assets in separate accounts, titled in the client's name or with beneficiary records, and separate from own assets?

**Check 2: rehypothecation authority.** Does the contract allow lending, pledging or reuse of client assets? What are the scope, counterparties and substitute-asset terms?

**Check 3: custody chain and reconciliation.** Do the custodian bank, sub-custodian and depository accounts reconcile? Is there an independent audit and client statement?

Recovery in a failure depends on legal structure, account records and whether assets remain in the custody chain; not all 'client assets' enjoy equal protection[3][4].

## Figures

<figure>
<svg role="img" aria-labelledby="fig-client-assets-custody-segregation-rehypothecation-1-title fig-client-assets-custody-segregation-rehypothecation-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-client-assets-custody-segregation-rehypothecation-1-title">Custody chain and recovery</title>
<desc id="fig-client-assets-custody-segregation-rehypothecation-1-desc">Five steps: client, adviser, broker, custodian bank, depository.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Client-asset custody chain</text>
<text x="24" y="54" font-size="11" text-anchor="start">Client, adviser, broker, custodian</text>
<text x="24" y="68" font-size="11" text-anchor="start"> bank and depository.</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">Client</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">Entrust</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">Adviser</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">Manage</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">Broker</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">Trade</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">Custodian</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">Safekeep</text>
<rect x="502" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="557" y="140" font-size="12" text-anchor="middle">Depository</text>
<text x="557" y="184" font-size="12" text-anchor="middle" font-weight="700">Record</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="491" y1="160" x2="501" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">Teaching diagram, no statistical data.</text>
</g>
</svg>
<figcaption>Figure 1: custody chain and recovery; teaching diagram.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-client-assets-custody-segregation-rehypothecation-2-title fig-client-assets-custody-segregation-rehypothecation-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-client-assets-custody-segregation-rehypothecation-2-title">Client-asset recovery rates</title>
<desc id="fig-client-assets-custody-segregation-rehypothecation-2-desc">Recovery under two legal structures.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Recovery under segregation and commingling</text>
<text x="24" y="54" font-size="11" text-anchor="start">Segregation close to 100%; comming</text>
<text x="24" y="68" font-size="11" text-anchor="start">ling about 40%.</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">Segregated</text>
<rect x="178" y="78" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">100%</text>
<text x="20" y="145" font-size="12">Commingled</text>
<rect x="178" y="126" width="144" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">40%</text>
<text x="24" y="292" font-size="11" text-anchor="start">Teaching assumptions; unit: %.</text>
</g>
</svg>
<figcaption>Figure 2: client-asset recovery rates; teaching assumptions.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-client-assets-custody-segregation-rehypothecation-3-title fig-client-assets-custody-segregation-rehypothecation-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-client-assets-custody-segregation-rehypothecation-3-title">Two-dimensional matrix of client assets</title>
<desc id="fig-client-assets-custody-segregation-rehypothecation-3-desc">Axes: segregation and rehypothecation depth; quadrants map to safe, stressed, controllable and dangerous.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Four client-asset states by segregation and</text>
<text x="24" y="49" font-size="16" text-anchor="start">rehypothecation</text>
<text x="24" y="54" font-size="11" text-anchor="start">High segregation with shallow rehy</text>
<text x="24" y="68" font-size="11" text-anchor="start">pothecation is safest; low segrega</text>
<text x="24" y="82" font-size="11" text-anchor="start">tion with deep rehypothecation is </text>
<text x="24" y="96" font-size="11" text-anchor="start">most dangerous.</text>
<text x="40" y="68" font-size="11">High segregation</text>
<text x="40" y="286" font-size="11">Low segregation</text>
<text x="110" y="314" font-size="11" text-anchor="middle">Shallow rehypothecation</text>
<text x="500" y="314" font-size="11" text-anchor="middle">Deep rehypothecation</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">Safe</text>
<text x="108" y="130" font-size="11" text-anchor="start">High segregation, shallow</text>
<text x="108" y="144" font-size="11" text-anchor="start">pledge</text>
<text x="108" y="170" font-size="11" font-weight="700">Recoverable</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">Stressed</text>
<text x="350" y="130" font-size="11" text-anchor="start">High segregation, deep pledge</text>
<text x="350" y="170" font-size="11" font-weight="700">Subordinated</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">Controllable</text>
<text x="108" y="244" font-size="11" text-anchor="start">Low segregation, shallow</text>
<text x="108" y="258" font-size="11" text-anchor="start">pledge</text>
<text x="108" y="284" font-size="11" font-weight="700">General claim</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">Dangerous</text>
<text x="350" y="244" font-size="11" text-anchor="start">Low segregation, deep pledge</text>
<text x="350" y="284" font-size="11" font-weight="700">Hard to recover</text>
</g>
</svg>
<figcaption>Figure 3: two-dimensional matrix of client assets; comparison and classification diagram.</figcaption>
</figure>

Figure 1 links client, adviser, broker, custodian bank and depository. Figure 2 compares recovery under segregation and commingling. Figure 3 uses segregation and rehypothecation axes to mark four client-asset states. All numbers are teaching assumptions.

## Conditions, boundaries and common mistakes

**Boundary 1: segregation is not insurance.** It protects ownership, not value; market risk stays with the client.

**Boundary 2: cash and securities differ.** Client cash may be deposited at a bank and limited by deposit insurance; securities custody follows different rules.

**Boundary 3: cross-border custody follows local law.** Sub-custodian insolvency, exchange controls and asset freezes affect recovery.

**Mistake 1: a large custodian is safer.** Size does not imply good segregation; the chain, rehypothecation and audit quality matter.

**Mistake 2: client assets are always off the balance sheet.** Segregated assets should not count as own assets; commingling or rehypothecation changes their legal status.

## Deeper note: legal ownership, commingling and rehypothecation

**The core of client assets is not 'which account' but 'who owns them in law'.** In custody, the client remains the owner and the custodian is only a keeper; if the custodian fails, client assets should not enter the insolvency estate. But that conclusion depends on local law, account structure and contract terms, and cannot be assumed.

**Segregated versus omnibus**: segregated accounts keep each client's assets apart and are easy to identify in insolvency; omnibus accounts pool several clients' assets and require records to allocate, and if records are incomplete clients may recover pro rata or even be treated as general creditors. Institutional clients often use omnibus to cut costs but need stronger reconciliation and records.

**Rehypothecation** is the custodian or broker lending or pledging client assets onward. It adds market liquidity and exposes client assets to counterparty risk. Contracts often cap it (say 140% overcollateralisation), but under stress collateral values fall and clients may not get assets back in time.

**Lessons from Lehman and MF Global**: client assets can be frozen for years in insolvency and clients recover only part; commingling, rehypothecation and cross-border legal differences complicate claims. When choosing a custodian, check the legal opinion on bankruptcy remoteness, account structure, rehypothecation policy and insurance.

**Operational controls** include daily reconciliation, independent custody, asset identification, corporate-action handling, cash sweeps and cross-border transfers. When controls fail, client assets can be misused or returned late.

**Regulation** usually requires segregation, no commingling with proprietary assets, periodic reporting and independent audit; rehypothecation needs disclosure, limits and client consent. Cross-border custody also depends on whether local law recognises client-asset priority.

**Common misuses**: treating 'a large custodian' as 'safe assets', ignoring bankruptcy remoteness; treating 'a balance in the account' as 'legally the client's', ignoring commingling and rehypothecation; treating a licence as 'asset insurance', ignoring cross-border legal differences.

**Finally**, client-asset protection is a three-part arrangement of law, operations and contract. Investors should ask: whose books hold the assets, who owns them in law, can they be rehypothecated, and how are they allocated in insolvency. If the four answers are unclear, custody risk has not been managed.

## Stress scenarios: what happens when the custodian fails

**Scenario one, custodian insolvency**: if client assets are legally segregated and records are complete, they should be returned or transferred to a new custodian relatively quickly; if commingled or poorly recorded, clients may recover pro rata or be treated as general creditors. Return can take months or years.

**Scenario two, rehypothecation counterparty defaults**: client assets lent onward leave clients queuing as secured creditors; if collateral value is insufficient, recovery is partial. Contractual rehypothecation caps and overcollateralisation determine the loss.

**Scenario three, cross-border custody**: assets sit in another jurisdiction with different insolvency procedures, priorities and freezing rules; clients may need local counsel and more time. Confirm that local law recognises client-asset priority.

**Response list**: keep account structures and asset records, require independent custody and reconciliation, limit rehypothecation, buy insurance, prepare a backup custodian and rehearse transfers. Client-asset protection is ongoing operations, not a signed contract.

**Due-diligence questions**: whose books hold the assets, who owns them in law, can they be rehypothecated, and how are they allocated in insolvency. If the four answers are unclear, custody risk is not managed.

## Key takeaways

- Client-asset protection turns on legal ownership, not account location; bankruptcy remoteness depends on local law and contract.
- Segregated accounts are easy to identify and return; omnibus accounts rely on records, and incomplete records mean pro-rata recovery.
- Rehypothecation adds liquidity and exposes client assets to counterparty risk; caps and overcollateralisation determine losses.
- Lehman and MF Global show client assets can be frozen for years, with cross-border custody adding complexity.
- Operational controls include daily reconciliation, independent custody, asset tagging, corporate actions and cross-border transfers.
- Four due-diligence questions: whose books, legal owner, rehypothecation, insolvency allocation.

## What would change the conclusion

Client-asset protection depends on effective legal segregation:

1. **Segregation is legally enforceable.** If client assets truly rank ahead and are not commingled in insolvency, custody protection holds.
2. **Rehypothecation is disclosed.** If reuse, pledging and securities lending are disclosed and priced, the risk can be borne.
3. **The custodian is systemically important.** If it is too big to fail, the resolution regime and bridge arrangements decide how fast assets move.
4. **Cross-border custody.** If assets sit in several jurisdictions, insolvency law and asset freezes affect return speed.

**Practical implication:** client-asset protection depends on legal segregation, rehypothecation disclosure and the custodian's resolution framework; a contract saying 'segregated' does not guarantee quick return in insolvency.

**Data note:** check account title, legal jurisdiction and rehypothecation authority; master and sub-accounts are segregated to different degrees.

**Scope note:** stress-test custodian insolvency, cross-border freezes and rehypothecation chains; contractual segregation is only the first layer, and actual recovery depends on resolution speed and asset location.

**Final note:** legal title is not timely recovery; resolution speed, asset location and rehypothecation chains decide actual recovery.

**Check:** walk the insolvency waterfall and asset location before relying on the segregation clause.

<figure>
  <svg role="img" aria-labelledby="fin-051-en-fig4-title fin-051-en-fig4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fin-051-en-fig4-title">Boundary check card</title>
    <desc id="fin-051-en-fig4-desc">Four conditions check Client assets, Custody and rehypothecation, Consistent definitions, Enough time window; at least three of four must hold before extending the conclusion to a new setting.</desc>
    <rect x="14" y="8" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="12" font-weight="700" fill="var(--text)">At least three of four before extrapolating</text>
  <rect x="14" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="74" font-size="10" font-weight="700" fill="var(--accent)">Check 1</text>
    <foreignObject x="24" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Client assets</div></foreignObject>
  <rect x="244" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="74" font-size="10" font-weight="700" fill="var(--accent)">Check 2</text>
    <foreignObject x="254" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Custody and rehypothecation</div></foreignObject>
  <rect x="14" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="194" font-size="10" font-weight="700" fill="var(--accent)">Check 3</text>
    <foreignObject x="24" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Consistent definitions</div></foreignObject>
  <rect x="244" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="194" font-size="10" font-weight="700" fill="var(--accent)">Check 4</text>
    <foreignObject x="254" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Enough time window</div></foreignObject>
  </svg>
  <figcaption>Figure 4：Boundary check card。 Four conditions check Client assets, Custody and rehypothecation, Consistent definitions, Enough time window; at least three of four must hold before extending the conclusion to a new setting. Teaching decision diagram.</figcaption>
</figure>

## Exercises

1. Distinguish client assets from own assets.
2. Client assets 10 million, 40% recovery after commingling: how much is recovered?
3. What recovery is typical in a segregated account?
4. How does rehypothecation change the claim order?
5. Why is recovery harder with a longer custody chain?
6. How do rules differ for client cash and securities?
7. True or false: a large custodian is always safer. Explain.
8. How do segregated and omnibus accounts differ in insolvency allocation?
9. Why does rehypothecation add liquidity while increasing client-asset risk?
10. Why are omnibus accounts harder to return than segregated accounts when a custodian fails?
11. In what order do clients recover when a rehypothecation counterparty defaults?
12. Why does client-asset protection depend on legal ownership rather than account location?
13. Why may clients recover pro rata from an omnibus account with incomplete records?
14. **Source comparison.** Compare source [1], 17 CFR § 275.206(4)-2 — Custody of funds or securities of clients by investment advisers, with source [2] on the same event: how do their definitions, periods or emphases differ, and which difference would change your judgment?
15. **Three-sentence explanation.** Explain the central conclusion of "Client Asset Custody: Segregation, Rehypothecation and Institution Failure" to a reader with no background in no more than three sentences. Include one limitation and avoid undefined jargon.
16. **Source check (advanced).** In "Client Asset Custody: Segregation, Rehypothecation and Institution Failure", which claim does registered core source [1] ("17 CFR § 275.206(4)-2 — Custody of funds or securities of clients by investment advisers") support? State the claim and give two checks for the source's currency and definition.
17. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite FIN-035; compare FIN-036; neighbours FIN-050 and FIN-049. Using the core concepts of "Client Asset Custody: Segregation, Rehypothecation and Institution Failure", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**16.** Reference answer: source [1] is U.S. Government Publishing Office, Electronic Code of Federal Regulations, "17 CFR § 275.206(4)-2 — Custody of funds or securities of clients by investment advisers" (https://www.ecfr.gov/current/title-17/chapter-II/part-275/subpart-A/section-275.206(4)-2, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**17.** Reference answer: Prerequisite FIN-035; compare FIN-036; neighbours FIN-050 and FIN-049. In light of the article's core idea: Client assets are cash and securities that clients entrust to an institution for safekeeping, trading or management; they are not the institution's own assets.  Also state the boundary or counterexample: Client assets are cash and securities that clients entrust to an institution for safekeeping, trading or management; they are not the institution's own assets.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Related

Prerequisite FIN-035; compare FIN-036; neighbours FIN-050 and FIN-049.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-051-01"></div>

<div data-photo="PH-FIN-051-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] U.S. Government Publishing Office, Electronic Code of Federal Regulations | Supports custody rules for client funds and securities of investment advisers. |
| [2] U.S. Securities and Exchange Commission | Supports custody-rule Q&A, account and audit requirements. |
| [3] U.S. Securities and Exchange Commission | Supports fiduciary duty, conflicts of interest and client-asset protection. |
| [4] Financial Stability Board | Supports crypto-asset custody, segregation and cross-border regulation. |
| [5] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Computer, communications and other services (% of commercial service exports)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “1107000:TRANSPORT” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “110710:PURCHASE OF VEHICLES” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “1107100:PURCHASE OF VEHICLES” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “110800:COMMUNICATION” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. U.S. Securities and Exchange Commission, *17 CFR § 275.206(4)-2 — Custody of funds or securities of clients by investment advisers*. U.S. Government Publishing Office, Electronic Code of Federal Regulations, accessed 2026-10-30. <https://www.ecfr.gov/current/title-17/chapter-II/part-275/subpart-A/section-275.206(4)-2>
2. U.S. Securities and Exchange Commission, Division of Investment Management, *Staff Responses to Questions About the Custody Rule*. U.S. Securities and Exchange Commission, accessed 2026-11-03. <https://www.sec.gov/divisions/investment/custody_faq_030510.htm>
3. U.S. Securities and Exchange Commission, *Information for Newly-Registered Investment Advisers*. U.S. Securities and Exchange Commission, accessed 2026-11-21. <https://www.sec.gov/resources-small-businesses/capital-raising-building-blocks/investment-advisers>
4. Financial Stability Board, *Regulation, Supervision and Oversight of Crypto-Asset Activities and Markets*. Financial Stability Board, accessed 2026-11-21. <https://fsb.org/wp-content/uploads/P111022-3.pdf>
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
7. World Bank. *Computer, communications and other services (% of commercial service exports) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/TX.VAL.OTHR.ZS.WT> (accessed 2026-12-19)
8. World Bank. *1107000:TRANSPORT — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1107000> (accessed 2026-12-19)
9. World Bank. *110710:PURCHASE OF VEHICLES — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110710> (accessed 2026-12-19)
10. World Bank. *1107100:PURCHASE OF VEHICLES — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1107100> (accessed 2026-12-19)
11. World Bank. *110800:COMMUNICATION — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110800> (accessed 2026-12-19)
