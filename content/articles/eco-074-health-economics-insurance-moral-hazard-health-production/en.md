---
lang: en
title: 'Health Economics: Insurance, Moral Hazard and the Production of Health'
slug: health-economics-insurance-moral-hazard-health-production
summary: Medical spending is only one input into health; insurance turns large bills into premiums and changes utilisation, risk pools and provider incentives.
---

## The question and its scope

**Health economics** is not mainly about how hospitals make money. It asks where health comes from, who pays, who is paid, and how those arrangements change utilisation, cost and outcomes. Medical care is one input into health, not health itself. Education, income, environment, behaviour, genetics and public health also produce health, and medical care covers only part of the process.

This article follows four interfaces: the health production function, insurance and risk pooling, moral hazard and adverse selection, and payment design and cost-effectiveness. Each has a small, reproducible ledger. The numbers are teaching examples, not official statistics for any country.

## Where health comes from: a production function, not a spending list

Write health as \(H=f(M, L, E, G, I)\): \(M\) is medical care, \(L\) is lifestyle, \(E\) is environment, \(G\) is genetics and early conditions, and \(I\) is income and education. The formula is not a precise equation; it is a reminder that the same medical spending produces different health in different living conditions.

Medical input usually has **diminishing marginal returns**. The first money spent on emergency care, vaccines and primary care buys a lot of health; later money spent on low-value tests or very expensive drugs buys less. Health economics therefore does not treat "spend more" as "become healthier". It asks where the next dollar buys the most health.

Health is also not the same as medical consumption. A person can use many medical services and remain in poor health, or spend little and be healthy. The **demand for health** is a demand for a health stock; medical care is one input. Confusing the two leads policy to stare at hospital bills while ignoring the inputs that matter more.

<figure>
  <svg role="img" aria-labelledby="fig-eco-074-en-1-title fig-eco-074-en-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-eco-074-en-1-title">Diminishing returns to medical input</title>
    <desc id="fig-eco-074-en-1-desc">Horizontal axis medical input, vertical axis health output; the curve rises steeply then flattens. Two dashed paths show high- and low-efficiency production. Structural illustration.</desc>
    <text x="230" y="22" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">Diminishing returns to medical input</text>
    <line x1="65" y1="250" x2="430" y2="250" stroke="var(--border)" stroke-width="1"></line>
    <line x1="65" y1="55" x2="65" y2="250" stroke="var(--border)" stroke-width="1"></line>
    <path d="M65,240 C140,190 190,150 240,125 C300,100 360,88 430,82" fill="none" stroke="var(--accent)" stroke-width="2.5"></path>
    <path d="M65,245 C150,225 220,205 290,190 C350,178 395,172 430,168" fill="none" stroke="var(--text)" stroke-width="1.5" stroke-dasharray="5 4" opacity="0.55"></path>
    <text x="72" y="70" font-size="9.5" fill="var(--muted)" font-family="inherit">health output</text>
    <text x="430" y="270" font-size="9.5" fill="var(--muted)" text-anchor="end" font-family="inherit">medical input</text>
    <text x="320" y="112" font-size="9" fill="var(--accent)" font-family="inherit">high-efficiency path</text>
    <text x="320" y="190" font-size="9" fill="var(--muted)" font-family="inherit">low-efficiency path</text>
    <text x="88" y="292" font-size="9" fill="var(--muted)" font-family="inherit">the same input produces more health where lifestyle, environment and access are better</text>
  </svg>
  <figcaption>Figure 1: the mechanism of diminishing returns to medical input. The curve rises steeply and then flattens: emergency care, vaccines and primary care buy more health than later high-cost services. The dashed paths show different production efficiency. Structural illustration, not measured data.</figcaption>
</figure>

## How insurance turns bills into premiums

The core of insurance is a **risk pool**: many people combine uncertain large bills and pay a predictable average cost. The simplest premium is:

\[
\text{premium}=\text{expected claims}+\text{administration}+\text{risk margin}
\]

Suppose 1,000 people each have a 20% chance of a hospital stay with an average bill of 6,000 yuan. Expected claims are \(1{,}000\times0.2\times6{,}000=1{,}200{,}000\) yuan, or 1,200 per person. If administration costs 8% of premium and the risk margin is 3%, the premium is about \(1{,}200/(1-0.08-0.03)\approx1{,}319\) yuan. If costs are marked up instead, \(1{,}200\times1.11\approx1{,}332\). The difference comes from the denominator; always state which convention is used.

A larger pool makes the average claim more stable because individual fluctuations are shared across more people. But the pool is not free: it needs underwriting, claims handling, information systems and capital. **Economies of scale** lower administration per person, while **risk selection** pushes low-risk people out. The two forces pull in opposite directions.

Insurance also changes the price. Patients see deductibles, copayments and caps, not the full bill. That price is usually below the opportunity cost of care, so utilisation rises. Some of the increase is valuable; some is low-value care. Policy should not suppress all utilisation. It should keep high-value services cheap at the margin and make low-value services more expensive.

## Moral hazard: what happens when the price falls

**Moral hazard** means behaviour or utilisation changes after insurance. Ex post moral hazard is using more care after becoming ill; ex ante moral hazard is investing less in prevention. Neither is a moral accusation; both are responses to incentives.

Imagine a visit with a true cost of 500 yuan, a 20% copayment (100 yuan), and 200 visits a year. Insurance lowers the copayment to zero and visits rise 8%, to 216. The extra 16 visits cost 8,000 yuan, paid by the insurer, while the patient pays nothing. If half of those visits are low-value, the welfare loss is not only 8,000 yuan but also waiting time and unnecessary treatment risk.

Moral hazard is not all waste. Some extra visits are services that were previously rationed by price and are genuinely valuable; some are chronic-care follow-ups that avoid expensive emergencies. The test is the marginal health gain against the marginal cost, not the volume itself.

Copayment is a common tool, but higher is not always better. If copays are too high, patients stop essential drugs and return with more expensive complications. **Value-based insurance design** makes high-value services cheap and low-value services expensive instead of applying one copayment to everything.

<figure>
  <svg role="img" aria-labelledby="fig-eco-074-en-2-title fig-eco-074-en-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-eco-074-en-2-title">Utilisation after a copayment cut</title>
    <desc id="fig-eco-074-en-2-desc">Horizontal axis visits, vertical axis price per visit; copayment falls from 100 to 0 yuan and visits rise from 200 to 216. Shaded area shows the extra visits paid by insurance. Teaching example.</desc>
    <text x="230" y="22" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">Utilisation after a copayment cut</text>
    <line x1="70" y1="245" x2="420" y2="245" stroke="var(--border)" stroke-width="1"></line>
    <line x1="70" y1="60" x2="70" y2="245" stroke="var(--border)" stroke-width="1"></line>
    <line x1="95" y1="155" x2="365" y2="90" stroke="var(--accent)" stroke-width="2"></line>
    <line x1="95" y1="135" x2="95" y2="175" stroke="var(--muted)" stroke-width="1"></line>
    <line x1="95" y1="155" x2="365" y2="155" stroke="var(--border)" stroke-width="1" stroke-dasharray="4 4"></line>
    <line x1="365" y1="90" x2="365" y2="155" stroke="var(--border)" stroke-width="1" stroke-dasharray="4 4"></line>
    <rect x="95" y="155" width="270" height="12" fill="var(--accent)" opacity="0.15"></rect>
    <text x="70" y="160" font-size="9.5" fill="var(--muted)" text-anchor="end" font-family="inherit">100</text>
    <text x="70" y="95" font-size="9.5" fill="var(--muted)" text-anchor="end" font-family="inherit">500</text>
    <text x="95" y="270" font-size="9.5" fill="var(--muted)" text-anchor="middle" font-family="inherit">200</text>
    <text x="365" y="270" font-size="9.5" fill="var(--muted)" text-anchor="middle" font-family="inherit">216</text>
    <text x="230" y="288" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">visits</text>
    <text x="82" y="75" font-size="9.5" fill="var(--muted)" font-family="inherit">price per visit</text>
    <text x="240" y="120" font-size="9" fill="var(--accent)" font-family="inherit">demand curve</text>
    <text x="185" y="182" font-size="9" fill="var(--muted)" font-family="inherit">16 extra visits paid by insurance</text>
  </svg>
  <figcaption>Figure 2: utilisation after a copayment cut. True cost is 500 yuan per visit; the copayment falls from 100 to 0 and visits rise from 200 to 216. The insurer pays for the extra visits. Teaching example; the 8% response is not an estimated elasticity.</figcaption>
</figure>

## Adverse selection: why low-risk people leave first

**Adverse selection** occurs when insurers cannot observe individual risk and must charge an average premium. Low-risk people feel overcharged and leave; high-risk people stay; average cost rises; the premium rises again; more low-risk people leave. This loop is the **death spiral**.

Suppose 1,000 people: 800 have expected annual claims of 800 yuan, and 200 have expected claims of 4,000. Average cost is \(800\times800+200\times4{,}000=1{,}440{,}000\), or 1,440 per person. If the premium is set at 1,500, the low-risk group sees a 700 yuan excess and may leave. If 400 low-risk people leave, the remaining 600 have average cost \(400\times800+200\times4{,}000=2{,}000\), so the premium must rise.

The remedies include mandates, income-based subsidies, risk adjustment (compensating insurers for age and illness), open enrolment and standardised products. Each has a cost: mandates restrict choice, risk adjustment needs credible diagnostic data, and subsidies need a fiscal source. No design delivers affordability, free choice and zero risk selection at the same time.

<figure>
  <svg role="img" aria-labelledby="fig-eco-074-en-3-title fig-eco-074-en-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-eco-074-en-3-title">The adverse-selection premium spiral</title>
    <desc id="fig-eco-074-en-3-desc">Three bars show average cost 1,440 yuan in a 1,000-person pool, 2,000 yuan after 400 low-risk people leave, and further pressure after more exit. Teaching example.</desc>
    <text x="230" y="22" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">The adverse-selection premium spiral</text>
    <line x1="60" y1="235" x2="430" y2="235" stroke="var(--border)" stroke-width="1"></line>
    <rect x="95" y="120" width="55" height="115" fill="var(--accent)" opacity="0.8"></rect>
    <rect x="205" y="75" width="55" height="160" fill="var(--accent)" opacity="0.55"></rect>
    <rect x="315" y="40" width="55" height="195" fill="var(--accent)" opacity="0.3"></rect>
    <text x="122" y="110" font-size="9.5" fill="var(--text)" text-anchor="middle" font-family="inherit">1,440</text>
    <text x="232" y="65" font-size="9.5" fill="var(--text)" text-anchor="middle" font-family="inherit">2,000</text>
    <text x="342" y="30" font-size="9.5" fill="var(--text)" text-anchor="middle" font-family="inherit">higher</text>
    <text x="122" y="258" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">1,000 people</text>
    <text x="232" y="258" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">600 people</text>
    <text x="342" y="258" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">more exit</text>
    <text x="60" y="285" font-size="9" fill="var(--muted)" font-family="inherit">average cost rises, low-risk people leave, and the spiral continues</text>
  </svg>
  <figcaption>Figure 3: the premium spiral as an adverse-selection mechanism. Average cost is 1,440 yuan in the 1,000-person pool and 2,000 yuan after 400 low-risk people leave. Teaching example; real risk adjustment also depends on age, illness history and subsidies.</figcaption>
</figure>

## Payment design: who carries the incentive, who carries the risk

**Fee-for-service** pays for each service, so providers who do more earn more; volume tends to rise. **Diagnosis-based payment** (DRG) pays a fixed price per admission, so providers manage length of stay and materials, but may shift services to outpatient settings or split admissions. **Capitation** pays a fixed annual amount per person, so providers manage total volume, but may under-serve or select healthier patients.

No payment method is optimal on every dimension. Payment design allocates **cost risk** and **quality responsibility**: fee-for-service leaves cost risk with the payer, capitation leaves it with the provider, and DRG leaves it with the hospital. A good design usually combines a base payment, quality indicators, risk adjustment and extra payment for high-value services.

Supplier-induced demand is another interface: when the clinician both decides and is paid for the service, there is an incentive to recommend more tests. Not every clinician behaves this way, but payment rules systematically amplify some behaviours. Clinical pathways, peer review, public quality data and value-based payment are counterweights.

## Cost-effectiveness: ICER and QALY

**Cost-effectiveness analysis** compares cost and health output across options. The incremental cost-effectiveness ratio (ICER) is:

\[
\text{ICER}=\frac{C_1-C_0}{E_1-E_0}
\]

where \(C\) is cost and \(E\) is health output, often QALYs. Suppose a new drug costs 30,000 yuan more per patient and adds 0.4 QALY. The ICER is \(30000/0.4=75000\) yuan per QALY. At a payer threshold of 80,000 it is inside; at 50,000 it is outside.

The ICER is not the whole answer. It says nothing about the budget impact: even a cheap QALY can be unaffordable when covering a million people. It also says nothing about distribution: QALY weights for older, disabled or terminally ill patients are contested. **Cost-effectiveness** answers efficiency, **budget impact** answers affordability, and **equity** answers who benefits. Keep the three ledgers separate.

<figure>
  <svg role="img" aria-labelledby="fig-eco-074-en-4-title fig-eco-074-en-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-eco-074-en-4-title">Cost-effectiveness plane and payer threshold</title>
    <desc id="fig-eco-074-en-4-desc">Horizontal axis incremental QALY, vertical axis incremental cost; the new drug sits in the upper-right quadrant at 30,000 yuan and 0.4 QALY. The dashed line is an 80,000 yuan/QALY threshold. Teaching example.</desc>
    <text x="230" y="22" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">Cost-effectiveness plane and payer threshold</text>
    <line x1="75" y1="235" x2="420" y2="235" stroke="var(--border)" stroke-width="1"></line>
    <line x1="230" y1="55" x2="230" y2="235" stroke="var(--border)" stroke-width="1"></line>
    <line x1="230" y1="235" x2="400" y2="78" stroke="var(--accent)" stroke-width="1.5" stroke-dasharray="4 4"></line>
    <circle cx="325" cy="110" r="7" fill="var(--accent)"></circle>
    <text x="338" y="108" font-size="9.5" fill="var(--text)" font-family="inherit">new drug</text>
    <text x="338" y="124" font-size="8.5" fill="var(--muted)" font-family="inherit">30,000 yuan / 0.4 QALY</text>
    <text x="245" y="62" font-size="9" fill="var(--muted)" font-family="inherit">incremental cost</text>
    <text x="418" y="255" font-size="9" fill="var(--muted)" text-anchor="end" font-family="inherit">incremental QALY</text>
    <text x="292" y="88" font-size="8.5" fill="var(--accent)" font-family="inherit">80,000 yuan/QALY</text>
    <text x="90" y="285" font-size="9" fill="var(--muted)" font-family="inherit">upper-right: more cost, more health; the slope decides whether it is below the threshold</text>
  </svg>
  <figcaption>Figure 4: cost-effectiveness plane. The new drug costs 30,000 yuan more per patient and adds 0.4 QALY, an ICER of 75,000 yuan/QALY; the dashed line is an 80,000 yuan/QALY payer threshold. Teaching example; the threshold is a payer choice.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-074-healthexp-5-en-t wbf-eco-074-healthexp-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-074-healthexp-5-en-t">Current health expenditure (% of GDP, 2004–2023)</title>
<desc id="wbf-eco-074-healthexp-5-en-d">World Bank annual current health expenditure as a share of GDP; complete annual observations for five countries from 2004 to 2023 (20 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,98.9 62.0,98.6 82.0,97.2 102.0,95.0 122.0,91.9 142.0,81.3 162.0,81.4 182.0,82.0 202.0,82.2 222.0,84.0 242.0,82.0 262.0,79.2 282.0,76.1 302.0,76.7 322.0,78.0 342.0,77.7 362.0,56.7 382.0,69.1 402.0,77.8 422.0,76.1"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,147.6 62.0,146.2 82.0,147.8 102.0,149.1 122.0,147.0 142.0,137.0 162.0,138.5 182.0,141.8 202.0,141.0 222.0,139.4 242.0,139.2 262.0,137.5 282.0,137.0 302.0,136.2 322.0,134.8 342.0,132.2 362.0,121.1 382.0,118.4 402.0,121.3 422.0,128.8"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,173.6 62.0,172.3 82.0,172.0 102.0,171.0 122.0,167.7 142.0,158.4 162.0,157.3 182.0,142.2 202.0,140.2 222.0,140.2 242.0,139.6 262.0,139.4 282.0,140.3 302.0,140.4 322.0,139.5 342.0,137.0 362.0,131.9 382.0,125.2 402.0,122.6 422.0,139.5"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,165.2 62.0,164.6 82.0,162.9 102.0,160.6 122.0,157.7 142.0,149.1 162.0,149.6 182.0,149.5 202.0,148.5 222.0,147.5 242.0,147.6 262.0,148.0 282.0,148.7 302.0,150.5 322.0,149.5 342.0,147.6 362.0,125.0 382.0,125.2 402.0,135.7 422.0,136.8"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,208.8 62.0,210.0 82.0,212.4 102.0,215.3 122.0,213.0 142.0,208.3 162.0,209.6 182.0,208.4 202.0,206.0 222.0,204.4 242.0,203.8 262.0,202.1 282.0,201.8 302.0,200.9 322.0,199.9 342.0,197.8 362.0,195.2 382.0,197.9 402.0,191.2 422.0,190.5"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">19.7 % of GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">2.4 % of GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2004</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2023</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">United States</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">Germany</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">United Kingdom</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">China</text>
</svg>
  <figcaption>Figure 5: Current health expenditure (% of GDP, 2004–2023). Unit: % of GDP; sample: 5 countries, complete annual series from 2004 to 2023, 20 annual observations (United States, Germany, Japan, United Kingdom, China); Source: World Bank Open Data (SH.XPD.CHEX.GD.ZS), see source [13]; reproducible data table: docs/data-verification/wb-eco-074-healthexp.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-074-oop-share-6-en-t wbf-eco-074-oop-share-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-074-oop-share-6-en-t">Out-of-pocket health expenditure (% of current health expenditure): five countries (2000–2023)</title>
<desc id="wbf-eco-074-oop-share-6-en-d">World Bank out-of-pocket health expenditure as a share of current health expenditure; complete annual observations for five countries from 2000 to 2023 (24 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,91.3 58.5,81.2 75.0,84.6 91.6,89.9 108.1,94.7 124.6,97.4 141.1,101.6 157.7,113.2 174.2,122.9 190.7,132.6 207.2,139.2 223.7,140.5 240.3,143.1 256.8,145.7 273.3,149.7 289.8,153.3 306.3,151.3 322.9,151.0 339.4,151.7 355.9,153.0 372.4,154.1 389.0,155.1 405.5,161.9 422.0,160.6"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,202.8 58.5,204.5 75.0,204.8 91.6,205.2 108.1,205.6 124.6,205.8 141.1,206.4 157.7,206.6 174.2,207.2 190.7,208.9 207.2,209.6 223.7,209.7 240.3,209.7 256.8,209.8 273.3,210.6 289.8,211.1 306.3,211.5 322.9,212.1 339.4,212.2 355.9,212.2 372.4,215.3 389.0,213.7 405.5,213.1 422.0,213.2"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,200.8 58.5,201.2 75.0,200.7 91.6,198.4 108.1,199.2 124.6,201.4 141.1,199.6 157.7,201.8 174.2,202.5 190.7,202.7 207.2,204.2 223.7,207.8 240.3,208.1 256.8,208.8 273.3,208.4 289.8,208.2 306.3,208.4 322.9,208.9 339.4,208.1 355.9,208.3 372.4,211.6 389.0,213.5 405.5,212.6 422.0,209.9"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,211.0 58.5,211.1 75.0,210.4 91.6,209.9 108.1,206.8 124.6,206.7 141.1,205.8 157.7,206.2 174.2,206.9 190.7,207.4 207.2,207.3 223.7,207.3 240.3,206.8 256.8,208.8 273.3,209.7 289.8,209.7 306.3,210.1 322.9,210.5 339.4,210.1 355.9,209.6 372.4,212.2 389.0,212.1 405.5,214.4 422.0,212.9"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,62.6 58.5,56.7 75.0,58.5 91.6,58.4 108.1,60.7 124.6,59.1 141.1,61.3 157.7,64.8 174.2,69.0 190.7,74.9 207.2,78.8 223.7,86.1 240.3,84.2 256.8,69.2 273.3,74.3 289.8,80.1 306.3,83.7 322.9,103.7 339.4,108.4 355.9,111.4 372.4,117.6 389.0,128.5 405.5,129.9 422.0,131.5"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">79.2 % of current health expenditure</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">4.9 % of current health expenditure</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2000</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2023</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 6: Out-of-pocket health expenditure (% of current health expenditure): five countries (2000–2023). Unit: % of current health expenditure; sample: 5 countries, complete annual series from 2000 to 2023, 24 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (SH.XPD.OOPC.CH.ZS), see source [14]; reproducible data table: docs/data-verification/wb-eco-074-oop-share.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-074-health-exp-pc-7-en-t wbf-eco-074-health-exp-pc-7-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-074-health-exp-pc-7-en-t">Current health expenditure per capita: five countries (2000–2023)</title>
<desc id="wbf-eco-074-health-exp-pc-7-en-d">World Bank current health expenditure per capita in current US dollars; complete annual observations for five countries from 2000 to 2023 (24 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.0 58.5,215.0 75.0,214.9 91.6,214.9 108.1,214.8 124.6,214.7 141.1,214.6 157.7,214.4 174.2,214.0 190.7,213.6 207.2,213.3 223.7,212.7 240.3,212.2 256.8,211.6 273.3,211.3 289.8,210.9 306.3,210.8 322.9,210.3 339.4,209.6 355.9,209.2 372.4,208.7 389.0,207.6 405.5,206.6 422.0,206.5"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,161.9 58.5,157.7 75.0,152.7 91.6,147.9 108.1,143.9 124.6,139.7 141.1,135.3 157.7,131.2 174.2,128.7 190.7,125.8 207.2,123.1 223.7,121.0 240.3,118.1 256.8,116.4 273.3,111.8 289.8,107.1 306.3,103.1 322.9,99.7 339.4,95.5 355.9,91.1 372.4,78.2 389.0,73.1 405.5,67.1 422.0,56.7"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,183.1 58.5,186.2 75.0,187.1 91.6,184.3 108.1,181.5 124.6,181.4 141.1,182.9 157.7,182.7 174.2,177.5 190.7,171.9 207.2,167.5 223.7,155.4 240.3,153.8 256.8,164.2 273.3,166.9 289.8,171.3 306.3,166.1 322.9,166.8 339.4,165.2 355.9,163.3 372.4,161.5 389.0,158.4 405.5,166.0 422.0,172.6"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,188.0 58.5,188.0 75.0,185.4 91.6,178.5 108.1,174.9 124.6,173.7 141.1,172.1 157.7,166.5 174.2,160.7 190.7,160.6 207.2,161.4 223.7,156.4 240.3,159.6 256.8,155.6 273.3,153.2 289.8,161.2 306.3,159.8 322.9,156.1 339.4,151.0 355.9,151.3 372.4,145.9 389.0,137.1 405.5,142.1 422.0,140.1"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.3 58.5,215.3 75.0,215.3 91.6,215.3 108.1,215.2 124.6,215.2 141.1,215.2 157.7,215.1 174.2,215.1 190.7,215.1 207.2,215.0 223.7,215.0 240.3,215.0 256.8,214.9 273.3,214.9 289.8,214.8 306.3,214.8 322.9,214.9 339.4,214.9 355.9,214.8 372.4,214.8 389.0,214.6 405.5,214.6 422.0,214.5"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">14550 USD per person</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-1058 USD per person</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2000</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2023</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 7: Current health expenditure per capita: five countries (2000–2023). Unit: USD per person; sample: 5 countries, complete annual series from 2000 to 2023, 24 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (SH.XPD.CHEX.PC.CD), see source [15]; reproducible data table: docs/data-verification/wb-eco-074-health-exp-pc.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-074-hospital-beds-8-en-t wbf-eco-074-hospital-beds-8-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-074-hospital-beds-8-en-t">Hospital beds: five countries (2000–2021)</title>
<desc id="wbf-eco-074-hospital-beds-8-en-d">World Bank hospital beds per 1,000 people; complete annual observations for five countries from 2000 to 2021 (22 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,213.9 60.1,214.1 78.2,213.6 96.3,213.4 114.4,212.5 132.5,211.9 150.6,211.1 168.7,210.1 186.8,208.4 204.9,206.5 223.0,204.2 241.0,201.6 259.1,197.7 277.2,194.3 295.3,191.3 313.4,188.3 331.5,185.5 349.6,182.1 367.7,178.9 385.8,176.1 403.9,174.0 422.0,171.5"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,192.3 60.1,192.5 78.2,193.4 96.3,194.2 114.4,195.1 132.5,195.8 150.6,196.1 168.7,196.6 186.8,196.8 204.9,197.4 223.0,197.8 241.0,198.9 259.1,199.4 277.2,199.9 295.3,200.8 313.4,201.2 331.5,201.6 349.6,200.6 367.7,201.1 385.8,201.6 403.9,201.7 422.0,201.8"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,56.7 60.1,57.7 78.2,59.6 96.3,61.7 114.4,62.6 132.5,64.1 150.6,65.3 168.7,66.5 186.8,68.5 204.9,69.7 223.0,70.9 241.0,72.5 259.1,73.1 277.2,73.7 295.3,74.8 313.4,75.1 331.5,75.9 349.6,76.8 367.7,77.8 385.8,79.5 403.9,81.5 422.0,81.8"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,123.5 60.1,124.7 78.2,126.4 96.3,128.0 114.4,130.1 132.5,131.4 150.6,133.1 168.7,133.5 186.8,133.8 204.9,133.5 223.0,133.5 241.0,133.7 259.1,134.1 277.2,134.7 295.3,135.3 313.4,136.5 331.5,137.3 349.6,138.1 367.7,138.3 385.8,139.2 403.9,140.4 422.0,141.1"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,208.8 60.1,209.2 78.2,209.7 96.3,210.1 114.4,210.5 132.5,210.9 150.6,211.3 168.7,211.7 186.8,211.9 204.9,212.3 223.0,212.6 241.0,212.9 259.1,213.2 277.2,213.5 295.3,213.7 313.4,214.0 331.5,214.2 349.6,214.5 367.7,214.7 385.8,214.9 403.9,215.1 422.0,215.3"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">15.7 beds per 1,000 people</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">0.5 beds per 1,000 people</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2000</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2021</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 8: Hospital beds: five countries (2000–2021). Unit: beds per 1,000 people; sample: 5 countries, complete annual series from 2000 to 2021, 22 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (SH.MED.BEDS.ZS), see source [16]; reproducible data table: docs/data-verification/wb-eco-074-hospital-beds.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-074-physicians-9-en-t wbf-eco-074-physicians-9-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-074-physicians-9-en-t">Physicians per 1,000 people: five countries (1991–2022)</title>
<desc id="wbf-eco-074-physicians-9-en-d">World Bank physicians per 1,000 people; complete annual observations for five countries from 1991 to 2022 (32 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,202.0 54.3,200.4 66.5,198.5 78.8,196.9 91.0,195.5 103.3,194.5 115.5,194.1 127.8,192.8 140.1,191.7 152.3,190.6 164.6,189.5 176.8,188.9 189.1,188.2 201.4,187.7 213.6,187.3 225.9,186.1 238.1,184.7 250.4,183.5 262.6,181.8 274.9,179.7 287.2,177.7 299.4,176.1 311.7,174.0 323.9,172.4 336.2,171.7 348.5,170.7 360.7,169.4 373.0,168.0 385.2,166.1 397.5,164.6 409.7,163.3 422.0,162.6"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,193.4 54.3,192.3 66.5,191.8 78.8,191.0 91.0,190.6 103.3,190.1 115.5,189.7 127.8,189.4 140.1,189.5 152.3,189.2 164.6,188.5 176.8,188.0 189.1,187.7 201.4,187.3 213.6,187.3 225.9,187.4 238.1,187.8 250.4,187.9 262.6,188.9 274.9,188.8 287.2,193.6 299.4,193.3 311.7,192.9 323.9,192.7 336.2,192.3 348.5,192.0 360.7,191.6 373.0,191.7 385.2,191.0 397.5,190.8 409.7,190.6 422.0,190.2"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,139.2 54.3,137.4 66.5,136.4 78.8,135.1 91.0,179.6 103.3,177.0 115.5,174.9 127.8,173.3 140.1,172.3 152.3,187.0 164.6,185.7 176.8,56.7 189.1,183.1 201.4,181.7 213.6,181.2 225.9,181.3 238.1,179.8 250.4,180.1 262.6,180.1 274.9,179.6 287.2,178.0 299.4,178.5 311.7,177.2 323.9,176.8 336.2,177.7 348.5,175.2 360.7,174.4 373.0,174.6 385.2,173.8 397.5,175.0 409.7,172.9 422.0,170.2"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,171.4 54.3,171.6 66.5,170.5 78.8,169.5 91.0,168.1 103.3,202.5 115.5,199.9 127.8,198.7 140.1,196.0 152.3,194.2 164.6,194.0 176.8,194.1 189.1,192.0 201.4,187.1 213.6,184.9 225.9,183.1 238.1,184.5 250.4,184.9 262.6,183.7 274.9,180.1 287.2,178.5 299.4,178.7 311.7,179.0 323.9,179.2 336.2,178.2 348.5,178.7 360.7,177.6 373.0,174.4 385.2,166.1 397.5,162.3 409.7,164.3 422.0,167.9"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,214.6 54.3,214.2 66.5,213.4 78.8,212.1 91.0,211.1 103.3,210.3 115.5,210.1 127.8,210.7 140.1,212.1 152.3,213.5 164.6,212.5 176.8,211.7 189.1,208.8 201.4,212.0 213.6,215.3 225.9,214.4 238.1,214.1 250.4,214.7 262.6,214.5 274.9,214.3 287.2,213.9 299.4,213.5 311.7,213.4 323.9,212.0 336.2,211.5 348.5,209.7 360.7,210.5 373.0,210.9 385.2,190.2 397.5,189.7 409.7,187.2 422.0,187.0"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">9.9 physicians per 1,000 people</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">1.6 physicians per 1,000 people</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1991</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2022</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">Germany</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">France</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Italy</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Spain</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">Poland</text>
</svg>
  <figcaption>Figure 9: Physicians per 1,000 people: five countries (1991–2022). Unit: physicians per 1,000 people; sample: 5 countries, complete annual series from 1991 to 2022, 32 annual observations (Germany, France, Italy, Spain, Poland); Source: World Bank Open Data (SH.MED.PHYS.ZS), see source [17]; reproducible data table: docs/data-verification/wb-eco-074-physicians.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-074-under5-mortality-10-en-t wbf-eco-074-under5-mortality-10-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-074-under5-mortality-10-en-t">Under-5 mortality rate: five countries (1969–2024)</title>
<desc id="wbf-eco-074-under5-mortality-10-en-d">World Bank under-5 mortality rate per 1,000 live births; complete annual observations for five countries from 1969 to 2024 (56 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,129.9 48.9,134.3 55.8,138.5 62.7,142.6 69.6,146.7 76.5,150.8 83.5,154.8 90.4,158.6 97.3,162.3 104.2,165.5 111.1,168.4 118.0,170.8 124.9,172.8 131.8,174.5 138.7,175.6 145.6,176.5 152.5,177.0 159.5,177.3 166.4,177.3 173.3,177.3 180.2,177.3 187.1,177.5 194.0,177.9 200.9,178.6 207.8,179.6 214.7,180.7 221.6,182.1 228.5,183.5 235.5,184.9 242.4,186.5 249.3,188.2 256.2,190.0 263.1,191.9 270.0,193.9 276.9,195.8 283.8,197.7 290.7,199.4 297.6,200.9 304.5,202.2 311.5,203.4 318.4,204.4 325.3,205.5 332.2,206.3 339.1,207.1 346.0,207.8 352.9,208.5 359.8,209.2 366.7,209.7 373.6,210.2 380.5,210.7 387.5,211.2 394.4,211.5 401.3,211.9 408.2,212.2 415.1,212.6 422.0,212.9"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,199.3 48.9,199.9 55.8,200.5 62.7,201.2 69.6,201.9 76.5,202.5 83.5,203.2 90.4,203.9 97.3,204.4 104.2,205.0 111.1,205.6 118.0,206.0 124.9,206.4 131.8,206.8 138.7,207.2 145.6,207.5 152.5,207.7 159.5,207.9 166.4,208.1 173.3,208.3 180.2,208.5 187.1,208.8 194.0,209.0 200.9,209.3 207.8,209.6 214.7,209.8 221.6,210.1 228.5,210.3 235.5,210.5 242.4,210.7 249.3,210.7 256.2,210.9 263.1,211.0 270.0,211.0 276.9,211.1 283.8,211.1 290.7,211.2 297.6,211.2 304.5,211.4 311.5,211.5 318.4,211.5 325.3,211.7 332.2,211.8 339.1,211.9 346.0,212.0 352.9,212.1 359.8,212.1 366.7,212.1 373.6,212.2 380.5,212.3 387.5,212.3 394.4,212.3 401.3,212.3 408.2,212.3 415.1,212.3 422.0,212.3"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,203.4 48.9,204.2 55.8,204.9 62.7,205.5 69.6,206.1 76.5,206.7 83.5,207.3 90.4,207.8 97.3,208.4 104.2,208.9 111.1,209.3 118.0,209.8 124.9,210.2 131.8,210.6 138.7,211.0 145.6,211.2 152.5,211.5 159.5,211.8 166.4,212.1 173.3,212.2 180.2,212.4 187.1,212.4 194.0,212.5 200.9,212.6 207.8,212.7 214.7,212.7 221.6,212.9 228.5,213.0 235.5,213.2 242.4,213.4 249.3,213.6 256.2,213.8 263.1,213.9 270.0,214.1 276.9,214.1 283.8,214.2 290.7,214.3 297.6,214.4 304.5,214.5 311.5,214.6 318.4,214.6 325.3,214.6 332.2,214.6 339.1,214.8 346.0,214.9 352.9,214.9 359.8,215.0 366.7,215.1 373.6,215.2 380.5,215.2 387.5,215.2 394.4,215.3 401.3,215.3 408.2,215.3 415.1,215.3 422.0,215.3"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,197.6 48.9,198.2 55.8,198.7 62.7,199.4 69.6,200.0 76.5,200.8 83.5,201.7 90.4,202.6 97.3,203.6 104.2,204.4 111.1,205.3 118.0,206.0 124.9,206.7 131.8,207.3 138.7,207.8 145.6,208.4 152.5,208.9 159.5,209.3 166.4,209.6 173.3,210.1 180.2,210.4 187.1,210.8 194.0,211.2 200.9,211.5 207.8,211.8 214.7,212.1 221.6,212.3 228.5,212.5 235.5,212.7 242.4,212.9 249.3,213.0 256.2,213.1 263.1,213.2 270.0,213.3 276.9,213.4 283.8,213.5 290.7,213.6 297.6,213.7 304.5,213.8 311.5,213.8 318.4,213.9 325.3,214.0 332.2,214.1 339.1,214.1 346.0,214.1 352.9,214.1 359.8,214.2 366.7,214.2 373.6,214.3 380.5,214.3 387.5,214.3 394.4,214.3 401.3,214.3 408.2,214.3 415.1,214.3 422.0,214.3"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,56.7 48.9,58.7 55.8,60.9 62.7,63.3 69.6,66.0 76.5,68.9 83.5,72.2 90.4,75.8 97.3,79.6 104.2,83.6 111.1,87.6 118.0,91.6 124.9,95.5 131.8,99.0 138.7,102.4 145.6,105.5 152.5,108.6 159.5,111.6 166.4,114.5 173.3,117.5 180.2,120.4 187.1,123.3 194.0,125.9 200.9,128.5 207.8,131.0 214.7,133.5 221.6,136.0 228.5,138.6 235.5,141.2 242.4,143.9 249.3,146.6 256.2,149.3 263.1,152.0 270.0,154.6 276.9,157.2 283.8,159.7 290.7,162.2 297.6,164.6 304.5,167.0 311.5,169.4 318.4,171.9 325.3,174.2 332.2,176.4 339.1,178.7 346.0,180.8 352.9,182.8 359.8,184.8 366.7,186.6 373.6,188.3 380.5,189.8 387.5,191.3 394.4,192.7 401.3,194.0 408.2,195.3 415.1,196.4 422.0,197.4"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">234.3 per 1,000 live births</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-14.8 per 1,000 live births</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1969</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 10: Under-5 mortality rate: five countries (1969–2024). Unit: per 1,000 live births; sample: 5 countries, complete annual series from 1969 to 2024, 56 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (SH.DYN.MORT), see source [18]; reproducible data table: docs/data-verification/wb-eco-074-under5-mortality.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-074-dpt-immunisation-11-en-t wbf-eco-074-dpt-immunisation-11-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-074-dpt-immunisation-11-en-t">DPT immunisation coverage: five countries (1983–2024)</title>
<desc id="wbf-eco-074-dpt-immunisation-11-en-d">World Bank DPT immunisation coverage among children aged 12–23 months; complete annual observations for five countries from 1983 to 2024 (42 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,133.2 51.3,105.2 60.5,95.9 69.8,95.9 79.1,101.5 88.3,64.2 97.6,64.2 106.9,60.4 116.1,66.0 125.4,71.6 134.7,77.2 144.0,82.8 153.2,92.1 162.5,86.5 171.8,84.7 181.0,84.7 190.3,82.8 199.6,82.8 208.8,80.9 218.1,80.9 227.4,80.9 236.6,79.1 245.9,79.1 255.2,67.9 264.4,67.9 273.7,60.4 283.0,56.7 292.2,56.7 301.5,56.7 310.8,56.7 320.0,56.7 329.3,56.7 338.6,56.7 347.9,56.7 357.1,56.7 366.4,56.7 375.7,56.7 384.9,56.7 394.2,56.7 403.5,56.7 412.7,62.3 422.0,60.4"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,60.4 51.3,60.4 60.5,62.3 69.8,60.4 79.1,60.4 88.3,60.4 97.6,66.0 106.9,73.5 116.1,80.9 125.4,86.5 134.7,77.2 144.0,66.0 153.2,64.2 162.5,64.2 171.8,62.3 181.0,62.3 190.3,62.3 199.6,66.0 208.8,66.0 218.1,66.0 227.4,62.3 236.6,62.3 245.9,62.3 255.2,62.3 264.4,62.3 273.7,62.3 283.0,64.2 292.2,64.2 301.5,62.3 310.8,66.0 320.0,66.0 329.3,64.2 338.6,64.2 347.9,64.2 357.1,66.0 366.4,66.0 375.7,66.0 384.9,67.9 394.2,66.0 403.5,66.0 412.7,66.0 422.0,66.0"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,92.1 51.3,88.4 60.5,86.5 69.8,84.7 79.1,82.8 88.3,80.9 97.6,79.1 106.9,73.5 116.1,69.8 125.4,79.1 134.7,82.8 144.0,92.1 153.2,103.3 162.5,56.7 171.8,110.8 181.0,101.5 190.3,92.1 199.6,82.8 208.8,64.2 218.1,62.3 227.4,60.4 236.6,56.7 245.9,58.6 255.2,58.6 264.4,58.6 273.7,58.6 283.0,60.4 292.2,60.4 301.5,60.4 310.8,60.4 320.0,62.3 329.3,62.3 338.6,62.3 347.9,56.7 357.1,56.7 366.4,58.6 375.7,58.6 384.9,62.3 394.2,56.7 403.5,56.7 412.7,58.6 422.0,56.7"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,67.9 51.3,66.0 60.5,92.1 69.8,73.5 79.1,92.1 88.3,92.1 97.6,92.1 106.9,92.1 116.1,92.1 125.4,82.8 134.7,125.7 144.0,105.2 153.2,95.9 162.5,84.7 171.8,79.1 181.0,75.4 190.3,60.4 199.6,73.5 208.8,67.9 218.1,67.9 227.4,60.4 236.6,62.3 245.9,62.3 255.2,62.3 264.4,62.3 273.7,62.3 283.0,62.3 292.2,62.3 301.5,64.2 310.8,64.2 320.0,67.9 329.3,67.9 338.6,67.9 347.9,71.6 357.1,71.6 366.4,71.6 375.7,71.6 384.9,71.6 394.2,69.8 403.5,75.4 412.7,75.4 422.0,75.4"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.3 51.3,211.6 60.5,207.8 69.8,204.1 79.1,185.5 88.3,166.8 97.6,148.1 106.9,110.8 116.1,135.1 125.4,136.9 134.7,127.6 144.0,116.4 153.2,108.9 162.5,118.3 171.8,125.7 181.0,127.6 190.3,131.3 199.6,133.2 208.8,131.3 218.1,131.3 227.4,127.6 236.6,123.9 245.9,120.1 255.2,120.1 264.4,122.0 273.7,110.8 283.0,103.3 292.2,94.0 301.5,88.4 310.8,88.4 320.0,86.5 329.3,82.8 338.6,79.1 347.9,77.2 357.1,75.4 366.4,73.5 375.7,71.6 384.9,82.8 394.2,82.8 403.5,67.9 412.7,71.6 422.0,66.0"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">105.8 % of children ages 12–23 months</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">7.2 % of children ages 12–23 months</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1983</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 11: DPT immunisation coverage: five countries (1983–2024). Unit: % of children ages 12–23 months; sample: 5 countries, complete annual series from 1983 to 2024, 42 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (SH.IMM.IDPT), see source [19]; reproducible data table: docs/data-verification/wb-eco-074-dpt-immunisation.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-074-govt-health-share-12-en-t wbf-eco-074-govt-health-share-12-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-074-govt-health-share-12-en-t">Domestic general government health expenditure (% of current health expenditure): five countries (2000–2023)</title>
<desc id="wbf-eco-074-govt-health-share-12-en-d">World Bank domestic general government health expenditure as a share of current health expenditure; complete annual observations for five countries from 2000 to 2023 (24 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,206.0 58.5,203.8 75.0,198.1 91.6,191.2 108.1,186.8 124.6,181.0 141.1,175.5 157.7,166.4 174.2,153.7 190.7,142.3 207.2,136.5 223.7,132.3 240.3,127.6 256.8,124.6 273.3,121.4 289.8,117.3 306.3,122.1 322.9,125.4 339.4,126.0 355.9,127.0 372.4,130.0 389.0,131.5 405.5,123.1 422.0,124.4"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,154.0 58.5,151.8 75.0,152.1 91.6,152.6 108.1,151.6 124.6,151.4 141.1,149.5 157.7,149.4 174.2,146.8 190.7,144.2 207.2,143.3 223.7,142.9 240.3,143.6 256.8,142.1 273.3,139.1 289.8,137.7 306.3,138.0 322.9,138.0 339.4,137.2 355.9,136.4 372.4,124.8 389.0,128.3 405.5,128.9 422.0,131.7"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,70.2 58.5,69.0 75.0,69.5 91.6,71.3 108.1,70.6 124.6,68.5 141.1,70.5 157.7,68.3 174.2,68.5 190.7,68.2 207.2,66.8 223.7,62.6 240.3,62.1 256.8,61.3 273.3,61.7 289.8,61.8 306.3,61.9 322.9,61.4 339.4,62.5 355.9,62.0 372.4,58.7 389.0,56.7 405.5,57.3 422.0,60.0"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,74.8 58.5,74.8 75.0,75.6 91.6,76.4 108.1,80.1 124.6,80.6 141.1,81.5 157.7,81.6 174.2,81.3 190.7,80.5 207.2,80.4 223.7,81.0 240.3,81.0 256.8,78.8 273.3,77.3 289.8,77.3 306.3,76.4 322.9,75.6 339.4,76.2 355.9,76.2 372.4,73.1 389.0,72.3 405.5,70.1 422.0,73.3"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,209.0 58.5,213.2 75.0,214.9 91.6,213.6 108.1,215.3 124.6,210.3 141.1,209.4 157.7,208.5 174.2,204.5 190.7,197.6 207.2,196.2 223.7,190.0 240.3,192.1 256.8,203.5 273.3,202.1 289.8,197.5 306.3,194.7 322.9,180.5 339.4,177.4 355.9,175.6 372.4,172.9 389.0,163.2 405.5,163.2 422.0,166.4"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">91.7 % of current health expenditure</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">12.5 % of current health expenditure</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2000</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2023</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 12: Domestic general government health expenditure (% of current health expenditure): five countries (2000–2023). Unit: % of current health expenditure; sample: 5 countries, complete annual series from 2000 to 2023, 24 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (SH.XPD.GHED.CH.ZS), see source [20]; reproducible data table: docs/data-verification/wb-eco-074-govt-health-share.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-074-maternal-mortality-13-en-t wbf-eco-074-maternal-mortality-13-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-074-maternal-mortality-13-en-t">Maternal mortality ratio: five countries (1985–2023)</title>
<desc id="wbf-eco-074-maternal-mortality-13-en-d">World Bank modelled maternal mortality ratio per 100,000 live births; complete annual observations for five countries from 1985 to 2023 (39 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,185.8 52.0,187.0 62.0,188.4 72.0,189.9 82.0,190.9 92.0,191.3 102.0,193.8 112.0,195.2 122.0,196.7 132.0,197.6 142.0,198.8 152.0,199.8 162.0,200.8 172.0,201.5 182.0,202.0 192.0,202.5 202.0,203.4 212.0,203.9 222.0,204.7 232.0,205.1 242.0,205.9 252.0,206.4 262.0,206.8 272.0,206.8 282.0,207.6 292.0,207.8 302.0,208.0 312.0,208.3 322.0,208.8 332.0,209.3 342.0,209.7 352.0,210.0 362.0,210.2 372.0,210.7 382.0,211.0 392.0,211.2 402.0,211.0 412.0,211.7 422.0,212.2"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,213.4 52.0,213.4 62.0,213.4 72.0,213.1 82.0,213.1 92.0,213.1 102.0,213.1 112.0,213.4 122.0,213.1 132.0,213.4 142.0,213.1 152.0,213.4 162.0,213.4 172.0,213.4 182.0,213.1 192.0,213.1 202.0,212.9 212.0,212.9 222.0,212.9 232.0,212.9 242.0,212.9 252.0,212.9 262.0,212.9 272.0,212.6 282.0,212.4 292.0,212.4 302.0,212.4 312.0,212.2 322.0,212.2 332.0,211.9 342.0,211.9 352.0,211.7 362.0,211.7 372.0,211.7 382.0,211.7 392.0,210.7 402.0,208.5 412.0,211.2 422.0,211.9"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,211.4 52.0,211.7 62.0,211.9 72.0,212.2 82.0,212.4 92.0,212.6 102.0,212.9 112.0,212.9 122.0,213.1 132.0,213.4 142.0,213.4 152.0,213.4 162.0,213.6 172.0,213.6 182.0,213.9 192.0,213.9 202.0,214.1 212.0,214.1 222.0,214.1 232.0,214.3 242.0,214.3 252.0,214.3 262.0,214.6 272.0,214.6 282.0,214.6 292.0,214.6 302.0,214.6 312.0,214.6 322.0,214.8 332.0,214.8 342.0,214.8 352.0,214.8 362.0,214.8 372.0,214.8 382.0,214.8 392.0,215.1 402.0,215.1 412.0,214.8 422.0,215.3"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,212.6 52.0,212.6 62.0,212.9 72.0,212.9 82.0,213.1 92.0,213.1 102.0,213.4 112.0,213.6 122.0,213.9 132.0,213.9 142.0,214.1 152.0,214.1 162.0,214.1 172.0,214.3 182.0,214.3 192.0,214.3 202.0,214.6 212.0,214.6 222.0,214.6 232.0,214.6 242.0,214.6 252.0,214.6 262.0,214.8 272.0,214.6 282.0,214.6 292.0,214.8 302.0,214.8 312.0,214.8 322.0,214.8 332.0,214.8 342.0,214.8 352.0,215.1 362.0,215.1 372.0,215.1 382.0,215.1 392.0,215.1 402.0,215.1 412.0,215.1 422.0,215.1"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,56.7 52.0,64.9 62.0,72.7 72.0,79.9 82.0,85.7 92.0,91.1 102.0,95.4 112.0,99.3 122.0,102.9 132.0,106.8 142.0,110.2 152.0,113.8 162.0,117.5 172.0,120.9 182.0,124.5 192.0,128.4 202.0,131.5 212.0,136.1 222.0,140.2 232.0,144.4 242.0,149.0 252.0,153.6 262.0,157.9 272.0,162.0 282.0,166.4 292.0,170.5 302.0,174.1 312.0,177.3 322.0,180.2 332.0,182.9 342.0,184.8 352.0,186.7 362.0,188.7 372.0,190.1 382.0,191.6 392.0,191.6 402.0,178.5 412.0,194.2 422.0,196.7"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">710.4 per 100,000 live births</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-49.4 per 100,000 live births</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1985</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2023</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 13: Maternal mortality ratio: five countries (1985–2023). Unit: per 100,000 live births; sample: 5 countries, complete annual series from 1985 to 2023, 39 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (SH.STA.MMRT), see source [21]; reproducible data table: docs/data-verification/wb-eco-074-maternal-mortality.csv.</figcaption>
</figure>

## A numerical ledger: insurance, utilisation and cost-effectiveness

Put the earlier numbers into one account:

| Item | Baseline | With insurance | Change |
| --- | ---: | ---: | ---: |
| Visits | 200 | 216 | +16 |
| True cost per visit | 500 | 500 | 0 |
| Total cost | 100,000 | 108,000 | +8,000 |
| Patient out-of-pocket | 20,000 | 0 | −20,000 |
| Insurer payment | 80,000 | 108,000 | +28,000 |

Patient payment falls by 20,000, insurer payment rises by 28,000, and system cost rises by 8,000. The gap comes from extra visits. If the copayment falls from 20% to 10%, utilisation rises but less than under zero copayment; the actual response must be estimated from local data, not copied from the 8% example.

The cost-effectiveness ledger is separate:

| Option | Cost | QALY | Incremental cost | Incremental QALY | ICER |
| --- | ---: | ---: | ---: | ---: | ---: |
| Standard care | 50,000 | 1.0 | — | — | — |
| New drug | 80,000 | 1.4 | 30,000 | 0.4 | 75,000 |

The two tables must not be read as one. The first asks how insurance changes utilisation and payment; the second asks how much health the extra money buys. Policy needs both, plus budget and equity.

## Boundaries and counterexamples

First, **medical care is not all of health**. Attributing outcomes only to spending ignores education, environment, behaviour and social conditions. Second, **moral hazard is not all waste**. Insurance raises both essential and low-value care; judge the marginal value. Third, **QALY is not the only scale**. Health-state valuations, discount rates and population weights change rankings. Fourth, **coverage is not access**. Even with insurance, queues, distance, language and out-of-pocket costs can block use. Fifth, **cross-country comparisons need care**. Prices, practice patterns and accounting conventions differ; "the United States spends more" does not by itself prove inefficiency.

## A one-page checklist

1. Ask where health comes from before asking how much medical care costs.
2. Split the premium into expected claims, administration and risk margin; state the denominator.
3. Insurance changes the price, and price changes utilisation; judge marginal value, not volume.
4. Adverse selection is about the risk pool, not only the premium level.
5. Payment design allocates risk; no single method is optimal.
6. Cost-effectiveness uses ICER, budget impact uses total spend, equity uses the distribution of benefits.
7. Check purchasing power, definitions and years before comparing countries.

## Definitions: six fields that must not be mixed

| Field | Meaning | Common error |
| --- | --- | --- |
| Medical spending | Money spent buying care | Treating it as all health input |
| Health output | Mortality, morbidity, QALY | Using spending as the outcome |
| Premium | What the enrollee pays | Confusing it with expected claims |
| Copayment rate | Patient share of the price | Mixing it with deductibles and caps |
| ICER | Incremental cost / incremental health | Confusing it with budget impact |
| Risk pool | People who share risk | Assuming everyone has the same risk |

## Common misreadings

**Misreading one: more coverage always means better health.** Coverage lowers copayments and improves access, but benefit design and supply capacity determine the result.

**Misreading two: moral hazard means patients are irrational.** It is a response to prices and contracts; the same design can encourage low-value use and discourage prevention.

**Misreading three: capitation controls cost without side effects.** It shifts risk to providers and can lead to under-service, patient selection and referral shifting; quality indicators and risk adjustment are needed.

**Misreading four: a low ICER means coverage is justified.** Budget impact, equity, access and implementation cost also matter. Efficiency is not affordability.

**Misreading five: QALY is an objective number.** It depends on health-state valuations, discounting and population weights, all of which are contestable choices.

## Exercises

1. With 1,000 people, a 20% admission rate and a 6,000 yuan average bill, recompute the premium. What happens if administration falls to 5%?
2. If the copayment falls from 20% to 0 and visits rise from 200 to 216, compute the changes in total cost, insurer payment and patient payment.
3. In the adverse-selection example, what is the average cost if 300 low-risk people leave?
4. Compare fee-for-service, DRG and capitation; name one quality risk and one cost risk for each.
5. A drug costs 30,000 yuan more and adds 0.4 QALY. What is the ICER? Is it covered at a 50,000 threshold?
6. If the drug covers 100,000 patients, what is the budget impact? Can it contradict the ICER conclusion?
7. Distinguish ex ante from ex post moral hazard, with one medical example of each.
8. Why is coverage not the same as access? Name three non-price barriers.
9. Use the health production function to explain why the same spending produces different health in groups with different education.
10. Write a payer recommendation that includes copayment design, payment method and cost-effectiveness.
11. In "Health Economics: Insurance, Moral Hazard and the Production of Health": **Figure reading.** Examine Figure 1, "the figure": explain in your own words what the two compared items or variables mean, and identify the detail most likely to be misread as causation.
12. **Counterfactual arithmetic.** Choose one key parameter in "Health Economics: Insurance, Moral Hazard and the Production of Health", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
13. **Source check (advanced).** In "Health Economics: Insurance, Moral Hazard and the Production of Health", which claim does registered core source [1] ("Universal health coverage (UHC)") support? State the claim and give two checks for the source's currency and definition.
14. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite: ECO-010 Introduction to economics: scarcity, choice and opportunity cost. Using the core concepts of "Health Economics: Insurance, Moral Hazard and the Production of Health", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**13.** Reference answer: source [1] is WHO, "Universal health coverage (UHC)" (https://www.who.int/news-room/fact-sheets/detail/universal-health-coverage-(uhc), accessed 2026-11-26), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**14.** Reference answer: Prerequisite: ECO-010 Introduction to economics: scarcity, choice and opportunity cost. In light of the article's core idea: | Field | Meaning | Common error | | --- | --- | --- | | Medical spending | Money spent buying care | Treating it as all health input | | Health output | Mortality, morbidity, QALY | Using… Also state the boundary or counterexample: | Field | Meaning | Common error | | --- | --- | --- | | Medical spending | Money spent buying care | Treating it as all health input | | Health output | Mortality, morbidity, QALY | Using… The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Related

- Prerequisite: ECO-010 Introduction to economics: scarcity, choice and opportunity cost
- Extension: ECO-069 The cross-country fiscal multiplier of the 2020 stimulus
- Extension: ECO-073 AI task replacement: productivity, rents and distribution
- Extension: FIN-061 Climate risk and the insurance gap: cat bonds, reinsurance and public backstops

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-074-01"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] WHO | Used to check the definitions of universal health coverage, access and financial protection. |
| [2] CMS | Used to check the level, composition and growth definitions of U.S. national health expenditure. |
| [3] OECD | Used to check cross-country definitions of health spending, access and outcomes. |
| [4] Peterson-KFF Health System Tracker | Used to check the charts and definitions of U.S. health spending over time. |
| [5] Commonwealth Fund | Used to check comparisons of spending, access and outcomes between the United States and other high-income countries. |
| [6] Econlib, The Concise Encyclopedia of Economics | Background further-reading source from the same module (ECO-M20) for comparing institutions, measurement conventions or terminology; it is not used to support new figures or causal claims in this article. |
| [7] World Bank | The World Bank World Development Indicators series “Adequacy of social insurance programs (% of total welfare of beneficiary households)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “110600:HEALTH - HHC (Category)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “9080000:ACTUAL HEALTH” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Land under fonio production (hectares)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Land under millet production (hectares)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Cereal production (metric tons)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [13] World Bank | Used to show long-run differences in health spending; the spending share does not reveal health outcomes, coverage or moral hazard. |
| [14] World Bank | Used to show the share of health spending paid directly by households; a high share means greater financial risk for families, though the measure does not distinguish necessary care from elective services. |
| [15] World Bank | Used to show long-run gaps in health spending per person; current-dollar figures reflect exchange rates and price levels and higher spending does not directly imply better health outcomes. |
| [16] World Bank | Used to show long-run hospital inpatient capacity; bed counts measure supply on the input side and say nothing about occupancy efficiency, nursing quality or access. |
| [17] World Bank | Used to show long-run changes in physician density; counts use licensing registers and do not capture regional distribution, specialty mix or working hours. |
| [18] World Bank | Used to show long-run improvements in health outcomes; under-5 mortality is sensitive to basic care, nutrition and public health but does not represent adult disease burden or spending efficiency. |
| [19] World Bank | Used to show long-run coverage of basic public health services; the rate comes from administrative reports or survey estimates and does not capture vaccine effectiveness, timeliness or other immunisations. |
| [20] World Bank | Used to show the public share of health financing; a high government share does not automatically mean low out-of-pocket costs because private insurance and direct payments remain in the denominator. |
| [21] World Bank | Used to show long-run changes in maternal health; the series is a modelled estimate shaped by registration completeness, maternal age structure and access to obstetric care. |

## Sources

1. World Health Organization. *Universal health coverage (UHC)*. <https://www.who.int/news-room/fact-sheets/detail/universal-health-coverage-(uhc)> (accessed 2026-11-26)
2. Centers for Medicare & Medicaid Services. *National Health Expenditure Data: NHE Fact Sheet*. <https://www.cms.gov/data-research/statistics-trends-and-reports/national-health-expenditure-data/nhe-fact-sheet> (accessed 2026-11-26)
3. OECD. *Health at a Glance 2023*. <https://www.oecd.org/en/publications/health-at-a-glance-2023_7a7e8a4e-en.html> (accessed 2026-11-26)
4. Peterson-KFF Health System Tracker. *How has U.S. spending on healthcare changed over time?* <https://www.healthsystemtracker.org/chart-collection/u-s-spending-healthcare-changed-time/> (accessed 2026-11-26)
5. Commonwealth Fund. *U.S. Health Care from a Global Perspective, 2022*. <https://www.commonwealthfund.org/publications/issue-briefs/2023/jan/us-health-care-global-perspective-2022> (accessed 2026-11-26)
6. Sendhil Mullainathan and Richard H. Thaler. *Behavioral Economics*. Econlib, The Concise Encyclopedia of Economics. <https://www.econlib.org/library/Enc/BehavioralEconomics.html> (accessed: 2026-10-30)
7. World Bank. *Adequacy of social insurance programs (% of total welfare of beneficiary households) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/per_si_allsi.adq_pop_tot> (accessed 2026-12-19)
8. World Bank. *110600:HEALTH - HHC (Category) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110600> (accessed 2026-12-19)
9. World Bank. *9080000:ACTUAL HEALTH — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9080000> (accessed 2026-12-19)
10. World Bank. *Land under fonio production (hectares) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.LND.FNO.HA> (accessed 2026-12-19)
11. World Bank. *Land under millet production (hectares) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.LND.MLT.HA> (accessed 2026-12-19)
12. World Bank. *Cereal production (metric tons) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.PRD.CREL.MT> (accessed 2026-12-19)
13. World Bank. *World Bank Open Data indicator SH.XPD.CHEX.GD.ZS: Current health expenditure (% of GDP)*. World Bank. <https://data.worldbank.org/indicator/SH.XPD.CHEX.GD.ZS> (accessed 2026-12-21)
14. World Bank. *World Bank Open Data indicator SH.XPD.OOPC.CH.ZS: Out-of-pocket expenditure (% of current health expenditure)*. World Bank. <https://data.worldbank.org/indicator/SH.XPD.OOPC.CH.ZS> (accessed 2026-12-21)
15. World Bank. *World Bank Open Data indicator SH.XPD.CHEX.PC.CD: Current health expenditure per capita (current US$)*. World Bank. <https://data.worldbank.org/indicator/SH.XPD.CHEX.PC.CD> (accessed 2026-12-21)
16. World Bank. *World Bank Open Data indicator SH.MED.BEDS.ZS: Hospital beds (per 1,000 people)*. World Bank. <https://data.worldbank.org/indicator/SH.MED.BEDS.ZS> (accessed 2026-12-21)
17. World Bank. *World Bank Open Data indicator SH.MED.PHYS.ZS: Physicians (per 1,000 people)*. World Bank. <https://data.worldbank.org/indicator/SH.MED.PHYS.ZS> (accessed 2026-12-21)
18. World Bank. *World Bank Open Data indicator SH.DYN.MORT: Mortality rate, under-5 (per 1,000 live births)*. World Bank. <https://data.worldbank.org/indicator/SH.DYN.MORT> (accessed 2026-12-21)
19. World Bank. *World Bank Open Data indicator SH.IMM.IDPT: Immunization, DPT (% of children ages 12-23 months)*. World Bank. <https://data.worldbank.org/indicator/SH.IMM.IDPT> (accessed 2026-12-21)
20. World Bank. *World Bank Open Data indicator SH.XPD.GHED.CH.ZS: Domestic general government health expenditure (% of current health expenditure)*. World Bank. <https://data.worldbank.org/indicator/SH.XPD.GHED.CH.ZS> (accessed 2026-12-21)
21. World Bank. *World Bank Open Data indicator SH.STA.MMRT: Maternal mortality ratio (modeled estimate, per 100,000 live births)*. World Bank. <https://data.worldbank.org/indicator/SH.STA.MMRT> (accessed 2026-12-21)
