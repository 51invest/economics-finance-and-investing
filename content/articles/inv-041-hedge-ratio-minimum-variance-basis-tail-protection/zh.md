---
lang: zh-CN
title: 对冲比率：方差最小、基差与尾部保护的取舍
slug: hedge-ratio-minimum-variance-basis-tail-protection
summary: >-
  对冲比率不是“100%
  就对”，而是“要对冲多少、用什么工具、承担多少基差风险”。方差最小比率降低波动，但可能牺牲收益；尾部保护需要非线性工具，而不是简单加空头。
---


## 定义与直觉

**对冲比率（h，hedge ratio）**是衍生品头寸与被对冲资产的比例。**最小方差对冲比率** `h* = Cov(资产, 对冲工具) / Var(对冲工具)`，让组合方差最小。

若资产与工具完全同向、同幅变动，`h*=1`；若工具波动更大，`h*<1`；若两者负相关，`h*` 可能为负（反向对冲）。

**基差风险**是被对冲资产与工具价格差异变化的风险：期货与现货、不同交割地、不同信用等级都会产生基差。**尾部风险**是极端事件下线性对冲失效的风险；期权、尾部基金和动态对冲更适合尾部[1][2]。

## 正式表达与示例

假设资产月度波动 8%，对冲工具波动 10%，相关系数 0.8。`h* = 0.8×8%/10% = 0.64`，即对冲 64% 的暴露。

若完全对冲 100%，组合仍有基差风险：工具涨 10%、资产涨 8%，空头亏损 10%、资产盈利 8%，净亏 2%。若只对冲 64%，净结果更接近零，但仍有基差。

若市场跳空，线性空头无法保护上行尾部；买入看跌期权可以限制下行，但权利金是成本。对冲比率要按目标选择：降波动用 h*，保尾部用期权或尾部策略。以上数字均为教学假设。

## 三个取舍

**取舍一：方差 vs 收益。** 最小方差比率降低波动，也可能降低预期收益；若资产有正 alpha，过度对冲会削掉收益。

**取舍二：线性 vs 非线性。** 期货、远期和掉期是线性工具，成本低但尾部保护有限；期权是非线性，保护尾部但付费。

**取舍三：静态 vs 动态。** 静态比率按估计设定，动态比率随相关性调整；动态对冲交易频繁，模型风险更高。

对冲不是消除风险，而是把风险换成另一种风险：基差、对手方、流动性和模型风险。选择工具前要明确要对冲什么[3][4]。

## 图表

<figure>
<svg role="img" aria-labelledby="fig-hedge-ratio-minimum-variance-basis-tail-protection-1-title fig-hedge-ratio-minimum-variance-basis-tail-protection-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-hedge-ratio-minimum-variance-basis-tail-protection-1-title">从资产到基差</title>
<desc id="fig-hedge-ratio-minimum-variance-basis-tail-protection-1-desc">四步：资产、对冲工具、比率、基差。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">对冲链</text>
<text x="24" y="54" font-size="11" text-anchor="start">资产、工具、比率、基差四步。</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">资产</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">波动 8%</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">工具</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">波动 10%</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">比率</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">64%</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">基差</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">残余</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">教学示意，不含统计数据。</text>
</g>
</svg>
<figcaption>图 1：从资产到基差；教学示意。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-hedge-ratio-minimum-variance-basis-tail-protection-2-title fig-hedge-ratio-minimum-variance-basis-tail-protection-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-hedge-ratio-minimum-variance-basis-tail-protection-2-title">对冲比率与净结果</title>
<desc id="fig-hedge-ratio-minimum-variance-basis-tail-protection-2-desc">资产涨 8%、工具涨 10% 时三种比率的净结果。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">三种对冲比率的净结果</text>
<text x="24" y="54" font-size="11" text-anchor="start">0% 净 0%；64% 净约 −1.3%；100% 净 −2%。</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">0%</text>
<rect x="178" y="78" width="8" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">0%</text>
<text x="20" y="145" font-size="12">64%</text>
<rect x="178" y="126" width="234" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">-1.3%</text>
<text x="20" y="193" font-size="12">100%</text>
<rect x="178" y="174" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="191" font-size="12" font-weight="700">-2%</text>
<text x="24" y="292" font-size="11" text-anchor="start">教学假设；单位：%。</text>
</g>
</svg>
<figcaption>图 2：对冲比率与净结果；教学假设。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-hedge-ratio-minimum-variance-basis-tail-protection-3-title fig-hedge-ratio-minimum-variance-basis-tail-protection-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-hedge-ratio-minimum-variance-basis-tail-protection-3-title">对冲策略的二维矩阵</title>
<desc id="fig-hedge-ratio-minimum-variance-basis-tail-protection-3-desc">两轴：基差风险、尾部风险；四象限对应线性、期权、基差管理和尾部基金。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">基差与尾部风险的四类策略</text>
<text x="24" y="54" font-size="11" text-anchor="start">低基差、低尾部可用线性；高尾部需要期权或尾部工具。</text>
<text x="40" y="68" font-size="11">基差高</text>
<text x="40" y="286" font-size="11">基差低</text>
<text x="110" y="314" font-size="11" text-anchor="middle">尾部风险低</text>
<text x="500" y="314" font-size="11" text-anchor="middle">尾部风险高</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">基差管理</text>
<text x="108" y="130" font-size="11" text-anchor="start">高基差、低尾部</text>
<text x="108" y="170" font-size="11" font-weight="700">选工具</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">尾部基金</text>
<text x="350" y="130" font-size="11" text-anchor="start">高基差、高尾部</text>
<text x="350" y="170" font-size="11" font-weight="700">非线性</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">线性</text>
<text x="108" y="244" font-size="11" text-anchor="start">低基差、低尾部</text>
<text x="108" y="284" font-size="11" font-weight="700">期货</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">期权</text>
<text x="350" y="244" font-size="11" text-anchor="start">低基差、高尾部</text>
<text x="350" y="284" font-size="11" font-weight="700">买保护</text>
</g>
</svg>
<figcaption>图 3：对冲策略的二维矩阵；对比分类示意。</figcaption>
</figure>

图 1 把资产、工具、对冲比率和基差串成对冲链；图 2 比较 0%、64%、100% 三种对冲比率下的净结果；图 3 用“基差风险—尾部风险”两轴划出四类对冲策略。图中数字均为教学假设。

## 适用条件、边界与常见误区

**边界一：相关性不稳定。** 危机时资产与工具的相关性会变，历史 h* 可能失效；要 stress test。

**边界二：工具流动性。** 期权和尾部工具在压力下可能流动性枯竭，权利金和买卖价差扩大。

**边界三：会计与保证金。** 对冲工具的保证金、抵押品和会计处理会影响现金流；不能只看经济对冲效果。

**误解一：100% 对冲最安全。** 完全对冲仍有基差和工具风险；过度对冲可能降低收益。

**误解二：对冲就是买保险。** 线性对冲降低波动但不保尾部；保险需要期权或非线性工具。

## 深化：最优对冲比率、基差与尾部保护

**对冲比率不是“1:1”**。最小方差对冲比率等于现货与期货收益的协方差除以期货收益的方差：`h*=Cov(ΔS,ΔF)/Var(ΔF)`。若两者完全同向，h*=1；若期货波动更大，h*小于 1；若相关性低，h*接近 0。用 1:1 对冲，可能对冲不足或过度。

**基差风险**是对冲的剩余风险。基差 = 现货价格 − 期货价格；基差变化会带来盈亏，即使价格方向判断正确。基差受仓储、运输、利率、便利收益和合约到期影响；不同交割地、品质和时间的基差不同。

**动态对冲**要处理路径依赖。期货需要保证金，价格不利时追加保证金；若资金不足，可能在最差时点被迫平仓。对冲比率、保证金和流动性要一起规划，不能只算理论方差。

**尾部保护**与最小方差目标冲突。最小方差对冲降低日常波动，但可能在对冲尾部时过度；期权对冲保留上行、支付权利金，适合尾部保护但成本高。选择取决于目标：降低波动还是保底。

**交叉对冲**用相关但不同的资产对冲，基差风险更大；相关性在压力时可能失效，历史相关性不能直接外推。

**评估**：对冲后波动、最大回撤、基差盈亏、保证金占用、展期成本。只看“对冲后收益”会忽略风险和成本。

**常见误用**：把对冲当成消除风险、用历史相关性代替实时基差、忽略保证金和展期、过度对冲导致方向暴露反转。

**最后**，对冲是“用确定的成本换不确定的损失”，不是免费保险；比率、工具和期限要匹配风险来源。

## 对冲复核清单

复核一个对冲方案，先确认它降低的是目标风险，而不是把风险换成另一种风险：

1. **对冲目标是什么？** 降低波动、锁定价格、保护尾部还是提高夏普；目标不同，工具和比率不同。
2. **最小方差比率是否估计稳定？** Cov/Var 用历史窗口估计，基差和相关性变化会让 h* 漂移；要报告估计误差。
3. **基差风险有多大？** 期货与现货、交割地、信用等级和期限不匹配都会产生基差；压力期基差会跳变。
4. **尾部保护是否线性？** 期货空头在极端上涨中失效；期权、动态对冲和尾部基金的成本不同。
5. **对冲成本是否被计入？** 保证金、展期、期权费和流动性折扣会侵蚀收益；只算价格风险会高估效果。
6. **流动性和追加保证金能否承受？** 极端行情中保证金上升，可能被迫平仓；要对资金链做压力测试。
7. **对冲比率是否随观点调整？** 战术观点可以偏离 h*，但要写明偏离理由和回撤阈值。
8. **会计和税务处理是否一致？** 对冲工具的分类、损益确认和跨期匹配会影响报告结果。

好的对冲不是“有没有买保险”，而是“保险覆盖了哪种风险、成本多少、极端时是否还有效”。

最后，对冲方案要写明“什么情况下停止或调整”：基差超过阈值、相关性反转、保证金不足或对冲目标变化。没有退出规则的套保，容易在压力期变成新的风险源。

**最小行动：** 为每个对冲写一张一页纸，列目标风险、工具、比率、基差阈值、保证金上限和退出条件；压力测试覆盖三倍历史波动。

**记录：** 基差和保证金数据按日留档，事后才能判断对冲失效发生在哪一层。

**一句话：** 对冲的退出规则和入场规则同样重要。

**备注：** 对冲比率和基差要一起留档，单看损益无法复盘。

**标注：** 压力测试每季更新，并覆盖保证金翻倍情形。

## 反证条件

对冲比率的结论依赖基差和相关性稳定：

1. **基差非平稳。** 若现货与期货的基差结构变化，历史 h* 会漂移，静态比率失效。
2. **期权波动率错价。** 若隐含波动率低于真实尾部风险，保险成本被低估。
3. **保证金顺周期。** 若压力期保证金上升，对冲者可能被迫平仓，反而放大风险。
4. **相关性 regime 切换。** 若危机中资产与工具相关性反转，线性对冲失效。

**实践含义：** 对冲方案要写清目标风险、比率、基差阈值、保证金上限和退出条件；没有退出规则的套保，会在压力期变成新的风险源。

**数据附注：** 用总回报和全成本比较对冲效果；只算价格损益，会漏掉保证金、展期和期权费。

**范围说明：** 用同一会计和税务口径比较对冲；不同工具的分类会影响损益确认和跨期匹配。

**最后：** 会计和税务口径会改变对冲损益的确认；比较策略时要用同一 basis，否则 Sharpe 不可比。

**核对：** 比较对冲前，把损益放到同一会计和税务基础上。

## 判读补充

对冲比率还要看“对冲的目标是什么”。方差最小比率适合稳定组合波动，却可能牺牲尾部保护；基差和展期成本会改变有效比率；若目标是防止极端损失，期权比线性期货更合适。选择比率前，先写清目标函数、期限和可承受的残留风险。

<figure>
  <svg role="img" aria-labelledby="fig-inv-041-4-boundary-title fig-inv-041-4-boundary-desc" viewBox="0 0 460 320" width="100%">
    <title id="fig-inv-041-4-boundary-title">四项边界条件检查</title>
    <desc id="fig-inv-041-4-boundary-desc">对冲比率、基差与尾部、数据口径、时间窗口四项条件中至少三项成立，结论才可外推；少于三项时只能作为待检验假设。教学示意，单位：条件数。</desc>
    <text x="14" y="34" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">边界检查：4 项中 ≥3 项成立</text>
    <rect x="14" y="64" width="204" height="66" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="26" y="86" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">01</text>
    <text x="26" y="106" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">对冲比率</text>
    <text x="26" y="122" font-size="9" fill="var(--muted)" font-family="inherit">成立=1；不成立=0</text>
    <rect x="242" y="64" width="204" height="66" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="254" y="86" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">02</text>
    <text x="254" y="106" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">基差与尾部</text>
    <text x="254" y="122" font-size="9" fill="var(--muted)" font-family="inherit">成立=1；不成立=0</text>
    <rect x="14" y="146" width="204" height="66" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="168" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">03</text>
    <text x="26" y="188" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">数据口径</text>
    <text x="26" y="204" font-size="9" fill="var(--muted)" font-family="inherit">成立=1；不成立=0</text>
    <rect x="242" y="146" width="204" height="66" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="168" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">04</text>
    <text x="254" y="188" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">时间窗口</text>
    <text x="254" y="204" font-size="9" fill="var(--muted)" font-family="inherit">成立=1；不成立=0</text>
    <rect x="14" y="238" width="432" height="40" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="26" y="263" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">计数：0—2 项=假设；3—4 项=可外推</text>
    <text x="14" y="312" font-size="8.6" fill="var(--muted)" font-family="inherit" text-anchor="start">边界条件：3/4 项成立才外推（示意）；样本：本文教学假设；单位：项</text>
</svg>
  <figcaption>图 4：对冲比率、基差与尾部、数据口径、时间窗口四项条件中至少三项成立，结论才可外推；少于三项时只能作为待检验假设。教学示意，单位：条件数；样本：本文教学假设（INV-041）；单位：图内数字标注。</figcaption>
</figure>

## 练习

1. 写出最小方差对冲比率公式。
2. 资产波动 8%、工具 10%、相关 0.8，h* 多少？
3. 100% 对冲、工具涨 10%、资产涨 8%，净结果多少？
4. 基差风险来自哪些差异？
5. 线性与非线性对冲各适合什么目标？
6. 动态对冲的模型风险是什么？
7. 判断：100% 对冲最安全吗？说明理由。
8. 最小方差对冲比率如何计算？为什么它通常不是 1？
9. 基差风险为什么会让“方向判断正确”仍然亏钱？
10. 结合《对冲比率：方差最小、基差与尾部保护的取舍》：把四项边界条件逐一标成 0 或 1；若只有两项成立，写出一个会推翻结论的反例。
11. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“对冲比率”。
12. **回源核对。** 回到来源[1]《OTC derivatives statistics at end-June 2025》，找出正文关于“对冲比率”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《对冲比率：方差最小、基差与尾部保护的取舍》中哪一个结论需要重写。
13. **来源复核（高阶）。** 在《对冲比率：方差最小、基差与尾部保护的取舍》中，核心来源[1]《OTC derivatives statistics at end-June 2025》（Bank for International Settlements）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
14. **跨文综合（高阶）。** 本文「关联」指出：先修 INV-014；对照 INV-011；相邻 INV-019、FIN-034。请结合《对冲比率：方差最小、基差与尾部保护的取舍》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**13.** 参考答案：来源[1]为 Bank for International Settlements 的《OTC derivatives statistics at end-June 2025》（https://www.bis.org/publ/otc_hy2512.htm，访问日期 2026-11-05），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**14.** 参考答案：先修 INV-014；对照 INV-011；相邻 INV-019、FIN-034。结合本文的核心内容：对冲比率（h，hedge ratio）是衍生品头寸与被对冲资产的比例。 作答时还应写出边界或反例：边界一：相关性不稳定。 危机时资产与工具的相关性会变，历史 h* 可能失效；要 stress test。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 练习参考答案

1. h* = Cov(ΔS,ΔF) / Var(ΔF)。
2. h* = 0.8×8%/10% = 0.64（用相关系数×波动率比）。
3. 工具涨 10%、资产涨 8%，100% 对冲净结果约 −2%（未计基差和成本）。
4. 交割地、品质、时间、仓储、运输、利率和便利收益；期货与现货的差异都会变。
5. 线性对冲适合降低日常波动；期权等非线性工具适合尾部保护和保留上行。
6. 模型假设波动和相关稳定，实际会变；动态对冲的路径、保证金和流动性也会带来风险。
7. 不是。100% 对冲可能过度，忽略基差、保证金和展期成本；最优比率通常小于 1。
8. 用协方差除以期货方差；期货波动更大或相关性低时，h* 小于 1。
9. 因为基差变化会带来盈亏，即使价格方向判断正确；基差受供需、仓储和合约到期影响。

## 本章要点

- 最小方差对冲比率由协方差除以期货方差决定，通常小于 1。
- 基差风险来自交割地、品质、时间和供需，方向正确也可能亏。
- 动态对冲要预留保证金和流动性，避免在最差时点被迫平仓。
- 最小方差与尾部保护目标不同，期权对冲成本更高但保留上行。
- 评估要看对冲后波动、回撤、基差和展期成本，而不只是收益。

## 关联

先修 INV-014；对照 INV-011；相邻 INV-019、FIN-034。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 学习目标与复核路径

下面把本条目登记的学习目标集中列出，供复习和复核时逐条对照正文、图表与来源；每条目标都应当能在正文中找到对应的解释、例子或数据支撑，而不是只停留在术语记忆。

- 计算最小方差对冲比率。
- 区分基差风险与尾部风险。
- 选择线性与非线性对冲工具。

复核时可按“目标—正文段落—图表或来源”的顺序逐项打勾，遇到无法对应的目标，应回到相应章节补足解释或收窄表述。

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Bank for International Settlements | 支持全球场外衍生品存量、工具与对手方结构。 |
| [2] OpenStax | 支持风险收益、组合方差与相关性。 |
| [3] OpenStax | 支持利率风险、久期与再定价风险。 |
| [4] OpenStax | 支持 CAPM、系统性风险与对冲边界。 |
| [5] Investor.gov | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] CFA Institute | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“National assessment at the end of lower secondary (BEPC) in Guinea, 10 grade, minimum competency”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“National assessment for learning outcomes in Ghana, P6, English, students above minimum competency (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Pupils below minimum reading proficiency at end of primary (%). Low GAML threshold”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Female pupils below minimum reading proficiency at end of primary (%). Low GAML threshold”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-041-01"></div>

## 来源

1. Bank for International Settlements, *OTC derivatives statistics at end-June 2025*. Bank for International Settlements, accessed 2026-11-05. <https://www.bis.org/publ/otc_hy2512.htm>
2. Julie Dahlquist; Rainford Knight, *Principles of Finance 2e, 15.1 Risk and Return to an Individual Asset*. OpenStax, accessed 2026-10-30. <https://openstax.org/books/principles-finance-2e/pages/15-1-risk-and-return-to-an-individual-asset>
3. Julie Dahlquist; Rainford Knight, *Principles of Finance 2e, 10.4 Risks of Interest Rates and Default*. OpenStax, accessed 2026-11-03. <https://openstax.org/books/principles-finance-2e/pages/10-4-risks-of-interest-rates-and-default>
4. Julie Dahlquist; Rainford Knight, *Principles of Finance 2e, 15.3 The Capital Asset Pricing Model (CAPM)*. OpenStax, accessed 2026-10-30. <https://openstax.org/books/principles-finance-2e/pages/15-3-the-capital-asset-pricing-model-capm>
5. U.S. Securities and Exchange Commission. *Investor.gov*. Investor.gov. <https://www.investor.gov/>（访问日期：2026-11-25）
6. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
7. World Bank. *National assessment at the end of lower secondary (BEPC) in Guinea, 10 grade, minimum competency — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.15_GIN.LEAR.TEST.BEPC.MIN>（访问日期：2026-12-19）
8. World Bank. *National assessment for learning outcomes in Ghana, P6, English, students above minimum competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.6_GHA.LEAR.TEST.P6.ENG.ABOV.MIN>（访问日期：2026-12-19）
9. World Bank. *Pupils below minimum reading proficiency at end of primary (%). Low GAML threshold — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.LPV.PRIM.LD>（访问日期：2026-12-19）
10. World Bank. *Female pupils below minimum reading proficiency at end of primary (%). Low GAML threshold — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.LPV.PRIM.LD.FE>（访问日期：2026-12-19）
