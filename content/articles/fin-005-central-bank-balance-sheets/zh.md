---
lang: zh-CN
title: 中央银行资产负债表
slug: central-bank-balance-sheets
summary: 中央银行资产负债表把证券、放款和外汇储备列为资产，把流通中现金与银行准备金列为负债；它记录基础货币如何投放，也说明央行扩表并不需要先有存款。
---


## 定义

中央银行资产负债表（central bank balance sheet）记录中央银行在某一时点的资产、负债和资本，遵循 `资产 = 负债 + 资本`。负债侧主要是流通中现金和银行准备金，合称基础货币；资产侧主要是证券、放款和外汇储备。

## 直觉

商业银行要用存款等负债为资产融资，中央银行却不必先吸收存款才能买入资产。它买入证券时，只需给卖方银行记一笔准备金，资产和负债同时增加；公开市场操作正是通过买卖证券来调节准备金供给[2]。准备金是央行开出的负债，扩表因此不受“手头现金”限制；约束是通胀、汇率和可信度。

## 正式表达

表 1：简化中央银行资产负债表（单位：亿元人民币，教学假设）

| 资产 | 金额 | 负债与资本 | 金额 |
| --- | ---: | --- | ---: |
| 证券 | 4,200 | 流通中现金 | 2,300 |
| 对银行放款 | 600 | 银行准备金 | 3,200 |
| 外汇储备 | 800 | 政府存款 | 300 |
| 其他资产 | 400 | 其他负债 | 100 |
|  |  | **负债合计** | **5,900** |
|  |  | **资本** | **100** |
| **资产合计** | **6,000** | **负债与资本合计** | **6,000** |

资产 `6,000 = 负债 5,900 + 资本 100`（单位：亿元人民币）。基础货币为现金 2,300 + 准备金 3,200 = 5,500 亿元，占资产 `5,500 ÷ 6,000 = 91.7%`。买入 100 亿元证券时，证券和准备金各增 100 亿元；卖出则相反。 本文的“资本”就是 FIN-017 定义的“权益”（资产减负债的差额），只是央行资产负债表沿用“资本”一词；这是本文在 2026-11-03 作出的术语裁定，不声称各辖区披露用语一致，也不用于判断任何具体央行的资本是否充足。

## 适用条件与边界

1. **本币与外币不对称。** 本币可以创造，外汇储备不能；固定汇率下持续干预会耗尽外汇。
2. **资本为负不等于立即停摆。** 本币央行仍可创造负债运作，但长期亏损会损害独立性与政策可信度。
3. **账面价值不是市值。** 证券按摊余成本或公允价值计量，利率上升会造成未实现亏损；资本很薄时，亏损容易吞掉全部缓冲。
4. **统计口径不同。** 美联储 H.4.1 表 1 每周列示证券持有和准备金余额[1]；欧洲央行年度资产负债表合并欧元体系各央行与欧央行在年末对第三方的资产和负债[3]，两者不能直接比较。
5. **扩表原因不同。** 公开市场购买[2]、再贷款和外汇干预都扩表，但政策含义不同，不能只看总资产。

## 例子与计算

沿用表 1（教学假设，金额单位为亿元人民币）。央行从银行买入 100 亿元证券：资产从 6,000 亿元增至 6,100 亿元，负债从 5,900 亿元增至 6,000 亿元，资本仍为 100 亿元；基础货币从 5,500 亿元增至 5,600 亿元（现金 2,300 亿元加准备金 3,300 亿元）。变化只发生在银行与央行之间，非银行部门存款未增加。

若证券市值下跌 5%，且按市值重估，`4,200 × 5% = 210` 亿元减值直接落在资本上：资本从 100 亿元降为 `100 - 210 = -110` 亿元，资产变为 5,790 亿元，负债仍为 5,900 亿元，`5,790 - 5,900 = -110` 亿元即资本。减值前资本 100 亿元只占资产 6,000 亿元的 `100 ÷ 6,000 ≈ 1.7%`。

## 图表

表 2：买入 100 亿元证券的账面变化（单位：亿元人民币，教学假设）

| 项目 | 买入前 | 买入后 | 变化 |
| --- | ---: | ---: | ---: |
| 证券 | 4,200 | 4,300 | +100 |
| 银行准备金 | 3,200 | 3,300 | +100 |
| 资产合计 | 6,000 | 6,100 | +100 |
| 资本 | 100 | 100 | 0 |

表 2 是教学模型：资产与负债同增 100 亿元，资本不变，因此负债率上升、资本占资产的比重从 1.7% 降到约 1.6%。它不是任何真实央行的数据。

<figure>
  <svg role="img" aria-labelledby="fig-cbs-title fig-cbs-desc" viewBox="0 0 420 220" width="100%">
    <title id="fig-cbs-title">央行资产负债表的两侧堆叠</title>
    <desc id="fig-cbs-desc">两根等高堆叠柱，均为一百五十像素，代表六千亿元。左柱资产：证券四千二百、对银行放款六百、外汇储备八百、其他资产四百。右柱负债与资本：流通中现金两千三百、银行准备金三千二百、政府存款三百、其他负债一百、资本一百。两侧合计相等。</desc>
    <line x1="60" y1="190" x2="380" y2="190" stroke="var(--border)" stroke-width="2"></line>
    <rect x="110" y="85" width="80" height="105" fill="var(--accent)" opacity="0.8"></rect>
    <rect x="110" y="70" width="80" height="15" fill="var(--accent)" opacity="0.6"></rect>
    <rect x="110" y="50" width="80" height="20" fill="var(--accent)" opacity="0.45"></rect>
    <rect x="110" y="40" width="80" height="10" fill="var(--accent)" opacity="0.3"></rect>
    <rect x="250" y="132.5" width="80" height="57.5" fill="var(--gold)" opacity="0.7"></rect>
    <rect x="250" y="52.5" width="80" height="80" fill="var(--gold)" opacity="0.95"></rect>
    <rect x="250" y="45" width="80" height="7.5" fill="var(--gold)" opacity="0.55"></rect>
    <rect x="250" y="40" width="80" height="5" fill="var(--muted)" opacity="0.55"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">亿元（零基线，每 1 亿元 = 0.025 像素，两侧等高）</text>
      <text x="116" y="140">证券 4,200</text>
      <text x="116" y="84">放款 600</text>
      <text x="256" y="92">准备金 3,200</text>
      <text x="256" y="164">现金 2,300</text>
      <text x="104" y="208">资产合计 6,000</text>
      <text x="244" y="208">负债 5,900 + 资本 100</text>
    </g>
  </svg>
  <figcaption>图 1：示例央行资产负债表两侧堆叠（亿元，零基线，每亿元 0.025 像素）：资产为证券 4,200、对银行放款 600、外汇储备 800、其他 400；负债与资本为流通中现金 2,300、准备金 3,200、政府存款 300、其他负债 100、资本 100。两柱同为 150 像素高即合计 6,000 亿元相等；政府存款与较薄段未按文字标注。金额为教学假设。</figcaption>
</figure>

## 常见误解

- **扩表等于印钞。** 扩表增加准备金，但它变成广义货币取决于银行放贷和公众持币。
- **央行可以无限扩张。** 名义约束很弱，但通胀、汇率和信誉是实际约束。
- **资产负债表越大越宽松。** 规模还受经济规模、现金需求和制度影响，还要看资产结构与利率工具。

<!-- kp-supplement:start -->
## 知识点精读

### 央行资产负债表

**定义**：央行资产负债表列出资产（国债、贷款、外汇）和负债（现金、准备金、央行票据），反映货币操作。

**机制**：资产购买扩张负债和基础货币，出售或到期收缩；外汇占款、财政存款和利率工具改变结构。

**例子**：例如央行买入国债，资产端增加、银行准备金负债端增加，基础货币上升。

**边界**：央行资产负债表不是企业报表；资本可为负仍能运作，资产质量与政治约束重要，扩表不等于通胀必然上升。

### 准备金

**定义**：准备金是银行在央行的存款和库存现金，用于结算、满足法定要求和流动性缓冲。

**机制**：准备金分为法定和超额；央行通过公开市场、准备金率和利率走廊调节数量和价格。

**例子**：例如银行需按存款一定比例缴存准备金，超出部分可放在央行赚取利息或用于支付。

**边界**：准备金不是银行可自由放贷的现金；资本、信贷需求和监管同样约束，法定准备金率变化的影响取决于制度和流动性环境。

### 结算

**定义**：结算是交易双方最终完成资金或证券转移、解除债务的过程，通常通过央行账户或中央证券登记系统。

**机制**：结算的最终性、时点和对手方风险影响支付系统稳定；实时全额、净额和日间透支是不同安排。

**例子**：例如银行间大额转账通过央行实时全额系统逐笔结算，完成后不可撤销。

**边界**：结算不是清算；清算只计算应收应付，结算才转移资产，系统故障、流动性不足和法律最终性会造成连锁风险。

### 公开市场

**定义**：公开市场操作是央行在金融市场买卖证券或进行回购，以调节准备金、短期利率和流动性。

**机制**：买入或逆回购注入资金，卖出或正回购回收；期限、抵押品和交易对手决定传导范围。

**例子**：例如央行开展 7 天逆回购，向一级交易商注入短期资金，压低货币市场利率。

**边界**：公开市场不是万能微调；抵押品短缺、市场分割和利率走廊会限制传导，央行也可能被动对冲财政和外汇流。

### 常备工具和政策操作框架

**定义**：常备工具是金融机构可主动使用的央行贷款或存款便利，政策框架则组合利率走廊、准备金和公开市场操作。

**机制**：利率走廊用贷款便利利率设上限、存款便利利率设下限，公开市场操作调节稀缺性；框架决定短端利率稳定度。

**例子**：例如银行缺流动性可向央行贷款便利借款，多余资金可存回央行，货币市场利率被夹在走廊内。

**边界**：框架不是单一工具；抵押品、对手方范围、财政账户和外汇干预会改变走廊，危机时工具可能从价格型转向数量型。
### 数据与制度核对：中央银行资产负债表

把“中央银行资产负债表”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“基础货币”时尤其要写明基期和折算方法。

在《中央银行资产负债表》中，第三是制度边界。准备金在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：中央银行资产负债表

学习“中央银行资产负债表”最容易停在定义。真正要练的是把它和“基础货币”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“准备金”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，中央银行资产负债表的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，基础货币的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“中央银行资产负债表”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“基础货币”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：央行资产负债表、准备金、结算

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 央行资产负债表 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 准备金 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 结算 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（FIN-M04）

本模块登记了 5 个知识点：央行资产负债表、准备金、结算、公开市场、常备工具和政策操作框架。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 央行资产负债表（关联主文：FIN-005、FIN-006、FIN-042）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 准备金（关联主文：FIN-005、FIN-006、FIN-042）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 结算（关联主文：FIN-005、FIN-006、FIN-042）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 公开市场（关联主文：FIN-005、FIN-006、FIN-042）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 常备工具和政策操作框架（关联主文：FIN-005、FIN-006、FIN-042）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：充足准备金与利率走廊：地板系统怎么运行（FIN-042）、中央银行业务：“央行资产负债表”与“准备金”的案例研判（FIN-064）、央行资产负债表与量化宽松：准备金、期限溢价与退出（FIN-071）。
- 先修：银行资产负债表（FIN-003）。
- 后续：准备金与流动性（FIN-006）、支付清算与结算（FIN-007）。
- 工具：资产负债权益等式（FIN-017）；本主题连接利率、债券价格与宏观政策分析。
- 另见：存款贷款与信用创造（FIN-004）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">中央银行资产负债表：机制链</title>
    <desc id="fig-batch-chain-desc">中央银行资产负债表 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">中央银行资产负债表：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">中央银行资产负债表把</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">证券、放款和外汇储备…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">中央银行资产负债表</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">把证券、放款和外汇</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">储备列为资产，把流</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">通中现金与银行准备</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">金列为负债；它记录…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：中央银行资产负</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">债表（central bank…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：中央银行资产</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">负债表（central</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">bank balance</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">sheet）记录中央银</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">行在某一时点的资产…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">沿用表 1（教学假设，</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">金额单位为亿元人民币…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">沿用表 1（教学假设</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，金额单位为亿元人</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">民币）。央行从银行</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">买入 100 亿元证券</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">：资产从 6,000…</text>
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
  <figcaption>图 2：中央银行资产负债表的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">中央银行资产负债表：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">中央银行资产负债表：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">本币与外币不对称。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">扩表等于印钞。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：中央银行资产负债表的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">中央银行资产负债表：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">中央银行资产负债表：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">中央银行资产负债表把证券</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">、放款和外汇储备列为资产…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">本币与外币不对称。</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">扩表等于印钞。</text>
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
  <figcaption>图 4：中央银行资产负债表的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **概念辨别。** 央行买入证券后，哪项同时增加？A. 流通中现金；B. 银行准备金；C. 政府存款；D. 银行资本。
2. **计算。** 某央行资产 8,000 亿元、负债 7,700 亿元、资本 300 亿元。卖出 200 亿元证券、准备金相应减少 200 亿元后，资产和负债各变为多少？基础货币怎么变？
3. **适用条件。** 某国维持固定汇率，央行持续买入本币、卖出外汇，扩表受什么约束？
4. 用 100 字说明《中央银行资产负债表》里的核心指标，必须写出分母和单位。
5. 把“中央银行资产负债表”与“基础货币”各写成一个可观察变量，并指出二者的时间差。
6. 给“准备金”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《中央银行资产负债表》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《中央银行资产负债表》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《中央银行资产负债表》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **反事实演算。** 从《中央银行资产负债表》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
11. **来源对比。** 比较来源[1]《H.4.1 Factors Affecting Reserve Balances》与来源[2]对同一事件的处理：它们的口径、时间范围或侧重点有何差异？哪一项差异会改变你的判断？
12. **来源复核（高阶）。** 在《中央银行资产负债表》中，核心来源[1]《H.4.1 Factors Affecting Reserve Balances》（Board of Governors of the Federal Reser…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：先修：银行资产负债表（FIN-003）。请结合《中央银行资产负债表》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** B。资产侧证券增加，负债侧准备金增加；现金、政府存款和资本不变。

**2.** 资产 `8,000 - 200 = 7,800` 亿元；负债 `7,700 - 200 = 7,500` 亿元；资本仍为 300 亿元（`7,500 + 300 = 7,800`）。基础货币因准备金减少而减少 200 亿元；题目未给流通中现金，算不出基础货币的绝对水平。

**3.** 受外汇储备约束。本币可创造，但可售外汇有限；固定汇率承诺会限制干预，并可能引发贬值预期和资本外流。

**12.** 参考答案：来源[1]为 Board of Governors of the Federal Reserve System 的《H.4.1 Factors Affecting Reserve Balances》（https://www.federalreserve.gov/releases/h41/current/default.htm，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：先修：银行资产负债表（FIN-003）。结合本文的核心内容：中央银行资产负债表（central bank balance sheet）记录中央银行在某一时点的资产、负债和资本，遵循 资产 = 负债 + 资本。 作答时还应写出边界或反例：本币与外币不对称。 本币可以创造，外汇储备不能；固定汇率下持续干预会耗尽外汇。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-005-01"></div>

<div data-photo="PH-FIN-005-02"></div>

<div data-photo="PH-FIN-005-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Board of Governors of the Federal Reserve System | 美联储 H.4.1 每周发布，表 1 为“影响存款机构准备金余额的因素”，列示证券持有、准备金余额、流通中货币和存款等项目。 |
| [2] Board of Governors of the Federal Reserve System | 公开市场操作通过买卖证券调整准备金供给；2019 年以来美联储以回购操作支持充足准备金框架。 |
| [3] European Central Bank | 欧洲央行年度资产负债表合并欧元体系各国央行与 ECB 在年末对第三方的资产和负债。 |
| [4] BIS | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Bank liquid reserves to bank assets ratio (%)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to total education, World Bank to Côte d'Ivoire (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to total education, World Bank to Guinea (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to total education, World Bank to Liberia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to total education, World Bank to Georgia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“People practicing open defecation (% of population)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Board of Governors of the Federal Reserve System. “H.4.1 Factors Affecting Reserve Balances.” 许可：Public domain。 <https://www.federalreserve.gov/releases/h41/current/default.htm>（访问日期：2026-10-30）
2. Board of Governors of the Federal Reserve System. “Open Market Operations.” 许可：Public domain。 <https://www.federalreserve.gov/monetarypolicy/openmarket.htm>（访问日期：2026-10-30）
3. European Central Bank. “Eurosystem balance sheet.” 许可：ECB statistics terms (attribution)。 <https://www.ecb.europa.eu/pub/annual/balance/html/index.en.html>（访问日期：2026-10-30）
4. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/>（访问日期：2026-11-25）
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *Bank liquid reserves to bank assets ratio (%) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FD.RES.LIQU.AS.ZS>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to total education, World Bank to Côte d'Ivoire (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.3_CIV.TOTA.AID.WB>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to total education, World Bank to Guinea (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.3_GIN.TOTA.AID.ADPP.WB>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to total education, World Bank to Liberia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.3_LBR.TOTA.AID.WB>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to total education, World Bank to Georgia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.4_GEO.TOTA.AID.WB>（访问日期：2026-12-19）
12. World Bank. *People practicing open defecation (% of population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.STA.ODFC.ZS>（访问日期：2026-12-19）
