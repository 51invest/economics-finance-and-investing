---
lang: zh-CN
title: 因子拥挤：当同一套 Alpha 变成集体风险
slug: factor-crowding-alpha-collective-risk-deleveraging
summary: 因子拥挤不是“很多人用同一个因子”，而是“很多人用同一种交易表达同一个因子”。当杠杆、空头和流动性同向时，一次赎回或去杠杆会让因子收益瞬间反转。
---


## 定义与直觉

**因子**是能解释一组股票共同收益的特征：价值、规模、动量、盈利、投资。**因子拥挤（factor crowding）**指大量资金用相似的方式表达同一个因子，导致持仓集中、交易同向、流动性变薄。

因子暴露是“组合对因子的敏感度”，拥挤是“多少人在同一方向、用同样的工具”。一个因子可以很受欢迎但不拥挤；也可以很小众但交易结构脆弱。

拥挤的四个信号：**持仓集中度**上升、**空头兴趣**集中在同一批股票、**因子收益相关性**上升、**换手与杠杆**上升。信号越多，反转风险越大[1][2]。

## 正式表达与示例

假设动量组合买入过去 12 个月涨幅最高的 100 只股票，同时做空跌幅最大的 100 只。若市场有 30% 的量化基金采用类似规则，多头和空头持仓高度重叠。

当利率上升或赎回发生，多头被卖、空头被回补，动量因子收益从 +15% 迅速转为 −10%。若组合使用 2 倍杠杆，亏损放大到 −20%，触发追加保证金和进一步卖出。

拥挤不改变因子的长期溢价，但会改变短期路径和尾部风险；因子估值高、拥挤度高时，预期收益应下调。以上数字均为教学假设。

## 三个管理方法

**方法一：拥挤度监控。** 跟踪持仓集中度、空头兴趣、成交量和因子相关性；设定阈值，超过时降低暴露。

**方法二：分散表达。** 用不同行业、地区和工具表达同一因子，避免所有持仓在同一交易结构上。

**方法三：流动性缓冲。** 保留现金和低相关资产，压力时不必在最低点卖；控制杠杆和赎回条款。

因子投资不是“买了就长期有效”；拥挤、估值和宏观环境会改变短期结果。研究要把因子暴露与交易结构分开看[3][4]。

## 图表

<figure>
<svg role="img" aria-labelledby="fig-factor-crowding-alpha-collective-risk-deleveraging-1-title fig-factor-crowding-alpha-collective-risk-deleveraging-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-factor-crowding-alpha-collective-risk-deleveraging-1-title">从资金流到因子反转</title>
<desc id="fig-factor-crowding-alpha-collective-risk-deleveraging-1-desc">四步：因子、资金流、持仓集中、反转。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">因子拥挤链</text>
<text x="24" y="54" font-size="11" text-anchor="start">因子、资金流、持仓集中、反转四步。</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">因子</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">动量</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">资金流</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">30% 基金</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">持仓集中</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">重叠</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">反转</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">-10%</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">教学示意，不含统计数据。</text>
</g>
</svg>
<figcaption>图 1：从资金流到因子反转；教学示意。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-factor-crowding-alpha-collective-risk-deleveraging-2-title fig-factor-crowding-alpha-collective-risk-deleveraging-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-factor-crowding-alpha-collective-risk-deleveraging-2-title">因子收益的反转</title>
<desc id="fig-factor-crowding-alpha-collective-risk-deleveraging-2-desc">两个时期的因子收益对比。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">正常与拥挤时期的因子收益</text>
<text x="24" y="54" font-size="11" text-anchor="start">正常 +15%；拥挤反转 −10%。</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">正常</text>
<rect x="178" y="78" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">15%</text>
<text x="20" y="145" font-size="12">拥挤</text>
<rect x="178" y="126" width="240" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">-10%</text>
<text x="24" y="292" font-size="11" text-anchor="start">教学假设；单位：%。</text>
</g>
</svg>
<figcaption>图 2：因子收益的反转；教学假设。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-factor-crowding-alpha-collective-risk-deleveraging-3-title fig-factor-crowding-alpha-collective-risk-deleveraging-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-factor-crowding-alpha-collective-risk-deleveraging-3-title">因子状态的二维矩阵</title>
<desc id="fig-factor-crowding-alpha-collective-risk-deleveraging-3-desc">两轴：拥挤度、杠杆；四象限对应安全、过热、承压和危险。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">拥挤度与杠杆的四类因子状态</text>
<text x="24" y="54" font-size="11" text-anchor="start">低拥挤、低杠杆最安全；高拥挤、高杠杆最脆弱。</text>
<text x="40" y="68" font-size="11">拥挤高</text>
<text x="40" y="286" font-size="11">拥挤低</text>
<text x="110" y="314" font-size="11" text-anchor="middle">杠杆低</text>
<text x="500" y="314" font-size="11" text-anchor="middle">杠杆高</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">过热</text>
<text x="108" y="130" font-size="11" text-anchor="start">高拥挤、低杠杆</text>
<text x="108" y="170" font-size="11" font-weight="700">反转风险</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">危险</text>
<text x="350" y="130" font-size="11" text-anchor="start">高拥挤、高杠杆</text>
<text x="350" y="170" font-size="11" font-weight="700">去杠杆</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">安全</text>
<text x="108" y="244" font-size="11" text-anchor="start">低拥挤、低杠杆</text>
<text x="108" y="284" font-size="11" font-weight="700">缓冲</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">承压</text>
<text x="350" y="244" font-size="11" text-anchor="start">低拥挤、高杠杆</text>
<text x="350" y="284" font-size="11" font-weight="700">波动</text>
</g>
</svg>
<figcaption>图 3：因子状态的二维矩阵；对比分类示意。</figcaption>
</figure>

图 1 把因子、资金流、持仓集中和反转串成拥挤链；图 2 比较正常与拥挤时期的因子收益；图 3 用“拥挤度—杠杆”两轴划出四类因子状态。图中数字均为教学假设。

## 适用条件、边界与常见误区

**边界一：拥挤不等于因子失效。** 因子长期溢价可能仍在，但短期回撤和相关性上升；需要区分时间尺度。

**边界二：数据滞后。** 持仓、空头和交易数据披露有延迟，拥挤度指标是事后或部分观察；不能精确择时。

**边界三：因子定义差异。** 不同供应商的价值、动量、质量定义不同，持仓重叠度也不同；比较要统一口径。

**误解一：很多人用因子就一定会崩。** 拥挤是风险条件，不是必然事件；触发需要冲击和去杠杆。

**误解二：分散行业就分散了因子。** 行业分散但因子暴露相同，仍是同一交易；要看因子相关性和持仓重叠。

## 深化：拥挤度、去杠杆与因子风险

**因子拥挤不是“很多人用同一因子”那么简单**。它指大量资金持有相似暴露、用相似杠杆、在相似触发条件下交易；平时提高流动性、压低波动，压力时同时退出，放大回撤。

**拥挤度指标**包括：估值价差（因子组合相对基准的估值）、持仓集中度（基金披露、13F、空头兴趣）、资金流、换手率、因子波动率和相关性。单一指标会误判，组合看才能区分“拥挤”与“热门”。

**去杠杆螺旋**：因子回撤→风险预算触发减仓→卖出→价格下跌→波动上升→更多减仓。杠杆基金、风险平价和 CTA 在相似信号下同时行动，会放大螺旋；流动性差的因子更严重。

**因子择时**要谨慎。拥挤度极端时，反转概率上升，但时点难判断；用估值价差、资金流和波动做条件信号，比预测拐点更稳健。

**风险管理**：限制单因子暴露、分散因子、设置流动性缓冲、压力测试“因子同时回撤+融资收紧”、监控对手方和杠杆。不要把“低相关”当成“低风险”。

**alpha 衰减**与拥挤相关：新因子被发现后，资金流入压低溢价；公开度越高、容量越大，衰减越快。评估策略时要看容量、拥挤和退出成本，而不只是回测收益。

**常见误用**：把因子收益当成稳定 alpha、把低波动当成低风险、把分散当成无上限、忽略融资和流动性。因子是风险源，不是免费午餐。

**最后**，拥挤度是“集体行为”的风险，不是单个基金的风险；监管和基金治理要关注共同暴露和相似杠杆，而不是只看单家机构。

## 拥挤度复核清单

判断因子拥挤，不要只看“这个因子最近很火”，按八项拆：

1. **持仓集中度是否上升？** 同一批股票被多家基金持有，退出时流动性会同时变薄；看前十大持仓重叠和主动份额。
2. **空头兴趣是否集中？** 空头拥挤会在反弹时引发逼空；多空两端都要看。
3. **因子收益相关性是否异常上升？** 不同因子开始同向波动，说明资金在共用同一风险敞口。
4. **换手和杠杆是否上升？** 高换手、回购融资和衍生品叠加会放大去杠杆速度。
5. **估值价差是否极端？** 拥挤因子相对其他因子的估值差扩大，未来收益可能被透支。
6. **流动性和市场深度是否匹配？** 持仓规模相对成交量和做市能力；压力期冲击成本会非线性上升。
7. **去杠杆的触发条件是什么？** 波动率上升、赎回、追加保证金和风险限额会同时触发卖出。
8. **组合是否有对冲和冷却规则？** 因子风险预算、相关性和回撤阈值要预先设定；危机中临时决策容易踩踏。

拥挤不是“人多”本身，而是“同一方向、同一工具、同一退出通道”的集合风险。

拥挤度是动态变量，不是永久标签。同一因子在资金撤出后可能从拥挤变成低估；复核要同时问“多少人还在里面”和“退出通道是否已经疏通”。

**最小行动：** 每月记录前十大持仓重叠、因子收益相关性和回购融资余额；三项同时上升时，启动风险预算复核。

**记录：** 拥挤指标要留历史分位，绝对值上升不等于拥挤，可能是市场整体扩容。

**一句话：** 拥挤看退出通道，不只看人数。

**备注：** 指标绝对值会受市场扩容影响，必须看历史分位。

**标注：** 分位按滚动三年计算，避免长期漂移。

**补充：** 分位表须书面复核并留档。

## 反证条件

因子拥挤的判断依赖定义、杠杆和流动性：

1. **因子定义变化。** 若价值、动量的构造改变，持仓和相关性不可比，拥挤指标失真。
2. **融资条件收紧。** 若主经纪商提高折扣、收缩回购，去杠杆会比持仓数据显示的更快。
3. **相关性跳升。** 若危机中因子相关性同时上升，分散化失效，拥挤变成系统性风险。
4. **空头数据滞后。** 若空头兴趣披露延迟，逼空风险被低估。
5. **申报数据不全。** 若13F只覆盖部分机构，拥挤度被低估。

**实践含义：** 拥挤管理要看持仓重叠、融资条件和退出通道；只盯因子收益相关性，会在去杠杆开始后才发现问题。拥挤不是永久标签，资金撤出后同一因子可能从拥挤变成低估。

**数据附注：** 13F 有滞后且只覆盖部分机构；空头数据频率更低，拥挤指标要标注滞后。

**范围说明：** 所有拥挤指标标注滞后和覆盖；13F、空头兴趣和回购数据的频率不同，不能用同一时点比较。私募和海外持仓不在申报内，实际拥挤度可能更高。

**最后：** 私募和海外持仓不在申报内，实际拥挤度可能高于 13F 显示；要用 prime broker 和基金层面数据补充。

**核对：** 调整 13F 的申报滞后，并补入私募和海外持仓。

**记录：** 并注明时点。

## 判读补充

因子拥挤还要看“谁在提供流动性”。当同一因子被多头和空头同时使用，拥挤度上升会压低预期收益、放大回撤；去杠杆时，相关性会从分散变成同向。判断拥挤，要看持仓集中度、换手、融资成本和因子估值，而不是只看历史夏普比率。

<figure>
  <svg role="img" aria-labelledby="fig-inv-040-4-boundary-title fig-inv-040-4-boundary-desc" viewBox="0 0 460 320" width="100%">
    <title id="fig-inv-040-4-boundary-title">四项边界条件检查</title>
    <desc id="fig-inv-040-4-boundary-desc">因子投资、拥挤与去杠杆、数据口径、时间窗口四项条件中至少三项成立，结论才可外推；少于三项时只能作为待检验假设。教学示意，单位：条件数。</desc>
    <text x="14" y="34" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">边界检查：4 项中 ≥3 项成立</text>
    <rect x="14" y="64" width="204" height="66" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="26" y="86" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">01</text>
    <text x="26" y="106" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">因子投资</text>
    <text x="26" y="122" font-size="9" fill="var(--muted)" font-family="inherit">成立=1；不成立=0</text>
    <rect x="242" y="64" width="204" height="66" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="254" y="86" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">02</text>
    <text x="254" y="106" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">拥挤与去杠杆</text>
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
  <figcaption>图 4：因子投资、拥挤与去杠杆、数据口径、时间窗口四项条件中至少三项成立，结论才可外推；少于三项时只能作为待检验假设。教学示意，单位：条件数；样本：本文教学假设（INV-040）；单位：图内数字标注。</figcaption>
</figure>

## 练习

1. 区分因子暴露与交易拥挤。
2. 动量组合 +15% 翻转到 −10%，2 倍杠杆亏损多少？
3. 列出四个拥挤信号。
4. 拥挤会改变因子的长期溢价吗？
5. 如何用分散表达降低拥挤风险？
6. 数据滞后为什么限制拥挤择时？
7. 判断：行业分散就等于因子分散吗？说明理由。
8. 因子拥挤在平静时期和压力时期分别如何影响市场？
9. 去杠杆螺旋的触发链条是什么？
10. 结合《因子拥挤：当同一套 Alpha 变成集体风险》：把四项边界条件逐一标成 0 或 1；若只有两项成立，写出一个会推翻结论的反例。
11. **证据分级。** 从《因子拥挤：当同一套 Alpha 变成集体风险》中分别找出一个事实陈述、一个教学推演和一个反事实，说明三类判断各自需要什么证据才能成立。
12. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“因子投资”。
13. **来源复核（高阶）。** 在《因子拥挤：当同一套 Alpha 变成集体风险》中，核心来源[1]《Description of Fama/French 5 Factors (2x3)》（Dartmouth College, Tuck School of Busin…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
14. **跨文综合（高阶）。** 本文「关联」指出：先修 INV-010；对照 INV-042；相邻 INV-004、MKT-030。请结合《因子拥挤：当同一套 Alpha 变成集体风险》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**13.** 参考答案：来源[1]为 Dartmouth College, Tuck School of Business 的《Description of Fama/French 5 Factors (2x3)》（https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/f-f_5_factors_2x3.html，访问日期 2026-11-24），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**14.** 参考答案：先修 INV-010；对照 INV-042；相邻 INV-004、MKT-030。结合本文的核心内容：因子是能解释一组股票共同收益的特征：价值、规模、动量、盈利、投资。 作答时还应写出边界或反例：边界二：数据滞后。 持仓、空头和交易数据披露有延迟，拥挤度指标是事后或部分观察；不能精确择时。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 练习参考答案

1. 因子暴露是组合对某一风险因子的敏感度；交易拥挤是大量资金用相似方式持有、杠杆和退出。前者是风险来源，后者是行为结构。
2. 2 倍杠杆、组合从 +15% 到 −10%，权益收益约 2×(−25%) = −50%（未计融资成本）。
3. 估值价差、持仓集中度、资金流、换手率/波动率；也可看空头兴趣和相关性。
4. 拥挤不改变因子的长期风险溢价，但会改变短期收益分布和回撤；极端拥挤可能让溢价提前实现或反转。
5. 限制单因子暴露、跨因子分散、流动性缓冲、低杠杆、设置退出规则；分散要按风险贡献，不按名义金额。
6. 披露和持仓数据滞后，等数据确认时拥挤可能已反转；只能用条件信号，不能精确择时。
7. 不等于。行业分散可能仍集中在同一因子（如价值、动量、规模）；要看因子暴露和相关性。
8. 平静时提供流动性、压低波动；压力时同时退出、放大回撤和相关性。
9. 回撤→风险预算减仓→卖出→价格跌→波动升→更多减仓；杠杆和相似信号放大螺旋。

## 关联

先修 INV-010；对照 INV-042；相邻 INV-004、MKT-030。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 学习目标与复核路径

下面把本条目登记的学习目标集中列出，供复习和复核时逐条对照正文、图表与来源；每条目标都应当能在正文中找到对应的解释、例子或数据支撑，而不是只停留在术语记忆。

- 区分因子暴露与交易拥挤。
- 用持仓集中度、空头兴趣和相关性识别拥挤。
- 解释去杠杆如何引发因子反转。

复核时可按“目标—正文段落—图表或来源”的顺序逐项打勾，遇到无法对应的目标，应回到相应章节补足解释或收窄表述。

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Dartmouth College, Tuck School of Business | 支持 Fama-French 五因子的定义与构造。 |
| [2] Dartmouth College, Tuck School of Business | 支持动量因子的月度数据与构造。 |
| [3] OpenStax, Rice University | 支持业绩衡量、风险调整与因子归因。 |
| [4] CFA Institute | 支持业绩呈报、组合与基准披露标准。 |
| [5] Investor.gov | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] CFA Institute | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Firms formally registered when operations started (% of firms)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to total education, UNICEF to Djibouti (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to total education, European Commission to Guinea Bissau (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to total education, European Commission to Cambodia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-040-01"></div>

## 来源

1. Kenneth R. French, *Description of Fama/French 5 Factors (2x3)*. Dartmouth College, Tuck School of Business, accessed 2026-11-24. <https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/f-f_5_factors_2x3.html>
2. Kenneth R. French, *Detail for Monthly Momentum Factor (Mom)*. Dartmouth College, Tuck School of Business, accessed 2026-11-03. <https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/det_mom_factor.html>
3. Julie Dahlquist; Rainford Knight, *Principles of Finance, 15.4 Applications in Performance Measurement*. OpenStax, Rice University, accessed 2026-10-30. <https://openstax.org/books/principles-finance/pages/15-4-applications-in-performance-measurement>
4. CFA Institute, *Global Investment Performance Standards (GIPS)*. CFA Institute, accessed 2026-11-21. <https://rpc.cfainstitute.org/gips-standards>
5. U.S. Securities and Exchange Commission. *Investor.gov*. Investor.gov. <https://www.investor.gov/>（访问日期：2026-11-25）
6. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
7. World Bank. *Firms formally registered when operations started (% of firms) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.FREG.ZS>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to total education, UNICEF to Djibouti (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.4_GHA.TOTA.AID.UNICEF>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to total education, European Commission to Guinea Bissau (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.4_GNB.TOTA.AID.EU>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to total education, European Commission to Cambodia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.4_KHM.TOTA.AID.EC>（访问日期：2026-12-19）
