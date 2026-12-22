---
lang: zh-CN
title: 托管与资产权利
slug: custody-and-asset-rights
summary: 托管把资产的保管、交收与记录交给专业机构，但不当然改变受益所有权；客户资产能否隔离、权利能否顺利行使，取决于账户结构、协议与适用法律。
---

## 定义

托管（custody）是为保管目的而持有客户的资金与证券，通常由合格托管人代为保管、执行交收与公司行动并提供记录。资产权利（asset rights）是受益所有人对资产的收益、投票、转让与求偿权。在美国 SEC 的投资顾问托管规则下，“托管”的判定更宽：直接或间接持有客户资金或证券，或有任何取得其占有的权限，都构成托管[1]；担任普通合伙人、受托人等身份通常也构成托管，而仅按客户书面授权在客户本人的账户之间划转的有限权限则不一定构成托管[2]。托管改变保管与控制，通常不改变受益所有权；归属由账户协议、登记与适用法律决定。

## 直觉

证券常以街名（street name，即以券商或名义持有人的名字登记在册）持有，客户是受益所有人，分红、投票与公司行动沿托管链传递。这一段是本文对常见持有结构的一般性说明：登记的 SEC 工作人员 FAQ 全文 66,093 字符中 street name 词面命中为 0，本轮没有读到定义街名的来源。若客户资产与托管人自有资产混同，破产时能否取回取决于当地法律与账户结构。

## 正式表达

托管链为：客户 → 投资管理人（指令）→ 合格托管人 → 子托管人/中央证券存管。关键是账户名义、授权与资产隔离（segregation of client assets）。份额对账可写成：

<div class="formula" role="math" aria-label="期末份额等于期初份额加买入减卖出加公司行动调整">Q_end = Q_begin + Q_buy - Q_sell + Q_action</div>

<div class="formula" role="math" aria-label="托管市值等于数量乘以价格">V = Q × P</div>

其中 `Q` 为份额（股数或其他持有单位），`P` 为单价（货币单位/份额），`V` 为市值（同一货币单位），`Q_action` 为拆股、并股等公司行动带来的份额调整。

## 适用条件与边界

1. **托管人不等于所有人。** 客户是受益所有人，托管人以客户名义或作为代理、受托人持有[1]。
2. **合格托管人有限定。** 美国 SEC 规则把合格托管人限定为 FDIC 承保存款的银行或储蓄机构、以客户账户持有客户资产的注册经纪交易商、以客户账户持有资产的注册期货佣金商（只涵盖客户资金以及与期货相关的证券），以及惯常代客持有金融资产、且把客户资产与自有资产分开的外国金融机构[1]。
3. **隔离有条件。** 客户资产须存放在只含该客户资产的单独账户，或只含投顾客户资产、以投顾作为代理或受托人名义开立的账户[1]；共同账户、子托管和跨境安排增加核对难度。
4. **权利传递有链条。** 分红、投票与公司行动受截止时间、费用和名义持有人规则影响——这是本文的经验性概括，登记的 SEC 工作人员 FAQ 全文不出现 corporate action 与 cut-off 词面。
5. **再质押与出借改变权利。** 保证金和证券借贷可能把所有权变为合同求偿权；报表与独立核查本身并不能保证资产存在——这两句同样是本文的一般性说明（该 FAQ 全文中 repledg、securities lending、guarantee 词面命中为 0）。该规则只约束在美国 SEC 注册（或应当注册）的投资顾问，并排除了若干情形——例如注册投资公司的账户、可用基金公司过户代理人代替合格托管人的共同基金份额，以及某些非公开发行的证券[1]。

## 例子与计算

以下为教学假设：股数为假设股数，金额单位为人民币元。客户期初持有 1,000 股，买入 200 股、卖出 100 股，随后 2 拆 1（1 股拆成 2 股）：

- 拆股前：`1,000 + 200 - 100 = 1,100` 股；拆股后：`1,100 × 2 = 2,200` 股。
- 拆股后每股派息 0.50 元：`2,200 × 0.50 = 1,100` 元。
- 若报表仍写 1,100 股，与托管人记录相差 `2,200 - 1,100 = 1,100` 股，应按交易与公司行动记录核对。

按假设的一股一票，2,200 股对应 2,200 票；优先股通常无表决权，但优先领取固定股利[3]。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-custody-title fig-custody-desc" viewBox="0 0 520 150" width="100%">
    <title id="fig-custody-title">托管链示意</title>
    <desc id="fig-custody-desc">客户向管理人发出指令，管理人传给合格托管人，托管人再通过子托管人或中央证券存管机构持有资产。</desc>
    <defs>
      <marker id="arrow-custody" markerWidth="6" markerHeight="6" refX="5" refY="3" orient="auto">
        <path d="M0,0 L6,3 L0,6 Z" fill="var(--muted)"></path>
      </marker>
    </defs>
    <g font-size="11" font-family="inherit" text-anchor="middle">
      <rect x="10" y="35" width="110" height="48" rx="6" fill="none" stroke="var(--accent)" stroke-width="2"></rect>
      <text x="65" y="56" fill="var(--text)">客户</text>
      <text x="65" y="72" fill="var(--muted)">受益所有人</text>
      <rect x="145" y="35" width="110" height="48" rx="6" fill="none" stroke="var(--border)" stroke-width="2"></rect>
      <text x="200" y="56" fill="var(--text)">管理人</text>
      <text x="200" y="72" fill="var(--muted)">指令</text>
      <rect x="280" y="35" width="110" height="48" rx="6" fill="none" stroke="var(--border)" stroke-width="2"></rect>
      <text x="335" y="56" fill="var(--text)">合格托管人</text>
      <text x="335" y="72" fill="var(--muted)">保管与交收</text>
      <rect x="410" y="35" width="100" height="48" rx="6" fill="none" stroke="var(--border)" stroke-width="2"></rect>
      <text x="460" y="56" fill="var(--text)">子托管/CSD</text>
      <text x="460" y="72" fill="var(--muted)">登记</text>
      <g stroke="var(--muted)" stroke-width="1.5" marker-end="url(#arrow-custody)">
        <line x1="120" y1="59" x2="140" y2="59"></line>
        <line x1="255" y1="59" x2="275" y2="59"></line>
        <line x1="390" y1="59" x2="405" y2="59"></line>
      </g>
      <text x="260" y="112" fill="var(--muted)">权利沿链条传递；保管不转移所有权。</text>
    </g>
  </svg>
  <figcaption>图 1：托管链的一般结构，仅解释角色分工。；样本为本文论证，单位为文中标注。</figcaption>
</figure>

表 1：托管链各方的控制与权利（教学示意）

| 参与方 | 控制 | 客户权利 |
| --- | --- | --- |
| 客户 | 受益权、授权 | 收益、投票、转让 |
| 托管人 | 保管、交收 | 以客户或代理名义持有 |
| 子托管/CSD | 登记、清算 | 权利沿链条传递 |

## 常见误解

- **托管等于把资产卖给机构。** 错，受益所有权通常仍属客户。
- **券商名义持有，客户就没有权利。** 错，客户仍是受益所有人。
- **有托管就没有风险。** 错，隔离、再质押、子托管与跨境法律仍影响求偿。

### 决策单：托管、资产权利、合格托管人 怎么放进同一张表

这张对账单先不写“划算”或“不划算”。读《托管与资产权利》时先问：现金流发生在哪一天，谁承担哪一段风险，“托管”和“资产权利”是不是同一口径？这是概念文，先把定义和边界钉住，不急着找政策结论。

先写托管：名义还是实际、税前还是税后、年化还是期间值？分母是本金、资产还是收入？“托管等于把资产卖给机构”往往来自把两个分母混用；先把计息基数、费用收取方式和起息日写出来，再比较收益率。

接着写资产权利与合格托管人的关系：费率、期限、流动性或信用条件先改变哪一项现金流，再改变哪一个结果。对账单要按日期排，不能只按百分比排；同一天到账和隔两天到账，可能是两笔不同的交易。

FIN-008｜然后把正文现金流算例放回同一张表：先抄下日期、金额、计息基数和费用收取方式，按同一口径复算一次，再改一个参数看终值是否翻转。差一分钱也要找出它在哪一天；若费用按资产余额收取而不是按净利率扣，终值会再低一截。

FIN-008｜最后写反证：若费用换成按资产收取、若期限缩短、若信用利差走阔或流动性折价扩大，结论是否翻转？翻转点就是这只产品的边界，不是一句“长期看好”能替代的。

FIN-008｜再把税费和权利放进来。税会改变排序，费用会改变终值，提前赎回、罚息和担保条款会改变可执行性；同一张对账单上，名义收益、税后收益和可赎回价值必须分开写。

FIN-008｜如果只能保留一行，就保留合格托管人的现金流日期和金额：哪一天进、哪一天出、违约时谁先承担。其余解释可以压缩，这一行不能省；它决定这笔交易能不能真的执行。

FIN-008｜这张单子不是一次性作业。每读到一个新数字，就回到“托管”或“合格托管人”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

FIN-008｜存档时把《托管与资产权利》的“托管”与“合格托管人”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

FIN-008｜来源怎么用：完整出处见文末来源。这条来自U.S. Securities and Exchange Commission，只支撑产品定义或计算口径，不构成收益承诺。引用时把作者、标题、年份和访问日期写全，别把示例数字当成市场报价。

## 边界算例：公司行动漏记，托管记录会差一倍

客户期初持有 1,000 股，买入 200 股、卖出 100 股，拆股前为 1,100 股；2 拆 1 后应为 2,200 股，若每股派息 0.50 元，应收 1,100 元。若托管人只记拆股前 1,100 股，账面与应有记录差 1,100 股，派息也少 550 元。若拆股比例是 3 拆 2，1,100 股应变为 1,650 股，差 550 股；比例不同，错误暴露的金额也不同。

反转条件是“协议把公司行动责任留给受益人”：某些账户结构下，托管人只负责保管，不代收公司行动，客户必须自己指令；此时“漏记”是责任边界问题，不只是操作错误。边界在于，托管、登记、受益所有权是三层不同关系；托管人记录正确，不等于客户在法律上自动取得投票权和派息权。

以上数字均为教学假设，不构成托管操作建议。

## 关联

- 先修：FIN-007（支付清算与结算）。
- 相关：FIN-002、FIN-003、MKT-003、MKT-004、MKT-006。
- 基金与跨境托管另有规则。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">托管与资产权利：机制链</title>
    <desc id="fig-batch-chain-desc">托管与资产权利 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">托管与资产权利：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">托管把资产的保管、交</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">收与记录交给专业机构…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">托管把资产的保管、</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">交收与记录交给专业</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">机构，但不当然改变</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">受益所有权；客户资</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">产能否隔离、权利能…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：托管（custody）</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">是为保管目的而持有客…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：托管（custod</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">y）是为保管目的而</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">持有客户的资金与证</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">券，通常由合格托管</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">人代为保管、执行交…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">以下为教学假设：股数</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">为假设股数，金额单位…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">以下为教学假设：股</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">数为假设股数，金额</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">单位为人民币元。客</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">户期初持有 1,000</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">股，买入 200…</text>
    </g>
    <line x1="108" y1="144" x2="123" y2="144" stroke="var(--border)" stroke-width="1.1"/>
    <path d="M120 140 L125 144 L120 148" fill="none" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="217" y1="144" x2="232" y2="144" stroke="var(--border)" stroke-width="1.1"/>
    <path d="M229 140 L234 144 L229 148" fill="none" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="14" y1="250" x2="326" y2="250" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="266" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">读法：先看问题能否成立，再看机制能否连通，最后看判断会不会越界。</text>
    <text x="14" y="280" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">若中间一步缺证据，后面的结论只能当假设，不能当事实。</text>
    <text x="14" y="294" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图为结构示意，不是新的数据图；样本为本文论证。</text>
  </svg>
  <figcaption>图 2：托管与资产权利的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">托管与资产权利：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">托管与资产权利：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">托管人不等于所有人。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">托管等于把资产卖给机构。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：托管与资产权利的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">托管与资产权利：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">托管与资产权利：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">托管把资产的保管、交收与</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">记录交给专业机构，但不当…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">托管人不等于所有人。</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">托管等于把资产卖给机构。</text>
    </g>
    <g>
      <rect x="14" y="168" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="188" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">检查</text>
      <text x="82" y="188" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">先定义，再比较；不能只看</text>
      <text x="82" y="204" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">名称</text>
      <text x="200" y="188" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相关不等于因果，局部不等于普遍</text>
    </g>
    <text x="14" y="244" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图为比较示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 4：托管与资产权利的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-008-zh-key-num-5-title fin-008-zh-key-num-5-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-008-zh-key-num-5-title">《托管与资产权利》关键数字核对算例</title>
    <desc id="fin-008-zh-key-num-5-desc">数值取自正文与图注，供复算与口径核对；教学算例，不是官方统计。 图中列出：66、093、000。</desc>
    <text x="230" y="26" font-size="12.5" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">《托管与资产权利》关键数字核对算例</text>
    <text x="230" y="46" font-size="8.4" fill="var(--muted)" text-anchor="middle" font-family="inherit">从正文与图注抽取的共享数值 · 单位见卡片</text>
    <g>
      <rect x="14" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="24" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值一</text>
      <text x="24" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">66</text>
      <text x="24" y="146" font-size="8" fill="var(--text)" font-family="inherit">66</text>
      <text x="24" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="24" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="24" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <g>
      <rect x="162" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="172" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值二</text>
      <text x="172" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">093</text>
      <text x="172" y="146" font-size="8" fill="var(--text)" font-family="inherit">093</text>
      <text x="172" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="172" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="172" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <g>
      <rect x="310" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="320" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值三</text>
      <text x="320" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">000</text>
      <text x="320" y="146" font-size="8" fill="var(--text)" font-family="inherit">000</text>
      <text x="320" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="320" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="320" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <text x="14" y="248" font-size="7.8" fill="var(--muted)" font-family="inherit">复算提示：先确认单位、分母与基期，再按正文算例重算。</text>
    <text x="14" y="268" font-size="7.8" fill="var(--muted)" font-family="inherit">来源：本文正文与图注；假设：按文中口径；教学算例，非官方统计。</text>
  </svg>
  <figcaption>图 5：《托管与资产权利》关键数字核对算例。数值取自本文正文与图注，单位见图内标注（百分比、货币单位或指数点）；教学算例，不是官方统计，来源：本文正文与图注。</figcaption>
</figure>

## 练习

1. **概念辨别。** 客户把股票存入券商，券商以街名持有。哪项最准确？A. 客户失去所有权；B. 客户是受益所有人，券商是名义持有人；C. 券商取得投票权；D. 股票成为券商资产。
2. **计算。** 期初 1,000 股，买入 200 股、卖出 100 股，2 拆 1 后多少股？若每股派息 0.50 元（人民币元），应得多少股息？
3. **适用条件。** 管理人获授权直接从托管账户扣管理费，是否构成 SEC 托管规则下的托管？费用扣除例外是否消除所有义务？
4. 用 100 字说明《托管与资产权利》里的核心指标，必须写出分母和单位。
5. 把“托管”与“资产权利”各写成一个可观察变量，并指出二者的时间差。
6. 给“合格托管人”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《托管与资产权利》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《托管与资产权利》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《托管与资产权利》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《托管与资产权利》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
11. **反事实演算。** 从《托管与资产权利》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
12. **来源复核（高阶）。** 在《托管与资产权利》中，核心来源[1]《17 CFR § 275.206(4)-2 — Custody of funds or securities of clients by investment adv…》（U.S. Government Publishing Office, Elec…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：先修：FIN-007（支付清算与结算）。请结合《托管与资产权利》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** B。客户保留受益所有权，投票仍按客户指示行使。

**2.** `1,000 + 200 - 100 = 1,100` 股；拆股后 `1,100 × 2 = 2,200` 股；股息 `2,200 × 0.50 = 1,100` 元。

**3.** 构成托管：规则把“有权依指示从托管人处提取客户资金或证券”的安排列为托管[1]。因扣取管理费而构成托管的，只免除年度独立核查，不免除合格托管人和客户账户报表要求[1]。

**12.** 参考答案：来源[1]为 U.S. Government Publishing Office, Electronic Code of Federal Regulations 的《17 CFR § 275.206(4)-2 — Custody of funds or securities of clients by investment advisers》（https://www.ecfr.gov/current/title-17/chapter-II/part-275/subpart-A/section-275.206(4)-2，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：先修：FIN-007（支付清算与结算）。结合本文的核心内容：托管（custody）是为保管目的而持有客户的资金与证券，通常由合格托管人代为保管、执行交收与公司行动并提供记录。 作答时还应写出边界或反例：托管人不等于所有人。 客户是受益所有人，托管人以客户名义或作为代理、受托人持有[1]。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-008-01"></div>

<div data-photo="PH-FIN-008-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] U.S. Government Publishing Office, Electronic Code of Federal Regulations | 现行规则把托管定义为直接或间接持有客户资金或证券，或拥有取得其占有的任何权限；并要求合格托管人、客户账户报表和年度独立核查。 |
| [2] U.S. Securities and Exchange Commission | 工作人员常见问题《Staff Responses to Questions About the Custody Rule》（2026-11-03 渲染浏览器取回，正文 66,093 字符；登记 URL 经 301 跳到规范页面 https://www.sec.gov/rules-regulations/staff-guidance/division-investment-management-frequently-asked-questions/staff-responses-questions-about-custody-rule）就规则适用与例外给出问答式解释，例如顾问可"keeping the originally signed subscription agreement (instead of the security itself) with a qualified custodian or having the custodian act as nominee for the limited partnership"来满足 206(4)-2(a)(1)。该页不讨论街名与名义持有的一般结构：street name、repledg、securities lending、corporate action、cut-off/cutoff、guarantee、title 词面命中均为 0（nominee 2 次、existence 1 次，都出现在私募证券问答的语境里）。 |
| [3] OpenStax | 普通股股东通常获得分红并可就公司事项投票；优先股股东通常没有投票权，但按约定优先领取固定股利。 |
| [4] BIS | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Poverty Gap ($4 a day)-Urban”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Poverty Severity ($1.90 a day)-Urban”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Poverty Severity ($2.50 a day)-Urban”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Poverty Severity ($4 a day)-Urban”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Employers-Top 60 Percent (%), Female”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

正文中的 [1][2][3] 对应以下来源。

1. U.S. Securities and Exchange Commission. “17 CFR § 275.206(4)-2 — Custody of funds or securities of clients by investment advisers.” Electronic Code of Federal Regulations. 许可：Public domain。 <https://www.ecfr.gov/current/title-17/chapter-II/part-275/subpart-A/section-275.206(4)-2>（访问日期：2026-10-30）
2. U.S. Securities and Exchange Commission, Division of Investment Management. “Staff Responses to Questions About the Custody Rule.” 许可：U.S. public information。 <https://www.sec.gov/divisions/investment/custody_faq_030510.htm>（访问日期：2026-10-30）
3. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “2.2 Relationship between Shareholders and Company Management.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/2-2-relationship-between-shareholders-and-company-management>（访问日期：2026-10-30）
4. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/>（访问日期：2026-11-25）
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *Poverty Gap ($4 a day)-Urban — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.2.PGap.Poor4uds>（访问日期：2026-12-19）
8. World Bank. *Poverty Severity ($1.90 a day)-Urban — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.2.PSev.1.90usd>（访问日期：2026-12-19）
9. World Bank. *Poverty Severity ($2.50 a day)-Urban — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.2.PSev.2.5usd>（访问日期：2026-12-19）
10. World Bank. *Poverty Severity ($4 a day)-Urban — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.2.PSev.Poor4uds>（访问日期：2026-12-19）
11. World Bank. *Employers-Top 60 Percent (%), Female — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.2.Employer.T60>（访问日期：2026-12-19）
