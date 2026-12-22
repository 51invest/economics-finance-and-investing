---
lang: en
title: 'Scaling Behavioural Interventions: When Defaults Cross the Line'
slug: scaling-behavioural-interventions-defaults-ethics
summary: >-
  Defaults, salience and social norms can work in randomised trials, but that
  does not mean they survive scale-up. This article puts effect size, reach,
  implementation cost and ethical boundaries into one account, explaining why
  opt-out defaults raise participation while potentially denying choice without
  users' knowledge.
---


## Definition and intuition

**Behavioural interventions** change behaviour through choice architecture rather than prices or mandates. Three common types:

**Defaults** set an outcome when the user does not act, such as automatic pension enrolment, organ donation or green electricity. Defaults exploit inertia and usually outperform pure information campaigns.

**Salience** puts key information where it is easier to see, such as late fees, sugar content or energy labels. It lowers attention cost without changing the facts.

**Social norms** tell users what most people do, such as '80% of households in this community pay on time'. They exploit conformity but can backfire in different groups[1][2].

None of the three is inherently manipulation, but all can be abused. Defaults change outcomes without users' knowledge, salience can selectively disclose, and social norms can shame or mislead.

## Formal expression: the scale-up account

The scaled net effect can be written `Net = N × Δp × V − C`. `N` is reach, `Δp` the behaviour-change rate, `V` the value per change and `C` implementation cost.

In randomised trials `Δp` is often 1–5 percentage points; at scale, implementation quality, target group and baseline change, so `Δp` can decay. A small `Δp` can still matter with large `N`; if `C` rises linearly, cost can eat the gain.

Suppose 1 million people are eligible for automatic enrolment, baseline participation is 5%, and the default raises it to 35%, so `Δp=30` points; each new saver contributes 1,000 yuan a year, `V=1,000`, and implementation costs 20 million yuan. `Net = 1,000,000×0.30×1,000 − 20,000,000 = 280 million yuan`. If scale-up cuts `Δp` to 10 points, net falls to 80 million; if users exit because they were not informed, the real effect is lower. All numbers are teaching assumptions.

## Ethical boundaries

The ethics of defaults centre on three questions:

1. **Knowledge**: do users know the default exists and how to opt out? If exit is difficult, the default turns from help into lock-in.
2. **Goal**: does the default point to what users themselves would choose, or to the designer's or supplier's interest? Automatic renewal or plan upgrades differ from automatic pension enrolment.
3. **Reversibility**: is exit easy and cheap? If it requires a phone call, a form or a waiting period, the default is not reversible.

A workable rule is **exitable, understandable, comparable**: disclose the default clearly, make exit no harder than joining, and let users compare the default with alternatives. Meet these three and the default is closer to a nudge; fail them and it is closer to a dark pattern.

Social norms have boundaries too. Telling users 'most people do this' can work, but inaccurate information or shaming of minorities destroys trust. Salience is similar: highlighting only favourable information while hiding the rest is incomplete disclosure[3][4].

## Figures

<figure>
<svg role="img" aria-labelledby="fig-scaling-behavioural-interventions-defaults-ethics-1-title fig-scaling-behavioural-interventions-defaults-ethics-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-scaling-behavioural-interventions-defaults-ethics-1-title">Behavioural intervention chain</title>
<desc id="fig-scaling-behavioural-interventions-defaults-ethics-1-desc">Four steps: attention, interpretation, decision, behaviour; the three interventions enter at different points.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">The common chain of three interventions</text>
<text x="24" y="54" font-size="11" text-anchor="start">Attention, interpretation, decisio</text>
<text x="24" y="68" font-size="11" text-anchor="start">n, behaviour; defaults skip the de</text>
<text x="24" y="82" font-size="11" text-anchor="start">cision, salience and norms change </text>
<text x="24" y="96" font-size="11" text-anchor="start">attention.</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">Attention</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">Salience</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">Interpretation</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">Social norms</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">Decision</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">Defaults</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">Behaviour</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">Participation</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">Teaching diagram, no statistical data.</text>
</g>
</svg>
<figcaption>Figure 1: behavioural intervention chain; teaching diagram.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-scaling-behavioural-interventions-defaults-ethics-2-title fig-scaling-behavioural-interventions-defaults-ethics-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-scaling-behavioural-interventions-defaults-ethics-2-title">Participation under a default</title>
<desc id="fig-scaling-behavioural-interventions-defaults-ethics-2-desc">Three scenarios: baseline 5%, trial 35%, scale 15%.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Participation at baseline, trial and scale</text>
<text x="24" y="54" font-size="11" text-anchor="start">Baseline 5%, trial 35%, scale 15%;</text>
<text x="24" y="68" font-size="11" text-anchor="start"> effect falls from 30 to 10 points</text>
<text x="24" y="82" font-size="11" text-anchor="start">.</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">Baseline</text>
<rect x="178" y="78" width="51.42857142857142" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">5%</text>
<text x="20" y="145" font-size="12">Trial</text>
<rect x="178" y="126" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">35%</text>
<text x="20" y="193" font-size="12">Scale</text>
<rect x="178" y="174" width="154.28571428571428" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="191" font-size="12" font-weight="700">15%</text>
<text x="20" y="241" font-size="12">Decay</text>
<rect x="178" y="222" width="205.7142857142857" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="239" font-size="12" font-weight="700">20pp</text>
<text x="24" y="292" font-size="11" text-anchor="start">Teaching assumptions; unit: %.</text>
</g>
</svg>
<figcaption>Figure 2: participation under a default; teaching assumptions, unit %.</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-scaling-behavioural-interventions-defaults-ethics-3-title fig-scaling-behavioural-interventions-defaults-ethics-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-scaling-behavioural-interventions-defaults-ethics-3-title">Ethics matrix for defaults</title>
<desc id="fig-scaling-behavioural-interventions-defaults-ethics-3-desc">Axes: knowledge and exit cost; quadrants map to nudge, acceptable default, dark pattern and mandate.</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">Four zones of knowledge and exit cost</text>
<text x="24" y="54" font-size="11" text-anchor="start">High knowledge and low exit cost i</text>
<text x="24" y="68" font-size="11" text-anchor="start">s a nudge; low knowledge and high </text>
<text x="24" y="82" font-size="11" text-anchor="start">exit cost is a dark pattern.</text>
<text x="40" y="68" font-size="11">High knowledge</text>
<text x="40" y="286" font-size="11">Low knowledge</text>
<text x="110" y="314" font-size="11" text-anchor="middle">Low exit cost</text>
<text x="500" y="314" font-size="11" text-anchor="middle">High exit cost</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">Nudge</text>
<text x="108" y="130" font-size="11" text-anchor="start">Informed, easy exit</text>
<text x="108" y="170" font-size="11" font-weight="700">Transparent default</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">Acceptable</text>
<text x="350" y="130" font-size="11" text-anchor="start">Informed, harder exit</text>
<text x="350" y="170" font-size="11" font-weight="700">Needs simplification</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">Dark pattern</text>
<text x="108" y="244" font-size="11" text-anchor="start">Uninformed, easy exit</text>
<text x="108" y="284" font-size="11" font-weight="700">Misleading</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">Mandate</text>
<text x="350" y="244" font-size="11" text-anchor="start">Uninformed, hard exit</text>
<text x="350" y="284" font-size="11" font-weight="700">Lock-in</text>
</g>
</svg>
<figcaption>Figure 3: ethics matrix for defaults; comparison and classification diagram.</figcaption>
</figure>

Figure 1 links defaults, salience and social norms through attention, decision and behaviour. Figure 2 compares participation at baseline, in trial and at scale. Figure 3 uses knowledge and exit-cost axes to mark nudge, dark-pattern and mandate zones. All numbers are teaching assumptions.

## Conditions and boundaries

**Boundary 1: heterogeneous effects.** Defaults work on inertia, less on people with clear preferences; social norms work in homogeneous communities but can backfire in diverse cities.

**Boundary 2: baseline change.** If prices, access or trust already change, behavioural interventions are offset; nudges cannot replace infrastructure.

**Boundary 3: implementation quality.** At scale, frontline delivery, training and feedback determine effects; the careful execution of a pilot may not replicate.

**Boundary 4: ethics review.** In health, finance and organ donation, independent ethics review and public evaluation are required, not self-assessment by the implementing agency.

## Common mistakes

**Mistake 1: nudges are always softer than mandates.** A default can change outcomes without knowledge; softness depends on disclosure and exit cost.

**Mistake 2: trial success means scale success.** Effect sizes decay, costs rise and target groups change; scale-up needs re-evaluation.

**Mistake 3: behavioural interventions need no transparency.** Defaults, salience and norms all involve information presentation; transparency is the basis of legitimacy.

## Deeper note: effect sizes, heterogeneity and ethical boundaries

**Behavioural effects are usually small.** Defaults, reminder texts and simplified forms may be significant in the lab but diluted at national scale, and publication bias overstates average effects. Evaluate with pre-registration, sample size and confidence intervals, not significance alone.

**Heterogeneity** decides who benefits. Default savings plans work for people with low financial literacy and may not work for high-income, highly educated groups; reminders work for forgetful people, not for deliberate avoiders. Policy cannot assume one nudge moves everyone.

**Scale decay** comes from three mechanisms: more complex target populations, lower delivery fidelity and public immunity. Small pilots run by researchers give way to local delivery at scale, and repeated messages get ignored.

**Ethical boundaries**: does a default exploit inertia, does a frame manipulate, does the state have the right to choose for individuals? Transparency, opt-out and preserved choice are the floor; for vulnerable groups, avoid 'nudge becoming deprivation'.

**Evaluation**: randomised trials, staggered rollouts, quasi-experiments and long-run tracking. Short-run behaviour change is not long-run welfare; measure savings, health and debt outcomes.

**Common misuses**: treating correlation as causation; extrapolating pilot effects; ignoring delivery cost and equity. Behavioural tools are low-cost complements, not substitutes for structural policy.

## Cases: automatic enrolment and reminder texts

**Automatic pension enrolment** is one of the most successful defaults. US 401(k) auto-enrolment raised participation from about 50% to over 80%, but default savings rates are often low and auto-enrolees raise them more slowly than active choosers. Pair it with auto-escalation and a sensible default portfolio, or participation rises while adequacy stays low.

**Reminder texts** work for appointments, payments and medication but decay over time; repeated messages create immunity. Best practice is limited frequency, personalisation and a clear action link, not endless pushing.

**Ethical debate**: does auto-enrolment violate autonomy? Supporters say choice remains (opt-out); critics say inertia is exploited. Transparency, easy exit and periodic re-choicing are the compromise.

**Evaluation**: long-run auto-enrolment effects need savings rates, asset allocation and retirement adequacy, not participation alone; texts need behaviour change, not open rates.

## Behavioural-intervention design checklist

Before designing or evaluating a nudge, answer six questions rather than fixating on the effect size:

1. **Whose choice cost does the default change?** Automatic enrolment lowers action costs but can package inaction as consent; distinguish convenience from agreement.
2. **Does the effect replicate at scale?** Results from small samples, one institution or short trials often shrink nationally; check preregistered replication first.
3. **Is heterogeneity stated in advance?** The same message can backfire for low-income, low-literacy or high-trust groups; an average hides harm.
4. **Is opting out easy enough?** Low exit friction keeps the intervention closer to choice architecture; hard exit moves it from nudge to manipulation.
5. **Are there rival explanations?** Reminders, defaults and social norms often change together; use control arms to separate attention, commitment and conformity.
6. **What are long-run effects and side effects?** Short-run enrolment can coexist with later non-payment; track renewal, understanding and fairness.

Quality is not 'does it work' but 'for whom, for how long, and at what cost'.

## What would change the conclusion

Behavioural-intervention conclusions depend on persistence and freedom to exit:

1. **Default effects fade.** If the retention advantage of automatic enrolment disappears after a few years, long-run welfare gains are below short-run readings.
2. **Exit friction rises.** If opting out is complex and opaque, the intervention slides from choice architecture to manipulation and consent loses legitimacy.
3. **Heterogeneous harm is averaged away.** If effects are negative for low-trust or low-literacy groups, a positive average does not make the policy desirable.
4. **Trust is overdrawn.** If frequent defaults and reminders erode public trust, later interventions cost more.
5. **Rival explanations remain.** If reminders, commitment and conformity move together, the mechanism is unidentified and replication fails.

Quality is not average effect size but the sum of persistence, heterogeneity, exit freedom and trust.

## What would change the conclusion (continued)

One more: **whether the intervention is read as official endorsement.** If defaults or reminders are seen as government backing, the effect may come from legitimacy rather than cognitive bias and fail in low-trust settings.

**Practical implication:** judge nudges by long-run retention, freedom to exit and effects on low-trust groups; a positive average is not enough to justify the policy.

**Data note:** report attrition, effect sizes and confidence intervals; publishing only significant results overstates the intervention.

<figure>
  <svg role="img" aria-labelledby="eco-057-en-fig4-title eco-057-en-fig4-desc" viewBox="0 0 460 300" width="100%">
    <title id="eco-057-en-fig4-title">Boundary check card</title>
    <desc id="eco-057-en-fig4-desc">Four conditions check Behavioural interventions, Scale-up and ethics, Consistent definitions, Enough time window; at least three of four must hold before extending the conclusion to a new setting.</desc>
    <rect x="14" y="8" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="12" font-weight="700" fill="var(--text)">At least three of four before extrapolating</text>
  <rect x="14" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="74" font-size="10" font-weight="700" fill="var(--accent)">Check 1</text>
    <foreignObject x="24" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Behavioural interventions</div></foreignObject>
  <rect x="244" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="74" font-size="10" font-weight="700" fill="var(--accent)">Check 2</text>
    <foreignObject x="254" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Scale-up and ethics</div></foreignObject>
  <rect x="14" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="194" font-size="10" font-weight="700" fill="var(--accent)">Check 3</text>
    <foreignObject x="24" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Consistent definitions</div></foreignObject>
  <rect x="244" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="194" font-size="10" font-weight="700" fill="var(--accent)">Check 4</text>
    <foreignObject x="254" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">Enough time window</div></foreignObject>
  </svg>
  <figcaption>Figure 4：Boundary check card。 Four conditions check Behavioural interventions, Scale-up and ethics, Consistent definitions, Enough time window; at least three of four must hold before extending the conclusion to a new setting. Teaching decision diagram.</figcaption>
</figure>

## Exercises

1. Distinguish defaults, salience and social norms; give one public-service example each.
2. 1 million people, Δp=20 points, V=800 yuan, C=15 million yuan; calculate the net effect.
3. If scale-up cuts Δp to 8 points, recalculate the net effect.
4. What do exitable, understandable and comparable mean for a default?
5. In which groups can social norms backfire? Give an example.
6. Compare nudges and mandates: when is each more appropriate?
7. Judge whether an automatic-renewal default is a nudge or a dark pattern; state three tests.
8. Why do behavioural interventions decay when scaled from pilots to national programmes?
9. What are the ethical limits of default options?
10. Why can automatic pension enrolment produce high participation but low adequacy?
11. Why do reminder-text effects decay over time?
12. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "Behavioural interventions".
13. **Review checklist.** Design a three-item review checklist for this article: one item checks a date or unit, one checks whether the source on "Behavioural interventions" really supports the sentence, and one checks whether a counterfactual is falsifiable.
14. **Source check (advanced).** In "Scaling Behavioural Interventions: When Defaults Cross the Line", which claim does registered core source [1] ("Behavioral Economics") support? State the claim and give two checks for the source's currency and definition.
15. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite ECO-030; compare ECO-046; neighbours RES-031 and FIN-039. Using the core concepts of "Scaling Behavioural Interventions: When Defaults Cross the Line", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**14.** Reference answer: source [1] is Econlib, The Concise Encyclopedia of Economics, "Behavioral Economics" (https://www.econlib.org/library/Enc/BehavioralEconomics.html, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**15.** Reference answer: Prerequisite ECO-030; compare ECO-046; neighbours RES-031 and FIN-039. In light of the article's core idea: Behavioural interventions change behaviour through choice architecture rather than prices or mandates.  Also state the boundary or counterexample: Mistake 1: nudges are always softer than mandates.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Related

Prerequisite ECO-030; compare ECO-046; neighbours RES-031 and FIN-039.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-057-01"></div>

<div data-photo="PH-ECO-057-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Econlib, The Concise Encyclopedia of Economics | Supports the behavioural-economics framework of bounded rationality, heuristics and defaults. |
| [2] World Bank | Supports behavioural insights, social norms and the evidence boundaries of scale-up in development policy. |
| [3] OECD Publishing | Supports policy design and implementation experience of behavioural insights in public services. |
| [4] Behavioural Insights Team | Supports the EAST framework (easy, attractive, social, timely) and low-cost interventions. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “Human capital index plus (HCI+): on-the-job learning pillar score, male (scale -30–87)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Human capital index plus (HCI+): on-the-job learning pillar score, total (scale -30–87)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Human capital index plus (HCI+): overall score, female (scale 0–325)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Human capital index plus (HCI+): overall score, male (scale 0–325)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Poverty headcount ratio at societal poverty line (% of population)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Sendhil Mullainathan and Richard H. Thaler, *Behavioral Economics*. Econlib, The Concise Encyclopedia of Economics, accessed 2026-10-30. <https://www.econlib.org/library/Enc/BehavioralEconomics.html>
2. World Bank, *World Development Report 2015: Mind, Society, and Behavior*. World Bank, accessed 2026-11-21. <https://documents1.worldbank.org/curated/en/645741468339541646/txt/World-development-report-2015-mind-society-and-behavior.txt>
3. OECD, *Behavioural Insights and Public Policy: Lessons from Around the World*. OECD Publishing, accessed 2026-11-21. <https://www.oecd.org/en/publications/behavioural-insights-and-public-policy_9789264270480-en.html>
4. Behavioural Insights Team, *EAST: Four Simple Ways to Apply Behavioural Insights*. Behavioural Insights Team, accessed 2026-11-23. <https://www.bi.team/publications/east-four-simple-ways-to-apply-behavioural-insights/>
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/> (accessed 2026-11-25)
7. World Bank. *Human capital index plus (HCI+): on-the-job learning pillar score, male (scale -30–87) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/HD_HCIP_OTJL_MA> (accessed 2026-12-19)
8. World Bank. *Human capital index plus (HCI+): on-the-job learning pillar score, total (scale -30–87) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/HD_HCIP_OTJL_TO> (accessed 2026-12-19)
9. World Bank. *Human capital index plus (HCI+): overall score, female (scale 0–325) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/HD_HCIP_OVRL_FE> (accessed 2026-12-19)
10. World Bank. *Human capital index plus (HCI+): overall score, male (scale 0–325) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/HD_HCIP_OVRL_MA> (accessed 2026-12-19)
11. World Bank. *Poverty headcount ratio at societal poverty line (% of population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SI.POV.SOPO> (accessed 2026-12-19)
