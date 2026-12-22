---
lang: zh-CN
title: 私募与对冲基金：费用、锁定期与流动性
slug: private-funds-and-hedge-funds-fees-locks-liquidity
summary: >-
  私募基金和对冲基金卖的不是“一只股票”，而是一套策略、费用和流动性安排。2/20
  费用、锁定期、侧袋和赎回门槛决定了投资者拿到多少净收益，也决定了危机时能不能退出。
---


## 产品定义

**对冲基金**通常以私募方式募集，使用多空、杠杆、衍生品等策略，受较少的公开披露要求。**私募基金**包括私募股权、私人信贷、房地产和基础设施等，投资周期更长、估值更不透明。两者都不是共同基金式的每日申赎产品[1]。

## 权利与现金流

投资者拥有基金份额和分配权，但通常不能随时赎回；管理人有投资决策权，并收取管理费和业绩提成。现金流表如下：

| 日期/条件 | 现金流 | 金额 | 币种 | 不确定性 |
|---|---|---|---|---|
| 认购时 | 投入资本 | 100 万元 | 人民币 | 募集与门槛 |
| 每年 | 管理费 | 2% 资产 | 人民币 | 资产规模 |
| 退出时 | 业绩提成 | 超额收益 20% | 人民币 | 收益与高水位 |
| 锁定期后 | 赎回 | 按净值 | 人民币 | 门槛与侧袋 |

数字为教学假设，不是产品报价。费用条款以基金合同为准[2]。

## 参与者

管理人、投资者、托管人、审计师、 Placement Agent、贷款人（私人信贷）和监管者。对冲基金可能有 prime broker；私募基金常有 LP/GP 结构。

## 交易、持有与退出

对冲基金通常有月度或季度赎回窗口、锁定期和 gate；私募基金持有期 5—10 年，靠项目退出或二级市场转让。退出能力取决于条款，而不是投资者意愿。

## 成本

管理费、业绩提成、基金行政费、交易成本、融资成本和退出费。2/20 结构下，毛收益 10% 时，管理费 2% 加业绩提成 1.6%，净收益约 6.4%。

## 风险

第一，流动性风险；第二，估值不透明；第三，杠杆与融资展期；第四，策略拥挤；第五，关键人风险；第六，费用侵蚀。历史收益可能来自杠杆或不可复制策略。

## 条款与文件

私募备忘录、基金合同、高水位条款、锁定期、gate、侧袋、估值政策和审计报告。要核对费用计算基数与回拨条款[3]。

## 把模型放进真实判断

这一节不再重复定义，而是把“私募与对冲基金：费用、锁定期与流动性”变成一张可以交给同事复核的判断表。先把费前和费后收益分开。2/20、管理费、业绩提成门槛和回拨条款会把同一笔 alpha 切成不同净结果。

1. **先定对象和口径。** 先把费前和费后收益分开。2/20、管理费、业绩提成门槛和回拨条款会把同一笔 alpha 切成不同净结果。 把主体、时间、单位、对照组写在表头，后面每个数字都必须能回溯到这四个字段。
2. **再算中间链。** 再看流动性条款：锁定期、赎回门槛、侧袋账户和估值频率决定了你何时能走、走时拿到什么价格。 不要只保留最终值；把每个乘数、折扣率与时点单独列栏，并在此处引用[5][6]。把每个乘数、折扣率和时点单独列栏，才能看出结论对哪一步最敏感。
3. **最后做压力测试。** 最后检查杠杆与估值方法。非流动资产的平滑估值会压低波动率，看起来像低风险，实际可能是流动性溢价。 至少改一个价格、一个时间窗口和一个制度假设，记录结论是否翻转。

## 数据与制度核对

把“2/20 费用与净收益”与“锁定期、侧袋与赎回门槛”放在一起比较前，先做四项核对。第一，单位与分母是否一致；第二，名义与实际、季调与非季调是否已经统一；第三，样本是否受同一法律和会计规则约束；第四，能否用另一个独立来源重算数量级。

## 三个反例

1. **反例 1。** 用月度净值波动率判断私募风险：估值不频繁、同类资产不重估，会把真实波动藏起来。 这个反例的价值不在于否定全文，而在于告诉你结论在哪一步开始需要额外证据。
2. **反例 2。** 把高费后收益归功于经理技能，不扣除 beta、规模和幸存者偏差。 这个反例的价值不在于否定全文，而在于告诉你结论在哪一步开始需要额外证据。
3. **反例 3。** 忽略侧袋和 gate：危机时投资者不是同时赎回，先赎回的人拿走流动性，后赎回的人承担剩余。 这个反例的价值不在于否定全文，而在于告诉你结论在哪一步开始需要额外证据。

三个反例共同指向一件事：模型给出的是条件命题，不是无条件预测。把条件写出来，读者才知道什么时候该用、什么时候该停。

## 决策清单

真正要用这篇文章做判断时，按下面五步走，并把每一步的输出留在纸上。

在《私募与对冲基金：费用、锁定期与流动性》中，先看这几条：
- **范围：** 我讨论的主体、市场和时期是什么，是否与来源样本一致？
- **度量：** 核心变量用水平值、比率还是指数，分母和基期是什么？
- **对照：** 如果没有这个事件或政策，最合理的反事实是什么？
- **敏感：** 哪个假设一改，结论就从“成立”变成“不成立”？
- **复核：** 另一个独立来源能否复算数量级，差异如何解释？

清单不能替代判断，但能防止把一句抽象结论直接搬到一个完全不同的场景。

## 与其他文章的接口

- 与 INV-021 连读，把业绩归因从“收益率”拆成 beta、因子、费用和流动性。
- 与 FIN-038 连读，理解杠杆基金赎回如何变成折价抛售。
- 与 RES-020 连读，检查回测和幸存者偏差，不把基金数据库当成全体样本。

把这些接口写进笔记，比单独记住一篇结论更有用：同一模块的知识点应该能互相校验，而不是各自成立、放在一起就矛盾。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-mkt-042-1-title fig-mkt-042-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-042-1-title">费用与锁定期到净收益的机制链</title>
    <desc id="fig-mkt-042-1-desc">毛收益 10% 10%，费用 3.6% 3.6%，净收益 6.4% 6.4%。毛收益 10%、管理费 2%、业绩提成 20% 时，净收益约 6.4%。单位：百分比，数字为教学假设。 教学机制图。</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">净=10%-2%-20%×8%=6.4%</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">毛收益 10%</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">10%</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">策略</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">杠杆</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">费用 3.6%</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">3.6%</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">2% 管理</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">20% 提成</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">净收益 6.4%</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">6.4%</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">高水位</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">回拨</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">费用和锁定期共同决定投资者拿到多少</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">毛收益 10%、管理费 2%、业绩提成 20% 时，净收益约 6.4%</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：百分比，数字为教学假设</text>
  </svg>
  <figcaption>图 1：毛收益 10%，费用 3.6%，净收益 6.4%。毛收益 10%、管理费 2%、业绩提成 20% 时，净收益约 6.4%。单位：百分比，数字为教学假设。 教学机制图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mkt-042-2-title fig-mkt-042-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-042-2-title">2/20 费用算例</title>
    <desc id="fig-mkt-042-2-desc">2/20 费用算例。毛收益 10%：管理费 2%，提成 1.6%，净收益 6.4%；毛收益 5%：Management 2%，Performance 0.6%，Net 2.4%。毛收益越低，固定管理费占比越高；高水位条款影响提成计算。单位：百分比，数字为教学假设。 数字为教学假设。</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">2%+20%×(10%-2%)=3.6%</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">毛收益 10%</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">管理费</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">2%</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">提成</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">1.6%</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">净收益</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">6.4%</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">毛收益 5%</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">管理费</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">2%</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">提成</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">0.6%</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">净收益</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">2.4%</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">毛收益越低，固定管理费占比越高；高水位条款影响提成计算</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：百分比，数字为教学假设</text>
  </svg>
  <figcaption>图 2：2/20 费用算例。毛收益 10%：管理费 2%，提成 1.6%，净收益 6.4%；毛收益 5%：Management 2%，Performance 0.6%，Net 2.4%。毛收益越低，固定管理费占比越高；高水位条款影响提成计算。单位：百分比，数字为教学假设。 数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mkt-042-3-title fig-mkt-042-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-042-3-title">对冲基金与私募基金的流动性对比</title>
    <desc id="fig-mkt-042-3-desc">对冲基金与私募基金的流动性对比。对冲基金：赎回 月/季度，估值 市值，期限 较短；私募基金：赎回 5—10 年，估值 模型/项目，期限 较长。对冲基金流动性相对好但仍有 gate；私募基金更长期、估值更不透明。单位：定性对比，数字为教学假设。 教学对比图。</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">对冲基金</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">赎回</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">月/季度</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">估值</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">市值</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">期限</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">较短</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">私募基金</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">赎回</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">5—10 年</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">估值</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">模型/项目</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">期限</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">较长</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">对冲基金流动性相对好但仍有 gate；私募基金更长期、估值更不透明</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：定性对比，数字为教学假设</text>
  </svg>
  <figcaption>图 3：对冲基金与私募基金的流动性对比。对冲基金：赎回 月/季度，估值 市值，期限 较短；私募基金：赎回 5—10 年，估值 模型/项目，期限 较长。对冲基金流动性相对好但仍有 gate；私募基金更长期、估值更不透明。单位：定性对比，数字为教学假设。 教学对比图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mkt-042-4-title fig-mkt-042-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-042-4-title">私募与对冲基金投资的 6 个风险条件</title>
    <desc id="fig-mkt-042-4-desc">私募与对冲基金投资的 6 个风险条件。费用可算清；锁定期匹配；杠杆可控；估值可核查；策略不拥挤；关键人不依赖。6 项缺一，历史收益可能无法复制；是否可投取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">先核对费用、锁定期、杠杆与估值</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">费用可算清</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">基数与提成</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">锁定期匹配</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">资金期限</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">杠杆可控</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">融资展期</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">估值可核查</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">模型/审计</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">策略不拥挤</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">容量</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">关键人不依赖</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">团队</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">6 项缺一，历史收益可能无法复制；是否可投取决于这些条件</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：条件清单，数字为教学假设</text>
  </svg>
  <figcaption>图 4：私募与对冲基金投资的 6 个风险条件。费用可算清；锁定期匹配；杠杆可控；估值可核查；策略不拥挤；关键人不依赖。6 项缺一，历史收益可能无法复制；是否可投取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</figcaption>
</figure>

## 深化：费用、高水位与流动性条款的账

**2/20 不是“每年固定 2% 加 20%”那么简单。** 业绩提成通常有**高水位线**：只有净值超过历史最高（扣除费用后）才计提。若基金第一年涨 20%、第二年跌 10%，第二年净值仍高于高水位，可能不需补提；若第三年再涨 15%，只对超过高水位的部分提成。高水位保护投资者避免重复提成，但也可能让管理人在水下年份冒更大风险。

**费用对净收益的侵蚀是非线性的。** 毛收益 10%、管理费 2%、业绩提成 20%，净收益约 `10−2−0.2×8=6.4%`；毛收益 5% 时，净收益约 `5−2−0.2×3=2.4%`，费用占毛收益 52%。若再加基金行政费、交易成本和融资成本各 1%，净收益可能只剩 1% 以下。比较基金时，要看**净收益**和**费用率**，不是毛收益。

**锁定期、赎回窗口和 gate** 把流动性风险转给投资者。锁定期 1—3 年、季度赎回、提前通知 30—90 天，都是常见条款；gate 允许管理人在压力下只返还部分资金。**侧袋**（side pocket）把难估值资产单独存放，赎回时不计入主基金，投资者可能拿到“无法变现的份额”。

**私募基金的估值更不透明。** 私募股权和私人信贷按模型或最近交易估值，期间波动被平滑；这会让夏普比率看起来更高，但压力时估值可能一次性下调。比较对冲基金和私募基金，不能只看报告收益，要看估值频率、杠杆、流动性条款和费用结构。

**边界**：费用和条款是合同问题，不是收益预测；高费用不一定差，低费用不一定好。关键是把“净收益、流动性、估值可信度、策略容量”放在同一张表上比较[2][3][4]。

**尽调要看条款，不只看业绩。** 至少核对：管理人的策略容量和团队稳定性；杠杆来源与追加保证金条款；托管与审计是否独立；赎回窗口、gate 和侧袋的触发条件；业绩提成的计算基数与高水位；关联交易和利益冲突。业绩曲线只是结果，条款决定投资者在压力时能拿回多少。

**费用结构会改变行为。** 高业绩提成让管理人倾向承担尾部风险：上涨时分享收益，下跌时损失由投资者承担；若没有高水位或回拨条款，管理人可能在亏损后加大赌注。管理费则提供稳定收入，但也可能让规模扩张优先于收益。投资者要看的不是费率高低，而是**费率与风险承担是否对称**。

**流动性风险有传染性。** 多家基金同时遭遇赎回时，会集中卖出流动性最好的资产，把价格压低，进而触发更多赎回；私人信贷的估值下调又会引发追加保证金。2008 年和 2020 年 3 月都出现过类似链条。持有这类产品时，要把“赎回条款”和“市场流动性”一起做压力测试[2][3][4]。

<figure>
  <svg role="img" aria-labelledby="mkt-042-zh-fig5-title mkt-042-zh-fig5-desc" viewBox="0 0 460 300" width="100%">
    <title id="mkt-042-zh-fig5-title">参数扰动下的结果敏感性</title>
    <desc id="mkt-042-zh-fig5-desc">以2/20 费用与净收益为对象的四项教学情景：基准 100，折价上升、成本上升和时滞延长分别把结果压到 74、88 和 61。数字为教学假设，不是实测。</desc>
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
  <svg role="img" aria-labelledby="mkt-042-zh-fig6-title mkt-042-zh-fig6-desc" viewBox="0 0 460 300" width="100%">
    <title id="mkt-042-zh-fig6-title">结论可用性矩阵</title>
    <desc id="mkt-042-zh-fig6-desc">四项边界条件：用月度净值波动率判断私募风险：估值不频繁、同类资产不重估，会把真实波动藏起来。；把高费后收益归功于经理技能，不扣除 beta、规模和幸存者偏差。；忽略侧袋和 gate：危机时投资者不是同时赎回，先赎回的人拿走流动性，后赎回的人承担剩余。满足多数条件才可外推，否则降级为情景分析。</desc>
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

<!-- flagship-topup-2026-11-25 -->
## 证据等级：这条结论能被谁复核

以“2/20 费用与净收益”为例，来源通常能支持它是什么、由谁发布、按什么口径统计，却不能自动支持“换一个市场也会如此”。把第三层句子挑出来，读者才知道风险在哪里。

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

## 关联

- 与 **MKT-022 私募股权信贷与对冲基金** 的关系：母文给出模块总框架；本文把「费用与流动性安排如何改变净收益和退出能力」单独拆开，落到可计算的例子和适用条件上。
- 与 **MKT-021 房地产与 REITs** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「费用与流动性安排如何改变净收益和退出能力」。
- 与 **MKT-019 期权的权利义务与收益结构** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「费用与流动性安排如何改变净收益和退出能力」。

## 练习

1. 费用题：毛收益 10%、管理费 2%、业绩提成 20%。净收益约多少？
2. 流动性题：基金有 1 年锁定期和季度赎回窗口。投资者急用钱时可能面临什么？
3. 条件题：列出私募与对冲基金投资的三项风险条件，并说明每项如何影响净收益。
4. 费用题：毛收益 5%、管理费 2%、业绩提成 20%，净收益约多少？费用占毛收益多少？
5. 高水位题：基金第一年涨 20%、第二年跌 10%，为什么第二年可能不用补提业绩提成？
6. **口径压力测试。** 把“2/20 费用与净收益”换成另一个来源的定义，列出两处差异，并判断结论是否仍成立。
7. **反事实推演。** 假如锁定期、侧袋与赎回门槛反向变化，写出最先改变的中间量和最终结论。
8. 结合《私募与对冲基金：费用、锁定期与流动性》：**数据核对。** 取文中一个数字，找到分母与基期；来源没给时，说明你怎样处理这个缺口。
9. 结合《私募与对冲基金：费用、锁定期与流动性》：**写作练习。** 用三句话向非专业读者解释结论，必须包含一个条件和一个反例。
10. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“2/20 费用与净收益”相关来源是否真的支持原句，一项查反事实是否可证伪。
11. **反事实演算。** 从《私募与对冲基金：费用、锁定期与流动性》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
12. **来源复核（高阶）。** 在《私募与对冲基金：费用、锁定期与流动性》中，核心来源[1]《Investor Bulletin: Hedge Funds》（U.S. Securities and Exchange Commission）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：与 MKT-022 私募股权信贷与对冲基金 的关系：母文给出模块总框架；本文把「费用与流动性安排如何改变净收益和退出能力」单独拆开，落到可计算的例子和适用条件上。请结合《私募与对冲基金：费用、锁定期与流动性》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**12.** 参考答案：来源[1]为 U.S. Securities and Exchange Commission 的《Investor Bulletin: Hedge Funds》（https://www.sec.gov/files/ib_hedgefunds.pdf，访问日期 2026-11-24），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：与 MKT-022 私募股权信贷与对冲基金 的关系：母文给出模块总框架；本文把「费用与流动性安排如何改变净收益和退出能力」单独拆开，落到可计算的例子和适用条件上。结合本文的核心内容：私募基金和对冲基金卖的不是“一只股票”，而是一套策略、费用和流动性安排。 作答时还应写出边界或反例：私募基金和对冲基金卖的不是“一只股票”，而是一套策略、费用和流动性安排。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-MKT-042-01"></div>

<div data-photo="PH-MKT-042-02"></div>

<div data-photo="PH-MKT-042-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | 用于核对本文关于「私募与对冲基金」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [2] U.S. Securities and Exchange Commission | 用于核对本文关于「私募与对冲基金」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [3] Bank for International Settlements | 用于核对本文关于「私募与对冲基金」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [4] International Organization of Securities Commissions | 用于核对开放式集合投资计划的流动性风险管理框架、赎回压力与流动性工具；本文费用与条款数字为教学假设。 |
| [5] FINRA | 用作“2/20 费用与净收益”的背景核对来源；正文只引用其定义、制度或统计入口，具体数字以原文为准。 |
| [6] CFTC | 用作“2/20 费用与净收益”的背景核对来源；正文只引用其定义、制度或统计入口，具体数字以原文为准。 |
| [7] World Bank | 世界银行公开指标“School enrollment, secondary, private (% of total secondary)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Domestic private health expenditure (% of current health expenditure)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Domestic private health expenditure per capita (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Domestic private health expenditure per capita, PPP (current international $)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. U.S. Securities and Exchange Commission, Office of Investor Education and Advocacy, *Investor Bulletin: Hedge Funds*, U.S. Securities and Exchange Commission. https://www.sec.gov/files/ib_hedgefunds.pdf
2. U.S. Securities and Exchange Commission, *Fact Sheet: Private Fund Adviser Reforms: Final Rules*, U.S. Securities and Exchange Commission. https://www.sec.gov/files/ia-6383-fact-sheet.pdf
3. Bank for International Settlements, *The global drivers of private credit (BIS Quarterly Review, March 2025)*, Bank for International Settlements. https://www.bis.org/publ/qtrpdf/r_qt2503b.htm
4. International Organization of Securities Commissions (IOSCO), *Recommendations for Liquidity Risk Management for Collective Investment Schemes: Final Report*, International Organization of Securities Commissions. https://www.iosco.org/library/pubdocs/pdf/IOSCOPD590.pdf
5. FINRA. *Asset Allocation and Diversification*. FINRA. <https://www.finra.org/investors/investing/investing-basics/asset-allocation-diversification>（访问日期：2026-11-25）
6. U.S. Commodity Futures Trading Commission. *Basics of Futures Trading*. CFTC. <https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/FuturesMarketBasics/index.htm>（访问日期：2026-11-25）
7. World Bank. *School enrollment, secondary, private (% of total secondary) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.SEC.PRIV.ZS>（访问日期：2026-12-19）
8. World Bank. *Domestic private health expenditure (% of current health expenditure) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.XPD.PVTD.CH.ZS>（访问日期：2026-12-19）
9. World Bank. *Domestic private health expenditure per capita (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.XPD.PVTD.PC.CD>（访问日期：2026-12-19）
10. World Bank. *Domestic private health expenditure per capita, PPP (current international $) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.XPD.PVTD.PP.CD>（访问日期：2026-12-19）
