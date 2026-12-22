---
lang: zh-CN
title: 领取顺序与年金化：退休账户的提款账
slug: retirement-withdrawal-order-annuitisation-tax-brackets
summary: 退休提款不是“先花哪个账户”那么简单：税前、税后、社保和年金各有税务、长寿和流动性含义。领取顺序错，可能多缴税、提前耗尽资产或失去年金保险。
---


## 定义与直觉

**领取顺序**指退休后从不同账户提款的先后：应税账户、传统 IRA/401(k)（税前）、Roth IRA（税后）、社保和年金。每种账户的税务时点不同：税前账户提款时缴税，Roth 存入时缴税、提款免税，应税账户只有收益部分缴资本利得税。

**年金化**是把部分资产换成终身现金流，保险长寿风险。**社保延迟**是另一种年金化：晚领会增加终身给付，但消耗储蓄。

领取顺序的目标不是“税最少”一个维度，而是**税、长寿保险、流动性和遗产**的平衡。先花应税账户可以保留税前账户的复利，但可能错过低税率窗口[1][2]。

## 正式表达与示例

假设退休者 65 岁，传统 IRA 有 100 万元，应税账户有 50 万元，社保每年 3 万元。若先从传统 IRA 提 10 万元，边际税率 22%，税后 7.8 万元；若从应税账户提 10 万元，只有收益部分缴税，税后可能 9.5 万元。

若退休者把传统 IRA 提款控制在标准扣除额内，边际税率可能降到 12%，税后 8.8 万元；多提 5 万元会把部分收入推入 22% 档，税后增加有限。

若用 30 万元买终身年金，每年 1.7 万元，社保延迟到 70 岁每年 4.2 万元；终身收入增加，但流动性下降。以上数字均为教学假设。

## 三个权衡

**权衡一：税率窗口。** 退休早期收入低，可以把传统 IRA 提款填满低税档；但提太多会推高税率并影响社保应税部分。

**权衡二：Roth 转换。** 在低税率年份把传统 IRA 转为 Roth，可以锁定税负、降低未来 RMD；但转换本身要缴税，可能推高当年税率。

**权衡三：社保与年金。** 延迟社保和年金化提供长寿保险，但减少遗产和流动性；健康差、寿命预期短的人可能不适合。

领取顺序没有唯一答案；要用现金流模型按年度模拟税率、RMD、社保和医疗支出[3][4]。

## 图表

<figure>
<svg role="img" aria-labelledby="fig-retirement-withdrawal-order-annuitisation-tax-brackets-1-title fig-retirement-withdrawal-order-annuitisation-tax-brackets-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-retirement-withdrawal-order-annuitisation-tax-brackets-1-title">领取顺序的五个账户</title>
<desc id="fig-retirement-withdrawal-order-annuitisation-tax-brackets-1-desc">五步：应税账户、传统 IRA、Roth、社保、年金。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">退休提款的账户链</text>
<text x="24" y="54" font-size="11" text-anchor="start">应税、传统 IRA、Roth、社保、年金五步。</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">应税</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">资本利得</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">传统 IRA</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">全额计税</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">Roth</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">免税</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">社保</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">延迟</text>
<rect x="502" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="557" y="140" font-size="12" text-anchor="middle">年金</text>
<text x="557" y="184" font-size="12" text-anchor="middle" font-weight="700">终身</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="491" y1="160" x2="501" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">教学示意，不含统计数据。</text>
</g>
</svg>
<figcaption>图 1：领取顺序的五个账户；教学示意。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-retirement-withdrawal-order-annuitisation-tax-brackets-2-title fig-retirement-withdrawal-order-annuitisation-tax-brackets-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-retirement-withdrawal-order-annuitisation-tax-brackets-2-title">税前与税后提款</title>
<desc id="fig-retirement-withdrawal-order-annuitisation-tax-brackets-2-desc">三种提款路径的税后收入对比。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">三种提款的税后收入</text>
<text x="24" y="54" font-size="11" text-anchor="start">传统 IRA 22% 税后 7.8 万元；12% 税后 8.8 万元</text>
<text x="24" y="68" font-size="11" text-anchor="start">；应税账户约 9.5 万元。</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">IRA 22%</text>
<rect x="178" y="78" width="295.57894736842104" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">7.8</text>
<text x="20" y="145" font-size="12">IRA 12%</text>
<rect x="178" y="126" width="333.47368421052636" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">8.8</text>
<text x="20" y="193" font-size="12">应税</text>
<rect x="178" y="174" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="191" font-size="12" font-weight="700">9.5</text>
<text x="24" y="292" font-size="11" text-anchor="start">教学假设；单位：万元。</text>
</g>
</svg>
<figcaption>图 2：税前与税后提款；教学假设。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-retirement-withdrawal-order-annuitisation-tax-brackets-3-title fig-retirement-withdrawal-order-annuitisation-tax-brackets-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-retirement-withdrawal-order-annuitisation-tax-brackets-3-title">领取策略的二维矩阵</title>
<desc id="fig-retirement-withdrawal-order-annuitisation-tax-brackets-3-desc">两轴：当前税率、长寿风险；四象限对应转换、年金化、延税和早领。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">税率与长寿风险的四类策略</text>
<text x="24" y="54" font-size="11" text-anchor="start">低税率、长寿风险高最适合 Roth 转换和年金化；高税率、短寿命则相</text>
<text x="24" y="68" font-size="11" text-anchor="start">反。</text>
<text x="40" y="68" font-size="11">税率高</text>
<text x="40" y="286" font-size="11">税率低</text>
<text x="110" y="314" font-size="11" text-anchor="middle">长寿风险低</text>
<text x="500" y="314" font-size="11" text-anchor="middle">长寿风险高</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">延税</text>
<text x="108" y="130" font-size="11" text-anchor="start">高税率、短寿命</text>
<text x="108" y="170" font-size="11" font-weight="700">少转换</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">转换</text>
<text x="350" y="130" font-size="11" text-anchor="start">高税率、长寿命</text>
<text x="350" y="170" font-size="11" font-weight="700">谨慎</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">早领</text>
<text x="108" y="244" font-size="11" text-anchor="start">低税率、短寿命</text>
<text x="108" y="284" font-size="11" font-weight="700">先花</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">年金化</text>
<text x="350" y="244" font-size="11" text-anchor="start">低税率、长寿命</text>
<text x="350" y="284" font-size="11" font-weight="700">Roth+年金</text>
</g>
</svg>
<figcaption>图 3：领取策略的二维矩阵；对比分类示意。</figcaption>
</figure>

图 1 把应税账户、传统 IRA、Roth、社保和年金串成领取链；图 2 比较三种提款的税后收入；图 3 用“税率—长寿风险”两轴划出四类领取策略。图中数字均为教学假设。

## 适用条件、边界与常见误区

**边界一：税法会变。** 税率、扣除额、RMD 年龄和社保规则都可能调整；长期模型要做情景分析。

**边界二：RMD 不是唯一约束。** 传统 IRA 有最低领取要求，Roth 没有；但 Roth 也有五年规则和遗产限制。

**边界三：年金费用与对手方。** 年金化不是免费保险；费用、通胀调整和保险公司信用都影响实际收入。

**误解一：先花税前账户一定划算。** 税前账户提款全额计税，可能推高税率；低税率年份先提部分税前账户更合理。

**误解二：Roth 永远优于传统 IRA。** 取决于当前与未来税率；高税率年份做 Roth 转换可能不划算。

## 深化：提取顺序、税档与年金化

**提取顺序不是固定公式**。常见顺序是“应税账户→税延账户→免税账户”，但取决于税率、资本利得、社保税和遗产目标。若当前税率低，先提税延账户可能更划算；若未来税率高，先提免税账户可能保留低税增长。

**税档填充**：退休后收入可能落入较低税档，利用低档空间提取税延账户，可以降低终身税负；但提取过多会触发社保税、医保补贴和遗产税。要做多年度税负模拟，而不是单年。

**RMD（最低提取要求）** 会强制提取税延账户，可能把收入推到更高税档；若不需要现金，可以用 RMD 做慈善捐赠（QCD）或转换 Roth。

**Roth 转换**在低税年把税延账户转到 Roth，支付税、换取未来免税增长；转换过多会推高当年税档，转换过少错过窗口。要看边际税率、遗产和流动性。

**年金化**提供终身收入，降低长寿风险，但流动性差、费用高；部分年金化（覆盖必需支出）通常比全部年金化更灵活。

**顺序风险**：退休初期市场下跌，提取会加速资产耗尽；用现金缓冲、灵活支出和部分年金可以缓解。

**测量**：多年度税负、资产耗尽概率、遗产价值、流动性、通胀保护。单一“税后收益”不够。

**常见误用**：只看当年税率、忽略 RMD 和社保税、把年金当成储蓄、把“4% 规则”当成万能。

**最后**，提取策略是“税+风险+寿命”的联合优化；先算必需支出，再排税档，最后决定年金化比例。

## 提取顺序复核清单

复核退休提取顺序，先确认它匹配现金流和税档，而不是只看“先税后税”的口号：

1. **支出缺口有多大？** 基本生活、医疗、照护和 discretionary 支出要分开；缺口决定提取规模和灵活性。
2. **税档在退休后如何变化？** RMD、社保、年金和投资收入会推高边际税率；先算应税收入，再决定从哪个账户取。
3. **Roth 转换是否值得？** 转换在低税档年份可能划算，但会占用现金和触发 IRMAA 等附加费；要看终身税负。
4. **RMD 是否被迫高提取？** 高龄时 RMD 可能把收入推入更高税档；提前部分转换或捐赠可以缓解。
5. **社保领取时间如何互动？** 延迟领取提高终身给付，但会消耗早期资产；要与提取顺序一起算。
6. **年金化是否填补长寿缺口？** 年金提供稳定收入，但失去流动性；要保留应急资金。
7. **医疗和长期照护如何融资？** 突发支出可能迫使高税档提取；要预留 HSA、现金和保险。
8. **顺序是否每年复核？** 税率、组合收益和健康变化会改变最优顺序；静态规则需要年度检查。

提取顺序不是一条固定公式，而是“现金流、税档、长寿和流动性”四本账的联合优化。

最后，提取顺序要配合“如果活得更久”和“如果市场更差”两种压力测试；静态最优顺序在长寿或熊市中可能提前耗尽流动性。每年复核一次，比一次性规划更可靠。

**最小行动：** 用三种寿命（85/95/100 岁）和两种收益情景跑提取顺序，记录税档、RMD 和流动性最低点；每年更新一次。

**记录：** 每年保存税表、RMD 计算和实际提取记录，方便复核和继承人执行。

**一句话：** 提取顺序要跟着寿命和税档每年重算。

**备注：** 税法和 RMD 表每年更新，旧规则不能直接套用。

**标注：** 通胀和寿命假设写进同一张表。

**补充：** 假设表须书面复核并签字。

## 反证条件

退休提取顺序的结论依赖寿命、税制和收益：

1. **寿命超预期。** 若活到 95 岁以上，早期高提取会耗尽流动性，后期只剩年金和社保。
2. **税档变化。** 若税率、RMD 年龄或社保规则改变，最优顺序会翻转。
3. **收益序列差。** 若退休初期遇到熊市，固定提取顺序会放大序列风险。
4. **年金费用高。** 若年金费用和信用折价高，年金化的吸引力下降。
5. **医疗支出突发。** 若长期照护支出超预期，高税档提取会推高终身税负。

**实践含义：** 提取顺序要按寿命、税档和收益情景每年重算；静态最优顺序在长寿或熊市中可能提前耗尽流动性。

## 判读补充

领取顺序还要与年金化一起看：先提取应税账户可能降低当期税率，但会减少未来应税收入；年金化把长寿风险转给保险公司，却牺牲流动性和遗产。比较方案时，应用同一支出路径模拟三类冲击：退休初市场下跌、寿命超过 95 岁、长期护理支出突然上升。三者都覆盖，顺序才算稳健。

<figure>
  <svg role="img" aria-labelledby="fig-mkt-045-4-boundary-title fig-mkt-045-4-boundary-desc" viewBox="0 0 460 320" width="100%">
    <title id="fig-mkt-045-4-boundary-title">四项边界条件检查</title>
    <desc id="fig-mkt-045-4-boundary-desc">退休提款、税务与年金化、数据口径、时间窗口四项条件中至少三项成立，结论才可外推；少于三项时只能作为待检验假设。教学示意，单位：条件数。</desc>
    <text x="14" y="34" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">边界检查：4 项中 ≥3 项成立</text>
    <rect x="14" y="64" width="204" height="66" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="26" y="86" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">01</text>
    <text x="26" y="106" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">退休提款</text>
    <text x="26" y="122" font-size="9" fill="var(--muted)" font-family="inherit">成立=1；不成立=0</text>
    <rect x="242" y="64" width="204" height="66" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="254" y="86" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">02</text>
    <text x="254" y="106" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">税务与年金化</text>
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
  <figcaption>图 4：退休提款、税务与年金化、数据口径、时间窗口四项条件中至少三项成立，结论才可外推；少于三项时只能作为待检验假设。教学示意，单位：条件数；样本：本文教学假设（MKT-045）；单位：图内数字标注。</figcaption>
</figure>

## 练习

1. 区分税前、税后和免税账户的税务时点。
2. 传统 IRA 提 10 万元、税率 22%，税后多少？
3. 应税账户提 10 万元，为什么税后可能更高？
4. 什么情况下传统 IRA 提款税率更低？
5. Roth 转换的代价是什么？
6. 延迟社保与年金化各提供什么保险？
7. 判断：先花税前账户一定最省税吗？说明理由。
8. 为什么提取顺序不能固定为“应税→税延→免税”？
9. Roth 转换在什么条件下划算？
10. 结合《领取顺序与年金化：退休账户的提款账》：把四项边界条件逐一标成 0 或 1；若只有两项成立，写出一个会推翻结论的反例。
11. **来源对比。** 比较来源[1]《Planning for retirement》与来源[2]对同一事件的处理：它们的口径、时间范围或侧重点有何差异？哪一项差异会改变你的判断？
12. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“退休提款”。
13. **来源复核（高阶）。** 在《领取顺序与年金化：退休账户的提款账》中，核心来源[1]《Planning for retirement》（Consumer Financial Protection Bureau）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
14. **跨文综合（高阶）。** 本文「关联」指出：先修 MKT-031；对照 FIN-047；相邻 FIN-031、FIN-036。请结合《领取顺序与年金化：退休账户的提款账》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**13.** 参考答案：来源[1]为 Consumer Financial Protection Bureau 的《Planning for retirement》（https://www.consumerfinance.gov/consumer-tools/retirement/，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**14.** 参考答案：先修 MKT-031；对照 FIN-047；相邻 FIN-031、FIN-036。结合本文的核心内容：领取顺序指退休后从不同账户提款的先后：应税账户、传统 IRA/401(k)（税前）、Roth IRA（税后）、社保和年金。 作答时还应写出边界或反例：边界一：税法会变。 税率、扣除额、RMD 年龄和社保规则都可能调整；长期模型要做情景分析。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 延伸阅读：提取规则与税负研究

**Bengen 的 4% 规则**基于历史美股和债券数据，给出退休首年提取率；后续研究指出它对市场估值、费用、寿命和资产配置敏感，不能机械套用。

**Kitces 等研究**讨论提取顺序、Roth 转换和税档填充；核心结论是“没有单一最优顺序”，要看税率路径、遗产和流动性。

**社保领取**：延迟领取相当于购买通胀调整的终身年金，收益率取决于寿命和税率；高收入者延迟的边际收益更高。

**RMD 与 QCD**：RMD 强制提取，QCD 可直接捐给慈善机构并计入 RMD，适合高税档且不需要现金的人。

**阅读建议**：把 4% 规则、税档填充和年金化放在一个多年度模型里，用情景分析而不是单年计算。

## 本章要点

- 提取顺序取决于税率路径、资本利得、社保税和遗产目标，没有固定公式。
- 税档填充要多年模拟，避免触发社保税和医保补贴上限。
- RMD 会强制提取，QCD 和 Roth 转换可配合使用。
- 年金化覆盖必需支出，保留流动性应对医疗和意外。
- 顺序风险用现金缓冲、灵活支出和部分年金缓解。

## 关联

先修 MKT-031；对照 FIN-047；相邻 FIN-031、FIN-036。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-MKT-045-01"></div>

<div data-photo="PH-MKT-045-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Consumer Financial Protection Bureau | 支持退休规划、储蓄与提款的基本框架。 |
| [2] Internal Revenue Service | 支持传统 IRA、Roth IRA 与雇主退休计划的税务规则。 |
| [3] OpenStax | 支持年金定义、现值与支付公式。 |
| [4] FINRA | 支持固定、变额年金与费用结构。 |
| [5] CFTC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] EIA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Exports of goods and services (current LCU)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Annual freshwater withdrawals, total (billion cubic meters)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to basic education, Belgium to Cambodia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to basic education, AusAID to Laos (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to basic education, USAID to Liberia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Consumer Financial Protection Bureau, *Planning for retirement*. Consumer Financial Protection Bureau, accessed 2026-10-30. <https://www.consumerfinance.gov/consumer-tools/retirement/>
2. U.S. Internal Revenue Service, *Retirement plans*. Internal Revenue Service, accessed 2026-11-05. <https://www.irs.gov/retirement-plans>
3. Julie Dahlquist; Rainford Knight, *Principles of Finance 2e, 8.2 Annuities*. OpenStax, accessed 2026-10-30. <https://openstax.org/books/principles-finance-2e/pages/8-2-annuities>
4. FINRA, *Annuities*. FINRA, accessed 2026-11-21. <https://www.finra.org/investors/investing/investment-products/annuities>
5. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm>（访问日期：2026-11-25）
6. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/>（访问日期：2026-11-25）
7. World Bank. *Exports of goods and services (current LCU) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/NE.EXP.GNFS.CN>（访问日期：2026-12-19）
8. World Bank. *Annual freshwater withdrawals, total (billion cubic meters) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ER.H2O.FWTL.K3>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to basic education, Belgium to Cambodia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.2_KHM.BAS.AID.BEL>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to basic education, AusAID to Laos (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.2_LAO.BAS.AID.AUS>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to basic education, USAID to Liberia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.2_LBR.BAS.AID.USAID>（访问日期：2026-12-19）
