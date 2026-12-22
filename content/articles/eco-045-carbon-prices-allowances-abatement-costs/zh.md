---
lang: zh-CN
title: 碳价、配额与减排成本：气候政策的配置账
slug: carbon-prices-allowances-abatement-costs
summary: >-
  碳税把排放价格固定下来，排放交易把排放总量固定下来；两者都让企业先做最便宜的减排，但配额如何分配、收入如何使用、排放是否泄漏，决定了同一碳价背后的成本由谁承担。气候政策的核心不是选一个工具名称，而是把边际减排成本、覆盖范围和配套政策对齐。
---


## 定义

**碳定价**（carbon pricing）是给温室气体排放加上价格的政策，主要包括**碳税**（carbon tax）和**排放交易体系**（emissions trading system, ETS）。碳税按每吨二氧化碳当量设定税率；排放交易设定可排放总量（cap），并发放或拍卖**配额**（allowance），配额价格由供需形成[1][2]。**边际减排成本**（marginal abatement cost, MAC）是再多减一吨排放所需的增量成本；**免费分配**（free allocation）把配额按历史排放或产出基准发给受管制企业，**拍卖**（auction）则把配额卖给出价方[1][2]。

本文的重点不是“碳税好还是排放交易好”，而是三种账要分开：减排成本账、财政收入账、排放泄漏账。工具名称相同，配额分配和收入用途不同，最终谁付钱、谁受益也会不同。

## 直觉

一家企业有多条减排路径：先换节能灯，成本低；再改工艺，成本中等；最后停产或搬迁，成本很高。碳价上升时，企业会从最便宜的路径开始做，直到“再减一吨的成本”等于碳价。这个顺序就是边际减排成本曲线。

碳税告诉企业“每吨排放要付多少钱”，但排放总量随经济活动和减排反应变化；排放交易告诉企业“总共只许排这么多”，但配额价格会随经济波动。前者价格确定、数量不确定，后者数量确定、价格不确定。若把税率设在与目标上限对应的配额价格上，两者在理想条件下可以等价；现实中覆盖范围、免费配额、抵消机制和市场监管会让它们不同（本文判断）。

## 正式表达

设基线排放为 \(E_0\)，减排量为 \(R\)，剩余排放为 \(E=E_0-R\)。在线性简化下，边际减排成本曲线为：

\[
MAC(R)=a+bR,\qquad b>0
\]

碳税为 \(t\) 时，企业减排到：

\[
a+bR=t\quad\Rightarrow\quad R=\frac{t-a}{b}
\]

排放交易设定上限 \(R=\bar R\) 时，配额价格为：

\[
p=MAC(\bar R)=a+b\bar R
\]

总减排成本是边际成本曲线下方、从 0 到 \(R\) 的面积：

\[
C(R)=aR+\tfrac{1}{2}bR^2
\]

若配额全部拍卖，政府收入为：

\[
G=p(E_0-R)
\]

若配额免费分配，同样的稀缺租金转移给配额持有人，而不是进入公共预算；边际减排激励仍然来自配额价格，但平均成本与分配结果不同[1][2]。

排放泄漏可以写成：

\[
L=\frac{\Delta E_{\text{import}}}{\Delta E_{\text{domestic}}}
\]

其中 \(\Delta E_{\text{import}}\) 是因国内减排而转移到进口品的排放，\(\Delta E_{\text{domestic}}\) 是国内减排量。国内减排 10 Mt、进口增加 2 Mt 时，全球净减排只有 8 Mt，泄漏率为 20%（本文按简化口径计算）。

## 适用条件

1. 碳价只覆盖部分排放源时，未被覆盖的部门可能扩张；覆盖率和抵扣规则决定实际减排效果[1][3]。
2. 排放交易需要可靠的监测、报告与核查（MRV），否则配额总量和实际排放会对不上[1]。
3. 碳税和排放交易都可以设价格上限、价格下限或成本控制机制；这些设计改变价格与数量的不确定性[2][3]。
4. 免费配额可能保护受贸易暴露企业，但也会把稀缺租金给现有排放者；拍卖收入可用于减税、补贴或公共投资[1][2]。
5. 碳价不能单独承担全部减排任务：标准、公共投资、研发支持和电网规划可以降低减排成本、解决锁定效应和网络瓶颈[3]。
6. 分配后果要看家庭能源支出、地区就业和收入使用；统一碳价不等于统一负担（本文判断）。

## 例子与计算

设某教学经济体基线排放 \(E_0=100\) Mt/年，边际减排成本曲线 \(MAC(R)=20+4R\)，其中 \(R\) 以 Mt 计，成本以元/吨计。

若碳税 \(t=60\) 元/吨，企业减排到：

\[
20+4R=60\quad\Rightarrow\quad R=10\text{ Mt}
\]

剩余排放 90 Mt，拍卖收入为 \(60\times90=5{,}400\) 百万元（54 亿元）；减排成本为：

\[
20\times10+\tfrac{1}{2}\times4\times10^2=200+200=400\text{ 百万元}
\]

即 4 亿元。以上为教学假设，不是实际经济体数据。

若排放上限设为 10 Mt，配额价格为 \(20+4\times10=60\) 元/吨，结果与 60 元碳税相同；若上限收紧到 15 Mt，配额价格升到 \(20+4\times15=80\) 元/吨，拍卖收入为 \(80\times85=6{,}800\) 百万元（68 亿元），减排成本为：

\[
20\times15+\tfrac{1}{2}\times4\times15^2=300+450=750\text{ 百万元}
\]

即 7.5 亿元。若配额免费发放，企业仍面对 80 元/吨的机会成本，但 6,800 百万元租金留在配额持有人手中；若拍卖并把收入用于降低其他扭曲性税收，净财政成本要另算。

若国内减排 10 Mt、因产业转移使进口品排放增加 2 Mt，则全球净减排 8 Mt，泄漏率 \(2\div10=0.20\)，即 20%。这提醒读者：只报国内排放下降，不等于全球排放等幅下降。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-carbon-mech-title fig-carbon-mech-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-carbon-mech-title">边际减排成本曲线如何决定减排量</title>
    <desc id="fig-carbon-mech-desc">边际减排成本随减排量上升；碳税 60 元/吨对应 10 Mt 减排，排放上限 15 Mt 对应 80 元/吨配额价格。企业先做低成本减排，再逐步进入高成本项目。教学机制图。</desc>
    <line x1="70" y1="238" x2="420" y2="238" stroke="var(--border)" stroke-width="1.2"></line>
    <line x1="70" y1="238" x2="70" y2="52" stroke="var(--border)" stroke-width="1.2"></line>
    <polyline points="70,188 150,164 230,140 310,116 390,92" fill="none" stroke="var(--accent)" stroke-width="2.5"></polyline>
    <line x1="70" y1="140" x2="420" y2="140" stroke="var(--muted)" stroke-width="1" stroke-dasharray="5 4"></line>
    <line x1="230" y1="140" x2="230" y2="238" stroke="var(--muted)" stroke-width="1" stroke-dasharray="5 4"></line>
    <text x="70" y="42" font-size="10" fill="var(--muted)" font-family="inherit">成本（元/吨）</text>
    <text x="370" y="262" font-size="10" fill="var(--muted)" font-family="inherit">减排量 R（Mt）</text>
    <text x="236" y="132" font-size="10" fill="var(--text)" font-family="inherit">60 元 → 10 Mt</text>
    <text x="318" y="106" font-size="10" fill="var(--text)" font-family="inherit">80 元 → 15 Mt</text>
    <text x="76" y="158" font-size="9.5" fill="var(--muted)" font-family="inherit">低成本项目先做</text>
    <text x="240" y="208" font-size="9.5" fill="var(--muted)" font-family="inherit">减排越多，边际成本越高</text>
    <rect x="298" y="42" width="148" height="50" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="310" y="62" font-size="9.5" fill="var(--text)" font-family="inherit">MAC(R)=20+4R</text>
    <text x="310" y="80" font-size="9" fill="var(--muted)" font-family="inherit">教学函数，R 以 Mt 计</text>
  </svg>
  <figcaption>图 1：边际减排成本曲线如何决定减排量。企业从低成本项目开始减排，碳税 60 元/吨对应 10 Mt，排放上限 15 Mt 对应 80 元/吨；减排越多，边际成本越高。教学机制图，数字为假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-carbon-example-title fig-carbon-example-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-carbon-example-title">60 元碳税与 15 Mt 上限的算例</title>
    <desc id="fig-carbon-example-desc">60 元碳税使减排 10 Mt，拍卖收入 5,400 百万元，减排成本 400 百万元；15 Mt 上限对应 80 元/吨，拍卖收入 6,800 百万元，减排成本 750 百万元。单位为 Mt、百万元、元/吨，教学算例。</desc>
    <rect x="14" y="38" width="204" height="150" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="62" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">碳税 60 元/吨</text>
    <text x="28" y="86" font-size="10" fill="var(--muted)" font-family="inherit">减排 10 Mt；剩余 90 Mt</text>
    <text x="28" y="108" font-size="10" fill="var(--muted)" font-family="inherit">拍卖收入 5,400 百万元</text>
    <text x="28" y="130" font-size="10" fill="var(--muted)" font-family="inherit">减排成本 400 百万元</text>
    <text x="28" y="158" font-size="10" fill="var(--muted)" font-family="inherit">价格固定，数量随反应变化</text>
    <rect x="242" y="38" width="204" height="150" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="62" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">上限 15 Mt</text>
    <text x="256" y="86" font-size="10" fill="var(--muted)" font-family="inherit">配额价格 80 元/吨</text>
    <text x="256" y="108" font-size="10" fill="var(--muted)" font-family="inherit">拍卖收入 6,800 百万元</text>
    <text x="256" y="130" font-size="10" fill="var(--muted)" font-family="inherit">减排成本 750 百万元</text>
    <text x="256" y="158" font-size="10" fill="var(--muted)" font-family="inherit">数量固定，价格随供需变化</text>
    <rect x="14" y="208" width="432" height="54" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="232" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">同为碳定价，固定价格与固定数量不是同一张账</text>
    <text x="28" y="251" font-size="10" fill="var(--muted)" font-family="inherit">收入、成本、配额分配和泄漏要分开记；数字为教学假设。</text>
  </svg>
  <figcaption>图 2：60 元碳税与 15 Mt 上限的算例。60 元碳税使减排 10 Mt，拍卖收入 5,400 百万元、减排成本 400 百万元；15 Mt 上限对应 80 元/吨、收入 6,800 百万元、成本 750 百万元。单位为 Mt、百万元、元/吨，数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-carbon-compare-title fig-carbon-compare-desc" viewBox="0 0 460 320" width="100%">
    <title id="fig-carbon-compare-title">碳税与排放交易的对比</title>
    <desc id="fig-carbon-compare-desc">碳税固定价格、数量随反应变化；排放交易固定数量、价格随供需变化；配额拍卖把租金归公共预算，免费分配把租金归持有人；两者都需覆盖范围、MRV 与配套政策。教学对比表。</desc>
    <rect x="14" y="34" width="136" height="52" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="26" y="56" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">碳税</text>
    <text x="26" y="76" font-size="9.6" fill="var(--muted)" font-family="inherit">价格确定 / 数量不确定</text>
    <rect x="162" y="34" width="136" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="174" y="56" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">排放交易</text>
    <text x="174" y="76" font-size="9.6" fill="var(--muted)" font-family="inherit">数量确定 / 价格不确定</text>
    <rect x="310" y="34" width="136" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="322" y="56" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">共同条件</text>
    <text x="322" y="76" font-size="9.6" fill="var(--muted)" font-family="inherit">覆盖、MRV、配套政策</text>
    <rect x="14" y="104" width="136" height="86" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="126" font-size="10" fill="var(--muted)" font-family="inherit">收入归政府</text>
    <text x="26" y="148" font-size="10" fill="var(--muted)" font-family="inherit">税率可预测</text>
    <text x="26" y="170" font-size="10" fill="var(--muted)" font-family="inherit">易与税制整合</text>
    <rect x="162" y="104" width="136" height="86" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="174" y="126" font-size="10" fill="var(--muted)" font-family="inherit">拍卖：收入归预算</text>
    <text x="174" y="148" font-size="10" fill="var(--muted)" font-family="inherit">免费：租金归持有人</text>
    <text x="174" y="170" font-size="10" fill="var(--muted)" font-family="inherit">可设总量与价格走廊</text>
    <rect x="310" y="104" width="136" height="86" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="322" y="126" font-size="10" fill="var(--muted)" font-family="inherit">避免泄漏</text>
    <text x="322" y="148" font-size="10" fill="var(--muted)" font-family="inherit">保护脆弱家庭</text>
    <text x="322" y="170" font-size="10" fill="var(--muted)" font-family="inherit">投资替代技术</text>
    <rect x="14" y="208" width="432" height="54" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="232" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">工具选择取决于目标：控总量、控价格，还是保产业竞争力</text>
    <text x="28" y="251" font-size="10" fill="var(--muted)" font-family="inherit">同一个“碳价”可以由不同工具、不同分配规则实现。</text>
    <rect x="14" y="276" width="432" height="34" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="297" font-size="10" fill="var(--muted)" font-family="inherit">不能把碳税与排放交易当成同一种政策换名字。</text>
  </svg>
  <figcaption>图 3：碳税与排放交易的对比。碳税固定价格、排放交易固定数量；拍卖把租金归预算，免费分配把租金归持有人；两者都需要覆盖范围、MRV 和配套政策。教学对比表，不是政策推荐。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-carbon-boundary-title fig-carbon-boundary-desc" viewBox="0 0 460 340" width="100%">
    <title id="fig-carbon-boundary-title">碳定价的六个适用边界</title>
    <desc id="fig-carbon-boundary-desc">检查覆盖率、MRV、价格或数量不确定性、配额分配、泄漏与收入用途、分配后果；任一项改变，碳价效果和成本归属都会变。教学边界清单。</desc>
    <rect x="14" y="34" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="58" font-size="10.3" fill="var(--text)" font-family="inherit">1. 覆盖率够吗？未覆盖部门可能扩张，抵消机制也会改变净减排</text>
    <rect x="14" y="80" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="104" font-size="10.3" fill="var(--text)" font-family="inherit">2. MRV 可靠吗？配额总量与实际排放必须对得上</text>
    <rect x="14" y="126" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="150" font-size="10.3" fill="var(--text)" font-family="inherit">3. 价格和数量谁不确定？碳税与排放交易承担不同的波动风险</text>
    <rect x="14" y="172" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="196" font-size="10.3" fill="var(--text)" font-family="inherit">4. 配额怎么分？拍卖、免费分配和基准更新改变租金归属</text>
    <rect x="14" y="218" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="242" font-size="10.3" fill="var(--text)" font-family="inherit">5. 会泄漏吗？产业转移可能把排放搬到境外，全球净减排缩水</text>
    <rect x="14" y="264" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="288" font-size="10.3" fill="var(--text)" font-family="inherit">6. 收入怎么用？减税、补贴、公共投资和家庭返还的分配后果不同</text>
    <text x="28" y="326" font-size="10" fill="var(--muted)" font-family="inherit">六项都改变结论；碳价水平不是气候政策的全部。</text>
  </svg>
  <figcaption>图 4：碳定价的六个适用边界。覆盖率、MRV、价格/数量不确定性、配额分配、泄漏与收入用途、分配后果会改变效果与成本归属；教学边界清单，不是政策建议表。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-045-renewable-5-zh-t wbf-eco-045-renewable-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-045-renewable-5-zh-t">可再生能源占最终能源消费比重（1990—2021）</title>
<desc id="wbf-eco-045-renewable-5-zh-d">世界银行可再生能源占最终能源消费比重年度序列；1990—2021 年五国完整年度观测，共 32 年。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,116.1 54.3,118.6 66.5,119.5 78.8,123.6 91.0,124.8 103.3,130.1 115.5,126.7 127.8,128.2 140.1,129.8 152.3,127.3 164.6,129.5 176.8,133.2 189.1,137.6 201.4,147.2 213.6,158.7 225.9,167.4 238.1,170.5 250.4,175.2 262.6,177.7 274.9,179.9 287.2,183.3 299.4,186.4 311.7,185.8 323.9,185.8 336.2,184.5 348.5,183.6 360.7,182.3 373.0,180.8 385.2,179.5 397.5,177.1 409.7,175.2 422.0,174.3"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,208.5 54.3,207.5 66.5,206.6 78.8,208.2 91.0,208.8 103.3,206.9 115.5,206.6 127.8,207.5 140.1,207.5 152.3,203.8 164.6,204.7 176.8,206.9 189.1,206.6 201.4,205.0 213.6,204.4 225.9,203.5 238.1,201.6 250.4,201.9 262.6,200.4 274.9,198.8 287.2,198.5 299.4,195.4 311.7,195.1 323.9,193.8 336.2,193.5 348.5,193.8 360.7,192.6 373.0,191.4 385.2,190.7 397.5,189.8 409.7,187.3 422.0,187.6"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,215.0 54.3,215.3 66.5,215.0 78.8,215.0 91.0,214.4 103.3,214.4 115.5,214.7 127.8,212.8 140.1,212.2 152.3,211.3 164.6,210.0 176.8,209.4 189.1,207.8 201.4,204.7 213.6,201.9 225.9,198.8 238.1,194.8 250.4,188.9 262.6,189.8 274.9,188.3 287.2,185.5 299.4,182.7 311.7,179.2 323.9,179.2 336.2,178.0 348.5,176.1 360.7,177.4 373.0,174.3 385.2,171.8 397.5,168.3 409.7,164.0 422.0,166.8"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,66.6 54.3,69.4 66.5,70.1 78.8,71.6 91.0,71.3 103.3,78.2 115.5,83.1 127.8,85.6 140.1,85.3 152.3,84.7 164.6,88.7 176.8,93.1 189.1,88.1 201.4,81.3 213.6,80.9 225.9,78.2 238.1,76.3 250.4,74.7 262.6,75.4 274.9,69.4 287.2,76.0 299.4,80.9 311.7,86.2 323.9,90.0 336.2,91.8 348.5,85.6 360.7,80.3 373.0,80.6 385.2,75.7 397.5,73.8 409.7,66.0 422.0,76.9"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,56.7 54.3,59.8 66.5,61.4 78.8,61.4 91.0,64.5 103.3,67.6 115.5,68.8 127.8,72.6 140.1,72.2 152.3,75.0 164.6,75.7 176.8,75.0 189.1,79.1 201.4,79.7 213.6,81.9 225.9,84.1 238.1,87.2 250.4,92.5 262.6,99.0 274.9,105.2 287.2,108.9 299.4,112.7 311.7,113.3 323.9,113.0 336.2,116.1 348.5,117.6 360.7,118.9 373.0,120.4 385.2,119.2 397.5,117.3 409.7,109.3 422.0,113.0"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">57.1 % 最终能源消费</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-2.1 % 最终能源消费</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2021</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">德国</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">巴西</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 5：可再生能源占最终能源消费比重（1990—2021）。单位：% 最终能源消费；样本：1990—2021 年5国完整年度序列，共 32 个年度观测（中国、美国、德国、巴西、印度）；数据来源：World Bank Open Data（EG.FEC.RNEW.ZS），见来源[13]；可复算数据表：docs/data-verification/wb-eco-045-renewable.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-045-energy-use-pc-6-zh-t wbf-eco-045-energy-use-pc-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-045-energy-use-pc-6-zh-t">人均能源使用量：五国（1990—2024）</title>
<desc id="wbf-eco-045-energy-use-pc-6-zh-d">世界银行人均能源使用量（千克油当量/人），1990—2024 年五国完整年度序列，共 35 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,206.1 53.2,206.8 64.4,206.4 75.5,205.7 86.7,205.1 97.9,204.0 109.1,203.8 120.2,204.0 131.4,204.1 142.6,203.9 153.8,203.5 164.9,203.0 176.1,201.9 187.3,199.3 198.5,196.3 209.6,193.8 220.8,191.4 232.0,189.2 243.2,188.5 254.4,186.5 265.5,183.0 276.7,180.4 287.9,179.2 299.1,178.1 310.2,177.3 321.4,177.3 332.6,177.9 343.8,176.5 354.9,174.5 366.1,172.7 377.3,171.3 388.5,168.0 399.6,167.0 410.8,163.3 422.0,161.5"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,64.6 53.2,65.4 64.4,64.5 75.5,63.8 86.7,62.8 97.9,62.7 109.1,61.1 120.2,61.4 131.4,61.9 142.6,59.5 153.8,56.7 164.9,61.4 176.1,61.1 187.3,62.1 198.5,60.3 209.6,61.0 220.8,64.1 232.0,62.8 243.2,68.4 254.4,77.2 265.5,75.0 276.7,78.1 287.9,82.0 299.1,80.6 310.2,80.1 321.4,82.7 332.6,85.2 343.8,86.7 354.9,83.8 366.1,84.5 377.3,95.9 388.5,89.7 399.6,88.3 410.8,91.4 422.0,89.5"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,149.4 53.2,148.9 64.4,147.5 75.5,147.3 86.7,143.5 97.9,141.6 109.1,140.1 120.2,139.4 131.4,141.2 142.6,140.0 153.8,138.5 164.9,140.1 176.1,140.0 187.3,140.8 198.5,138.1 209.6,138.5 220.8,138.6 232.0,139.5 243.2,142.6 254.4,145.9 265.5,141.9 276.7,147.7 287.9,149.4 299.1,148.8 310.2,151.3 321.4,152.2 332.6,152.8 343.8,152.4 354.9,153.4 366.1,155.0 377.3,159.4 388.5,156.4 399.6,157.7 410.8,159.6 422.0,160.3"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,131.2 53.2,133.7 64.4,136.0 75.5,137.4 86.7,138.1 97.9,137.4 109.1,134.8 120.2,135.7 131.4,136.2 142.6,138.2 153.8,138.0 164.9,135.6 176.1,137.7 187.3,137.9 198.5,137.2 209.6,137.6 220.8,135.0 232.0,139.4 243.2,138.2 254.4,143.5 265.5,139.3 276.7,142.1 287.9,141.7 299.1,140.2 310.2,144.1 321.4,144.4 332.6,144.7 343.8,144.7 354.9,146.9 366.1,148.7 377.3,153.2 388.5,150.8 399.6,155.0 410.8,161.9 422.0,163.0"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.3 53.2,215.2 64.4,215.1 75.5,215.0 86.7,214.8 97.9,214.5 109.1,214.4 120.2,214.2 131.4,214.2 142.6,213.9 153.8,213.8 164.9,213.9 176.1,213.8 187.3,213.7 198.5,213.4 209.6,213.2 220.8,212.9 232.0,212.5 243.2,212.1 254.4,211.5 265.5,211.0 276.7,210.7 287.9,210.2 299.1,210.1 310.2,209.4 321.4,209.2 332.6,209.1 343.8,208.7 354.9,208.3 366.1,208.3 377.3,209.1 388.5,208.1 399.6,207.1 410.8,206.3 422.0,206.0"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">8674 千克油当量/人</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-295.0 千克油当量/人</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 6：人均能源使用量：五国（1990—2024）。单位：千克油当量/人；样本：1990—2024 年5国完整年度序列，共 35 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（EG.USE.PCAP.KG.OE），见来源[14]；可复算数据表：docs/data-verification/wb-eco-045-energy-use-pc.csv。</figcaption>
</figure>

## 常见误解

**“碳税和排放交易只是名字不同。”** 两者都能给排放定价，但碳税固定价格、排放交易固定数量；在理想条件下可以设成等价，现实中的覆盖、配额分配和价格控制会让结果不同[1][2]。

**“免费配额没有成本。”** 免费配额仍有机会成本：持有人可以把配额卖掉，也可以用配额覆盖排放。免费分配主要改变租金归属，不消除边际减排激励[1][2]。

**“国内减排多少，全球就减排多少。”** 若减排导致产业转移或进口增加，国内下降可能被境外上升部分抵消；评估时要看泄漏率和全球净减排[1][3]。

### 决策单：边际减排成本与碳价、配额分配、拍卖收入与成本归属、泄漏、政策组合与适用边界 怎么放进同一张表

这张单子不为《碳价、配额与减排成本：气候政策的配置账》复述定义，而是把“边际减排成本与碳价”“配额分配、拍卖收入与成本归属”“泄漏、政策组合与适用边界”摆到同一张桌面上。这是概念文，先把定义和边界钉住，不急着找政策结论。先写一句可检验的问题：在一个可观察的季度到一年内，边际减排成本与碳价的哪一种变化会让泄漏、政策组合与适用边界改变？如果问题里没有约束、没有时间窗口，也没有可观察的结果，后面的排序都只是意见。

先钉住边际减排成本与碳价的口径。它是水平值、比率、指数还是名义金额？分母是产出、人口、资产还是交易量，基期是哪一年，和配额分配、拍卖收入与成本归属的边界在哪里？““碳税和排放交易只是名字不同。””这类说法通常不是事实错误，而是把两个口径压进同一个词；先把分母写出来，再谈高低。

接着写配额分配、拍卖收入与成本归属与泄漏、政策组合与适用边界的关系。先发生的是一组决策，再经过价格、数量或制度中介，最后才落到本文关心的结果。每一步都要写清“谁在什么约束下改了什么、隔多久能看到”，不能只画一条没有节点的箭头。

ECO-045｜然后把正文算例放回同一张表：先抄下原始数值、单位和基期，按同一口径复算一次，再改一个参数看结果是否翻转。若算出来的方向和正文相反，先检查分母和时点，不要急着改结论；若换一组参数就翻转，把翻转点记在边界栏。

ECO-045｜最后写反证。若边际减排成本与碳价上升而泄漏、政策组合与适用边界没有按预期变化，可能是配额分配、拍卖收入与成本归属被制度、时滞或测量误差挡住了；若算例里的关键数值越过临界点，原来的排序就应降级为情景判断。

ECO-045｜再把制度放回来。边际减排成本与碳价不是自然常数，它的统计口径、覆盖范围和执行规则都随制度变；同样的数字在不同规则下会对应不同激励。跨市场比较前，先确认分子、分母和规则是不是同一套，否则只能并列展示，不能排高低。

ECO-045｜如果只能保留一行，就保留泄漏、政策组合与适用边界的阈值：写出一个可观察的数值或日期，说明什么结果会让你改写判断。其余解释可以压缩，这一行不能省；它决定了这张单子是决策工具，还是事后总结。

ECO-045｜这张单子不是一次性作业。每读到一个新数字，就回到“边际减排成本与碳价”或“泄漏、政策组合与适用边界”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

ECO-045｜存档时把《碳价、配额与减排成本：气候政策的配置账》的“边际减排成本与碳价”与“泄漏、政策组合与适用边界”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

ECO-045｜来源怎么用：完整出处见文末来源。这条来自World Bank，只能支撑对应的定义或口径，不能替代正文算例。引用时把作者、标题、年份和访问日期写全，别把背景来源当成证据。

## 关联

- 与 **ECO-029 环境能源与农业** 的关系：母文讲外部性、资源与能源转型的总体框架；本文把边际减排成本、配额和泄漏写成可计算的配置账。
- 与 **ECO-038 外部性、庇古税与总量控制** 的关系：母文比较价格工具与数量工具；本文进一步拆碳税、排放交易和配额分配的差异。
- 与 **ECO-043 研发、扩散与平台** 的关系：碳价需要低碳技术、电网和储能等配套创新，单靠价格不能解决技术锁定。
- 与 **ECO-040 财政乘数** 的关系：碳收入的使用会影响总需求与分配，但财政刺激不能替代减排激励。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. 概念辨别：碳税和排放交易分别固定什么变量？配额拍卖与免费分配在边际激励和租金归属上有什么不同？
2. 计算：基线排放 80 Mt，\(MAC(R)=10+5R\)，碳税 50 元/吨时减排多少？剩余排放和拍卖收入各是多少？减排成本是多少？
3. 适用条件：某国实施碳税，但覆盖部门很少、边境调节缺失、收入用于普遍补贴。指出三个会削弱减排效果或恶化分配的条件，并说明需要补充哪类配套政策。
4. 用 100 字说明“碳价、配额与减排成本：气候政策的配置账”里的核心指标，必须写出分母和单位。
5. 把“边际减排成本与碳价”与“配额分配、拍卖收入与成本归属”各写成一个可观察变量，并指出二者的时间差。
6. 给“泄漏、政策组合与适用边界”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《碳价、配额与减排成本：气候政策的配置账》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《碳价、配额与减排成本：气候政策的配置账》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《碳价、配额与减排成本：气候政策的配置账》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **概念迁移。** 把《碳价、配额与减排成本：气候政策的配置账》中“边际减排成本与碳价”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
11. **回源核对。** 回到来源[1]《State and Trends of Carbon Pricing 2024》，找出正文关于“边际减排成本与碳价”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《碳价、配额与减排成本：气候政策的配置账》中哪一个结论需要重写。
12. **来源复核（高阶）。** 在《碳价、配额与减排成本：气候政策的配置账》中，核心来源[1]《State and Trends of Carbon Pricing 2024》（World Bank）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：与 ECO-029 环境能源与农业 的关系：母文讲外部性、资源与能源转型的总体框架；本文把边际减排成本、配额和泄漏写成可计算的配置账。请结合《碳价、配额与减排成本：气候政策的配置账》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**12.** 参考答案：来源[1]为 World Bank 的《State and Trends of Carbon Pricing 2024》（https://openknowledge.worldbank.org/bitstreams/d14ff4b1-823f-4d70-927c-456449772089/download，访问日期 2026-11-23），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：与 ECO-029 环境能源与农业 的关系：母文讲外部性、资源与能源转型的总体框架；本文把边际减排成本、配额和泄漏写成可计算的配置账。结合本文的核心内容：碳定价（carbon pricing）是给温室气体排放加上价格的政策，主要包括碳税（carbon tax）和排放交易体系（emissions trading system, ETS）。 作答时还应写出边界或反例：碳价只覆盖部分排放源时，未被覆盖的部门可能扩张；覆盖率和抵扣规则决定实际减排效果[1][3]。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-045-01"></div>

<div data-photo="PH-ECO-045-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] World Bank | 用于核对碳税与排放交易是主要碳定价工具、配额拍卖产生公共收入、免费分配把租金给受管制企业，以及覆盖范围与收入使用影响政策效果；正文税率、配额与金额为教学假设。 |
| [2] OECD Publishing | 用于核对有效碳率覆盖能源与工业排放、不同国家与部门的碳价差异，以及碳税和排放交易可以并存；正文不把某一国家的碳价写成普遍水平。 |
| [3] Intergovernmental Panel on Climate Change | 用于核对碳定价是减缓气候变化的政策工具之一，政策组合、技术扩散和需求侧改变共同影响减排，且单靠碳价不能解决所有部门壁垒；正文不引用具体全球减排统计。 |
| [4] IMF | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Benefit incidence of unemployment benefits and ALMP to poorest quintile (% of total U/ALMP benefits)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Previous allocation - Approval (year)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Previous allocation - Amount disbursed (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Current allocation - Approval (year)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Current allocation - Total indicative amount (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Incidence of HIV, all (per 1,000 uninfected population)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] 世界银行 | 用于展示五国能源结构转型的长期差异；该指标以最终能源消费为分母，不反映电网系统成本或减排成本。 |
| [14] 世界银行 | 用于展示五国能源消费规模的长期水平；人均能源使用量按一次能源口径计算，受产业结构、气候与能源效率共同影响，不直接等于排放量。 |

## 来源

1. World Bank, *State and Trends of Carbon Pricing 2024*. https://openknowledge.worldbank.org/bitstreams/d14ff4b1-823f-4d70-927c-456449772089/download
2. OECD, *Effective Carbon Rates 2023: Pricing Greenhouse Gas Emissions through Taxes and Emissions Trading*. https://www.oecd.org/en/publications/effective-carbon-rates-2023_b84d5b36-en.html
3. IPCC, *Climate Change 2022: Mitigation of Climate Change, Summary for Policymakers*. https://www.ipcc.ch/report/ar6/wg3/chapter/summary-for-policymakers/
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm>（访问日期：2026-11-25）
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
7. World Bank. *Benefit incidence of unemployment benefits and ALMP to poorest quintile (% of total U/ALMP benefits) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/per_lm_alllm.ben_q1_tot>（访问日期：2026-12-19）
8. World Bank. *Previous allocation - Approval (year) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/7.3_PREV.ALLOCATION.YEAR>（访问日期：2026-12-19）
9. World Bank. *Previous allocation - Amount disbursed (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/7.4_PREV.ALLOCATION.AMOUNT>（访问日期：2026-12-19）
10. World Bank. *Current allocation - Approval (year) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/7.5_CURR.ALLOCATION.YEAR>（访问日期：2026-12-19）
11. World Bank. *Current allocation - Total indicative amount (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/7.6_CURR.ALLOCATION.AMOUNT>（访问日期：2026-12-19）
12. World Bank. *Incidence of HIV, all (per 1,000 uninfected population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.HIV.INCD.TL.P3>（访问日期：2026-12-19）
13. World Bank. *World Bank Open Data indicator EG.FEC.RNEW.ZS: Renewable energy consumption (% of total final energy consumption)*. World Bank. <https://data.worldbank.org/indicator/EG.FEC.RNEW.ZS>（访问日期：2026-12-21）
14. World Bank. *World Bank Open Data indicator EG.USE.PCAP.KG.OE: Energy use (kg of oil equivalent per capita)*. World Bank. <https://data.worldbank.org/indicator/EG.USE.PCAP.KG.OE>（访问日期：2026-12-21）
