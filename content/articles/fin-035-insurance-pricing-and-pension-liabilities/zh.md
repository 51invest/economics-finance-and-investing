---
lang: zh-CN
title: 保险定价与养老金负债：风险共担的账
slug: insurance-pricing-and-pension-liabilities
summary: >-
  保险不是把风险消灭，而是把许多人的小概率大损失汇成一个可预测的池子。保费要覆盖预期赔付、运营成本和资本占用，准备金要覆盖未来给付；养老金则把当前缴费与未来承诺分开记账，缺口最终要由缴费、投资收益或财政补足。
---


## 定义

**保险**（insurance）把大量相似但相互独立的风险暴露集中起来，用保费换取向受灾成员赔付的承诺。**风险保费**是预期赔付的现值，**费用附加**覆盖获客、核保、管理和资本占用；**准备金**是已经发生但尚未结清的赔付义务，**再保险**再把一部分尾部风险转移给另一家保险人[2][1]。

**养老金负债**是制度对参与者未来给付的现值承诺。现收现付制用当前缴费支付当前退休者，积累制把缴费投入资产；两种制度都可能出现缺口，只是缺口出现的时间和法律承担者不同[3]。

## 直觉

保险像一口共享水缸：每个人平时倒一点水进去，谁家着火就从缸里取水。水缸要够大，但不能大到让所有人都不愿意维护；保费太低，缸会见底，保费太高，参与者会退出。精算就是把“多久发生一次、一次损失多大、要留多少缓冲”写成可核对的数字。

养老金像一张跨越几十年的账单：工作时缴费，退休后领取。制度必须回答三个问题：钱现在在哪里、投资回报假设是否可信、如果不够谁来补。把这三个问题分开，才能看清“养老金缺口”不是一句道德判断，而是一笔跨期分配。

## 正式表达

简化风险保费可以写成：

$$
P=\frac{E[L]+C}{1-e}
$$

\(E[L]=p\,L\) 是预期赔付，\(p\) 是损失概率，\(L\) 是损失金额，\(C\) 是固定成本，\(e\) 是费用附加比例。准备金 \(R\) 要覆盖已发生未报告的赔付与未来现金流：

$$
R=PV(\text{赔付})+\text{安全边际}-PV(\text{已收保费})
$$

养老金缺口为：

$$
G=PV(\text{未来给付})-PV(\text{未来缴费})-A_0
$$

\(A_0\) 是当前资产。若 \(G>0\)，缺口要靠提高缴费、降低给付、提高投资收益或财政补足。

| 项目 | 作用 | 本文口径 |
|---|---|---|
| 风险保费 | 覆盖预期赔付 | \(pL\) |
| 费用附加 | 运营与资本 | \(e\) |
| 准备金 | 已发生未结清 | 未来现金流现值 |
| 再保险 | 转移尾部风险 | 分出部分赔付 |

## 适用条件

- 风险池中的个体风险要相对独立，否则一次系统性事件会让池子同时受损。
- 损失概率和金额要可估计；新型风险或极端尾部风险往往需要更厚的资本或再保险。
- 准备金假设要区分“已发生已报告”“已发生未报告”和“未来新增业务”，不能用一个折现率包打天下。
- 养老金负债的折现率要与给付期限和风险匹配；用高收益假设压低负债，会把缺口推迟到未来。
- 再保险降低单一保险人的尾部风险，但会增加交易对手风险；资本和再保险不是互相替代，而是分层。

## 例子与计算

假设 1000 张同类保单，每张损失概率 2%，损失金额 50 单位，固定成本 0.2 单位/张，费用附加 20%。每张预期赔付为 \(2\%×50=1.0\) 单位，风险保费为 \((1.0+0.2)/(1-20\%)=1.5\) 单位。

| 项目 | 数值 | 说明 |
|---|---|---|
| 保单数 | 1000 | 风险池规模 |
| 损失概率 | 2% | 每张保单 |
| 单次损失 | 50 | 损失金额 |
| 每张预期赔付 | 1.0 | 2% × 50 |
| 每张保费 | 1.5 | (1.0 + 0.2)/0.8 |

若实际赔付率升到 3%，每张预期赔付变为 1.5 单位，原保费 1.5 单位只能刚好覆盖赔付，费用和资本没有着落。若再保险分出 30% 的赔付，保险人自留尾部损失下降，但要支付再保险保费，净资本占用未必同比例下降。

养老金例子：未来给付现值 100，未来缴费现值 70，当前资产 20，缺口为 \(100-70-20=10\)。若投资收益假设从 4% 降到 2%，给付现值可能升到 110，缺口扩大到 20；这不是“资产少了”，而是折现率和承诺期限共同改变了账。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-fin-035-1-title fig-fin-035-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-035-1-title">保费、准备金与养老金缺口的传导链</title>
    <desc id="fig-fin-035-1-desc">风险池 1000 张 1000，预期赔付 1.0 1.0，保费 1.5 1.5。保费覆盖当期风险，准备金覆盖已发生未结清，养老金缺口覆盖未来给付。单位：保单、资金单位与百分比，数字为教学假设。 教学机制图。</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">P=(E[L]+C)/(1-e)；G=PV(B)-PV(C)-A0</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">风险池 1000 张</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">1000</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">独立暴露</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">大数稳定</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">预期赔付 1.0</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">1.0</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">概率 2%</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">损失 50</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">保费 1.5</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">1.5</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">费用附加 20%</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">资本缓冲</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">准备金与养老金缺口是两张不同的账</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">保费覆盖当期风险，准备金覆盖已发生未结清，养老金缺口覆盖未来给付</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：保单、资金单位与百分比，数字为教学假设</text>
  </svg>
  <figcaption>图 1：风险池 1000 张，预期赔付 1.0，保费 1.5。保费覆盖当期风险，准备金覆盖已发生未结清，养老金缺口覆盖未来给付。单位：保单、资金单位与百分比，数字为教学假设。 教学机制图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-035-2-title fig-fin-035-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-035-2-title">1000 张保单的风险保费算例</title>
    <desc id="fig-fin-035-2-desc">1000 张保单的风险保费算例。单张保单：规模 1，预期损失 1.0，保费 1.5；整个风险池：Size 1000，Expected loss 1000，Premium 1500。单张预期赔付 1.0、保费 1.5；1000 张的预期赔付 1000、保费 1500。单位：张与资金单位，数字为教学假设。 数字为教学假设。</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">P=(2%×50+0.2)/(1-20%)=1.5</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">单张保单</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">规模</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">1</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">预期损失</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">1.0</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">保费</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">1.5</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">整个风险池</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">规模</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">1000</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">预期损失</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">1000</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">保费</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">1500</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">单张预期赔付 1.0、保费 1.5；1000 张的预期赔付 1000、保费 1500</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：张与资金单位，数字为教学假设</text>
  </svg>
  <figcaption>图 2：1000 张保单的风险保费算例。单张保单：规模 1，预期损失 1.0，保费 1.5；整个风险池：Size 1000，Expected loss 1000，Premium 1500。单张预期赔付 1.0、保费 1.5；1000 张的预期赔付 1000、保费 1500。单位：张与资金单位，数字为教学假设。 数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-035-3-title fig-fin-035-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-035-3-title">现收现付与积累制的养老金对比</title>
    <desc id="fig-fin-035-3-desc">现收现付与积累制的养老金对比。现收现付：资金来源 当前缴费，缺口承担 财政/下一代，关键风险 人口结构；积累制：资金来源 投资收益，缺口承担 参与者/发起人，关键风险 市场回报。两种制度都可能出现缺口，差别在于缺口何时出现、由谁承担。单位：制度对比，数字为教学假设。 教学对比图。</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">现收现付</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">资金来源</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">当前缴费</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">缺口承担</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">财政/下一代</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">关键风险</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">人口结构</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">积累制</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">资金来源</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">投资收益</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">缺口承担</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">参与者/发起人</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">关键风险</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">市场回报</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">两种制度都可能出现缺口，差别在于缺口何时出现、由谁承担</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：制度对比，数字为教学假设</text>
  </svg>
  <figcaption>图 3：现收现付与积累制的养老金对比。现收现付：资金来源 当前缴费，缺口承担 财政/下一代，关键风险 人口结构；积累制：资金来源 投资收益，缺口承担 参与者/发起人，关键风险 市场回报。两种制度都可能出现缺口，差别在于缺口何时出现、由谁承担。单位：制度对比，数字为教学假设。 教学对比图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-035-4-title fig-fin-035-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-035-4-title">保险与养老金定价的6 个适用条件</title>
    <desc id="fig-fin-035-4-desc">保险与养老金定价的6 个适用条件。风险相对独立；损失可估计；费用可分摊；资本可承受；再保险可执行；折现率匹配。6 项中任何一项不成立，保费或准备金就可能被低估；是否适合用保险处理取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">先核对风险池、估计与资本，再谈保费</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">风险相对独立</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">否则同时受灾</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">损失可估计</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">概率与金额有数据</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">费用可分摊</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">获客、核保与管理</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">资本可承受</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">尾部风险要缓冲</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">再保险可执行</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">交易对手风险</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">折现率匹配</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">期限与风险一致</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">6 项中任何一项不成立，保费或准备金就可能被低估；是否适合用保险处理取决于这些条件</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：条件清单，数字为教学假设</text>
  </svg>
  <figcaption>图 4：保险与养老金定价的6 个适用条件。风险相对独立；损失可估计；费用可分摊；资本可承受；再保险可执行；折现率匹配。6 项中任何一项不成立，保费或准备金就可能被低估；是否适合用保险处理取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</figcaption>
</figure>

## 常见误解

**“保险是赌博。”** 保险处理的是可估计的概率与相关性；赌博制造新的风险。两者的共同点只是都涉及不确定性[1]。

**“准备金就是利润。”** 准备金是负债，不是可分配利润；把准备金释放出来会增加当期利润，但也减少未来赔付的缓冲。

**“养老金缺口可以靠高收益填平。”** 提高投资收益假设只会改变账面现值，不能保证未来回报；风险越高，缺口越可能以更大规模出现[3]。

### 决策单：风险共担与保险定价、准备金、再保险与资本、养老金缴费与给付负债 怎么放进同一张表

这张对账单先不写“划算”或“不划算”。读《保险定价与养老金负债：风险共担的账》时先问：现金流发生在哪一天，谁承担哪一段风险，“风险共担与保险定价”和“准备金、再保险与资本”是不是同一口径？这是概念文，先把定义和边界钉住，不急着找政策结论。

先写风险共担与保险定价：名义还是实际、税前还是税后、年化还是期间值？分母是本金、资产还是收入？““保险是赌博。””往往来自把两个分母混用；先把计息基数、费用收取方式和起息日写出来，再比较收益率。

接着写准备金、再保险与资本与养老金缴费与给付负债的关系：费率、期限、流动性或信用条件先改变哪一项现金流，再改变哪一个结果。对账单要按日期排，不能只按百分比排；同一天到账和隔两天到账，可能是两笔不同的交易。

FIN-035｜然后把正文现金流算例放回同一张表：先抄下日期、金额、计息基数和费用收取方式，按同一口径复算一次，再改一个参数看终值是否翻转。差一分钱也要找出它在哪一天；若费用按资产余额收取而不是按净利率扣，终值会再低一截。

FIN-035｜最后写反证：若费用换成按资产收取、若期限缩短、若信用利差走阔或流动性折价扩大，结论是否翻转？翻转点就是这只产品的边界，不是一句“长期看好”能替代的。

FIN-035｜再把税费和权利放进来。税会改变排序，费用会改变终值，提前赎回、罚息和担保条款会改变可执行性；同一张对账单上，名义收益、税后收益和可赎回价值必须分开写。

FIN-035｜如果只能保留一行，就保留养老金缴费与给付负债的现金流日期和金额：哪一天进、哪一天出、违约时谁先承担。其余解释可以压缩，这一行不能省；它决定这笔交易能不能真的执行。

FIN-035｜这张单子不是一次性作业。每读到一个新数字，就回到“风险共担与保险定价”或“养老金缴费与给付负债”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

FIN-035｜存档时把《保险定价与养老金负债：风险共担的账》的“风险共担与保险定价”与“养老金缴费与给付负债”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

FIN-035｜来源怎么用：完整出处见文末来源。这条来自FINRA，只支撑产品定义或计算口径，不构成收益承诺。引用时把作者、标题、年份和访问日期写全，别把示例数字当成市场报价。

## 关联

- 与 **FIN-027 保险与养老制度** 的关系：母文给出模块总框架；本文把「保费、准备金与养老金缺口如何被计算和分摊」单独拆开，落到可计算的例子和适用条件上。
- 与 **FIN-028 国际金融体系** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「保费、准备金与养老金缺口如何被计算和分摊」。
- 与 **FIN-031 监管法律与伦理** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「保费、准备金与养老金缺口如何被计算和分摊」。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. 保费题：1000 张保单，损失概率 3%，单次损失 40，固定成本 0.3/张，费用附加 25%。每张风险保费是多少？
2. 准备金题：已发生未报告赔付现值 30，安全边际 5，已收保费现值 10。准备金是多少？若折现率上升，准备金会升还是降？
3. 养老金题：未来给付现值 120，未来缴费现值 90，当前资产 25。缺口是多少？列出三种可以缩小缺口的办法，并说明各自代价。
4. 用 100 字说明“保险定价与养老金负债：风险共担的账”里的核心指标，必须写出分母和单位。
5. 把“风险共担与保险定价”与“准备金、再保险与资本”各写成一个可观察变量，并指出二者的时间差。
6. 给“养老金缴费与给付负债”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《保险定价与养老金负债：风险共担的账》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《保险定价与养老金负债：风险共担的账》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《保险定价与养老金负债：风险共担的账》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **误解纠正。** 从本文“边界与误读”部分挑出一条关于“风险共担与保险定价”的常见误读，用一个反例或数量级估算说明它为什么不成立。
11. **概念迁移。** 把《保险定价与养老金负债：风险共担的账》中“风险共担与保险定价”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
12. **来源复核（高阶）。** 在《保险定价与养老金负债：风险共担的账》中，核心来源[1]《Insurance》（FINRA）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：与 FIN-027 保险与养老制度 的关系：母文给出模块总框架；本文把「保费、准备金与养老金缺口如何被计算和分摊」单独拆开，落到可计算的例子和适用条件上。请结合《保险定价与养老金负债：风险共担的账》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**12.** 参考答案：来源[1]为 FINRA 的《Insurance》（https://www.finra.org/investors/investing/investment-products/insurance，访问日期 2026-11-24），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：与 FIN-027 保险与养老制度 的关系：母文给出模块总框架；本文把「保费、准备金与养老金缺口如何被计算和分摊」单独拆开，落到可计算的例子和适用条件上。结合本文的核心内容：保险（insurance）把大量相似但相互独立的风险暴露集中起来，用保费换取向受灾成员赔付的承诺。 作答时还应写出边界或反例：风险池中的个体风险要相对独立，否则一次系统性事件会让池子同时受损。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-035-01"></div>

<div data-photo="PH-FIN-035-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] FINRA | 用于核对本文关于「保险定价与养老金负债」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [2] International Association of Insurance Supervisors | 用于核对本文关于「保险定价与养老金负债」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [3] OECD Publishing | 用于核对本文关于「保险定价与养老金负债」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [4] BIS | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Benefit incidence of social insurance programs to poorest quintile (% of total social insurance benefits)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Total reserves in months of imports”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Total reserves minus gold (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Net incurrence of liabilities, total (current LCU)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Net incurrence of liabilities, total (% of GDP)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. FINRA, *Insurance*, FINRA. https://www.finra.org/investors/investing/investment-products/insurance
2. International Association of Insurance Supervisors, *Insurance Core Principles, ICP 13: Reinsurance and Other Forms of Risk Transfer*, International Association of Insurance Supervisors. https://www.iais.org/uploads/2022/01/171102-Revised-ICP-13-adopted.pdf
3. OECD, *Pensions at a Glance 2025: Architecture of national pension systems*, OECD Publishing. https://www.oecd.org/en/publications/pensions-at-a-glance-2025_e40274c1-en/full-report/architecture-of-national-pension-systems_2850d0fe.html
4. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/>（访问日期：2026-11-25）
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *Benefit incidence of social insurance programs to poorest quintile (% of total social insurance benefits) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/per_si_allsi.ben_q1_tot>（访问日期：2026-12-19）
8. World Bank. *Total reserves in months of imports — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/FI.RES.TOTL.MO>（访问日期：2026-12-19）
9. World Bank. *Total reserves minus gold (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/FI.RES.XGLD.CD>（访问日期：2026-12-19）
10. World Bank. *Net incurrence of liabilities, total (current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.LBL.TOTL.CN>（访问日期：2026-12-19）
11. World Bank. *Net incurrence of liabilities, total (% of GDP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.LBL.TOTL.GD.ZS>（访问日期：2026-12-19）
