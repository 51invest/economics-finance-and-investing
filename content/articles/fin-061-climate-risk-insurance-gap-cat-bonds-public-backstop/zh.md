---
lang: zh-CN
title: 气候风险与保险缺口：巨灾债券、再保险与公共后备
slug: climate-risk-insurance-gap-cat-bonds-public-backstop
summary: 气候损失越来越大，保险和再保险只能覆盖一部分；巨灾债券把风险转给资本市场，公共后备承担最后一段，但每一层都有基差和激励代价。
---

## 问题与范围

气候风险不是单纯的“天气更极端”，而是**损失分布变厚**：同一地区发生大灾的概率上升，单次损失的尾部更长。保险体系能承担一部分，再保险能承担一部分，资本市场能通过巨灾债券再承担一部分，剩下的由家庭、企业和政府承担。这个没有被保险覆盖的部分，就是**保险缺口**（protection gap）。

本文讨论四个层次：风险缺口怎么量、保险与再保险怎么分层、巨灾债券怎么定价与触发、公共后备该不该兜底。文中的数字是教学算例，不对应任何一家公司的真实交易。

## 保险缺口：不是“没买保险”这么简单

保险缺口至少有三本账。第一是**经济缺口**：灾后总损失减去已获赔付。第二是**保险缺口**：可保损失中没有投保的部分。第三是**财政缺口**：政府最终承担、但没有预先列支的部分。三本账的分子分母不同，不能用一个“缺口率”概括。

缺口形成有四个原因。第一，风险不可保或难以定价：气候变化让历史损失数据不再代表未来。第二，承保能力有限：再保险资本在巨灾后会被消耗，价格上升。第三，可负担性：低收入家庭即使知道风险，也买不起足额保单。第四，激励问题：政府灾后救助会降低事前投保意愿，形成“免费期权”。

保险缺口不是越大越坏，也不是越小越好。缺口太大，灾后重建靠临时财政和家庭储蓄，恢复慢；缺口太小，可能意味着政府过度补贴或强制投保，压低风险信号。政策目标是**把风险价格传出去，同时保护最脆弱的人群**，而不是追求“零缺口”。

<figure>
  <svg role="img" aria-labelledby="fig-fin-061-zh-1-title fig-fin-061-zh-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-061-zh-1-title">经济损失、保险赔付与缺口</title>
    <desc id="fig-fin-061-zh-1-desc">三根柱形分别表示 200 亿元经济损失、80 亿元保险赔付和 120 亿元未覆盖缺口；数字为教学算例。</desc>
    <text x="230" y="22" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">经济损失、保险赔付与缺口</text>
    <line x1="60" y1="235" x2="430" y2="235" stroke="var(--border)" stroke-width="1"></line>
    <rect x="95" y="55" width="60" height="180" fill="var(--text)" opacity="0.35"></rect>
    <rect x="205" y="125" width="60" height="110" fill="var(--accent)" opacity="0.8"></rect>
    <rect x="315" y="85" width="60" height="150" fill="var(--accent)" opacity="0.35"></rect>
    <text x="125" y="45" font-size="9.5" fill="var(--text)" text-anchor="middle" font-family="inherit">200</text>
    <text x="235" y="115" font-size="9.5" fill="var(--text)" text-anchor="middle" font-family="inherit">80</text>
    <text x="345" y="75" font-size="9.5" fill="var(--text)" text-anchor="middle" font-family="inherit">120</text>
    <text x="125" y="258" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">经济损失</text>
    <text x="235" y="258" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">保险赔付</text>
    <text x="345" y="258" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">缺口</text>
    <text x="60" y="288" font-size="9" fill="var(--muted)" font-family="inherit">单位：亿元；缺口不是“没买保险”的同义词，还包含保额不足与赔付上限</text>
  </svg>
  <figcaption>图 1：经济损失、保险赔付与缺口。一次 200 亿元的经济损失中，保险赔付 80 亿元，未覆盖缺口 120 亿元。数字为教学算例，实际缺口还要区分可保损失与不可保损失。</figcaption>
</figure>

## 风险分层：从免赔额到公共后备

一笔气候损失通常按**分层**（layering）处理。最底层是投保人的免赔额和自留额；第二层是 primary insurer 的保单赔付；第三层是再保险；第四层是巨灾债券或其他资本市场工具；最上层是政府或国际援助的公共后备。

分层的经济含义是：不同主体承担不同概率的损失。免赔额让投保人承担高频小损失，避免小额理赔的管理成本；再保险承担低频大损失，保护原保险人的偿付能力；巨灾债券把尾部风险卖给机构投资者；公共后备承担“市场不愿承保、但社会不能不管”的极端层。

每一层都有代价。免赔额太高，家庭会在小灾后陷入现金流危机；再保险太贵，原保险人会减少承保或提高保费；巨灾债券有基差风险；公共后备可能挤出私人保险。分层设计不是把风险“消掉”，而是把风险分配给最有能力、最有信息、最有激励去管理它的人。

<figure>
  <svg role="img" aria-labelledby="fig-fin-061-zh-2-title fig-fin-061-zh-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-061-zh-2-title">气候风险的四层保护结构</title>
    <desc id="fig-fin-061-zh-2-desc">自下而上四层：0—20 亿元原保险人自留、20—80 亿元再保险、80—120 亿元巨灾债券、120 亿元以上政府后备；数字为教学算例。</desc>
    <text x="230" y="22" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">气候风险的四层保护结构</text>
    <rect x="100" y="200" width="260" height="40" fill="var(--accent)" opacity="0.45"></rect>
    <rect x="100" y="160" width="260" height="40" fill="var(--accent)" opacity="0.6"></rect>
    <rect x="100" y="120" width="260" height="40" fill="var(--accent)" opacity="0.75"></rect>
    <rect x="100" y="80" width="260" height="40" fill="var(--accent)" opacity="0.9"></rect>
    <text x="230" y="224" font-size="10" fill="var(--text)" text-anchor="middle" font-family="inherit">0—20 亿：原保险人自留</text>
    <text x="230" y="184" font-size="10" fill="var(--text)" text-anchor="middle" font-family="inherit">20—80 亿：再保险</text>
    <text x="230" y="144" font-size="10" fill="var(--text)" text-anchor="middle" font-family="inherit">80—120 亿：巨灾债券</text>
    <text x="230" y="104" font-size="10" fill="var(--text)" text-anchor="middle" font-family="inherit">120 亿以上：政府后备</text>
    <text x="230" y="270" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">损失从下往上走，每一层只承担自己区间的赔付</text>
  </svg>
  <figcaption>图 2：气候风险四层保护的机制。自下而上分别是原保险人自留、再保险、巨灾债券和政府后备；每层只承担约定区间内的损失。数字为教学算例，实际分层还会加入免赔额、共保和限额。</figcaption>
</figure>

## 巨灾债券：把尾部风险卖给资本市场

巨灾债券（catastrophe bond）是一种保险连结证券。投资者先付本金，发行人用这笔钱作抵押；如果约定的巨灾没有触发，投资者按期收息并拿回本金；如果触发，本金的一部分或全部被减记，用于赔付。

债券的核心参数是**触发条件**、**附着点**、** exhaust 点**和**预期损失**。触发可以是行业损失、指数、参数（如震级、风速、降雨量）或 indemnity（实际赔付）。参数触发结算快、透明度高，但存在**基差风险**：实际损失和参数不完全对应。

假设一只 1 亿美元面值的巨灾债券，期限 3 年，票息为 SOFR + 4%，预期年损失 2.5%，即每年预期减记 250 万美元。投资者要求的收益大致是“无风险利率 + 风险溢价 + 流动性溢价 − 预期损失”。如果预期损失被低估，票息看起来高，实际风险更大；如果触发门槛太高，债券可能永远不触发，保护层就形同虚设。

巨灾债券的优势是把保险风险与资本市场连接，扩大承保能力；缺点是基差风险、模型风险、流动性风险和发行成本。它不是“更便宜的保险”，而是“另一种承担尾部风险的方式”。

<figure>
  <svg role="img" aria-labelledby="fig-fin-061-zh-3-title fig-fin-061-zh-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-061-zh-3-title">巨灾债券的本金、票息与触发</title>
    <desc id="fig-fin-061-zh-3-desc">左侧投资者支付本金，右侧发行人用抵押账户持有；中间箭头表示按期付息，触发时本金减记用于赔付。数字为教学算例。</desc>
    <text x="230" y="22" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">巨灾债券的本金、票息与触发</text>
    <rect x="40" y="90" width="110" height="70" rx="5" fill="var(--accent)" opacity="0.25"></rect>
    <text x="95" y="118" font-size="10" fill="var(--text)" text-anchor="middle" font-family="inherit">投资者</text>
    <text x="95" y="138" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">支付本金 100 亿</text>
    <rect x="310" y="90" width="110" height="70" rx="5" fill="var(--accent)" opacity="0.5"></rect>
    <text x="365" y="118" font-size="10" fill="var(--text)" text-anchor="middle" font-family="inherit">发行人</text>
    <text x="365" y="138" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">抵押账户</text>
    <line x1="150" y1="110" x2="310" y2="110" stroke="var(--accent)" stroke-width="2"></line>
    <polygon points="310,110 298,104 298,116" fill="var(--accent)"></polygon>
    <text x="230" y="100" font-size="9" fill="var(--accent)" text-anchor="middle" font-family="inherit">本金</text>
    <line x1="310" y1="150" x2="150" y2="150" stroke="var(--text)" stroke-width="1.5" stroke-dasharray="4 3"></line>
    <polygon points="150,150 162,144 162,156" fill="var(--text)"></polygon>
    <text x="230" y="168" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">票息：无风险利率 + 4%</text>
    <text x="230" y="210" font-size="10" fill="var(--text)" text-anchor="middle" font-family="inherit">触发条件：行业损失或参数超过约定门槛</text>
    <text x="230" y="230" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">触发后本金减记，用于赔付；未触发则到期还本</text>
    <text x="230" y="270" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">预期年损失 2.5%–3%；票息高不等于风险低</text>
  </svg>
  <figcaption>图 3：巨灾债券的本金、票息与触发。投资者支付本金，发行人把本金放入抵押账户；未触发时按期付息并还本，触发时本金减记用于赔付。票息与预期损失、触发门槛和模型假设一起读。数字为教学算例。</figcaption>
</figure>

## 再保险与定价周期

再保险是原保险人的保险。再保险人承担超过一定自留额的大额损失，换取保费。再保险价格有周期：巨灾后资本减少，价格上升；资本充足后，价格下降。这个周期会传导到原保险保费和承保条件。

再保险的定价要看三个量：**期望损失**、**资本成本**和**费用**。期望损失是长期平均赔付；资本成本是再保险人为承担尾部风险需要持有的资本回报；费用是承保、管理和分销成本。若期望损失是 100，资本成本 30，费用 15，毛保费至少 145；若再保险人要求 12% 资本回报，资本成本会更高。

再保险不是无限的。一次大灾可能同时消耗多家再保险人的资本，导致后续承保能力下降。**侧挂车**（sidecar）、**巨灾基金**和**抵押再保险**等工具，都是为了在资本紧张时快速补充承保能力。它们的共同问题是：资本来得快，走得也快；灾后定价高，灾前定价低。

## 公共后备：谁付最后的账

公共后备有几种形式：政府灾害基金、主权保险、参数保险、灾后救助和税收减免。它们的共同目标是避免灾后财政被临时挤爆，但激励效果不同。

**事前基金**要求政府每年拨款，优点是灾前有准备、灾后不抢预算；缺点是大基金长期闲置，政治上也容易被挪作他用。**事前保险**让政府付保费，把风险转给市场；优点是价格透明，缺点是保费可能很高，且覆盖范围有限。**事后救助**最灵活，但会削弱事前投保激励，也容易在灾后扩大财政赤字。

公共后备的设计要回答三个问题：谁有资格获得、触发条件是什么、资金从哪来。没有清楚规则的后备，会在灾后变成政治博弈；规则太严，又可能让最需要帮助的人拿不到钱。**参数保险**可以加快赔付，但基差风险会把钱给到“参数触发但实际损失不大”的人，也可能漏掉“实际损失很大但参数没触发”的人。

<figure>
  <svg role="img" aria-labelledby="fig-fin-061-zh-4-title fig-fin-061-zh-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-061-zh-4-title">公共后备的比例与资金来源</title>
    <desc id="fig-fin-061-zh-4-desc">两组柱形比较“事前基金/事前保险”和“事后救助”下的私人保险与政府承担比例；事后救助的政府份额更高，但事前投保激励更弱。数字为教学示意。</desc>
    <text x="230" y="22" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">公共后备的比例与资金来源</text>
    <line x1="60" y1="235" x2="430" y2="235" stroke="var(--border)" stroke-width="1"></line>
    <rect x="95" y="85" width="55" height="150" fill="var(--accent)" opacity="0.7"></rect>
    <rect x="95" y="55" width="55" height="30" fill="var(--text)" opacity="0.35"></rect>
    <rect x="245" y="125" width="55" height="110" fill="var(--accent)" opacity="0.7"></rect>
    <rect x="245" y="55" width="55" height="70" fill="var(--text)" opacity="0.35"></rect>
    <text x="122" y="75" font-size="9" fill="var(--text)" text-anchor="middle" font-family="inherit">30</text>
    <text x="122" y="120" font-size="9" fill="var(--text)" text-anchor="middle" font-family="inherit">150</text>
    <text x="272" y="105" font-size="9" fill="var(--text)" text-anchor="middle" font-family="inherit">70</text>
    <text x="272" y="165" font-size="9" fill="var(--text)" text-anchor="middle" font-family="inherit">110</text>
    <text x="122" y="258" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">事前基金/保险</text>
    <text x="272" y="258" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">事后救助</text>
    <text x="60" y="285" font-size="9" fill="var(--muted)" font-family="inherit">浅色为政府承担，深色为私人保险；单位：亿元，教学示意</text>
  </svg>
  <figcaption>图 4：公共后备的比例与资金来源。事前基金或事前保险把更多损失放在灾前安排，政府承担份额较低；事后救助政府份额较高，但事前投保激励更弱。数字为教学示意，不是政策评估结果。</figcaption>
</figure>

## 气候风险：为什么缺口会扩大

气候变化通过三个渠道扩大缺口。第一，**频率与强度**：热浪、洪水、野火和风暴的尾部损失上升，历史定价模型失效。第二，**承保撤退**：在某些高风险地区，保险人选择不续保、缩小保障范围或大幅提价，形成“保险沙漠”。第三，**可负担性**：保费上涨快于收入，低收入家庭退出保险，缺口从“没买”变成“买不起”。

适应投资可以降低物理风险，但适应本身需要资金，而且有分配问题。海堤、排水、防火带和建筑规范能减少损失，却往往惠及有房产的人；租户和低收入社区可能被排除。保险设计可以把适应激励嵌进去：对完成防洪改造的房产给予保费折扣，对高风险新建项目提高保费或限制承保。

气候风险的另一个难点是**归因**：单次灾害不能简单归因于气候变化，但损失分布的变化可以用统计模型估计。保险定价需要的是“未来概率”，而不是“这次灾害是不是气候变化造成的”。这两件事不能混。

## 数值算例：一层再保险和一只巨灾债券

假设某地区一年发生大灾的概率 1%，一次大灾的经济损失 200 亿元。原保险人自留 20 亿元，再保险承担 20 亿到 80 亿元的层，巨灾债券承担 80 亿到 120 亿元的层，政府后备承担 120 亿元以上。

期望损失：再保险层为 \(0.01\times(80-20)=0.6\) 亿元；债券层为 \(0.01\times(120-80)=0.4\) 亿元。若再保险附加费用和资本成本为期望损失的 1.5 倍，再保险保费约 \(0.6\times1.5=0.9\) 亿元；债券票息若为无风险利率加 4% 风险溢价，100 亿元面值年息约 4 亿元，但预期减记只有 0.4 亿元。投资者承担的是“小概率全损”，不是“每年稳定损失”。

这里的关键不是保费高低，而是**保护层是否真的在灾后赔付**。如果债券触发门槛设在 150 亿元，而再保险只到 80 亿元，中间 80—150 亿元就没有保护；如果触发是参数，实际损失 130 亿元但参数未达标，债券可能不赔。分层图上的每一个空隙，都是灾后要由家庭、企业或政府填的洞。

| 层级 | 承担主体 | 触发/口径 | 主要风险 |
| --- | --- | --- | --- |
| 0—20 亿 | 原保险人自留 | 免赔额/自留额 | 偿付能力 |
| 20—80 亿 | 再保险 | 实际赔付 | 再保险定价周期 |
| 80—120 亿 | 巨灾债券 | 行业损失/参数 | 基差风险、模型风险 |
| 120 亿以上 | 政府后备 | 灾害认定/财政程序 | 政治与预算压力 |

## 边界与反例

第一，**保险不是减灾**。保险把损失从灾后转到灾前，但不一定减少总损失；减灾要靠建筑规范、土地利用和预警。第二，**巨灾债券不是万能**。它扩大承保能力，但基差风险可能让赔付与需求错位。第三，**公共后备不是免费**。政府承担最后损失，最终由纳税人或未来预算支付。第四，**气候归因不能替代定价**。单次事件的归因研究不能直接变成保费；定价需要概率分布。第五，**跨国比较要小心**。保险渗透率、政府角色、建筑规范和灾害类型不同，缺口率不能直接比较。

## 口径表：五个不能混的字段

| 字段 | 含义 | 常见错法 |
| --- | --- | --- |
| 经济损失 | 灾后总损失 | 与保险赔付混为一谈 |
| 保险缺口 | 可保损失中未投保部分 | 当成总损失 |
| 再保险层 | 再保险人承担的区间 | 忽略附着点与 exhaust 点 |
| 基差风险 | 参数赔付与实际损失的差 | 当成信用风险 |
| 公共后备 | 政府最后承担的部分 | 当成免费资金 |

## 常见误读

**误读一：有保险就没有缺口。** 保险覆盖范围、免赔额、赔付上限和偿付能力都会留下缺口。

**误读二：巨灾债券利息高，所以更安全。** 高票息可能来自被低估的尾部风险；要看触发结构和模型假设。

**误读三：政府兜底就能稳定市场。** 没有规则和资金的事后救助会削弱事前投保，也会在灾后挤占其他预算。

**误读四：气候适应能消除风险。** 适应降低概率和损失，但不能把尾部风险降到零；保险和后备仍需存在。

**误读五：参数保险比传统保险更好。** 参数触发结算快，但基差风险可能让真正受损的人拿不到钱。

## 练习

1. 用 1% 概率、200 亿元损失、20—80 亿元再保险层，重算再保险期望损失；若概率升到 2%，结果如何？
2. 若巨灾债券面值 100 亿元、预期年损失 3%，票息为无风险利率加 5%，投资者的预期净收益是多少？
3. 解释附着点、exhaust 点和触发条件三者的区别，各举一个例子。
4. 参数保险的基差风险在什么情况下最大？举两个例子。
5. 为什么灾后救助会降低事前投保意愿？用期权类比解释。
6. 设计一个三层保护结构，写明每层的承担主体、金额和触发条件。
7. 若政府把公共后备从 120 亿元以上降到 100 亿元以上，哪些主体承担了更多风险？
8. 气候适应投资如何降低保险缺口？举两个定价或承保条件上的例子。
9. 为什么单次灾害的归因研究不能直接用于保费定价？
10. 写一条给监管者的建议，必须同时包含消费者保护、基差风险和公共后备三项。
11. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“保险缺口”相关来源是否真的支持原句，一项查反事实是否可证伪。
12. **来源对比。** 比较来源[1]《sigma research: catastrophe losses and insurance protection gap》与来源[2]对同一事件的处理：它们的口径、时间范围或侧重点有何差异？哪一项差异会改变你的判断？
13. **来源复核（高阶）。** 在《气候风险与保险缺口：巨灾债券、再保险与公共后备》中，核心来源[1]《sigma research: catastrophe losses and insurance protection gap》（Swiss Re）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
14. **跨文综合（高阶）。** 本文「关联」指出：先修：FIN-035 保险原理：风险池、定价与准备金。请结合《气候风险与保险缺口：巨灾债券、再保险与公共后备》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**13.** 参考答案：来源[1]为 Swiss Re 的《sigma research: catastrophe losses and insurance protection gap》（https://www.swissre.com/institute/research/sigma-research.html，访问日期 2026-11-26），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**14.** 参考答案：先修：FIN-035 保险原理：风险池、定价与准备金。结合本文的核心内容：气候损失越来越大，保险和再保险只能覆盖一部分；巨灾债券把风险转给资本市场，公共后备承担最后一段，但每一层都有基差和激励代价。 作答时还应写出边界或反例：第一，保险不是减灾。保险把损失从灾后转到灾前，但不一定减少总损失；减灾要靠建筑规范、土地利用和预警。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 关联

- 先修：FIN-035 保险原理：风险池、定价与准备金
- 延伸：FIN-060 私募信贷：直接贷款、利差与周期
- 延伸：ECO-074 卫生经济学：医疗保险、道德风险与健康生产
- 延伸：MKT-070 新兴市场资产：货币、主权与本地风险

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-061-01"></div>

<div data-photo="PH-FIN-061-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Swiss Re | 用于核对全球巨灾损失、保险缺口与 sigma 口径。 |
| [2] Munich Re | 用于核对气候相关灾害损失、趋势与再保险视角。 |
| [3] World Bank | 用于核对灾害风险融资、主权保险与公共后备的制度工具。 |
| [4] Bank of England | 用于核对气候金融风险、保险与监管框架。 |
| [5] IMF | 用于核对气候宏观风险、财政空间与政策工具入口。 |
| [6] FINRA | 作为同模块（FIN-M14）的背景延伸来源，用于对照相关制度、统计口径或术语背景；不用于支持本文新增的具体数字或因果结论。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Coverage of social insurance programs in 4th quintile (% of population)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Informal payments to public officials (% of firms)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Public private partnerships investment in energy (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Public private partnerships investment in ICT (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Public private partnerships investment in transport (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Swiss Re Institute. *sigma research: catastrophe losses and insurance protection gap*. <https://www.swissre.com/institute/research/sigma-research.html>（访问日期：2026-11-26）
2. Munich Re. *Climate change and its consequences*. <https://www.munichre.com/en/risks/climate-change.html>（访问日期：2026-11-26）
3. World Bank. *Disaster Risk Financing and Insurance Program*. <https://www.worldbank.org/en/programs/disaster-risk-financing-and-insurance-program>（访问日期：2026-11-26）
4. Bank of England. *Climate change and financial risk*. <https://www.bankofengland.co.uk/climate-change>（访问日期：2026-11-26）
5. International Monetary Fund. *Climate change*. <https://www.imf.org/en/Topics/climate-change>（访问日期：2026-11-26）
6. FINRA. *Insurance*. FINRA. <https://www.finra.org/investors/investing/investment-products/insurance>（访问日期：2026-11-05）
7. World Bank. *Coverage of social insurance programs in 4th quintile (% of population) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/per_si_allsi.cov_q4_tot>（访问日期：2026-12-19）
8. World Bank. *Informal payments to public officials (% of firms) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.CORR.ZS>（访问日期：2026-12-19）
9. World Bank. *Public private partnerships investment in energy (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IE.PPN.ENGY.CD>（访问日期：2026-12-19）
10. World Bank. *Public private partnerships investment in ICT (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IE.PPN.ICTI.CD>（访问日期：2026-12-19）
11. World Bank. *Public private partnerships investment in transport (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IE.PPN.TRAN.CD>（访问日期：2026-12-19）
