---
lang: zh-CN
title: 对冲与压力：保护的成本
slug: hedging-and-stress-testing-cost-of-protection
summary: 对冲不是消除风险，而是把风险换成另一种形状：期货对冲锁住价格但放弃上行，期权保护付出权利金但保留部分上行。压力测试则回答“极端情景下，保护是否还起作用”。
---

## 问题

对冲要解决的不是“有没有风险”，而是“愿意保留哪一种风险”。一家航空公司想锁定燃油成本，可以用期货；一家出口企业想锁定汇率，可以用远期；一个组合想保留上涨、限制下跌，可以买保护性看跌期权。每种工具都把风险换了一个形状，也带来基差、权利金或流动性成本[1]。

## 输入

需要对冲的敞口、 beta 或敏感性、合约规模与保证金、基差或权利金、相关性、流动性、压力情景下的价格冲击。还要知道对冲期限与现金流时点；期限错配会让“完全对冲”在展期时露出缺口[2]。

## 假设

第一，对冲工具与敞口的相关性稳定；第二，基差或权利金可观测；第三，保证金与流动性充足；第四，压力情景覆盖极端但可行的价格跳变；第五，对冲会计与税务处理不改变经济效果[3]。

## 步骤

第一步，测敞口：现货价值 \(V\)、beta \(\beta\)。第二步，算对冲比率：\(h = \beta V / F\)，其中 \(F\) 是每张合约的名义价值。第三步，选工具：期货、远期、期权或自然对冲。第四步，算成本：基差、权利金、保证金和展期。第 5 步，做压力测试：价格跳变、相关性上升、流动性消失。第六步，监控残留风险与基差变化。

## 结果解读

组合价值 100、beta 1.2、每张期货名义 100 时，\(h = 1.2\) 张，卖 1.2 张期货可把市场敞口降到接近 0。若买保护性看跌期权，行权价 90、权利金 3，最大下行约 13%（10% 价格下跌加 3% 权利金），但保留上行减去权利金。对冲不是免费保险。

## 失败条件

第一，相关性与假设不符；第二，基差在展期时不利；第三，期权权利金吃掉收益；第四，保证金追加导致被迫平仓；第五，压力情景遗漏流动性断层；第六，对冲工具本身出现信用或结算风险。

## 复现

用历史价格与敞口计算对冲前后收益分布，分别报告基差、权利金与保证金成本；把压力情景设为价格跳变、波动率上升和相关性反转三组；检查对冲比率在不同窗口是否稳定。

## 延伸判读

对冲的成本要分三层看：基差、权利金和保证金。期货锁定价格，但基差会随运输、库存和交割月变化；期权付出权利金，换来不对称保护，时间价值会随波动率下降而损耗；保证金在压力情景下可能突然上升，迫使提前平仓。一个组合 beta 1.2、现货 100、每张期货 100，卖 1.2 张能把 beta 降到接近零，但残留的基差和相关性问题仍在。压力测试要同时改价格、相关性和流动性，而不是只测价格跌 10%。 上述制度与定义可对照公开资料 [4]；例子中的数字均为教学假设。


## 图表

<figure>
  <svg role="img" aria-labelledby="fig-inv-032-1-title fig-inv-032-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-032-1-title">对冲比率到残留风险的机制链</title>
    <desc id="fig-inv-032-1-desc">敞口 100 100，期货 1.2 张 1.2，残留风险 基差。beta 1.2、组合 100、每张期货 100 时卖 1.2 张；残留基差与相关性风险。单位：资金单位与张数，数字为教学假设。 教学机制图。</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">h=βV/F；1.2×100/100=1.2</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">敞口 100</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">100</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">现货</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">beta 1.2</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">期货 1.2 张</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">1.2</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">名义 100</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">卖出</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">残留风险</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">基差</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">展期</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">相关性</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">对冲把价格风险换成基差与展期风险</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">beta 1.2、组合 100、每张期货 100 时卖 1.2 张；残留基差与相关性风险</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：资金单位与张数，数字为教学假设</text>
  </svg>
  <figcaption>图 1：敞口 100，期货 1.2 张，残留风险 基差。beta 1.2、组合 100、每张期货 100 时卖 1.2 张；残留基差与相关性风险。单位：资金单位与张数，数字为教学假设。 教学机制图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-032-2-title fig-inv-032-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-032-2-title">期货与期权保护算例</title>
    <desc id="fig-inv-032-2-desc">期货与期权保护算例。期货对冲：成本 基差，下行 锁定，上行 放弃；保护性看跌：Cost 权利金 3，Downside -13%，Upside 保留减 3。期货锁住价格但放弃上行；期权付出权利金，保留部分上行。单位：百分比，数字为教学假设。 数字为教学假设。</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">期货锁价；期权 90/3</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">期货对冲</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">成本</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">基差</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">下行</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">锁定</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">上行</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">放弃</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">保护性看跌</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">成本</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">权利金 3</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">下行</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">-13%</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">上行</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">保留减 3</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">期货锁住价格但放弃上行；期权付出权利金，保留部分上行</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：百分比，数字为教学假设</text>
  </svg>
  <figcaption>图 2：期货与期权保护算例。期货对冲：成本 基差，下行 锁定，上行 放弃；保护性看跌：Cost 权利金 3，Downside -13%，Upside 保留减 3。期货锁住价格但放弃上行；期权付出权利金，保留部分上行。单位：百分比，数字为教学假设。 数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-032-3-title fig-inv-032-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-032-3-title">期货与期权的保护形状对比</title>
    <desc id="fig-inv-032-3-desc">期货与期权的保护形状对比。期货：对称性 对称，成本 基差/保证金，流动性 较高；期权：对称性 不对称，成本 权利金，流动性 较低。期货收益对称，期权收益不对称；选择取决于想保留哪种风险。单位：定性对比，数字为教学假设。 教学对比图。</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">期货</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">对称性</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">对称</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">成本</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">基差/保证金</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">流动性</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">较高</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">期权</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">对称性</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">不对称</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">成本</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">权利金</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">流动性</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">较低</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">期货收益对称，期权收益不对称；选择取决于想保留哪种风险</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：定性对比，数字为教学假设</text>
  </svg>
  <figcaption>图 3：期货与期权的保护形状对比。期货：对称性 对称，成本 基差/保证金，流动性 较高；期权：对称性 不对称，成本 权利金，流动性 较低。期货收益对称，期权收益不对称；选择取决于想保留哪种风险。单位：定性对比，数字为教学假设。 教学对比图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-032-4-title fig-inv-032-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-032-4-title">压力测试适用的 6 个条件</title>
    <desc id="fig-inv-032-4-desc">压力测试适用的 6 个条件。情景可行；相关性反转；流动性断层；保证金充足；期限匹配；工具信用。6 项缺一，压力测试可能只测到历史情景；保护是否有效取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">先核对情景、相关性与流动性</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">情景可行</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">极端但可能</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">相关性反转</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">同跌</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">流动性断层</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">买卖价差</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">保证金充足</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">追加能力</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">期限匹配</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">展期缺口</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">工具信用</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">结算风险</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">6 项缺一，压力测试可能只测到历史情景；保护是否有效取决于这些条件</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：条件清单，数字为教学假设</text>
  </svg>
  <figcaption>图 4：压力测试适用的 6 个条件。情景可行；相关性反转；流动性断层；保证金充足；期限匹配；工具信用。6 项缺一，压力测试可能只测到历史情景；保护是否有效取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</figcaption>
</figure>

## 判读清单

对冲还要看“会计与经济”的差异：期货盈亏可能计入当期损益，而现货价值变动不一定同步确认，报表利润会波动。经济上对冲有效，不代表会计上平滑；设计对冲时应同时考虑现金流、报表和税务影响，不能只看 beta。


### 决策单：期货对冲与基差、期权保护与权利金、压力情景与残留风险 怎么放进同一张表

这张组合单先写约束，不写观点。读《对冲与压力：保护的成本》时先问：组合的负债、期限、税基和可交易范围是什么？“期货对冲与基差”和“期权保护与权利金”在哪个账户、哪一段期限里比较？这是方法文，先把输入、步骤和失败条件写全。

先写期货对冲与基差的口径：总收益还是价格收益、税前还是税后、本币还是外币？“把相关关系当成因果关系”多半是把不同账户、不同期限的收益放在一张表上；先统一币种、费用和再平衡频率，再谈优劣。

接着写期权保护与权利金与压力情景与残留风险的关系：风险预算、相关性、流动性和交易成本各改变多少，最后落到组合的哪一项？若某一环只是假设，就在表里标出来，不要把它写成已实现的事实。

INV-032｜然后把正文组合算例放回同一张表：先抄下币种、费用、再平衡频率和原始数值，按同一口径复算一次，再改一个参数看结果是否翻转。若结果只在某个假设下成立，就把这个假设写在表头；换了假设就翻转的结论，只能作为情景，不能作为配置依据。

INV-032｜最后写反证：若相关性上升、流动性变差、税后收益被费用吃掉，期货对冲与基差的优势是否还在？把翻转条件写进组合单，才知道什么时候应该减仓、换仓或什么都不做。

INV-032｜再把负债和期限放进来。长期负债配短久期资产、浮动负债配固定收益，都会让“平均收益”在某个时点失效；组合单要写现金流到期表，不能只写预期收益和波动率。

INV-032｜如果只能保留一行，就保留压力情景与残留风险的再平衡规则：什么信号触发、多久检查一次、交易成本上限是多少。其余解释可以压缩，这一行不能省；它决定这套配置能不能被持续执行。

INV-032｜这张单子不是一次性作业。每读到一个新数字，就回到“期货对冲与基差”或“压力情景与残留风险”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

INV-032｜存档时把《对冲与压力：保护的成本》的“期货对冲与基差”与“压力情景与残留风险”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

INV-032｜来源怎么用：完整出处见文末来源。这条来自Julie Dahlquist; Rainford Knight，只支撑方法或口径，不构成投资建议。引用时把作者、标题、年份和访问日期写全，别把历史示例当成未来收益。

## 边界算例：β=1.2 与 β=0.8，对冲比率差 0.4

设现货 1,000 万元、期货每张名义 100 万元；β=1.2 时 h=1.2×1,000÷100=12 张，β=0.8 时 8 张。若价格跌 20%，12 张期货空头盈利 240 万元，现货损失 200 万元，净盈利 40 万元；8 张只盈利 160 万元，净亏 40 万元。若基差走弱 1%，期货少赚 10 万元，12 张的净盈利降到 30 万元。

反转条件是“相关性上升或流动性消失”：压力情景下期货与现货可能不同步，β 估计失效；期权保护保留上行，但权利金 5% 会拖累收益。边界在于，对冲比率是估计值，不是保证；期货锁价、期权保险、自然对冲的成本和残留风险不同。

以上数字均为教学假设，不是对冲方案。

## 关联

- 继续读：组合压力测试：流动性、利率、信用与汇率联动（INV-090）。
- 与 **INV-020 对冲的目的与代价** 的关系：母文给出模块总框架；本文把「保护的成本、对冲比率与极端情景下的残留风险」单独拆开，落到可计算的例子和适用条件上。
- 与 **INV-021 绩效评价与归因** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「保护的成本、对冲比率与极端情景下的残留风险」。
- 与 **INV-031 策略的收益来源：beta、因子与容量** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「保护的成本、对冲比率与极端情景下的残留风险」。
- 背景资料：[5] BIS，只用于核对概念来源与制度口径，不替代正文数字。
- 背景入口：[6][7] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. 对冲题：组合 100、beta 1.2、每张期货名义 100。需要卖多少张？若 beta 降到 0.8 呢？
2. 成本题：保护性看跌期权权利金 3、行权价 90。最大下行是多少？上行如何变化？
3. 条件题：列出压力测试失效的三项条件，并说明每项如何改变保护效果。
4. 用本文的框架说明「期货对冲与基差」与「期权保护与权利金」之间的因果链，并给出一个可观察指标。
5. 结合《对冲与压力：保护的成本》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. 结合《对冲与压力：保护的成本》：列出至少三项适用边界，并说明其中哪一项最容易被忽略。
7. 结合《对冲与压力：保护的成本》：构造一个反例，使本文的结论不成立；写清反例需要的条件。
8. 结合《对冲与压力：保护的成本》：如果只能保留一项检查，你会保留哪一项？说明它如何防止最严重的误判。
9. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“期货对冲与基差”。
10. **证据分级。** 从《对冲与压力：保护的成本》中分别找出一个事实陈述、一个教学推演和一个反事实，说明三类判断各自需要什么证据才能成立。
11. **来源复核（高阶）。** 在《对冲与压力：保护的成本》中，核心来源[1]《Principles of Finance, 20.1 The Importance of Risk Management》（OpenStax, Rice University）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
12. **跨文综合（高阶）。** 本文「关联」指出：与 INV-020 对冲的目的与代价 的关系：母文给出模块总框架；本文把「保护的成本、对冲比率与极端情景下的残留风险」单独拆开，落到可计算的例子和适用条件上。请结合《对冲与压力：保护的成本》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**11.** 参考答案：来源[1]为 OpenStax, Rice University 的《Principles of Finance, 20.1 The Importance of Risk Management》（https://openstax.org/books/principles-finance/pages/20-1-the-importance-of-risk-management，访问日期 2026-11-24），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**12.** 参考答案：与 INV-020 对冲的目的与代价 的关系：母文给出模块总框架；本文把「保护的成本、对冲比率与极端情景下的残留风险」单独拆开，落到可计算的例子和适用条件上。结合本文的核心内容：对冲不是消除风险，而是把风险换成另一种形状：期货对冲锁住价格但放弃上行，期权保护付出权利金但保留部分上行。 作答时还应写出边界或反例：设现货 1,000 万元、期货每张名义 100 万元；β=1.2 时 h=1.2×1,000÷100=12 张，β=0.8 时 8 张。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-032-01"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax, Rice University | 用于核对本文关于「对冲与压力测试」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [2] OpenStax, Rice University | 用于核对本文关于「对冲与压力测试」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [3] OpenStax, Rice University | 用于核对本文关于「对冲与压力测试」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [4] OpenStax | 用于核对本文关于「期货对冲与基差」与「期权保护与权利金」的公开定义或制度背景；正文数字仍为教学假设。 |
| [5] BIS | 只作背景与制度入口，用于核对本文概念的历史来源或官方口径；正文数字仍以原有来源为准。 |
| [6] Investor.gov | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] CFA Institute | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to total education, DFID to Ethiopia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to total education, USAID to Georgia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to total education, JICA to Djibouti (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to total education, ADPP (other donors) to Guinea Bissau (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Julie Dahlquist; Rainford Knight, *Principles of Finance, 20.1 The Importance of Risk Management*, OpenStax, Rice University. https://openstax.org/books/principles-finance/pages/20-1-the-importance-of-risk-management
2. Julie Dahlquist; Rainford Knight, *Principles of Finance, 20.2 Commodity Price Risk*, OpenStax, Rice University. https://openstax.org/books/principles-finance/pages/20-2-commodity-price-risk
3. Julie Dahlquist; Rainford Knight, *Principles of Finance, 20.3 Exchange Rates and Risk*, OpenStax, Rice University. https://openstax.org/books/principles-finance/pages/20-3-exchange-rates-and-risk
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. Bank for International Settlements. *BIS statistics: derivatives and foreign exchange*. BIS. <https://www.bis.org/statistics/>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *Investor.gov*. Investor.gov. <https://www.investor.gov/>（访问日期：2026-11-25）
7. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
8. World Bank. *International aid disbursed to total education, DFID to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.3_ETH.TOTA.AID.DFID>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to total education, USAID to Georgia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.3_GEO.TOTA.AID.USAID>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to total education, JICA to Djibouti (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.3_GHA.TOTA.AID.JICA>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to total education, ADPP (other donors) to Guinea Bissau (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.3_GNB.TOTA.AID.ADPP.OTH>（访问日期：2026-12-19）
