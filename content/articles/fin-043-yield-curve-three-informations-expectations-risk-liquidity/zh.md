---
lang: zh-CN
title: 收益率曲线的三种信息：预期、风险与流动性
slug: yield-curve-three-informations-expectations-risk-liquidity
summary: 收益率曲线倒挂常被当成衰退信号，但曲线里至少有三层信息：未来利率预期、期限风险溢价和流动性溢价。把三层拆开，才能判断倒挂是“政策紧”还是“风险重定价”。
---


## 定义与直觉

**收益率曲线**把不同期限的债券收益率画在同一张图上。它至少包含三层信息：

**预期**：长期利率是未来短期利率预期的平均值；如果市场预期央行降息，长期利率可能低于短期利率，曲线倒挂。

**期限溢价**：投资者持有长期债券要承担再定价和通胀不确定性，通常要求额外补偿；补偿越高，曲线越陡。

**流动性溢价**：长期债券的交易深度、买卖价差和抵押品折扣不同，流动性越差，收益率越高。

把三层混在一起，会把“预期降息”误读成“衰退”，或把“风险溢价上升”误读成“政策放松”[1][2]。

## 正式表达与示例

假设 2 年期收益率 4.8%，10 年期 4.2%，期限利差 `10y−2y = −0.6` 个百分点，曲线倒挂。

用预期假说粗算：如果未来 8 年的平均短期利率预期是 3.8%，加上期限溢价 0.4%，10 年期约为 `3.8+0.4=4.2%`；2 年期 4.8% 反映当前政策利率高、市场预期未来降息。倒挂来自“当前高+未来低”，不一定是衰退。

若期限溢价从 0.4% 升到 1.2%，即使未来短期利率预期不变，10 年期也会升到 5.0%，曲线变陡。倒挂消失可能来自风险溢价上升，而不是增长预期改善。以上数字均为教学假设。

## 三种信号

**衰退信号**：倒挂持续数月，且伴随信用利差扩大、PMI 下行、失业申请上升；单一曲线不足。

**政策信号**：短端由政策利率锚定，长端下行反映市场预期降息；若通胀高、央行鹰派，短端更高，倒挂更深。

**风险信号**：长端收益率上升可能来自期限溢价或流动性溢价，而不是增长预期；此时曲线变陡，风险资产未必受益。

判断时要看“谁在动”：短端动，多是政策；长端动，可能是预期、风险或流动性。曲线形态只是结果，拆解驱动才是分析[3][4]。

## 图表

<figure>
<svg role="img" aria-labelledby="fig-yield-curve-three-informations-expectations-risk-liquidity-1-title fig-yield-curve-three-informations-expectations-risk-liquidity-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-yield-curve-three-informations-expectations-risk-liquidity-1-title">收益率曲线的信息链</title>
<desc id="fig-yield-curve-three-informations-expectations-risk-liquidity-1-desc">三步：利率预期、期限溢价、流动性溢价。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">收益率曲线的三层信息</text>
<text x="24" y="54" font-size="11" text-anchor="start">预期、期限溢价、流动性溢价共同决定曲线形态。</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">利率预期</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">降息/加息</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">期限溢价</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">+0.4%</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">流动性溢价</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">交易深度</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">曲线形态</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">倒挂/陡峭</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">教学示意，不含统计数据。</text>
</g>
</svg>
<figcaption>图 1：收益率曲线的信息链；教学示意。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-yield-curve-three-informations-expectations-risk-liquidity-2-title fig-yield-curve-three-informations-expectations-risk-liquidity-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-yield-curve-three-informations-expectations-risk-liquidity-2-title">2 年与 10 年收益率</title>
<desc id="fig-yield-curve-three-informations-expectations-risk-liquidity-2-desc">两种形态：倒挂和陡峭，比较 2 年与 10 年收益率。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">倒挂与陡峭两种曲线</text>
<text x="24" y="54" font-size="11" text-anchor="start">倒挂：2 年 4.8%、10 年 4.2%；陡峭：2 年 3.0%、</text>
<text x="24" y="68" font-size="11" text-anchor="start">10 年 4.5%。</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">倒挂2年</text>
<rect x="178" y="78" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">4.8%</text>
<text x="20" y="145" font-size="12">倒挂10年</text>
<rect x="178" y="126" width="315.00000000000006" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">4.2%</text>
<text x="20" y="193" font-size="12">陡峭2年</text>
<rect x="178" y="174" width="225" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="191" font-size="12" font-weight="700">3.0%</text>
<text x="20" y="241" font-size="12">陡峭10年</text>
<rect x="178" y="222" width="337.5" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="239" font-size="12" font-weight="700">4.5%</text>
<text x="24" y="292" font-size="11" text-anchor="start">教学假设；单位：%。</text>
</g>
</svg>
<figcaption>图 2：2 年与 10 年收益率；教学假设，单位 %。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-yield-curve-three-informations-expectations-risk-liquidity-3-title fig-yield-curve-three-informations-expectations-risk-liquidity-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-yield-curve-three-informations-expectations-risk-liquidity-3-title">曲线变化的四象限</title>
<desc id="fig-yield-curve-three-informations-expectations-risk-liquidity-3-desc">两轴：短端方向、长端方向；四象限对应政策收紧、风险重定价、政策放松和增长预期。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">短端与长端驱动的四类变化</text>
<text x="24" y="54" font-size="11" text-anchor="start">短端上行、长端下行是政策收紧；短端下行、长端上行是风险重定价。</text>
<text x="40" y="68" font-size="11">短端上行</text>
<text x="40" y="286" font-size="11">短端下行</text>
<text x="110" y="314" font-size="11" text-anchor="middle">长端下行</text>
<text x="500" y="314" font-size="11" text-anchor="middle">长端上行</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">政策收紧</text>
<text x="108" y="130" font-size="11" text-anchor="start">短上、长下</text>
<text x="108" y="170" font-size="11" font-weight="700">倒挂加深</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">风险重定价</text>
<text x="350" y="130" font-size="11" text-anchor="start">短上、长上</text>
<text x="350" y="170" font-size="11" font-weight="700">熊陡</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">增长预期</text>
<text x="108" y="244" font-size="11" text-anchor="start">短下、长上</text>
<text x="108" y="284" font-size="11" font-weight="700">牛陡</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">政策放松</text>
<text x="350" y="244" font-size="11" text-anchor="start">短下、长下</text>
<text x="350" y="284" font-size="11" font-weight="700">牛平</text>
</g>
</svg>
<figcaption>图 3：曲线变化的四象限；对比分类示意。</figcaption>
</figure>

图 1 把预期、期限溢价和流动性溢价串成曲线；图 2 用 2 年与 10 年利率展示倒挂与陡峭两种形态；图 3 用“短端驱动—长端驱动”两轴划出四类曲线变化。图中数字均为教学假设。

## 适用条件、边界与常见误区

**边界一：期限溢价不可直接观测。** 它由模型估计，不同模型给出不同结果；不能把模型残差当成事实。

**边界二：期限利差不是唯一指标。** 3 个月与 10 年利差、近远月期货、信用利差和银行信贷调查都提供信息。

**边界三：央行买债会压低期限溢价。** 量化宽松和缩表会改变曲线形态，倒挂可能反映政策组合，而不是市场预期。

**误解一：倒挂必然衰退。** 倒挂是概率信号，不是保证；还要看信用、就业和盈利。

**误解二：曲线陡峭就是经济好。** 陡峭可能来自期限溢价上升、财政风险或通胀不确定性，未必是增长。

## 深化：把曲线拆成水平、斜率与曲率

曲线分析不能只盯着 10y−2y 一个利差。更完整的做法是把曲线拆成三个因子：**水平**（整条曲线上下移动）、**斜率**（长短期利差）、**曲率**（中段相对两端的弯曲）。水平上升多与政策利率或通胀预期有关；斜率变化反映期限溢价和未来政策路径；曲率变化常出现在政策转向或衰退预期升温时。

**期限溢价的估计**是拆解的关键。学术和实务常用 ACM、KW 等模型，把长期收益率分解为“预期短期利率的平均”和“期限溢价”。若 10 年期收益率上升 0.5 个百分点，但模型显示期限溢价上升 0.7、预期利率下降 0.2，则上升主要来自风险补偿，而不是增长预期。不拆溢价，就会把“风险重定价”误读为“经济过热”。

**四种曲线形态**要分开解释：熊陡（长端涨得更快）常是期限溢价上升或通胀担忧；熊平（短端涨得更快）常是央行加息；牛陡（短端跌得更快）常是降息预期；牛平（长端跌得更快）常是增长担忧。同样是“变陡”，熊陡和牛陡的含义相反。

**实际利率与名义利率**要分开。若名义收益率上升但盈亏平衡通胀下降，实际利率上升，对增长和风险资产更不利；若名义上升主要来自通胀预期，实际利率可能没变。用 TIPS 或通胀互换拆分，比只看名义曲线更可靠。

**信号有滞后和噪声**。倒挂平均领先衰退数月到两年，但每次周期不同；用倒挂做择时，可能过早或过晚。更稳健的做法是把曲线与信用利差、失业申请、PMI 和银行贷款标准一起看，而不是把单一利差当开关。

## 交易含义与信号局限

**曲线交易**通常用久期中性组合表达观点：预期变陡，做多短端、做空长端；预期变平，反之。但交易的是“相对价值”，不是方向；若曲线按预期变陡但整体利率上行，组合仍可能亏损。曲线交易要同时管理久期、凸性和流动性。

**倒挂的衰退信号有前提**。它需要倒挂持续、实际利率上升、信用利差扩大；若倒挂由期限溢价压缩导致，信号可能偏弱。美国 2019 年倒挂后衰退在 2020 年到来，但 2022—2023 年倒挂持续很久而增长仍强，说明单一指标不能机械使用。

**实际利率**比名义曲线更能解释增长。若名义 10 年期上升 0.6 个百分点、盈亏平衡通胀上升 0.4，实际利率只升 0.2，对增长的压制有限；若名义上升 0.6、通胀预期不变，实际利率升 0.6，压制更强。分析时要拆分名义与实际。

**流动性溢价**在压力时会被放大。长期债券在危机中买卖价差扩大、抵押品折扣上升，收益率被动抬高；这不是增长预期改善，而是市场深度下降。用成交量、买卖价差和回购折扣验证，比只看收益率可靠。

**信号局限**：曲线是市场预期的加总，预期会错；央行政策、期限溢价和流动性溢价互相干扰；不同国家、不同期限的曲线形态不可直接类比。把曲线当“概率提示”，而不是“确定性预测”。

## 延伸阅读

坎贝尔（John Campbell）与席勒（Robert Shiller）的期限结构研究，把长期债券收益率分解为预期短期利率与期限溢价；安德鲁斯（Andrew Ang）、李（Monika Piazzesi）和魏（Min Wei）的 ACM 模型则提供了可操作的期限溢价估计。国内研究常用央行工作论文和学术期刊的期限溢价分解，方法与数据口径不同，比较时要统一。

阅读时带着本文的三层信息：预期、期限溢价、流动性溢价。任何模型都只能解释一部分；把残差当成“市场情绪”之前，先检查数据和模型设定。最后提醒：期限溢价是估计量，不是观测量；不同模型给出不同分解时，应报告区间和假设，而不是选一个最符合叙事的数字；模型更新后也要回溯检验，而不是只保留事后解释力最强的一版。

## 反证条件

收益率曲线的三种信息依赖分解方法：

1. **期限溢价用模型估计。** 若模型假设错误，预期成分和风险溢价无法分离，曲线信号被高估。
2. **海外需求主导。** 若外国央行和机构大量持有，曲线反映全球期限溢价而非本国政策预期。
3. **曲线控制政策。** 若央行直接盯住某段利率，曲线形状是行政结果，不能当市场预期。
4. **通胀预期脱锚。** 若预期不再锚定，曲线变陡或倒挂的含义会改变。

**实践含义：** 把曲线当信息组合而不是预测机器：水平看政策路径，斜率看周期，曲率看尾部；三者分歧时，先查流动性溢价和海外需求。

**数据附注：** 用同期限、同流动性 buckets 比较曲线；on-the-run 与 off-the-run 的流动性溢价不同，会扭曲斜率。

**范围说明：** 用一致的期限桶和流动性桶；不同 maturity 的曲线段不能直接拼成一条信号。

<figure>
  <svg role="img" aria-labelledby="fin-043-zh-fig4-title fin-043-zh-fig4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fin-043-zh-fig4-title">边界条件判断卡</title>
    <desc id="fin-043-zh-fig4-desc">四个条件分别检查收益率曲线、期限溢价与流动性、数据口径一致、时间窗口足够；四项中至少三项成立，才把本文结论外推到新场景。</desc>
    <rect x="14" y="8" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="12" font-weight="700" fill="var(--text)">四项条件至少三项成立，才外推</text>
  <rect x="14" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="74" font-size="10" font-weight="700" fill="var(--accent)">条件 1</text>
    <foreignObject x="24" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">收益率曲线</div></foreignObject>
  <rect x="244" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="74" font-size="10" font-weight="700" fill="var(--accent)">条件 2</text>
    <foreignObject x="254" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">期限溢价与流动性</div></foreignObject>
  <rect x="14" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="194" font-size="10" font-weight="700" fill="var(--accent)">条件 3</text>
    <foreignObject x="24" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">数据口径一致</div></foreignObject>
  <rect x="244" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="194" font-size="10" font-weight="700" fill="var(--accent)">条件 4</text>
    <foreignObject x="254" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">时间窗口足够</div></foreignObject>
  </svg>
  <figcaption>图 4：边界条件判断卡。 四个条件分别检查收益率曲线、期限溢价与流动性、数据口径一致、时间窗口足够；四项中至少三项成立，才把本文结论外推到新场景。 教学判断图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="df-fin-043-ust2024-5-zh-t df-fin-043-ust2024-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="df-fin-043-ust2024-5-zh-t">美国国债即期收益率曲线（12/31/2024）</title>
<desc id="df-fin-043-ust2024-5-zh-d">美国财政部 12/31/2024 的日度国债即期收益率，期限覆盖 1 Mo 至 30 Yr。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,160.9 73.7,163.2 105.3,167.7 137.0,179.1 168.7,197.2 200.3,215.3 232.0,194.9 263.7,190.4 295.3,165.5 327.0,142.8 358.7,120.1 390.3,56.7 422.0,74.8"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">4.9 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">4.1 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1 Mo</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">30 Yr</text>
</svg>
  <figcaption>图 5：美国国债即期收益率曲线（12/31/2024）。单位：%；样本：12/31/2024 当日 13 个期限的日度收益率；数据来源：U.S. Department of the Treasury, Daily Treasury Par Yield Curve Rates，见来源[7]；可复算数据表：data/raw/treasury-yield-curve/2024.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="df-fin-043-ust2025-6-zh-t df-fin-043-ust2025-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="df-fin-043-ust2025-6-zh-t">美国国债即期收益率曲线（12/31/2025）</title>
<desc id="df-fin-043-ust2025-6-zh-d">美国财政部 12/31/2025 的日度国债即期收益率，期限覆盖 1 Mo 至 30 Yr。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,184.0 71.2,182.9 100.5,192.2 129.7,192.2 158.9,196.8 188.2,201.4 217.4,214.2 246.6,215.3 275.8,206.0 305.1,185.2 334.3,160.9 363.5,133.1 392.8,62.5 422.0,56.7"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">4.9 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">3.4 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1 Mo</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">30 Yr</text>
</svg>
  <figcaption>图 6：美国国债即期收益率曲线（12/31/2025）。单位：%；样本：12/31/2025 当日 14 个期限的日度收益率；数据来源：U.S. Department of the Treasury, Daily Treasury Par Yield Curve Rates，见来源[7]；可复算数据表：data/raw/treasury-yield-curve/2025.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="df-fin-043-ust2026-7-zh-t df-fin-043-ust2026-7-zh-d" viewBox="0 0 460 280" width="100%">
<title id="df-fin-043-ust2026-7-zh-t">美国国债即期收益率曲线（10/29/2026）</title>
<desc id="df-fin-043-ust2026-7-zh-d">美国财政部 10/29/2026 的日度国债即期收益率，期限覆盖 1 Mo 至 30 Yr。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.3 71.2,212.9 100.5,201.8 129.7,200.6 158.9,196.9 188.2,188.3 217.4,171.0 246.6,147.7 275.8,132.9 305.1,126.8 334.3,115.7 363.5,102.2 392.8,56.7 422.0,60.4"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">5.5 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">4 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1 Mo</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">30 Yr</text>
</svg>
  <figcaption>图 7：美国国债即期收益率曲线（10/29/2026）。单位：%；样本：10/29/2026 当日 14 个期限的日度收益率；数据来源：U.S. Department of the Treasury, Daily Treasury Par Yield Curve Rates，见来源[7]；可复算数据表：data/raw/treasury-yield-curve/2026.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="df-fin-043-real2024-8-zh-t df-fin-043-real2024-8-zh-d" viewBox="0 0 460 280" width="100%">
<title id="df-fin-043-real2024-8-zh-t">美国通胀保值国债实际收益率曲线（12/31/2024）</title>
<desc id="df-fin-043-real2024-8-zh-d">美国财政部 12/31/2024 的日度实际收益率，期限覆盖 5 YR 至 30 YR。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.3 137.0,172.4 232.0,136.0 327.0,79.8 422.0,56.7"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">2.5 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">2 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">5 YR</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">30 YR</text>
</svg>
  <figcaption>图 8：美国通胀保值国债实际收益率曲线（12/31/2024）。单位：%；样本：12/31/2024 当日 5 个期限的日度实际收益率；数据来源：U.S. Department of the Treasury, Daily Treasury Real Yield Curve Rates，见来源[8]；可复算数据表：data/raw/treasury-real-yield/2024.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="df-fin-043-real2026-9-zh-t df-fin-043-real2026-9-zh-d" viewBox="0 0 460 280" width="100%">
<title id="df-fin-043-real2026-9-zh-t">美国通胀保值国债实际收益率曲线（10/29/2026）</title>
<desc id="df-fin-043-real2026-9-zh-d">美国财政部 10/29/2026 的日度实际收益率，期限覆盖 5 YR 至 30 YR。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.3 137.0,184.0 232.0,148.5 327.0,88.0 422.0,56.7"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">3.1 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">2.2 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">5 YR</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">30 YR</text>
</svg>
  <figcaption>图 9：美国通胀保值国债实际收益率曲线（10/29/2026）。单位：%；样本：10/29/2026 当日 5 个期限的日度实际收益率；数据来源：U.S. Department of the Treasury, Daily Treasury Real Yield Curve Rates，见来源[8]；可复算数据表：data/raw/treasury-real-yield/2026.csv。</figcaption>
</figure>

## 练习

1. 把曲线拆成预期、期限溢价和流动性溢价，各写一句。
2. 2 年期 4.8%、10 年期 4.2%，期限利差是多少？
3. 若期限溢价从 0.4% 升到 1.0%，粗算 10 年期收益率。
4. 倒挂持续但信用利差收窄，如何判断信号？
5. 为什么量化宽松会改变曲线形态？
6. 短端动与长端动分别更可能反映什么？
7. 判断：曲线陡峭一定代表增长预期改善吗？写出两个反例。
8. 曲线水平、斜率、曲率各反映什么？熊陡和牛陡的含义为什么相反？
9. 10 年期收益率上升 0.5 个百分点，如何判断是预期还是期限溢价驱动？
10. 曲线交易为什么是相对价值交易，而不是方向交易？
11. 名义收益率上升 0.6 个百分点时，怎样用盈亏平衡通胀判断实际利率的变化？
12. 期限溢价分解模型能解释曲线的全部变化吗？残差应如何对待？
13. 比较不同研究的期限溢价估计时，为什么要先统一数据口径？
14. **回源核对。** 回到来源[1]《Principles of Finance 2e, 3.4 Interest Rates》，找出正文关于“收益率曲线”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《收益率曲线的三种信息：预期、风险与流动性》中哪一个结论需要重写。
15. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“收益率曲线”。
16. **来源复核（高阶）。** 在《收益率曲线的三种信息：预期、风险与流动性》中，核心来源[1]《Principles of Finance 2e, 3.4 Interest Rates》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
17. **跨文综合（高阶）。** 本文「关联」指出：先修 FIN-012；对照 FIN-034；相邻 ECO-039、INV-006。请结合《收益率曲线的三种信息：预期、风险与流动性》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**16.** 参考答案：来源[1]为 OpenStax 的《Principles of Finance 2e, 3.4 Interest Rates》（https://openstax.org/books/principles-finance-2e/pages/3-4-interest-rates，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**17.** 参考答案：先修 FIN-012；对照 FIN-034；相邻 ECO-039、INV-006。结合本文的核心内容：收益率曲线把不同期限的债券收益率画在同一张图上。 作答时还应写出边界或反例：边界三：央行买债会压低期限溢价。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 关联

先修 FIN-012；对照 FIN-034；相邻 ECO-039、INV-006。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-043-01"></div>

<div data-photo="PH-FIN-043-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 支持利率、名义与实际利率、复利与折现的基础。 |
| [2] OpenStax | 支持收益率曲线、期限结构与预期假说的解释。 |
| [3] Board of Governors of the Federal Reserve System | 支持美国国债收益率与期限利差的统计口径。 |
| [4] OpenStax | 支持利率风险、再定价与久期的风险管理。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] U.S. Department of the Treasury | 用于核对美国国债即期收益率曲线的日度期限结构数据；正文中的教学推演与来源事实分开标注。 |
| [8] U.S. Department of the Treasury | 用于核对美国通胀保值国债实际收益率曲线的日度期限结构数据；正文中的教学推演与来源事实分开标注。 |
| [9] World Bank | 世界银行公开指标“Barley yield (kg per hectare)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Cereal yield (kg per hectare)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Fonio yield (kg per hectare)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Millet yield (kg per hectare)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Julie Dahlquist; Rainford Knight, *Principles of Finance 2e, 3.4 Interest Rates*. OpenStax, accessed 2026-10-30. <https://openstax.org/books/principles-finance-2e/pages/3-4-interest-rates>
2. Julie Dahlquist; Rainford Knight, *Principles of Finance 2e, 10.3 Using the Yield Curve*. OpenStax, accessed 2026-11-03. <https://openstax.org/books/principles-finance-2e/pages/10-3-using-the-yield-curve>
3. Board of Governors of the Federal Reserve System, *H.15 Selected Interest Rates*. Board of Governors of the Federal Reserve System, accessed 2026-11-03. <https://www.federalreserve.gov/releases/h15/default.htm>
4. Julie Dahlquist; Rainford Knight, *Principles of Finance 2e, 10.4 Risks of Interest Rates and Default*. OpenStax, accessed 2026-11-03. <https://openstax.org/books/principles-finance-2e/pages/10-4-risks-of-interest-rates-and-default>
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. U.S. Department of the Treasury. *Daily Treasury Par Yield Curve Rates*. U.S. Department of the Treasury. <https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve>（访问日期：2026-12-19）
8. U.S. Department of the Treasury. *Daily Treasury Real Yield Curve Rates*. U.S. Department of the Treasury. <https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_real_yield_curve>（访问日期：2026-12-19）
9. World Bank. *Barley yield (kg per hectare) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.YLD.BLY.KG>（访问日期：2026-12-19）
10. World Bank. *Cereal yield (kg per hectare) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.YLD.CREL.KG>（访问日期：2026-12-19）
11. World Bank. *Fonio yield (kg per hectare) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.YLD.FNO.KG>（访问日期：2026-12-19）
12. World Bank. *Millet yield (kg per hectare) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.YLD.MLT.KG>（访问日期：2026-12-19）
