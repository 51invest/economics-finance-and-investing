---
lang: zh-CN
title: 菲利普斯曲线的三种版本：工资、预期与供给冲击
slug: three-phillips-curves-wages-expectations-supply-shocks
summary: >-
  菲利普斯曲线不是一条固定斜率的线。工资谈判版把通胀与失业写成此消彼长，预期增强版把“预期到的通胀”从曲线中抽走，供给冲击版则让曲线整体移动。三种版本叠在一起，才能解释为什么同一个失业率有时伴随高通胀、有时伴随低通胀。
---


## 定义与直觉

**菲利普斯曲线（Phillips curve）**描述通胀率与失业率之间的经验关系。最朴素的版本来自工资谈判：失业率低时，劳动市场紧，工人和工会更容易争取加薪；企业把工资成本转成价格，于是低失业伴随高通胀。这个版本把通胀写成工资压力的结果，而不是货币数量的直接结果[1]。

但“低失业一定高通胀”在 1970 年代失效：石油冲击让通胀和失业同时上升。于是出现了**预期增强版**和**供给冲击版**。前者把通胀拆成“预期到的通胀”与“未预期到的通胀”，后者把能源、进口品和供应链成本单独列为移动曲线的力量。三种版本不是互相替代，而是解释不同时间尺度上的同一现象。

## 三种版本

**工资谈判版**：`π = π_w − β(u − u*)`。`π_w` 是工资谈判带来的基础通胀，`u` 是失业率，`u*` 是自然失业率，`β` 衡量劳动市场松紧对通胀的挤压。失业低于自然率时，通胀高于工资基础；高于自然率时相反。

**预期增强版**：`π = π^e − β(u − u*) + ε`。`π^e` 是家庭和企业预期的通胀。关键变化是：如果央行能让 `π^e` 下降，同样的失业率可以对应更低的实际通胀；反过来，预期一旦脱锚，降低通胀就要先付出更高的失业代价。

**供给冲击版**：`π = π^e − β(u − u*) + s`。`s` 是能源、进口中间品、运费或粮食的冲击。`s > 0` 时，曲线整体上移：同样的失业率对应更高通胀。1970 年代的“滞胀”就是 `s` 连续为正、`π^e` 又不肯下降的结果。

## 正式表达与示例

假设自然失业率 `u* = 4%`，`β = 1.5`，当前失业率 `u = 6%`，预期通胀 `π^e = 2%`，供给冲击 `s = 1%`。代入预期增强版：

`π = 2% − 1.5×(6% − 4%) + 1% = 0%`。

同样的 6% 失业率，如果没有供给冲击，通胀是 `−1%`，即通缩；如果预期升到 4%，通胀是 2%。这说明失业率本身不能决定通胀，预期和冲击同样重要。

再看降低通胀的代价。若当前通胀 5%、目标 2%，需要压低 3 个百分点。假设牺牲比率是每年 2 个百分点的失业率换 1 个百分点的通胀，那么把通胀降到 2% 需要约 6 个百分点的“失业率—年份”（例如失业率高出自然率 2 个百分点、持续 3 年）。牺牲比率不是物理常数，它取决于预期下降的速度和劳动市场的制度。以上数字均为教学假设。

## 图表

<figure>
<svg role="img" aria-labelledby="fig-three-phillips-curves-wages-expectations-supply-shocks-1-title fig-three-phillips-curves-wages-expectations-supply-shocks-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-three-phillips-curves-wages-expectations-supply-shocks-1-title">菲利普斯曲线的三层传导</title>
<desc id="fig-three-phillips-curves-wages-expectations-supply-shocks-1-desc">四步链：劳动市场松紧、工资谈判、预期形成、供给冲击与最终通胀。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">工资—预期—冲击的传导链</text>
<text x="24" y="54" font-size="11" text-anchor="start">工资谈判先形成基础通胀，预期决定能否持续，供给冲击负责移动曲线。</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">劳动市场松紧</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">u 低于 u*</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">工资谈判</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">π_w 上升</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">预期形成</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">π^e 跟随</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">供给冲击</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">s 移动曲线</text>
<rect x="502" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="557" y="140" font-size="12" text-anchor="middle">实际通胀</text>
<text x="557" y="184" font-size="12" text-anchor="middle" font-weight="700">π 落地</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="491" y1="160" x2="501" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">教学示意，不含统计数据。</text>
</g>
</svg>
<figcaption>图 1：菲利普斯曲线的三层传导；教学示意。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-three-phillips-curves-wages-expectations-supply-shocks-2-title fig-three-phillips-curves-wages-expectations-supply-shocks-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-three-phillips-curves-wages-expectations-supply-shocks-2-title">三种版本的通胀读数</title>
<desc id="fig-three-phillips-curves-wages-expectations-supply-shocks-2-desc">在 u=6%、u*=4%、β=1.5 下，三种版本分别给出 0%、−1% 和 0% 的通胀。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">同一失业率，三种通胀读数</text>
<text x="24" y="54" font-size="11" text-anchor="start">6% 失业率下：工资版 0%，预期版 −1%，供给冲击版 0%。</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">工资版</text>
<rect x="178" y="78" width="8" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">0%</text>
<text x="20" y="145" font-size="12">预期版</text>
<rect x="178" y="126" width="180" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">−1%</text>
<text x="20" y="193" font-size="12">供给冲击版</text>
<rect x="178" y="174" width="8" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="191" font-size="12" font-weight="700">0%</text>
<text x="20" y="241" font-size="12">预期升至4%</text>
<rect x="178" y="222" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="239" font-size="12" font-weight="700">2%</text>
<text x="24" y="292" font-size="11" text-anchor="start">教学假设；单位：%。</text>
</g>
</svg>
<figcaption>图 2：同一失业率下三种版本的通胀读数；教学假设，单位 %。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-three-phillips-curves-wages-expectations-supply-shocks-3-title fig-three-phillips-curves-wages-expectations-supply-shocks-3-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-three-phillips-curves-wages-expectations-supply-shocks-3-title">通胀来源的三区判断</title>
<desc id="fig-three-phillips-curves-wages-expectations-supply-shocks-3-desc">三区决策图：需求驱动看产出缺口，预期驱动看预期锚定，供给驱动看进口与能源价格。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">先判断通胀的来源</text>
<text x="24" y="54" font-size="11" text-anchor="start">需求、预期、供给三类来源对应不同的政策工具；判断错来源会用错药。</text>
<line x1="40" y1="190" x2="600" y2="190" stroke="currentColor" stroke-width="1.2" opacity=".55"/>
<rect x="40" y="160" width="186.66666666666666" height="60" fill="currentColor" opacity="0.06" stroke="currentColor" stroke-width="1"/>
<text x="133.33333333333331" y="182" font-size="12" text-anchor="middle">需求驱动</text>
<text x="133.33333333333331" y="206" font-size="10" text-anchor="middle">产出缺口为正</text>
<rect x="226.66666666666666" y="160" width="186.66666666666666" height="60" fill="currentColor" opacity="0.1" stroke="currentColor" stroke-width="1"/>
<text x="320" y="182" font-size="12" text-anchor="middle">预期驱动</text>
<text x="320" y="206" font-size="10" text-anchor="middle">π^e 脱锚</text>
<rect x="413.3333333333333" y="160" width="186.66666666666666" height="60" fill="currentColor" opacity="0.14" stroke="currentColor" stroke-width="1"/>
<text x="506.66666666666663" y="182" font-size="12" text-anchor="middle">供给驱动</text>
<text x="506.66666666666663" y="206" font-size="10" text-anchor="middle">s 为正且集中</text>
<line x1="226.66666666666666" y1="148" x2="226.66666666666666" y2="232" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="226.66666666666666" y="252" font-size="11" text-anchor="middle">需求</text>
<line x1="413.3333333333333" y1="148" x2="413.3333333333333" y2="232" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="413.3333333333333" y="252" font-size="11" text-anchor="middle">预期</text>
<line x1="600" y1="148" x2="600" y2="232" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="600" y="252" font-size="11" text-anchor="middle">供给</text>
<text x="24" y="286" font-size="11" text-anchor="start">阈值仅为教学分界，不是统计门槛。</text>
</g>
</svg>
<figcaption>图 3：通胀来源的三区判断；教学示意。</figcaption>
</figure>

图 1 把工资谈判、预期和供给冲击串成一条传导链；图 2 用同一组失业率展示三种版本给出的不同通胀；图 3 把“需求驱动、预期驱动、供给驱动”拆成三个政策判断区。图中数字均为教学假设。

## 适用条件与边界

菲利普斯曲线在三种情况下会变得不可靠：

1. **预期脱锚。** 如果家庭和企业不再相信央行会把通胀拉回目标，`π^e` 会跟着实际通胀走，曲线变得陡峭，降低通胀的代价上升。
2. **供给冲击主导。** 能源或粮食价格一次性大幅上升时，用加息压低需求会同时压低产出，却不一定能快速压低通胀；政策需要在“二次通胀”和“衰退”之间分配代价。
3. **劳动市场结构变化。** 工会密度、最低工资、劳动合同期限和移民都会改变 `β`；同一个失业率在不同制度下对应不同的工资压力。
4. **测量误差。** 失业率只统计积极找工作的人，放弃求职者不算失业；实际劳动市场松紧可能被低估[2]。

因此，菲利普斯曲线适合做“方向判断”和“代价估算”，不适合当成精确的自动导航仪。

## 政策含义与分布

菲利普斯曲线不只是央行的事，它还决定谁承担降通胀的代价。加息压低需求时，先受影响的是对利率敏感的住房、耐用品和投资，再传到工资和服务业；低技能、临时合同和年轻劳动者通常先失去工作。也就是说，同样的“失业率—年份”代价，分布并不均匀。

如果央行只盯通胀、不看就业分布，就可能用一次深度衰退换取快速降温[4]；如果只盯失业、不愿承受短期产出损失，通胀预期可能脱锚，最后反而要求更高的失业。政策的空间在于：先用供给端措施（能源储备、港口效率、竞争政策）削弱 `s`，再用可信的沟通压低 `π^e`，最后才用需求压缩处理剩余的通胀。顺序错了，代价会叠加。

一个可检验的推论是：如果通胀主要由 `s` 驱动，加息后通胀下降很慢、失业上升很快；如果主要由需求驱动，加息后通胀和失业会较快回到趋势。读数据时，先把“通胀来源”拆开，再判断政策是否有效。

## 常见误解

**误解一：低失业必然高通胀。** 只在工资谈判版、且预期和供给不变时成立。预期下降或供给冲击为负时，低失业可以伴随低通胀。

**误解二：通胀下降必然需要高失业。** 如果预期已经锚定、供给冲击消退，央行可以在不显著提高失业的情况下降低通胀；代价取决于可信度[3]。

**误解三：菲利普斯曲线已经消失。** 2021—2023 年的通胀反弹说明它没有消失，只是被供给冲击和预期变化推着走；忽略 `s` 和 `π^e` 会误读数据。

## 深化：三条曲线的识别与政策含义

**“三条菲利普斯曲线”通常指三种关系**：失业与工资增长、失业与物价上涨、以及通胀与通胀预期。三者不是同一张图的三条线，而是三个不同机制；混用会把“工资压力”直接当成“物价压力”，或把“预期变化”当成“需求过热”。

**工资曲线**看劳动力市场紧张程度：失业率低、职位空缺高时，工资增速上升。但工资到物价之间还隔着生产率、利润率和进口成本；工资涨 5%、生产率涨 2%，单位劳动成本只涨 3%，物价压力有限。

**物价曲线**看产出缺口和成本冲击。需求过热会推高核心通胀，但能源和食品冲击会推高整体通胀而不一定推高核心；2011 年和 2022 年的区别就在这里。看政策时，央行更关心核心和预期，而不是整体通胀的短期波动。

**预期曲线**看通胀预期是否脱锚。若家庭和企业的长期预期随实际通胀上升，工资谈判和定价会提前反映，政策需要更大力度。预期是菲利普斯曲线里最不稳定的部分，也是央行沟通的重点。

**识别困难**：三条曲线都可能被供给冲击、全球化、工会密度、最低工资和移民改变。用单一国家、单一时期估计，结论很容易过时；跨国比较要控制制度差异。

**政策含义**：需求过热时，加息通过压低缺口和预期起作用；供给冲击时，加息不能增加能源供给，只能防止二次传导；预期脱锚时，政策需要更果断、更持久。把三种情形分开，才不会“一看到通胀就加息”。

**常见误用**：把低失业率必然等同于高通胀；把工资上涨必然等同于物价上涨；把一次供给冲击当成需求过热。三条曲线要分别看，且要看滞后和修订。

## 反证条件

三种菲利普斯曲线的解释依赖识别假设。出现以下情况时，结论需要重估：

1. **预期度量滞后。** 若调查预期只反映过去通胀，预期增强版的斜率会被高估；要用市场定价和前瞻调查交叉验证。
2. **供给冲击持续化。** 若能源或供应链冲击不是一次性，而是持续改变成本结构，牺牲比率会上升，短期加息的效果下降。
3. **劳动松弛度量错误。** 若灰心求职者、零工和兼职被误分类，失业率不能代表真实松弛，β 会被低估或高估。
4. **央行信誉换挡。** 若通胀目标的可信度发生制度性变化，同样的失业率会对应不同的预期和实际通胀。
5. **价格管制或补贴压住读数。** 若行政手段短期压低measured通胀，曲线斜率是人为的，不能外推。
6. **样本混入不同货币 regime。** 若估计期跨越金本位、布雷顿森林和浮动汇率，β 是异质结构的平均，不是单一规律。

反证条件不是否定模型，而是说明它只在特定制度与度量下成立。

## 反证条件（续）

还有三项会改变三种曲线的判断：

7. **工资谈判覆盖下降。** 若工会密度和集体谈判覆盖率下降，工资曲线变平，低失业对工资的推动减弱。
8. **进口价格主导通胀。** 若全球化使进口品和中间品价格成为主要通胀源，国内失业缺口的解释力下降，供给冲击版更重要。
9. **核心与整体口径混用。** 若用整体通胀估计斜率、却用核心通胀做政策判断，结论会被能源和食品的短期波动误导。

**实践含义：** 判断菲利普斯曲线是否可用，不是看它拟合得多好，而是看换一种预期度量、换一个货币 regime 后，政策结论是否仍然成立。若不成立，它描述的是特定制度，而不是自然规律。

**数据附注：** 估计曲线时，通胀、失业和预期要用同一频率和同一季节调整口径；混用整体与核心、失业与就业不足，会改变斜率。

**范围说明：** 跨国比较要用同一预期调查和同一失业定义；制度差异本身可能就是斜率差异的来源。

<figure>
  <svg role="img" aria-labelledby="eco-050-zh-fig4-title eco-050-zh-fig4-desc" viewBox="0 0 460 300" width="100%">
    <title id="eco-050-zh-fig4-title">边界条件判断卡</title>
    <desc id="eco-050-zh-fig4-desc">四个条件分别检查菲利普斯曲线、通胀预期与供给冲击、数据口径一致、时间窗口足够；四项中至少三项成立，才把本文结论外推到新场景。</desc>
    <rect x="14" y="8" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="12" font-weight="700" fill="var(--text)">四项条件至少三项成立，才外推</text>
  <rect x="14" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="74" font-size="10" font-weight="700" fill="var(--accent)">条件 1</text>
    <foreignObject x="24" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">菲利普斯曲线</div></foreignObject>
  <rect x="244" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="74" font-size="10" font-weight="700" fill="var(--accent)">条件 2</text>
    <foreignObject x="254" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">通胀预期与供给冲击</div></foreignObject>
  <rect x="14" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="194" font-size="10" font-weight="700" fill="var(--accent)">条件 3</text>
    <foreignObject x="24" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">数据口径一致</div></foreignObject>
  <rect x="244" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="194" font-size="10" font-weight="700" fill="var(--accent)">条件 4</text>
    <foreignObject x="254" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">时间窗口足够</div></foreignObject>
  </svg>
  <figcaption>图 4：边界条件判断卡。 四个条件分别检查菲利普斯曲线、通胀预期与供给冲击、数据口径一致、时间窗口足够；四项中至少三项成立，才把本文结论外推到新场景。 教学判断图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="df-eco-050-unrate-5-zh-t df-eco-050-unrate-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="df-eco-050-unrate-5-zh-t">美国失业率月度走势（2016—2026）</title>
<desc id="df-eco-050-unrate-5-zh-d">美国失业率月度序列，2016-01 至 2026-09，共 129 个观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,163.9 45.0,162.8 47.9,161.7 50.9,160.7 53.9,163.9 56.8,162.8 59.8,163.9 62.8,162.8 65.8,161.7 68.7,162.8 71.7,164.9 74.7,164.9 77.6,164.9 80.6,166.0 83.6,168.2 86.5,168.2 89.5,168.2 92.5,169.2 95.4,169.2 98.4,168.2 101.4,169.2 104.3,170.3 107.3,170.3 110.3,171.4 113.3,172.4 116.2,171.4 119.2,172.4 122.2,172.4 125.1,174.6 128.1,172.4 131.1,174.6 134.0,174.6 137.0,175.7 140.0,174.6 142.9,174.6 145.9,173.5 148.9,172.4 151.8,174.6 154.8,174.6 157.8,175.7 160.8,176.7 163.7,176.7 166.7,175.7 169.7,176.7 172.6,177.8 175.6,176.7 178.6,176.7 181.5,176.7 184.5,176.7 187.5,177.8 190.4,168.2 193.4,56.7 196.4,73.8 199.3,97.4 202.3,106.0 205.3,125.3 208.3,131.7 211.2,141.4 214.2,143.5 217.2,143.5 220.1,146.7 223.1,148.9 226.1,149.9 229.0,149.9 232.0,153.1 235.0,152.1 237.9,157.4 240.9,160.7 243.9,164.9 246.8,167.1 249.8,171.4 252.8,173.5 255.8,172.4 258.7,173.5 261.7,175.7 264.7,175.7 267.6,176.7 270.6,176.7 273.6,177.8 276.5,176.7 279.5,177.8 282.5,176.7 285.4,176.7 288.4,177.8 291.4,177.8 294.3,176.7 297.3,177.8 300.3,178.9 303.3,176.7 306.2,176.7 309.2,177.8 312.2,175.7 315.1,175.7 318.1,173.5 321.1,175.7 324.0,174.6 327.0,175.7 330.0,173.5 332.9,173.5 335.9,173.5 338.9,173.5 341.8,171.4 344.8,170.3 347.8,170.3 350.8,171.4 353.7,171.4 356.7,170.3 359.7,171.4 362.6,172.4 365.6,170.3 368.6,170.3 371.5,170.3 374.5,169.2 377.5,171.4 380.4,169.2 383.4,169.2 386.4,168.2 389.3,215.3 392.3,167.1 395.3,168.2 398.3,169.2 401.2,168.2 404.2,169.2 407.2,169.2 410.1,169.2 413.1,170.3 416.1,171.4 419.0,171.4 422.0,170.3"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">16 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-1.2 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2016</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2026</text>
</svg>
  <figcaption>图 5：美国失业率月度走势。单位：%；样本：2016-01 至 2026-09 的 129 个月度观测；数据来源：FRED series UNRATE，见来源[7]；可复算数据表：data/raw/fred/unrate.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="snap-eco-050-unemployment-inflation-6-zh-t snap-eco-050-unemployment-inflation-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="snap-eco-050-unemployment-inflation-6-zh-t">美国失业率与通胀：共同月份（2024—2026）</title>
<desc id="snap-eco-050-unemployment-inflation-6-zh-d">美国失业率（季调）与 BIS 汇编的美国 CPI 同比按共同月份对齐，任一序列缺值的月份整月剔除。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,114.7 54.3,100.2 66.5,100.2 78.8,100.2 91.0,100.2 103.3,85.7 115.5,78.4 127.8,78.4 140.1,85.7 152.3,85.7 164.6,78.4 176.8,85.7 189.1,92.9 201.4,78.4 213.6,78.4 225.9,78.4 238.1,71.2 250.4,85.7 262.6,71.2 274.9,71.2 287.2,63.9 299.4,56.7 311.7,63.9 323.9,71.2 336.2,63.9 348.5,71.2 360.7,71.2 373.0,71.2 385.2,78.4 397.5,85.7 409.7,85.7 422.0,78.4"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,158.8 54.3,154.3 66.5,130.8 78.8,139.5 91.0,145.9 103.3,167.5 115.5,173.0 127.8,199.4 140.1,205.9 152.3,194.5 164.6,183.6 176.8,173.5 189.1,165.4 201.4,178.3 213.6,209.6 225.9,215.3 238.1,212.2 250.4,189.4 262.6,186.8 274.9,171.5 287.2,164.5 299.4,184.6 311.7,188.8 323.9,209.9 336.2,207.9 348.5,146.8 360.7,106.6 373.0,74.9 385.2,126.9 397.5,139.0 409.7,136.7 422.0,111.9"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">4.7 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">2.1 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2024-01</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2026-09</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">美国失业率</text>
<text x="158" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国 CPI 同比</text>
</svg>
  <figcaption>图 6：美国失业率与通胀：共同月份（2024—2026）。单位：%；样本：2024-01 至 2026-09 的 32 个月度观测；数据来源：FRED UNRATE 与 BIS 长期 CPI 统计，见来源[7][14]；可复算数据表：data/snapshots/2026-11-04/unemployment-inflation.json。</figcaption>
</figure>

## 练习

1. 用工资谈判版解释：失业率从 5% 降到 4%，为什么通胀可能上升？
2. 给定 `u*=4%`、`β=1.2`、`π^e=2%`、`s=0`，分别算 `u=3%`、`4%`、`6%` 时的通胀。
3. 若目标是把通胀从 4% 降到 2%，牺牲比率为 1.5，估算需要的失业率—年份。
4. 判断 1970 年代滞胀更接近哪一种版本，并说明 `s` 和 `π^e` 各起什么作用。
5. 比较央行信誉高与低两种情形，哪一种降低通胀的失业代价更小？为什么？
6. 给出一个“低失业+低通胀”的现实组合，并列出至少两个可能解释。
7. 用本文框架判断：一次油价上涨后，央行立即加息是否一定能压低通胀？写出条件。
8. 工资上涨 5%、生产率上涨 2%，单位劳动成本涨多少？这对物价意味着什么？
9. 供给冲击与需求过热在政策应对上有什么不同？
10. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“菲利普斯曲线”。
11. **图表解读。** 观察图 1“菲利普斯曲线的三层传导”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
12. **来源复核（高阶）。** 在《菲利普斯曲线的三种版本：工资、预期与供给冲击》中，核心来源[1]《Principles of Economics 3e, 22.1 Tracking Inflation》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：先修 ECO-013；对照 ECO-014；相邻 ECO-039、ECO-046。请结合《菲利普斯曲线的三种版本：工资、预期与供给冲击》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**12.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 22.1 Tracking Inflation》（https://openstax.org/books/principles-economics-3e/pages/22-1-tracking-inflation，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：先修 ECO-013；对照 ECO-014；相邻 ECO-039、ECO-046。结合本文的核心内容：菲利普斯曲线（Phillips curve）描述通胀率与失业率之间的经验关系。 作答时还应写出边界或反例：菲利普斯曲线在三种情况下会变得不可靠： 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 关联

先修 ECO-013；对照 ECO-014；相邻 ECO-039、ECO-046。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-050-01"></div>

<div data-photo="PH-ECO-050-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 支持通胀衡量、名义与实际变量的区分。 |
| [2] OpenStax | 支持失业率定义、劳动市场松紧与自然失业率的口径。 |
| [3] OpenStax | 支持货币政策对产出、就业与通胀的传导关系。 |
| [4] Board of Governors of the Federal Reserve System | 支持美联储双重使命、预期管理与政策约束的官方表述。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] FRED | 用于核对美国失业率月度公开序列的统计口径与时间范围；正文中的教学推演与来源事实分开标注。 |
| [8] World Bank | 世界银行世界发展指标（WDI）“Communications, computer, etc. (% of service exports, BoP)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Women participating in the three decisions (own health care, major household purchases, and visiting family) (% of women age 15-49)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Poverty Headcount ($4 a day)-Rural”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Vulnerable ($4-10 a day) Headcount-Rural”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Poverty Severity ($1.90 a day)-Rural”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] World Bank | 世界银行公开指标“Employers-Bottom 40 Percent (%), Male”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [14] Bank for International Settlements | 用于核对美国 CPI 月度同比序列的口径与月份。 |

## 来源

1. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 22.1 Tracking Inflation*. OpenStax, accessed 2026-10-30. <https://openstax.org/books/principles-economics-3e/pages/22-1-tracking-inflation>
2. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 21.1 How Economists Define and Compute Unemployment Rate*. OpenStax, accessed 2026-10-30. <https://openstax.org/books/principles-economics-3e/pages/21-1-how-economists-define-and-compute-unemployment-rate>
3. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 28.4 Monetary Policy and Economic Outcomes*. OpenStax, accessed 2026-10-30. <https://openstax.org/books/principles-economics-3e/pages/28-4-monetary-policy-and-economic-outcomes>
4. Board of Governors of the Federal Reserve System, *Monetary Policy: What Are Its Goals? How Does It Work?*. Board of Governors of the Federal Reserve System, accessed 2026-10-30. <https://www.federalreserve.gov/monetarypolicy/monetary-policy-what-are-its-goals-how-does-it-work.htm>
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
7. Federal Reserve Bank of St. Louis (FRED). *Unemployment Rate (UNRATE)*. Federal Reserve Bank of St. Louis (FRED). <https://fred.stlouisfed.org/series/UNRATE>（访问日期：2026-12-19）
8. World Bank. *Communications, computer, etc. (% of service exports, BoP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/BX.GSR.CMCP.ZS>（访问日期：2026-12-19）
9. World Bank. *Women participating in the three decisions (own health care, major household purchases, and visiting family) (% of women age 15-49) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SG.DMK.ALLD.FN.ZS>（访问日期：2026-12-19）
10. World Bank. *Poverty Headcount ($4 a day)-Rural — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.1.HCount.Poor4uds>（访问日期：2026-12-19）
11. World Bank. *Vulnerable ($4-10 a day) Headcount-Rural — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.1.HCount.Vul4to10>（访问日期：2026-12-19）
12. World Bank. *Poverty Severity ($1.90 a day)-Rural — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.1.PSev.1.90usd>（访问日期：2026-12-19）
13. World Bank. *Employers-Bottom 40 Percent (%), Male — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.1.Employer.B40>（访问日期：2026-12-19）
14. Bank for International Settlements. *Consumer price indices (CPIs) — BIS statistics*. Bank for International Settlements. <https://www.bis.org/statistics/cpi.htm>（访问日期：2026-11-04）
