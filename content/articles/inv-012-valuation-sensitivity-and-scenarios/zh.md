---
lang: zh-CN
title: 估值敏感性与情景
slug: valuation-sensitivity-and-scenarios
summary: 用敏感性表和概率加权情景检验估值结论对关键假设的依赖；示例数字均为教学假设。
---

## 问题与输出

输入是一个基准 DCF、关键参数的合理区间和若干情景定义；输出不是新的目标价；它给出价值对每个参数的响应、情景区间、概率加权值，以及应优先核实的假设。它回答“结论有多稳、什么条件下会翻转”。

## 输入与数据要求

基期自由现金流、五年预测、永续增长率、折现率，各参数的上下限及其依据，以及情景的概率和触发条件。参数上下限应来自历史区间、同业范围或市场隐含值，并注明出处。财报中的 MD&A 与风险因素可用于设定情景触发条件。价格、报表与预测应尽量同日；币种和名义或实际口径保持一致；凡是假设而非估计的概率，必须标明。

SEC 的投资者指南说明，管理层讨论与分析（MD&A）给出管理层对经营结果、已知趋势或不确定性、以及关键会计估计与假设的看法；这些估计一旦变化，报表数字就会跟着变，所以情景触发条件要写清出处[3]。

## 假设

教学假设：本篇金额单位一律为**百万元人民币**，币种只是本文自设的教学记号，不指向任何真实公司，也不是任何来源的币种数据；FCF1=100（即 1 亿元，年末发生），第 2 至 5 年每年增长 8%，之后永续增长 2.5%，r=9%。`EV = Σ FCF_t/(1+r)^t + TV/(1+r)^5`，`TV = FCF5 × (1+g∞)/(r-g∞)`。基准 EV 约 1,844.7，终值现值占 75.6%。敏感性只改 r 和 g∞；情景另行改变现金流、增长与折现率。

本文的折现关系取自 OpenStax：各期现金流与终值都按必要收益率折现，终值、增长率与折现率共同决定价值，同一节也列出 DCF 模型的局限[2]。

## 步骤

1. 复算基准：FCF5=136.0，终值现值 1,394.4，EV=1,844.7。
2. 做 3×3 敏感性表，r 取 8%、9%、10%，g∞ 取 2.0%、2.5%、3.0%，EV 从 1,515.4 到 2,370.4。
3. 计算单变量影响：r 升 1 个百分点，EV 降 13.7%；g∞ 升 0.5 个百分点，EV 升 6.7%。
4. 定义情景：悲观（FCF1=80，g=0%，r=10%，g∞=2%）、基准、乐观（FCF1=108，g=11%，r=8.5%，g∞=3%）。
5. 求三个情景值：936.6、1,844.7、2,563.1。
6. 按 30%、50%、20% 加权，期望值 1,716.0，比基准低 7.0%。
7. 为每个情景写下触发条件（需求、价格、成本、利率），并注明未覆盖的尾部风险。

之所以先做预测再做情景，是因为 OpenStax 一节指出：现金流预测本身依赖大量假设，改动一个变量会顺着公式影响整体结果，衰退与扩张等情景可以借此比较，而增长并不自动带来利润或现金的增加[1]。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-inv-012-chain-title fig-inv-012-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-012-chain-title">INV-012：三段判断链</title>
    <desc id="fig-inv-012-chain-desc">复算基准：固定 FCF 与折现率；三情景：悲观、基准、乐观；加权：概率与触发条件</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">复算基准</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">固定 FCF 与折现率</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">三情景</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">悲观、基准、乐观</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">加权</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">概率与触发条件</text>
  </svg>
  <figcaption>图 1：INV-012的三段判断链——复算基准 → 三情景 → 加权。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>



## 结果解读

敏感性表显示终值主导：r 与 g∞ 的小幅变化就能改变结论。情景区间为 936.6 至 2,563.1，最高约为最低的 2.7 倍；概率加权值低于基准，说明计入下行后，“基准情形”不等于期望值。权重本身是判断而非数据，因此应同时报告区间、权重和单变量弹性，而不是只给一个数。敏感性是单变量局部比较，假设其他输入不变；若 r 与 g∞ 同向变动，实际区间会更宽。

## 失败条件

- 参数范围缺乏依据，或把敏感性表当成概率分布；
- r 接近或低于 g∞，终值爆炸；
- 情景互相重叠，概率之和不为 100%；
- 同一组现金流搭配不同折现率却不说明理由；
- 忽略税、汇率、摊薄和少数股东权益；
- 把加权结果当成预测或目标价。

## 验证

把每组参数代回模型复算；换用退出倍数或股利折现模型交叉检查；对预测期长度和 FCF 口径做替代测试；确认情景排序在替代模型下仍然成立；记录中间值，便于他人重建表格。

## 复现

公式：`EV = Σ_{t=1}^{5} FCF_1(1+g)^{t-1}/(1+r)^t + TV/(1+r)^5`，`TV = FCF_5(1+g∞)/(r-g∞)`，`E(V) = Σ p_i V_i`。用电子表格数据表或循环生成 3×3 网格，数值保留一位小数。

## 敏感性表：每个格子都要有假设

先固定一组基准：自由现金流 200、永续增长 g、折现率 r，价值=FCF×(1+g)÷(r-g)。r=8%、g=3% 时 4,120；r=9%、g=3% 时 3,433；r=10%、g=3% 时 2,943；r=9%、g=2% 时 2,914。

读表先看变化方向：r 升 1 个百分点，价值从 4,120 降到 3,433，降幅 16.7%；g 降 1 个百分点，从 3,433 降到 2,914，降幅 15.1%；两者同时变差，2,943，降幅 28.6%。

每个格子背后要有一组一致假设：折现率上升若来自增长更强，现金流预测也应上调；若来自风险溢价，现金流不变才合理。只动 r 不动分子，会把敏感性表变成数字拼盘。

反证条件：若在合理假设下价值仍高于市场价，原判断需要重做；若概率加权后结果落在区间外，说明权重没有依据。残余风险是终值占比过高，永续增长假设的一点变化会放大。

终值占比要单独算：永续增长模型里，终值可能占企业价值 70% 以上；g 从 3% 降到 2%，终值下降会被放大。读敏感性表时先看终值占比，再看第一段现金流，否则会被近几年的预测迷惑。

概率加权不是把四个格子平均。若每个情景的概率来自宏观模型或历史频率，要写出来源；若没有依据，只做区间展示，不给期望值。残余风险是折现率与增长假设同时变化，单变量敏感性会低估尾部。

终值假设还要做边界检查：r−g 只有 5 个百分点时，分母很小的变化会放大价值；若 g 接近 r，模型给出的是数学极限，不是可交易价格。把 r−g 的差距写进表头，读者才知道哪个格子不能当预测用。

把终值占比算出来：FCF 200、r=9%、g=3% 时，第一年现金流 206，终值 3,433；若折现后终值占企业价值约 80%，r 或 g 的小变化主要是在改终值，不是在改近期现金流。表头写清终值占比，读者才知道该盯哪一行，也才知道这个格子能不能当预测用。

若 r−g 小于 3 个百分点，分母接近零，表里的价值会跳到不可信区间；这种格子只能标“不可用”，不能拿去和目标价比较。

还要防止把敏感性表当成预测表。每个格子只说明在给定假设下价值会落在哪里，不说明市场一定按这个价格成交；若假设本身没有来源，格子越精细，虚假精度越高。复核时把每个输入旁边写上来源和日期，读者才能判断哪一格可以用于决策。若同一张表混用不同日期的价格、不同口径的折现率和不同版本的增长假设，结果不能横向比较；先把口径统一，再谈敏感性。

## 边界算例：折现率 8%/9%/10% 与增长 2%/3% 的四格敏感性

设基期自由现金流 200、永续增长 g、折现率 r，价值=FCF×(1+g)÷(r-g)。r=8%、g=3% 时 4,120；r=9%、g=3% 时 3,433；r=10%、g=3% 时 2,943；r=9%、g=2% 时 2,914。折现率升 1 个百分点，价值从 4,120 降到 3,433，降幅 16.7%；增长降 1 个百分点，从 3,433 降到 2,914，降幅 15.1%。两格同时变差，价值 2,943，降幅 28.6%。

反转条件是“现金流预测本身随宏观情景变化”：若折现率上升是因为增长更强，自由现金流预测也会上调，不能只动 r 不动分子。边界在于，敏感性表是条件重算，不是概率加权结论；给每个格子加概率时，概率必须有依据，不能拍脑袋。

以上数字均为教学假设，不是投资建议。

敏感性表还要标注现金流与折现率的联动关系。若增长假设变化时资本开支和营运资本也变，自由现金流不能固定不动；若风险溢价随杠杆上升，折现率也不是独立参数。每个格子背后都应有一组一致假设，否则表格只是数字拼盘。

## 关联

- 必需先修：现金流估值的研究流程（INV-009）。
- 相关与推荐阅读：现金流估值的研究流程（INV-009）、相对估值的可比性（INV-010）、反向估值与预期（INV-011）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 延伸判读

估值敏感性不是“多算几个数字”，而是找出哪个假设最能让结论翻转。把收入增长、利润率、折现率和终值倍数各上下调一档，看估值变化；再用情景分析把变量组合成乐观、基准、压力三种世界。终值占现值比例越高，模型越依赖长期假设；折现率小幅变化会放大终值影响。概率加权不是把不确定性装饰成精确，而是把关键变量的区间和相关性写清楚。 上述制度与定义可对照公开资料 [4]；例子中的数字均为教学假设。


## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">估值敏感性与情景：机制链</title>
    <desc id="fig-batch-chain-desc">估值敏感性与情景 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">估值敏感性与情景：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">用敏感性表和概率加权</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">情景检验估值结论对关…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用敏感性表和概率加</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">权情景检验估值结论</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">对关键假设的依赖；</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">示例数字均为教学假</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">设。</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题与输出</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：输入是一</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">个基准 DCF、关键参…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：输入是</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">一个基准 DCF、关</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">键参数的合理区间和</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">若干情景定义；输出</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">不是新的目标价；它…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">输入与数据要求</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">基期自由现金流、五年</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">预测、永续增长率、折…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">基期自由现金流、五</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">年预测、永续增长率</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">、折现率，各参数的</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">上下限及其依据，以</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">及情景的概率和触发…</text>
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
  <figcaption>图 2：估值敏感性与情景的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">估值敏感性与情景：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">估值敏感性与情景：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">参数范围缺乏依据，或把敏感性表当</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">成概率分布； r 接近或低于</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">g∞，终值爆炸； 情景互相重叠，概率</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">之和不为 100%； 同一组现金流搭配…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：现金流估值的研究流程（I</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">NV-009）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：估值敏感性与情景的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">估值敏感性与情景：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">估值敏感性与情景：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用敏感性表和概率加权情景</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">检验估值结论对关键假设的…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">参数范围缺乏依据，或把敏</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">感性表当成概率分布； r…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：现金流估值的研究流程（INV-0</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">09）。</text>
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
  <figcaption>图 4：估值敏感性与情景的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="p7-inv-012-title p7-inv-012-desc" viewBox="0 0 460 300" width="100%">
    <title id="p7-inv-012-title">折现率与增长假设的估值敏感性</title>
    <desc id="p7-inv-012-desc">FCF 200、g 2%—3%、r 8%—10% 的四种组合；教学假设。</desc>
    <text x="18" y="26" fill="var(--muted)" font-size="10.5" font-family="inherit">价值</text>
    <line x1="180.0" y1="44" x2="180.0" y2="258" stroke="var(--border)" stroke-width="1.2"></line>
    <g>
      <text x="18" y="76" fill="var(--text)" font-size="11.5" font-family="inherit">r8% g3%</text>
      <rect x="180.0" y="60" width="210.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="398.0" y="76" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">4,120</text>
    </g>
    <g>
      <text x="18" y="130" fill="var(--text)" font-size="11.5" font-family="inherit">r9% g3%</text>
      <rect x="180.0" y="114" width="175.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="363.0" y="130" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">3,433</text>
    </g>
    <g>
      <text x="18" y="184" fill="var(--text)" font-size="11.5" font-family="inherit">r10% g3%</text>
      <rect x="180.0" y="168" width="150.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="338.0" y="184" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">2,943</text>
    </g>
    <g>
      <text x="18" y="238" fill="var(--text)" font-size="11.5" font-family="inherit">r9% g2%</text>
      <rect x="180.0" y="222" width="148.5" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="336.5" y="238" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">2,914</text>
    </g>
    <text x="180.0" y="278" fill="var(--muted)" font-size="10" font-family="inherit" text-anchor="middle">0</text>
  </svg>
  <figcaption>图 5：折现率与增长假设的估值敏感性。FCF 200、g 2%—3%、r 8%—10%；教学算例，不是投资建议。</figcaption>
</figure>

## 练习

1. **概念。** 为什么概率加权值可能低于基准情景值？
2. **计算。** r=10%、g∞=2.5% 时 EV 约为多少？
3. **判断。** 若终值占比从 75.6% 降到 50%，敏感性会变大还是变小？
4. 用本文的框架说明「敏感性分析」与「情景分析」之间的因果链，并给出一个可观察指标。
5. 结合《估值敏感性与情景》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. **图表解读。** 观察图 1“INV-：三段判断链”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
7. **回源核对。** 回到来源[1]《Principles of Finance 2e, 18.5 Forecasting Cash Flow and Assessing the Value of Growth》，找出正文关于“敏感性分析”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《估值敏感性与情景》中哪一个结论需要重写。
8. **来源复核（高阶）。** 在《估值敏感性与情景》中，核心来源[1]《Principles of Finance 2e, 18.5 Forecasting Cash Flow and Assessing the Value of Gro…》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
9. **跨文综合（高阶）。** 本文「关联」指出：必需先修：现金流估值的研究流程（INV-009）。请结合《估值敏感性与情景》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
10. **概念自测。** 用 2—3 句话解释《估值敏感性与情景》的核心概念，并写出一个前提条件或适用边界。
11. **图表自测。** 读《估值敏感性与情景》的图 1：INV-012：三段判断链。请说明它展示的对象、单位或样本，以及一个能从图中读出的关系。

<details>
<summary>参考答案</summary>

**1.** 下行损失大于上行收益，且其权重不为零；基准只是其中一个情景。

**2.** 约 1,592.8 百万元。代入同一模型：五年现金流现值合计约 438.3，终值现值约 1,154.5，两者相加即敏感性表中 r=10%／g∞=2.5% 那一格，比基准 1,844.7 低约 13.7%。

**3.** 变小；近期现金流占比上升，价值对 r 与 g∞ 的依赖下降。

**8.** 参考答案：来源[1]为 OpenStax 的《Principles of Finance 2e, 18.5 Forecasting Cash Flow and Assessing the Value of Growth》（https://openstax.org/books/principles-finance-2e/pages/18-5-forecasting-cash-flow-and-assessing-the-value-of-growth，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**9.** 参考答案：必需先修：现金流估值的研究流程（INV-009）。结合本文的核心内容：用敏感性表和概率加权情景检验估值结论对关键假设的依赖；示例数字均为教学假设。 作答时还应写出边界或反例：设基期自由现金流 200、永续增长 g、折现率 r，价值=FCF×(1+g)÷(r-g)。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**10.** 参考答案：用敏感性表和概率加权情景检验估值结论对关键假设的依赖；示例数字均为教学假设。 边界或前提：设基期自由现金流 200、永续增长 g、折现率 r，价值=FCF×(1+g)÷(r-g)。

**11.** 参考答案：图 1「INV-012：三段判断链」。图注：图 1：INV-012的三段判断链——复算基准 → 三情景 → 加权。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。

</details>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 该节说明现金流预测依赖大量假设，通常在初步预测之后做情景分析；改变一个变量会通过公式影响整体结果，并可比较衰退与扩张等情景；增长本身不保证提高利润或现金。 |
| [2] OpenStax | 该节把各期现金流与终值按必要收益率折现，说明终值、增长率与折现率共同决定价值，并列出 DCF 模型的局限。 |
| [3] U.S. Securities and Exchange Commission | 该指南说明 MD&A 给出管理层对经营结果、已知趋势或不确定性以及关键会计估计与假设的看法，这些估计的变化会影响报表数字。 |
| [4] OpenStax | 用于核对本文关于「敏感性分析」与「情景分析」的公开定义或制度背景；正文数字仍为教学假设。 |
| [5] Investor.gov | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] CFA Institute | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Probability of dying among children ages 5-9 years (per 1,000)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Probability of dying among adolescents ages 10-14 years (per 1,000)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Probability of dying among adolescents ages 15-19 years (per 1,000)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Probability of dying among youth ages 20-24 years (per 1,000)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-012-01"></div>

## 来源

1. OpenStax. “Principles of Finance 2e, 18.5 Forecasting Cash Flow and Assessing the Value of Growth.” <https://openstax.org/books/principles-finance-2e/pages/18-5-forecasting-cash-flow-and-assessing-the-value-of-growth>（访问日期：2026-10-30）
2. OpenStax. “Principles of Finance 2e, 11.3 Discounted Cash Flow (DCF) Model.” <https://openstax.org/books/principles-finance-2e/pages/11-3-discounted-cash-flow-dcf-model>（访问日期：2026-10-30）
3. U.S. Securities and Exchange Commission. “Investor Bulletin: How to Read a 10-K.” <https://www.sec.gov/files/reada10k.pdf>（访问日期：2026-10-30）
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. U.S. Securities and Exchange Commission. *Investor.gov*. Investor.gov. <https://www.investor.gov/>（访问日期：2026-11-25）
6. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
7. World Bank. *Probability of dying among children ages 5-9 years (per 1,000) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.DYN.0509>（访问日期：2026-12-19）
8. World Bank. *Probability of dying among adolescents ages 10-14 years (per 1,000) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.DYN.1014>（访问日期：2026-12-19）
9. World Bank. *Probability of dying among adolescents ages 15-19 years (per 1,000) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.DYN.1519>（访问日期：2026-12-19）
10. World Bank. *Probability of dying among youth ages 20-24 years (per 1,000) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.DYN.2024>（访问日期：2026-12-19）
