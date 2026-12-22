---
lang: zh-CN
title: 行为干预的规模化与伦理：默认选项何时越界
slug: scaling-behavioural-interventions-defaults-ethics
summary: >-
  默认选项、显著性和社会规范在随机试验里有效，不代表规模复制后仍有效。本文把效应量、覆盖人数、实施成本和伦理边界放进同一张账，说明为什么“默认加入”可以提高参与率，也可能在用户不知情时剥夺选择。
---


## 定义与直觉

**行为干预（behavioural interventions）**指不改变价格或强制规则，而通过选择架构影响行为。常见三类：

**默认选项**：用户不主动选择时，系统预设一个结果，例如自动加入养老金计划、器官捐献或绿色电力。默认利用惰性，效果通常比单纯宣传强。

**显著性**：把关键信息放在更容易看到的位置，例如把逾期费用、糖含量或能耗标签放大。它降低注意成本，不改变事实。

**社会规范**：告诉用户“多数人怎么做”，例如“本社区 80% 的家庭按时缴费”。它利用从众心理，但对不同群体的效果可能相反[1][2]。

三类干预都不是“操纵”，但都可能被滥用。默认选项在用户不知情时改变结果，显著性可能选择性披露，社会规范可能制造羞耻或错误比较。

## 正式表达：规模化账

一个干预的规模化净效果可以写成：`Net = N × Δp × V − C`。`N` 是覆盖人数，`Δp` 是行为改变比例，`V` 是每次行为改变的价值，`C` 是实施成本。

随机试验里的 `Δp` 通常在 1—5 个百分点；规模扩大后，实施质量、目标群体和基线环境变化，`Δp` 可能衰减。若 `N` 很大，小的 `Δp` 也能产生大效果；若 `C` 随规模线性上升，净效果可能被成本吃掉。

假设 100 万人符合自动加入资格，基线参与率 5%，默认把参与率提到 35%，即 `Δp=30` 个百分点；每人每年新增储蓄 1,000 元，`V=1,000`，实施成本 2,000 万元。`Net = 1,000,000×0.30×1,000 − 20,000,000 = 2.8 亿元`。但若规模扩大后 `Δp` 降到 10 个百分点，净效果只剩 8,000 万元；若用户因不知情而退出，实际效果更低。以上数字均为教学假设。

## 伦理边界

默认选项的伦理争议集中在三点：

1. **知情**：用户是否知道默认存在、知道如何退出？如果退出流程复杂，默认就从“帮助”变成“锁定”。
2. **目标**：默认指向用户自己也会选的目标，还是指向设计者或供应商的利益？例如自动续费、自动升级套餐，和自动加入养老金，性质不同。
3. **可逆**：退出是否容易、成本是否低？如果退出要打电话、填表或等待，默认就不是可逆的。

一个可操作的规则是“**可退出、可理解、可比较**”：默认必须清楚披露，退出步骤不多于加入步骤，用户能比较默认与替代方案的成本。满足这三条，默认更接近“助推”；不满足，就更接近“暗黑模式”。

社会规范也有边界。告诉用户“多数人都在做”可能有效，但如果信息不准确、或者用于羞辱少数群体，就会伤害信任。显著性同样：只放大对自己有利的信息，而隐藏不利信息，是不完整的披露[3][4]。

## 图表

<figure>
<svg role="img" aria-labelledby="fig-scaling-behavioural-interventions-defaults-ethics-1-title fig-scaling-behavioural-interventions-defaults-ethics-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-scaling-behavioural-interventions-defaults-ethics-1-title">行为干预的传导链</title>
<desc id="fig-scaling-behavioural-interventions-defaults-ethics-1-desc">四步：注意、解释、决策、行为；三类干预在不同步骤切入。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">三类行为干预的共同链</text>
<text x="24" y="54" font-size="11" text-anchor="start">注意、解释、决策、行为四步；默认跳过决策，显著性和规范改变注意。</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">注意</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">显著性</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">解释</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">社会规范</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">决策</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">默认选项</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">行为</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">参与率</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">教学示意，不含统计数据。</text>
</g>
</svg>
<figcaption>图 1：行为干预的传导链；教学示意。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-scaling-behavioural-interventions-defaults-ethics-2-title fig-scaling-behavioural-interventions-defaults-ethics-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-scaling-behavioural-interventions-defaults-ethics-2-title">默认选项的参与率</title>
<desc id="fig-scaling-behavioural-interventions-defaults-ethics-2-desc">三个场景：基线 5%、试验 35%、规模化 15%。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">基线、试验与规模化的参与率</text>
<text x="24" y="54" font-size="11" text-anchor="start">基线 5%，试验 35%，规模化 15%；效应量从 30 降到 10</text>
<text x="24" y="68" font-size="11" text-anchor="start"> 个百分点。</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">基线</text>
<rect x="178" y="78" width="51.42857142857142" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">5%</text>
<text x="20" y="145" font-size="12">试验</text>
<rect x="178" y="126" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">35%</text>
<text x="20" y="193" font-size="12">规模化</text>
<rect x="178" y="174" width="154.28571428571428" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="191" font-size="12" font-weight="700">15%</text>
<text x="20" y="241" font-size="12">效应衰减</text>
<rect x="178" y="222" width="205.7142857142857" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="239" font-size="12" font-weight="700">20pp</text>
<text x="24" y="292" font-size="11" text-anchor="start">教学假设；单位：%。</text>
</g>
</svg>
<figcaption>图 2：默认选项的参与率；教学假设，单位 %。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-scaling-behavioural-interventions-defaults-ethics-3-title fig-scaling-behavioural-interventions-defaults-ethics-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-scaling-behavioural-interventions-defaults-ethics-3-title">默认选项的伦理矩阵</title>
<desc id="fig-scaling-behavioural-interventions-defaults-ethics-3-desc">两轴：知情程度高低、退出成本高低；四象限对应助推、可接受默认、暗黑模式和强制。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">知情程度与退出成本的四个区域</text>
<text x="24" y="54" font-size="11" text-anchor="start">高知情、低退出成本是助推；低知情、高退出成本是暗黑模式。</text>
<text x="40" y="68" font-size="11">知情高</text>
<text x="40" y="286" font-size="11">知情低</text>
<text x="110" y="314" font-size="11" text-anchor="middle">退出成本低</text>
<text x="500" y="314" font-size="11" text-anchor="middle">退出成本高</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">助推</text>
<text x="108" y="130" font-size="11" text-anchor="start">知情、易退出</text>
<text x="108" y="170" font-size="11" font-weight="700">透明默认</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">可接受</text>
<text x="350" y="130" font-size="11" text-anchor="start">知情、退出较难</text>
<text x="350" y="170" font-size="11" font-weight="700">需简化</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">暗黑模式</text>
<text x="108" y="244" font-size="11" text-anchor="start">不知情、易退出</text>
<text x="108" y="284" font-size="11" font-weight="700">误导</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">强制</text>
<text x="350" y="244" font-size="11" text-anchor="start">不知情、难退出</text>
<text x="350" y="284" font-size="11" font-weight="700">锁定</text>
</g>
</svg>
<figcaption>图 3：默认选项的伦理矩阵；对比分类示意。</figcaption>
</figure>

图 1 把默认、显著性、社会规范三类干预串成“注意—决策—行为”链；图 2 比较基线、试验和规模化后的参与率；图 3 用“知情程度—退出成本”两轴划出助推、暗黑模式和强制三个区域。图中数字均为教学假设。

## 适用条件与边界

**边界一：效果异质。** 默认对惰性强的群体有效，对已经有明确偏好的人效果小；社会规范对高度同质社区更有效，对异质城市可能反效果。

**边界二：基线变化。** 如果价格、可达性或信任已经改变，行为干预的效果会被抵消；单靠助推不能替代基础设施。

**边界三：实施质量。** 规模化后，基层执行、培训和数据反馈决定效果；试点里的精心执行不一定能复制。

**边界四：伦理审查。** 涉及健康、金融、器官捐献等高风险领域，需要独立伦理审查和公开评估，而不是由实施部门自行判断。

## 常见误解

**误解一：助推一定比强制温和。** 默认可以在用户不知情时改变结果，温和与否取决于知情和退出成本。

**误解二：试验有效就能规模化。** 效应量会衰减，成本会上升，目标群体也会变化；规模化需要重新评估。

**误解三：行为干预不需要透明度。** 默认、显著性、社会规范都涉及信息呈现，透明度是合法性的前提。

## 深化：效应量、异质性与伦理边界

**行为干预的效应量通常很小**。默认选项、提醒短信、简化表格的效应，在实验室里可能显著，放大到全国后常被稀释；发表偏差又会高估平均效应。评估时要看预注册、样本量和置信区间，而不是只看“显著”。

**异质性**决定谁能受益。默认储蓄计划对缺乏金融知识的人有效，对高收入、高教育人群可能无效；提醒短信对忘记预约的人有效，对有意回避的人无效。政策不能假设“所有人都会被同一推动改变”。

**规模化的衰减**来自三个机制：目标人群更复杂、执行质量下降、公众产生免疫。小规模试点由研究者亲自执行，规模化后由基层执行， fidelity 下降；反复推送会让用户忽略。

**伦理边界**：默认选项是否利用惰性？信息框架是否操纵？政府是否有权替个人做选择？透明、可退出、保留选择自由是底线；对弱势群体，还要避免“助推变成剥夺”。

**评估方法**：随机对照试验、阶梯式推广、准实验和长期跟踪。短期行为改变不等于长期福利改善；要看储蓄率、健康结果、债务水平等最终指标。

**常见误用**：把相关性当成因果；把试点效应直接外推；忽略执行成本和公平性。行为工具适合作为“低成本补充”，不能替代结构性政策。

## 案例：自动加入与提醒短信

**自动加入养老金**是最成功的默认选项之一。美国 401(k) 自动加入把参与率从约 50% 提高到 80% 以上，但默认储蓄率往往偏低，且自动加入者的储蓄率上升慢于主动选择者。设计要配合“自动升级”和“默认投资组合”，否则参与率高、充足率低。

**提醒短信**对预约、缴费和服药有效，但效应随时间衰减；反复提醒会让人产生“狼来了”的免疫。最佳做法是限频、个性化、带明确行动链接，而不是无限推送。

**伦理争议**：默认加入是否侵犯自主？支持者说选择自由仍在（可退出），反对者说惰性被利用。透明、易退出和定期重选是折中。

**评估**：自动加入的长期效果要看储蓄率、资产配置和退休充足率，不只是参与率；短信要看实际行为改变，不只是打开率。

## 行为干预设计清单

设计或评估一个“助推”，先回答六项，别把效应量当成唯一标准：

1. **默认改变了谁的选择成本？** 自动加入降低行动成本，但也可能把不作为包装成同意；要区分便利和同意。
2. **效应量在多大规模上可复现？** 小样本、单一机构和短期实验的结果，放大到全国后常会缩水；先看预注册复现。
3. **异质性是否被提前说明？** 对低收入、低识字或高信任群体，同一提示可能效果相反；平均效应会掩盖伤害。
4. **退出是否足够容易？** 退出摩擦越小，干预越接近“选择架构”；退出困难时，伦理边界从助推转向操纵。
5. **有没有替代解释？** 提醒、默认和social norm 常同时变化；要用对照组分拆注意力、承诺和从众。
6. **长期效果和副作用是什么？** 短期参保率上升可能伴随长期不缴费；要跟踪续保、理解和公平感。

行为干预的质量不在“有没有用”，而在“对谁、多久、以什么代价有用”。

## 反证条件

行为干预的结论依赖效应能否持续和退出是否自由：

1. **默认效应衰减。** 若自动加入的留存优势几年后消失，长期福利增益小于短期读数。
2. **退出摩擦变大。** 若退出流程复杂、信息不透明，干预从“选择架构”滑向“操纵”，同意的合法性下降。
3. **异质性伤害被平均掩盖。** 若对低信任或低识字群体效果为负，平均效应为正也不能证明政策可取。
4. **信任被透支。** 若频繁使用默认和提醒削弱公众对政策的信任，后续干预的成本会上升。
5. **替代解释未排除。** 若提醒、承诺和从众同时变化，无法判断哪个机制起作用，复制就会失败。

行为干预的质量不是平均效应大小，而是长期、异质、退出自由和信任四个维度的合计数。

## 反证条件（续）

还有一项：**干预是否可被识别为“官方推荐”。** 若默认或提醒被公众视为政府背书，效果可能来自合法性而非认知偏差，复制到低信任环境会失效。

**实践含义：** 评价助推要看长期留存、退出自由和对低信任群体的影响；平均效应为正，不足以证明政策正当。

**数据附注：** 报告 attrition、效应量和置信区间；只报显著结果，会高估干预效果。

<figure>
  <svg role="img" aria-labelledby="eco-057-zh-fig4-title eco-057-zh-fig4-desc" viewBox="0 0 460 300" width="100%">
    <title id="eco-057-zh-fig4-title">边界条件判断卡</title>
    <desc id="eco-057-zh-fig4-desc">四个条件分别检查行为干预、规模化与伦理、数据口径一致、时间窗口足够；四项中至少三项成立，才把本文结论外推到新场景。</desc>
    <rect x="14" y="8" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="12" font-weight="700" fill="var(--text)">四项条件至少三项成立，才外推</text>
  <rect x="14" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="74" font-size="10" font-weight="700" fill="var(--accent)">条件 1</text>
    <foreignObject x="24" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">行为干预</div></foreignObject>
  <rect x="244" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="74" font-size="10" font-weight="700" fill="var(--accent)">条件 2</text>
    <foreignObject x="254" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">规模化与伦理</div></foreignObject>
  <rect x="14" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="194" font-size="10" font-weight="700" fill="var(--accent)">条件 3</text>
    <foreignObject x="24" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">数据口径一致</div></foreignObject>
  <rect x="244" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="194" font-size="10" font-weight="700" fill="var(--accent)">条件 4</text>
    <foreignObject x="254" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">时间窗口足够</div></foreignObject>
  </svg>
  <figcaption>图 4：边界条件判断卡。 四个条件分别检查行为干预、规模化与伦理、数据口径一致、时间窗口足够；四项中至少三项成立，才把本文结论外推到新场景。 教学判断图。</figcaption>
</figure>

## 练习

1. 区分默认选项、显著性和社会规范，各举一个公共服务例子。
2. 100 万人、Δp=20 个百分点、V=800 元、C=1,500 万元，计算净效果。
3. 若规模化后 Δp 降到 8 个百分点，重算上题净效果。
4. 默认选项满足“可退出、可理解、可比较”各意味着什么？
5. 社会规范在什么群体可能反效果？举一个例子。
6. 比较助推与强制：各在什么条件下更合适？
7. 判断：一个自动续费默认是助推还是暗黑模式？写出三个判断条件。
8. 为什么行为干预从试点放大到全国后效应会衰减？
9. 默认选项的伦理底线是什么？
10. 自动加入养老金为什么可能“参与率高、充足率低”？
11. 提醒短信的效应为什么会随时间衰减？
12. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“行为干预”。
13. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“行为干预”相关来源是否真的支持原句，一项查反事实是否可证伪。
14. **来源复核（高阶）。** 在《行为干预的规模化与伦理：默认选项何时越界》中，核心来源[1]《Behavioral Economics》（Econlib, The Concise Encyclopedia of Ec…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
15. **跨文综合（高阶）。** 本文「关联」指出：先修 ECO-030；对照 ECO-046；相邻 RES-031、FIN-039。请结合《行为干预的规模化与伦理：默认选项何时越界》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**14.** 参考答案：来源[1]为 Econlib, The Concise Encyclopedia of Economics 的《Behavioral Economics》（https://www.econlib.org/library/Enc/BehavioralEconomics.html，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**15.** 参考答案：先修 ECO-030；对照 ECO-046；相邻 RES-031、FIN-039。结合本文的核心内容：行为干预（behavioural interventions）指不改变价格或强制规则，而通过选择架构影响行为。 作答时还应写出边界或反例：边界一：效果异质。 默认对惰性强的群体有效，对已经有明确偏好的人效果小；社会规范对高度同质社区更有效，对异质城市可能反效果。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 关联

先修 ECO-030；对照 ECO-046；相邻 RES-031、FIN-039。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-057-01"></div>

<div data-photo="PH-ECO-057-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Econlib, The Concise Encyclopedia of Economics | 支持有限理性、启发式与默认选项的行为经济学框架。 |
| [2] World Bank | 支持发展政策中的行为洞察、社会规范与规模化的证据边界。 |
| [3] OECD Publishing | 支持行为洞察在公共服务中的政策设计与实施经验。 |
| [4] Behavioural Insights Team | 支持 EAST 框架（容易、吸引、社会、及时）与低成本干预。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Human capital index plus (HCI+): on-the-job learning pillar score, male (scale -30–87)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Human capital index plus (HCI+): on-the-job learning pillar score, total (scale -30–87)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Human capital index plus (HCI+): overall score, female (scale 0–325)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Human capital index plus (HCI+): overall score, male (scale 0–325)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Poverty headcount ratio at societal poverty line (% of population)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Sendhil Mullainathan and Richard H. Thaler, *Behavioral Economics*. Econlib, The Concise Encyclopedia of Economics, accessed 2026-10-30. <https://www.econlib.org/library/Enc/BehavioralEconomics.html>
2. World Bank, *World Development Report 2015: Mind, Society, and Behavior*. World Bank, accessed 2026-11-21. <https://documents1.worldbank.org/curated/en/645741468339541646/txt/World-development-report-2015-mind-society-and-behavior.txt>
3. OECD, *Behavioural Insights and Public Policy: Lessons from Around the World*. OECD Publishing, accessed 2026-11-21. <https://www.oecd.org/en/publications/behavioural-insights-and-public-policy_9789264270480-en.html>
4. Behavioural Insights Team, *EAST: Four Simple Ways to Apply Behavioural Insights*. Behavioural Insights Team, accessed 2026-11-23. <https://www.bi.team/publications/east-four-simple-ways-to-apply-behavioural-insights/>
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
7. World Bank. *Human capital index plus (HCI+): on-the-job learning pillar score, male (scale -30–87) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/HD_HCIP_OTJL_MA>（访问日期：2026-12-19）
8. World Bank. *Human capital index plus (HCI+): on-the-job learning pillar score, total (scale -30–87) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/HD_HCIP_OTJL_TO>（访问日期：2026-12-19）
9. World Bank. *Human capital index plus (HCI+): overall score, female (scale 0–325) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/HD_HCIP_OVRL_FE>（访问日期：2026-12-19）
10. World Bank. *Human capital index plus (HCI+): overall score, male (scale 0–325) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/HD_HCIP_OVRL_MA>（访问日期：2026-12-19）
11. World Bank. *Poverty headcount ratio at societal poverty line (% of population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SI.POV.SOPO>（访问日期：2026-12-19）
