---
lang: zh-CN
title: 代币化存款与稳定币：支付基础设施的账
slug: tokenized-deposits-and-stablecoin-infrastructure
summary: >-
  稳定币和代币化存款都把“存款”搬到可编程账本上，但责任主体、储备资产和赎回权完全不同。判断它们是否安全，不能只看链上价格，而要看储备覆盖、赎回顺序、结算最终性和谁来承担挤兑。
---

## 定义

**稳定币**（stablecoin）通常由私人发行人承诺按面值赎回，并用储备资产支持；**代币化存款**（tokenized deposit）是银行存款在分布式账本上的代表，负债仍属于银行；**央行数字货币**（CBDC）是央行直接负债。三者都可能用同样的密码学，但法律责任不同[1]。

**储备覆盖**是储备资产市值与流通代币之比；**结算最终性**是一笔转账何时不可撤销。链上确认不等于法律最终性，发行人、托管人和银行仍可能失败[3]。

## 直觉

把稳定币想成一张“可兑换的储物柜票据”：票据在市场上流通，背后是柜子里的现金和短期债券。如果所有人同时来取，柜子里的资产能不能按面值、按顺序变现，决定了票据是不是真的稳定。代币化存款更像“银行账户的电子钥匙”，钥匙可以转手，但账户责任仍在银行。

技术改变的是记账和转移方式，不改变三个老问题：谁欠你钱、资产能不能变现、出事后谁排在前面。

## 正式表达

设流通代币为 \(T\)，储备资产为 \(R\)，储备覆盖率为：

$$
C=\frac{R}{T}
$$

若发生规模为 \(r\) 的赎回，且流动资产按折扣 \(h\) 变现，则剩余覆盖率为：

$$
C'=\frac{R(1-h)-r}{T-r}
$$

结算成本可以写成：

$$
\text{Cost}=F+v\,Q
$$

\(F\) 是固定接入成本，\(v\) 是每笔变动成本，\(Q\) 是笔数。链上转账降低了某些变动成本，但合规、托管和流动性成本仍在。

| 项目 | 稳定币 | 代币化存款 | CBDC |
|---|---|---|---|
| 负债主体 | 私人发行人 | 银行 | 央行 |
| 储备 | 发行人资产 | 银行资产负债表 | 央行负债 |
| 赎回权 | 对发行人 | 对银行 | 对央行 |
| 主要风险 | 储备与挤兑 | 银行信用 | 隐私与政策 |

## 适用条件

- 储备资产必须足够流动、透明、可审计；短期债券在压力时也可能打折。
- 赎回顺序和法律优先权要清楚；相同代币在不同司法辖区可能被视为不同权利。
- 结算最终性要由法律和系统共同保证，不能只看区块确认数。
- 发行人、托管人、银行和钱包提供者之间的责任要能追溯；技术故障不是免责理由。
- 跨境支付还要处理外汇、制裁合规和本地牌照，链上速度不等于跨境合法。
- 隐私与反洗钱要求要和支付效率一起设计，不能先上线再补。

## 例子与计算

某稳定币流通 100 单位，储备 100 单位，其中 102 单位是可快速变现资产，覆盖率 102%。若发生 30 单位赎回，剩余储备 72，剩余代币 70，覆盖率约 102.9%。若流动资产在压力下打 10% 折扣，可兑现 64.8，对 70 的覆盖率降到 92.6%。

| 项目 | 数值 | 说明 |
|---|---|---|
| 流通代币 | 100 | 负债 |
| 储备资产 | 102 | 可快速变现 |
| 初始覆盖 | 102% | 102/100 |
| 赎回规模 | 30 | 压力情景 |
| 压力后覆盖 | 92.6% | 64.8/70 |

若发行人有 20% 的储备是三个月以上才能变现的资产，初始覆盖率看似 102%，压力下可能低于 90%。这就是“账面足额”和“压力可兑付”的差别。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-fin-037-1-title fig-fin-037-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-037-1-title">稳定币储备到赎回覆盖的传导链</title>
    <desc id="fig-fin-037-1-desc">发行代币 100 100，储备资产 102 102，压力覆盖 92.6% 92.6%。初始覆盖 102%，赎回 30 且资产打 10% 折扣后降到 92.6%。单位：代币单位与百分比，数字为教学假设。 教学机制图。</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">C=R/T；C’=(R(1-h)-r)/(T-r)</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">发行代币 100</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">100</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">私人负债</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">链上流通</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">储备资产 102</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">102</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">现金与短债</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">可审计</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">压力覆盖 92.6%</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">92.6%</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">赎回 30</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">折扣 10%</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">账面足额不等于压力可兑付</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">初始覆盖 102%，赎回 30 且资产打 10% 折扣后降到 92.6%</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：代币单位与百分比，数字为教学假设</text>
  </svg>
  <figcaption>图 1：发行代币 100，储备资产 102，压力覆盖 92.6%。初始覆盖 102%，赎回 30 且资产打 10% 折扣后降到 92.6%。单位：代币单位与百分比，数字为教学假设。 教学机制图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-037-2-title fig-fin-037-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-037-2-title">稳定币赎回压力算例</title>
    <desc id="fig-fin-037-2-desc">稳定币赎回压力算例。初始状态：代币 100，储备 102，覆盖 102%；压力之后：Tokens 70，Reserves 64.8，Cover 92.6%。赎回 30、流动资产折扣 10% 后，代币剩 70、可兑现储备 64.8。单位：代币单位与百分比，数字为教学假设。 数字为教学假设。</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">C=102/100；C’=64.8/70=92.6%</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">初始状态</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">代币</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">100</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">储备</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">102</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">覆盖</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">102%</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">压力之后</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">代币</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">70</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">储备</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">64.8</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">覆盖</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">92.6%</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">赎回 30、流动资产折扣 10% 后，代币剩 70、可兑现储备 64.8</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：代币单位与百分比，数字为教学假设</text>
  </svg>
  <figcaption>图 2：稳定币赎回压力算例。初始状态：代币 100，储备 102，覆盖 102%；压力之后：Tokens 70，Reserves 64.8，Cover 92.6%。赎回 30、流动资产折扣 10% 后，代币剩 70、可兑现储备 64.8。单位：代币单位与百分比，数字为教学假设。 数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-037-3-title fig-fin-037-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-037-3-title">稳定币与代币化存款的权利对比</title>
    <desc id="fig-fin-037-3-desc">稳定币与代币化存款的权利对比。稳定币：负债主体 发行人，保障 储备资产，失败顺序 发行人债权人；代币化存款：负债主体 银行，保障 存款保险，失败顺序 银行债权人。两者都能上链，但求偿对象和保障机制不同；链上价格不能替代法律权利。单位：定性对比，数字为教学假设。 教学对比图。</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">稳定币</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">负债主体</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">发行人</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">保障</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">储备资产</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">失败顺序</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">发行人债权人</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">代币化存款</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">负债主体</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">银行</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">保障</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">存款保险</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">失败顺序</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">银行债权人</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">两者都能上链，但求偿对象和保障机制不同；链上价格不能替代法律权利</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：定性对比，数字为教学假设</text>
  </svg>
  <figcaption>图 3：稳定币与代币化存款的权利对比。稳定币：负债主体 发行人，保障 储备资产，失败顺序 发行人债权人；代币化存款：负债主体 银行，保障 存款保险，失败顺序 银行债权人。两者都能上链，但求偿对象和保障机制不同；链上价格不能替代法律权利。单位：定性对比，数字为教学假设。 教学对比图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-037-4-title fig-fin-037-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-037-4-title">支付基础设施选型的6 个条件</title>
    <desc id="fig-fin-037-4-desc">支付基础设施选型的6 个条件。储备可审计；赎回权清楚；结算有最终性；责任可追溯；跨境合规可行；隐私可接受。6 项缺一，支付效率可能以法律或信用风险为代价；是否上链取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">先核对储备、赎回、最终性与合规</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">储备可审计</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">透明与独立验证</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">赎回权清楚</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">顺序与限额</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">结算有最终性</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">法律与系统</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">责任可追溯</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">发行人/托管/银行</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">跨境合规可行</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">牌照与制裁</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">隐私可接受</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">反洗钱与数据</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">6 项缺一，支付效率可能以法律或信用风险为代价；是否上链取决于这些条件</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：条件清单，数字为教学假设</text>
  </svg>
  <figcaption>图 4：支付基础设施选型的6 个条件。储备可审计；赎回权清楚；结算有最终性；责任可追溯；跨境合规可行；隐私可接受。6 项缺一，支付效率可能以法律或信用风险为代价；是否上链取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</figcaption>
</figure>

## 常见误解

**“链上价格 1:1 就说明安全。”** 市场价格只反映边际交易，不反映大额赎回时的储备流动性和法律顺序[2]。

**“稳定币就是数字版存款。”** 存款有存款保险和银行监管，稳定币是私人负债；两者的求偿对象不同[1]。

**“上链就能消除跨境成本。”** 链上结算快，但外汇、合规、牌照和托管仍要成本；总成本要看整条链路[3]。

### 决策单：稳定币、代币化存款与 CBDC、储备覆盖与赎回顺序、结算最终性与支付基础设施 怎么放进同一张表

这张对账单先不写“划算”或“不划算”。读《代币化存款与稳定币：支付基础设施的账》时先问：现金流发生在哪一天，谁承担哪一段风险，“稳定币、代币化存款与 CBDC”和“储备覆盖与赎回顺序”是不是同一口径？这是概念文，先把定义和边界钉住，不急着找政策结论。

先写稳定币、代币化存款与 CBDC：名义还是实际、税前还是税后、年化还是期间值？分母是本金、资产还是收入？““链上价格 1:1 就说明安全。””往往来自把两个分母混用；先把计息基数、费用收取方式和起息日写出来，再比较收益率。

接着写储备覆盖与赎回顺序与结算最终性与支付基础设施的关系：费率、期限、流动性或信用条件先改变哪一项现金流，再改变哪一个结果。对账单要按日期排，不能只按百分比排；同一天到账和隔两天到账，可能是两笔不同的交易。

FIN-037｜然后把正文现金流算例放回同一张表：先抄下日期、金额、计息基数和费用收取方式，按同一口径复算一次，再改一个参数看终值是否翻转。差一分钱也要找出它在哪一天；若费用按资产余额收取而不是按净利率扣，终值会再低一截。

FIN-037｜最后写反证：若费用换成按资产收取、若期限缩短、若信用利差走阔或流动性折价扩大，结论是否翻转？翻转点就是这只产品的边界，不是一句“长期看好”能替代的。

FIN-037｜再把税费和权利放进来。税会改变排序，费用会改变终值，提前赎回、罚息和担保条款会改变可执行性；同一张对账单上，名义收益、税后收益和可赎回价值必须分开写。

FIN-037｜如果只能保留一行，就保留结算最终性与支付基础设施的现金流日期和金额：哪一天进、哪一天出、违约时谁先承担。其余解释可以压缩，这一行不能省；它决定这笔交易能不能真的执行。

FIN-037｜这张单子不是一次性作业。每读到一个新数字，就回到“稳定币、代币化存款与 CBDC”或“结算最终性与支付基础设施”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

FIN-037｜存档时把《代币化存款与稳定币：支付基础设施的账》的“稳定币、代币化存款与 CBDC”与“结算最终性与支付基础设施”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

FIN-037｜来源怎么用：完整出处见文末来源。这条来自Bank for International Settlements，只支撑产品定义或计算口径，不构成收益承诺。引用时把作者、标题、年份和访问日期写全，别把示例数字当成市场报价。

## 关联

- 与 **FIN-029 数字金融基础** 的关系：母文给出模块总框架；本文把「链上存款的储备、赎回与结算最终性」单独拆开，落到可计算的例子和适用条件上。
- 与 **FIN-028 国际金融体系** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「链上存款的储备、赎回与结算最终性」。
- 与 **MKT-024 数字资产与数字金融分类** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「链上存款的储备、赎回与结算最终性」。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. 结构题：稳定币、代币化存款和 CBDC 的负债主体分别是谁？如果发行人破产，持有人向谁求偿？
2. 覆盖题：流通代币 120，储备 126，流动资产折扣 8%，赎回 40。压力后覆盖率是多少？
3. 条件题：一家公司要用稳定币做跨境付款。列出三项必须核对的储备与法律条件，并说明为什么“链上确认”不等于“法律最终性”。
4. 用 100 字说明“代币化存款与稳定币：支付基础设施的账”里的核心指标，必须写出分母和单位。
5. 把“稳定币、代币化存款与 CBDC”与“储备覆盖与赎回顺序”各写成一个可观察变量，并指出二者的时间差。
6. 给“结算最终性与支付基础设施”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《代币化存款与稳定币：支付基础设施的账》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《代币化存款与稳定币：支付基础设施的账》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《代币化存款与稳定币：支付基础设施的账》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **误解纠正。** 从本文“边界与误读”部分挑出一条关于“稳定币、代币化存款与 CBDC”的常见误读，用一个反例或数量级估算说明它为什么不成立。
11. **回源核对。** 回到来源[1]《Central bank digital currencies: foundational principles and core features》，找出正文关于“稳定币、代币化存款与 CBDC”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《代币化存款与稳定币：支付基础设施的账》中哪一个结论需要重写。
12. **来源复核（高阶）。** 在《代币化存款与稳定币：支付基础设施的账》中，核心来源[1]《Central bank digital currencies: foundational principles and core features》（Bank for International Settlements）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：与 FIN-029 数字金融基础 的关系：母文给出模块总框架；本文把「链上存款的储备、赎回与结算最终性」单独拆开，落到可计算的例子和适用条件上。请结合《代币化存款与稳定币：支付基础设施的账》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**12.** 参考答案：来源[1]为 Bank for International Settlements 的《Central bank digital currencies: foundational principles and core features》（https://www.bis.org/publ/othp33.htm，访问日期 2026-11-24），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：与 FIN-029 数字金融基础 的关系：母文给出模块总框架；本文把「链上存款的储备、赎回与结算最终性」单独拆开，落到可计算的例子和适用条件上。结合本文的核心内容：稳定币（stablecoin）通常由私人发行人承诺按面值赎回，并用储备资产支持；代币化存款（tokenized deposit）是银行存款在分布式账本上的代表，负债仍属于银行；央行数字货币（CBDC）是央行直接负债。 作答时还应写出边界或反例：储备资产必须足够流动、透明、可审计；短期债券在压力时也可能打折。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-037-01"></div>

<div data-photo="PH-FIN-037-02"></div>

<div data-photo="PH-FIN-037-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Bank for International Settlements | 用于核对本文关于「代币化存款与稳定币」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [2] U.S. Securities and Exchange Commission | 用于核对本文关于「代币化存款与稳定币」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [3] Financial Stability Board | 用于核对本文关于「代币化存款与稳定币」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [4] Federal Reserve | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] BIS | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Interest rate spread (lending rate minus deposit rate, %)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“1101180:Sugar, jam, honey, chocolate and confectionery”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“110119:Food products nec (Class)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“1101190:Food products n.e.c. (Class)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“110120:NON-ALCOHOLIC BEVERAGES”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Bank for International Settlements, *Central bank digital currencies: foundational principles and core features*, Bank for International Settlements. https://www.bis.org/publ/othp33.htm
2. U.S. Securities and Exchange Commission, *Crypto Assets*, U.S. Securities and Exchange Commission. https://www.sec.gov/securities-topics/crypto-assets
3. Financial Stability Board, *Regulation, Supervision and Oversight of Crypto-Asset Activities and Markets*, Financial Stability Board. https://fsb.org/wp-content/uploads/P111022-3.pdf
4. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
5. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
6. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/>（访问日期：2026-11-25）
7. World Bank. *Interest rate spread (lending rate minus deposit rate, %) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FR.INR.LNDP>（访问日期：2026-12-19）
8. World Bank. *1101180:Sugar, jam, honey, chocolate and confectionery — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1101180>（访问日期：2026-12-19）
9. World Bank. *110119:Food products nec (Class) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110119>（访问日期：2026-12-19）
10. World Bank. *1101190:Food products n.e.c. (Class) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1101190>（访问日期：2026-12-19）
11. World Bank. *110120:NON-ALCOHOLIC BEVERAGES — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110120>（访问日期：2026-12-19）
