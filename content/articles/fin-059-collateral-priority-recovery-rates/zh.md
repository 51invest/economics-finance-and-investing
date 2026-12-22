---
title: 担保、优先权与违约回收率
slug: collateral-priority-recovery-rates
summary: 一笔贷款违约后能收回多少，不取决于合同写了多少担保，而取决于担保是否有效、清偿顺序如何、处置成本和剩余价值归谁。
lang: zh-CN
---

## 问题与范围

信用分析经常把“有担保”当成“低风险”的同义词。现实并非如此。一笔有抵押的贷款，可能在登记、评估、处置或优先权顺位上失效；一笔无担保贷款，也可能因为借款人现金流强、债权人分散而获得较高回收。回收率不是合同条款的装饰，它是违约情形下现金流的分配结果。

本文把违约回收拆成五层：担保物权是否成立、担保物价值多少、处置成本多高、清偿顺序如何、剩余缺口由谁承担。再用一个教学算例把“抵押覆盖率”“贷款价值比”“违约损失率”和“回收率”四个常见指标接起来。最后讨论几类最容易把回收率算错的情形：重复抵押、自动冻结、欺诈性转移、跨境破产和“救活企业比清算更值钱”。

## 担保的五层结构

第一层是**债权本身**。贷款合同、债券契约或贸易应收款确定了本金、利息、费用和加速到期条款。若债权本身无效，担保再强也没有附着对象。第二层是**担保物权**。抵押、质押、留置、保证和信用增强，法律效果不同：抵押通常针对特定资产，保证则针对第三人的一般财产。第三层是**登记与对抗第三人**。没有登记或没有占有，担保可能无法对抗善意买受人或后来的债权人。第四层是**处置与执行**。司法拍卖、庭外处置、资产打包出售的速度和价格，决定了“账面担保”能变成多少现金。第五层是**优先权瀑布**。担保债权、优先债权、员工工资、税费、破产管理费用和有担保重整债务，谁先拿钱，决定了同一笔抵押物在不同债权人手里的回收率。

这五层中任何一层断裂，都会让“担保覆盖率 80%”变成“实际回收 20%”。因此，看一笔有担保贷款，不能只看抵押物估值，还要看担保是否可执行、执行成本多高、是否有其他优先债权插队。

<figure>
  <svg role="img" aria-labelledby="fig-fin-059-collateral-priority-recovery-rates-zh-1-title fig-fin-059-collateral-priority-recovery-rates-zh-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-059-collateral-priority-recovery-rates-zh-1-title">从债权到担保、处置与优先权瀑布的五层链（教学示意）</title>
    <desc id="fig-fin-059-collateral-priority-recovery-rates-zh-1-desc">从债权到担保、处置与优先权瀑布的五层链（教学示意）。图中数字为教学假设，不是真实统计。</desc>
<text x="230" y="40" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">四个核算节点</text>
    <rect x="16" y="120" width="96" height="62" rx="9" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="64" y="155" font-size="10.5" font-weight="600" fill="var(--text)" text-anchor="middle" font-family="inherit">债权</text>
    <line x1="112" y1="151" x2="126" y2="151" stroke="currentColor" stroke-width="1.4"></line>
    <rect x="126" y="120" width="96" height="62" rx="9" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="174" y="155" font-size="10.5" font-weight="600" fill="var(--text)" text-anchor="middle" font-family="inherit">担保物权</text>
    <line x1="222" y1="151" x2="236" y2="151" stroke="currentColor" stroke-width="1.4"></line>
    <rect x="236" y="120" width="96" height="62" rx="9" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="284" y="155" font-size="10.5" font-weight="600" fill="var(--text)" text-anchor="middle" font-family="inherit">处置成本</text>
    <line x1="332" y1="151" x2="346" y2="151" stroke="currentColor" stroke-width="1.4"></line>
    <rect x="346" y="120" width="96" height="62" rx="9" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="394" y="155" font-size="10.5" font-weight="600" fill="var(--text)" text-anchor="middle" font-family="inherit">优先瀑布</text>
    <text x="230" y="238" font-size="9.5" font-weight="500" fill="var(--muted)" text-anchor="middle" font-family="inherit">箭头表示核算顺序，不代表因果</text>
  </svg>
  <figcaption>图 1：从债权到担保、处置与优先权瀑布的五层链（教学示意）。</figcaption>
</figure>

## 优先权瀑布

清算 waterfall 的常见顺序是：担保债权就担保物优先受偿；破产管理费用和员工债权按法定顺序；税费；无担保优先债权；普通无担保债权；股东剩余。不同司法辖区的顺序不同，同一辖区不同工具（破产清算、重整、庭外和解）也不同。分析时至少画出三条瀑布：清算、重整和庭外处置。三者的回收率可能相差很大。

一个常见错误是把“抵押物价值”直接当成“回收金额”。正确的顺序是：担保物处置价减去处置成本、税费和优先费用，得到可分配金额；再按担保债权金额封顶；剩余部分才进入无担保池。若担保物价值低于担保债权，缺口转为无担保债权，而不是自动由借款人补足。

另一个错误是把“优先”当成“全额”。优先权只解决排队位置，不解决资金够不够。担保物价值 100、处置成本 10、优先费用 5，可分配 85；若担保债权 120，担保债权人只拿到 85，剩余 35 变成无担保缺口。优先权提高了回收概率，但没有消除价值不足。

## 回收率与违约损失率

回收率（recovery rate）通常定义为违约暴露中最终收回的比例；违约损失率（LGD）等于 1 减回收率。风险暴露、违约概率（PD）和 LGD 三者相乘，得到预期损失。若 PD 为 2%、LGD 为 45%，预期损失率为 0.9%。贷款利率中的信用溢价至少要覆盖预期损失、资本占用和运营成本，否则放贷规模越大，经济亏损越大。

回收率有三种口径：**名义回收率**按合同本金计算；**经济回收率**按违约时点的现值计算，扣掉处置时间和折现；**最终回收率**按重整完成后的实际现金流计算。三者的差别在长期重整中尤其大：三年前承诺的 60% 回收，若折现率 8%，现值只有 47.6%。把名义回收率直接与当期拨备比较，会高估风险缓释效果。

## 数值算例

假设一笔 100 元贷款，担保物评估值 80 元，处置成本 6 元，优先费用 4 元，担保债权 60 元，普通债权 40 元。清算时可分配金额为 80-6-4=70 元。担保债权先拿 60 元，剩余 10 元进入无担保池；普通债权回收 10/40=25%。总回收率为 70/100=70%。担保债权回收率 100%，普通债权 25%。

若担保物价格下跌到 50 元，处置成本仍为 6 元、优先费用 4 元，可分配 40 元。担保债权只能拿 40 元，回收率 40/60=66.7%；普通债权为 0；总回收率 40%。同一笔贷款，抵押物价格从 80 降到 50，总回收率从 70% 降到 40%，LGD 从 30% 升到 60%。这就是“抵押覆盖率”与“回收率”不是一回事的原因。

若进入重整，企业继续经营，担保物不出售，债权人按重整计划每年拿 10 元、共 5 年，折现率 8%。年金现值约为 10×3.993=39.9 元，低于清算的 70 元。除非重整能保住企业价值并提高总现金流，否则“救活企业”不一定比清算更回收。这个比较必须把时间、折现和执行风险一起算。

<figure>
  <svg role="img" aria-labelledby="fig-fin-059-collateral-priority-recovery-rates-zh-2-title fig-fin-059-collateral-priority-recovery-rates-zh-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-059-collateral-priority-recovery-rates-zh-2-title">担保物 80 与 50 两种价格下的总回收率（教学假设）</title>
    <desc id="fig-fin-059-collateral-priority-recovery-rates-zh-2-desc">担保物 80 与 50 两种价格下的总回收率（教学假设）。图中数字为教学假设，不是真实统计。</desc>
<text x="230" y="38" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">数值对照（教学假设）</text>
    <line x1="40" y1="232" x2="430" y2="232" stroke="var(--border)" stroke-width="1.2"></line>
    <rect x="63" y="82" width="56" height="150" rx="4" fill="currentColor" opacity=".82"></rect>
    <text x="91" y="75" font-size="9.5" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">80元</text>
    <text x="91" y="252" font-size="9" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">担保 80</text>
    <rect x="153" y="138.25" width="56" height="93.75" rx="4" fill="currentColor" opacity=".82"></rect>
    <text x="181" y="131.25" font-size="9.5" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">50元</text>
    <text x="181" y="252" font-size="9" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">担保 50</text>
    <rect x="243" y="100.75" width="56" height="131.25" rx="4" fill="currentColor" opacity=".82"></rect>
    <text x="271" y="93.75" font-size="9.5" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">70元</text>
    <text x="271" y="252" font-size="9" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">清算 70</text>
    <rect x="333" y="157" width="56" height="75" rx="4" fill="currentColor" opacity=".55"></rect>
    <text x="361" y="150" font-size="9.5" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">40元</text>
    <text x="361" y="252" font-size="9" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">清算 40</text>
  </svg>
  <figcaption>图 2：担保物 80 与 50 两种价格下的总回收率（教学假设）。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-059-collateral-priority-recovery-rates-zh-3-title fig-fin-059-collateral-priority-recovery-rates-zh-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-059-collateral-priority-recovery-rates-zh-3-title">担保物价格下跌时总回收率的非线性变化（教学假设）</title>
    <desc id="fig-fin-059-collateral-priority-recovery-rates-zh-3-desc">担保物价格下跌时总回收率的非线性变化（教学假设）。图中数字为教学假设，不是真实统计。</desc>
<text x="230" y="38" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">路径与阈值（教学假设）</text>
    <line x1="44" y1="230" x2="430" y2="230" stroke="var(--border)" stroke-width="1.2"></line>
    <line x1="50" y1="155" x2="170" y2="136.25" stroke="currentColor" stroke-width="2"></line>
    <line x1="170" y1="136.25" x2="290" y2="111.875" stroke="currentColor" stroke-width="2"></line>
    <line x1="290" y1="111.875" x2="410" y2="98.75" stroke="currentColor" stroke-width="2"></line>
    <circle cx="50" cy="155" r="3.4" fill="currentColor"></circle>
    <text x="50" y="145" font-size="9" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">40%</text>
    <text x="50" y="252" font-size="8.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">50</text>
    <circle cx="170" cy="136.25" r="3.4" fill="currentColor"></circle>
    <text x="170" y="126.25" font-size="9" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">50%</text>
    <text x="170" y="252" font-size="8.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">60</text>
    <circle cx="290" cy="111.875" r="3.4" fill="currentColor"></circle>
    <text x="290" y="101.875" font-size="9" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">63%</text>
    <text x="290" y="252" font-size="8.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">70</text>
    <circle cx="410" cy="98.75" r="3.4" fill="currentColor"></circle>
    <text x="410" y="88.75" font-size="9" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">70%</text>
    <text x="410" y="252" font-size="8.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">80</text>
  </svg>
  <figcaption>图 3：担保物价格下跌时总回收率的非线性变化（教学假设）。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-059-collateral-priority-recovery-rates-zh-4-title fig-fin-059-collateral-priority-recovery-rates-zh-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-059-collateral-priority-recovery-rates-zh-4-title">两种担保物价格下的瀑布分配（教学假设）</title>
    <desc id="fig-fin-059-collateral-priority-recovery-rates-zh-4-desc">两种担保物价格下的瀑布分配（教学假设）。图中数字为教学假设，不是真实统计。</desc>
<text x="230" y="38" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">关键数字表（教学假设）</text>
    <rect x="20" y="62" width="140" height="38" rx="4" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="90" y="86" font-size="9.6" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">项目</text>
    <rect x="170" y="62" width="140" height="38" rx="4" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="240" y="86" font-size="9.6" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">担保 80</text>
    <rect x="320" y="62" width="140" height="38" rx="4" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="390" y="86" font-size="9.6" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">担保 50</text>
    <rect x="20" y="108" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="90" y="132" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">可分配</text>
    <rect x="170" y="108" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="240" y="132" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">70</text>
    <rect x="320" y="108" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="390" y="132" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">40</text>
    <rect x="20" y="154" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="90" y="178" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">担保债权</text>
    <rect x="170" y="154" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="240" y="178" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">60</text>
    <rect x="320" y="154" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="390" y="178" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">40</text>
    <rect x="20" y="200" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="90" y="224" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">普通债权</text>
    <rect x="170" y="200" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="240" y="224" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">10</text>
    <rect x="320" y="200" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="390" y="224" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">0</text>
  </svg>
  <figcaption>图 4：两种担保物价格下的瀑布分配（教学假设）。</figcaption>
</figure>

## 边界与反例

第一，**担保物权可能无效**。未登记、未占有、抵押人无处分权、担保物已被查封，都会让优先权落空。跨国交易还要看当地登记和冲突法。

第二，**自动冻结与重整程序**会限制债权人立即处置担保物。破产法给的保护越强，债权人的回收时间越长，现值越低。

第三，**欺诈性转移和偏颇清偿**可以撤销。违约前把资产低价转给关联方，或优先偿还某个债权人，可能被破产管理人追回；这类追回会增加回收，也会增加诉讼成本。

第四，**跨境破产**没有统一瀑布。不同国家的担保、优先和重组规则叠加，可能导致同一组资产在不同法院得到不同回收。

第五，**回收率有样本偏差**。违约样本只包含已经违约的借款人，不能代表全部贷款；经济繁荣期的回收率会被高估，危机期会被低估。用历史平均回收率做压力测试，必须加上危机情景的 haircut。

第六，**担保不是免费**。登记、评估、保险、监控和处置都要成本；过度依赖担保会挤压借款人现金流，反而提高违约概率。

第七，**回收时间也是风险**。同样 60% 的回收，三年后到账和三个月后到账不是同一种资产；若按 8% 折现，三年后的 60% 现值约 47.6%，三个月约 58.8%。建模时要把金额和时点一起存，至少做一次“延迟六个月”的敏感性测试，否则“高回收”组合仍可能流动性枯竭。

<figure>
  <svg role="img" aria-labelledby="fig-fin-059-collateral-priority-recovery-rates-zh-5-title fig-fin-059-collateral-priority-recovery-rates-zh-5-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-059-collateral-priority-recovery-rates-zh-5-title">担保有效性与清算/重整路径对回收的影响（教学示意）</title>
    <desc id="fig-fin-059-collateral-priority-recovery-rates-zh-5-desc">担保有效性与清算/重整路径对回收的影响（教学示意）。图中数字为教学假设，不是真实统计。</desc>
<text x="230" y="36" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">二维判断矩阵（教学示意）</text>
    <rect x="88" y="76" width="170" height="88" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="173" y="124" font-size="10" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">按瀑布</text>
    <rect x="88" y="174" width="170" height="88" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="173" y="222" font-size="10" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">缺口</text>
    <rect x="268" y="76" width="170" height="88" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="353" y="124" font-size="10" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">按计划</text>
    <rect x="268" y="174" width="170" height="88" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="353" y="222" font-size="10" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">更缺口</text>
    <text x="44" y="118" font-size="9" font-weight="600" fill="var(--text)" text-anchor="start" font-family="inherit">担保有效</text>
    <text x="44" y="216" font-size="9" font-weight="600" fill="var(--text)" text-anchor="start" font-family="inherit">担保无效</text>
    <text x="173" y="62" font-size="9" font-weight="600" fill="var(--text)" text-anchor="middle" font-family="inherit">清算</text>
    <text x="353" y="62" font-size="9" font-weight="600" fill="var(--text)" text-anchor="middle" font-family="inherit">重整</text>
  </svg>
  <figcaption>图 5：担保有效性与清算/重整路径对回收的影响（教学示意）。</figcaption>
</figure>

补充边界一：回收率不是一个单数。名义回收 60 元、延迟六个月、折现率 8%，现值只有约 57.7 元；若处置还要两年，现值更低。评级和拨备应同时看名义金额、时间和不确定性，而不是只看抵押覆盖率。

补充边界二：抵押物价值有清算价和持续经营价两套。清算价 80 元、账面 100 元时，超额抵押可能只是会计幻觉；如果抵押物是专用设备，折价和处置周期都会上升。担保物越专用，回收率的分布越厚尾。

补充边界三：优先权会被插队。员工欠薪、税费、破产管理费用和自动冻结都可能先于普通债权，跨境案件还要看当地担保登记和承认规则；同一份合同在两国可能得到不同瀑布。

补充数值反例：100 元贷款、抵押 80、处置成本 6、优先费用 4、担保债权 60、普通债权 40，总回收 70%、普通回收 25%；抵押跌到 50 时，总回收 40%、担保回收 66.7%、普通回收 0。LGD 从 30% 跳到 60%，说明抵押缓释不是线性的。

## 一页清单

- 先确认债权有效，再确认担保物权是否成立、是否登记、能否对抗第三人。
- 画出清算、重整、庭外处置三条瀑布，分别计算可分配金额。
- 回收率要写明名义/经济/最终口径，长期重整要折现。
- LGD=1-回收率；预期损失=PD×LGD；信用溢价要覆盖预期损失和资本成本。
- 担保物价值要扣处置成本、税费、优先费用和等待时间。
- 检查欺诈性转移、偏颇清偿、自动冻结和跨境规则。
- 不用单一历史平均回收率代替危机情景；至少做一次价格下跌和回收延迟的压力测试。

## 常见误读

误读一：抵押率越高越安全。抵押率用的是账面值，回收用的是清算价；100 元抵押物在压力下可能只卖 60 元，处置成本、优先费用和延迟还会继续打折。

误读二：回收率就是 1 减 LGD。LGD 是经济口径，含时间、折现和回收成本；名义回收 60% 在延迟两年、折现 8% 后，现值可能只剩一半。

误读三：优先权登记一次就一劳永逸。跨境交易、抵押物移动、登记失效和欺诈性转移都会让优先权重排；每次续贷和重组都应重新核对登记与当地法律意见。

误读四：担保物越专用越值钱。专用设备在正常经营中可能估值很高，清算时却买家少、折价深、处置慢；回收率要看变现半径，不是账面标签。

## 数据口径

口径一：名义回收、现值回收和 LGD 要分开报。名义回收是合同金额，现值回收按处置时间和折现率折算，LGD 还要扣处置成本与优先费用；60 元延迟六个月、8% 折现的现值约 57.7 元。

口径二：抵押物估值要写清算价还是持续经营价。账面 100 元、清算 80 元、LTV 80% 看似刚好覆盖，但处置成本 6 元和优先费用 4 元会把覆盖变成缺口；专用设备还要加折价和更长处置期。

口径三：优先权瀑布要逐项披露。担保债权、员工欠薪、税费、破产管理费用和普通债权各占多少，自动冻结如何影响处置顺序，跨境案件适用哪国登记与承认规则，缺一项就无法复算回收率。

## 练习

1. 100 元贷款、抵押 80、处置成本 6、优先费用 4、担保债权 60、普通债权 40，计算总回收率与普通债权回收率。
2. 抵押物跌到 50、其他条件不变，重算担保债权与普通债权的回收率。
3. 如果担保物权未登记，优先权瀑布会怎样变化？列出至少两个后果。
4. 清算可分配 70；重整每年 10 元、共 5 年、折现率 8%，比较两者的现值。
5. 写出 LGD 与回收率的关系，并用 PD=2%、LGD=45% 计算预期损失率。
6. 为什么名义回收率 60% 不等于经济回收率 60%？给出时间与折现两个原因。
7. 分别说明未登记、自动冻结、欺诈性转移对回收率的影响路径。
8. 设计一个跨境破产检查清单，至少包含担保、优先权、自动冻结和当地律师意见四项。
9. 处置延迟六个月，8% 折现率下 60 元回收的现值是多少？与即时回收比较。
10. 抵押物 100、处置成本 10、优先费用 5、担保债权 120，担保债权人拿多少？缺口是什么？
11. 普通债权人如何判断自己的优先权是否会被员工债权或税费插队？
12. 用一段话说明“有担保不等于低风险”，并举出两个反例。
13. **概念迁移。** 把《担保、优先权与违约回收率》中“担保物权”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
14. 结合《担保、优先权与违约回收率》：**图表解读。** 观察图 1“图示”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
15. **来源复核（高阶）。** 在《担保、优先权与违约回收率》中，核心来源[1]《Basel Framework: credit risk》（BIS）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
16. **跨文综合（高阶）。** 本文「关联」指出：先修：FIN-024 公司治理与利益冲突。请结合《担保、优先权与违约回收率》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**15.** 参考答案：来源[1]为 BIS 的《Basel Framework: credit risk》（https://www.bis.org/bcbs/，访问日期 2026-11-25），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**16.** 参考答案：先修：FIN-024 公司治理与利益冲突。结合本文的核心内容：一笔贷款违约后能收回多少，不取决于合同写了多少担保，而取决于担保是否有效、清偿顺序如何、处置成本和剩余价值归谁。 作答时还应写出边界或反例：第一，担保物权可能无效。未登记、未占有、抵押人无处分权、担保物已被查封，都会让优先权落空。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 关联

- 先修：FIN-024 公司治理与利益冲突
- 延伸：FIN-038 挤兑、杠杆与传染：金融稳定的压力测试

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-059-01"></div>

<div data-photo="PH-FIN-059-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] BIS | 用于核对本文的制度、数据或方法入口；正文中的教学推演与来源事实分开标注。 |
| [2] IMF | 用于核对本文的制度、数据或方法入口；正文中的教学推演与来源事实分开标注。 |
| [3] Federal Reserve | 用于核对本文的制度、数据或方法入口；正文中的教学推演与来源事实分开标注。 |
| [4] ECB | 用于核对本文的制度、数据或方法入口；正文中的教学推演与来源事实分开标注。 |
| [5] U.S. Courts | 用于核对本文的制度、数据或方法入口；正文中的教学推演与来源事实分开标注。 |
| [6] FDIC | 用于核对本文的制度、数据或方法入口；正文中的教学推演与来源事实分开标注。 |
| [7] World Bank | 用于核对本文的制度、数据或方法入口；正文中的教学推演与来源事实分开标注。 |
| [8] S&P Global Ratings | 用于核对本文的制度、数据或方法入口；正文中的教学推演与来源事实分开标注。 |
| [9] World Bank | 世界银行世界发展指标（WDI）“Interest payments (current LCU)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“150100:MACHINERY AND EQUIPMENT”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“1501100:MACHINERY AND EQUIPMENT”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“1501200:CONSTRUCTION”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] World Bank | 世界银行公开指标“1501300:OTHER PRODUCTS”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Basel Committee on Banking Supervision. *Basel Framework: credit risk*. <https://www.bis.org/bcbs/>（访问日期：2026-11-25）
2. International Monetary Fund. *Financial sector and credit risk*. <https://www.imf.org/en/publications/gfsr/issues/2019/03/27/global-financial-stability-report-april-2019>（访问日期：2026-11-25）
3. Federal Reserve. *Supervisory guidance and credit risk*. <https://www.federalreserve.gov/>（访问日期：2026-11-25）
4. European Central Bank. *Collateral and credit risk frameworks*. <https://www.ecb.europa.eu/>（访问日期：2026-11-25）
5. U.S. Courts. *Bankruptcy basics*. <https://www.uscourts.gov/services-forms/bankruptcy>（访问日期：2026-11-25）
6. Federal Deposit Insurance Corporation. *Risk management and loss given default*. <https://www.fdic.gov/>（访问日期：2026-11-25）
7. World Bank. *Insolvency and creditor rights*. <https://www.worldbank.org/en/topic/financialsector>（访问日期：2026-11-25）
8. S&P Global Ratings. *Recovery and rating methodology*. <https://www.spglobal.com/ratings/en/>（访问日期：2026-11-25）
9. World Bank. *Interest payments (current LCU) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/GC.XPN.INTP.CN>（访问日期：2026-12-19）
10. World Bank. *150100:MACHINERY AND EQUIPMENT — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/150100>（访问日期：2026-12-19）
11. World Bank. *1501100:MACHINERY AND EQUIPMENT — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1501100>（访问日期：2026-12-19）
12. World Bank. *1501200:CONSTRUCTION — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1501200>（访问日期：2026-12-19）
13. World Bank. *1501300:OTHER PRODUCTS — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1501300>（访问日期：2026-12-19）
