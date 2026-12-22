---
lang: zh-CN
title: 公共品与共同池资源：自愿供给为什么会失败
slug: public-goods-and-common-pool-resources
summary: >-
  公共品同时具有非排他性和非竞争性，共同池资源具有竞争性但难以排他；两者都会让“搭便车”和“过度使用”成为默认结果。本文把萨缪尔森条件、自愿供给缺口和共同池的配额规则放进同一张账，说明政府、俱乐部和社区治理各自能解决哪一段。
---


## 定义

**公共品**（public good）指同时具有非排他性和非竞争性的物品：一个人消费不会阻止别人消费，也无法把不付费的人排除在外[1]。**共同池资源**（common-pool resource）则具有竞争性、但难以排他：多捕一条鱼会减少别人可捕的鱼，却很难阻止未付费者进入渔场[2]。**俱乐部物品**（club good）可以排他、但一段时间内非竞争，例如收费公路和会员制数据库。

四个概念常被混为一谈。排他性是“能不能收费并排除不付费者”，竞争性是“一个人用掉后，别人还能不能用”。把这两个维度交叉，才得到私人物品、俱乐部物品、公共品和共同池资源四类。公共品不是“政府生产的物品”，共同池资源也不是“公共品”。

## 直觉

假设一个小区要修防洪堤，四户人家都受益，且无法把任何一户排除在外。只要堤修好，四户都能受到保护；这就是非排他性。多保护一户，不会让其他三户少受保护；这就是非竞争性。

现在让四户自愿出钱。每户都会想：如果别人出钱修堤，我不出也能受益；如果别人不出，我一家出钱也修不成。于是“等别人出”成为理性选择，结果是谁都不出，堤修不起来。这不是因为大家不想要堤，而是因为收益无法被付费者独占。共同池资源的问题相反：渔场很难阻止人进入，但每多捕一吨，别人可捕的量就少一吨，于是“先用先得”变成默认规则，直到资源被耗尽。

## 正式表达

设第 `i` 户对公共品数量 `G` 的边际收益为 `MB_i(G)`，公共品的边际成本为 `MC(G)`。萨缪尔森条件要求所有受益者的边际收益之和等于边际成本：

`Σ MB_i(G) = MC(G)`

只要总边际收益大于边际成本，增加公共品就是有效率的[1]。但自愿供给时，每户只按自己的 `MB_i` 决定出多少，不会把别人的收益计入自己的支付意愿。若每户都以为别人会出，纳什均衡可能落在 `G = 0` 或远低于萨缪尔森水平的位置。自愿供给缺口可以写成：

`Gap = G* − G_voluntary`

共同池资源则用“提取量”而非“供给量”表达。设资源再生速度为 `R`，总提取为 `H`，可持续条件近似为 `H ≤ R`。当每个使用者都按自己的短期收益最大化，`H` 会超过 `R`，资源存量下降；这就是“公地悲剧”的算术版本[2]。

## 适用条件

萨缪尔森条件和自愿供给缺口有明确前提：

1. **边际收益可加总。** 如果公共品的受益者无法识别、收益难以货币化，`Σ MB_i` 只能近似。
2. **非排他性成立。** 一旦技术或制度能把不付费者排除，俱乐部收费可能比一般税收更合适。
3. **非竞争性成立。** 如果使用会拥堵，公共品就变成俱乐部物品或共同池资源，需要容量规则。
4. **政府供给也有成本。** 税收筹资、行政执行和寻租都会消耗效率；公共品应由政府供给，不等于所有公共品都应由中央政府直接生产。
5. **共同池资源需要可执行的配额。** 配额、产权、社区规则都能用，但必须解决监测、惩罚和退出问题[3][4]。

## 例子与计算

四户对防洪堤的边际收益分别为 80、60、40、20（单位：元/年，教学假设），边际成本为 120 元/年。总边际收益为 200 元，大于 120 元，按萨缪尔森条件应当修堤。

但自愿供给时，每户单独面对的成本都是 120 元：收益 80 的一户不愿独自承担，收益 20 的一户更不愿。若四户同时承诺，搭便车者仍可享受堤坝；均衡很容易落到“都不出”。总收益 200 元与成本 120 元之间的 80 元净收益，就是集体行动没有自动实现的效率空间。

再看渔场。资源再生量 `R = 100` 吨/年，10 个使用者各捕 12 吨，总捕获 `H = 120` 吨，超过再生量 20 吨。若把配额设为每人 10 吨，总捕获回到 100 吨；但配额需要监测每条船的捕获量，并对超捕实施可信处罚。没有监测和处罚，配额只是纸面数字。以上数字均为教学假设，不是真实渔场数据。

## 制度比较

公共品和共同池资源没有唯一正确的制度。四种常见安排各有适用边界：

| 制度 | 谁付费 | 主要解决 | 典型失败 |
| --- | --- | --- | --- |
| 一般税收 | 纳税人按税制分担 | 非排他、非竞争的公共品 | 偏好显示不足、支出浪费 |
| 俱乐部收费 | 使用者按会员费分担 | 可排他、容量内非竞争 | 排他成本高、容量拥堵 |
| 社区规则 | 成员按约定分担 | 边界清楚的小型共同池 | 规模扩大后监测失效 |
| 产权与市场 | 产权人付费或交易 | 可界定、可交易的资源 | 产权界定成本高、外部性残留 |

一般税收适合国防、基础研究这类无法排除受益者的公共品，但税收不能显示每个人真实的边际收益，预算规模容易被政治周期推高。俱乐部收费适合收费公路、数据库，排他技术一旦成熟，收费可以回收固定成本；但容量接近上限时，非竞争性消失，会员费必须让位于拥堵定价。社区规则适合小型渔场、灌溉系统，前提是成员边界清楚、监测便宜、惩罚可信；成员一多、退出者一多，规则就会退化。产权与市场适合可界定的水域、林地，但产权界定本身有成本，且可能把弱势使用者排除在外。

这张表不提供“最优制度”的排序。它只提醒：先判断物品的排他性、竞争性和监测成本，再选制度；制度错配比“政府大一点还是小一点”更常见。

## 图表

<figure>
<svg role="img" aria-labelledby="fig-public-goods-and-common-pool-resources-1-title fig-public-goods-and-common-pool-resources-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-public-goods-and-common-pool-resources-1-title">公共品供给的搭便车机制链</title>
<desc id="fig-public-goods-and-common-pool-resources-1-desc">五步链：非排他性、无法收费、搭便车、自愿出资不足、供给缺口。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">公共品供给断在哪一步</text>
<text x="24" y="54" font-size="11" text-anchor="start">非排他性让受益者无法被收费，搭便车使自愿出资落到零。</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">非排他性</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">无法排除</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">不能收费</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">收入=0</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">搭便车</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">等别人出</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">自愿出资</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">40 元</text>
<rect x="502" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="557" y="140" font-size="12" text-anchor="middle">供给缺口</text>
<text x="557" y="184" font-size="12" text-anchor="middle" font-weight="700">60 元</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="491" y1="160" x2="501" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">数字为教学假设；单位：元/年。</text>
</g>
</svg>
<figcaption>图 1：公共品供给的搭便车机制链；数字为教学假设，单位为元/年。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-public-goods-and-common-pool-resources-2-title fig-public-goods-and-common-pool-resources-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-public-goods-and-common-pool-resources-2-title">四户边际收益与公共品成本</title>
<desc id="fig-public-goods-and-common-pool-resources-2-desc">四户收益分别为 80、60、40、20 元，总收益 200 元，成本 120 元。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">四户收益加总够，但自愿供给不够</text>
<text x="24" y="54" font-size="11" text-anchor="start">总收益 200 元超过成本 120 元；单户收益都低于成本，谁也不愿</text>
<text x="24" y="68" font-size="11" text-anchor="start">独自承担。</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">第 1 户</text>
<rect x="178" y="78" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">80 元</text>
<text x="20" y="145" font-size="12">第 2 户</text>
<rect x="178" y="126" width="270" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">60 元</text>
<text x="20" y="193" font-size="12">第 3 户</text>
<rect x="178" y="174" width="180" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="191" font-size="12" font-weight="700">40 元</text>
<text x="20" y="241" font-size="12">第 4 户</text>
<rect x="178" y="222" width="90" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="239" font-size="12" font-weight="700">20 元</text>
<text x="24" y="292" font-size="11" text-anchor="start">教学假设；单位：元/年。</text>
</g>
</svg>
<figcaption>图 2：四户边际收益与公共品成本的算例；教学假设，单位：元/年。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-public-goods-and-common-pool-resources-3-title fig-public-goods-and-common-pool-resources-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-public-goods-and-common-pool-resources-3-title">四类物品的排他性—竞争性矩阵</title>
<desc id="fig-public-goods-and-common-pool-resources-3-desc">二维矩阵：可排他可竞争为私人物品，可排他非竞争为俱乐部物品，不可排他可竞争为共同池资源，不可排他非竞争为公共品。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">排他性与竞争性把四类物品分开</text>
<text x="24" y="54" font-size="11" text-anchor="start">横轴排他性，纵轴竞争性；四象限分别是私人物品、俱乐部物品、共同池资源</text>
<text x="24" y="68" font-size="11" text-anchor="start">和公共品。</text>
<text x="40" y="68" font-size="11">非竞争</text>
<text x="40" y="286" font-size="11">竞争</text>
<text x="110" y="314" font-size="11" text-anchor="middle">难排他</text>
<text x="500" y="314" font-size="11" text-anchor="middle">可排他</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">公共品</text>
<text x="108" y="130" font-size="11" text-anchor="start">非排他、非竞争；搭便车</text>
<text x="108" y="170" font-size="11" font-weight="700">路灯、防洪堤</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">俱乐部物品</text>
<text x="350" y="130" font-size="11" text-anchor="start">可排他、非竞争；收会员费</text>
<text x="350" y="170" font-size="11" font-weight="700">收费公路、数据库</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">共同池资源</text>
<text x="108" y="244" font-size="11" text-anchor="start">难排他、竞争；过度使用</text>
<text x="108" y="284" font-size="11" font-weight="700">渔场、地下水</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">私人物品</text>
<text x="350" y="244" font-size="11" text-anchor="start">可排他、竞争；价格配置</text>
<text x="350" y="284" font-size="11" font-weight="700">苹果、汽车</text>
</g>
</svg>
<figcaption>图 3：四类物品的排他性—竞争性矩阵；分类示意，不含统计数据。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-public-goods-and-common-pool-resources-4-title fig-public-goods-and-common-pool-resources-4-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-public-goods-and-common-pool-resources-4-title">共同池配额的可执行性边界</title>
<desc id="fig-public-goods-and-common-pool-resources-4-desc">三区决策图：监测成本低于 10% 可社区规则，10% 至 30% 需共同监测，高于 30% 需政府强制。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">配额什么时候能从纸面变成规则</text>
<text x="24" y="54" font-size="11" text-anchor="start">按监测成本分三段：低成本可社区自管，中成本需共同监测，高成本才需要政</text>
<text x="24" y="68" font-size="11" text-anchor="start">府强制。</text>
<line x1="40" y1="190" x2="600" y2="190" stroke="currentColor" stroke-width="1.2" opacity=".55"/>
<rect x="40" y="160" width="186.66666666666666" height="60" fill="currentColor" opacity="0.06" stroke="currentColor" stroke-width="1"/>
<text x="133.33333333333331" y="182" font-size="12" text-anchor="middle">社区自管</text>
<text x="133.33333333333331" y="206" font-size="10" text-anchor="middle">边界清楚、成员少</text>
<rect x="226.66666666666666" y="160" width="186.66666666666666" height="60" fill="currentColor" opacity="0.1" stroke="currentColor" stroke-width="1"/>
<text x="320" y="182" font-size="12" text-anchor="middle">共同监测</text>
<text x="320" y="206" font-size="10" text-anchor="middle">按船/按户记录</text>
<rect x="413.3333333333333" y="160" width="186.66666666666666" height="60" fill="currentColor" opacity="0.14" stroke="currentColor" stroke-width="1"/>
<text x="506.66666666666663" y="182" font-size="12" text-anchor="middle">政府强制</text>
<text x="506.66666666666663" y="206" font-size="10" text-anchor="middle">跨区、退出者多</text>
<line x1="226.66666666666666" y1="148" x2="226.66666666666666" y2="232" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="226.66666666666666" y="252" font-size="11" text-anchor="middle">10%</text>
<line x1="413.3333333333333" y1="148" x2="413.3333333333333" y2="232" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="413.3333333333333" y="252" font-size="11" text-anchor="middle">30%</text>
<text x="24" y="286" font-size="11" text-anchor="start">阈值 10%/30% 为教学假设，不是实测。</text>
</g>
</svg>
<figcaption>图 4：共同池配额的可执行性边界；监测成本阈值 10%/30% 为教学假设。</figcaption>
</figure>

四张图分别回答：公共品供给为什么会断在“搭便车”这一步；四户的收益加总如何超过成本、但自愿供给仍然不足；排他性与竞争性如何把四类物品分开；以及配额在什么条件下才从纸面变成可执行规则。图中数字均为教学假设。

## 失败模式

制度选对了，执行仍可能失败。常见失败模式有四类：

**政府供给的偏好错配。** 公共品的边际收益难以逐户测量，预算规模容易按政治可见度而非真实收益分配。结果可能是修了使用率很低的地标工程，却削减了维护预算。

**俱乐部排他与容量拥堵。** 收费公路用价格排除非付费者，但车流接近容量时，非竞争性消失；会员费若不改成拥堵费，路会堵死。

**社区规则的规模极限。** 小渔场靠熟人监督可以维持配额；成员增加到几百人、外来船只增多后，监测和惩罚成本上升，规则容易退化为“谁先捕谁得”。

**产权界定的排除效应。** 把公共池资源切成私人产权，可能提高投资和养护激励，也可能把依赖该资源生存的低收入使用者排除在外；效率提高不等于分配可接受。

这四类失败不是“政府一定失败”或“市场一定失败”的证据。它们说明：制度比较要同时看效率、分配和监测成本，不能只看所有权标签。

## 常见误解

**误解一：公共品就是政府提供的物品。** 公共品按排他性和竞争性定义，政府也可以生产私人物品；公共品也可以由社区、俱乐部或慈善机构提供。

**误解二：共同池资源等于公共品。** 共同池资源有竞争性，多一个人使用会减少别人可用的量；公共品在容量内没有这种竞争性。把渔场当公共品，会低估过度捕捞；把公共品当共同池资源，会误设配额。

**误解三：自愿供给一定失败。** 小群体、强互惠、可监测的社区可以靠规范解决一部分共同池问题；奥斯特罗姆的研究记录了这类成功案例，但它们依赖边界、规则、监测和分级惩罚，不是“靠自觉”三个字[4]。

## 练习

1. 概念辨别：把“城市路灯”“收费高速公路”“深海渔场”“苹果”分别放进私人物品、俱乐部物品、公共品、共同池资源四类，并说明每一个的排他性和竞争性。
2. 计算：四户边际收益为 90、70、50、30，边际成本为 150。复算总边际收益，判断是否满足萨缪尔森条件，并写出净收益。
3. 计算：若上题四户中只有收益 90 的一户愿意支付全部 150，净收益是多少？为什么另外三户不愿分担？
4. 边界：一个公共品在什么条件下会变成俱乐部物品？给出一个拥堵或容量约束的例子。
5. 比较：公共品供给不足和共同池资源过度使用，分别缺少的是“支付意愿”还是“提取约束”？各写一句话。
6. 规则设计：为 10 个使用者的渔场写一条配额规则，必须包含监测方式、超捕处罚和规则调整机制。
7. 阅读：用本文的“排他性—竞争性”矩阵判断一个你熟悉的资源，指出它最容易被误分到哪一类，以及误分会带来什么政策错误。
8. **机制链。** 把“公共品与共同池资源”到“自愿供给与集体行动”的传导写成三步，指出哪一步最依赖未言明的假设。
9. **图表解读。** 观察图 1“公共品供给的搭便车机制链”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
10. **回源核对。** 回到来源[1]《Principles of Economics 3e, 13.3 Public Goods》，找出正文关于“公共品与共同池资源”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《公共品与共同池资源：自愿供给为什么会失败》中哪一个结论需要重写。
11. **来源复核（高阶）。** 在《公共品与共同池资源：自愿供给为什么会失败》中，核心来源[1]《Principles of Economics 3e, 13.3 Public Goods》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
12. **跨文综合（高阶）。** 本文「关联」指出：先修 ECO-010；深化 ECO-038；应用 ECO-045；相邻 ECO-030。请结合《公共品与共同池资源：自愿供给为什么会失败》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**11.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 13.3 Public Goods》（https://openstax.org/books/principles-economics-3e/pages/13-3-public-goods，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**12.** 参考答案：先修 ECO-010；深化 ECO-038；应用 ECO-045；相邻 ECO-030。结合本文的核心内容：公共品（public good）指同时具有非排他性和非竞争性的物品：一个人消费不会阻止别人消费，也无法把不付费的人排除在外[1]。 作答时还应写出边界或反例：萨缪尔森条件和自愿供给缺口有明确前提： 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 关联

先修 ECO-010；深化 ECO-038；应用 ECO-045；相邻 ECO-030。

- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-049-01"></div>

<div data-photo="PH-ECO-049-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 支持公共品的非排他性、非竞争性与搭便车问题的定义。 |
| [2] OpenStax | 支持外部性、共同池资源过度使用与市场失灵的基础机制。 |
| [3] OpenStax | 支持配额、产权和价格工具在环境资源治理中的适用条件。 |
| [4] World Bank | 支持集体行动、治理规则与执行能力对公共资源结果的影响。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Access to electricity, rural (% of rural population)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“140000:COLLECTIVE CONSUMPTION EXPENDITURE BY GOVERNMENT”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“1400000:COLLECTIVE CONSUMPTION EXPENDITURE BY GOVERNMENT”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“HOI: Science Proficiency Level 2, Public schools”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“HOI: Science Proficiency Level 3, Public schools”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Renewable internal freshwater resources, total (billion cubic meters)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 13.3 Public Goods*. OpenStax, accessed 2026-10-30. <https://openstax.org/books/principles-economics-3e/pages/13-3-public-goods>
2. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 12.1 The Economics of Pollution*. OpenStax, accessed 2026-10-30. <https://openstax.org/books/principles-economics-3e/pages/12-1-the-economics-of-pollution>
3. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 12.3 Market-Oriented Environmental Tools*. OpenStax, accessed 2026-10-30. <https://openstax.org/books/principles-economics-3e/pages/12-3-market-oriented-environmental-tools>
4. World Bank, *World Development Report 2017: Governance and the Law*. World Bank, accessed 2026-11-21. <https://www.worldbank.org/en/publication/wdr2017>
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
7. World Bank. *Access to electricity, rural (% of rural population) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/EG.ELC.ACCS.RU.ZS>（访问日期：2026-12-19）
8. World Bank. *140000:COLLECTIVE CONSUMPTION EXPENDITURE BY GOVERNMENT — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/140000>（访问日期：2026-12-19）
9. World Bank. *1400000:COLLECTIVE CONSUMPTION EXPENDITURE BY GOVERNMENT — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1400000>（访问日期：2026-12-19）
10. World Bank. *HOI: Science Proficiency Level 2, Public schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.hoi.Scie.pl_2.pub>（访问日期：2026-12-19）
11. World Bank. *HOI: Science Proficiency Level 3, Public schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.hoi.Scie.pl_3.pub>（访问日期：2026-12-19）
12. World Bank. *Renewable internal freshwater resources, total (billion cubic meters) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ER.H2O.INTR.K3>（访问日期：2026-12-19）
