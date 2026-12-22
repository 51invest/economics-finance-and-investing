---
lang: zh-CN
title: 关税、配额与贸易协定：贸易壁垒的福利账
slug: tariffs-quotas-trade-agreements-welfare-ledger
summary: >-
  关税和配额都抬高国内价格，但关税收入归政府、配额租金归许可证持有人，贸易协定则降低成员间壁垒而保留规则成本。福利账要把消费者损失、生产者收益、财政收入和效率损失分开记。
---


## 定义

**关税**（tariff）是对进口商品征收的税，按价格征收的叫从价关税，按数量征收的叫从量关税[1]。**进口配额**（import quota）直接限制可进口数量；配额下的高价差产生**配额租金**（quota rent），归谁取决于许可证分配[1]。**贸易协定**（trade agreement）是两个或多个经济体互相降低关税与非关税壁垒的互惠安排；世界贸易组织把这类安排称为区域贸易协定，并要求成员通报[2][3]。

三者都改变进口品的国内价格与数量，但收入归属和行政成本不同。本文把“贸易壁垒”作为统称，不把关税、配额和协定混成一种工具。

## 直觉

一件进口小家电到岸价 100 元。对它征 25% 关税，国内价格变成 125 元。国内厂商原来生产 20 万件，现在愿意生产 35 万件；消费者原来买 100 万件，现在只买 85 万件；进口从 80 万件降到 50 万件。消费者多付的钱没有消失，而是分成了三块：国内生产者多拿的收益、政府关税收入、以及被扭曲掉的效率损失。

配额也能把价格抬到 125 元，但它不直接给政府收入。配额许可证值 25 元/件，谁拿到许可证，谁就拿到这部分租金。贸易协定把成员之间的关税降下来，价格可能回到 100 元；但原产地规则、标准与海关手续仍会产生成本。

## 正式表达

从价关税下，国内价格与到岸价的关系是：

\[
P_d = P_w(1+t)
\]

其中 \(P_w\) 是到岸价，\(t\) 是从价税率。进口量等于国内需求减国内供给：

\[
M = Q_d(P_d) - Q_s(P_d)
\]

关税收入为：

\[
R_t = t P_w M
\]

配额把进口量固定为 \(M_q\)，国内价格由 \(Q_d(P_d)-Q_s(P_d)=M_q\) 决定；配额租金为：

\[
R_q = (P_d-P_w)M_q
\]

在小国、竞争性市场、线性供需的简化下，关税的净福利变化可以写成：

\[
\Delta W = \Delta PS + \Delta CS + R_t = -(A+B)
\]

其中 A 是生产扭曲损失，B 是消费扭曲损失，生产者收益、消费者损失和关税收入三项转移相抵后只剩这两个三角形。

## 适用条件

1. 关税效果取决于市场结构和国内竞争；国内厂商若有市场势力，部分关税可能变成更高利润而不是更多产出（本文判断）。
2. 配额的关键不是数量上限本身，而是许可证如何分配、能否交易、租金归谁[1]。
3. 贸易协定的收益来自成员间壁垒下降，但原产地规则、卫生标准和海关程序会改变实际成本[2][3]。
4. 小国假设下，本国政策不改变世界价格；大国则可能通过需求变化影响世界价格，获得或损失贸易条件收益（本文判断）。
5. 调整成本真实存在：进口竞争部门的失业、地区衰退和再培训需求，不能被“总量收益”自动抵消[1]。
6. 关税与配额都可能被非关税壁垒替代；只盯税率会漏掉标准、许可和国营贸易等限制[1]。

## 例子与计算

假设某国小家电市场为线性供需，到岸价 100 元/件。自由贸易时：

| 项目 | 自由贸易 | 25% 关税 |
| --- | ---: | ---: |
| 国内价格（元/件） | 100 | 125 |
| 国内供给（万件） | 20 | 35 |
| 国内需求（万件） | 100 | 85 |
| 进口（万件） | 80 | 50 |

消费者剩余损失：

\[
25 \times 85 + \tfrac{1}{2}\times 25 \times 15 = 2{,}312.5
\]

生产者剩余增加：

\[
25 \times 20 + \tfrac{1}{2}\times 25 \times 15 = 687.5
\]

关税收入：

\[
25 \times 50 = 1{,}250
\]

净福利变化为 \(-2{,}312.5 + 687.5 + 1{,}250 = -375\) 万元/年。生产扭曲和消费扭曲各 187.5 万元，合计 375 万元，正好等于净损失。以上为教学假设，不是实际行业数据。

若改用 50 万件配额，价格同为 125 元，配额租金为 \(25 \times 50 = 1{,}250\) 万元。许可证拍卖且收入用于公共预算时，账面分配接近关税；许可证免费发给国内进口商时，租金成为私人收益；若外国出口商管理“自愿出口限制”，租金流向外国，国内净损失扩大到 1,625 万元（本文按同一供需假设计算）。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-tariff-mech-title fig-tariff-mech-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-tariff-mech-title">25% 关税从价格楔子到数量变化的机制链</title>
    <desc id="fig-tariff-mech-desc">到岸价 100 元，加 25% 关税后国内价格 125 元；国内供给从 20 万件升到 35 万件，需求从 100 万件降到 85 万件，进口从 80 万件降到 50 万件。教学机制图。</desc>
    <rect x="14" y="48" width="120" height="74" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="26" y="72" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">到岸价 100 元</text>
    <text x="26" y="94" font-size="10" fill="var(--muted)" font-family="inherit">进口成本基准</text>
    <text x="26" y="110" font-size="10" fill="var(--muted)" font-family="inherit">未含关税</text>
    <rect x="170" y="48" width="120" height="74" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="182" y="72" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">关税 25%</text>
    <text x="182" y="94" font-size="10" fill="var(--muted)" font-family="inherit">价格楔子 25 元</text>
    <text x="182" y="110" font-size="10" fill="var(--muted)" font-family="inherit">国内价 125 元</text>
    <rect x="326" y="48" width="120" height="74" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="338" y="72" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">数量响应</text>
    <text x="338" y="94" font-size="10" fill="var(--muted)" font-family="inherit">供给 20→35 万件</text>
    <text x="338" y="110" font-size="10" fill="var(--muted)" font-family="inherit">需求 100→85 万件</text>
    <line x1="134" y1="85" x2="170" y2="85" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="290" y1="85" x2="326" y2="85" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="154" width="432" height="54" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="178" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">进口 = 需求 − 国内供给</text>
    <text x="28" y="198" font-size="10" fill="var(--muted)" font-family="inherit">85 − 35 = 50 万件；自由贸易时 100 − 20 = 80 万件</text>
    <rect x="14" y="226" width="432" height="52" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="28" y="250" font-size="10.5" fill="var(--text)" font-family="inherit">福利分解：消费者损失 − 生产者收益 − 关税收入 = 净损失</text>
    <text x="28" y="268" font-size="10" fill="var(--muted)" font-family="inherit">价格楔子同时改变生产、消费和财政收入，不能只看进口下降。</text>
  </svg>
  <figcaption>图 1：25% 关税的机制链。到岸价 100 元加上 25 元关税后，国内价格 125 元，供给增加、需求下降、进口收缩；教学机制图，数字为假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-tariff-welfare-title fig-tariff-welfare-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-tariff-welfare-title">25% 关税算例的福利分解</title>
    <desc id="fig-tariff-welfare-desc">消费者损失 2,312.5 万元，生产者收益 687.5 万元，关税收入 1,250 万元，净福利损失 375 万元；生产扭曲和消费扭曲各 187.5 万元。单位为万元/年，教学算例。</desc>
    <line x1="70" y1="224" x2="430" y2="224" stroke="var(--border)" stroke-width="1.2"></line>
    <rect x="92" y="46" width="58" height="178" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="184" y="171" width="58" height="53" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <rect x="276" y="128" width="58" height="96" fill="var(--surface)" stroke="var(--border)"></rect>
    <rect x="368" y="195" width="58" height="29" fill="var(--accent)" opacity="0.55"></rect>
    <g fill="var(--text)" font-size="10" font-family="inherit" text-anchor="middle">
      <text x="121" y="38">−2,312.5</text>
      <text x="213" y="163">+687.5</text>
      <text x="305" y="120">+1,250</text>
      <text x="397" y="187">−375</text>
      <text x="121" y="244">消费者损失</text>
      <text x="213" y="244">生产者收益</text>
      <text x="305" y="244">关税收入</text>
      <text x="397" y="244">净福利</text>
    </g>
    <text x="70" y="24" font-size="10.5" fill="var(--muted)" font-family="inherit">单位：万元/年；价格为 100→125 元，进口 80→50 万件</text>
    <text x="70" y="286" font-size="10" fill="var(--muted)" font-family="inherit">生产扭曲 187.5 + 消费扭曲 187.5 = 净损失 375 万元。教学算例。</text>
  </svg>
  <figcaption>图 2：25% 关税的福利分解算例。消费者损失 2,312.5 万元，生产者收益 687.5 万元，关税收入 1,250 万元；净损失 375 万元，来自两个各 187.5 万元的扭曲三角形。单位为万元/年，数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-tariff-compare-title fig-tariff-compare-desc" viewBox="0 0 460 320" width="100%">
    <title id="fig-tariff-compare-title">关税、配额与贸易协定的对比</title>
    <desc id="fig-tariff-compare-desc">25% 关税与 50 万件配额都把国内价格推到 125 元、进口压到 50 万件；关税收入归政府，配额租金归许可证持有人，贸易协定把成员间价格降回 100 元但保留原产地与海关成本。教学对比表。</desc>
    <rect x="14" y="34" width="136" height="52" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="26" y="56" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">25% 关税</text>
    <text x="26" y="76" font-size="9.6" fill="var(--muted)" font-family="inherit">价格 125 / 进口 50</text>
    <rect x="162" y="34" width="136" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="174" y="56" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">50 万件配额</text>
    <text x="174" y="76" font-size="9.6" fill="var(--muted)" font-family="inherit">价格 125 / 进口 50</text>
    <rect x="310" y="34" width="136" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="322" y="56" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">成员间协定</text>
    <text x="322" y="76" font-size="9.6" fill="var(--muted)" font-family="inherit">价格 100 / 进口 80</text>
    <rect x="14" y="104" width="136" height="86" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="126" font-size="10" fill="var(--muted)" font-family="inherit">收入归政府</text>
    <text x="26" y="148" font-size="10" fill="var(--muted)" font-family="inherit">关税 1,250</text>
    <text x="26" y="170" font-size="10" fill="var(--muted)" font-family="inherit">行政成本较低</text>
    <rect x="162" y="104" width="136" height="86" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="174" y="126" font-size="10" fill="var(--muted)" font-family="inherit">租金归持证人</text>
    <text x="174" y="148" font-size="10" fill="var(--muted)" font-family="inherit">配额租金 1,250</text>
    <text x="174" y="170" font-size="10" fill="var(--muted)" font-family="inherit">分配规则关键</text>
    <rect x="310" y="104" width="136" height="86" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="322" y="126" font-size="10" fill="var(--muted)" font-family="inherit">成员间零关税</text>
    <text x="322" y="148" font-size="10" fill="var(--muted)" font-family="inherit">原产地规则</text>
    <text x="322" y="170" font-size="10" fill="var(--muted)" font-family="inherit">海关与标准成本</text>
    <rect x="14" y="208" width="432" height="54" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="232" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">同为进口限制，收入归属和行政成本不同</text>
    <text x="28" y="251" font-size="10" fill="var(--muted)" font-family="inherit">配额租金若流向外国出口商，国内净损失大于等值关税。</text>
    <rect x="14" y="276" width="432" height="34" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="297" font-size="10" fill="var(--muted)" font-family="inherit">协定降低成员间壁垒，但不自动消除非关税措施和调整成本。</text>
  </svg>
  <figcaption>图 3：关税、配额与贸易协定的对比。关税与配额在价格和进口量上可等价，但收入归属不同；协定降低成员间价格，却保留原产地、海关和标准成本。教学对比表，单位为元/件、万件、万元/年。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-tariff-boundary-title fig-tariff-boundary-desc" viewBox="0 0 460 340" width="100%">
    <title id="fig-tariff-boundary-title">贸易工具适用的六个边界</title>
    <desc id="fig-tariff-boundary-desc">检查市场结构、配额租金归属、原产地规则、国家大小、调整成本和替代性非关税壁垒；任一项改变，关税或配额的福利结论都会变。教学边界清单。</desc>
    <rect x="14" y="34" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="58" font-size="10.3" fill="var(--text)" font-family="inherit">1. 国内市场竞争吗？有市场势力时，关税可能变成利润而非产出</text>
    <rect x="14" y="80" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="104" font-size="10.3" fill="var(--text)" font-family="inherit">2. 配额租金归谁？拍卖、持证人还是外国出口商，分配结果不同</text>
    <rect x="14" y="126" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="150" font-size="10.3" fill="var(--text)" font-family="inherit">3. 原产地规则多严？越严，协定的实际自由化程度越低</text>
    <rect x="14" y="172" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="196" font-size="10.3" fill="var(--text)" font-family="inherit">4. 国家足够小吗？大国会改变世界价格，贸易条件收益另算</text>
    <rect x="14" y="218" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="242" font-size="10.3" fill="var(--text)" font-family="inherit">5. 调整成本能补偿吗？失业、地区衰退和再培训不能被总量收益抹平</text>
    <rect x="14" y="264" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="288" font-size="10.3" fill="var(--text)" font-family="inherit">6. 是否被非关税壁垒替代？标准、许可和海关程序同样限制进口</text>
    <text x="28" y="326" font-size="10" fill="var(--muted)" font-family="inherit">六项都改变结论；关税税率只是贸易政策的一个变量。</text>
  </svg>
  <figcaption>图 4：贸易工具适用的六个边界。市场结构、配额租金、原产地规则、国家大小、调整成本和非关税壁垒会改变福利结论；教学边界清单，不是政策建议表。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-041-tariff-weighted-5-zh-t wbf-eco-041-tariff-weighted-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-041-tariff-weighted-5-zh-t">加权平均适用关税税率（全部产品）：五国（2000—2011）</title>
<desc id="wbf-eco-041-tariff-weighted-5-zh-d">世界银行按贸易权重计算的适用最惠国关税平均税率，2000—2011 年五国完整年度序列，共 12 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,131.9 76.5,135.5 111.1,176.1 145.6,184.0 180.2,187.3 214.7,194.2 249.3,198.2 283.8,192.9 318.4,196.8 352.9,200.1 387.5,195.6 422.0,187.1"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,211.8 76.5,211.8 111.1,211.4 145.6,212.7 180.2,213.8 214.7,214.0 249.3,214.4 283.8,215.3 318.4,215.1 352.9,214.3 387.5,214.6 422.0,214.5"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,196.6 76.5,188.6 111.1,190.1 145.6,191.9 180.2,199.7 214.7,202.4 249.3,207.2 283.8,207.7 318.4,209.3 352.9,206.7 387.5,211.2 422.0,210.1"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,209.8 76.5,203.7 111.1,209.6 145.6,209.1 180.2,210.9 214.7,209.5 249.3,210.5 283.8,210.9 318.4,214.2 352.9,213.4 387.5,211.6 422.0,215.1"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,76.7 76.5,56.7 111.1,78.5 145.6,88.8 180.2,79.2 214.7,136.8 249.3,168.0 283.8,149.0 318.4,187.2 352.9,181.7 387.5,186.4 422.0,178.6"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">28.5 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-0.4 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2000</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2011</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 5：加权平均适用关税税率（全部产品）：五国（2000—2011）。单位：%；样本：2000—2011 年5国完整年度序列，共 12 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（TM.TAX.MRCH.WM.AR.ZS），见来源[13]；可复算数据表：docs/data-verification/wb-eco-041-tariff-weighted.csv。</figcaption>
</figure>

## 常见误解

**“关税一定由外国出口商支付。”** 只有在大国压价、外国厂商吸收成本时，部分关税才由出口方承担；小国进口商和消费者通常承担大部分（本文判断，基于供需归宿逻辑）。

**“配额和等值关税完全一样。”** 价格和数量可以相同，但配额租金的归属不同；许可证免费分配会把稀缺租金送给持证人[1]。

**“贸易协定等于零壁垒。”** 协定降低成员间关税，但原产地规则、标准、海关程序和排除清单仍决定实际市场准入[2][3]。

### 决策单：关税的价格楔子与福利分解、配额租金的归属、贸易协定的规则成本 怎么放进同一张表

这张单子不为《关税、配额与贸易协定：贸易壁垒的福利账》复述定义，而是把“关税的价格楔子与福利分解”“配额租金的归属”“贸易协定的规则成本”摆到同一张桌面上。这是概念文，先把定义和边界钉住，不急着找政策结论。先写一句可检验的问题：在一个可观察的季度到一年内，关税的价格楔子与福利分解的哪一种变化会让贸易协定的规则成本改变？如果问题里没有约束、没有时间窗口，也没有可观察的结果，后面的排序都只是意见。

先钉住关税的价格楔子与福利分解的口径。它是水平值、比率、指数还是名义金额？分母是产出、人口、资产还是交易量，基期是哪一年，和配额租金的归属的边界在哪里？““关税一定由外国出口商支付。””这类说法通常不是事实错误，而是把两个口径压进同一个词；先把分母写出来，再谈高低。

接着写配额租金的归属与贸易协定的规则成本的关系。先发生的是一组决策，再经过价格、数量或制度中介，最后才落到本文关心的结果。每一步都要写清“谁在什么约束下改了什么、隔多久能看到”，不能只画一条没有节点的箭头。

ECO-041｜然后把正文算例放回同一张表：先抄下原始数值、单位和基期，按同一口径复算一次，再改一个参数看结果是否翻转。若算出来的方向和正文相反，先检查分母和时点，不要急着改结论；若换一组参数就翻转，把翻转点记在边界栏。

ECO-041｜最后写反证。若关税的价格楔子与福利分解上升而贸易协定的规则成本没有按预期变化，可能是配额租金的归属被制度、时滞或测量误差挡住了；若算例里的关键数值越过临界点，原来的排序就应降级为情景判断。

ECO-041｜再把制度放回来。关税的价格楔子与福利分解不是自然常数，它的统计口径、覆盖范围和执行规则都随制度变；同样的数字在不同规则下会对应不同激励。跨市场比较前，先确认分子、分母和规则是不是同一套，否则只能并列展示，不能排高低。

ECO-041｜如果只能保留一行，就保留贸易协定的规则成本的阈值：写出一个可观察的数值或日期，说明什么结果会让你改写判断。其余解释可以压缩，这一行不能省；它决定了这张单子是决策工具，还是事后总结。

ECO-041｜这张单子不是一次性作业。每读到一个新数字，就回到“关税的价格楔子与福利分解”或“贸易协定的规则成本”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

ECO-041｜存档时把《关税、配额与贸易协定：贸易壁垒的福利账》的“关税的价格楔子与福利分解”与“贸易协定的规则成本”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

ECO-041｜来源怎么用：完整出处见文末来源。这条来自Steven A. Greenlaw; David Shapiro; Daniel MacDonald，只能支撑对应的定义或口径，不能替代正文算例。引用时把作者、标题、年份和访问日期写全，别把背景来源当成证据。

## 关联

- 与 **ECO-023 比较优势与贸易** 的关系：母文讲机会成本与分工收益；本文讲分工收益如何在关税、配额和协定下被重新分配。
- 与 **ECO-009 竞争与垄断** 的关系：国内厂商的市场势力会改变关税归宿，不能假设完全竞争。
- 与 **ECO-032 中国与全球经济** 的关系：贸易摩擦、价值链和区域协定是本文工具的现实场景。
- 与 **ECO-040 财政乘数** 的关系：关税收入是财政来源之一，但效率损失和分配后果不能只看收入。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. 概念辨别：关税和配额分别把价格还是数量作为政策变量？配额租金与关税收入在归属上有什么差别？
2. 计算：到岸价 80 元，征 20% 关税，国内价多少？若国内供给增加 10 万件、需求减少 12 万件，进口变化多少？用线性近似算净福利损失。
3. 适用条件：某国想加入关税同盟，但原产地规则极严、海关手续繁琐。协定降税带来的价格下降会被哪些成本抵消？说明两项需要一起评估的条件。
4. 用 100 字说明“关税、配额与贸易协定：贸易壁垒的福利账”里的核心指标，必须写出分母和单位。
5. 把“关税的价格楔子与福利分解”与“配额租金的归属”各写成一个可观察变量，并指出二者的时间差。
6. 给“贸易协定的规则成本”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《关税、配额与贸易协定：贸易壁垒的福利账》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《关税、配额与贸易协定：贸易壁垒的福利账》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《关税、配额与贸易协定：贸易壁垒的福利账》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“关税的价格楔子与福利分解”相关来源是否真的支持原句，一项查反事实是否可证伪。
11. **图表解读。** 观察图 1“% 关税从价格楔子到数量变化的机制链”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
12. **来源复核（高阶）。** 在《关税、配额与贸易协定：贸易壁垒的福利账》中，核心来源[1]《Principles of Economics 3e, 34.1 Protectionism: An Indirect Subsidy from Consumers…》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：与 ECO-023 比较优势与贸易 的关系：母文讲机会成本与分工收益；本文讲分工收益如何在关税、配额和协定下被重新分配。请结合《关税、配额与贸易协定：贸易壁垒的福利账》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**12.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 34.1 Protectionism: An Indirect Subsidy from Consumers to Producers》（https://openstax.org/books/principles-economics-3e/pages/34-1-protectionism-an-indirect-subsidy-from-consumers-to-producers，访问日期 2026-11-23），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：与 ECO-023 比较优势与贸易 的关系：母文讲机会成本与分工收益；本文讲分工收益如何在关税、配额和协定下被重新分配。结合本文的核心内容：关税（tariff）是对进口商品征收的税，按价格征收的叫从价关税，按数量征收的叫从量关税[1]。 作答时还应写出边界或反例：关税效果取决于市场结构和国内竞争；国内厂商若有市场势力，部分关税可能变成更高利润而不是更多产出（本文判断）。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-041-01"></div>

<div data-photo="PH-ECO-041-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 用于核对保护主义、关税、进口配额与非关税壁垒的定义，以及关税和配额如何抬高国内价格、减少进口并改变剩余分配；正文数字为教学示例。 |
| [2] World Trade Organization | 用于核对关税是进口货物海关税、给予本地产品价格优势并形成政府收入，以及约束税率与实际税率的区别；正文不把某一成员税率写成普遍水平。 |
| [3] World Trade Organization | 用于核对区域贸易协定是两方或多方互惠的优惠贸易安排、构成最惠国待遇的例外并须向 WTO 通报；正文不把协定等同于零壁垒。 |
| [4] IMF | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Adequacy of unemployment benefits and ALMP (% of total welfare of beneficiary households)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Current allocation - Supervising or managing entity (1=text in notes)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Current allocation - Modality (1=text in notes)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Current allocation - Total disbursements as of 12/2011 (USD millions)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Current allocation - Annual disbursements (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Oil rents (% of GDP)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] 世界银行 | 用于展示五国加入世贸组织前后的关税水平变化；加权平均税率按进口结构加权，不能反映非关税壁垒、原产地规则或实际有效保护率。 |

## 来源

1. OpenStax, *Principles of Economics 3e*, 34.1 Protectionism: An Indirect Subsidy from Consumers to Producers. https://openstax.org/books/principles-economics-3e/pages/34-1-protectionism-an-indirect-subsidy-from-consumers-to-producers
2. World Trade Organization, *Tariffs*. https://www.wto.org/english/tratop_e/tariffs_e/tariffs_e.htm
3. World Trade Organization, *Regional Trade Agreements*. https://www.wto.org/english/tratop_e/region_e/region_e.htm
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm>（访问日期：2026-11-25）
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
7. World Bank. *Adequacy of unemployment benefits and ALMP (% of total welfare of beneficiary households) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/per_lm_alllm.adq_pop_tot>（访问日期：2026-12-19）
8. World Bank. *Current allocation - Supervising or managing entity (1=text in notes) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/7.1_CURR.ALLOCATION.SE>（访问日期：2026-12-19）
9. World Bank. *Current allocation - Modality (1=text in notes) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/7.11_CURR.ALLOCATION.MODALITY>（访问日期：2026-12-19）
10. World Bank. *Current allocation - Total disbursements as of 12/2011 (USD millions) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/7.12_CURR.ALLOCATION.2011.DISB>（访问日期：2026-12-19）
11. World Bank. *Current allocation - Annual disbursements (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/7.13_CURR.ALLOCATION.DISB>（访问日期：2026-12-19）
12. World Bank. *Oil rents (% of GDP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.GDP.PETR.RT.ZS>（访问日期：2026-12-19）
13. World Bank. *World Bank Open Data indicator TM.TAX.MRCH.WM.AR.ZS: Tariff rate, applied, weighted mean, all products (%)*. World Bank. <https://data.worldbank.org/indicator/TM.TAX.MRCH.WM.AR.ZS>（访问日期：2026-12-21）
