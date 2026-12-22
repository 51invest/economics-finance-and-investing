---
lang: zh-CN
title: 离岸美元融资：互换、掉期与展期风险
slug: offshore-dollar-funding-swap-lines-rollover-risk
summary: >-
  离岸机构需要美元，但拿不到美国存款保险和贴现窗口；它们靠外汇掉期、离岸存款和央行互换获取美元。美元一紧，掉期基点扩大、展期变难，离岸美元体系就把压力传回在岸。
---


## 定义与直觉

**离岸美元**指在美国境外流通、以美元计价的存款和债权。它不由美联储直接创造，而是通过商业银行、外汇掉期和离岸分行派生。

离岸机构获取美元有三条渠道：**外汇掉期**（用本币换美元，约定未来换回）、**离岸美元存款**（非美银行吸收美元存款）、**央行美元互换**（美联储向其他央行提供美元，再由央行转贷给本地银行）。

离岸美元体系的关键脆弱点是**期限错配**：负债短、资产长，靠不断展期维持。美元融资一紧，展期成本上升，机构被迫卖资产，压力传回在岸市场[1][2]。

## 正式表达与示例

假设一家欧洲银行用欧元换 1 亿美元，期限 3 个月，掉期点数换算成年化成本。若即期换汇成本加掉期点数为 0.3%，年化约 0.3%；若美元紧张，掉期点数扩大，年化成本升到 1.2%，比在岸美元利率高 0.9 个百分点。

这 0.9 个百分点就是**掉期基点（swap basis）**：离岸美元比在岸美元贵。若银行资产收益率只有 1.0%，融资成本 1.2%，每 1 亿美元一年亏 20 万美元；它只能减少放贷或卖资产。

若央行互换额度可用，银行可以用本币向央行换美元，成本接近政策利率，掉期基点被压回。互换额度是危机工具，不是日常融资来源。以上数字均为教学假设。

## 三个风险

**风险一：展期风险。** 3 个月掉期到期，若美元市场关闭，机构无法滚动融资，只能抛售资产。

**风险二：汇率与抵押品风险。** 本币贬值会让掉期对手方要求更多抵押品，融资成本进一步上升。

**风险三：传染。** 离岸美元基金、非美银行和新兴市场借款人互相持有敞口，一家去杠杆会引发连锁卖盘。

央行互换、常备回购和监管流动性要求可以缓解，但不能消除期限错配；离岸美元体系仍是全球金融的薄弱环节[3][4]。

## 图表

<figure>
<svg role="img" aria-labelledby="fig-offshore-dollar-funding-swap-lines-rollover-risk-1-title fig-offshore-dollar-funding-swap-lines-rollover-risk-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-offshore-dollar-funding-swap-lines-rollover-risk-1-title">离岸美元的融资链</title>
<desc id="fig-offshore-dollar-funding-swap-lines-rollover-risk-1-desc">三条渠道：外汇掉期、离岸存款、央行互换。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">离岸美元的三条渠道</text>
<text x="24" y="54" font-size="11" text-anchor="start">掉期、离岸存款、央行互换三条渠道汇入离岸美元。</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">外汇掉期</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">本币换美元</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">离岸存款</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">非美银行</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">央行互换</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">危机工具</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">离岸美元</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">投放</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">教学示意，不含统计数据。</text>
</g>
</svg>
<figcaption>图 1：离岸美元的融资链；教学示意。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-offshore-dollar-funding-swap-lines-rollover-risk-2-title fig-offshore-dollar-funding-swap-lines-rollover-risk-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-offshore-dollar-funding-swap-lines-rollover-risk-2-title">掉期基点的变化</title>
<desc id="fig-offshore-dollar-funding-swap-lines-rollover-risk-2-desc">两个时期对比掉期基点。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">正常与紧张时期的掉期基点</text>
<text x="24" y="54" font-size="11" text-anchor="start">正常 0.1 个百分点；紧张 0.9 个百分点。</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">正常</text>
<rect x="178" y="78" width="36" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">0.1</text>
<text x="20" y="145" font-size="12">紧张</text>
<rect x="178" y="126" width="324" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">0.9</text>
<text x="24" y="292" font-size="11" text-anchor="start">教学假设；单位：百分点。</text>
</g>
</svg>
<figcaption>图 2：掉期基点的变化；教学假设。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-offshore-dollar-funding-swap-lines-rollover-risk-3-title fig-offshore-dollar-funding-swap-lines-rollover-risk-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-offshore-dollar-funding-swap-lines-rollover-risk-3-title">离岸融资的二维矩阵</title>
<desc id="fig-offshore-dollar-funding-swap-lines-rollover-risk-3-desc">两轴：美元供给、展期需求；四象限对应宽松、紧张、危机和需求疲弱。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">美元供给与展期需求的四类状态</text>
<text x="24" y="54" font-size="11" text-anchor="start">供给足、展期需求高最稳；供给紧、需求高是危机。</text>
<text x="40" y="68" font-size="11">供给充足</text>
<text x="40" y="286" font-size="11">供给紧张</text>
<text x="110" y="314" font-size="11" text-anchor="middle">展期需求低</text>
<text x="500" y="314" font-size="11" text-anchor="middle">展期需求高</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">宽松</text>
<text x="108" y="130" font-size="11" text-anchor="start">供给足、需求低</text>
<text x="108" y="170" font-size="11" font-weight="700">成本低</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">紧张</text>
<text x="350" y="130" font-size="11" text-anchor="start">供给足、需求高</text>
<text x="350" y="170" font-size="11" font-weight="700">基点扩大</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">危机</text>
<text x="108" y="244" font-size="11" text-anchor="start">供给紧、需求高</text>
<text x="108" y="284" font-size="11" font-weight="700">展期失败</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">需求疲弱</text>
<text x="350" y="244" font-size="11" text-anchor="start">供给紧、需求低</text>
<text x="350" y="284" font-size="11" font-weight="700">观望</text>
</g>
</svg>
<figcaption>图 3：离岸融资的二维矩阵；对比分类示意。</figcaption>
</figure>

图 1 把离岸美元的三条融资渠道串成一条链；图 2 比较正常与紧张时期的掉期基点；图 3 用“美元供给—展期需求”两轴划出四类离岸融资状态。图中数字均为教学假设。

## 适用条件、边界与常见误区

**边界一：离岸美元不是“假美元”。** 它是商业银行负债，受发行银行和所在国监管约束；不是美联储直接负债。

**边界二：互换额度有政治和额度限制。** 并非所有央行都能获得美联储互换；额度、抵押品和期限都有限。

**边界三：离岸市场也服务贸易和投资。** 离岸美元不是只有投机；贸易结算、跨境贷款和债券发行都依赖它。

**误解一：美元是全球储备货币，融资永远便宜。** 危机时离岸美元溢价可以很高；储备货币地位不等于无限流动性。

**误解二：央行互换能解决所有问题。** 互换提供流动性，但不解决偿付能力和抵押品折价；银行仍需资本和期限管理。

## 深化：交叉货币基差与展期阶梯

**离岸美元融资的定价核心是交叉货币基差**。一个欧洲银行要在纽约支付美元，可以直接去美元货币市场借，也可以借欧元再换成美元。后者隐含的美元成本等于欧元利率加上换汇成本；当直接美元融资紧张时，交叉货币基差走阔，借欧元换美元变得更贵。这个基差不是抽象指标，它直接进入银行的负债成本。

**三条融资渠道**要分开看。第一是美元商业票据和回购，期限短、对市场情绪敏感；第二是外汇互换市场，灵活但受对手方额度和抵押品限制；第三是央行互换便利，成本低但只有合格机构能用。压力时，前两条渠道先收紧，第三条成为兜底，但兜底有污名和额度限制。

**展期阶梯**是评估风险的基本工具。把未来 30 天、90 天、一年内到期的美元负债按日排列，标出每天需要滚动的金额、利率和对手方集中度。若某几天到期金额超过流动资产，或对手方集中在少数机构，展期风险就高。2008 年和 2020 年 3 月都出现过“资产没问题、负债滚不动”的局面。

**互换便利的作用有边界**。央行互换能缓解离岸美元短缺，但不能解决偿付能力问题；它把流动性风险从银行转移到央行资产负债表，同时可能让机构推迟去杠杆。使用便利的机构也可能被市场标记为“需要帮助”，形成污名。

**监测指标**包括：美元 Libor/SOFR 与隔夜指数互换的利差、交叉货币基差、商业票据 Outstanding 的期限结构、外汇互换成交量、以及银行 CDS 与股价。单一指标会误判，组合看才能区分“技术性紧张”和“信用危机”。

**政策含义**：提高美元融资的期限和对手方分散度，减少对短期批发性融资的依赖；在压力时先使用外汇互换和回购，再考虑央行便利；监管上要关注货币基金和外资行的美元负债，因为它们是离岸美元链条的放大器。

**常见误用**：把互换便利当成“无限美元”，忽略额度、合格抵押品和污名；把交叉货币基差走阔只当成套利机会，忽略它反映的融资压力；把离岸美元短缺当成美国国内问题，忽略全球美元体系的联动。

**最后**，离岸美元融资的风险不是“有没有美元”，而是“在需要的时候能不能以可承受的成本滚动手里的美元负债”。看资产负债表、展期阶梯和对手方集中度，比看单一利率更可靠。

## 压力情景：三档美元融资冲击

**轻度冲击**：美元利率上升 50 个基点，交叉货币基差走阔 20 个基点。银行仍能滚动负债，但成本上升；此时应延长部分负债期限，锁定成本，不必动用互换便利。

**中度冲击**：商业票据市场对部分发行人关闭，回购折扣上升 10 个百分点。银行需要在 30 天内找到替代融资，或出售流动资产；若流动资产不足，向央行或互换便利求助。此时要区分“流动性问题”和“偿付能力问题”，后者不能靠融资解决。

**重度冲击**：多家机构同时停止展期，交叉货币基差走阔 100 个基点以上，外汇互换市场出现对手方拒付。银行只能依赖央行便利和抵押品；若抵押品不足，可能被迫火售资产。此时政策重点是防止传染，而不是单家机构的利润。

**触发指标**：美元 Libor/SOFR 利差、交叉货币基差、商业票据期限缩短、回购折扣、对手方 CDS。四项同时恶化，说明不是技术性紧张。

**准备清单**：滚动到期表、抵押品清单、对手方限额、备用融资额度、压力测试和恢复计划。平时做好，压力时才有选择；临时找钱，成本最高。

## 要点回顾

- 离岸美元融资的边际成本看交叉货币基差，不看单一美元利率。
- 三条渠道（货币市场、外汇互换、央行便利）在压力时依次收紧，便利有额度和污名。
- 展期阶梯按日列出到期金额、利率和对手方集中度，是评估滚续风险的基本工具。
- 互换便利解决流动性，不解决偿付能力；使用便利可能被市场标记。
- 监测要组合看利差、基差、CP 期限、回购折扣和对手方 CDS，单一指标会误判。

## 反证条件

离岸美元融资的结论依赖互换和基差：

1. **央行互换扩容。** 若互换额度充足且可快速使用，展期风险下降，利率冲击被缓冲。
2. **基差收窄。** 若交叉货币基差回归正常，对冲成本下降，借款人的美元融资压力减轻。
3. **自然美元资产。** 若借款人有美元收入或资产，货币错配小于表面负债。
4. **非银中介替代。** 若影子银行提供美元融资，风险从银行转移到监管较少的部门。
5. **全球美元荒。** 若危机中美元同时紧缺，互换和储备不足以覆盖所有借款人。

**实践含义：** 离岸美元风险要看互换可用性、基差和借款人自然美元资产；只看外债总额，会高估或低估展期压力。

**数据附注：** 合并表内外美元负债，并按剩余期限分档；只看母公司的外币债券，会漏掉 SPV 和回购。

**范围说明：** 分开银行、非银和企业借款人；三者的美元融资渠道和挤兑速度不同，合并会掩盖风险。还要区分存量负债和承诺额度，后者在压力期会被 drawing。

**最后：** 已提取负债和承诺额度要分开；压力期未提取的授信会被动用。

<figure>
  <svg role="img" aria-labelledby="fin-048-zh-fig4-title fin-048-zh-fig4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fin-048-zh-fig4-title">边界条件判断卡</title>
    <desc id="fin-048-zh-fig4-desc">四个条件分别检查离岸美元、外汇掉期与互换、数据口径一致、时间窗口足够；四项中至少三项成立，才把本文结论外推到新场景。</desc>
    <rect x="14" y="8" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="12" font-weight="700" fill="var(--text)">四项条件至少三项成立，才外推</text>
  <rect x="14" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="74" font-size="10" font-weight="700" fill="var(--accent)">条件 1</text>
    <foreignObject x="24" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">离岸美元</div></foreignObject>
  <rect x="244" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="74" font-size="10" font-weight="700" fill="var(--accent)">条件 2</text>
    <foreignObject x="254" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">外汇掉期与互换</div></foreignObject>
  <rect x="14" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="194" font-size="10" font-weight="700" fill="var(--accent)">条件 3</text>
    <foreignObject x="24" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">数据口径一致</div></foreignObject>
  <rect x="244" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="194" font-size="10" font-weight="700" fill="var(--accent)">条件 4</text>
    <foreignObject x="254" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">时间窗口足够</div></foreignObject>
  </svg>
  <figcaption>图 4：边界条件判断卡。 四个条件分别检查离岸美元、外汇掉期与互换、数据口径一致、时间窗口足够；四项中至少三项成立，才把本文结论外推到新场景。 教学判断图。</figcaption>
</figure>

## 练习

1. 列出离岸美元的三条融资渠道。
2. 掉期年化成本从 0.3% 升到 1.2%，掉期基点扩大多少？
3. 资产收益 1.0%、融资 1.2%，每亿美元一年亏多少？
4. 为什么展期风险在美元紧张时更大？
5. 央行互换如何压低掉期基点？
6. 本币贬值如何影响掉期抵押品？
7. 判断：美元是储备货币，离岸融资就永远便宜吗？说明理由。
8. 交叉货币基差走阔说明什么？它如何进入银行负债成本？
9. 为什么央行互换便利不能解决偿付能力问题？
10. 中度冲击下，如何区分流动性问题与偿付能力问题？
11. 哪些指标同时恶化说明美元融资不是技术性紧张？
12. 为什么说离岸美元融资的边际成本是交叉货币基差，而不是美元利率？
13. 展期阶梯应至少列出哪三类信息？
14. **证据分级。** 从《离岸美元融资：互换、掉期与展期风险》中分别找出一个事实陈述、一个教学推演和一个反事实，说明三类判断各自需要什么证据才能成立。
15. **反事实演算。** 从《离岸美元融资：互换、掉期与展期风险》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
16. **来源复核（高阶）。** 在《离岸美元融资：互换、掉期与展期风险》中，核心来源[1]《External Sector Report 2025: External Positions and Policies》（International Monetary Fund）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
17. **跨文综合（高阶）。** 本文「关联」指出：先修 FIN-013；对照 FIN-034；相邻 ECO-053、FIN-036。请结合《离岸美元融资：互换、掉期与展期风险》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**16.** 参考答案：来源[1]为 International Monetary Fund 的《External Sector Report 2025: External Positions and Policies》（https://www.imf.org/-/media/files/publications/esr/2025/english/ch1.pdf，访问日期 2026-11-24），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**17.** 参考答案：先修 FIN-013；对照 FIN-034；相邻 ECO-053、FIN-036。结合本文的核心内容：离岸美元指在美国境外流通、以美元计价的存款和债权。 作答时还应写出边界或反例：边界一：离岸美元不是“假美元”。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 关联

先修 FIN-013；对照 FIN-034；相邻 ECO-053、FIN-036。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-048-01"></div>

<div data-photo="PH-FIN-048-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] International Monetary Fund | 支持全球外部头寸、经常账户与跨境资本流动。 |
| [2] Bank for International Settlements | 支持私人信贷与全球融资结构的变化。 |
| [3] Board of Governors of the Federal Reserve System | 支持美联储准备金、资产负债表与美元流动性。 |
| [4] European Central Bank | 支持欧元体系报表与跨境美元融资对照。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Multilateral debt service (TDS, current US$)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Rail lines (total route-km)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Poverty headcount ratio at national poverty lines (% of population)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“1103000:CLOTHING AND FOOTWEAR”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“110500:FURNISHING, HOUSEHOLD EQUIPMENT AND ROUTINE MAINTENANCE OF THE HOUSE”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. International Monetary Fund, *External Sector Report 2025: External Positions and Policies*. International Monetary Fund, accessed 2026-11-24. <https://www.imf.org/-/media/files/publications/esr/2025/english/ch1.pdf>
2. Bank for International Settlements, *The global drivers of private credit (BIS Quarterly Review, March 2025)*. Bank for International Settlements, accessed 2026-11-05. <https://www.bis.org/publ/qtrpdf/r_qt2503b.htm>
3. Board of Governors of the Federal Reserve System, *H.4.1 Factors Affecting Reserve Balances*. Board of Governors of the Federal Reserve System, accessed 2026-10-30. <https://www.federalreserve.gov/releases/h41/current/default.htm>
4. European Central Bank, *Eurosystem balance sheet*. European Central Bank, accessed 2026-10-30. <https://www.ecb.europa.eu/pub/annual/balance/html/index.en.html>
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *Multilateral debt service (TDS, current US$) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/DT.TDS.MLAT.CD>（访问日期：2026-12-19）
8. World Bank. *Rail lines (total route-km) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IS.RRS.TOTL.KM>（访问日期：2026-12-19）
9. World Bank. *Poverty headcount ratio at national poverty lines (% of population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SI.POV.NAHC>（访问日期：2026-12-19）
10. World Bank. *1103000:CLOTHING AND FOOTWEAR — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1103000>（访问日期：2026-12-19）
11. World Bank. *110500:FURNISHING, HOUSEHOLD EQUIPMENT AND ROUTINE MAINTENANCE OF THE HOUSE — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110500>（访问日期：2026-12-19）
