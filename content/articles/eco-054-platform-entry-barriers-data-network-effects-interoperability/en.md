---
lang: en
title: 'Platform Entry Barriers: Data, Network Effects and Interoperability'
slug: platform-entry-barriers-data-network-effects-interoperability
summary: >-
  Platform entry barriers are not just 'many users'. Network effects, data
  feedback, switching costs and multi-homing jointly determine whether a new
  platform can reach minimum viable scale. This article puts two-sided
  subsidies, the data flywheel and interoperability duties into one entry
  account, and explains why antitrust looks at contestability rather than market
  share alone.
---


## Definition and intuition

A **platform** connects two or more user groups and facilitates transactions through rules, matching and infrastructure. Its value depends on the number of users on the same side (direct network effects) and on the other side (indirect network effects). A payment platform is valuable because many merchants accept it; a social platform is valuable because many friends are on it.

An **entry barrier** is the extra cost a potential entrant pays to reach comparable scale. Platform barriers come in four forms: critical mass from network effects, quality advantages from data feedback, lock-in from switching costs, and the ease of multi-homing[1]. A high share is not a high barrier: if users can switch with one click and merchants connect to several platforms, entry can still occur.

**Interoperability** lowers switching costs by letting users carry data, social graphs or payment accounts to a new platform. It can turn winner-take-all into winner-can-be-challenged, but it also trades off security, privacy and investment incentives.

## The data flywheel

The data-barrier mechanism is not 'more data is always better', but a feedback loop: data improves the model, the model improves experience, experience raises retention, retention produces more data[4]. The loop is weak early and strong after critical mass; a later entrant with the same algorithm may offer a worse experience because it lacks data volume.

Data is not unlimited scale economy. It depreciates, is biased and carries privacy costs; when marginal returns diminish, the flywheel slows. To judge whether data is a barrier, ask three questions: is the data unique, is it replicable, and does it directly improve the key experience? If one answer is no, algorithm, distribution or content procurement can offset the data advantage.

## Formal expression and worked example

Suppose a new platform needs 10 million users for minimum viable scale. Each acquired user costs 20 yuan in subsidy; growth follows `U_t = U_0 + 0.3×subsidy×reach`, and unit service cost falls 2% per additional million users.

Case A: subsidy only. It acquires 5 million users in year one and still has an 8% unit-cost disadvantage; another 5 million in year two reaches critical mass, with cumulative subsidy of 200 million yuan. Case B: subsidy plus interoperability. Interoperability lets 30% of the incumbent's users migrate cheaply, reaching 7 million in year one and 10 million in year two, with cumulative subsidy of 120 million yuan.

Interoperability is not free: the platform must build interfaces, run security audits and bear data-breach liability. If compliance costs 30 million yuan, it is still cheaper than pure subsidy. But interoperability may also let the incumbent absorb the entrant's innovation; policy must weigh entry against free riding. All numbers are teaching assumptions.

## Regulatory toolbox

Five tools target platform entry barriers, each with a cost:

**Ex ante prohibition** of mergers or exclusive agreements with exclusionary effects[2]. Direct, but regulators must predict future competition and can misjudge.

**Interoperability duties** requiring open data, social graphs or payment interfaces. They lower switching costs but trade off security, privacy and investment incentives.

**Data portability** lets users bring historical data to a new platform. Lighter than full interoperability, but weaker against strong network effects.

**Conduct remedies** banning self-preferencing, exclusionary pricing or default pre-installation. Targeted, but firms can re-route around a specific rule.

**Structural separation** of infrastructure and competitive businesses. It weakens cross-subsidy but may sacrifice scope economies.

Match the tool to the barrier: interoperability and portability for switching costs, data access for data feedback, ex ante review for acquisitions that kill nascent competition. The wrong tool turns competition policy into a compliance burden.

## Figures

A practical test is to ask whether a new entrant with the same data but no installed base could replicate the service within one budget cycle. If yes, the data advantage is not a durable barrier.

<figure>
<svg role="img" aria-labelledby="fig-platform-entry-barriers-data-network-effects-interoperability-1-title fig-platform-entry-barriers-data-network-effects-interoperability-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-platform-entry-barriers-data-network-effects-interoperability-1-title">Four layers of platform entry barriers</title>
<desc id="fig-platform-entry-barriers-data-network-effects-interoperability-1-desc">Four steps: network effects, critical mass, data feedback, switching costs.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">How platform entry barriers form</text>
<text x="24" y="54" font-size="11" text-anchor="start">Network effects reach critical mas</text>
<text x="24" y="68" font-size="11" text-anchor="start">s, data feedback reinforces qualit</text>
<text x="24" y="82" font-size="11" text-anchor="start">y, and switching costs lock users </text>
<text x="24" y="96" font-size="11" text-anchor="start">in.</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">Network effects</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">Same/cross side</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">Critical mass</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">10 million</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">Data feedback</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">Experience + retention</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">Switching cost</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">Lock-in</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">Teaching diagram, no statistical data.</text>
</g>
</svg>
<figcaption>Figure 1: four layers of platform entry barriers; teaching diagram.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-platform-entry-barriers-data-network-effects-interoperability-2-title fig-platform-entry-barriers-data-network-effects-interoperability-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-platform-entry-barriers-data-network-effects-interoperability-2-title">Cost of two entry paths</title>
<desc id="fig-platform-entry-barriers-data-network-effects-interoperability-2-desc">Pure subsidy 200 million; subsidy plus interoperability 120 million subsidy + 30 million compliance.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Subsidy alone versus subsidy plus</text>
<text x="24" y="49" font-size="16" text-anchor="start">interoperability</text>
<text x="24" y="54" font-size="11" text-anchor="start">Pure subsidy costs 200 million yua</text>
<text x="24" y="68" font-size="11" text-anchor="start">n; subsidy plus interoperability c</text>
<text x="24" y="82" font-size="11" text-anchor="start">osts 120 million plus 30 million c</text>
<text x="24" y="96" font-size="11" text-anchor="start">ompliance.</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">Subsidy only</text>
<rect x="178" y="78" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">200m</text>
<text x="20" y="145" font-size="12">Subsidy + interop</text>
<rect x="178" y="126" width="216" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">120m</text>
<text x="20" y="193" font-size="12">Compliance</text>
<rect x="178" y="174" width="54" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="191" font-size="12" font-weight="700">30m</text>
<text x="20" y="241" font-size="12">Total</text>
<rect x="178" y="222" width="270" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="239" font-size="12" font-weight="700">150m</text>
<text x="24" y="292" font-size="11" text-anchor="start">Teaching assumptions; unit: 100 million yuan.</text>
</g>
</svg>
<figcaption>Figure 2: cost of two entry paths; teaching assumptions, unit 100 million yuan.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-platform-entry-barriers-data-network-effects-interoperability-3-title fig-platform-entry-barriers-data-network-effects-interoperability-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-platform-entry-barriers-data-network-effects-interoperability-3-title">Two-dimensional matrix of platform competition</title>
<desc id="fig-platform-entry-barriers-data-network-effects-interoperability-3-desc">Axes: high/low switching cost and high/low multi-homing; four quadrants map to lock-in, contestability, partial lock-in and fragile monopoly.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Four states of switching cost and</text>
<text x="24" y="49" font-size="16" text-anchor="start">multi-homing</text>
<text x="24" y="54" font-size="11" text-anchor="start">The barrier is strongest when swit</text>
<text x="24" y="68" font-size="11" text-anchor="start">ching costs are high and multi-hom</text>
<text x="24" y="82" font-size="11" text-anchor="start">ing is low; most contestable when </text>
<text x="24" y="96" font-size="11" text-anchor="start">both are low.</text>
<text x="40" y="68" font-size="11">High switching cost</text>
<text x="40" y="286" font-size="11">Low switching cost</text>
<text x="110" y="314" font-size="11" text-anchor="middle">High multi-homing</text>
<text x="500" y="314" font-size="11" text-anchor="middle">Low multi-homing</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">Partial lock-in</text>
<text x="108" y="130" font-size="11" text-anchor="start">Can multi-home but migration</text>
<text x="108" y="144" font-size="11" text-anchor="start">is costly</text>
<text x="108" y="170" font-size="11" font-weight="700">Medium barrier</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">Strong lock-in</text>
<text x="350" y="130" font-size="11" text-anchor="start">Costly migration, little</text>
<text x="350" y="144" font-size="11" text-anchor="start">multi-homing</text>
<text x="350" y="170" font-size="11" font-weight="700">High barrier</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">Contestable</text>
<text x="108" y="244" font-size="11" text-anchor="start">Cheap migration, high</text>
<text x="108" y="258" font-size="11" text-anchor="start">multi-homing</text>
<text x="108" y="284" font-size="11" font-weight="700">Low barrier</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">Fragile monopoly</text>
<text x="350" y="244" font-size="11" text-anchor="start">Cheap migration, little</text>
<text x="350" y="258" font-size="11" text-anchor="start">multi-homing</text>
<text x="350" y="284" font-size="11" font-weight="700">Volatile share</text>
</g>
</svg>
<figcaption>Figure 3: two-dimensional matrix of platform competition; comparison and classification diagram.</figcaption>
</figure>

Figure 1 shows how network effects, data feedback, switching costs and critical mass form an entry barrier. Figure 2 compares user growth and cost under subsidy alone versus subsidy plus interoperability. Figure 3 uses switching cost and multi-homing axes to mark four competitive states. All numbers are teaching assumptions.

## Conditions and boundaries

**Boundary 1: direction of network effects.** Negative network effects (congestion, noise, spam) make scale a burden; a larger platform can offer a worse experience.

**Boundary 2: prevalence of multi-homing.** Users and merchants may use several platforms, weakening the barrier; but multi-homing has switching and time costs, not zero.

**Boundary 3: compliance cost of data protection.** Interoperability requires data portability and may leak privacy or enable targeted marketing; privacy and security standards must accompany it.

**Boundary 4: dynamic competition.** Today's barrier may erode with technology; antitrust looks at contestability, not static share.

**Boundary 5: acquiring nascent competitors.** A platform buying a small firm can eliminate future competition[3], or integrate technology into a larger ecosystem. Judgement needs post-acquisition innovation, prices and user choice, not deal size alone.

## Common mistakes

**Mistake 1: many users means monopoly.** A high share with multi-homing and low switching costs can still be contestable.

**Mistake 2: more data always raises the barrier.** Data depreciates and has diminishing returns; only unique, replicable data that directly improves experience is a barrier.

**Mistake 3: interoperability always helps competition.** It lowers switching costs but can let large platforms absorb small-platform innovation; poor design turns competition into free riding.

## Deeper note: network effects, multihoming and contestability

**Network effects are not one force.** Direct effects mean more users make the service more valuable to each other (social, messaging); indirect effects mean more on one side makes the other side more valuable (sellers and buyers, developers and users). Direct effects tend toward winner-take-all; indirect effects can support coexistence depending on multihoming costs.

**Multihoming** is the key variable. If users can use two platforms at once, an entrant need not build the whole network from scratch; if multihoming is costly (exclusivity, data migration, identity), the market tips easily. Interoperability, data portability and open APIs lower multihoming costs.

**Data barriers** depend on whether data are scarce, replicable and subject to network effects. Behavioural data can be copied and may not bar entry; transaction histories, social graphs and proprietary labelled data may be hard to replicate. Returns to data scale also diminish.

**Market definition** cannot rest on product features alone. Messaging, short video and e-commerce may compete for attention, but antitrust market definition needs demand and supply substitution, not 'all on a phone'.

**Contestability** depends on sunk costs, switching costs and entry speed. If entry requires huge subsidies, exclusive content and licences, multiple platforms can still be uncompetitive.

**Regulatory tools**: interoperability, data portability, non-discriminatory access, merger review and behavioural remedies. Interoperability lowers barriers but raises privacy, security and free-riding issues; design must separate 'core facilities' from 'value-added features'.

**Common misuses**: equating many users with monopoly; treating network effects as unbreakable; ignoring multihoming and switching costs. Platform power must be specified by market, conduct and entry conditions.

## What would change the conclusion

Platform barriers depend on user behaviour and regulatory boundaries:

1. **Is multihoming common?** If users and merchants use several platforms, network effects weaken and scale no longer equals lock-in.
2. **Is data portable?** If data can move and privacy rules limit reuse, data economies of scale are capped by regulation.
3. **Is interoperability mandated?** If messaging, payments or identity must interoperate, entry barriers fall and incumbent network value is shared.
4. **Are switching costs low enough?** If migration tools, contract exit and reputation portability are easy, users leave more cheaply and pricing power is constrained.
5. **Are subsidies sustainable?** If growth relies on subsidies rather than genuine network effects, retention falls once subsidies end.

A platform moat is not 'many users' but the entry cost set by multihoming, data portability, interoperability and switching costs.

## What would change the conclusion (continued)

One more: **break-up or mandated API access.** If structural separation or open interfaces reduce data aggregation, regulation directly lowers the incumbent's entry barrier.

**Practical implication:** platform regulation should measure multihoming, data-portability cost and interoperability benefits before calling a barrier; judging monopoly by user scale alone can harm contestable markets.

**Data note:** market definition changes concentration; excluding offline substitutes and global competitors overstates barriers.

**Scope note:** define the relevant market before measuring share and barriers; mixing markets distorts concentration.

## Reading supplement

Platform barriers must separate “large” from “irreplaceable”. Network effects can reinforce a leader, or weaken through multi-homing and interoperability; a data advantage that cannot move across contexts is local. Judge the barrier by switching cost, data portability, interoperability rules and whether subsidies can be copied, not market share alone.

<figure>
  <svg role="img" aria-labelledby="fig-eco-054-4-boundary-title fig-eco-054-4-boundary-desc" viewBox="0 0 460 320" width="100%">
    <title id="fig-eco-054-4-boundary-title">Four boundary conditions</title>
    <desc id="fig-eco-054-4-boundary-desc">At least three of four conditions—Platforms and network effects, Data, interoperability and competition policy, Data definition, Time window—must hold before extending the conclusion; with fewer than three it remains a hypothesis. Teaching illustration; unit: conditions.</desc>
    <text x="14" y="34" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Boundary check: at least 3 of 4 conditions</text>
    <rect x="14" y="64" width="204" height="66" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="26" y="86" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">01</text>
    <text x="26" y="106" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Platforms and network effects</text>
    <text x="26" y="122" font-size="9" fill="var(--muted)" font-family="inherit">holds=1; fails=0</text>
    <rect x="242" y="64" width="204" height="66" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="254" y="86" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">02</text>
    <text x="254" y="106" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Data, interoperability and competition policy</text>
    <text x="254" y="122" font-size="9" fill="var(--muted)" font-family="inherit">holds=1; fails=0</text>
    <rect x="14" y="146" width="204" height="66" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="168" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">03</text>
    <text x="26" y="188" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Data definition</text>
    <text x="26" y="204" font-size="9" fill="var(--muted)" font-family="inherit">holds=1; fails=0</text>
    <rect x="242" y="146" width="204" height="66" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="168" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">04</text>
    <text x="254" y="188" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Time window</text>
    <text x="254" y="204" font-size="9" fill="var(--muted)" font-family="inherit">holds=1; fails=0</text>
    <rect x="14" y="238" width="432" height="40" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="26" y="263" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Count: 0–2 = hypothesis; 3–4 = extendable</text>
    <text x="14" y="312" font-size="8.6" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary: 3/4 conditions must hold (illustrative); sample: teaching assumption; units: conditions</text>
</svg>
  <figcaption>Figure 4:At least three of four conditions—Platforms and network effects, Data, interoperability and competition policy, Data definition, Time window—must hold before extending the conclusion; with fewer than three it remains a hypothesis. Teaching illustration; unit: conditions.; sample: teaching assumption (ECO-054); units: as labelled in the figure.</figcaption>
</figure>

## Exercises

1. Distinguish direct network effects, indirect network effects and data feedback.
2. With a 10 million-user critical mass and 20 yuan unit subsidy, what cumulative subsidy does pure subsidy require?
3. If interoperability lets 30% of users migrate cheaply, recalculate the subsidy requirement.
4. Judge whether a platform with 60% share, multi-homing and low switching costs necessarily has a high entry barrier.
5. What are the three conditions for data to be a barrier? Give a counterexample for each.
6. What policy costs come with interoperability, and how should privacy and security be designed?
7. When can a platform acquisition of a nascent competitor promote competition, and when can it eliminate it?
8. How do direct and indirect network effects differ in producing winner-take-all outcomes?
9. Why does interoperability lower entry barriers, and what risks does it bring?
10. In "Platform Entry Barriers: Data, Network Effects and Interoperability": Mark each of the four boundary conditions 0 or 1; if only two hold, write a counterexample that defeats the conclusion.
11. **Evidence grades.** Identify one factual statement, one teaching inference and one counterfactual in "Platform Entry Barriers: Data, Network Effects and Interoperability". Explain what evidence each type of claim would need to stand.
12. **Figure reading.** Examine Figure 1, "Four layers of platform entry barriers": explain in your own words what the two compared items or variables mean, and identify the detail most likely to be misread as causation.
13. **Source check (advanced).** In "Platform Entry Barriers: Data, Network Effects and Interoperability", which claim does registered core source [1] ("Principles of Economics 3e, 9.1 How Monopolies Form: Barriers to Entry") support? State the claim and give two checks for the source's currency and definition.
14. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite ECO-027; compare ECO-043; neighbours FIN-037 and RES-033. Using the core concepts of "Platform Entry Barriers: Data, Network Effects and Interoperability", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**13.** Reference answer: source [1] is OpenStax, "Principles of Economics 3e, 9.1 How Monopolies Form: Barriers to Entry" (https://openstax.org/books/principles-economics-3e/pages/9-1-how-monopolies-form-barriers-to-entry, accessed 2026-11-23), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**14.** Reference answer: Prerequisite ECO-027; compare ECO-043; neighbours FIN-037 and RES-033. In light of the article's core idea: A platform connects two or more user groups and facilitates transactions through rules, matching and infrastructure.  Also state the boundary or counterexample: Mistake 1: many users means monopoly.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Numerical boundary

A new platform pays 100 to acquire a user, earns 80 a year and retains for two years, so LTV is 160; reaching a 1m-user critical mass costs 100m. If multi-homing raises acquisition cost to 150 with unchanged LTV, payback stretches from 1.25 to 1.875 years. These are teaching assumptions.

## Related

Prerequisite ECO-027; compare ECO-043; neighbours FIN-037 and RES-033.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-054-01"></div>

<div data-photo="PH-ECO-054-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Supports the general framework of entry barriers, scale economies and network effects. |
| [2] Federal Trade Commission | Supports antitrust law, market definition and exclusionary conduct enforcement. |
| [3] Federal Trade Commission | Supports competition analysis of digital-platform acquisitions of nascent competitors and data barriers. |
| [4] OECD Publishing | Supports the policy discussion boundaries of AI, data and the platform economy. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “B-READY: Business Entry Pillar 2: Digital Public Services and Transparency of Information for Business Entry” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Poverty Severity ($2.50 a day)-Rural” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Poverty Severity ($4 a day)-Rural” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Access to electricity (% of rural population)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Poverty Headcount ($1.90 a day)-Urban” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Self-Employed (%), Male” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 9.1 How Monopolies Form: Barriers to Entry*. OpenStax, accessed 2026-11-23. <https://openstax.org/books/principles-economics-3e/pages/9-1-how-monopolies-form-barriers-to-entry>
2. Federal Trade Commission, *The Antitrust Laws*. Federal Trade Commission, accessed 2026-11-03. <https://www.ftc.gov/advice-guidance/competition-guidance/guide-antitrust-laws/antitrust-laws>
3. Federal Trade Commission, *Competition in Digital Technology Markets: Examining Acquisitions of Nascent or Potential Competitors by Digital Platforms*. Federal Trade Commission, accessed 2026-11-23. <https://search.ftc.gov/system/files/documents/public_statements/1545208/p180101_testimony_-_acquisitions_of_nascent_or_potential_competitors_by_digital_platforms.pdf>
4. OECD, *Artificial Intelligence in Society*. OECD Publishing, accessed 2026-11-21. <https://www.oecd.org/en/publications/artificial-intelligence-in-society_eedfee77-en.html>
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/> (accessed 2026-11-25)
7. World Bank. *B-READY: Business Entry Pillar 2: Digital Public Services and Transparency of Information for Business Entry — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.BE.P2> (accessed 2026-12-19)
8. World Bank. *Poverty Severity ($2.50 a day)-Rural — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.1.PSev.2.5usd> (accessed 2026-12-19)
9. World Bank. *Poverty Severity ($4 a day)-Rural — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.1.PSev.Poor4uds> (accessed 2026-12-19)
10. World Bank. *Access to electricity (% of rural population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.2_ACCESS.ELECTRICITY.RURAL> (accessed 2026-12-19)
11. World Bank. *Poverty Headcount ($1.90 a day)-Urban — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.2.HCount.1.90usd> (accessed 2026-12-19)
12. World Bank. *Self-Employed (%), Male — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.1.SelfEmp.All> (accessed 2026-12-19)
