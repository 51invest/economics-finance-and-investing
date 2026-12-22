---
lang: zh-CN
title: 缩表与利率走廊：央行资产负债表如何传导
slug: balance-sheet-runoff-and-rate-corridor
summary: >-
  央行缩表不是简单“收回流动性”。资产端的债券到期、负债端的准备金与隔夜逆回购、以及利率走廊的上限下限，共同决定短端利率会不会失控。本文把 T
  型账户、准备金供需和走廊三段拆开，算一次缩表对准备金和利率的冲击。
---


## 定义与直觉

**缩表**（balance-sheet runoff）指央行让资产端的债券自然到期、不再全额再投资，从而压缩资产负债表[1]。资产端减少一笔国债，负债端就要减少一笔对应的负债：可能是准备金，也可能是隔夜逆回购（ON RRP）或财政存款。

**利率走廊**是央行给短端利率画出的上下边界。下限通常由准备金利率或隔夜逆回购利率托住，上限由央行的抵押贷款便利或常备回购工具封住[2]。走廊的意义不是“规定利率”，而是让银行间市场的成交利率在边界内波动；边界之外，套利会迫使利率回到走廊。

缩表和走廊不是两件事。缩表改变准备金的稀缺程度，走廊决定这种稀缺如何变成利率。只看资产端“少了多少债”，不看负债端“少了哪种负债”，会误判冲击。

## 传导机制

设银行体系需要的最低准备金为 `R_min`，实际准备金为 `R`，隔夜逆回购余额为 `RRP`。当央行让债券到期不续作，资产端下降 `ΔA`，负债端按顺序吸收：先减少 `RRP`，再减少准备金 `R`。只要 `RRP` 还有余额，缩表主要是在“把逆回购的钱赶回市场”，对准备金和短端利率的冲击较小。

当 `RRP` 接近零，继续缩表就会直接抽走准备金。准备金从“丰裕”变成“充足”再变成“稀缺”，银行为了满足结算、监管和流动性要求，会在回购市场抢资金，短端利率上行。此时走廊下限（准备金利率）不再是实际成交利率的锚，市场利率可能贴近上限；如果上限工具使用有污名，利率可能短暂突破。

传导的顺序可以写成：`ΔA ↓ → RRP ↓ → R ↓ → 回购利率 ↑ → 走廊位置变化`。这就是为什么同样是缩表，2022—2024 年上半段冲击小、下半段冲击大：前半段有 `RRP` 缓冲，后半段缓冲耗尽。

## 正式表达与示例

假设央行资产端有国债 4,000 亿元，负债端有准备金 2,400 亿元、隔夜逆回购 1,000 亿元、财政存款 600 亿元。现在让 500 亿元国债到期不续作。

第一轮，`RRP` 从 1,000 降到 500，准备金仍是 2,400；资产端和负债端同时减少 500，短端利率几乎不变。

第二轮，再让 500 亿元国债到期。此时 `RRP` 已为零，准备金从 2,400 降到 1,900。若银行最低准备金 `R_min = 2,000`，准备金缺口为 100 亿元。银行会在回购市场借入，回购利率上行；假设走廊下限 4.50%、上限 4.75%，均衡利率从 4.55% 升到 4.72%，接近上限。

第三轮，若继续缩表 300 亿元，准备金降到 1,600，缺口 400 亿元，回购利率可能突破上限。央行必须放缓缩表、启用常备回购工具，或调整准备金要求。以上数字均为教学假设，不是实际资产负债表。

## 历史对照

2013 年的“缩减恐慌”说明，缩表的冲击可以发生在实际缩表之前：美联储只是暗示要减少购债，新兴市场资本流动和长端利率就先动了。2019 年 9 月的回购市场波动则说明，准备金一旦接近稀缺，隔夜利率可以在几小时内跳升；央行不得不重启临时回购操作。2020 年后的量化宽松把准备金重新推回丰裕区间，2022 年开始的缩表又先靠逆回购缓冲。

三次事件的共同教训是：**看缩表，不能只看资产端规模，要看负债端还有没有缓冲、走廊工具是否可信、准备金需求是否在变化。** 资产负债表是存量，回购市场是流量；存量变化通过流量价格传导，中间任何一段堵塞，都会让短端利率先出问题[4]。

## 数据阅读

读央行资产负债表，至少看四个数：资产端国债和 MBS 的到期结构、负债端准备金余额、隔夜逆回购余额、财政存款余额。再看三个价格：准备金利率、隔夜逆回购利率、有担保隔夜融资利率（SOFR）。

如果准备金余额下降、逆回购余额也下降，说明缩表已经开始消耗缓冲；如果准备金下降但逆回购不变，可能是财政存款或其它负债在吸收；如果 SOFR 相对走廊下限持续走高，说明准备金分布不均或结算需求上升。单看一个数不够，欧洲体系的报表口径可用于对照[3]。

## 图表

<figure>
<svg role="img" aria-labelledby="fig-balance-sheet-runoff-and-rate-corridor-1-title fig-balance-sheet-runoff-and-rate-corridor-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-balance-sheet-runoff-and-rate-corridor-1-title">缩表的负债吸收顺序</title>
<desc id="fig-balance-sheet-runoff-and-rate-corridor-1-desc">四步链：资产到期、逆回购下降、准备金下降、回购利率上行。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">缩表先吸收哪一层负债</text>
<text x="24" y="54" font-size="11" text-anchor="start">资产端到期先减少逆回购，再减少准备金；缓冲耗尽后利率才上行。</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">资产到期</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">ΔA=500</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">逆回购</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">1000→500</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">准备金</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">2400→1900</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">回购利率</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">4.55→4.72</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">教学示意，不含统计数据。</text>
</g>
</svg>
<figcaption>图 1：缩表的负债吸收顺序；教学示意。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-balance-sheet-runoff-and-rate-corridor-2-title fig-balance-sheet-runoff-and-rate-corridor-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-balance-sheet-runoff-and-rate-corridor-2-title">准备金缺口随缩表扩大</title>
<desc id="fig-balance-sheet-runoff-and-rate-corridor-2-desc">三轮缩表下准备金分别为 2400、1900、1600 亿元，最低要求 2000 亿元。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">三轮缩表的准备金缺口</text>
<text x="24" y="54" font-size="11" text-anchor="start">第 1 轮缺口 0，第 2 轮 100 亿元，第 3 轮 400 亿</text>
<text x="24" y="68" font-size="11" text-anchor="start">元。</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">第 1 轮</text>
<rect x="178" y="78" width="8" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">0</text>
<text x="20" y="145" font-size="12">第 2 轮</text>
<rect x="178" y="126" width="18" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">100 亿</text>
<text x="20" y="193" font-size="12">第 3 轮</text>
<rect x="178" y="174" width="72" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="191" font-size="12" font-weight="700">400 亿</text>
<text x="20" y="241" font-size="12">最低要求</text>
<rect x="178" y="222" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="239" font-size="12" font-weight="700">2000 亿</text>
<text x="24" y="292" font-size="11" text-anchor="start">教学假设；单位：亿元。</text>
</g>
</svg>
<figcaption>图 2：三轮缩表的准备金缺口；教学假设，单位亿元。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-balance-sheet-runoff-and-rate-corridor-3-title fig-balance-sheet-runoff-and-rate-corridor-3-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-balance-sheet-runoff-and-rate-corridor-3-title">缩表节奏的决策边界</title>
<desc id="fig-balance-sheet-runoff-and-rate-corridor-3-desc">三区：缺口为零继续缩表；缺口低于准备金 10% 放缓；高于 10% 停止并启用常备工具。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">缩表的三区决策</text>
<text x="24" y="54" font-size="11" text-anchor="start">按准备金缺口分三段：无缺口可继续，缺口小于 10% 放缓，超过 10</text>
<text x="24" y="68" font-size="11" text-anchor="start">% 停止并启用工具。</text>
<line x1="40" y1="190" x2="600" y2="190" stroke="currentColor" stroke-width="1.2" opacity=".55"/>
<rect x="40" y="160" width="186.66666666666666" height="60" fill="currentColor" opacity="0.06" stroke="currentColor" stroke-width="1"/>
<text x="133.33333333333331" y="182" font-size="12" text-anchor="middle">继续</text>
<text x="133.33333333333331" y="206" font-size="10" text-anchor="middle">缺口=0</text>
<rect x="226.66666666666666" y="160" width="186.66666666666666" height="60" fill="currentColor" opacity="0.1" stroke="currentColor" stroke-width="1"/>
<text x="320" y="182" font-size="12" text-anchor="middle">放缓</text>
<text x="320" y="206" font-size="10" text-anchor="middle">缺口&lt;10%</text>
<rect x="413.3333333333333" y="160" width="186.66666666666666" height="60" fill="currentColor" opacity="0.14" stroke="currentColor" stroke-width="1"/>
<text x="506.66666666666663" y="182" font-size="12" text-anchor="middle">停止+工具</text>
<text x="506.66666666666663" y="206" font-size="10" text-anchor="middle">缺口&gt;10%</text>
<line x1="226.66666666666666" y1="148" x2="226.66666666666666" y2="232" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="226.66666666666666" y="252" font-size="11" text-anchor="middle">0</text>
<line x1="413.3333333333333" y1="148" x2="413.3333333333333" y2="232" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="413.3333333333333" y="252" font-size="11" text-anchor="middle">10%</text>
<text x="24" y="286" font-size="11" text-anchor="start">10% 为教学阈值，不是监管标准。</text>
</g>
</svg>
<figcaption>图 3：缩表节奏的决策边界；教学示意。</figcaption>
</figure>

图 1 展示资产端到期如何依次吸收逆回购和准备金；图 2 用三轮缩表展示准备金缺口与走廊位置；图 3 把“继续缩表、放缓、停止并启用工具”拆成三个决策区。图中数字均为教学假设。

## 适用条件、边界与常见误区

**边界一：负债结构决定冲击。** 如果负债端有大量逆回购或财政存款，缩表可以先吸收这些非准备金负债，冲击被推迟；如果准备金已经接近最低要求，缩表会很快变成利率冲击。

**边界二：走廊工具的可信度。** 上限工具若带有污名，银行不愿使用，市场利率仍可能突破；下限工具若覆盖范围太窄，非银机构可能把利率压到下限以下。

**边界三：监管与结算需求。** 准备金需求不是常数；季度末、税期、国债发行结算都会临时抬高需求，同样的准备金水平在不同日期对应不同利率。

**误解一：缩表等于加息。** 缩表改变准备金供给，加息改变走廊参数；两者可以同向，也可以反向。

**误解二：资产负债表越小越好。** 缩表太快会造成短端市场失灵；央行需要在“退出宽松”和“保持充足准备金”之间找平衡。

## 深化：缩表的顺序、准备金与走廊

**缩表不是“卖出资产”那么简单**。央行让到期债券不再再投资，资产负债表自然缩小，银行准备金下降；若同时财政部发债、税收增加，准备金下降更快。缩表的速度取决于到期结构、再投资规则和财政存款变化。

**准备金从“充足”回到“稀缺”** 时，走廊的运作方式会变。充足时，短端利率由 IORB 和 ON RRP 托住；稀缺时，公开市场操作和准备金需求重新重要，回购利率更容易波动。2019 年 9 月回购市场利率飙升，就是准备金下降叠加季末和税期的结果。

**缩表与加息的配合**要分开看。加息改价格，缩表改数量；两者同时收紧会放大冲击。若通胀高、增长稳，可以同时用；若增长走弱，应先停加息、再慢慢缩表，避免“价格和数量双紧”。

**沟通顺序**：先给市场缩表路径和终点，再执行；遇到资金面紧张，先调整再投资或启用回购便利，而不是突然停止。政策工具的顺序和透明度，决定缩表是“可预期”还是“冲击”。

**监测指标**：准备金余额、ON RRP 余额、财政存款、回购利率与 IORB 利差、季末和税期日历。五个指标一起看，才能判断准备金是“充足”还是“接近稀缺”。

**常见误用**：把缩表当成“必然导致衰退”；把准备金下降当成“流动性消失”；忽略财政存款和季末因素。缩表是数量工具，影响取决于起点、速度和缓冲。

## 缩表判读清单

看到“缩表”或“准备金下降”的新闻，先按下面五项拆开，不要直接把资产负债表规模当成政策松紧：

1. **缩表是主动卖出还是到期不续？** 主动卖出对市场价格冲击更大；到期不续更像自然衰减，但对 MBS 久期和抵押贷款利率的影响不同。
2. **准备金下降来自缩表还是财政抽水？** 税收上缴、国债发行和回购都会改变准备金分布；只看美联储资产端会误判银行间流动性。
3. **走廊的哪一侧在起作用？** 准备金充裕时，利率由 IOER/ON RRP 等工具托底；准备金稀缺时，公开市场操作和贴现窗口重新变得关键。
4. **谁在承担利率波动？** 货币基金、银行、交易商和海外美元借款人的敏感度不同；走廊变窄或变宽，分布效应不一样。
5. **操作细节是否可持续？** 准备金需求随监管、支付系统和银行行为变化；同一个“充足”水平，在压力期可能突然不够。

清单的用途是把“规模—价格—分布”三件事分开；任何一项没查清，缩表结论都只能算半成品。

<figure>
  <svg role="img" aria-labelledby="eco-051-zh-fig4-title eco-051-zh-fig4-desc" viewBox="0 0 460 300" width="100%">
    <title id="eco-051-zh-fig4-title">边界条件判断卡</title>
    <desc id="eco-051-zh-fig4-desc">四个条件分别检查央行资产负债表、利率走廊与缩表、数据口径一致、时间窗口足够；四项中至少三项成立，才把本文结论外推到新场景。</desc>
    <rect x="14" y="8" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="12" font-weight="700" fill="var(--text)">四项条件至少三项成立，才外推</text>
  <rect x="14" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="74" font-size="10" font-weight="700" fill="var(--accent)">条件 1</text>
    <foreignObject x="24" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">央行资产负债表</div></foreignObject>
  <rect x="244" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="74" font-size="10" font-weight="700" fill="var(--accent)">条件 2</text>
    <foreignObject x="254" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">利率走廊与缩表</div></foreignObject>
  <rect x="14" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="194" font-size="10" font-weight="700" fill="var(--accent)">条件 3</text>
    <foreignObject x="24" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">数据口径一致</div></foreignObject>
  <rect x="244" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="194" font-size="10" font-weight="700" fill="var(--accent)">条件 4</text>
    <foreignObject x="254" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">时间窗口足够</div></foreignObject>
  </svg>
  <figcaption>图 4：边界条件判断卡。 四个条件分别检查央行资产负债表、利率走廊与缩表、数据口径一致、时间窗口足够；四项中至少三项成立，才把本文结论外推到新场景。 教学判断图。</figcaption>
</figure>

## 练习

1. 画一张简化的央行 T 型账户，标出资产端国债、负债端准备金与逆回购。
2. 若资产端减少 400 亿元、逆回购余额 600 亿元，准备金会减少多少？
3. 用本文算例，把第二轮缩表改为 300 亿元，重算准备金缺口和走廊位置。
4. 解释为什么“有逆回购缓冲”时缩表对短端利率冲击较小。
5. 比较走廊下限工具与上限工具各自的可信度来源。
6. 给出一个季度末准备金需求上升的例子，并说明它如何影响回购利率。
7. 判断：缩表 1 万亿元一定等于加息 1 个百分点吗？写出两个反例条件。
8. 为什么缩表会让回购利率更容易波动？
9. 加息与缩表同时收紧为什么会放大冲击？
10. **概念迁移。** 把《缩表与利率走廊：央行资产负债表如何传导》中“央行资产负债表”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
11. **证据分级。** 从《缩表与利率走廊：央行资产负债表如何传导》中分别找出一个事实陈述、一个教学推演和一个反事实，说明三类判断各自需要什么证据才能成立。
12. **来源复核（高阶）。** 在《缩表与利率走廊：央行资产负债表如何传导》中，核心来源[1]《H.4.1 Factors Affecting Reserve Balances》（Board of Governors of the Federal Reser…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：先修 ECO-019；对照 ECO-039；相邻 FIN-005、FIN-006。请结合《缩表与利率走廊：央行资产负债表如何传导》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**12.** 参考答案：来源[1]为 Board of Governors of the Federal Reserve System 的《H.4.1 Factors Affecting Reserve Balances》（https://www.federalreserve.gov/releases/h41/current/default.htm，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：先修 ECO-019；对照 ECO-039；相邻 FIN-005、FIN-006。结合本文的核心内容：缩表（balance-sheet runoff）指央行让资产端的债券自然到期、不再全额再投资，从而压缩资产负债表[1]。 作答时还应写出边界或反例：边界三：监管与结算需求。 准备金需求不是常数；季度末、税期、国债发行结算都会临时抬高需求，同样的准备金水平在不同日期对应不同利率。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 关联

先修 ECO-019；对照 ECO-039；相邻 FIN-005、FIN-006。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-051-01"></div>

<div data-photo="PH-ECO-051-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Board of Governors of the Federal Reserve System | 支持美联储 H.4.1 资产负债表的科目与准备金口径。 |
| [2] Board of Governors of the Federal Reserve System | 支持公开市场操作、准备金供给与短端利率的操作框架。 |
| [3] European Central Bank | 支持欧元体系资产负债表与货币政策操作的对照。 |
| [4] Bank for International Settlements | 支持缩表、准备金丰裕度与利率走廊的国际经验。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Commercial bank branches (per 100,000 adults)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to total education, World Bank to Albania (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to total education, World Bank (IDA) to Djibouti (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid to total education executed by World Bank (including GPE funds) in Madagascar (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to total education, World Bank to Laos (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Employers-Top 60 Percent (%), Male”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Board of Governors of the Federal Reserve System, *H.4.1 Factors Affecting Reserve Balances*. Board of Governors of the Federal Reserve System, accessed 2026-10-30. <https://www.federalreserve.gov/releases/h41/current/default.htm>
2. Board of Governors of the Federal Reserve System, *Open Market Operations*. Board of Governors of the Federal Reserve System, accessed 2026-10-30. <https://www.federalreserve.gov/monetarypolicy/openmarket.htm>
3. European Central Bank, *Eurosystem balance sheet*. European Central Bank, accessed 2026-10-30. <https://www.ecb.europa.eu/pub/annual/balance/html/index.en.html>
4. Bank for International Settlements, *Annual Economic Report 2024, II. Monetary policy in the 21st century: lessons learned and challenges ahead*. Bank for International Settlements, accessed 2026-11-23. <https://www.bis.org/publications/aer-2024/monetary-policy-21st-century-lessons-learned-challenges-ahead>
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
7. World Bank. *Commercial bank branches (per 100,000 adults) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FB.CBK.BRCH.P5>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to total education, World Bank to Albania (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.1_ALB.TOTA.AID.WB>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to total education, World Bank (IDA) to Djibouti (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.1_DJI.TOTA.AID.WB>（访问日期：2026-12-19）
10. World Bank. *International aid to total education executed by World Bank (including GPE funds) in Madagascar (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.1_MDG.TOTA.AID.WB>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to total education, World Bank to Laos (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.10_LAO.TOTA.AID.WB>（访问日期：2026-12-19）
12. World Bank. *Employers-Top 60 Percent (%), Male — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.1.Employer.T60>（访问日期：2026-12-19）
