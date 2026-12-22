---
lang: zh-CN
title: 批发融资挤兑：LCR、NSFR 与火售
slug: wholesale-funding-run-lcr-nsfr-fire-sale
summary: >-
  批发融资不是存款，但比存款更敏感：回购、同业存单、商业票据和债券在压力下可以瞬间不续作。LCR 管 30 天生存，NSFR
  管一年结构；两个指标都合格，也可能因抵押品折价和集中度发生挤兑。
---


## 定义与直觉

**批发融资（wholesale funding）**指银行从同业、货币基金、保险、企业和机构投资者获得的非存款负债：回购、同业存单、商业票据、债券和证券化。它通常有抵押、期限短、集中度高。

**挤兑**是债权人同时要求赎回或不续作。存款挤兑受网点、提款限额和保险约束，速度相对慢；批发融资挤兑可以在几小时内发生：对手方不接回购、存单不续、商业票据无人买。

**LCR** = 高质量流动性资产 / 30 天净流出，确保银行在压力下撑 30 天；**NSFR** = 可用稳定资金 / 所需稳定资金，确保一年内结构稳定。两个指标都合格，不代表没有挤兑风险[1][2]。

## 正式表达与示例

假设银行有 1,000 亿元批发融资，其中 300 亿元 7 天内到期；高质量流动性资产 200 亿元，30 天净流出 250 亿元，LCR = 80%，低于 100% 要求。

若 300 亿元全部不续作，银行必须卖资产。若资产折价 5%，损失 15 亿元；若折价 15%，损失 45 亿元，可能侵蚀资本。火售会压低价格，触发其他银行抵押品减值，形成负反馈。

NSFR 若为 95%，说明稳定资金不足；即使 LCR 达标，长期结构也脆弱。银行可以通过缩短资产、增加长期债务或持有更多 HQLA 改善，但会降低收益率。以上数字均为教学假设。

## 三个放大机制

**机制一：抵押品折价。** 回购融资以债券为抵押；债券价格下跌，折扣率上升，银行需要补抵押品或提前还款。

**机制二：集中度。** 少数对手方提供大部分融资，一家退出就会造成缺口；货币基金、证券借贷和主权基金尤其敏感。

**机制三：会计与评级。** 评级下调触发合同条款、抵押品要求和投资者赎回；会计公允价值下降会提前暴露损失。

监管可以要求 LCR/NSFR、限制集中度、提供常备回购，但不能消除火售；银行自身要管理期限和抵押品缓冲[3][4]。

## 图表

<figure>
<svg role="img" aria-labelledby="fig-wholesale-funding-run-lcr-nsfr-fire-sale-1-title fig-wholesale-funding-run-lcr-nsfr-fire-sale-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-wholesale-funding-run-lcr-nsfr-fire-sale-1-title">从到期到火售</title>
<desc id="fig-wholesale-funding-run-lcr-nsfr-fire-sale-1-desc">四步：批发融资、到期不续、HQLA 消耗、火售。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">批发融资挤兑链</text>
<text x="24" y="54" font-size="11" text-anchor="start">批发融资、到期、HQLA、火售四步。</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">批发融资</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">1000 亿</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">7 天到期</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">300 亿</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">HQLA</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">200 亿</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">火售</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">折价</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">教学示意，不含统计数据。</text>
</g>
</svg>
<figcaption>图 1：从到期到火售；教学示意。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-wholesale-funding-run-lcr-nsfr-fire-sale-2-title fig-wholesale-funding-run-lcr-nsfr-fire-sale-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-wholesale-funding-run-lcr-nsfr-fire-sale-2-title">折价与损失</title>
<desc id="fig-wholesale-funding-run-lcr-nsfr-fire-sale-2-desc">两种折价对应的资本损失。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">不同折价下的资本损失</text>
<text x="24" y="54" font-size="11" text-anchor="start">折价 5% 损失 15 亿元；折价 15% 损失 45 亿元。</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">折价5%</text>
<rect x="178" y="78" width="120" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">15</text>
<text x="20" y="145" font-size="12">折价15%</text>
<rect x="178" y="126" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">45</text>
<text x="24" y="292" font-size="11" text-anchor="start">教学假设；单位：亿元。</text>
</g>
</svg>
<figcaption>图 2：折价与损失；教学假设。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-wholesale-funding-run-lcr-nsfr-fire-sale-3-title fig-wholesale-funding-run-lcr-nsfr-fire-sale-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-wholesale-funding-run-lcr-nsfr-fire-sale-3-title">流动性监管的二维矩阵</title>
<desc id="fig-wholesale-funding-run-lcr-nsfr-fire-sale-3-desc">两轴：LCR 高低、NSFR 高低；四象限对应稳健、短期压力、结构压力和双重压力。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">LCR 与 NSFR 的四类状态</text>
<text x="24" y="54" font-size="11" text-anchor="start">两者都高最稳；LCR 低、NSFR 高是短期挤兑；两者都低最危险。</text>
<text x="40" y="68" font-size="11">LCR 高</text>
<text x="40" y="286" font-size="11">LCR 低</text>
<text x="110" y="314" font-size="11" text-anchor="middle">NSFR 低</text>
<text x="500" y="314" font-size="11" text-anchor="middle">NSFR 高</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">结构压力</text>
<text x="108" y="130" font-size="11" text-anchor="start">LCR 高、NSFR 低</text>
<text x="108" y="170" font-size="11" font-weight="700">长期脆弱</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">稳健</text>
<text x="350" y="130" font-size="11" text-anchor="start">两者都高</text>
<text x="350" y="170" font-size="11" font-weight="700">缓冲足</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">短期压力</text>
<text x="108" y="244" font-size="11" text-anchor="start">LCR 低、NSFR 高</text>
<text x="108" y="284" font-size="11" font-weight="700">30 天缺口</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">双重压力</text>
<text x="350" y="244" font-size="11" text-anchor="start">两者都低</text>
<text x="350" y="284" font-size="11" font-weight="700">最危险</text>
</g>
</svg>
<figcaption>图 3：流动性监管的二维矩阵；对比分类示意。</figcaption>
</figure>

图 1 把批发融资、到期、HQLA 和火售串成一条链；图 2 比较不同折价下的资本损失；图 3 用“LCR—NSFR”两轴划出四类流动性状态。图中数字均为教学假设。

## 适用条件、边界与常见误区

**边界一：LCR 是压力假设，不是预测。** 净流出假设基于监管场景，真实挤兑可能更快、更集中。

**边界二：HQLA 也有折扣。** 国债在压力下也可能折价，央行贴现窗口的抵押品折扣会扩大。

**边界三：存款保险改变速度。** 有保险的存款挤兑慢，无保险的批发融资快；但保险额度有限，超过部分仍会跑。

**误解一：LCR 达标就不会挤兑。** 达标只说明 30 天压力测试通过；集中度、抵押品和信心仍可能触发挤兑。

**误解二：批发融资比存款稳定。** 批发融资期限短、对手方专业，压力下反而更快撤离。

## 深化：挤兑时间线与火售螺旋

**批发性融资挤兑的时间线**通常比存款挤兑更快。存款有保险、有营业时间、有提取限额；批发性融资是机构对机构，几小时内就能停止展期。第一步是评级下调或传闻，第二步是对手方要求更高折扣或缩短期限，第三步是回购不展期、商业票据卖不出去，第四步是银行被迫卖资产。

**LCR 的 30 天假设**在真实挤兑中可能过于乐观。LCR 假设部分存款会流出、部分批发性融资会滚续；若对手方集中、未保险存款占比高，实际流出可能远超假设。LCR 是底线，不是压力预测。

**NSFR 约束一年期稳定资金**，能防止过度依赖短期融资，但不能防止资产端在压力时被折价出售。稳定资金覆盖率达标，仍可能因为资产流动性差而出现火售。

**火售螺旋**的机制是：被迫卖出资产→价格下跌→抵押品价值下降→追加保证金→更多卖出。2008 年结构性投资工具和 2020 年 3 月国债市场都出现过。火售的破坏力取决于资产的市场深度、杠杆和持有者集中度。

**自救工具的顺序**：先私部门融资（增发、卖资产），再央行流动性（贴现窗口、回购），最后处置机制（接管、 bail-in）。顺序颠倒会鼓励道德风险；顺序太慢会让挤兑扩散。

**2023 年地区银行案例**说明：资本充足但久期错配、未保险存款集中，仍可能在几天内倒闭。解决方案不是只看 LCR，而是看未保险存款比例、债券浮亏、批发性融资依赖和可抵押资产。

**监测指标**：批发性融资占比、加权平均期限、对手方集中度、未保险存款比例、LCR/NSFR 缓冲、资产抵押品折扣、CDS 与股价。指标要组合看，单看一个会漏掉“期限错配+集中度”的组合风险。

**最后**，批发性融资不是“坏”，它降低了资金成本、提高了市场深度；风险在于期限太短、对手方太集中、资产太不流动。监管和银行管理要针对这三个维度，而不是简单禁止批发性融资。

## 压力情景：从折价到接管

**情景一，折扣上升**：回购对手方把折扣从 2% 提高到 10%，银行需要补充抵押品或减少回购。若可抵押资产不足，银行只能卖资产或转向央行。此时 LCR 可能仍达标，但实际流动性已经收紧。

**情景二，批发性融资不展期**：商业票据到期无法滚动，银行必须在几天内找到替代资金。若同业市场也紧张，利率会飙升；银行可能动用备用信贷额度，但额度可能同时被 draw。

**情景三，存款外流叠加**：未保险存款在社交媒体时代几小时内就能转走；银行同时面临批发性融资和存款流失，火售压力最大。2023 年硅谷银行就是这一情景。

**政策顺序**：先由央行提供流动性（贴现窗口、回购），再由存款保险稳定存款，最后处理资本和处置。若先谈“救助股东”，会激化道德风险和政治阻力；若拖延流动性，会扩散为系统事件。

**恢复计划**要提前写明：哪些资产可以卖、哪些负债可以延、哪些业务可以剥离、何时启动处置。压力时临时决定，通常错过窗口。

## 要点回顾

- 批发性融资挤兑按“评级/传闻→折扣上升→停止展期→火售”的顺序发展，速度以小时计。
- LCR 的 30 天假设可能过于乐观，尤其当未保险存款和对手方集中度都高时。
- NSFR 管一年期稳定资金，不能防止资产端折价出售；达标不等于不会火售。
- 火售螺旋由“卖资产→价格跌→抵押品跌→追加保证金→更多卖出”构成，破坏力取决于市场深度和杠杆。
- 政策顺序：私人融资→央行流动性→处置；顺序颠倒会鼓励道德风险或扩散挤兑。
- 监测要同时看批发性融资占比、期限、集中度、未保险存款、LCR/NSFR 缓冲和抵押品折扣。
- 恢复计划要写明处置触发点、可卖资产清单和资金缺口分担顺序。
- 压力测试应覆盖“折扣上升+存款外流+同业市场关闭”同时发生的组合情景。

## 融资挤兑判读清单

判断批发融资挤兑，不要只看 LCR 和 NSFR 的达标数字，按六项拆：

1. **负债的期限和抵押品是什么？** 隔夜回购、30 天存单和一年期债券的滚动风险不同；抵押品折扣和估值频率决定挤兑速度。
2. **对手方集中度有多高？** 少数货币基金、交易商或海外机构撤出，就足以让再融资断裂；分散度比总额更重要。
3. **LCR 的流出假设是否保守？** 压力情景假设可能低估同时撤出的相关性；要看成份、折扣和变现时间。
4. **NSFR 是否掩盖了结构错配？** 一年期稳定资金比例合格，不代表隔夜负债在压力下能续。
5. **火售螺旋的传导有多快？** 资产折价—追加保证金—被迫卖出—进一步折价的循环，会在几天内放大损失。
6. **央行和接管顺序是否清楚？** 贴现窗口、BTFP 类工具、存款保险和处置框架决定谁先承担损失。

融资挤兑是“速度”问题，不是“资本充足率”问题；流动性指标合格也可能在几小时内失去再融资。

## 反证条件

批发融资挤兑的结论依赖流动性资产的质量：

1. **LCR 缓冲在压力期贬值。** 若高质量资产在压力中折价或变现困难，LCR 高估流动性。
2. **对手方是保险存款。** 若负债主要来自受保存款，挤兑速度慢于批发融资。
3. **央行工具足够宽。** 若贴现窗口和紧急工具覆盖所有合格抵押品，火售螺旋会被截断。

<figure>
  <svg role="img" aria-labelledby="fin-050-zh-fig4-title fin-050-zh-fig4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fin-050-zh-fig4-title">边界条件判断卡</title>
    <desc id="fin-050-zh-fig4-desc">四个条件分别检查批发融资、流动性监管、数据口径一致、时间窗口足够；四项中至少三项成立，才把本文结论外推到新场景。</desc>
    <rect x="14" y="8" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="12" font-weight="700" fill="var(--text)">四项条件至少三项成立，才外推</text>
  <rect x="14" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="74" font-size="10" font-weight="700" fill="var(--accent)">条件 1</text>
    <foreignObject x="24" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">批发融资</div></foreignObject>
  <rect x="244" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="74" font-size="10" font-weight="700" fill="var(--accent)">条件 2</text>
    <foreignObject x="254" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">流动性监管</div></foreignObject>
  <rect x="14" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="194" font-size="10" font-weight="700" fill="var(--accent)">条件 3</text>
    <foreignObject x="24" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">数据口径一致</div></foreignObject>
  <rect x="244" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="194" font-size="10" font-weight="700" fill="var(--accent)">条件 4</text>
    <foreignObject x="254" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">时间窗口足够</div></foreignObject>
  </svg>
  <figcaption>图 4：边界条件判断卡。 四个条件分别检查批发融资、流动性监管、数据口径一致、时间窗口足够；四项中至少三项成立，才把本文结论外推到新场景。 教学判断图。</figcaption>
</figure>

## 练习

1. 区分存款挤兑与批发融资挤兑。
2. 批发融资 1,000 亿元、7 天到期 300 亿元，短期压力多大？
3. HQLA 200 亿元、净流出 250 亿元，LCR 多少？
4. 资产折价 5% 与 15%，损失各多少？
5. NSFR 95% 说明什么？
6. 抵押品折价如何放大火售？
7. 判断：LCR 达标就不会发生挤兑吗？说明理由。
8. 批发性融资挤兑通常按什么顺序发展？为什么比存款挤兑更快？
9. LCR 达标为什么仍可能发生火售？
10. 回购折扣上升时，为什么 LCR 可能仍达标但流动性已收紧？
11. 存款外流与批发性融资同时发生，为什么火售压力最大？
12. 批发性融资挤兑的四个阶段是什么？
13. 为什么 NSFR 达标仍不能排除火售？
14. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“批发融资”。
15. **误解纠正。** 从本文“边界与误读”部分挑出一条关于“批发融资”的常见误读，用一个反例或数量级估算说明它为什么不成立。
16. **来源复核（高阶）。** 在《批发融资挤兑：LCR、NSFR 与火售》中，核心来源[1]《Basel III: international regulatory framework for banks》（Bank for International Settlements）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
17. **跨文综合（高阶）。** 本文「关联」指出：先修 FIN-034；对照 FIN-036；相邻 FIN-048、ECO-051。请结合《批发融资挤兑：LCR、NSFR 与火售》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**16.** 参考答案：来源[1]为 Bank for International Settlements 的《Basel III: international regulatory framework for banks》（https://www.bis.org/bcbs/basel3.htm，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**17.** 参考答案：先修 FIN-034；对照 FIN-036；相邻 FIN-048、ECO-051。结合本文的核心内容：批发融资（wholesale funding）指银行从同业、货币基金、保险、企业和机构投资者获得的非存款负债：回购、同业存单、商业票据、债券和证券化。 作答时还应写出边界或反例：边界一：LCR 是压力假设，不是预测。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 关联

先修 FIN-034；对照 FIN-036；相邻 FIN-048、ECO-051。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-050-01"></div>

<div data-photo="PH-FIN-050-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Bank for International Settlements | 支持巴塞尔 III 资本、杠杆与流动性框架。 |
| [2] Bank for International Settlements | 支持 LCR 的 30 天净流出与高质量流动性资产口径。 |
| [3] Board of Governors of the Federal Reserve System | 支持美联储准备金与资产负债表演变。 |
| [4] European Central Bank | 支持欧元体系报表与银行融资结构对照。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Firms exporting directly at least 10% of sales (% of firms)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Value lost due to electrical outages (% of sales for affected firms)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“1105000:FURNISHINGS, HOUSEHOLD EQUIPMENT AND ROUTINE HOUSEHOLD MAINTENANCE”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“110700:TRANSPORT”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Basel Committee on Banking Supervision, Bank for International Settlements, *Basel III: international regulatory framework for banks*. Bank for International Settlements, accessed 2026-10-30. <https://www.bis.org/bcbs/basel3.htm>
2. Basel Committee on Banking Supervision, Bank for International Settlements, *Basel III: The Liquidity Coverage Ratio and liquidity risk monitoring tools*. Bank for International Settlements, accessed 2026-10-30. <https://www.bis.org/publ/bcbs238.htm>
3. Board of Governors of the Federal Reserve System, *H.4.1 Factors Affecting Reserve Balances*. Board of Governors of the Federal Reserve System, accessed 2026-10-30. <https://www.federalreserve.gov/releases/h41/current/default.htm>
4. European Central Bank, *Eurosystem balance sheet*. European Central Bank, accessed 2026-10-30. <https://www.ecb.europa.eu/pub/annual/balance/html/index.en.html>
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *Firms exporting directly at least 10% of sales (% of firms) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.EXS.ZS>（访问日期：2026-12-19）
8. World Bank. *Value lost due to electrical outages (% of sales for affected firms) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.OUTG.ZS>（访问日期：2026-12-19）
9. World Bank. *1105000:FURNISHINGS, HOUSEHOLD EQUIPMENT AND ROUTINE HOUSEHOLD MAINTENANCE — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1105000>（访问日期：2026-12-19）
10. World Bank. *110700:TRANSPORT — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110700>（访问日期：2026-12-19）
