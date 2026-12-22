---
lang: zh-CN
title: 合约、专用资产与组织边界：交易成本的价格账
slug: contracts-specific-assets-organizational-boundaries
summary: >-
  市场、长期合约和企业内部组织不是三种意识形态，而是三套处理交易成本的办法。专用资产越高，签约双方越容易被“锁定”，事前投资就越可能被事后重新谈判侵蚀；把签约、监督、执行和官僚成本放在同一张账上，才能判断一项交易该放在市场、合约还是企业里。
---


## 定义

**交易成本**（transaction cost）是寻找交易对象、谈判条款、监督履约和处理争议的成本。**资产专用性**（asset specificity）指一项投资在特定关系中价值很高、转到别处价值很低的程度；例如只为一家汽车厂开模的零件、只服务一个客户的定制软件、只连接一座矿山的铁路。**准租金**（quasi-rent）是资产在当前关系中的价值与次优用途价值之差；它测量的是关系一旦中断，投资方会损失多少。**组织边界**（organizational boundary）决定一项交易由市场现货、长期合约、合资/联盟还是企业内部层级来完成[1]。

本文不讨论“企业越大越好”或“市场越自由越好”，而是把组织选择写成一笔可计算的成本比较：什么时候市场便宜，什么时候合约能省事，什么时候内部化更划算，以及这些答案在什么条件下失效。

## 直觉

设想一家零件厂要为整车厂生产一种专用模具。模具投下去以后，只能给这家整车厂用；换客户要重新改造，残值很低。这时，整车厂在合同重新谈判时就有了议价优势：零件厂已经投入，退出会损失惨重，整车厂可以要求降价、延长账期或增加配套服务。零件厂预见到这一点，事前就可能少投资、推迟投资，或者要求更高的合同价格来补偿风险。

如果双方能写出一份把所有可能情况都规定清楚的合同，问题就小；但未来需求、技术规格、质量争议很难全部预见。于是选择变成：用现货市场（灵活但容易被终止）、用长期合约（稳定但需要监督和救济）、还是把零件厂买下来（用内部命令替代谈判，但增加官僚成本和管理层级）。组织边界不是“谁更道德”，而是哪一种治理方式把签约、监督、执行和剩余控制权的成本压得更低。

## 正式表达

设某项资产在当前关系中的价值为 \(V_s\)，在次优用途中的价值为 \(V_a\)，则准租金为：

\[
Q=V_s-V_a
\]

若事后发生机会主义重新谈判的概率为 \(p\)，投资方预期损失的准租金为：

\[
H=pQ
\]

市场治理的总成本可以写成“签约与监督成本 + 预期套牢损失”：

\[
M(k)=m_0+h k
\]

其中 \(k\) 是资产专用性，\(m_0\) 是基础签约成本，\(h\) 是每单位专用性带来的谈判与套牢成本。企业内部层级治理的成本写成：

\[
G(k)=f+v k
\]

其中 \(f\) 是建立层级、预算、人事和内部协调的固定成本，\(v\) 是每单位专用性增加的内部协调成本。令两者相等，得到组织边界：

\[
k^*=\frac{f-m_0}{h-v}
\]

当 \(k<k^*\) 时市场治理更便宜；当 \(k>k^*\) 时层级治理更便宜；当 \(h\le v\) 时市场成本不会随专用性更快上升，边界不存在，市场始终更便宜（本文推导）。

合约执行还取决于救济能否真正落地。设违约金为 \(D\)，胜诉并执行的概率为 \(\pi\)，诉讼成本为 \(C_L\)，则守约方预期净回收为：

\[
E=\pi D-C_L
\]

只有 \(E>0\) 时才值得起诉；若执行概率太低或诉讼成本太高，合同里的违约金只是纸面数字。这个条件把“法律条文”与“实际履约”区分开：纸面权利不等于可执行权利[2]。

## 适用条件

1. 资产专用性必须可观察、可度量；若专用性只是主观感受，组织比较就缺少可靠刻度（本文判断）。
2. 合同不可能完全预见未来；技术变化快、需求波动大时，合同缺口更大，关系型治理和内部化的相对优势上升[1]。
3. 法院、仲裁和行业规范决定合约能否执行；执行成本高时，书面违约金的威慑力会被削弱[2]。
4. 谈判力量不对称会改变准租金的分配；同一笔专用投资，在双方势均力敌和一方高度依赖时，结果不同[2]。
5. 声誉、重复交易和社区规范可以替代部分正式合同，但它们只在关系可持续、信息可传播时有效[1]。
6. 合作社、互助组织和非营利组织的目标不只是利润；它们可能用成员控制替代资本控制，但也会带来治理和融资成本[3]。

## 例子与计算

假设零件厂为整车厂投入 100 万元建设专用模具。模具在当前关系中的价值为 140 万元，在次优用途中的价值为 90 万元，则准租金为：

\[
Q=140-90=50\text{ 万元}
\]

若事后重新谈判概率为 40%，预期套牢损失为：

\[
H=0.4\times50=20\text{ 万元}
\]

组织成本方面，设市场治理为 \(M(k)=8+0.6k\)，层级治理为 \(G(k)=38+0.2k\)，单位均为万元，\(k\) 以 0 到 100 的专用性指数表示。令两者相等：

\[
k^*=\frac{38-8}{0.6-0.2}=75
\]

| 专用性指数 | 市场治理成本 | 层级治理成本 | 较低成本的组织 |
| ---: | ---: | ---: | --- |
| 50 | 38 万元 | 48 万元 | 市场 |
| 90 | 62 万元 | 56 万元 | 企业内部 |

在 \(k=50\) 时，市场治理成本 38 万元，低于层级治理的 48 万元；在 \(k=90\) 时，市场治理成本 62 万元，高于层级治理的 56 万元。边界在 75 附近。以上数字为教学假设，不是某家企业的实际财务数据。

合约救济方面，设违约金 30 万元、执行概率 60%、诉讼成本 8 万元：

\[
E=0.6×30-8=10\text{ 万元}
\]

预期净回收 10 万元，守约方值得起诉。若执行概率降到 20%，则 \(E=0.2×30-8=-2\) 万元，起诉不划算；此时合同需要担保、仲裁或关系型治理来补足执行。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-contract-mech-title fig-contract-mech-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-contract-mech-title">专用资产到治理模式的机制链</title>
    <desc id="fig-contract-mech-desc">专用投资形成准租金，准租金带来套牢风险；套牢风险提高市场治理成本，当专用性超过临界点后，企业内部层级治理更便宜。教学机制图。</desc>
    <rect x="14" y="44" width="132" height="78" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="26" y="68" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">专用资产投入</text>
    <text x="26" y="90" font-size="10" fill="var(--muted)" font-family="inherit">只服务一个关系</text>
    <text x="26" y="108" font-size="10" fill="var(--muted)" font-family="inherit">转用途价值很低</text>
    <rect x="164" y="44" width="132" height="78" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="68" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">形成准租金</text>
    <text x="176" y="90" font-size="10" fill="var(--muted)" font-family="inherit">当前价值 140 万元</text>
    <text x="176" y="108" font-size="10" fill="var(--muted)" font-family="inherit">次优价值 90 万元</text>
    <rect x="314" y="44" width="132" height="78" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="326" y="68" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">套牢与重新谈判</text>
    <text x="326" y="90" font-size="10" fill="var(--muted)" font-family="inherit">概率 40%</text>
    <text x="326" y="108" font-size="10" fill="var(--muted)" font-family="inherit">预期损失 20 万元</text>
    <line x1="146" y1="83" x2="164" y2="83" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="83" x2="314" y2="83" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="148" width="432" height="54" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="172" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">市场治理成本上升：签约、监督与套牢损失</text>
    <text x="28" y="192" font-size="10" fill="var(--muted)" font-family="inherit">M(k)=8+0.6k；专用性越高，市场越难锁定合作。</text>
    <rect x="14" y="220" width="432" height="54" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="28" y="244" font-size="10.5" fill="var(--text)" font-family="inherit">越过临界点改用层级：G(k)=38+0.2k</text>
    <text x="28" y="264" font-size="10" fill="var(--muted)" font-family="inherit">临界点 k*=75；内部命令替代重复谈判，但增加官僚成本。</text>
  </svg>
  <figcaption>图 1：专用资产到治理模式的机制链。专用投资形成准租金，准租金带来套牢风险；专用性越高，市场治理成本越高，超过临界点后企业内部层级更便宜。教学机制图，数字为假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-contract-example-title fig-contract-example-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-contract-example-title">市场与层级治理成本算例</title>
    <desc id="fig-contract-example-desc">专用性指数 50 时市场成本 38 万元、层级成本 48 万元；指数 90 时市场成本 62 万元、层级成本 56 万元；临界点在 75 附近。单位为万元，教学算例。</desc>
    <rect x="14" y="40" width="432" height="42" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="66" font-size="10.5" fill="var(--text)" font-family="inherit">成本函数：M(k)=8+0.6k；G(k)=38+0.2k；单位万元</text>
    <rect x="14" y="96" width="204" height="122" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="120" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">专用性指数 50</text>
    <text x="28" y="144" font-size="10" fill="var(--muted)" font-family="inherit">市场治理：38 万元</text>
    <text x="28" y="164" font-size="10" fill="var(--muted)" font-family="inherit">层级治理：48 万元</text>
    <text x="28" y="184" font-size="10" fill="var(--text)" font-family="inherit">市场更低，选择市场</text>
    <rect x="242" y="96" width="204" height="122" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="120" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">专用性指数 90</text>
    <text x="256" y="144" font-size="10" fill="var(--muted)" font-family="inherit">市场治理：62 万元</text>
    <text x="256" y="164" font-size="10" fill="var(--muted)" font-family="inherit">层级治理：56 万元</text>
    <text x="256" y="184" font-size="10" fill="var(--text)" font-family="inherit">层级更低，选择内部化</text>
    <text x="70" y="250" font-size="10" fill="var(--muted)" font-family="inherit">两条成本线在专用性 75 附近相等；低于 75 用市场，高于 75 用层级。</text>
    <text x="70" y="274" font-size="10" fill="var(--muted)" font-family="inherit">单位：万元、专用性指数；教学假设，不是企业实际报表。</text>
  </svg>
  <figcaption>图 2：市场与层级治理成本算例。专用性 50 时市场 38 万元、层级 48 万元；专用性 90 时市场 62 万元、层级 56 万元；临界点在 75 附近。单位为万元，数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-contract-compare-title fig-contract-compare-desc" viewBox="0 0 460 320" width="100%">
    <title id="fig-contract-compare-title">低专用性与高专用性的组织对比</title>
    <desc id="fig-contract-compare-desc">低专用性交易适合现货市场和短期合约，谈判成本低、退出容易；高专用性交易适合长期合约或内部化，以降低套牢和重新谈判。教学对比图。</desc>
    <rect x="14" y="38" width="204" height="160" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="62" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">低专用性</text>
    <text x="28" y="84" font-size="9.6" fill="var(--muted)" font-family="inherit">标准零件、通用软件、短周期服务</text>
    <rect x="32" y="104" width="168" height="34" rx="5" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="44" y="126" font-size="9.8" fill="var(--text)" font-family="inherit">现货市场：灵活、谈判成本低</text>
    <rect x="32" y="146" width="168" height="34" rx="5" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="44" y="168" font-size="9.8" fill="var(--text)" font-family="inherit">短期合约：按批次续签</text>
    <text x="28" y="192" font-size="9.6" fill="var(--muted)" font-family="inherit">套牢风险低，退出容易。</text>
    <rect x="242" y="38" width="204" height="160" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="62" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">高专用性</text>
    <text x="256" y="84" font-size="9.6" fill="var(--muted)" font-family="inherit">定制模具、专用管线、专属技能</text>
    <rect x="260" y="104" width="168" height="34" rx="5" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="272" y="126" font-size="9.8" fill="var(--text)" font-family="inherit">长期合约：担保、仲裁、关系治理</text>
    <rect x="260" y="146" width="168" height="34" rx="5" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="272" y="168" font-size="9.8" fill="var(--text)" font-family="inherit">内部化：命令、预算与统一所有权</text>
    <text x="256" y="192" font-size="9.6" fill="var(--muted)" font-family="inherit">套牢风险高，需要更强治理。</text>
    <rect x="14" y="238" width="432" height="58" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="262" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">组织形式的对比维度：专用性、合同缺口、执行成本、谈判力量</text>
    <text x="28" y="282" font-size="10" fill="var(--muted)" font-family="inherit">没有一种组织形式在所有交易中都便宜；临界点随交易特征移动。</text>
  </svg>
  <figcaption>图 3：低专用性与高专用性的组织对比。低专用性适合现货与短期合约；高专用性适合长期合约、担保仲裁或内部化。教学对比图，不对应具体企业。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-contract-boundary-title fig-contract-boundary-desc" viewBox="0 0 460 340" width="100%">
    <title id="fig-contract-boundary-title">组织边界的六个适用条件</title>
    <desc id="fig-contract-boundary-desc">检查专用性能否度量、合同缺口多大、法院执行是否可靠、谈判力量是否对称、声誉能否替代合同、组织目标是否只有利润；任一项改变，市场与层级的比较都会变。教学边界清单。</desc>
    <rect x="14" y="34" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="58" font-size="10.3" fill="var(--text)" font-family="inherit">1. 专用性能度量吗？主观专用性缺少可靠刻度</text>
    <rect x="14" y="80" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="104" font-size="10.3" fill="var(--text)" font-family="inherit">2. 合同缺口有多大？技术快变与需求波动会扩大缺口</text>
    <rect x="14" y="126" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="150" font-size="10.3" fill="var(--text)" font-family="inherit">3. 救济能执行吗？执行概率与诉讼成本决定违约金效力</text>
    <rect x="14" y="172" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="196" font-size="10.3" fill="var(--text)" font-family="inherit">4. 谈判力量对称吗？一方高度依赖会改变准租金分配</text>
    <rect x="14" y="218" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="242" font-size="10.3" fill="var(--text)" font-family="inherit">5. 声誉能替代合同吗？只在关系可持续、信息可传播时有效</text>
    <rect x="14" y="264" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="288" font-size="10.3" fill="var(--text)" font-family="inherit">6. 组织目标只有利润吗？合作社与非营利组织另有治理成本</text>
    <text x="28" y="326" font-size="10" fill="var(--muted)" font-family="inherit">六项都改变结论；组织边界不是一次性选择，会随技术和关系变化。</text>
  </svg>
  <figcaption>图 4：组织边界的六个适用条件。专用性度量、合同缺口、救济执行、谈判力量、声誉与组织目标会改变市场与层级的比较；教学边界清单，不是企业法务意见。</figcaption>
</figure>

## 常见误解

**“内部化一定省交易成本。”** 内部化把外部谈判变成内部命令，但增加了预算、人事、协调和代理成本。只有当专用性高到市场治理的套牢损失超过官僚成本时，内部化才更便宜[1]。

**“合同写了违约金就一定能执行。”** 违约金只是纸面权利；执行概率低、诉讼成本高或对方没有可执行资产时，守约方的预期回收可能为负[2]。

**“合作社没有交易成本。”** 合作社用成员控制替代资本控制，可以减少某些套牢，但成员异质、决策程序和融资约束会带来另一组治理成本[3]。

### 决策单：交易成本与资产专用性、准租金、套牢与合约救济、市场、合约与层级的组织边界 怎么放进同一张表

这张单子不为《合约、专用资产与组织边界：交易成本的价格账》复述定义，而是把“交易成本与资产专用性”“准租金、套牢与合约救济”“市场、合约与层级的组织边界”摆到同一张桌面上。这是概念文，先把定义和边界钉住，不急着找政策结论。先写一句可检验的问题：在一个可观察的季度到一年内，交易成本与资产专用性的哪一种变化会让市场、合约与层级的组织边界改变？如果问题里没有约束、没有时间窗口，也没有可观察的结果，后面的排序都只是意见。

先钉住交易成本与资产专用性的口径。它是水平值、比率、指数还是名义金额？分母是产出、人口、资产还是交易量，基期是哪一年，和准租金、套牢与合约救济的边界在哪里？““内部化一定省交易成本。””这类说法通常不是事实错误，而是把两个口径压进同一个词；先把分母写出来，再谈高低。

接着写准租金、套牢与合约救济与市场、合约与层级的组织边界的关系。先发生的是一组决策，再经过价格、数量或制度中介，最后才落到本文关心的结果。每一步都要写清“谁在什么约束下改了什么、隔多久能看到”，不能只画一条没有节点的箭头。

ECO-047｜然后把正文算例放回同一张表：先抄下原始数值、单位和基期，按同一口径复算一次，再改一个参数看结果是否翻转。若算出来的方向和正文相反，先检查分母和时点，不要急着改结论；若换一组参数就翻转，把翻转点记在边界栏。

ECO-047｜最后写反证。若交易成本与资产专用性上升而市场、合约与层级的组织边界没有按预期变化，可能是准租金、套牢与合约救济被制度、时滞或测量误差挡住了；若算例里的关键数值越过临界点，原来的排序就应降级为情景判断。

ECO-047｜再把制度放回来。交易成本与资产专用性不是自然常数，它的统计口径、覆盖范围和执行规则都随制度变；同样的数字在不同规则下会对应不同激励。跨市场比较前，先确认分子、分母和规则是不是同一套，否则只能并列展示，不能排高低。

ECO-047｜如果只能保留一行，就保留市场、合约与层级的组织边界的阈值：写出一个可观察的数值或日期，说明什么结果会让你改写判断。其余解释可以压缩，这一行不能省；它决定了这张单子是决策工具，还是事后总结。

ECO-047｜这张单子不是一次性作业。每读到一个新数字，就回到“交易成本与资产专用性”或“市场、合约与层级的组织边界”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

ECO-047｜存档时把《合约、专用资产与组织边界：交易成本的价格账》的“交易成本与资产专用性”与“市场、合约与层级的组织边界”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

ECO-047｜来源怎么用：完整出处见文末来源。这条来自Oliver E. Williamson，只能支撑对应的定义或口径，不能替代正文算例。引用时把作者、标题、年份和访问日期写全，别把背景来源当成证据。

## 关联

- 与 **ECO-031 法律组织与比较经济** 的关系：母文给出法律激励、组织与制度比较的总体框架；本文把专用资产、准租金、合约救济和组织边界写成可计算的价格账。
- 与 **ECO-034 信息不对称、信号与机制设计** 的关系：套牢问题的一部分来自信息不对称和不可观察的投入；机制设计可以提供信号、抵押和分阶段合约。
- 与 **ECO-041 关税、配额与贸易协定** 的关系：跨境合约和贸易协定同样要处理承诺与执行，但国家间没有统一的高一级法院，救济机制不同。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. 概念辨别：准租金与利润有什么区别？为什么专用资产会让投资方面临套牢风险？
2. 计算：某项专用投资在当前关系中价值 180 万元、次优用途价值 120 万元，重新谈判概率 30%。准租金和预期套牢损失各是多少？若概率降到 15%，损失变成多少？
3. 适用条件：一家企业准备把供应商内部化。请列出三项需要先核对的条件，并说明为什么“交易成本高”本身不足以证明内部化更好。
4. 用 100 字说明“合约、专用资产与组织边界：交易成本的价格账”里的核心指标，必须写出分母和单位。
5. 把“交易成本与资产专用性”与“准租金、套牢与合约救济”各写成一个可观察变量，并指出二者的时间差。
6. 给“市场、合约与层级的组织边界”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《合约、专用资产与组织边界：交易成本的价格账》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《合约、专用资产与组织边界：交易成本的价格账》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《合约、专用资产与组织边界：交易成本的价格账》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **来源对比。** 比较来源[1]《Transaction-Cost Economics: The Governance of Contractual Relations》与来源[2]对同一事件的处理：它们的口径、时间范围或侧重点有何差异？哪一项差异会改变你的判断？
11. **概念迁移。** 把《合约、专用资产与组织边界：交易成本的价格账》中“交易成本与资产专用性”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
12. **来源复核（高阶）。** 在《合约、专用资产与组织边界：交易成本的价格账》中，核心来源[1]《Transaction-Cost Economics: The Governance of Contractual Relations》（Journal of Law and Economics 22(2), Uni…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：与 ECO-031 法律组织与比较经济 的关系：母文给出法律激励、组织与制度比较的总体框架；本文把专用资产、准租金、合约救济和组织边界写成可计算的价格账。请结合《合约、专用资产与组织边界：交易成本的价格账》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**12.** 参考答案：来源[1]为 Journal of Law and Economics 22(2), University of Chicago Press 的《Transaction-Cost Economics: The Governance of Contractual Relations》（https://doi.org/10.1086/466942，访问日期 2026-11-24），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：与 ECO-031 法律组织与比较经济 的关系：母文给出法律激励、组织与制度比较的总体框架；本文把专用资产、准租金、合约救济和组织边界写成可计算的价格账。结合本文的核心内容：交易成本（transaction cost）是寻找交易对象、谈判条款、监督履约和处理争议的成本。 作答时还应写出边界或反例：资产专用性必须可观察、可度量；若专用性只是主观感受，组织比较就缺少可靠刻度（本文判断）。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-047-01"></div>

<div data-photo="PH-ECO-047-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Journal of Law and Economics 22(2), University of Chicago Press | 用于核对交易成本经济学把资产专用性、机会主义与治理结构放在同一分析框架，并区分市场、混合与层级治理；正文的准租金、套牢概率和成本函数为本文教学表达。 |
| [2] World Bank | 用于核对有效治理需要可信承诺、协调与合作，法律的实际作用取决于权力关系、执行能力与社会规范；正文不把某一国司法效率写成统计。 |
| [3] International Cooperative Alliance | 用于核对合作社是成员自愿联合、共同拥有和民主控制的企业，成员控制与资本控制的目标不同；正文不把合作社写成没有治理成本的组织。 |
| [4] IMF | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Net foreign assets (current LCU)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Net investment in nonfinancial assets (current LCU)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Net investment in nonfinancial assets (% of GDP)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Prevalence of anemia among women of reproductive age (% of women ages 15-49)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Prevalence of anemia among children (% of children ages 6-59 months)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Oliver E. Williamson, *Transaction-Cost Economics: The Governance of Contractual Relations*, *Journal of Law and Economics* 22(2), 1979. https://doi.org/10.1086/466942
2. World Bank, *World Development Report 2017: Governance and the Law*. https://www.worldbank.org/en/publication/wdr2017
3. International Cooperative Alliance, *Cooperative Identity, Values & Principles*. https://www.ica.coop/en/cooperatives/cooperative-identity
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm>（访问日期：2026-11-25）
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
7. World Bank. *Net foreign assets (current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/FM.AST.NFRG.CN>（访问日期：2026-12-19）
8. World Bank. *Net investment in nonfinancial assets (current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.NFN.TOTL.CN>（访问日期：2026-12-19）
9. World Bank. *Net investment in nonfinancial assets (% of GDP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.NFN.TOTL.GD.ZS>（访问日期：2026-12-19）
10. World Bank. *Prevalence of anemia among women of reproductive age (% of women ages 15-49) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.ANM.ALLW.ZS>（访问日期：2026-12-19）
11. World Bank. *Prevalence of anemia among children (% of children ages 6-59 months) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.ANM.CHLD.ZS>（访问日期：2026-12-19）
