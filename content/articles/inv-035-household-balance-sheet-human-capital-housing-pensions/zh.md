---
lang: zh-CN
title: 家庭资产负债表：人力资本、住房与养老
slug: household-balance-sheet-human-capital-housing-pensions
summary: >-
  家庭不只是“有多少钱”，还有未来工资、住房、养老金和负债。人力资本像一只债券，住房像一只本地资产，养老金像一只长期基金；把它们放在一张表上，才能判断风险是否集中。
---


## 问题

一个家庭有 100 万元金融资产，是否就算“有钱”？如果其中 80 万是自住房、20 万是股票，而未来养老金缺口 30 万，答案并不简单。家庭资产负债表要把未来收入、住房、养老金、负债和流动性放在一起，才能判断风险集中在哪里[1]。

## 输入

需要家庭成员的年龄、收入稳定性、职业、住房价值与按揭、金融资产、养老金权益、预计退休支出、负债利率与期限。数据可以来自账户对账单、养老金计划说明、社保记录和家庭调查[2]。

## 假设

第一，人力资本可以按未来收入的现值估算；第二，住房价值与本地经济相关；第三，养老金权益按计划规则折算；第四，负债按固定或浮动利率分列；第五，家庭目标是跨期消费与安全，而不是单纯收益最大化[3]。

## 步骤

第一步，列资产：金融资产、住房净值、养老金现值、人力资本。第二步，列负债：按揭、消费贷、其他义务。第三步，算净值。第四步，算养老金 funded ratio：\(Assets / PV(Liabilities)\)。第 5 步，检查集中度：住房、股票、人力资本是否同源。第六步，做压力测试：失业、利率上升、房价下跌。

## 结果解读

养老金资产 800、未来支出现值 1000 时，funded ratio 80%，缺口 200。若家庭同时持有高股票比例和同行业工作，人力资本与金融资产可能同向波动。住房占净值 80% 时，家庭对本地房价和利率更敏感。

## 失败条件

第一，收入假设过于乐观；第二，养老金规则变化；第三，住房流动性差；第四，负债利率浮动；第五，家庭结构变化；第六，忽略医疗与长期护理支出。

## 复现

用同一组假设重算净值与 funded ratio，分别报告金融资产、住房、养老金和负债；把收入、房价、利率三个变量做敏感性分析；检查结果是否与家庭实际现金流匹配。

## 延伸判读

家庭资产负债表最容易漏掉的是“未来现金流也是资产”。一个 35 岁家庭有 80 万金融资产、200 万自住房和 30 万按揭，表面净值 250 万；若未来工资现值 600 万、养老金缺口 100 万，真实风险预算就完全不同。工资像长久期债券，但失业和行业下行会让它与股票同向；住房像本地通胀敏感资产，流动性低；养老金像一份带规则风险的长期债权。判断集中度时，应把三者按行业、地区和利率敏感性拆开，再做失业、房价跌两成、利率升两个百分点的联合压力测试，而不是只看账户余额。 上述制度与定义可对照公开资料 [4]；例子中的数字均为教学假设。

## 把模型放进真实判断

这一节不再重复定义，而是把“家庭资产负债表：人力资本、住房与养老”变成一张可以交给同事复核的判断表。先把家庭资产负债表分成三块：人力资本、住房与金融资产、负债与养老金义务。三块的流动性和久期完全不同。

1. **先定对象和口径。** 先把家庭资产负债表分成三块：人力资本、住房与金融资产、负债与养老金义务。三块的流动性和久期完全不同。 把主体、时间、单位、对照组写在表头，后面每个数字都必须能回溯到这四个字段。
2. **再算中间链。** 再测收入冲击：失业、疾病和寿命都会改变人力资本现值，单看当前工资无法反映风险。 不要只保留最终值；把每个乘数、折扣率与时点单独列栏，并在此处引用[5][6]。把每个乘数、折扣率和时点单独列栏，才能看出结论对哪一步最敏感。
3. **最后做压力测试。** 最后做流动性压力测试：把未来 12 个月的必需支出、债务到期和应急现金放在一张表，计算缺口。 至少改一个价格、一个时间窗口和一个制度假设，记录结论是否翻转。

## 数据与制度核对

把“人力资本与收入风险”与“住房、负债与流动性”放在一起比较前，先做四项核对。第一，单位与分母是否一致；第二，名义与实际、季调与非季调是否已经统一；第三，样本是否受同一法律和会计规则约束；第四，能否用另一个独立来源重算数量级。

## 三个反例

1. **反例 1。** 把住房市值当成可随时变现的储蓄：交易成本、贷款约束和地区价格冲击会让账面财富在需要时打折。 这个反例的价值不在于否定全文，而在于告诉你结论在哪一步开始需要额外证据。
2. **反例 2。** 只算养老金账户余额，不算给付承诺和 funded ratio；确定给付型计划的缺口可能不在个人账单上。 这个反例的价值不在于否定全文，而在于告诉你结论在哪一步开始需要额外证据。
3. **反例 3。** 用平均寿命做退休规划，忽略长寿风险、医疗支出尾巴和通胀对固定养老金的侵蚀。 这个反例的价值不在于否定全文，而在于告诉你结论在哪一步开始需要额外证据。

三个反例共同指向一件事：模型给出的是条件命题，不是无条件预测。把条件写出来，读者才知道什么时候该用、什么时候该停。

## 决策清单

真正要用这篇文章做判断时，按下面五步走，并把每一步的输出留在纸上。

在《家庭资产负债表：人力资本、住房与养老》中，先看这几条：
- **范围：** 我讨论的主体、市场和时期是什么，是否与来源样本一致？
- **度量：** 核心变量用水平值、比率还是指数，分母和基期是什么？
- **对照：** 如果没有这个事件或政策，最合理的反事实是什么？
- **敏感：** 哪个假设一改，结论就从“成立”变成“不成立”？
- **复核：** 另一个独立来源能否复算数量级，差异如何解释？

清单不能替代判断，但能防止把一句抽象结论直接搬到一个完全不同的场景。

## 与其他文章的接口

- 与 INV-017 连读，把家庭资产配置与分散化、共同风险放在同一框架。
- 与 ECO-024 连读，理解收入分布和财富分布不是同一张表。
- 与 FIN-042 连读，理解利率变化如何同时打击房贷、养老金贴现和债券组合。

把这些接口写进笔记，比单独记住一篇结论更有用：同一模块的知识点应该能互相校验，而不是各自成立、放在一起就矛盾。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-inv-035-1-title fig-inv-035-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-035-1-title">家庭资产负债表的构成链</title>
    <desc id="fig-inv-035-1-desc">人力资本 工资，住房与金融 净值，养老金 80%。养老金资产 800、支出现值 1000 时 funded ratio 80%，缺口 200。单位：资金单位与百分比，数字为教学假设。 教学机制图。</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">funded ratio=Assets/PV(Liabilities)</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">人力资本</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">工资</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">未来收入</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">现值</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">住房与金融</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">净值</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">本地</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">流动性</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">养老金</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">80%</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">资产 800</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">支出 1000</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">家庭风险常集中在同一因子</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">养老金资产 800、支出现值 1000 时 funded ratio 80%，缺口 200</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：资金单位与百分比，数字为教学假设</text>
  </svg>
  <figcaption>图 1：人力资本 工资，住房与金融 净值，养老金 80%。养老金资产 800、支出现值 1000 时 funded ratio 80%，缺口 200。单位：资金单位与百分比，数字为教学假设。 教学机制图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-035-2-title fig-inv-035-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-035-2-title">养老金缺口算例</title>
    <desc id="fig-inv-035-2-desc">养老金缺口算例。资产：现值 800，比率 80%，缺口 200；负债：PV 1000，Ratio 100%，Gap 0。资产 800、负债现值 1000，缺口 200；提高储蓄或延迟退休可缩小缺口。单位：资金单位与百分比，数字为教学假设。 数字为教学假设。</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">800/1000=80%；缺口 200</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">资产</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">现值</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">800</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">比率</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">80%</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">缺口</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">200</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">负债</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">现值</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">1000</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">比率</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">100%</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">缺口</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">0</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">资产 800、负债现值 1000，缺口 200；提高储蓄或延迟退休可缩小缺口</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：资金单位与百分比，数字为教学假设</text>
  </svg>
  <figcaption>图 2：养老金缺口算例。资产：现值 800，比率 80%，缺口 200；负债：PV 1000，Ratio 100%，Gap 0。资产 800、负债现值 1000，缺口 200；提高储蓄或延迟退休可缩小缺口。单位：资金单位与百分比，数字为教学假设。 数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-035-3-title fig-inv-035-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-035-3-title">人力资本与金融资产的对比</title>
    <desc id="fig-inv-035-3-desc">人力资本与金融资产的对比。人力资本：流动性 低，风险 职业/健康，期限 长期；金融资产：流动性 高，风险 市场，期限 可调整。人力资本流动性低、与职业风险绑定；金融资产可分散但受市场波动。单位：定性对比，数字为教学假设。 教学对比图。</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">人力资本</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">流动性</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">低</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">风险</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">职业/健康</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">期限</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">长期</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">金融资产</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">流动性</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">高</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">风险</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">市场</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">期限</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">可调整</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">人力资本流动性低、与职业风险绑定；金融资产可分散但受市场波动</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：定性对比，数字为教学假设</text>
  </svg>
  <figcaption>图 3：人力资本与金融资产的对比。人力资本：流动性 低，风险 职业/健康，期限 长期；金融资产：流动性 高，风险 市场，期限 可调整。人力资本流动性低、与职业风险绑定；金融资产可分散但受市场波动。单位：定性对比，数字为教学假设。 教学对比图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-035-4-title fig-inv-035-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-035-4-title">家庭资产配置适用的 6 个条件</title>
    <desc id="fig-inv-035-4-desc">家庭资产配置适用的 6 个条件。收入假设稳健；负债可承受；期限匹配；流动性缓冲；集中度可控；保障齐全。6 项缺一，家庭配置可能只看收益忽略安全；是否适用取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">先核对收入、负债、期限与流动性</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">收入假设稳健</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">失业/降薪</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">负债可承受</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">利率上升</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">期限匹配</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">退休/教育</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">流动性缓冲</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">应急金</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">集中度可控</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">住房/行业</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">保障齐全</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">医疗/长期护理</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">6 项缺一，家庭配置可能只看收益忽略安全；是否适用取决于这些条件</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：条件清单，数字为教学假设</text>
  </svg>
  <figcaption>图 4：家庭资产配置适用的 6 个条件。收入假设稳健；负债可承受；期限匹配；流动性缓冲；集中度可控；保障齐全。6 项缺一，家庭配置可能只看收益忽略安全；是否适用取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</figcaption>
</figure>

## 判读清单

家庭资产负债表还要看“谁承担风险”：夫妻收入相关性、住房所在地产业、养老金规则和父母赡养义务都会改变真实风险。把资产按可控性分层：可调整的金融资产、难变现的自住房、不可交易的养老金权益；再按失业、疾病和长期护理三种冲击做压力测试，比单纯算净值更接近决策。

<figure>
  <svg role="img" aria-labelledby="inv-035-zh-fig5-title inv-035-zh-fig5-desc" viewBox="0 0 460 300" width="100%">
    <title id="inv-035-zh-fig5-title">参数扰动下的结果敏感性</title>
    <desc id="inv-035-zh-fig5-desc">以人力资本与收入风险为对象的四项教学情景：基准 100，折价上升、成本上升和时滞延长分别把结果压到 74、88 和 61。数字为教学假设，不是实测。</desc>
    <rect x="14" y="10" width="432" height="30" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="11.5" font-weight="650" fill="var(--text)">同一个模型，四个假设</text>
    <line x1="40" y1="236" x2="430" y2="236" stroke="var(--border)"></line>
    <rect x="54" y="94" width="58" height="142" fill="var(--accent)" opacity="0.55"></rect>
    <text x="83" y="86" text-anchor="middle" font-size="10" fill="var(--text)">100</text>
    <text x="83" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">基准</text>
    <rect x="152" y="131" width="58" height="105" fill="var(--accent)" opacity="0.65"></rect>
    <text x="181" y="123" text-anchor="middle" font-size="10" fill="var(--text)">74</text>
    <text x="181" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">折价 +10%</text>
    <rect x="250" y="111" width="58" height="125" fill="var(--accent)" opacity="0.75"></rect>
    <text x="279" y="103" text-anchor="middle" font-size="10" fill="var(--text)">88</text>
    <text x="279" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">成本 +10%</text>
    <rect x="348" y="150" width="58" height="86" fill="var(--accent)" opacity="0.8500000000000001"></rect>
    <text x="377" y="142" text-anchor="middle" font-size="10" fill="var(--text)">61</text>
    <text x="377" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">时滞 +2 季</text>
  </svg>
  <figcaption>图 5：参数扰动下的结果敏感性。 四项情景使用同一教学模型；柱高只说明方向和量级，不是统计估计。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-035-zh-fig6-title inv-035-zh-fig6-desc" viewBox="0 0 460 300" width="100%">
    <title id="inv-035-zh-fig6-title">结论可用性矩阵</title>
    <desc id="inv-035-zh-fig6-desc">四项边界条件：把住房市值当成可随时变现的储蓄：交易成本、贷款约束和地区价格冲击会让账面财富在需要时打折。；只算养老金账户余额，不算给付承诺和 funded ratio；确定给付型计划的缺口可能不在个人账单上。；用平均寿命做退休规划，忽略长寿风险、医疗支出尾巴和通胀对固定养老金的侵蚀。满足多数条件才可外推，否则降级为情景分析。</desc>
    <text x="230" y="40" text-anchor="middle" font-size="11.5" font-weight="650" fill="var(--text)">先过边界，再谈结论</text>
    <rect x="24" y="66" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="86" font-size="10.5" font-weight="700" fill="var(--accent)">条件大多成立</text>
    <foreignObject x="34" y="94" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">可以外推，但记录版本</div></foreignObject>
    <rect x="238" y="66" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="248" y="86" font-size="10.5" font-weight="700" fill="var(--accent)">缺一项关键条件</text>
    <foreignObject x="248" y="94" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">降级为情景分析</div></foreignObject>
    <rect x="24" y="172" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="192" font-size="10.5" font-weight="700" fill="var(--accent)">口径不一致</text>
    <foreignObject x="34" y="200" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">先重算，不比较</div></foreignObject>
    <rect x="238" y="172" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="248" y="192" font-size="10.5" font-weight="700" fill="var(--accent)">机制方向相反</text>
    <foreignObject x="248" y="200" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">结论不可用</div></foreignObject>
  </svg>
  <figcaption>图 6：结论可用性矩阵。 矩阵是判断工具，不是概率估计；任一格落入右侧或下侧，都应先回到数据核对。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-inv-035-dependency-ratio-7-zh-t wbf-inv-035-dependency-ratio-7-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-inv-035-dependency-ratio-7-zh-t">总抚养比：五国（1960—2025）</title>
<desc id="wbf-inv-035-dependency-ratio-7-zh-d">世界银行总抚养比（非劳动年龄人口占劳动年龄人口比重），1960—2025 年五国完整年度序列，共 66 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,67.5 47.8,72.7 53.7,73.2 59.5,66.9 65.4,60.8 71.2,58.3 77.1,57.8 82.9,60.5 88.8,62.9 94.6,63.7 100.5,65.2 106.3,66.4 112.2,68.9 118.0,71.2 123.8,70.4 129.7,68.7 135.5,67.5 141.4,71.9 147.2,84.5 153.1,97.4 158.9,107.6 164.8,116.7 170.6,123.5 176.5,131.3 182.3,140.3 188.2,148.1 194.0,154.3 199.8,158.5 205.7,161.8 211.5,164.0 217.4,164.3 223.2,164.6 229.1,165.6 234.9,166.4 240.8,167.7 246.6,169.5 252.5,171.9 258.3,175.3 264.2,178.4 270.0,181.1 275.8,184.3 281.7,188.3 287.5,193.3 293.4,198.4 299.2,203.2 305.1,208.3 310.9,211.9 316.8,213.7 322.6,214.7 328.5,215.3 334.3,215.3 340.2,214.9 346.0,213.7 351.8,211.8 357.7,209.6 363.5,207.0 369.4,204.1 375.2,200.4 381.1,196.8 386.9,193.8 392.8,191.4 398.6,190.0 404.5,189.1 410.3,189.1 416.2,190.8 422.0,193.4"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,111.5 47.8,109.2 53.7,109.5 59.5,110.7 65.4,111.7 71.2,112.8 77.1,114.8 82.9,117.9 88.8,121.5 94.6,125.3 100.5,128.8 106.3,132.8 112.2,137.8 118.0,143.3 123.8,148.7 129.7,153.7 135.5,158.3 141.4,162.3 147.2,165.5 153.1,168.0 158.9,169.6 164.8,170.5 170.6,170.9 176.5,171.0 182.3,171.1 188.2,171.5 194.0,171.7 199.8,171.1 205.7,169.7 211.5,168.0 217.4,166.4 223.2,164.9 229.1,163.7 234.9,163.2 240.8,163.2 246.6,163.8 252.5,164.9 258.3,166.2 264.2,167.7 270.0,169.2 275.8,170.6 281.7,172.0 287.5,173.3 293.4,174.6 299.2,176.0 305.1,177.4 310.9,178.4 316.8,178.5 322.6,178.0 328.5,177.4 334.3,176.8 340.2,175.9 346.0,174.2 351.8,172.5 357.7,170.9 363.5,169.4 369.4,168.0 375.2,166.4 381.1,164.8 386.9,163.2 392.8,161.7 398.6,160.4 404.5,158.9 410.3,157.1 416.2,155.2 422.0,153.2"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,152.5 47.8,157.4 53.7,165.8 59.5,174.2 65.4,180.9 71.2,185.4 77.1,189.5 82.9,192.2 88.8,193.1 94.6,193.4 100.5,193.4 106.3,192.4 112.2,189.9 118.0,187.2 123.8,184.8 129.7,182.8 135.5,180.9 141.4,179.3 147.2,178.0 153.1,177.2 158.9,177.2 164.8,176.5 170.6,176.4 176.5,177.9 182.3,179.2 188.2,180.8 194.0,183.4 199.8,186.4 205.7,189.5 211.5,192.4 217.4,194.4 223.2,195.4 229.1,195.6 234.9,195.4 240.8,194.7 246.6,193.5 252.5,191.9 258.3,189.7 264.2,187.5 270.0,185.1 275.8,182.3 281.7,179.1 287.5,175.8 293.4,173.0 299.2,169.7 305.1,165.1 310.9,160.2 316.8,155.4 322.6,150.7 328.5,147.0 334.3,144.8 340.2,140.7 346.0,133.9 351.8,126.7 357.7,120.2 363.5,114.7 369.4,110.2 375.2,106.7 381.1,104.2 386.9,102.6 392.8,101.2 398.6,99.9 404.5,100.0 410.3,100.5 416.2,100.4 422.0,100.2"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,175.2 47.8,170.3 53.7,165.9 59.5,162.0 65.4,158.0 71.2,154.7 77.1,151.4 82.9,147.3 88.8,144.1 94.6,142.8 100.5,141.8 106.3,140.9 112.2,141.3 118.0,142.7 123.8,144.3 129.7,146.2 135.5,149.0 141.4,152.2 147.2,155.7 153.1,159.9 158.9,165.0 164.8,171.4 170.6,178.3 176.5,184.8 182.3,189.7 188.2,191.8 194.0,192.3 199.8,192.2 205.7,191.5 211.5,190.3 217.4,188.8 223.2,187.3 229.1,186.5 234.9,185.6 240.8,184.4 246.6,183.6 252.5,183.3 258.3,183.0 264.2,182.8 270.0,181.9 275.8,180.1 281.7,178.4 287.5,177.0 293.4,175.4 299.2,173.2 305.1,170.6 310.9,167.8 316.8,165.6 322.6,164.4 328.5,163.2 334.3,163.3 340.2,164.6 346.0,165.2 351.8,165.1 357.7,164.3 363.5,163.3 369.4,161.7 375.2,159.3 381.1,157.2 386.9,154.9 392.8,152.2 398.6,148.9 404.5,145.7 410.3,142.8 416.2,139.3 422.0,135.0"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,72.2 47.8,68.5 53.7,64.6 59.5,60.6 65.4,57.9 71.2,56.9 77.1,56.7 82.9,57.1 88.8,57.7 94.6,58.1 100.5,59.3 106.3,60.4 112.2,61.3 118.0,62.4 123.8,63.5 129.7,65.1 135.5,66.8 141.4,68.6 147.2,70.4 153.1,72.1 158.9,73.7 164.8,74.8 170.6,75.8 176.5,76.9 182.3,78.0 188.2,78.9 194.0,79.9 199.8,81.1 205.7,82.5 211.5,84.2 217.4,86.1 223.2,88.1 229.1,90.2 234.9,92.4 240.8,94.6 246.6,97.2 252.5,100.1 258.3,103.1 264.2,106.3 270.0,109.5 275.8,112.8 281.7,116.1 287.5,119.2 293.4,122.4 299.2,125.7 305.1,129.1 310.9,132.6 316.8,136.2 322.6,139.6 328.5,143.0 334.3,146.4 340.2,149.8 346.0,153.0 351.8,156.3 357.7,159.4 363.5,162.3 369.4,165.2 375.2,168.0 381.1,170.6 386.9,172.9 392.8,175.2 398.6,177.6 404.5,179.6 410.3,181.2 416.2,182.7 422.0,184.2"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">86.3 % 劳动年龄人口</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">33.6 % 劳动年龄人口</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1960</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 7：总抚养比：五国（1960—2025）。单位：% 劳动年龄人口；样本：1960—2025 年5国完整年度序列，共 66 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（SP.POP.DPND），见来源[12]；可复算数据表：docs/data-verification/wb-inv-035-dependency-ratio.csv。</figcaption>
</figure>

<!-- flagship-topup-2026-11-25 -->
## 证据等级：这条结论能被谁复核

以“人力资本与收入风险”为例，来源通常能支持它是什么、由谁发布、按什么口径统计，却不能自动支持“换一个市场也会如此”。把第三层句子挑出来，读者才知道风险在哪里。

复核时至少找一个人独立走一遍第二层：给他原始数字和假设，看他能否得到同一个数量级。走不通，不是他不专业，而是文章缺了一步。

<!-- flagship-topup-2026-11-25 -->
## 时间线与主体：一条可追溯链

任何机制都要落到具体时间。先写事件发生的顺序：哪个数据先发布，哪个价格先动，哪个机构先反应。顺序错了，因果叙事就会把结果当成原因。

再写主体：谁承担损失，谁获得收益，谁有权力改变规则。把“市场”“投资者”“监管”这些集合名词拆成可识别的机构与账户，才能判断激励。

最后写信息时点：决策者当天知道什么，什么时候知道。事后看很清楚的联系，在当时可能根本不可见。文章若跳过这一步，很容易把“事后解释”写成“当时必然”。

<!-- flagship-topup-2026-11-25 -->
## 数量级与单位：先排除算错

<!-- flagship-topup-2026-11-25 -->
## 把结论压缩成三行

第一行写结论：一句话，包含主体、方向和条件。第二行写条件：哪个假设成立时结论才成立。第三行写反证：什么数据出现时应该放弃这个结论。

这也是本站的写法：先给可核对的事实，再给有条件判断，最后把不知道的部分留在桌面上，而不是用更长的解释盖住。

<!-- flagship-topup-2026-11-25 -->
## 关联

- 继续读：退休提取与收益顺序风险：从积累到支出的转换（INV-088）。
- 与 **INV-024 家庭财富与退休投资规划** 的关系：母文给出模块总框架；本文把「人力资本、住房与养老金如何共同决定家庭风险」单独拆开，落到可计算的例子和适用条件上。
- 与 **INV-023 行为偏差与投资日志** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「人力资本、住房与养老金如何共同决定家庭风险」。
- 与 **INV-034 行为偏差与投资纪律：知道不等于做到** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「人力资本、住房与养老金如何共同决定家庭风险」。

## 练习

1. 缺口题：养老金资产 800、未来支出现值 1000。funded ratio 是多少？缺口多少？
2. 集中题：家庭 80% 净值在自住房、工作也在本地房地产行业。风险在哪里？
3. 条件题：列出家庭资产配置失效的三项条件，并说明每项如何影响结论。
4. 用本文的框架说明「人力资本与收入风险」与「住房、负债与流动性」之间的因果链，并给出一个可观察指标。
5. 结合《家庭资产负债表：人力资本、住房与养老》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. 结合《家庭资产负债表：人力资本、住房与养老》：列出至少三项适用边界，并说明其中哪一项最容易被忽略。
7. 结合《家庭资产负债表：人力资本、住房与养老》：构造一个反例，使本文的结论不成立；写清反例需要的条件。
8. 结合《家庭资产负债表：人力资本、住房与养老》：如果只能保留一项检查，你会保留哪一项？说明它如何防止最严重的误判。
9. **口径压力测试。** 把“人力资本与收入风险”换成另一个来源的定义，列出两处差异，并判断结论是否仍成立。
10. **反事实推演。** 假如住房、负债与流动性反向变化，写出最先改变的中间量和最终结论。
11. 结合《家庭资产负债表：人力资本、住房与养老》：**数据核对。** 取文中一个数字，找到分母与基期；来源没给时，说明你怎样处理这个缺口。
12. 结合《家庭资产负债表：人力资本、住房与养老》：**写作练习。** 用三句话向非专业读者解释结论，必须包含一个条件和一个反例。
13. **概念迁移。** 把《家庭资产负债表：人力资本、住房与养老》中“人力资本与收入风险”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
14. **回源核对。** 回到来源[1]《Planning for retirement》，找出正文关于“人力资本与收入风险”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《家庭资产负债表：人力资本、住房与养老》中哪一个结论需要重写。
15. **来源复核（高阶）。** 在《家庭资产负债表：人力资本、住房与养老》中，核心来源[1]《Planning for retirement》（Consumer Financial Protection Bureau）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
16. **跨文综合（高阶）。** 本文「关联」指出：与 INV-024 家庭财富与退休投资规划 的关系：母文给出模块总框架；本文把「人力资本、住房与养老金如何共同决定家庭风险」单独拆开，落到可计算的例子和适用条件上。请结合《家庭资产负债表：人力资本、住房与养老》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**15.** 参考答案：来源[1]为 Consumer Financial Protection Bureau 的《Planning for retirement》（https://www.consumerfinance.gov/consumer-tools/retirement/，访问日期 2026-11-24），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**16.** 参考答案：与 INV-024 家庭财富与退休投资规划 的关系：母文给出模块总框架；本文把「人力资本、住房与养老金如何共同决定家庭风险」单独拆开，落到可计算的例子和适用条件上。结合本文的核心内容：家庭不只是“有多少钱”，还有未来工资、住房、养老金和负债。 作答时还应写出边界或反例：家庭不只是“有多少钱”，还有未来工资、住房、养老金和负债。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-035-01"></div>

<div data-photo="PH-INV-035-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Consumer Financial Protection Bureau | 用于核对本文关于「家庭资产负债表」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [2] U.S. Securities and Exchange Commission | 用于核对本文关于「家庭资产负债表」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [3] Board of Governors of the Federal Reserve System | 用于核对本文关于「家庭资产负债表」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [4] OpenStax | 用于核对本文关于「人力资本与收入风险」与「住房、负债与流动性」的公开定义或制度背景；正文数字仍为教学假设。 |
| [5] FINRA | 用作“人力资本与收入风险”的背景核对来源；正文只引用其定义、制度或统计入口，具体数字以原文为准。 |
| [6] SEC | 用作“人力资本与收入风险”的背景核对来源；正文只引用其定义、制度或统计入口，具体数字以原文为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Firms using banks to finance working capital (% of firms)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Persons aged 30 to 44 years with adequate housing (% of persons aged 30 to 44 years with disability i.e. at least a lot of functional difficulty)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Persons aged 45 to 64 years with adequate housing (% of persons aged 45 to 64 years with disability i.e. at least a lot of functional difficulty)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Persons aged 65 or older with adequate housing (% of persons aged 65 or older with disability i.e. at least a lot of functional difficulty)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Persons with adequate housing (% of persons with disability i.e. at least a lot of functional difficulty)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] 世界银行 | 用于展示五国劳动年龄人口承担的抚养负担；抚养比是人口结构指标，家庭实际资产负债表还取决于资产、负债与代际转移安排。 |

## 来源

1. Consumer Financial Protection Bureau, *Planning for retirement*, Consumer Financial Protection Bureau. https://www.consumerfinance.gov/consumer-tools/retirement/
2. U.S. Securities and Exchange Commission, *Beginners' Guide to Asset Allocation, Diversification, and Rebalancing*, U.S. Securities and Exchange Commission. https://www.sec.gov/about/reports-publications/investorpubsassetallocationhtm
3. Board of Governors of the Federal Reserve System, *Survey of Consumer Finances (SCF)*, Board of Governors of the Federal Reserve System. https://www.federalreserve.gov/econres/scfindex.htm
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. FINRA. *For Investors*. FINRA. <https://www.finra.org/investors>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *Firms using banks to finance working capital (% of firms) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.BKWC.ZS>（访问日期：2026-12-19）
8. World Bank. *Persons aged 30 to 44 years with adequate housing (% of persons aged 30 to 44 years with disability i.e. at least a lot of functional difficulty) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ad_hsng_al_alot_dfcl_3044>（访问日期：2026-12-19）
9. World Bank. *Persons aged 45 to 64 years with adequate housing (% of persons aged 45 to 64 years with disability i.e. at least a lot of functional difficulty) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ad_hsng_al_alot_dfcl_4564>（访问日期：2026-12-19）
10. World Bank. *Persons aged 65 or older with adequate housing (% of persons aged 65 or older with disability i.e. at least a lot of functional difficulty) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ad_hsng_al_alot_dfcl_65up>（访问日期：2026-12-19）
11. World Bank. *Persons with adequate housing (% of persons with disability i.e. at least a lot of functional difficulty) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ad_hsng_al_alot_dfcl_all>（访问日期：2026-12-19）
12. World Bank. *World Bank Open Data indicator SP.POP.DPND: Age dependency ratio (% of working-age population)*. World Bank. <https://data.worldbank.org/indicator/SP.POP.DPND>（访问日期：2026-12-21）
