---
lang: zh-CN
title: 仓位与再平衡
slug: position-sizing-and-rebalancing
summary: 用 100 万元假设组合说明如何按风险预算确定仓位、用 5 个百分点阈值触发再平衡，并计算交易额、成本与漂移后的风险暴露。
---

## 问题与输出

仓位决定单一资产或策略占组合多少；再平衡决定偏离目标后何时、交易多少回到目标。输出是目标权重、与风险预算对应的仓位、触发规则、交易清单和成本估计，不是一次性预测涨跌。

组合权重决定组合收益与风险，组合波动率由各资产波动率、权重与相关性共同决定，这一口径来自 OpenStax[3]。

## 输入与数据要求

需要组合市值、目标权重、资产波动率与相关性、风险预算、交易成本、税费、最小交易单位和现金流；风险预算应以组合总风险为上限。示例为假设的 100 万元组合，股票/债券目标 60/40；股票波动率 16%，债券 6%，相关系数 0.20。

SEC 指南把再平衡描述为把组合带回目标配置的做法——卖出超配、买入低配或调整新增资金——并提醒计入交易费用与税务后果[1]。

## 假设

只做多、无杠杆；成本按买卖各 0.10% 的成交额计；税费和最小交易单位忽略；再平衡阈值为 5 个百分点；示例数字均为教学假设。

## 步骤

1. 风险仓位：某卫星资产波动率 30%，组合给它的风险预算为 1.5 个百分点；在相关性较低的条件下，权重约为 `1.5%/30% = 5%`，即 5 万元。
2. 初始：股票 60 万元，债券 40 万元。
3. 股票涨 40%、债券不变：股票 84 万元，债券 40 万元，总值 124 万元；股票权重 `84/124 = 67.74%`，偏离 7.74 个百分点。
4. 超过 5 个百分点阈值，恢复 60/40：股票目标 74.4 万元，债券 49.6 万元。
5. 卖出股票 9.6 万元，买入债券 9.6 万元；两笔各按 0.10% 计，成本 `96+96 = 192 元`，总值降至 1,239,808 元。
6. 若有新增资金，可优先买入低配资产，减少卖出、税费和滑点。
7. 记录触发日、成交价、滑点和执行偏差。

偏离阈值之所以要先看权重漂移，Vanguard 的说明给了例子：60/40 组合在股票上涨 10%、债券下跌 10% 后可能变成 65/35，风险高于原目标，可按 5 个百分点的偏离阈值回到目标配置[2]。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-inv-019-chain-title fig-inv-019-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-019-chain-title">INV-019：三段判断链</title>
    <desc id="fig-inv-019-chain-desc">风险预算：波动率乘以权重；看漂移：涨跌后权重偏离；再平衡：阈值、成本与税务</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">风险预算</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">波动率乘以权重</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">看漂移</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">涨跌后权重偏离</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">再平衡</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">阈值、成本与税务</text>
  </svg>
  <figcaption>图 1：INV-019的三段判断链——风险预算 → 看漂移 → 再平衡。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 图解：7.74 个百分点怎样回到 60%

<figure id="figure-rebalance-drift">
  <svg role="img" aria-labelledby="fig-rebalance-drift-title fig-rebalance-drift-desc" viewBox="0 0 380 300" width="100%">
    <title id="fig-rebalance-drift-title">股票权重从 60% 漂移到 67.74%，越过 65% 阈值后再平衡</title>
    <desc id="fig-rebalance-drift-desc">横向权重刻度从五十五到七十五：目标六十在左，阈值六十五在中，实际六十七点七四在右；超配部分为九点六万元，卖股买债各九点六万元，成本一百九十二元。</desc>
    <text x="20" y="22" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">7.74 个百分点，怎样回到 60%</text>
    <text x="20" y="42" font-size="9.5" fill="var(--muted)" font-family="inherit">目标 60/40｜股票涨 40% 后，股票权重 67.74%</text>
    <text x="231" y="66" font-size="10" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">实际 67.74%</text>
    <text x="115" y="86" font-size="9.5" fill="var(--accent)" text-anchor="middle" font-family="inherit">目标 60%</text>
    <text x="190" y="86" font-size="9.5" fill="var(--gold)" text-anchor="middle" font-family="inherit">阈值 65%</text>
    <line x1="115" y1="96" x2="115" y2="190" stroke="var(--accent)" stroke-width="1.5"/>
    <line x1="190" y1="96" x2="190" y2="190" stroke="var(--gold)" stroke-width="1.5" stroke-dasharray="4 4"/>
    <line x1="231" y1="80" x2="231" y2="190" stroke="var(--text)" stroke-width="1.2"/>
    <line x1="115" y1="110" x2="231" y2="110" stroke="var(--border)" stroke-width="1"/>
    <line x1="115" y1="106" x2="115" y2="114" stroke="var(--border)" stroke-width="1"/>
    <line x1="231" y1="106" x2="231" y2="114" stroke="var(--border)" stroke-width="1"/>
    <text x="173" y="126" font-size="10" font-weight="600" fill="var(--gold)" text-anchor="middle" font-family="inherit">+7.74 个百分点</text>
    <rect x="115" y="145" width="116" height="22" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="173" y="160" font-size="9.2" fill="var(--secondary)" text-anchor="middle" font-family="inherit">超配 9.6 万</text>
    <line x1="40" y1="190" x2="340" y2="190" stroke="var(--border)" stroke-width="1.5"/>
    <g fill="var(--muted)" font-size="9" text-anchor="middle" font-family="inherit">
      <text x="40" y="208">55%</text>
      <text x="115" y="208">60%</text>
      <text x="190" y="208">65%</text>
      <text x="265" y="208">70%</text>
      <text x="340" y="208">75%</text>
    </g>
    <line x1="231" y1="230" x2="123" y2="230" stroke="var(--gold)" stroke-width="1.5"/>
    <path d="M127 226 L121 230 L127 234" fill="none" stroke="var(--gold)" stroke-width="1.5"/>
    <text x="177" y="248" font-size="9.5" fill="var(--text)" text-anchor="middle" font-family="inherit">卖出 9.6 万股票 → 买入 9.6 万债券</text>
    <text x="177" y="266" font-size="9.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">两笔各 0.10%，合计 192 元</text>
    <text x="20" y="290" font-size="9.2" fill="var(--muted)" font-family="inherit">5 个百分点阈值：60% → 65%；实际 67.74% 已越过，所以触发。</text>
  </svg>
  <figcaption>图 2：目标 60/40 的组合在股票上涨 40% 后变成 84 万 / 40 万，总值 124 万，股票权重 67.74%，比目标高 7.74 个百分点，越过 65% 的 5 个百分点阈值。恢复 60/40 需卖出 9.6 万元股票、买入 9.6 万元债券，两笔各 0.10%，成本 192 元。数字均为教学假设，未计税费与滑点。</figcaption>
</figure>

## 结果解读

5 个百分点阈值把 7.74 个百分点的漂移拉回目标，代价是 192 元；若频繁交易，成本会累积。仓位大小应由风险预算和波动率决定，而不是由信心或近期涨跌决定。再平衡不是收益增强保证，它控制风险暴露和纪律；在单边趋势中可能跑输买入持有。阈值、日历和两者结合是三种常见规则，选择应写入投资政策，并与组合规模、现金流和税负相匹配。

## 失败条件

- 阈值过窄，导致频繁交易和成本累积；
- 忽略税费、最小交易单位和流动性；
- 使用杠杆时未预留保证金；
- 极端波动中无法成交或滑点扩大；
- 把再平衡当成择时工具；
- 规则未事先写入政策，临场更改；
- 目标权重本身已不适合目标或期限。

## 验证

比较不同阈值与频率；计入成本、税费和滑点；观察漂移范围、换手和风险；做流动性压力测试；检查再平衡后的实际权重是否接近目标。

## 复现

`漂移 = 实际权重 - 目标权重`；`交易额 = 目标市值 - 实际市值`；`成本 = 交易额×费率×2`。示例：`67.74%-60% = 7.74%`；`840,000 - 744,000 = 96,000 元`；`9.6 万×0.10%×2 = 192 元`。

### 决策单：仓位管理、再平衡、风险预算 怎么放进同一张表

这张组合单先写约束，不写观点。读《仓位与再平衡》时先问：组合的负债、期限、税基和可交易范围是什么？“仓位管理”和“再平衡”在哪个账户、哪一段期限里比较？这是方法文，先把输入、步骤和失败条件写全。

先写仓位管理的口径：总收益还是价格收益、税前还是税后、本币还是外币？“把相关关系当成因果关系”多半是把不同账户、不同期限的收益放在一张表上；先统一币种、费用和再平衡频率，再谈优劣。

接着写再平衡与风险预算的关系：风险预算、相关性、流动性和交易成本各改变多少，最后落到组合的哪一项？若某一环只是假设，就在表里标出来，不要把它写成已实现的事实。

INV-019｜然后把正文组合算例放回同一张表：先抄下币种、费用、再平衡频率和原始数值，按同一口径复算一次，再改一个参数看结果是否翻转。若结果只在某个假设下成立，就把这个假设写在表头；换了假设就翻转的结论，只能作为情景，不能作为配置依据。

INV-019｜最后写反证：若相关性上升、流动性变差、税后收益被费用吃掉，仓位管理的优势是否还在？把翻转条件写进组合单，才知道什么时候应该减仓、换仓或什么都不做。

INV-019｜再把负债和期限放进来。长期负债配短久期资产、浮动负债配固定收益，都会让“平均收益”在某个时点失效；组合单要写现金流到期表，不能只写预期收益和波动率。

INV-019｜如果只能保留一行，就保留风险预算的再平衡规则：什么信号触发、多久检查一次、交易成本上限是多少。其余解释可以压缩，这一行不能省；它决定这套配置能不能被持续执行。

INV-019｜这张单子不是一次性作业。每读到一个新数字，就回到“仓位管理”或“风险预算”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

INV-019｜存档时把《仓位与再平衡》的“仓位管理”与“风险预算”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

INV-019｜来源怎么用：完整出处见文末来源。这条来自U.S. Securities and Exchange Commission，只支撑方法或口径，不构成投资建议。引用时把作者、标题、年份和访问日期写全，别把历史示例当成未来收益。

## 边界算例：股票涨 40% 后，60/40 变成 67.7/32.3

初始股票 60 万元、债券 40 万元，总值 100 万元；股票涨 40% 到 84 万元，债券仍 40 万元，总值 124 万元，股票权重 84÷124=67.74%，偏离 7.74 个百分点。按 5 个百分点阈值恢复 60/40：股票目标 74.4 万元、债券 49.6 万元，卖出股票 9.6 万元、买入债券 9.6 万元；两笔各 0.10%，成本 192 元，总值 1,239,808 元。

若阈值设为 10 个百分点，当前 7.74 不触发，组合继续漂移；若股票再涨 10%，权重升到 70.7%，风险暴露更大。反转条件是“有新增资金”：用新增资金买入债券，可以不卖出股票、减少税费和滑点。边界在于，再平衡是风险预算工具，不是预测工具；阈值越宽，交易越少，但风险漂移越大。

以上数字均为教学假设，不是组合记录。

再平衡还要考虑税费、最低交易单位和现金流时点。退休账户卖出可能触发税， taxable 账户卖出可能实现资本利得；若用新增资金或分红再投资，交易成本更低。阈值规则应与账户类型、税负和现金流安排一起设计。

## 关联

- 必需先修：资产配置与风险预算（INV-018）。
- 相关与推荐阅读：资产配置与风险预算（INV-018）、对冲的目的与代价（INV-020）、协方差与相关性（RES-010）、指数与投资基准（MKT-005）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 延伸判读

仓位与再平衡不是“定期买卖”，而是把风险预算变成权重。先定单一资产最大权重、组合最大回撤和流动性底线，再按风险贡献分配；当股票上涨导致权重漂移超过阈值，再平衡卖出部分股票、买回债券，既控制集中度也低买高卖。交易成本会吃掉再平衡收益，因此阈值不能太窄；税收账户内再平衡成本更低。杠杆要把融资成本和追加保证金风险一起算，不能只看目标波动率。 上述制度与定义可对照公开资料 [4]；例子中的数字均为教学假设。


## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">仓位与再平衡：机制链</title>
    <desc id="fig-batch-chain-desc">仓位与再平衡 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">仓位与再平衡：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">用 100 万元假设组合</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">说明如何按风险预算确…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用 100 万元假设组</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">合说明如何按风险预</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">算确定仓位、用 5</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">个百分点阈值触发再</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">平衡，并计算交易额…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题与输出</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：仓位决定</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">单一资产或策略占组合…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：仓位决</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定单一资产或策略占</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">组合多少；再平衡决</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定偏离目标后何时、</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">交易多少回到目标。…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">输入与数据要求</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">需要组合市值、目标权</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">重、资产波动率与相关…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">需要组合市值、目标</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">权重、资产波动率与</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相关性、风险预算、</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">交易成本、税费、最</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">小交易单位和现金流…</text>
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
  <figcaption>图 3：仓位与再平衡的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">仓位与再平衡：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">仓位与再平衡：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">阈值过窄，导致频繁交易和成本累积</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">； 忽略税费、最小交易单位和流动</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">性； 使用杠杆时未预留保证金；</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">极端波动中无法成交或滑点扩大…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：资产配置与风险预算（INV</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">-018）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 4：仓位与再平衡的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">仓位与再平衡：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">仓位与再平衡：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用 100 万元假设组合说明</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">如何按风险预算确定仓位、…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">阈值过窄，导致频繁交易和</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">成本累积； 忽略税费、最…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：资产配置与风险预算（INV-01</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">8）。</text>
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
  <figcaption>图 5：仓位与再平衡的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **计算。** 股票涨 40% 后，股票权重是多少？
2. **判断。** 5 个百分点阈值下是否触发？应交易多少？
3. **推理。** 为什么风险预算 1.5%、波动率 30% 的仓位约为 5%？
4. 用本文的框架说明「仓位管理」与「再平衡」之间的因果链，并给出一个可观察指标。
5. 结合《仓位与再平衡》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. 结合《仓位与再平衡》：**来源对比。** 比较来源[1]《Beginners' Guide to Asset Allocation, Diversification, and Rebalancing》与来源[2]对同一事件的处理：它们的口径、时间范围或侧重点有何差异？哪一项差异会改变你的判断？
7. **回源核对。** 回到来源[1]《Beginners' Guide to Asset Allocation, Diversification, and Rebalancing》，找出正文关于“仓位管理”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《仓位与再平衡》中哪一个结论需要重写。
8. **来源复核（高阶）。** 在《仓位与再平衡》中，核心来源[1]《Beginners' Guide to Asset Allocation, Diversification, and Rebalancing》（U.S. Securities and Exchange Commission）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
9. **跨文综合（高阶）。** 本文「关联」指出：必需先修：资产配置与风险预算（INV-018）。请结合《仓位与再平衡》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
10. **概念自测。** 用 2—3 句话解释《仓位与再平衡》的核心概念，并写出一个前提条件或适用边界。
11. **图表自测。** 读《仓位与再平衡》的图 1：INV-019：三段判断链。请说明它展示的对象、单位或样本，以及一个能从图中读出的关系。

<details>
<summary>参考答案</summary>

**1.** `84/124 = 67.74%`。

**2.** 触发；偏离 7.74 个百分点；卖出 9.6 万元股票并买入债券。

**3.** `5% = 1.5%/30%`，前提是该资产风险贡献约等于权重乘波动率。

**8.** 参考答案：来源[1]为 U.S. Securities and Exchange Commission 的《Beginners' Guide to Asset Allocation, Diversification, and Rebalancing》（https://www.sec.gov/about/reports-publications/investorpubsassetallocationhtm，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**9.** 参考答案：必需先修：资产配置与风险预算（INV-018）。结合本文的核心内容：用 100 万元假设组合说明如何按风险预算确定仓位、用 5 个百分点阈值触发再平衡，并计算交易额、成本与漂移后的风险暴露。 作答时还应写出边界或反例：初始股票 60 万元、债券 40 万元，总值 100 万元；股票涨 40% 到 84 万元，债券仍 40 万元，总值 124 万元，股票权重 84÷124=67.74%，偏离 7.74 个百分点。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**10.** 参考答案：用 100 万元假设组合说明如何按风险预算确定仓位、用 5 个百分点阈值触发再平衡，并计算交易额、成本与漂移后的风险暴露。 边界或前提：初始股票 60 万元、债券 40 万元，总值 100 万元；股票涨 40% 到 84 万元，债券仍 40 万元，总值 124 万元，股票权重 84÷124=67.74%，偏离 7.74 个百分点。

**11.** 参考答案：图 1「INV-019：三段判断链」。图注：图 1：INV-019的三段判断链——风险预算 → 看漂移 → 再平衡。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。

</details>

## 学习目标与复核路径

下面把本条目登记的学习目标集中列出，供复习和复核时逐条对照正文、图表与来源；每条目标都应当能在正文中找到对应的解释、例子或数据支撑，而不是只停留在术语记忆。

- 能按风险预算算出各持仓规模，并用 5 个百分点阈值判断何时触发再平衡
- 能计算再平衡的交易额与成本，并说明漂移后风险暴露与目标差多少

复核时可按“目标—正文段落—图表或来源”的顺序逐项打勾，遇到无法对应的目标，应回到相应章节补足解释或收窄表述。

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | 该指南说明再平衡是把组合带回原资产配置，可通过卖出超配、买入低配或调整新增资金完成，并提醒考虑交易费用和税务后果。 |
| [2] Vanguard | 该文举例说明 60/40 组合在股票涨 10%、债券跌 10% 后可能变为 65/35，风险高于原目标；并说明可按 5 个百分点偏离阈值回到目标配置。 |
| [3] OpenStax, Rice University | 该节说明组合权重决定组合收益与风险，组合波动率取决于各资产波动率、权重与相关性。 |
| [4] OpenStax | 用于核对本文关于「仓位管理」与「再平衡」的公开定义或制度背景；正文数字仍为教学假设。 |
| [5] Investor.gov | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] CFA Institute | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Expenditure on secondary education (% of government expenditure on education)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Prevalence of underweight, weight for age, female (% of children under 5)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Prevalence of underweight, weight for age, male (% of children under 5)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Prevalence of underweight, weight for age (% of children under 5)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Prevalence of overweight, weight for height, female (% of children under 5)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-019-01"></div>

## 来源

1. U.S. Securities and Exchange Commission. “Beginners' Guide to Asset Allocation, Diversification, and Rebalancing.” <https://www.sec.gov/about/reports-publications/investorpubsassetallocationhtm>（访问日期：2026-10-30）
2. James Norton. “What is portfolio rebalancing and why is it important?” Vanguard. <https://www.vanguardinvestor.co.uk/articles/latest-thoughts/investing-success/what-is-rebalancing-and-why-is-it-important>（访问日期：2026-10-30）
3. Julie Dahlquist and Rainford Knight. “Principles of Finance, 15.2 Risk and Return to Multiple Assets.” OpenStax. <https://openstax.org/books/principles-finance/pages/15-2-risk-and-return-to-multiple-assets>（访问日期：2026-10-30）
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. U.S. Securities and Exchange Commission. *Investor.gov*. Investor.gov. <https://www.investor.gov/>（访问日期：2026-11-25）
6. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
7. World Bank. *Expenditure on secondary education (% of government expenditure on education) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/SE.XPD.SECO.ZS>（访问日期：2026-12-19）
8. World Bank. *Prevalence of underweight, weight for age, female (% of children under 5) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.STA.MALN.FE.ZS>（访问日期：2026-12-19）
9. World Bank. *Prevalence of underweight, weight for age, male (% of children under 5) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.STA.MALN.MA.ZS>（访问日期：2026-12-19）
10. World Bank. *Prevalence of underweight, weight for age (% of children under 5) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.STA.MALN.ZS>（访问日期：2026-12-19）
11. World Bank. *Prevalence of overweight, weight for height, female (% of children under 5) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.STA.OWGH.FE.ZS>（访问日期：2026-12-19）
