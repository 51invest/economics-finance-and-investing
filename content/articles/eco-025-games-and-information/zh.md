---
lang: zh-CN
title: "博弈与信息"
slug: games-and-information
summary: "当行动结果取决于他人的选择，且一方知道得比另一方多时，博弈与信息框架给出可检验的均衡与合约判断。"
---


## 定义

经济学在稀缺下研究选择[1]；**博弈论**（game theory）研究当一个人的收益取决于其他人的选择时，理性参与者会怎样行动[3]；**信息经济学**（information economics）研究信息不对称如何改变交易与合约，保险市场是标准例子[4]。这两个工具合起来，才足以分析拍卖、谈判、平台定价、信贷和保险里那些“我知道的比你多”的问题。

## 直觉

两家航空公司都在考虑是否降价。如果只有一家降价，它抢走客源；如果两家都降价，价格战让双方都少赚；如果都不降，大家维持较高利润。每家公司都无法单方面决定结果，只能猜测对方怎么做。博弈论把这种“结果取决于彼此选择”的情形写成一张收益表，再问：给定对方的行动，我有没有更好的选择？

## 正式表达

### 策略与收益

一个**策略**（strategy）是参与者在给定情形下选择的行动规则。**收益矩阵**（payoff matrix）把每个参与者每种组合下的收益写进表格。分析先别急着算“最优”；先确认参与者、行动集合、收益和信息结构这四项定义清楚没有。

### 均衡

**纳什均衡**（Nash equilibrium）指没有任何一方能在别人不改变行动时，通过单方面改变自己的行动获得更高收益（本文按标准教科书定义陈述；[3] 的 supports 只覆盖收益矩阵、占优策略与囚徒困境，不覆盖这一句）。它不保证结果对社会最好，只保证在给定规则下没有人愿意单独偏离。**占优策略**（dominant strategy）则是无论对方怎么做都更好的行动，比纳什均衡更强。

### 重复博弈

一次性博弈里，背叛可能划算；当同样的互动重复发生，报复与声誉会进入收益计算。**重复博弈**（repeated game）的分析要写清楚：参与者能否识别对方、能否记住历史、未来收益折现多少、互动何时结束。

### 拍卖

拍卖把“谁愿意付多少”转化为可比较的报价。常见形式包括公开加价、密封报价和双向拍卖；不同规则改变的是报价策略、赢家诅咒和卖方收入，而不只是“价高者得”。分析一场拍卖，要同时看估值是私人的还是共同的、报价是否公开、是否有保留价。

### 合约与激励

合约把收益与可观察的行动或结果绑定。若行动难以观察，付款只能挂在结果上，参与者就可能把风险转嫁给对方；若结果还受运气影响，激励设计必须区分努力与噪声。竞争政策对卡特尔与合谋的禁止有直接的法律依据[2]；把它看作博弈论在现实制度中的应用，是本文的归纳。

### 逆向选择与道德风险

**逆向选择**（adverse selection）发生在交易之前：信息占优的一方更可能选择进入对自己有利的交易，导致另一方提高价格或退出。**道德风险**（moral hazard）发生在交易之后：一方因为成本被转移或后果被分担，而改变行动。两者都可能让市场变薄，但发生的时间和应对工具不同[4]。

## 适用条件

1. 参与者、行动与收益必须能被写出；若收益取决于无法观察的信念或文化，模型只能给出条件性结论。
2. 纳什均衡存在不等于唯一，也不等于有效；多重均衡时需要说明选择哪一个、依据是什么。
3. 信息不对称的结论依赖“谁知道什么、谁能核实什么”；把信息假设改掉，结论可能反转。
4. 博弈模型是简化，不能直接等同于现实中的全部动机；实验结果也有样本与外部效度限制。

边界说明：纳什均衡的正式存在性与精炼、占优策略与纳什均衡的强弱关系、重复博弈的具体策略、拍卖形式与赢家诅咒、合约设计、平台定价、谈判、信贷与保险应用不在登记来源的 supports 之内；本文按标准教科书整理，收益矩阵为教学假设。

## 例子与计算

假设两家航空公司面对同一航线，降价会抢到更多客源，但会压缩利润。收益矩阵如下（单位为本文教学假设，不是真实财务数据）：

| A \ B | 维持价格 | 降价 |
| --- | ---: | ---: |
| 维持价格 | 10, 10 | 2, 12 |
| 降价 | 12, 2 | 5, 5 |

给定 B 维持价格，A 降价得 12，比维持价格的 10 好；给定 B 降价，A 降价得 5，比维持价格的 2 好。因此“降价”是 A 的占优策略。B 对称，也选择降价。结果是（5, 5），双方都比维持价格时的（10, 10）差，但没有人能单方面改变。这个例子说明：纳什均衡可以是“稳定的坏结果”，治理价格战需要改变规则或改变参与者能观察到的信息。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-eco-025-chain-title fig-eco-025-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-eco-025-chain-title">博弈与信息：三段判断链</title>
    <desc id="fig-eco-025-chain-desc">定义参与者与收益：策略、行动集合与收益矩阵先写清；求均衡：看谁能在对方不变时单独偏离；处理信息不对称：重复博弈、拍卖与合约各有规则</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">定义参与者与收益</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">策略、行动集合与收益矩阵先写清</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">求均衡</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">看谁能在对方不变时单独偏离</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">处理信息不对称</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">重复博弈、拍卖与合约各有规则</text>
  </svg>
  <figcaption>图 1：博弈与信息的三段判断链——定义参与者与收益 → 求均衡 → 处理信息不对称。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 常见误解

**博弈就是零和。** 很多博弈是正和或变和的：合作、拍卖、合约都能创造或分配价值，不是一方所得必然等于另一方所失。

**纳什均衡就是最优结果。** 均衡只描述“没有人愿意单独偏离”，不描述社会福利最大；上面的价格战例子就是稳定但低收益的结果。

<!-- kp-supplement:start -->
## 知识点精读

### 策略

**定义**：策略是参与者在给定他人可能行动下选择行动方案的计划，包含承诺、威胁和放弃的选择。

**机制**：策略通过改变对方的支付和预期影响均衡；可信承诺需要可执行、可观察，单纯口头威胁往往无效。

**例子**：例如供应商宣布对延迟付款客户停货，若停货会损失更大订单，这一威胁可能不可信。

**边界**：策略分析假设参与者能识别关键行动和支付；信息不完全、情绪和多重目标会让“最优策略”难以定义。

### 均衡

**定义**：博弈均衡是给定其他参与者策略时，没有人能通过单方面改变策略提高支付的状态。

**机制**：纳什均衡要求每个策略都是对他人策略的最优反应；多重均衡、混合策略和精炼均衡处理不确定与动态选择。

**例子**：例如两家店都定价 10 元时，单方面降到 9 元可抢客，单方面升到 11 元会失去客源，10 元可能是均衡。

**边界**：均衡不是唯一或理想结果；协调失败、多重均衡和外部冲击可使现实停留在低效状态，需说明选择标准。

### 重复博弈

**定义**：重复博弈是同一组参与者在多期重复互动，历史可观察并影响未来支付。

**机制**：重复使惩罚和奖励成为可能，合作可在无正式合约时出现；折扣因子、监督能力和期数决定合作能否维持。

**例子**：例如两家供应商长期互相供货，一家降价抢单可能引发对方报复，长期利润损失使合作更稳。

**边界**：有限期重复的末端可能诱发背叛；“无限期”只是长期不确定性，惩罚必须可执行且不被误解。

### 拍卖

**定义**：拍卖是用明确规则在多方竞争下分配商品和定价的机制，常见英式、荷式、密封价和双重拍卖。

**机制**：拍卖结果取决于估值分布、信息结构和规则；赢家诅咒、合谋与策略性出价会偏离理论价格。

**例子**：例如政府拍卖频谱，企业按预期收益出价，若低估建设成本可能中标后亏损。

**边界**：拍卖不保证效率或最高收入；保留价、入场费和规则设计会改变参与，二级市场与串标也需监管。

### 合约

**定义**：合约是双方约定未来权利、义务和支付的安排，用条款降低不确定性与机会主义。

**机制**：合约通过分配控制权、收益和风险来协调激励；但预测所有情形成本高，剩余控制权和再谈判不可避免。

**例子**：例如工程合同约定工期、变更计价和违约金，以减少拖延和漫天要价。

**边界**：合约不能消除所有风险；条款模糊、执行成本、信息不对称和关系专用投资会造成套牢与争议。

### 逆向选择

**定义**：逆向选择是信息不对称下，交易对手的选择使高风险或低质量类型更可能进入池子。

**机制**：当买方无法区分质量、只愿付平均价，高质量卖方退出，平均质量进一步下降，形成恶性循环。

**例子**：例如二手车买家只愿按平均车况出价，保养好的车主不愿卖，市场上留下更多问题车。

**边界**：逆向选择需要信息不对称和类型差异；强制投保、认证、质保和风险分类可缓解，但会带来隐私与公平问题。

### 道德风险

**定义**：道德风险是交易后一方因风险由他人承担而改变行为、降低谨慎程度的倾向。

**机制**：保险、委托代理和救助安排会削弱行为约束；免赔额、共保、监督和激励合同可重新对齐成本。

**例子**：例如全额赔付的保险可能让车主减少锁车和保养，因为失窃或损坏成本由保险公司承担。

**边界**：道德风险不等于欺诈；它需要合约后的行为空间和难以观察，过度惩罚也可能抑制正常活动。
### 数据与制度核对：博弈论

把“博弈论”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“纳什均衡”时尤其要写明基期和折算方法。

第三是制度边界。逆向选择在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：博弈论

学习“博弈论”最容易停在定义。真正要练的是把它和“纳什均衡”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“逆向选择”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，博弈论的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，纳什均衡的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“博弈论”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“纳什均衡”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->


### 知识点逐项互查（ECO-M05）

本模块登记了 7 个知识点：策略、均衡、重复博弈、拍卖、合约、逆向选择、道德风险。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 策略（关联主文：ECO-025、ECO-034）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 均衡（关联主文：ECO-025、ECO-034）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 重复博弈（关联主文：ECO-025、ECO-034）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 拍卖（关联主文：ECO-025、ECO-034）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 合约（关联主文：ECO-025、ECO-034）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 逆向选择（关联主文：ECO-025、ECO-034）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 道德风险（关联主文：ECO-025、ECO-034）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 数值边界

设买方对质量 60 的资产报价 60，卖方成本也是 60，交易勉强成立；质量 80 时买方报价 70、卖方成本 75，交易不成立。信息不对称让高质量资产退出市场，出现逆向选择。

边界在于报价规则、信息结构和可验证性；博弈矩阵能写出均衡，但不能自动推出真实世界的制度。以上为教学假设。

## 关联

- 继续读：拍卖与匹配：机制设计的可检验收益（ECO-062）、博弈与信息：“策略”与“均衡”的案例研判（ECO-077）。
| 知识 ID | 标题 | 关系 |
| --- | --- | --- |
| ECO-004 | 边际与激励 | 先修 |
| ECO-005 | 供给需求与均衡 | 建议阅读 |
| ECO-009 | 竞争与垄断 | 建议阅读 |
| ECO-023 | 比较优势与贸易 | 建议阅读 |
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">博弈与信息：机制链</title>
    <desc id="fig-batch-chain-desc">博弈与信息 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">博弈与信息：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">当行动结果取决于他人</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">的选择，且一方知道得…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">当行动结果取决于他</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">人的选择，且一方知</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">道得比另一方多时，</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">博弈与信息框架给出</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">可检验的均衡与合约…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：经济学在稀缺下</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">研究选择；博弈论（gam…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：经济学在稀缺</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">下研究选择；博弈论</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">（game theory）研</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">究当一个人的收益取</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">决于其他人的选择时…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设两家航空公司面对</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">同一航线，降价会抢到…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设两家航空公司面</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">对同一航线，降价会</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">抢到更多客源，但会</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">压缩利润。收益矩阵</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">如下（单位为本文教…</text>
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
  <figcaption>图 2：博弈与信息的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">博弈与信息：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">博弈与信息：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">参与者、行动与收益必须能被写出；</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">若收益取决于无法观察的信念或文化</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，模型只能给出条件性结论。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">博弈就是零和。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：博弈与信息的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">博弈与信息：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">博弈与信息：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">当行动结果取决于他人的选</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">择，且一方知道得比另一方…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">参与者、行动与收益必须能</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">被写出；若收益取决于无法…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">博弈就是零和。</text>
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
  <figcaption>图 4：博弈与信息的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

另两张数值图把本文的关键数字放进坐标，用于检查边界；图中数字均为教学假设。

<figure>
  <svg role="img" aria-labelledby="fig-eco-025-games-and-information-zh-5-title fig-eco-025-games-and-information-zh-5-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-eco-025-games-and-information-zh-5-title">均衡收益（教学假设）</title>
    <desc id="fig-eco-025-games-and-information-zh-5-desc">均衡收益。合作收益最高，但单方背叛的诱惑让纳什均衡停在 3。图中数字为教学假设，不是真实统计。</desc>
    <rect x="0.5" y="0.5" width="459" height="299" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <text x="22" y="27" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">均衡收益</text>
    <text x="22" y="43" font-size="8.2" fill="var(--muted)" font-family="inherit">纳什、合作、背叛、混合</text>
    <text x="438" y="27" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">收益</text>
    <line x1="54" y1="236" x2="430" y2="236" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92" x2="54" y2="236" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92.0" x2="430" y2="92.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="95.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">5</text>
<line x1="54" y1="139.5" x2="430" y2="139.5" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="142.5" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">3.35</text>
<line x1="54" y1="187.0" x2="430" y2="187.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="190.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">1.7</text>
<line x1="54" y1="236.0" x2="430" y2="236.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="239.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">0</text>
    <rect x="70.5" y="149.6" width="42.1" height="86.4" rx="4" fill="var(--accent)" opacity=".82"/><text x="91.6" y="144.6" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">3</text><text x="91.6" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">纳什</text>
<rect x="145.7" y="92.0" width="42.1" height="144.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="166.8" y="87.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">5</text><text x="166.8" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">合作</text>
<rect x="220.9" y="236.0" width="42.1" height="1.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="242.0" y="231.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">0</text><text x="242.0" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">背叛</text>
<rect x="296.1" y="207.2" width="42.1" height="28.8" rx="4" fill="var(--accent)" opacity=".82"/><text x="317.2" y="202.2" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">1</text><text x="317.2" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">混合</text>
<rect x="371.3" y="236.0" width="42.1" height="1.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="392.4" y="231.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">0</text><text x="392.4" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit"></text>
  </svg>
  <figcaption>图 5：均衡收益（教学假设）。合作收益最高，但单方背叛的诱惑让纳什均衡停在 3；单位：收益。样本：本文教学算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-eco-025-games-and-information-zh-6-title fig-eco-025-games-and-information-zh-6-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-eco-025-games-and-information-zh-6-title">信息不对称下的报价（教学假设）</title>
    <desc id="fig-eco-025-games-and-information-zh-6-desc">信息不对称下的报价。质量 80 时报价 70、成本 75，交易不成立；高质量退出市场。图中数字为教学假设，不是真实统计。</desc>
    <rect x="0.5" y="0.5" width="459" height="299" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <text x="22" y="27" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">信息不对称下的报价</text>
    <text x="22" y="43" font-size="8.2" fill="var(--muted)" font-family="inherit">质量 20 到 100</text>
    <text x="438" y="27" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">价格</text>
    <line x1="54" y1="64" x2="72" y2="64" stroke="var(--accent)" stroke-width="2.2"/><text x="77" y="67" font-size="8" fill="var(--text)" font-family="inherit">买方报价</text>
<line x1="204" y1="64" x2="222" y2="64" stroke="var(--muted)" stroke-width="2.2"/><text x="227" y="67" font-size="8" fill="var(--text)" font-family="inherit">卖方成本</text>
    <line x1="54" y1="230" x2="430" y2="230" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92" x2="54" y2="230" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92.0" x2="430" y2="92.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="95.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">90</text>
<line x1="54" y1="137.5" x2="430" y2="137.5" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="140.5" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">60.3</text>
<line x1="54" y1="183.1" x2="430" y2="183.1" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="186.1" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">30.6</text>
<line x1="54" y1="230.0" x2="430" y2="230.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="233.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">0</text>
    
    <path d="M54.0 168.7 L148.0 153.3 L242.0 138.0 L336.0 122.7 L430.0 107.3" fill="none" stroke="var(--accent)" stroke-width="2.2"/>
<circle cx="54.0" cy="168.7" r="3.2" fill="var(--accent)"/><text x="54.0" y="161.7" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">40</text>
<circle cx="148.0" cy="153.3" r="3.2" fill="var(--accent)"/><text x="148.0" y="146.3" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">50</text>
<circle cx="242.0" cy="138.0" r="3.2" fill="var(--accent)"/><text x="242.0" y="131.0" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">60</text>
<circle cx="336.0" cy="122.7" r="3.2" fill="var(--accent)"/><text x="336.0" y="115.7" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">70</text>
<circle cx="430.0" cy="107.3" r="3.2" fill="var(--accent)"/><text x="430.0" y="100.3" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">80</text>
<path d="M54.0 184.0 L148.0 161.0 L242.0 138.0 L336.0 115.0 L430.0 92.0" fill="none" stroke="var(--muted)" stroke-width="2.2"/>
<circle cx="54.0" cy="184.0" r="3.2" fill="var(--muted)"/><text x="54.0" y="177.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">30</text>
<circle cx="148.0" cy="161.0" r="3.2" fill="var(--muted)"/><text x="148.0" y="154.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">45</text>
<circle cx="242.0" cy="138.0" r="3.2" fill="var(--muted)"/><text x="242.0" y="131.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">60</text>
<circle cx="336.0" cy="115.0" r="3.2" fill="var(--muted)"/><text x="336.0" y="108.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">75</text>
<circle cx="430.0" cy="92.0" r="3.2" fill="var(--muted)"/><text x="430.0" y="85.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">90</text>
    <text x="54.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">20</text>
<text x="148.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">40</text>
<text x="242.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">60</text>
<text x="336.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">80</text>
<text x="430.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">100</text>
  </svg>
  <figcaption>图 6：信息不对称下的报价（教学假设）。质量 80 时报价 70、成本 75，交易不成立；高质量退出市场；单位：价格。样本：本文教学算例。</figcaption>
</figure>

## 练习

1. 概念辨别：把“占优策略”和“纳什均衡”各用一句话区分，并说明哪一个更强。
2. 计算或推理：用上面的收益矩阵，若把（维持价格，维持价格）的收益改为（12, 12），均衡会怎样变化？
3. 适用条件：举一个拍卖例子，说明赢家诅咒在什么估值条件下更容易出现。
4. **来源复核（高阶）。** 在《博弈与信息》中，核心来源[1]《Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
5. **跨文综合（高阶）。** 本文「关联」指出：| ECO-004 | 边际与激励 | 先修 |。请结合《博弈与信息》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
6. **要点自测。** 在《博弈与信息》的「策略」知识点中，定义是什么？请同时写出它的作用机制。
7. **边界自测。** 《博弈与信息》对「策略」的适用边界是怎样说明的？请举出文中一个例子或反例。
8. **要点自测。** 在《博弈与信息》的「均衡」知识点中，定义是什么？请同时写出它的作用机制。
9. **边界自测。** 《博弈与信息》对「均衡」的适用边界是怎样说明的？请举出文中一个例子或反例。
10. **要点自测。** 在《博弈与信息》的「重复博弈」知识点中，定义是什么？请同时写出它的作用机制。
11. **边界自测。** 《博弈与信息》对「重复博弈」的适用边界是怎样说明的？请举出文中一个例子或反例。

<details>
<summary>参考答案</summary>

**1.** 占优策略是在对方任何行动下都更好；纳什均衡是给定对方行动、没有人能单方面改进。占优策略更强：满足占优策略的行动组合一定是纳什均衡，反之不成立。

**2.** （维持价格，维持价格）成为新的纳什均衡；（降价，降价）不再均衡，因为给定对方降价，单方改回维持价格可得 12，高于 5。降价也不再是严格占优策略：对方维持价格时，维持价格与降价都得到 12。

**3.** 共同估值（竞标者对同一基本面估值但不确定）、竞标人数多、密封报价时，赢家更可能是高估者，赢家诅咒更易出现；私人估值且可精确估价时较弱。

**4.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?》（https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**5.** 参考答案：| ECO-004 | 边际与激励 | 先修 |。结合本文的核心内容：经济学在稀缺下研究选择[1]；博弈论（game theory）研究当一个人的收益取决于其他人的选择时，理性参与者会怎样行动[3]；信息经济学（information economics）研究信息不对称如何改变交易与合约，保险市场是标准例子[4]。 作答时还应写出边界或反例：参与者、行动与收益必须能被写出；若收益取决于无法观察的信念或文化，模型只能给出条件性结论。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**6.** 参考答案：定义：策略是参与者在给定他人可能行动下选择行动方案的计划，包含承诺、威胁和放弃的选择。 机制：策略通过改变对方的支付和预期影响均衡；可信承诺需要可执行、可观察，单纯口头威胁往往无效。

**7.** 参考答案：边界：策略分析假设参与者能识别关键行动和支付；信息不完全、情绪和多重目标会让“最优策略”难以定义。 例子：例如供应商宣布对延迟付款客户停货，若停货会损失更大订单，这一威胁可能不可信。

**8.** 参考答案：定义：博弈均衡是给定其他参与者策略时，没有人能通过单方面改变策略提高支付的状态。 机制：纳什均衡要求每个策略都是对他人策略的最优反应；多重均衡、混合策略和精炼均衡处理不确定与动态选择。

**9.** 参考答案：边界：均衡不是唯一或理想结果；协调失败、多重均衡和外部冲击可使现实停留在低效状态，需说明选择标准。 例子：例如两家店都定价 10 元时，单方面降到 9 元可抢客，单方面升到 11 元会失去客源，10 元可能是均衡。

**10.** 参考答案：定义：重复博弈是同一组参与者在多期重复互动，历史可观察并影响未来支付。 机制：重复使惩罚和奖励成为可能，合作可在无正式合约时出现；折扣因子、监督能力和期数决定合作能否维持。

**11.** 参考答案：边界：有限期重复的末端可能诱发背叛；“无限期”只是长期不确定性，惩罚必须可执行且不被误解。 例子：例如两家供应商长期互相供货，一家降价抢单可能引发对方报复，长期利润损失使合作更稳。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-025-01"></div>

<div data-photo="PH-ECO-025-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 经济学的定义是研究人在稀缺面前如何决策；稀缺指对商品、服务和资源的需求超过可得到的数量。 |
| [2] Federal Trade Commission | 美国联邦反垄断三法的范围与目的（2026-11-03 渲染页面逐字取证）：《谢尔曼法》The Sherman Act outlaws "every contract, combination, or conspiracy in restraint of trade," and any "monopolization, attempted monopolization, or conspiracy or combination to monopolize."；The antitrust laws proscribe unlawful mergers and business practices in general terms, leaving courts to decide which ones are illegal based on the facts of each case.；the antitrust laws have had the same basic objective: to protect the process of competition for the benefit of consumers；These include plain arrangements among competing individuals or businesses to fix prices, divide markets, or rig bids. These acts are "per se" violations of the Sherman Act。该页正文不出现 structure 一词，也没有把垄断结构本身列为违法的表述。 |
| [3] OpenStax | 博弈论分析参与者根据他人选择获得收益的决策；10.2 用收益矩阵、占优策略与囚徒困境说明，合作收益可能大于各自追求自利的结果。 |
| [4] OpenStax | 逆向选择发生在交易之前：高风险方更可能购买保险，保险公司难以识别；道德风险发生在交易之后：保险改变投保人的行为激励。两者都会使市场变薄。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Completeness of death registration with cause-of-death information (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Total final energy consumption (TFEC)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Literacy rate, youth total (% of people ages 15-24)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Poverty Headcount ($1.90 a day)-Rural”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Unpaid Workers-Bottom 40 Percent (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

正文中的 [1][2][3][4] 对应以下来源。

1. Steven A. Greenlaw; David Shapiro; Daniel MacDonald. *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*. OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important（访问日期：2026-10-30）
2. Federal Trade Commission. *The Antitrust Laws*. Federal Trade Commission. https://www.ftc.gov/advice-guidance/competition-guidance/guide-antitrust-laws/antitrust-laws（访问日期：2026-11-03）
3. Steven A. Greenlaw; David Shapiro; Daniel MacDonald. *Principles of Economics 3e, 10.2 Oligopoly*. OpenStax. https://openstax.org/books/principles-economics-3e/pages/10-2-oligopoly（访问日期：2026-11-21）
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald. *Principles of Economics 3e, 16.2 Insurance and Imperfect Information*. OpenStax. https://openstax.org/books/principles-economics-3e/pages/16-2-insurance-and-imperfect-information（访问日期：2026-11-21）
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
7. World Bank. *Completeness of death registration with cause-of-death information (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SP.REG.DTHS.ZS>（访问日期：2026-12-19）
8. World Bank. *Total final energy consumption (TFEC) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.1_TOTAL.FINAL.ENERGY.CONSUM>（访问日期：2026-12-19）
9. World Bank. *Literacy rate, youth total (% of people ages 15-24) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.1_YOUTH.LITERACY.RATE>（访问日期：2026-12-19）
10. World Bank. *Poverty Headcount ($1.90 a day)-Rural — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.1.HCount.1.90usd>（访问日期：2026-12-19）
11. World Bank. *Unpaid Workers-Bottom 40 Percent (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.0.Unpaid.B40>（访问日期：2026-12-19）
