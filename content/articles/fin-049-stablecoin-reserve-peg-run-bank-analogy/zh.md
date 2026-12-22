---
lang: zh-CN
title: 稳定币的储备、锚定与挤兑：它像不像银行
slug: stablecoin-reserve-peg-run-bank-analogy
summary: >-
  稳定币承诺 1 枚换 1
  美元，靠储备资产维持锚定。它把“存款—储备—赎回”压缩成一套链上负债，但没有存款保险和最后贷款人；储备质量、期限错配和赎回速度决定它会不会发生挤兑。
---


## 定义与直觉

**稳定币（stablecoin）**是试图锚定法币（通常是美元）的加密代币。它承诺 1 枚代币可赎回 1 美元，靠储备资产维持锚定。储备可以是银行存款、短期国债、商业票据、回购或加密资产。

稳定币的资产负债表很像银行：负债是用户可赎回的代币，资产是储备。但它通常没有存款保险、贴现窗口和最后贷款人；监管资本和流动性要求也 weaker。

锚定靠三种机制：**全额储备**（1:1 资产）、**超额抵押**（储备大于负债）、**算法调节**（用协议和代币激励维持价格）。全额储备最稳，算法稳定币在压力下最容易脱锚[1][2]。

## 正式表达与示例

假设稳定币发行 100 亿美元，储备包括 60 亿美元短期国债、30 亿美元银行存款、10 亿美元商业票据。若市场信心崩塌，一天内有 30 亿美元赎回，发行方需要快速变现。

国债可以 T+1 卖出，但价差和折扣可能 1%；银行存款可即时提取；商业票据在压力下可能卖不掉或折价 5%。若储备变现后只收回 29.7 亿美元，覆盖率从 100% 降到 99.7%，锚定开始松动。

若赎回 60 亿美元，发行方必须卖长期资产，折价扩大，可能触发自我强化的挤兑。稳定币的“1:1”只在正常市场成立；压力下，储备的流动性和期限决定折价。以上数字均为教学假设。

## 银行类比

**像银行的地方**：短负债、长资产、可赎回、靠信心；挤兑时资产折价会传染。

**不像银行的地方**：没有存款保险，没有央行最后贷款人，储备披露和审计不统一，跨境监管碎片化。

**像货币基金的地方**：按 1 美元锚定、持有短期资产、赎回可能触发流动性问题；但货币基金受 SEC 规则约束，稳定币监管仍在形成。

稳定币的风险不是“代码漏洞”一个维度；储备质量、期限错配、赎回权和监管覆盖同样关键[3][4]。

## 图表

<figure>
<svg role="img" aria-labelledby="fig-stablecoin-reserve-peg-run-bank-analogy-1-title fig-stablecoin-reserve-peg-run-bank-analogy-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-stablecoin-reserve-peg-run-bank-analogy-1-title">稳定币的负债与储备</title>
<desc id="fig-stablecoin-reserve-peg-run-bank-analogy-1-desc">四步：代币发行、储备资产、赎回、锚定。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">稳定币的锚定链</text>
<text x="24" y="54" font-size="11" text-anchor="start">代币、储备、赎回、锚定四步。</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">代币</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">100 亿</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">储备</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">100 亿</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">赎回</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">30 亿</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">锚定</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">1:1</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">教学示意，不含统计数据。</text>
</g>
</svg>
<figcaption>图 1：稳定币的负债与储备；教学示意。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-stablecoin-reserve-peg-run-bank-analogy-2-title fig-stablecoin-reserve-peg-run-bank-analogy-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-stablecoin-reserve-peg-run-bank-analogy-2-title">赎回与储备覆盖率</title>
<desc id="fig-stablecoin-reserve-peg-run-bank-analogy-2-desc">三个赎回比例对应三个覆盖率。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">不同赎回比例下的覆盖率</text>
<text x="24" y="54" font-size="11" text-anchor="start">赎回 0%、30%、60% 对应覆盖率 100%、99.7%、约 9</text>
<text x="24" y="68" font-size="11" text-anchor="start">8%。</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">0%</text>
<rect x="178" y="78" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">100%</text>
<text x="20" y="145" font-size="12">30%</text>
<rect x="178" y="126" width="358.92" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">99.7%</text>
<text x="20" y="193" font-size="12">60%</text>
<rect x="178" y="174" width="352.8" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="191" font-size="12" font-weight="700">98%</text>
<text x="24" y="292" font-size="11" text-anchor="start">教学假设；单位：%。</text>
</g>
</svg>
<figcaption>图 2：赎回与储备覆盖率；教学假设。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-stablecoin-reserve-peg-run-bank-analogy-3-title fig-stablecoin-reserve-peg-run-bank-analogy-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-stablecoin-reserve-peg-run-bank-analogy-3-title">稳定币的二维矩阵</title>
<desc id="fig-stablecoin-reserve-peg-run-bank-analogy-3-desc">两轴：储备质量、赎回压力；四象限对应稳健、承压、缓冲和危险。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">储备质量与赎回压力的四类状态</text>
<text x="24" y="54" font-size="11" text-anchor="start">储备高质量、赎回压力低最稳；低质量、高压力最容易脱锚。</text>
<text x="40" y="68" font-size="11">储备高质量</text>
<text x="40" y="286" font-size="11">储备低质量</text>
<text x="110" y="314" font-size="11" text-anchor="middle">赎回压力低</text>
<text x="500" y="314" font-size="11" text-anchor="middle">赎回压力高</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">稳健</text>
<text x="108" y="130" font-size="11" text-anchor="start">高质量、低压力</text>
<text x="108" y="170" font-size="11" font-weight="700">锚定稳</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">承压</text>
<text x="350" y="130" font-size="11" text-anchor="start">高质量、高压力</text>
<text x="350" y="170" font-size="11" font-weight="700">折价</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">缓冲</text>
<text x="108" y="244" font-size="11" text-anchor="start">低质量、低压力</text>
<text x="108" y="284" font-size="11" font-weight="700">观察</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">危险</text>
<text x="350" y="244" font-size="11" text-anchor="start">低质量、高压力</text>
<text x="350" y="284" font-size="11" font-weight="700">脱锚</text>
</g>
</svg>
<figcaption>图 3：稳定币的二维矩阵；对比分类示意。</figcaption>
</figure>

图 1 把代币、储备、赎回和锚定串成一条链；图 2 展示不同赎回比例下的储备覆盖率；图 3 用“储备质量—赎回压力”两轴划出四类稳定币状态。图中数字均为教学假设。

## 适用条件、边界与常见误区

**边界一：锚定不等于无风险。** 1:1 承诺依赖储备真实性和变现能力；审计、披露和托管安排决定可信度。

**边界二：算法稳定币不是存款。** 它靠套利和激励维持价格，没有全额储备；压力下可能进入死亡螺旋。

**边界三：监管差异大。** 各司法辖区对储备、赎回和牌照要求不同；跨境使用会带来监管套利。

**误解一：稳定币就是数字美元。** 它是私人负债，不是美联储负债；信用和流动性风险仍存在。

**误解二：储备足够多就不会挤兑。** 挤兑取决于赎回速度和资产变现能力；储备充足但变现慢，仍可能脱锚。

## 深化：储备结构、挤兑与“准银行”边界

**稳定币发行人的资产负债表**很像一个窄银行：负债是流通中的代币，资产是储备（现金、短期国债、回购、银行存款）。 peg 能不能守住，取决于储备的市值、流动性和期限是否匹配赎回速度。若储备里有长期债券或低评级商业票据，利率上升时市值下跌，赎回压力会让发行人被迫折价出售。

**挤兑的触发点**不只是“价格脱锚”。当用户怀疑储备不足，会同时赎回；若发行人设置赎回门槛、延迟或限额，怀疑会自我实现。算法稳定币没有硬储备，依靠套利和信心维持 peg，一旦信心崩溃，死亡螺旋比银行挤兑更快。

**与银行存款的关键差异**：稳定币通常没有存款保险，也没有最后贷款人；发行人不受银行式资本和流动性监管，储备披露频率和审计范围也有限。它不是存款，却承担了类似存款的流动性功能，这就是“准银行”风险。

**储备质量要看四件事**：现金和隔夜资产占比、国债久期、回购对手方、银行存款的集中度。短期国债市值稳定但仍有折扣；回购在压力时可能不被展期；银行存款在银行倒闭时也有风险。储备“多元化”不等于“安全”。

**赎回机制**是压力测试的核心。T+0 赎回、无门槛、无费用，听起来对用户友好，却让发行人没有缓冲；T+1、限额或费用能减缓挤兑，但会削弱 peg 的可信度。设计要在“稳定”和“可兑”之间权衡。

**监管趋势**要求储备资产、披露、资本缓冲和赎回规则；但监管不能消除挤兑，只能降低概率。发行人还需要流动性后备、压力测试和恢复计划。

**常见误用**：把“锚定美元”当成“等同于美元”，忽略发行人和储备风险；把“储备 100%”当成“绝对安全”，忽略储备的久期和流动性；把算法稳定币的套利机制当成“无风险套利”，忽略尾部风险。

**最后**，稳定币的稳定性是“承诺+储备+赎回机制”的联合结果，不是代码或口号。看储备构成、久期、赎回条款和发行人治理，比看 peg 的日常价格更重要。

## 压力情景：脱锚的三个阶段

**第一阶段，折价出现**：市场发现储备久期偏长或某类资产价值下跌，代币在二级市场出现 1%—2% 折价。套利者本应买入折价代币并赎回获利，但如果赎回有门槛或延迟，套利链条断开，折价扩大。

**第二阶段，赎回排队**：用户集中赎回，发行人被迫出售储备。若储备是短期国债，折扣有限；若是长期债券或商业票据，出售会实现亏损，进一步削弱储备。此时发行人可能启用赎回限额或费用，反而加剧恐慌。

**第三阶段，信心崩溃**：peg 跌破 5%，支付场景拒绝接受，代币进入死亡螺旋。若没有存款保险、最后贷款人或外部资本，发行人只能破产或重组。算法稳定币在这个阶段通常更快，因为套利机制依赖抵押品价值。

**缓冲设计**：短期储备、超额抵押、流动性后备、透明披露、赎回分级。缓冲只能降低概率，不能消除挤兑；关键是让市场相信储备足以覆盖压力赎回。

**监管压力测试**应假设：利率上升 200 个基点、20% 代币在一天内赎回、某类储备资产折价 10%。三个假设同时成立，发行人是否还能维持 peg？答不清，就不应宣称“稳定”。

## 要点回顾

- 稳定币发行人是“窄银行”：负债是代币，资产是储备，peg 取决于储备市值、流动性和期限匹配。
- 挤兑不只在价格脱锚时发生；赎回门槛、延迟和限额会让怀疑自我实现。
- 与银行存款的关键差异是没有存款保险、没有最后贷款人、监管资本和流动性要求更弱。
- 储备质量看现金占比、国债久期、回购对手方和银行存款集中度，“100% 储备”不等于绝对安全。
- 赎回机制要在稳定与可兑之间权衡；T+0 无门槛会放大挤兑。
- 监管能降低概率，不能消除挤兑；发行人还需要流动性后备和恢复计划。
- 发行人治理、审计独立性和信息披露频率同样决定市场信心。

## 反证条件

稳定币的银行类比依赖储备和赎回规则：

1. **储备是短期国债。** 若储备主要是短期国债，信用风险低，但折价和流动性在压力期仍会跳变。
2. **赎回有门槛。** 若设置赎回限额或延迟，挤兑速度放慢，但信心折价上升。
3. **按银行监管。** 若稳定币被纳入银行式资本和流动性要求，脱媒和挤兑的传导会改变。
4. **支付场景扩大。** 若稳定币成为日常支付工具，存款替代和货币流通速度会影响银行负债结构。
5. **算法稳定币。** 若储备不足、靠算法调节，压力下的死亡螺旋风险远高于全额储备。

**实践含义：** 稳定币的稳定性要看储备构成、赎回规则和监管归属；全额储备降低信用风险，但不自动消除折价、挤兑和结算中断。把它当银行存款，会漏掉最后贷款人和存款保险的缺失。

**数据附注：** 核对储备的期限、托管人和估值频率；短期国债不等于即时可变现，折价和结算延迟要计入。

**范围说明：** 逐日披露储备构成、期限和托管人；否则持有人无法验证锚定，折价会在信息真空中扩大。还要区分赎回暂停和破产，两者的损失分配不同。

**最后：** 锚定是对储备的承诺，不是价格本身；披露频率和储备质量决定承诺能否被验证。

**核对：** 每天验证储备构成和赎回条款；锚定是承诺，不是价格。

<figure>
  <svg role="img" aria-labelledby="fin-049-zh-fig4-title fin-049-zh-fig4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fin-049-zh-fig4-title">边界条件判断卡</title>
    <desc id="fin-049-zh-fig4-desc">四个条件分别检查稳定币、储备与赎回、数据口径一致、时间窗口足够；四项中至少三项成立，才把本文结论外推到新场景。</desc>
    <rect x="14" y="8" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="12" font-weight="700" fill="var(--text)">四项条件至少三项成立，才外推</text>
  <rect x="14" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="74" font-size="10" font-weight="700" fill="var(--accent)">条件 1</text>
    <foreignObject x="24" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">稳定币</div></foreignObject>
  <rect x="244" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="74" font-size="10" font-weight="700" fill="var(--accent)">条件 2</text>
    <foreignObject x="254" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">储备与赎回</div></foreignObject>
  <rect x="14" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="194" font-size="10" font-weight="700" fill="var(--accent)">条件 3</text>
    <foreignObject x="24" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">数据口径一致</div></foreignObject>
  <rect x="244" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="194" font-size="10" font-weight="700" fill="var(--accent)">条件 4</text>
    <foreignObject x="254" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">时间窗口足够</div></foreignObject>
  </svg>
  <figcaption>图 4：边界条件判断卡。 四个条件分别检查稳定币、储备与赎回、数据口径一致、时间窗口足够；四项中至少三项成立，才把本文结论外推到新场景。 教学判断图。</figcaption>
</figure>

## 练习

1. 说明稳定币的三种锚定机制。
2. 发行 100 亿美元、储备 100 亿美元，覆盖率多少？
3. 赎回 30 亿美元、变现折价 1%，储备剩多少？
4. 为什么商业票据在压力下折价更大？
5. 稳定币与银行、货币基金各像在哪里？
6. 算法稳定币为什么容易死亡螺旋？
7. 判断：储备充足就不会挤兑吗？说明理由。
8. 稳定币发行人的资产负债表为什么像“窄银行”？
9. T+0 无门槛赎回为什么会放大挤兑风险？
10. 稳定币脱锚的三个阶段各有什么特征？
11. 监管压力测试应假设哪三个条件同时成立？
12. 为什么“100% 储备”不等于绝对安全？
13. 稳定币与银行存款在安全网上的三个关键差异是什么？
14. **来源对比。** 比较来源[1]《Crypto-assets and Global Stablecoins》与来源[2]对同一事件的处理：它们的口径、时间范围或侧重点有何差异？哪一项差异会改变你的判断？
15. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“稳定币”。
16. **来源复核（高阶）。** 在《稳定币的储备、锚定与挤兑：它像不像银行》中，核心来源[1]《Crypto-assets and Global Stablecoins》（Financial Stability Board）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
17. **跨文综合（高阶）。** 本文「关联」指出：先修 FIN-034；对照 FIN-035；相邻 FIN-050、ECO-054。请结合《稳定币的储备、锚定与挤兑：它像不像银行》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**16.** 参考答案：来源[1]为 Financial Stability Board 的《Crypto-assets and Global Stablecoins》（https://www.fsb.org/work-of-the-fsb/financial-innovation-and-structural-change/crypto-assets-and-global-stablecoins/，访问日期 2026-11-05），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**17.** 参考答案：先修 FIN-034；对照 FIN-035；相邻 FIN-050、ECO-054。结合本文的核心内容：稳定币（stablecoin）是试图锚定法币（通常是美元）的加密代币。 作答时还应写出边界或反例：边界三：监管差异大。 各司法辖区对储备、赎回和牌照要求不同；跨境使用会带来监管套利。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 关联

先修 FIN-034；对照 FIN-035；相邻 FIN-050、ECO-054。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-049-01"></div>

<div data-photo="PH-FIN-049-02"></div>

<div data-photo="PH-FIN-049-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Financial Stability Board | 支持全球稳定币的风险、储备与监管框架。 |
| [2] Financial Stability Board | 支持加密资产活动的监管、监督与跨境协作。 |
| [3] International Monetary Fund, Finance & Development | 支持加密资产的定义、风险与宏观影响。 |
| [4] U.S. Securities and Exchange Commission | 支持美国对加密资产的证券监管与投资者提示。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Net financial flows, IMF nonconcessional (NFL, current US$)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to basic education, World Bank to Cameroun (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to basic education, World Bank to Moldova (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to total education, AusAID (World Bank) to Timor-Leste (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to basic education, World Bank to Côte d'Ivoire (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Financial Stability Board, *Crypto-assets and Global Stablecoins*. Financial Stability Board, accessed 2026-11-05. <https://www.fsb.org/work-of-the-fsb/financial-innovation-and-structural-change/crypto-assets-and-global-stablecoins/>
2. Financial Stability Board, *Regulation, Supervision and Oversight of Crypto-Asset Activities and Markets*. Financial Stability Board, accessed 2026-11-21. <https://fsb.org/wp-content/uploads/P111022-3.pdf>
3. Ravi Menon, *Making Sense of Crypto*. International Monetary Fund, Finance & Development, accessed 2026-11-22. <https://www.imf.org/en/Publications/fandd/issues/2022/09/Making-sense-of-crypto-Ravi-Menon>
4. U.S. Securities and Exchange Commission, *Crypto Assets*. U.S. Securities and Exchange Commission, accessed 2026-10-30. <https://www.sec.gov/securities-topics/crypto-assets>
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *Net financial flows, IMF nonconcessional (NFL, current US$) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/DT.NFL.IMFN.CD>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to basic education, World Bank to Cameroun (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.2_CMR.BAS.AID.WB>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to basic education, World Bank to Moldova (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.2_MDA.BAS.AID.WB>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to total education, AusAID (World Bank) to Timor-Leste (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.2_TLS.TOT.AID.AUSAID.WB>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to basic education, World Bank to Côte d'Ivoire (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.3_CIV.BAS.AID.WB>（访问日期：2026-12-19）
