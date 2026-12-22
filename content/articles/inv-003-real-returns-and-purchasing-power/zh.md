---
lang: zh-CN
title: 实际收益与购买力
slug: real-returns-and-purchasing-power
summary: 用费雪关系把净名义收益换成实际收益，并把费用、税费和通胀放进同一条计算链；示例数字均为假设。
---


## 问题与输出

名义收益增加的是账户数字，实际收益增加的是能买到的东西；两者的一般区分见名义值与实际值主文（ECO-012），本文不重复定义，只把它用于投资收益。本文要解决的问题是：给定名义收益、通胀、费用和税费，如何计算购买力的变化，以及这个结果不能回答什么。输出是一套可复算的公式、一个示例和一份局限清单。

## 输入与数据要求

- 名义收益率和复利频率；
- 通胀率：同一时期、同一经济体的价格指数，并说明是同比、年均还是累计；
- 费用：按资产、按交易或按收益收取；
- 税率、税基和纳税时点；
- 持有期；
- 数据来源与指数口径。

名义收益、通胀和费用必须对应同一期限。价格指数的定义、基期与同比/年均/累计口径见价格指数与通胀主文（ECO-013），本文不重复；这里只取一条结论——价格指数按平均消费篮子编制 [3]，不等于任何个人的消费结构。

## 假设

示例假设：期初 100,000 元，持有 1 年；毛名义收益 8.0%；年费 0.5%，按费前期末资产（108,000 元）收取；对名义收益按 20% 税率征税；通胀 3.0%；不考虑通胀调整产生的额外税负、递延账户和地方税。收益、通胀、税率和费用都是教学假设，不是任何产品或任何国家公布的数据；实际税费与费用规则因辖区和账户而异。费雪关系原式使用预期通胀 [1]；事后计算则代入已实现通胀。

## 步骤

1. 计算费前期末值：`100,000 × 1.08 = 108,000` 元。
2. 扣除费用：`108,000 × 0.5% = 540`，费后 107,460 元。
3. 计算应税名义收益：`107,460 - 100,000 = 7,460`；税额 `7,460 × 20% = 1,492`；税后 105,968 元。
4. 计算净名义收益：`105,968 / 100,000 - 1 = 5.968%`。
5. 用精确费雪关系换算：`(1 + r_net) = (1 + r_real)(1 + π)`，所以 `r_real = (1 + r_net) / (1 + π) - 1`。这一恒等式、近似式 `r_real ≈ r_net - π` 和它丢掉的交叉项在利率种类与口径主文（FIN-012）中定义，本文沿用其结论、不另立定义。本例为 `1.05968 / 1.03 - 1 = 2.88%` [1]。
6. 用近似式核对：`5.968%-3.0% = 2.97%`，比精确值高约 0.09 个百分点。
7. 计算购买力：`105,968 / 1.03 = 102,881.55` 元（按今天购买力计）。
8. 税负占实际收益的比例：实际收益额 `102,881.55 - 100,000 = 2,881.55` 元，`1,492 / 2,881.55 = 51.8%`。名义税率只有 20%，但分母是费税后的购买力增量；同一笔税除以税前名义收益 7,460 元是 20.0%，除以税后名义收益 5,968 元是 25.0%，三种口径必须写明用哪一个。

若不考虑费用和税，`1.08 / 1.03 - 1 = 4.85%`，近似值为 5.0%，高估约 0.15 个百分点。费用、税费和通胀合计把 8.0% 的毛名义收益压到 2.88% 的实际收益。

多期且每年通胀相同时，t 年后的名义金额 V_t 折成今天购买力为 `V_t / (1 + π)^t`；按价格指数水平平减（`名义值 ÷ (指数 ÷ 100)`）的一般写法以名义值与实际值主文（ECO-012）为准。当指数基期就是折算的参考期时，指数之比等于各期 `(1 + π)` 的连乘积，两种写法给出同一结果。按 3.0% 通胀，今天的 100,000 元在 10 年后需要 `100,000 × 1.03^10 = 134,391.64` 元才能维持同样购买力；若 10 年后仍只有 100,000 元，其购买力相当于今天的 `100,000 / 1.03^10 = 74,409.39` 元。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-inv-003-chain-title fig-inv-003-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-003-chain-title">INV-003：三段判断链</title>
    <desc id="fig-inv-003-chain-desc">期末值：本金乘以毛收益；净名义：实际到手的名义收益；购买力：除以价格指数</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">期末值</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">本金乘以毛收益</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">净名义</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">实际到手的名义收益</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">购买力</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">除以价格指数</text>
  </svg>
  <figcaption>图 1：INV-003的三段判断链——期末值 → 净名义 → 购买力。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>



## 结果解读

实际收益回答购买力增长了多少，名义收益回答账户数字增长了多少。税费按名义收益征收时，税负占实际收益的比例可能高于名义税率；高通胀下甚至可能出现“名义赚钱、实际亏钱”。费用和税在计算链中的顺序会影响结果，必须写清楚。美国的 TIPS 按 CPI 调整本金、按调整后本金付息 [2]，但税收、指数口径和持有期仍会改变最终购买力。

这个计算也有边界：它衡量的是所选指数对应的购买力，不是某个人的实际生活成本。平均篮子与个人消费结构的差异、替代行为、指数权重和覆盖范围这些口径问题见价格指数与通胀主文（ECO-013），本文不重复展开。

## 失败条件

- 直接用名义收益减通胀，却忘了先扣费用和税；
- 用 CPI 或 HICP 代替个人消费篮子，却不说明差异；
- 把年度通胀率当成多年累计通胀；
- 用近似式处理高通胀或高收益，误差过大；
- 忽略税基是名义收益，或忽略纳税时点；
- 把不同币种、不同期限的名义收益直接比较；
- 把历史实际收益当成未来保证。

## 验证与复现

1. 用精确公式复算示例，并记录近似误差。
2. 把通胀上下调整 1 个百分点，检查实际收益的方向和量级。
3. 改变税率、费用口径和持有期，做敏感性分析。
4. 核对价格指数的口径、基期和来源；确认税率适用规则。
5. 保留公式、输入和日期，让他人能够复算。

## 购买力对账单：名义、通胀、费用、税

先写名义收益 6%、通胀 2.5%、费用 1%、名义税率 20%。费雪实际收益 1.06÷1.025−1=3.41%；扣费并计税后，净名义约 6%×0.8−1%=3.8%，税后实际约 1.038÷1.025−1=1.27%。

把通胀换成 4%：同样 6% 名义、1% 费用，费后实际约 0.96%，税后约 -0.19%。账户仍显示赚 6%，购买力已经下降。名义收益和实际收益不能混在一张表里比较。

对账单要四行：名义、通胀、费用、税；每行都写口径和期限。税基是否指数化、费用按资产还是收益收取，会改变最后一行。低名义收益时，按资产收费的拖累更大。

反证条件：若税基随通胀指数化、费用按实际收益收取，税后实际会高于上例；若名义收益上升但通胀和费用同步上升，实际未必改善。残余风险是个人消费篮子与 CPI 不一致，实际感受会偏离。

CPI 不是每个家庭的消费篮子。房租、教育、医疗和进口商品权重不同，个人实际通胀可能高于或低于 CPI；用 CPI 算出的 3.41% 只是一个统一口径，不能直接当成你的购买力变化。复核时记录篮子差异。

期限也要统一：一年期实际收益和十年期实际收益不能直接比较，前者受短期通胀冲击，后者受复利和税收累积影响。把期限、费用、税和通胀四个维度写进同一张表，再判断“实际收益为正”是否成立。

记录时把“费前、费后、税前、税后”四个节点都留下，读者才能复算；只给一个 1.27% 会把中间步骤藏掉。

还要区分“年度平均通胀”和“持有期累计通胀”。前者是流量，后者是路径；同样的平均通胀，不同路径会给出不同的实际终值。对账单要写清起止日期和复利方式。

## 边界算例：名义 6%、通胀 4%、费用 1% 时，实际还剩多少

名义收益 6%，通胀 2.5% 时费雪实际收益为 1.06÷1.025-1=3.41%；扣 1% 费用并对名义收益征 20% 税后，净名义约 6%×0.8−1%=3.8%，税后实际约 1.038÷1.025−1=1.27%。若通胀升到 4%，同样 6% 名义、1% 费用，费后实际约 0.96%，税后约 -0.19%；账面仍赚 6%，购买力却几乎没有增加。

反转条件是“税费按实际收益而不是名义收益征收”：若税基随通胀指数化，税后实际会高于上例；若费用按资产规模收取，低名义收益时拖累更大。边界在于，实际收益是购买力口径，不是账户数字；用名义收益比较不同通胀时期，会把通胀当成收益。

以上数字均为教学假设，不是投资业绩。

## 关联

- 必需先修：收益风险与成本的取舍（INV-002）。
- 相关与推荐阅读：货币的时间价值（FIN-009）、数据单位与统计口径（RES-001）、分散化与共同风险（INV-017）、价格指数与通胀（ECO-013）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">实际收益与购买力：机制链</title>
    <desc id="fig-batch-chain-desc">实际收益与购买力 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">实际收益与购买力：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">用费雪关系把净名义收</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">益换成实际收益，并把…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用费雪关系把净名义</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">收益换成实际收益，</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">并把费用、税费和通</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">胀放进同一条计算链</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">；示例数字均为假设…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题与输出</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：名义收益</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">增加的是账户数字，实…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：名义收</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">益增加的是账户数字</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，实际收益增加的是</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">能买到的东西；两者</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">的一般区分见名义值…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">输入与数据要求</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">名义收益率和复利频率</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">； 通胀率：同一时期、…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">名义收益率和复利频</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">率； 通胀率：同一时</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">期、同一经济体的价</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">格指数，并说明是同</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">比、年均还是累计…</text>
    </g>
    <line x1="108" y1="144" x2="123" y2="144" stroke="var(--border)" stroke-width="1.1"/>
    <path d="M120 140 L125 144 L120 148" fill="none" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="217" y1="144" x2="232" y2="144" stroke="var(--border)" stroke-width="1.1"/>
    <path d="M229 140 L234 144 L229 148" fill="none" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="14" y1="250" x2="326" y2="250" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="266" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">读法：先看问题能否成立，再看机制能否连通，最后看判断会不会越界。</text>
    <text x="14" y="280" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">若中间一步缺证据，后面的结论只能当假设，不能当事实。</text>
    <text x="14" y="294" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图为结构示意，不是新的数据图；样本为本文论证。</text>
  </svg>
  <figcaption>图 2：实际收益与购买力的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">实际收益与购买力：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">实际收益与购买力：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">直接用名义收益减通胀，却忘了先扣</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">费用和税； 用 CPI 或 HICP</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">代替个人消费篮子，却不说明差异；</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">把年度通胀率当成多年累计通胀…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：收益风险与成本的取舍（I</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">NV-002）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：实际收益与购买力的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">实际收益与购买力：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">实际收益与购买力：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用费雪关系把净名义收益换</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">成实际收益，并把费用、税…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">直接用名义收益减通胀，却</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">忘了先扣费用和税； 用…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：收益风险与成本的取舍（INV-0</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">02）。</text>
    </g>
    <g>
      <rect x="14" y="168" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="188" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">检查</text>
      <text x="82" y="188" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">先定义，再比较；不能只看</text>
      <text x="82" y="204" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">名称</text>
      <text x="200" y="188" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相关不等于因果，局部不等于普遍</text>
    </g>
    <text x="14" y="244" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图为比较示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 4：实际收益与购买力的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="p7-inv-003-title p7-inv-003-desc" viewBox="0 0 460 300" width="100%">
    <title id="p7-inv-003-title">名义 6% 在不同通胀与税费下的实际收益</title>
    <desc id="p7-inv-003-desc">费雪实际、扣费税后与 4% 通胀下的税后实际；教学假设。</desc>
    <text x="18" y="26" fill="var(--muted)" font-size="10.5" font-family="inherit">% 实际收益</text>
    <line x1="191.1" y1="44" x2="191.1" y2="258" stroke="var(--border)" stroke-width="1.2"></line>
    <g>
      <text x="18" y="76" fill="var(--text)" font-size="11.5" font-family="inherit">费雪实际</text>
      <rect x="191.1" y="60" width="198.9" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="398.0" y="76" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">3.41</text>
    </g>
    <g>
      <text x="18" y="130" fill="var(--text)" font-size="11.5" font-family="inherit">扣费税后</text>
      <rect x="191.1" y="114" width="74.1" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="273.2" y="130" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">1.27</text>
    </g>
    <g>
      <text x="18" y="184" fill="var(--text)" font-size="11.5" font-family="inherit">通胀4%税后</text>
      <rect x="180.0" y="168" width="11.1" height="24" rx="4" fill="var(--danger, #b3261e)"></rect>
      <text x="199.1" y="184" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">-0.19</text>
    </g>
    <text x="191.1" y="278" fill="var(--muted)" font-size="10" font-family="inherit" text-anchor="middle">0</text>
  </svg>
  <figcaption>图 5：名义 6% 在不同通胀与税费下的实际收益。3.41%、1.27% 与 -0.19%；教学算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-inv-003-cpi-inflation-6-zh-t wbf-inv-003-cpi-inflation-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-inv-003-cpi-inflation-6-zh-t">CPI 年通胀率：五国（1987—2024）</title>
<desc id="wbf-inv-003-cpi-inflation-6-zh-d">世界银行消费者价格指数年度通胀率，1987—2024 年五国完整年度序列，共 38 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,184.0 52.3,181.4 62.5,176.8 72.8,173.3 83.1,180.5 93.4,187.9 103.6,188.4 113.9,190.5 124.2,189.3 134.4,188.5 144.7,192.2 155.0,197.0 165.2,193.1 175.5,185.8 185.8,189.2 196.1,196.8 206.3,192.6 216.6,190.1 226.9,185.7 237.1,186.7 247.4,189.0 257.7,182.9 267.9,208.8 278.2,196.5 288.5,187.1 298.8,193.9 309.0,197.6 319.3,196.6 329.6,205.9 339.8,198.8 350.1,193.5 360.4,191.5 370.6,195.4 380.9,199.0 391.2,177.6 401.5,157.2 411.7,181.2 422.0,188.4"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,161.9 52.3,90.4 62.5,93.8 72.8,187.8 83.1,184.7 93.4,167.4 103.6,116.3 113.9,56.7 124.2,102.8 134.4,155.3 144.7,189.4 155.0,211.4 165.2,215.3 175.5,204.5 185.8,202.2 196.1,211.2 206.3,199.7 216.6,183.0 226.9,195.7 237.1,196.4 247.4,176.9 257.7,170.0 267.9,211.1 278.2,187.0 288.5,172.3 298.8,190.5 309.0,190.4 319.3,194.8 329.6,197.8 339.8,194.3 350.1,196.8 360.4,193.8 370.6,188.7 380.9,191.7 391.2,200.6 401.5,194.4 411.7,205.2 422.0,205.3"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,205.1 52.3,198.8 62.5,189.5 72.8,190.0 83.1,181.6 93.4,175.4 103.6,179.0 113.9,190.0 124.2,196.1 134.4,197.7 144.7,194.7 155.0,201.0 165.2,203.0 175.5,197.7 185.8,194.4 196.1,197.9 206.3,200.3 216.6,196.3 226.9,197.1 237.1,196.9 247.4,192.4 257.7,190.4 267.9,204.7 278.2,199.8 288.5,193.8 298.8,194.2 309.0,197.3 319.3,201.0 329.6,203.5 339.8,203.6 350.1,197.3 360.4,195.9 370.6,197.7 380.9,205.8 391.2,187.7 401.5,164.2 411.7,169.9 422.0,192.7"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,205.9 52.3,202.5 62.5,192.6 72.8,187.6 83.1,186.5 93.4,195.8 103.6,199.0 113.9,202.3 124.2,207.4 134.4,205.8 144.7,195.8 155.0,202.6 165.2,208.8 175.5,210.8 185.8,211.2 196.1,212.4 206.3,208.2 216.6,206.7 226.9,208.4 237.1,205.1 247.4,206.3 257.7,198.1 267.9,215.0 278.2,211.1 288.5,208.3 298.8,206.9 309.0,204.6 319.3,189.6 329.6,201.7 339.8,207.4 350.1,203.7 360.4,200.5 370.6,203.7 380.9,206.8 391.2,208.1 401.5,191.2 411.7,186.4 422.0,189.7"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,181.0 52.3,181.0 62.5,171.0 72.8,156.8 83.1,160.5 93.4,178.3 103.6,190.8 113.9,192.9 124.2,190.0 134.4,189.0 144.7,193.0 155.0,195.4 165.2,195.8 175.5,199.3 185.8,197.2 196.1,197.2 206.3,198.1 216.6,198.1 226.9,193.7 237.1,191.5 247.4,191.9 257.7,184.9 267.9,194.5 278.2,191.2 288.5,182.8 298.8,190.7 309.0,192.5 319.3,197.7 329.6,204.4 339.8,200.4 350.1,190.8 360.4,192.5 370.6,195.9 380.9,200.5 391.2,191.1 401.5,157.7 411.7,164.6 422.0,186.4"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">26.3 %/年</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-3.5 %/年</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1987</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">美国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">中国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">德国</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">日本</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">英国</text>
</svg>
  <figcaption>图 6：CPI 年通胀率：五国（1987—2024）。单位：%/年；样本：1987—2024 年5国完整年度序列，共 38 个年度观测（美国、中国、德国、日本、英国）；数据来源：World Bank Open Data（FP.CPI.TOTL.ZG），见来源[12]；可复算数据表：docs/data-verification/wb-inv-003-cpi-inflation.csv。</figcaption>
</figure>

## 练习

1. **费雪关系。** 名义收益 6.0%，通胀 2.0%。近似和精确实际收益各是多少？
2. **购买力。** 今天 100,000 元，通胀 3.0% 持续 10 年。维持购买力需要多少？若仍只有 100,000 元，购买力相当于今天多少？
3. **税与通胀。** 名义收益 5.0%，通胀 4.0%，税率 25%。税后实际收益是多少？为什么可能为负？
4. 用 100 字说明《实际收益与购买力》里的核心指标，必须写出分母和单位。
5. 把“实际收益”与“购买力”各写成一个可观察变量，并指出二者的时间差。
6. 给“通货膨胀”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《实际收益与购买力》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《实际收益与购买力》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《实际收益与购买力》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **概念复述。** 用不超过三句话解释“实际收益”，并举一个它不适用的小例子。
11. **机制链。** 把“实际收益”到“购买力”的传导写成三步，指出哪一步最依赖未言明的假设。
12. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“实际收益”相关来源是否真的支持原句，一项查反事实是否可证伪。
13. **来源对比。** 比较来源[1]《Principles of Finance 2e, 7.4 Applications of TVM in Finance》与来源[2]对同一事件的处理：它们的口径、时间范围或侧重点有何差异？哪一项差异会改变你的判断？
14. **来源复核（高阶）。** 在《实际收益与购买力》中，核心来源[1]《Principles of Finance 2e, 7.4 Applications of TVM in Finance》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
15. **跨文综合（高阶）。** 本文「关联」指出：必需先修：收益风险与成本的取舍（INV-002）。请结合《实际收益与购买力》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 近似 `6.0%-2.0% = 4.0%`；精确 `1.06 / 1.02 - 1 = 3.92%`。

**2.** 需要 `100,000 × 1.03^10 = 134,391.64` 元；100,000 元相当于 `100,000 / 1.03^10 = 74,409.39` 元。

**3.** 税后名义收益 `5.0% × (1-25%) = 3.75%`；精确实际收益 `1.0375 / 1.04 - 1 = -0.24%`。税按名义收益征收，通胀又高于税后名义收益，所以购买力下降。

**14.** 参考答案：来源[1]为 OpenStax 的《Principles of Finance 2e, 7.4 Applications of TVM in Finance》（https://openstax.org/books/principles-finance-2e/pages/7-4-applications-of-tvm-in-finance，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**15.** 参考答案：必需先修：收益风险与成本的取舍（INV-002）。结合本文的核心内容：用费雪关系把净名义收益换成实际收益，并把费用、税费和通胀放进同一条计算链；示例数字均为假设。 作答时还应写出边界或反例：名义收益 6%，通胀 2.5% 时费雪实际收益为 1.06÷1.025-1=3.41%；扣 1% 费用并对名义收益征 20% 税后，净名义约 6%×0.8−1%=3.8%，税后实际约 1.038÷1.025−1=1.27%。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-003-01"></div>

<div data-photo="PH-INV-003-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 名义利率是标明的利率，实际利率按通胀调整；费雪关系为 1+i=(1+R)(1+h)，例如 6% 实际利率与 2% 预期通胀对应 8.12% 名义利率。 |
| [2] U.S. Department of the Treasury | TIPS 本金按 CPI 调整，票息按调整后本金支付，到期支付不低于原始本金的调整后金额。 |
| [3] European Central Bank | HICP 按统一方法收集一篮子商品和服务价格，用于衡量欧元区消费者价格通胀。 |
| [4] SEC | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] CFA Institute | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] FINRA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Customs and other import duties (% of tax revenue)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Taxes on exports (current LCU)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Taxes on goods and services (current LCU)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Taxes on goods and services (% of revenue)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Other taxes (current LCU)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] 世界银行 | 用于展示实际收益换算中的通胀环境；名义收益减去 CPI 通胀只是近似费雪关系，长期实际收益还需考虑税收、费用与复利。 |

## 来源

1. Julie Dahlquist; Rainford Knight. “Principles of Finance 2e, 7.4 Applications of TVM in Finance.” OpenStax. <https://openstax.org/books/principles-finance-2e/pages/7-4-applications-of-tvm-in-finance>（访问日期：2026-10-30）
2. U.S. Department of the Treasury, Bureau of the Fiscal Service. “Treasury Inflation-Protected Securities (TIPS).” <https://www.treasurydirect.gov/marketable-securities/tips/>（访问日期：2026-10-30）
3. European Central Bank. “Measuring inflation and consumer prices.” <https://www.ecb.europa.eu/stats/macroeconomic_and_sectoral/hicp/html/index.en.html>（访问日期：2026-10-30）
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors>（访问日期：2026-11-25）
7. World Bank. *Customs and other import duties (% of tax revenue) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/GC.TAX.IMPT.ZS>（访问日期：2026-12-19）
8. World Bank. *Taxes on exports (current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.TAX.EXPT.CN>（访问日期：2026-12-19）
9. World Bank. *Taxes on goods and services (current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.TAX.GSRV.CN>（访问日期：2026-12-19）
10. World Bank. *Taxes on goods and services (% of revenue) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.TAX.GSRV.RV.ZS>（访问日期：2026-12-19）
11. World Bank. *Other taxes (current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.TAX.OTHR.CN>（访问日期：2026-12-19）
12. World Bank. *World Bank Open Data indicator FP.CPI.TOTL.ZG: Inflation, consumer prices (annual %)*. World Bank. <https://data.worldbank.org/indicator/FP.CPI.TOTL.ZG>（访问日期：2026-12-21）
