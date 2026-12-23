---
lang: zh-CN
title: 金融导论：“金融功能”与“资金盈余与短缺”的案例研判
slug: fin-m01-case-2026
summary: "从资金盈余者与短缺者之间的转移出发，说明金融中介、市场与合约如何降低信息、交易和期限匹配成本。"
---

## 定义

金融体系的核心功能是把储蓄者手中的资金转移给需要投资的家庭、企业和政府。盈余单位希望获得利息、流动性和分散风险，赤字单位需要长期资金；金融中介通过存款、贷款、债券、基金和保险把两边连接起来。 [1][2]

## 直觉

没有中介时，有钱的人不知道谁可靠，用钱的人不知道去哪里找长期资金；银行把许多小额短期存款汇聚起来，再贷给企业做长期项目，同时评估信用和承担流动性风险。中介不是多余环节，它用信息和监督换取了服务费。 [2][3]

## 正式表达

把本文机制写成条件链：资金盈余与短缺 → 金融工具与合约 → 中介与市场配置 → 储蓄转化与增长。在「中介缺位」「基准金融体系」「低信息成本与竞争」「期限错配与危机」四种教学情景中，储蓄转化与增长分别取 64 / 100 / 114 / 50（资金配置效率指数点）；这条链用于说明条件怎样经由中间环节传到结果，数值仅作教学演示，不是实测数据。 [1][4]

## 适用条件

金融功能分析适用于储蓄与投资分离、信息不对称、期限转换和风险分担具有价值的场景。若支付技术、征信和直接融资市场非常发达，部分中介功能会被市场替代；但市场也需要规则、披露和清算基础设施。 [3][4]

## 例子与计算

假设一个经济体有 1,000 户家庭各存 10 万元、期限一年，而一家企业需要 5 年期、5,000 万元设备贷款。若没有银行或债券市场，家庭与企业无法直接匹配期限；银行汇集存款并持有流动性缓冲，可以发放长期贷款，但要承担挤兑和坏账风险。 [4][5]

| 情景 | 数值（资金配置效率指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 中介缺位 | 64 | -36 | -36.0% |
| 基准金融体系 | 100 | 0 | 0.0% |
| 低信息成本与竞争 | 114 | +14 | 14.0% |
| 期限错配与危机 | 50 | -50 | -50.0% |

以基准金融体系（100 资金配置效率指数点）为参照，低信息成本与竞争为 114，差值为 114 − 100 = +14（资金配置效率指数点），相对变化为 (+14 ÷ 100) × 100% = 14.0%；期限错配与危机为 50，相对基准差值为 50 − 100 = -50（资金配置效率指数点），相对变化为 (-50 ÷ 100) × 100% = -50.0%。金融中介和市场的价值在于降低信息、期限和交易成本；评价金融发展要看它能否把储蓄有效配置到生产性投资，同时控制杠杆与期限错配风险。

《金融导论：“金融功能”与“资金盈余与短缺”的案例研判》表中的数值和百分比是在资金配置效率指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

常见误解是把金融等同于“钱生钱”或认为中介只抽取利差、不创造价值。金融业也可能产生过度杠杆、期限错配和寻租，但它的核心功能是降低信息与交易成本，评价应看其服务实体经济的效率与稳定性。 [1][5]

## 关联

- 先修：FIN-025（金融导论）；关联阅读：FIN-025（金融导论）、FIN-033（金融中介与直接融资：储蓄如何变成投资）。

## 图解

下面四幅图依次给出《金融导论：“金融功能”与“资金盈余与短缺”的案例研判》的机制链、教学算例情景对照、数值复核与适用边界；图 2、图 3 使用同一组资金配置效率指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="fin-062-zh-1-title fin-062-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-062-zh-1-title">金融导论：“金融功能”与“资金盈余与短缺”的案例研判 图 1</title>
    <desc id="fin-062-zh-1-desc">图 1 展示《金融导论：“金融功能”与“资金盈余与短缺”的案例研判》的机制链：资金盈余与短缺、金融工具与合约、中介与市场配置、储蓄转化与增长；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">资金盈余与短缺</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">金融工具与合约</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">中介与市场配置</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">储蓄转化与增长</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">资金盈余与短缺 → 金融工具与合约 → 中介与市场配置 → 储蓄转化与增长</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「资金盈余与短缺」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-062-zh-2-title fin-062-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-062-zh-2-title">金融导论：“金融功能”与“资金盈余与短缺”的案例研判 图 2</title>
    <desc id="fin-062-zh-2-desc">图 2 为《金融导论：“金融功能”与“资金盈余与短缺”的案例研判》教学算例的情景对照：中介缺位 64、基准金融体系 100、低信息成本与竞争 114、期限错配与危机 50，单位 资金配置效率指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">中介缺位</text>
    <rect x="180" y="68" width="95" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="281" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">64</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准金融体系</text>
    <rect x="180" y="112" width="149" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="335" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">低信息成本与竞争</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">114</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">期限错配与危机</text>
    <rect x="180" y="200" width="75" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="261" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">50</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（64 / 100 / 114 / 50）。单位：资金配置效率指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-062-zh-3-title fin-062-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-062-zh-3-title">金融导论：“金融功能”与“资金盈余与短缺”的案例研判 图 3</title>
    <desc id="fin-062-zh-3-desc">图 3 复核《金融导论：“金融功能”与“资金盈余与短缺”的案例研判》教学算例的四个情景数值：中介缺位 64、基准金融体系 100、低信息成本与竞争 114、期限错配与危机 50，基准 100，单位 资金配置效率指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="154" width="56" height="66" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="147" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">64</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">中介缺位</text>
    <rect x="145" y="86" width="56" height="134" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="79" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准金融体</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">系</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">114</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">低信息成本</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">与竞争</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">50</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">期限错配与</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">危机</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 100；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 100）。单位：资金配置效率指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-062-zh-4-title fin-062-zh-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-062-zh-4-title">金融导论：“金融功能”与“资金盈余与短缺”的案例研判 图 4</title>
    <desc id="fin-062-zh-4-desc">图 4 以两栏列出《金融导论：“金融功能”与“资金盈余与短缺”的案例研判》的适用条件与失效边界：左栏为「资金盈余与短缺」「金融工具与合约」「中介与市场配置」及核心判断成立的条件，右栏为口径改变、外部冲击与误把教学情景当实测的情形。</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">在这些条件下成立</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">这些情形下需重检</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">①「资金盈余与短缺」口径一致、可观察</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">②「金融工具与合约」到「中介与市场配置</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">」的传递未被阻断</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">③金融中介和市场的价值在于降低信息、期</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">限和交易成本</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">①「储蓄转化与增长」的度量口径或样本改</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">变</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">②「金融工具与合约」被外部冲击替代，观</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">察不到「中介与市场配置」</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">③把教学情景当作实测数据或预测</text>

  </svg>
  <figcaption>图 4：适用条件与失效边界（「资金盈余与短缺」→「储蓄转化与增长」）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「资金盈余与短缺」到「储蓄转化与增长」的关系写成条件链。若只看到「资金盈余与短缺」改善就断言「储蓄转化与增长」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「中介缺位」与「低信息成本与竞争」两种情景：金融工具与合约和中介与市场配置分别如何变化，进而把储蓄转化与增长推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（低信息成本与竞争）。** 本文算例给出中介缺位 64、基准金融体系 100、低信息成本与竞争 114、期限错配与危机 50（单位：资金配置效率指数点）。计算低信息成本与竞争相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（期限错配与危机）。** 计算期限错配与危机 50 与中介缺位 64 的差值和倍数（倍数保留两位小数），再计算期限错配与危机相对基准 100 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是OpenStax的《Principles of Finance 2e, 1 Why It Matters》。它能为本文关于「资金盈余与短缺」或「金融工具与合约」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 64、100、114、50（中介缺位、基准金融体系、低信息成本与竞争、期限错配与危机；单位：资金配置效率指数点）。这些数字属于什么证据类型？如果一份报告写“期限错配与危机情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“金融中介和市场的价值在于降低信息、期限和交易成本；评价金融发展要看它能否把储蓄有效配置到生产性投资，同时控制杠杆与期限错配风险。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 FIN-025《金融导论》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「金融工具与合约→中介与市场配置」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「储蓄转化与增长」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“金融中介和市场的价值在于降低信息、期限和交易成本；评价金融发展要看它能否把储蓄有效配置到生产性投资，同时控制杠杆与期限错配风险。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景期限错配与危机（50 资金配置效率指数点）误写成实测数据。
12. **证据定位：图表与正文。** 图 2 与图 3 都把中介缺位、基准金融体系、低信息成本与竞争、期限错配与危机标为 64 / 100 / 114 / 50（资金配置效率指数点）。如果一篇报告只引用低信息成本与竞争（114）并说“这是未来预测”，请指出两个错误，并改写为准确表述。
13. **检验设计。** 若要检验本文关于「储蓄转化与增长」的核心判断，应收集哪两类证据？各能排除哪一种替代解释？
14. **综合应用。** 选一个现实对象（个人、企业、市场或政策），用本文「资金盈余与短缺→金融工具与合约→中介与市场配置→储蓄转化与增长」框架提出三个可观察指标，并说明应用时的一条边界。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「资金盈余与短缺」→「金融工具与合约」→「中介与市场配置」→「储蓄转化与增长」；若「金融工具与合约」或「中介与市场配置」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「中介缺位」情景下，金融工具与合约与中介与市场配置的组合使储蓄转化与增长为 64（资金配置效率指数点）；在「低信息成本与竞争」情景下二者改善，储蓄转化与增长升至 114。若金融工具与合约被外部制度或价格因素抵消，或中介与市场配置无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 114 − 100 = +14（资金配置效率指数点）；相对变化 (+14 ÷ 100) × 100% = 14.0%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 50 − 64 = -14（资金配置效率指数点）；倍数 50 ÷ 64 ≈ 0.78；相对基准 (50 − 100) ÷ 100 × 100% = -50.0%。四个情景中最低的是期限错配与危机（50），最高的是低信息成本与竞争（114）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「资金盈余与短缺」「金融工具与合约」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「中介与市场配置」到「储蓄转化与增长」的因果链，教学算例 100 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 100 与偏离，不是官方统计或预测。应改为“按资金配置效率指数点口径构造的教学情景：期限错配与危机取 50”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（储蓄转化与增长）；②单位（资金配置效率指数点）与基准情景（基准金融体系，基准值 100）；③四个情景标签及取值（中介缺位、基准金融体系、低信息成本与竞争、期限错配与危机）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「资金盈余与短缺」之外的外部冲击同时改变了「金融工具与合约」与「储蓄转化与增长」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「中介与市场配置」的度量失真。可检验含义：控制外部冲击或更换数据口径后，储蓄转化与增长的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「金融工具与合约」和「中介与市场配置」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的资金配置效率指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「金融工具与合约」的运作方式是否相同；②「中介与市场配置」的约束、成本或制度条件是否可比；③资金配置效率指数点等统计口径与基准（100）是否一致。条件假设示例：若上述三项条件成立，则“金融中介和市场的价值在于降低信息、期限和交易成本；评价金融发展要看它能否把储蓄有效配置到生产性投资，同时控制杠杆与期限错配风险。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（资金配置效率指数点）、基准（基准金融体系，基准值 100）与四个情景标签；③独立复算差值和百分比（如 114 − 100 = +14，14.0%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。
12. **参考答案：** 错误一：把教学假设当成实测数据或预测；错误二：忽略基准基准金融体系（100）及其他情景中介缺位、期限错配与危机。准确表述：在资金配置效率指数点口径的教学假设下，低信息成本与竞争取 114，用于演示「金融工具与合约→中介与市场配置」的传导，不代表真实结果或未来预测。 **评分要点：** 指出证据类型错误（1 分）；指出遗漏基准与其他情景（1 分）；给出含单位与教学假设的准确表述（2 分）。 **常见错误：** 把图 2/图 3 的示意数值说成未来预测或官方统计。
13. **参考答案：** 第一类是直接指标证据：独立度量中介与市场配置与储蓄转化与增长，可排除只凭「资金盈余与短缺」变化就推断结果的误读；第二类是对照或反事实证据：找到「金融工具与合约」变化而其他条件近似不变的案例，可排除同时冲击与反向因果。若两类证据方向不一致，应把结论降为“在特定条件下可能成立”。 **评分要点：** 两类证据具体（2 分）；对应替代解释清楚（2 分）。 **常见错误：** 只重复本文结论，没有提出能区分本文机制与替代解释的证据。
14. **参考答案：** 示例：以「基准金融体系」为基准情景，观察①「资金盈余与短缺」的变化指标；②「金融工具与合约」与「中介与市场配置」的中间指标；③「储蓄转化与增长」的结果指标（用资金配置效率指数点或同口径度量）。边界：金融中介和市场的价值在于降低信息、期限和交易成本；评价金融发展要看它能否把储蓄有效配置到生产性投资，同时控制杠杆与期限错配风险。；若中间环节缺失或统计口径不同，不能直接套用本文的数值。 **评分要点：** 三个指标对应链条环节（2 分）；边界条件具体（2 分）。 **常见错误：** 只选结果指标，忽略中间环节，或不说明口径与边界。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Principles of Finance 2e, 1 Why It Matters（OpenStax） | 核对「资金盈余与短缺」与「金融工具与合约」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] What is money?（European Central Bank） | 核对「金融工具与合约」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] The Bank’s Financial Stability Strategy（Bank of England） | 核对「中介与市场配置」到「储蓄转化与增长」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] Principles of Finance 2e, 1.5 Markets and Participants（OpenStax） | 提供「储蓄转化与增长」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] Introduction to Business, 15.3 U.S. Financial Institutions（OpenStax） | 补充「资金盈余与短缺」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |
| [6] Federal Reserve data（Federal Reserve） | 核对「资金盈余与短缺」与「金融工具与合约」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [7] Investor.gov（SEC） | 核对「金融工具与合约」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [8] BIS statistics: global liquidity and cross-border credit（BIS） | 核对「中介与市场配置」到「储蓄转化与增长」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [9] Net financial flows, others (NFL, current US$) — World Development Indicators（World Bank） | 提供「储蓄转化与增长」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [10] Average working hours of children, study and work, ages 7-14 (hours per week) — World Bank Open Data indicator（World Bank） | 补充「资金盈余与短缺」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |
| [11] Children in employment, study and work (% of children in employment, ages 7-14) — World Bank Open Data indicator（World Bank） | 核对「资金盈余与短缺」与「金融工具与合约」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [12] 150200:CONSTRUCTION — World Bank Open Data indicator（World Bank） | 核对「金融工具与合约」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [13] 1502000:CHANGES IN INVENTORIES — World Bank Open Data indicator（World Bank） | 核对「中介与市场配置」到「储蓄转化与增长」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |

《金融导论：“金融功能”与“资金盈余与短缺”的案例研判》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

<div data-photo="PH-FIN-025-01"></div>

<div data-photo="PH-FIN-062-01"></div>

## 来源

1. Julie Dahlquist; Rainford Knight. *Principles of Finance 2e, 1 Why It Matters*. OpenStax. <https://openstax.org/books/principles-finance-2e/pages/1-why-it-matters>（访问日期：2026-10-30）
2. European Central Bank. *What is money?*. European Central Bank. <https://www.ecb.europa.eu/explainers/tell-me-more/html/what_is_money.en.html>（访问日期：2026-10-30）
3. Bank of England. *The Bank’s Financial Stability Strategy*. Bank of England. <https://www.bankofengland.co.uk/financial-stability/financial-stability-strategy>（访问日期：2026-11-21）
4. Julie Dahlquist; Rainford Knight. *Principles of Finance 2e, 1.5 Markets and Participants*. OpenStax. <https://openstax.org/books/principles-finance-2e/pages/1-5-markets-and-participants>（访问日期：2026-11-21）
5. Lawrence J. Gitman; Carl McDaniel; Amit Shah; Monique Reece; Linda K. B. Pankratz. *Introduction to Business, 15.3 U.S. Financial Institutions*. OpenStax. <https://openstax.org/books/introduction-business/pages/15-3-u-s-financial-institutions>（访问日期：2026-11-21）
6. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
7. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
8. Bank for International Settlements. *BIS statistics: global liquidity and cross-border credit*. BIS. <https://www.bis.org/statistics/>（访问日期：2026-11-26）
9. World Bank. *Net financial flows, others (NFL, current US$) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/DT.NFL.MOTH.CD>（访问日期：2026-12-19）
10. World Bank. *Average working hours of children, study and work, ages 7-14 (hours per week) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SL.TLF.0714.SW.TM>（访问日期：2026-12-19）
11. World Bank. *Children in employment, study and work (% of children in employment, ages 7-14) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SL.TLF.0714.SW.ZS>（访问日期：2026-12-19）
12. World Bank. *150200:CONSTRUCTION — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/150200>（访问日期：2026-12-19）
13. World Bank. *1502000:CHANGES IN INVENTORIES — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1502000>（访问日期：2026-12-19）
