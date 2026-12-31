---
lang: zh-CN
title: 披露、适当性与利益冲突：监管的三本账
slug: disclosure-suitability-and-conflicts-of-interest
summary: >-
  金融监管不只是“多写几张表格”。披露解决信息不对称，适当性解决产品与客户的匹配，利益冲突解决“谁替谁做决定”。三本账各管一段，不能互相替代；把客户资产、市场诚信和机构激励放在同一张表上，才能判断一条规则是否真的保护了投资者。
---

## 定义

**披露**（disclosure）要求发行人或中介向投资者提供决定所需的信息；**适当性**（suitability）要求推荐的产品与客户的财务目标、风险承受能力和经验相匹配；**利益冲突**（conflicts of interest）是机构、员工或关联方利益与客户利益不一致的情形[2]。

**客户资产保护**要求客户证券或资金与机构自有资产分离、妥善保管并定期核对；**市场诚信**要求交易、报价和披露不涉及操纵、虚假陈述或滥用信息[1]。

## 直觉

监管像三家不同的账房：第一家管“你看不看得懂”，第二家管“这东西适不适合你”，第三家管“卖东西的人有没有把自己的利益塞进你的决定”。三家账房不能合并，因为信息披露得再清楚，也不代表高风险产品适合退休老人；产品再适合，也不代表机构可以把客户资产挪去自营。

把三本账混在一起，常见的后果是“合规形式主义”：表格填了，风险没被理解；风险测评做了，销售激励仍把客户推向高佣金产品；客户资产托管了，但估值和对账没人看。

## 正式表达

预期违规成本可以写成：

$$
E[\text{cost}]=p\,F+R
$$

\(p\) 是被发现和处罚的概率，\(F\) 是罚款，\(R\) 是赔偿与整改成本。若考虑声誉损失 \(S\)，则：

$$
E[\text{cost}]=p\,(F+R+S)
$$

适当性可以写成一个三维匹配：

$$
\text{fit}=f(\text{风险承受},\ \text{期限},\ \text{流动性需求})
$$

| 监管账 | 解决的问题 | 典型工具 |
|---|---|---|
| 披露 | 信息不对称 | 招募书、风险揭示、费用表 |
| 适当性 | 产品与客户不匹配 | 风险测评、冷静期、销售限制 |
| 利益冲突 | 激励错位 | 隔离、禁止自营、关联交易披露 |
| 客户资产 | 挪用与混同 | 托管、对账、审计 |

## 适用条件

- 披露要可读、可比较、及时；堆砌法律术语不等于投资者理解。
- 适当性评估要独立于销售激励；由销售提成决定“适合”，评估就前提。
- 利益冲突要识别到具体人员、产品和关联方；只写“可能存在冲突”没有治理作用。
- 客户资产托管人要独立于投资管理人，并定期核对；托管不等于没有估值风险。
- 监管处罚要足够高且可执行；罚款上限高但发现概率低，预期成本仍可能很小。
- 跨境业务要同时满足本地牌照、披露和托管规则；母国合规不能自动替代东道国要求。

## 例子与计算

某机构销售高佣金产品，违规概率 20%，罚款 100 单位，赔偿 20 单位，声誉损失 30 单位。预期违规成本为 \(20\%×(100+20+30)=30\) 单位。若罚款上限提高到 200，但发现概率降到 5%，预期成本为 \(5\%×(200+20+30)=12.5\) 单位，反而更低。

| 项目 | 数值 | 说明 |
|---|---|---|
| 违规概率 | 20% | 被发现并处罚 |
| 罚款 | 100 | 监管处罚 |
| 赔偿 | 20 | 客户损失 |
| 声誉损失 | 30 | 业务与信任 |
| 预期成本 | 30 | 20%×150 |

若客户资产被混同，机构自营损失 40，客户资产 100 中只有 80 可追溯，客户缺口为 20。托管和对账的作用不是提高收益，而是把“机构失败”和“客户资产损失”分开。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-fin-039-1-title fig-fin-039-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-039-1-title">披露、适当性与利益冲突的三本账</title>
    <desc id="fig-fin-039-1-desc">披露信息 3 项，评估适当性 3 维，管理冲突 1 套。披露解决信息，适当性解决匹配，冲突规则解决激励；客户资产托管是第四道防线。单位：定性机制，数字为教学假设。 教学机制图。</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">E[cost]=p×(F+R+S)；fit=f(risk,horizon,liquidity)</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">披露信息</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">3 项</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">风险、费用、条款</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit"></text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">评估适当性</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">3 维</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">风险、期限、流动性</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit"></text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">管理冲突</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">1 套</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">隔离、禁止、披露</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit"></text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">三本账各管一段，不能互相替代</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">披露解决信息，适当性解决匹配，冲突规则解决激励；客户资产托管是第四道防线</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：定性机制，数字为教学假设</text>
  </svg>
  <figcaption>图 1：披露信息 3 项，评估适当性 3 维，管理冲突 1 套。披露解决信息，适当性解决匹配，冲突规则解决激励；客户资产托管是第四道防线。单位：定性机制，数字为教学假设。 教学机制图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-039-2-title fig-fin-039-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-039-2-title">预期违规成本算例</title>
    <desc id="fig-fin-039-2-desc">预期违规成本算例。基准情景：概率 20%，罚款 100，总成本 30；低发现率情景：Probability 5%，Fine 200，Total cost 12.5。罚款上限提高但发现概率下降，预期成本反而从 30 降到 12.5。单位：资金单位与百分比，数字为教学假设。 数字为教学假设。</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">E[cost]=20%×(100+20+30)=30</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">基准情景</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">概率</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">20%</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">罚款</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">100</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">总成本</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">30</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">低发现率情景</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">概率</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">5%</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">罚款</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">200</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">总成本</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">12.5</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">罚款上限提高但发现概率下降，预期成本反而从 30 降到 12.5</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：资金单位与百分比，数字为教学假设</text>
  </svg>
  <figcaption>图 2：预期违规成本算例。基准情景：概率 20%，罚款 100，总成本 30；低发现率情景：Probability 5%，Fine 200，Total cost 12.5。罚款上限提高但发现概率下降，预期成本反而从 30 降到 12.5。单位：资金单位与百分比，数字为教学假设。 数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-039-3-title fig-fin-039-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-039-3-title">披露与适当性的分工对比</title>
    <desc id="fig-fin-039-3-desc">披露与适当性的分工对比。披露：解决 信息不对称，时点 交易前，前提 信息过载；适当性：解决 产品匹配，时点 推荐时，前提 激励污染。披露让信息可得，适当性判断是否该卖；两者不能互相替代。单位：定性对比，数字为教学假设。 教学对比图。</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">披露</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">解决</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">信息不对称</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">时点</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">交易前</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">前提</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">信息过载</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">适当性</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">解决</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">产品匹配</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">时点</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">推荐时</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">前提</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">激励污染</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">披露让信息可得，适当性判断是否该卖；两者不能互相替代</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：定性对比，数字为教学假设</text>
  </svg>
  <figcaption>图 3：披露与适当性的分工对比。披露：解决 信息不对称，时点 交易前，前提 信息过载；适当性：解决 产品匹配，时点 推荐时，前提 激励污染。披露让信息可得，适当性判断是否该卖；两者不能互相替代。单位：定性对比，数字为教学假设。 教学对比图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-039-4-title fig-fin-039-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-039-4-title">监管三本账生效的6 个条件</title>
    <desc id="fig-fin-039-4-desc">监管三本账生效的6 个条件。披露可读；评估独立；冲突可识别；资产可分离；处罚可执行；跨境可协调。6 项缺一，规则可能只停留在纸面；是否真正保护投资者取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">先核对信息、激励、托管与执行</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">披露可读</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">关键风险突出</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">评估独立</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">不受佣金影响</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">冲突可识别</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">人员、产品、关联方</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">资产可分离</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">托管与对账</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">处罚可执行</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">发现概率与赔偿</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">跨境可协调</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">牌照与本地规则</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">6 项缺一，规则可能只停留在纸面；是否真正保护投资者取决于这些条件</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：条件清单，数字为教学假设</text>
  </svg>
  <figcaption>图 4：监管三本账生效的6 个条件。披露可读；评估独立；冲突可识别；资产可分离；处罚可执行；跨境可协调。6 项缺一，规则可能只停留在纸面；是否真正保护投资者取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</figcaption>
</figure>

## 常见误解

**“披露越多，投资者越安全。”** 披露解决信息可得性，不解决理解能力、适当性和激励错位；信息过载还会掩盖关键风险[3]。

**“客户签了风险揭示书，机构就没有责任。”** 签字不能替代适当性；产品明显不适合客户时，形式合规仍可能构成误导。

**“托管了就没有客户资产风险。”** 托管降低挪用风险，但估值、对账、次托管和跨境法律仍可能出问题[1]。

### 决策单：披露与信息不对称、适当性与投资者保护、利益冲突与客户资产 怎么放进同一张表

这张对账单先不写“划算”或“不划算”。读《披露、适当性与利益冲突：监管的三本账》时先问：现金流发生在哪一天，谁承担哪一段风险，“披露与信息不对称”和“适当性与投资者保护”是不是同一口径？这是概念文，先把定义和边界钉住，不急着找政策结论。

先写披露与信息不对称：名义还是实际、税前还是税后、年化还是期间值？分母是本金、资产还是收入？““披露越多，投资者越安全。””往往来自把两个分母混用；先把计息基数、费用收取方式和起息日写出来，再比较收益率。

接着写适当性与投资者保护与利益冲突与客户资产的关系：费率、期限、流动性或信用条件先改变哪一项现金流，再改变哪一个结果。对账单要按日期排，不能只按百分比排；同一天到账和隔两天到账，可能是两笔不同的交易。

FIN-039｜然后把正文现金流算例放回同一张表：先抄下日期、金额、计息基数和费用收取方式，按同一口径复算一次，再改一个参数看终值是否翻转。差一分钱也要找出它在哪一天；若费用按资产余额收取而不是按净利率扣，终值会再低一截。

FIN-039｜最后写反证：若费用换成按资产收取、若期限缩短、若信用利差走阔或流动性折价扩大，结论是否翻转？翻转点就是这只产品的边界，不是一句“长期看好”能替代的。

FIN-039｜再把税费和权利放进来。税会改变排序，费用会改变终值，提前赎回、罚息和担保条款会改变可执行性；同一张对账单上，名义收益、税后收益和可赎回价值必须分开写。

FIN-039｜如果只能保留一行，就保留利益冲突与客户资产的现金流日期和金额：哪一天进、哪一天出、违约时谁先承担。其余解释可以压缩，这一行不能省；它决定这笔交易能不能真的执行。

FIN-039｜这张单子不是一次性作业。每读到一个新数字，就回到“披露与信息不对称”或“利益冲突与客户资产”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

FIN-039｜存档时把《披露、适当性与利益冲突：监管的三本账》的“披露与信息不对称”与“利益冲突与客户资产”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

FIN-039｜来源怎么用：完整出处见文末来源。这条来自U.S. Securities and Exchange Commission, Division of Investment Management，只支撑产品定义或计算口径，不构成收益承诺。引用时把作者、标题、年份和访问日期写全，别把示例数字当成市场报价。

## 关联

- 继续读：资本监管、风险加权资产与损失吸收能力（FIN-087）。
- 与 **FIN-031 监管法律与伦理** 的关系：母文给出模块总框架；本文把「三本监管账各自解决什么问题，又在哪些条件下前提」单独拆开，落到可计算的例子和适用条件上。
- 与 **FIN-030 金融稳定** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「三本监管账各自解决什么问题，又在哪些条件下前提」。
- 与 **FIN-029 数字金融基础** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「三本监管账各自解决什么问题，又在哪些条件下前提」。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. 分账题：一家机构把高风险产品卖给退休客户，但披露文件齐全、客户也签了字。三本账中哪一本出了问题？为什么？
2. 成本题：违规概率 10%，罚款 200，赔偿 50，声誉损失 50。预期违规成本是多少？若概率降到 4%，结果如何？
3. 条件题：列出客户资产保护的三项关键控制，并说明托管银行为什么不能由投资管理人自己兼任。
4. 用 100 字说明“披露、适当性与利益冲突：监管的三本账”里的核心指标，必须写出分母和单位。
5. 把“披露与信息不对称”与“适当性与投资者保护”各写成一个可观察变量，并指出二者的时间差。
6. 给“利益冲突与客户资产”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《披露、适当性与利益冲突：监管的三本账》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《披露、适当性与利益冲突：监管的三本账》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《披露、适当性与利益冲突：监管的三本账》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **概念迁移。** 把《披露、适当性与利益冲突：监管的三本账》中“披露与信息不对称”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
11. **证据分级。** 从《披露、适当性与利益冲突：监管的三本账》中分别找出一个事实陈述、一个教学推演和一个反事实，说明三类判断各自需要什么证据才能成立。
12. **来源复核（高阶）。** 在《披露、适当性与利益冲突：监管的三本账》中，核心来源[1]《Staff Responses to Questions About the Custody Rule》（U.S. Securities and Exchange Commission）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：与 FIN-031 监管法律与伦理 的关系：母文给出模块总框架；本文把「三本监管账各自解决什么问题，又在哪些条件下前提」单独拆开，落到可计算的例子和适用条件上。请结合《披露、适当性与利益冲突：监管的三本账》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**12.** 参考答案：来源[1]为 U.S. Securities and Exchange Commission 的《Staff Responses to Questions About the Custody Rule》（https://www.sec.gov/divisions/investment/custody_faq_030510.htm，访问日期 2026-11-24），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：与 FIN-031 监管法律与伦理 的关系：母文给出模块总框架；本文把「三本监管账各自解决什么问题，又在哪些条件下前提」单独拆开，落到可计算的例子和适用条件上。结合本文的核心内容：披露（disclosure）要求发行人或中介向投资者提供决定所需的信息；适当性（suitability）要求推荐的产品与客户的财务目标、风险承受能力和经验相匹配；利益冲突（conflicts of interest）是机构、员工或关联方利益与客户利益不一致的情形[2]。 作答时还应写出边界或反例：披露要可读、可比较、及时；堆砌法律术语不等于投资者理解。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-039-01"></div>

<div data-photo="PH-FIN-039-02"></div>

<div data-photo="PH-FIN-039-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | 用于核对本文关于「披露、适当性与利益冲突」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [2] IOSCO | 用于核对本文关于「披露、适当性与利益冲突」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [3] CFA Institute | 用于核对本文关于「披露、适当性与利益冲突」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [4] BIS | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Interest payments (% of revenue)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“B-READY: Pillar 1: Regulatory Framework”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“CPIA business regulatory environment rating (1=low to 6=high)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“CPIA social protection rating (1=low to 6=high)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Coverage of social protection and labor programs (% of population)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. U.S. Securities and Exchange Commission, Division of Investment Management, *Staff Responses to Questions About the Custody Rule*, U.S. Securities and Exchange Commission. https://www.sec.gov/divisions/investment/custody_faq_030510.htm
2. International Organization of Securities Commissions, *Objectives and Principles of Securities Regulation*, IOSCO. https://www.iosco.org/library/pubdocs/pdf/IOSCOPD561.pdf
3. CFA Institute, *Code of Ethics and Standards of Professional Conduct*, CFA Institute. https://www.cfainstitute.org/-/media/documents/ethics-in-practice/code_of_ethics_and_standards_of_professional_conduct_2024.pdf
4. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/>（访问日期：2026-11-25）
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *Interest payments (% of revenue) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/GC.XPN.INTP.RV.ZS>（访问日期：2026-12-19）
8. World Bank. *B-READY: Pillar 1: Regulatory Framework — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.P1.RF>（访问日期：2026-12-19）
9. World Bank. *CPIA business regulatory environment rating (1=low to 6=high) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IQ.CPA.BREG.XQ>（访问日期：2026-12-19）
10. World Bank. *CPIA social protection rating (1=low to 6=high) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IQ.CPA.PROT.XQ>（访问日期：2026-12-19）
11. World Bank. *Coverage of social protection and labor programs (% of population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/per_allsp.cov_pop_tot>（访问日期：2026-12-19）
