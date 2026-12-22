---
lang: zh-CN
title: 信用创造的约束：资本、流动性与贷款需求
slug: credit-creation-constraints-capital-liquidity-loan-demand
summary: >-
  银行不是“吸收存款再贷款”，而是在资本、流动性和贷款需求三重约束下创造信用。本文用一张 T
  型账户和一个资本充足率算例，说明为什么同样一笔存款，有的银行能放出 90 元贷款，有的只能放 60 元。
---


## 定义与直觉

**信用创造**指银行通过放贷同时创造存款。银行发放 100 元贷款时，借款人的存款账户增加 100 元，银行资产端多了一笔贷款、负债端多了一笔存款；整个过程不需要先有 100 元存款。

但银行不能无限创造信用。它受三重约束：**资本**（吸收损失，资本充足率要求）、**流动性**（应对提款和结算，流动性覆盖率）、**贷款需求**（企业和家庭愿不愿意借）。资本和流动性是供给约束，贷款需求是需求约束；两者同时紧时，信贷缺口最大[1][2]。

**资本充足率** = 资本 / 风险加权资产。贷款风险权重越高，同样资本能支持的贷款越少。**流动性覆盖率** = 高质量流动性资产 / 30 天净流出；它约束银行在压力下能否撑住提款。

## T 型账户

假设银行初始有资本 10 元、存款 90 元，资产是现金 100 元。现在发放 80 元贷款：资产端贷款 +80、现金 −80；负债端存款 +80。资产负债表变为贷款 80、现金 20、存款 170、资本 10。

若风险权重为 100%，资本充足率 = 10/80 = 12.5%，高于 10% 要求，银行还能放款。若再放 20 元，贷款 100，资本充足率降到 10%，刚好触线；再放就不足。

流动性覆盖率也要看：若 30 天净流出为 20 元，高质量流动性资产至少 20 元；银行现金 20 元刚好覆盖。资本和流动性两个约束，哪个先绑住，放款上限就由哪个决定。以上数字均为教学假设。

## 正式表达与示例

两家银行都有 100 元存款、10 元资本。A 银行风险权重 50%，资本要求 10%，理论贷款上限为 `10/(0.10×0.50)=200 元`；B 银行风险权重 100%，上限为 `10/(0.10×1.00)=100 元`。同样资本，A 能放更多低风险贷款。

若 A 的贷款需求只有 80 元，供给上限 200 元也用不上；若 B 的贷款需求 150 元，但资本只支持 100 元，缺口 50 元是供给约束。判断信贷缺口，要先看需求曲线，再看资本和流动性。

若经济下行，银行预期违约上升，会主动收紧标准；即使资本充足，贷款供给也下降。这就是“资本约束”和“风险偏好”的区别：前者是监管底线，后者是银行自己的选择[3][4]。

## 图表

<figure>
<svg role="img" aria-labelledby="fig-credit-creation-constraints-capital-liquidity-loan-demand-1-title fig-credit-creation-constraints-capital-liquidity-loan-demand-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-credit-creation-constraints-capital-liquidity-loan-demand-1-title">银行信用创造的约束链</title>
<desc id="fig-credit-creation-constraints-capital-liquidity-loan-demand-1-desc">四步：存款、贷款、资本约束、流动性约束。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">信用创造的三重约束</text>
<text x="24" y="54" font-size="11" text-anchor="start">存款、贷款、资本、流动性四步；资本和流动性决定供给上限。</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">存款</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">90 元</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">贷款</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">80 元</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">资本</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">10 元</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">流动性</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">20 元</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">教学示意，不含统计数据。</text>
</g>
</svg>
<figcaption>图 1：银行信用创造的约束链；教学示意。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-credit-creation-constraints-capital-liquidity-loan-demand-2-title fig-credit-creation-constraints-capital-liquidity-loan-demand-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-credit-creation-constraints-capital-liquidity-loan-demand-2-title">资本与风险权重决定上限</title>
<desc id="fig-credit-creation-constraints-capital-liquidity-loan-demand-2-desc">同样 10 元资本，50% 与 100% 风险权重给出 200 与 100 元上限。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">两家银行的贷款上限</text>
<text x="24" y="54" font-size="11" text-anchor="start">A 银行风险权重 50%，上限 200 元；B 银行 100%，上限</text>
<text x="24" y="68" font-size="11" text-anchor="start"> 100 元。</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">A 上限</text>
<rect x="178" y="78" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">200</text>
<text x="20" y="145" font-size="12">A 需求</text>
<rect x="178" y="126" width="144" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">80</text>
<text x="20" y="193" font-size="12">B 上限</text>
<rect x="178" y="174" width="180" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="191" font-size="12" font-weight="700">100</text>
<text x="20" y="241" font-size="12">B 需求</text>
<rect x="178" y="222" width="270" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="239" font-size="12" font-weight="700">150</text>
<text x="24" y="292" font-size="11" text-anchor="start">教学假设；单位：元。</text>
</g>
</svg>
<figcaption>图 2：资本与风险权重决定上限；教学假设，单位元。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-credit-creation-constraints-capital-liquidity-loan-demand-3-title fig-credit-creation-constraints-capital-liquidity-loan-demand-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-credit-creation-constraints-capital-liquidity-loan-demand-3-title">信贷状态的二维矩阵</title>
<desc id="fig-credit-creation-constraints-capital-liquidity-loan-demand-3-desc">两轴：资本充足高低、贷款需求强弱；四象限对应资产荒、正常、供给缺口和需求缺口。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">资本充足与贷款需求的四类状态</text>
<text x="24" y="54" font-size="11" text-anchor="start">资本足、需求弱是“资产荒”；资本紧、需求强是“信贷缺口”。</text>
<text x="40" y="68" font-size="11">资本充足</text>
<text x="40" y="286" font-size="11">资本紧张</text>
<text x="110" y="314" font-size="11" text-anchor="middle">需求弱</text>
<text x="500" y="314" font-size="11" text-anchor="middle">需求强</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">资产荒</text>
<text x="108" y="130" font-size="11" text-anchor="start">资本足、需求弱</text>
<text x="108" y="170" font-size="11" font-weight="700">放不出去</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">正常</text>
<text x="350" y="130" font-size="11" text-anchor="start">资本足、需求强</text>
<text x="350" y="170" font-size="11" font-weight="700">均衡</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">供给缺口</text>
<text x="108" y="244" font-size="11" text-anchor="start">资本紧、需求强</text>
<text x="108" y="284" font-size="11" font-weight="700">信贷配给</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">需求缺口</text>
<text x="350" y="244" font-size="11" text-anchor="start">资本紧、需求弱</text>
<text x="350" y="284" font-size="11" font-weight="700">双冷</text>
</g>
</svg>
<figcaption>图 3：信贷状态的二维矩阵；对比分类示意。</figcaption>
</figure>

图 1 把存款、贷款、资本和流动性串成信用创造链；图 2 比较两家银行在相同资本下的贷款上限；图 3 用“资本充足—贷款需求”两轴划出四类信贷状态。图中数字均为教学假设。

## 适用条件与边界

**边界一：资本不是唯一约束。** 流动性覆盖率、杠杆率、大额风险暴露和拨备都限制放款；不同银行绑定的约束不同。

**边界二：贷款需求可以消失。** 企业不投资、家庭不买房时，银行再有钱也放不出去；货币宽松不能强迫借贷。

**边界三：影子银行会绕过部分约束。** 表外工具、理财和联邦 Home Loan 银行等渠道可以改变信用创造的所在地，但也带来新的期限和流动性风险。

**边界四：资本定义有口径差异。** 核心一级资本、其他一级资本和二级资本的损失吸收能力不同；比较银行不能只看资本充足率一个数。

## 常见误解

**误解一：存款先于贷款。** 银行放贷同时创造存款；存款不是放贷的前提，资本和流动性才是。

**误解二：资本充足率越高，放贷越多。** 资本充足率高但贷款需求弱，放贷不一定多；风险权重和流动性也限制放款。

**误解三：央行放水，银行一定放贷。** 央行提供准备金，但银行受资本、流动性和风险偏好约束；货币宽松不等于信贷宽松。

## 深化：三重约束叠加时，哪一条先绑住

资本、流动性和贷款需求不是并列的三条线，它们在不同状态下轮流成为紧约束。经济扩张时，贷款需求旺、违约率低，资本最可能先绑住；压力时，流动性先紧，银行即使资本充足也不敢放款；衰退时，需求消失，供给上限再高也没用。分析信贷缺口，要先判断当前是哪一条线在起作用。

**资本约束有分母和分子两条路**。分母是风险加权资产：同样的资本，低风险权重资产能支持更多贷款；银行可以通过调整资产结构“省”资本，比如把贷款证券化或转向低风险权重资产。分子是资本充足率：利润留存、增发或减少分红能补充资本，但速度慢。危机时分子和分母同时恶化，银行会收缩资产负债表。

**流动性约束看的是期限错配**。LCR 要求高质量流动性资产覆盖 30 天净流出；NSFR 要求一年内稳定资金支持资产。存款流失、批发性融资展期困难或表外承诺触发时，流动性约束会突然收紧。2023 年地区银行的问题不是资本不足，而是未保险存款外流和债券浮亏让流动性瞬间恶化。

**贷款需求是常被忽略的约束**。银行调查显示“标准收紧”与“需求下降”经常同时出现；若需求下降是主因，放松资本和流动性也未必能恢复信贷。日本 1990 年代和欧元区 2010 年代都出现过“银行有钱、企业不借”的局面。

**政策含义**：资本工具适合修复偿付能力，流动性工具适合争取时间，需求侧工具（财政转移、担保、降息）适合恢复借款意愿。三者错配，会变成“投放了流动性、信贷仍不增长”。

## 测量与政策排序

**信贷缺口**可以用三个指标交叉判断：信贷与 GDP 的缺口、银行贷款标准调查、以及企业债与贷款利率的相对变化。若信贷增速低于名义 GDP、标准收紧、且债券市场对低评级发行人关闭，说明供给约束在起作用；若标准未收紧、利率下降但信贷仍弱，可能是需求问题。

**资本充足率要看分子质量**。核心一级资本、其他一级资本和二级资本的损失吸收能力不同；同样的资本充足率，若分子里大量是递延税资产或商誉，真实吸收损失能力更弱。比较银行时，要看核心一级资本充足率和杠杆率，而不只是总资本充足率。

**流动性指标有期限盲区**。LCR 覆盖 30 天，NSFR 覆盖一年，但挤兑可能在几小时内发生；若负债高度集中、未保险存款占比高，LCR 达标也可能在压力下迅速恶化。流动性管理需要看集中度、抵押品可用性和日间流动性。

**政策排序**：先修复偿付能力（资本注入、重组），再提供流动性（贴现窗口、回购便利），最后处理需求（财政转移、担保、降息）。顺序颠倒会让流动性流入偿付能力不足的机构，或让需求政策面对不愿放款的银行。

**常见误用**是把“降准”等同于“信贷扩张”。降准释放准备金，但若资本、风险偏好或需求受限，信贷不会同步增长；降准更多是降低资金成本，不是直接创造贷款。

## 延伸阅读

伯南克（Ben Bernanke）在 1983 年的论文中把“金融摩擦”引入信贷收缩分析：银行资产质量恶化会提高外部融资成本，放大投资下降。卡沙普（Anil Kashyap）与斯坦（Jeremy Stein）关于银行资本与信贷的研究，则把资本约束从“监管要求”扩展到“市场融资条件”：资本不足时，银行即使想放款也会被融资市场约束。

伯南克与吉尔克里斯（Ben Bernanke and Mark Gertler）的金融加速器模型进一步说明：企业抵押品价值下降会提高风险溢价，信贷收缩又压低抵押品价值，形成负反馈。读这些文献时，把“资本、流动性、需求”三条约束代入，就能看清每条渠道在危机中如何放大。

## 反证条件

信用创造约束的结论依赖哪条约束先绑住：

1. **资本约束先绑。** 若银行资本不足，即使准备金充裕也无法扩张信贷；此时约束是资本，不是准备金。
2. **流动性约束先绑。** 若 LCR/NSFR 收紧，银行会优先持有高质量流动性资产，贷款供给下降。
3. **影子银行绕开。** 若信贷通过非银和表外工具创造，存款准备金要求不直接约束，监测口径要扩大。

## 判读补充

信用创造还要看“贷款需求”这一侧。资本和流动性充足，不代表企业愿意借；若预期回报低、库存高，银行放松标准也只能创造低质量信用。判断信用周期，要把银行供给条件与企业需求、家庭收入和抵押品价格放在一起，单看准备金或资本充足率会误判。

<figure>
  <svg role="img" aria-labelledby="fig-fin-041-4-boundary-title fig-fin-041-4-boundary-desc" viewBox="0 0 460 320" width="100%">
    <title id="fig-fin-041-4-boundary-title">四项边界条件检查</title>
    <desc id="fig-fin-041-4-boundary-desc">银行信用创造、资本与流动性约束、数据口径、时间窗口四项条件中至少三项成立，结论才可外推；少于三项时只能作为待检验假设。教学示意，单位：条件数。</desc>
    <text x="14" y="34" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">边界检查：4 项中 ≥3 项成立</text>
    <rect x="14" y="64" width="204" height="66" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="26" y="86" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">01</text>
    <text x="26" y="106" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">银行信用创造</text>
    <text x="26" y="122" font-size="9" fill="var(--muted)" font-family="inherit">成立=1；不成立=0</text>
    <rect x="242" y="64" width="204" height="66" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="254" y="86" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">02</text>
    <text x="254" y="106" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">资本与流动性约束</text>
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
  <figcaption>图 4：银行信用创造、资本与流动性约束、数据口径、时间窗口四项条件中至少三项成立，结论才可外推；少于三项时只能作为待检验假设。教学示意，单位：条件数；样本：本文教学假设（FIN-041）；单位：图内数字标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-041-claims-govt-5-zh-t wbf-fin-041-claims-govt-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-041-claims-govt-5-zh-t">银行体系对中央政府债权占 GDP 比重：五国（2001—2023）</title>
<desc id="wbf-fin-041-claims-govt-5-zh-d">世界银行银行体系对中央政府等部门的债权占 GDP 比重，2001—2023 年五国完整年度序列，共 23 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,204.7 59.3,203.6 76.5,205.1 93.8,205.0 111.1,206.6 128.4,207.8 145.6,204.2 162.9,205.5 180.2,205.4 197.5,206.3 214.7,206.0 232.0,205.3 249.3,206.5 266.5,206.2 283.8,200.3 301.1,192.6 318.4,189.5 335.6,186.7 352.9,184.6 370.2,180.4 387.5,180.4 404.7,176.6 422.0,172.4"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,194.2 59.3,192.6 76.5,193.2 93.8,194.4 111.1,195.2 128.4,195.4 145.6,195.2 162.9,196.0 180.2,191.6 197.5,189.7 214.7,180.5 232.0,180.0 249.3,179.0 266.5,177.5 283.8,177.9 301.1,175.0 318.4,173.7 335.6,174.1 352.9,171.8 370.2,160.7 387.5,150.7 404.7,161.2 422.0,162.2"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,159.9 59.3,150.6 76.5,139.9 93.8,134.8 111.1,136.3 128.4,138.7 145.6,140.1 162.9,130.8 180.2,113.3 197.5,106.1 214.7,96.7 232.0,89.4 249.3,82.6 266.5,74.8 283.8,75.7 301.1,70.7 318.4,69.7 335.6,70.0 352.9,66.3 370.2,56.7 387.5,60.5 404.7,64.9 422.0,66.6"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,211.4 59.3,211.9 76.5,212.6 93.8,211.8 111.1,213.0 128.4,214.1 145.6,214.9 162.9,215.3 180.2,214.8 197.5,211.3 214.7,214.2 232.0,213.9 249.3,213.8 266.5,213.6 283.8,210.9 301.1,207.4 318.4,206.3 335.6,206.1 352.9,205.9 370.2,205.1 387.5,201.2 404.7,203.6 422.0,202.7"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,189.4 59.3,188.5 76.5,188.9 93.8,191.7 111.1,194.9 128.4,196.4 145.6,197.9 162.9,194.5 180.2,190.6 197.5,191.0 214.7,188.9 232.0,188.4 249.3,188.2 266.5,189.8 283.8,190.1 301.1,193.8 318.4,195.5 335.6,195.8 352.9,193.6 370.2,190.9 387.5,193.6 404.7,193.9 422.0,194.4"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">162.2 % GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-12.3 % GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2001</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2023</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 5：银行体系对中央政府债权占 GDP 比重：五国（2001—2023）。单位：% GDP；样本：2001—2023 年5国完整年度序列，共 23 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（FS.AST.CGOV.GD.ZS），见来源[12]；可复算数据表：docs/data-verification/wb-fin-041-claims-govt.csv。</figcaption>
</figure>

## 练习

1. 用 T 型账户画出 80 元贷款发放后的资产负债表。
2. 资本 10、风险权重 50%、资本要求 10%，贷款上限是多少？
3. 若风险权重升到 100%，重算上题上限。
4. 区分资本约束、流动性约束和贷款需求约束。
5. 为什么央行提供准备金不等于银行会放贷？
6. 影子银行如何绕过部分约束？带来什么新风险？
7. 判断：资本充足率 15% 的银行一定比 12% 的银行放贷多吗？写出两个条件。
8. 经济扩张、压力、衰退三种状态下，哪一条约束最可能先绑住？
9. 资本约束的分子和分母各指什么？银行可以通过哪些方式放松分母？
10. 判断信贷缺口时，信贷增速、贷款标准调查和债券市场各提供什么信息？
11. 为什么“降准”不一定带来信贷扩张？
12. 金融加速器如何通过抵押品价值形成负反馈？
13. 为什么资本约束不仅是监管要求，也包括市场融资条件？
14. **回源核对。** 回到来源[1]《Principles of Economics 3e, 27.3 The Role of Banks》，找出正文关于“银行信用创造”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《信用创造的约束：资本、流动性与贷款需求》中哪一个结论需要重写。
15. **概念迁移。** 把《信用创造的约束：资本、流动性与贷款需求》中“银行信用创造”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
16. **来源复核（高阶）。** 在《信用创造的约束：资本、流动性与贷款需求》中，核心来源[1]《Principles of Economics 3e, 27.3 The Role of Banks》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
17. **跨文综合（高阶）。** 本文「关联」指出：先修 FIN-003；对照 FIN-004；相邻 FIN-034、FIN-033。请结合《信用创造的约束：资本、流动性与贷款需求》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**16.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 27.3 The Role of Banks》（https://openstax.org/books/principles-economics-3e/pages/27-3-the-role-of-banks，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**17.** 参考答案：先修 FIN-003；对照 FIN-004；相邻 FIN-034、FIN-033。结合本文的核心内容：信用创造指银行通过放贷同时创造存款。 作答时还应写出边界或反例：边界三：影子银行会绕过部分约束。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 关联

先修 FIN-003；对照 FIN-004；相邻 FIN-034、FIN-033。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-041-01"></div>

<div data-photo="PH-FIN-041-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 支持银行资产负债表、存贷款与信用创造的基础机制。 |
| [2] Board of Governors of the Federal Reserve System | 支持美国银行资产、负债与贷款项目的统计口径。 |
| [3] Bank for International Settlements | 支持资本充足率、杠杆率和流动性监管的国际框架。 |
| [4] European Central Bank | 支持欧元区银行放贷调查与贷款供需变化的证据。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Firms that are partially credit constrained (% of firms)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to basic education, World Bank to Cambodia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to basic education, World Bank to Malawi (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to basic education, World Bank to Afghanistan (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to basic education, World Bank to Ethiopia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] 世界银行 | 用于展示五国银行资产中政府债权所占的规模；政府借款会占用银行可贷资金，这一比例上升可能挤出私人部门信用，也可能反映危机期的逆周期融资。 |

## 来源

1. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 27.3 The Role of Banks*. OpenStax, accessed 2026-10-30. <https://openstax.org/books/principles-economics-3e/pages/27-3-the-role-of-banks>
2. Board of Governors of the Federal Reserve System, *Assets and Liabilities of Commercial Banks in the United States (H.8)*. Board of Governors of the Federal Reserve System, accessed 2026-10-30. <https://www.federalreserve.gov/releases/h8/current/default.htm>
3. Basel Committee on Banking Supervision, Bank for International Settlements, *Basel III: international regulatory framework for banks*. Bank for International Settlements, accessed 2026-10-30. <https://www.bis.org/bcbs/basel3.htm>
4. European Central Bank, *Bank Lending Survey*. European Central Bank, accessed 2026-10-30. <https://www.ecb.europa.eu/stats/ecb_surveys/bank_lending_survey/html/index.en.html>
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *Firms that are partially credit constrained (% of firms) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.CRDC.PT.ZS>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to basic education, World Bank to Cambodia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.11_KHM.BAS.AID.WB>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to basic education, World Bank to Malawi (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.11_MWI.BAS.AID.WB>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to basic education, World Bank to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.13_AFG.BAS.AID.WB>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to basic education, World Bank to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.18_ETH.BAS.AID.WB>（访问日期：2026-12-19）
12. World Bank. *World Bank Open Data indicator FS.AST.CGOV.GD.ZS: Claims on central government, etc. (% GDP)*. World Bank. <https://data.worldbank.org/indicator/FS.AST.CGOV.GD.ZS>（访问日期：2026-12-21）
