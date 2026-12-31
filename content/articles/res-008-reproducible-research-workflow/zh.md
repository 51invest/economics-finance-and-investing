---
lang: zh-CN
title: 可复现研究流程
slug: reproducible-research-workflow
summary: 可复现的意思是：别人拿到数据版本、代码、环境和说明后，能用一条命令重算出同一张表。代码能跑一次不算；可重算也不等于结论正确。
---


## 研究问题

一项月度分析有 36 个月度记录、其中 1 个月的数值缺失；作者删掉缺失月后保留 35 行，报告均值 4.2%、中位数 4.1%。另一位分析师用表格处理该缺失月，得到均值 4.3%；与作者相差 0.1 个百分点，但规则不可见。本文问：最小可复现流程包含什么，如何验证重算，又不能保证什么。数值为教学假设。

## 数据

假设一个原始文件只读、清洗与分析由脚本完成的小型月度项目。

| 产物 | 定义 | 单位 | 频率 | 期间 | 示例（假设） | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| 原始文件 | 只读观测，带来源和哈希 | 行 | 月 | 36 个月 | 36 行 × 3 列 | 不适用 |
| 清洗数据 | 按决策日志处理缺失 | 行 | 月 | 同期 | 35 行 | 不适用 |
| 代码与环境 | 脚本与依赖锁定 | 文件 | 每次运行 | 同期 | 1 脚本 + 1 锁文件 | 不适用 |
| 结果表 | 均值、中位数、样本量 | % 或行 | 每次运行 | 同期 | 4.2 / 4.1 / 35 | 不适用 |

## 方法与假设

流程分获取、清洗、分析、验证、归档五步。获取时保存原始文件、来源、日期、许可和哈希，不覆盖原始文件；清洗用脚本处理缺失、异常值和变换，把每个删除、插补或改值决定写进决策日志，输出到独立目录；分析只读清洗数据并生成结果；验证检查行数、缺失率、汇总统计和预期输出，单元与端到端测试覆盖关键计算；归档固定代码、数据版本、依赖和运行命令。代码与文档纳入版本控制，数据与凭证不提交；记录系统、语言、包版本和随机种子；一条命令按序运行，合并前自动检查。关键假设：原始数据未改、脚本覆盖全部手工步骤、依赖可重建、输出有文档；任一不成立，“可复现”就只是“在我机器上跑过”。下面是本文整理的通用最小流程，不是本站数据管线的现状。本站快照记录输入文件的字节数、SHA-256 与取得时间，派生结果放在 data/snapshots/<快照日>/；缺值会让脚本报错，而不是写入决策日志。本站目前没有 run.sh，也没有覆盖数值计算的单元或端到端测试；现有检查针对登记一致性与页面行为。不要把这套清单当成“本站已经做到”。

## 结果

项目原始 36 行，清洗后 35 行；结果表均值 4.2%、中位数 4.1%、样本量 35。按 README 和锁文件在新环境重跑，输出与校验和一致，耗时约 12 秒。手工表格得到均值 4.3%，因为它对缺失月用了不同规则；代码没错，但规则不可见。可复现性来自数据、代码、环境、文档和验证的整条链。

<figure>
  <svg role="img" aria-labelledby="fig-pipe-title fig-pipe-desc" viewBox="0 0 420 200" width="100%">
    <title id="fig-pipe-title">从原始文件到结果表的复现链路</title>
    <desc id="fig-pipe-desc">三个方框由左到右用箭头相连。第一个方框写原始文件三十六行三列并带来源与哈希；第二个方框写清洗后数据三十五行，缺失处理记入决策日志；第三个方框写结果表四点二、四点一与三十五，即均值、中位数与样本量。下方注明代码与依赖锁定随每次运行一起保存。</desc>
    <rect x="60" y="70" width="96" height="52" fill="var(--accent)" opacity="0.35"></rect>
    <rect x="186" y="70" width="96" height="52" fill="var(--accent)" opacity="0.55"></rect>
    <rect x="312" y="70" width="68" height="52" fill="var(--gold)" opacity="0.5"></rect>
    <line x1="156" y1="96" x2="182" y2="96" stroke="var(--muted)" stroke-width="2"></line>
    <polygon points="182,89 190,96 182,103" fill="var(--muted)"></polygon>
    <line x1="282" y1="96" x2="304" y2="96" stroke="var(--muted)" stroke-width="2"></line>
    <polygon points="304,89 312,96 304,103" fill="var(--muted)"></polygon>
    <g fill="var(--muted)" font-size="10" font-family="inherit">
      <text x="60" y="20">复现链路（教学假设）</text>
      <text x="66" y="90">原始文件</text>
      <text x="66" y="106">36 行 × 3 列</text>
      <text x="192" y="90">清洗数据</text>
      <text x="192" y="106">35 行</text>
      <text x="318" y="90">结果表</text>
      <text x="318" y="106">4.2 / 4.1 / 35</text>
      <text x="66" y="140">带来源与 SHA-256 摘要</text>
      <text x="192" y="140">缺失规则写入决策日志</text>
      <text x="318" y="140">均值/中位数/n</text>
      <text x="60" y="176">旁挂产物：1 个分析脚本 + 1 个依赖锁文件（每次运行都保存）</text>
    </g>
  </svg>
  <figcaption>图 1：教学示例的复现链路——原始 36 行 × 3 列（只读、带哈希）→ 按决策日志剔除 1 期缺失得 35 行 → 结果表给出均值 4.2、中位数 4.1、样本量 35，脚本与依赖锁并行保存。方框大小只表示环节顺序，不带比例含义。</figcaption>
</figure>

## 稳健性

在干净环境重建并重跑；故意删除输入、改列名或改单位（单位与口径见数据单位与统计口径主文，RES-001），确认流程清晰报错而不是静默产出；用校验和比较输出；让未参与分析的人按 README 独立重跑。结果不一致时，先查数据版本、缺失规则、软件版本和舍入。失败条件：手工 Excel 修改、未记录筛选、发布后修订、依赖漂移与许可限制。

## 局限

可复现不等于正确：同一流程可稳定复现有偏样本、错误定义或错误模型。机密数据可能只能由受托人重跑，公开复现受许可限制。软件环境会失效，文档也可能漏步骤。数值为假设，不是真实项目。

## 复现

建议目录：`data/raw/`、`data/clean/`、`src/`、`outputs/`，根目录放 `README.md`、`environment.lock` 和 `run.sh`。README 记录来源、访问日期、许可、版本或哈希、运行命令、预期输出、时长和限制；`run.sh` 用一条命令完成清洗、分析、测试和校验；结果表带生成时间和哈希。

ONS 最佳实践指南把版本控制、测试、同行评审、数据管理与自动化列为可复现分析管道的组成部分：版本控制保存变更审计轨迹，测试验证代码按预期工作且可重复执行，同行评审检查分析是否适合用途，自动化在每次合并前运行测试[1]。

NIST 研究数据框架把可复现性定义为使用相同的工具与材料（文档化的元数据、代码与数据）重做同一分析[2]。

## 结论强度

记录完整的流程可让另一位分析师重算出同一张表，但不能证明样本代表性、方法正确或结论因果成立。“可复现”回答“能否重算”，“有效”回答“是否可信”，两者要分开。36/35 行、4.2%/4.1%/4.3% 和 12 秒均为教学假设。

<!-- kp-supplement:start -->
## 知识点精读

### API

**定义**：API 是程序访问数据服务的接口，规定端点、参数、认证、分页和速率限制。

**机制**：API 通过密钥、配额和格式约束访问数据；分页、重试和缓存影响完整性与成本，版本变更可能破坏管道。

**例子**：例如用 REST API 按日期和代码拉取行情，用 token 认证并处理分页。

**边界**：API 不是稳定数据库；限流、字段变更、停机和授权撤回会造成缺失，实时性和修订口径也不同，需记录调用和错误处理。

### 文件

**定义**：数据文件是本地或云端的结构化存储，如 CSV、JSON、Parquet、Excel 和数据库导出。

**机制**：格式影响类型、压缩、读取速度和 schema；编码、分隔符和嵌套结构会造成解析错误。

**例子**：例如 CSV 易读但类型丢失，Parquet 列式压缩适合大数据，JSON 适合嵌套。

**边界**：文件不是中性容器；编码、公式注入、隐藏行列和格式转换会改变数据，Excel 还会截断精度，需校验 schema 和编码。

### 清洗

**定义**：清洗是修正类型、重复、缺失、格式、单位和异常，使数据可用于分析。

**机制**：清洗包括标准化日期和代码、去重、缺失处理、单位换算和异常标记；规则应可复现并记录。

**例子**：例如把“1,234 元”转为数值 1234，统一股票代码和日期格式。

**边界**：清洗不是随意改数；过度清洗会删除真实极端，插补会制造信息，规则不一致会产生不可比数据，原始数据应保留。

### 校验

**定义**：校验是检查数据是否满足 schema、范围、唯一性、完整性和跨源一致性。

**机制**：校验规则包括类型、非空、主键唯一、数值范围和勾稽关系；失败应阻断或告警，而不是静默通过。

**例子**：例如检查价格非负、日期唯一、成交额与成交量乘价格大致一致。

**边界**：校验不是一次通过；规则过松会漏错，过严会阻断正常数据，跨源冲突需要优先级，校验也不能发现语义错误。

### 版本

**定义**：版本是记录数据、代码和配置在时间上的状态，支持复现、回滚和审计。

**机制**：版本可用快照、哈希、时间戳和版本库；point-in-time 数据还需记录修订和可得时点。

**例子**：例如保存每日行情快照和代码 commit，回测可复现同一结果。

**边界**：版本不是简单备份；存储成本、保留期和隐私会影响，覆盖写入会丢失历史，版本不一致会产生前视和不可复现。

### 自动更新

**定义**：自动更新是按计划或事件触发数据拉取、清洗、校验和入库，保持数据及时。

**机制**：更新需处理增量、幂等、失败重试、告警和回填；调度依赖数据发布日历和上游可用性。

**例子**：例如每日收盘后自动拉取行情，失败时告警并重试，缺失日回填。

**边界**：自动化不是无人值守；上游变更、时区和节假日会造成缺失，重复写入会污染数据，失败静默比停机更危险。

### 脚本

**定义**：脚本是把数据获取、清洗、分析和输出写成可重复运行的代码，带参数、日志和错误处理。

**机制**：脚本应幂等、可配置、记录输入输出和随机种子；版本控制和测试保证可复现。

**例子**：例如一个脚本按日期范围拉数据、清洗、生成报告，重复运行结果一致。

**边界**：脚本不是一次性代码；硬编码路径、隐式状态和缺失日志会使结果不可复现，随机性和外部依赖也会改变输出。

### 配置与依赖

**定义**：配置是脚本运行的外部参数，如路径、日期、API 密钥和模型参数；依赖是所需库、版本和系统环境。

**机制**：配置应与代码分离，密钥用环境变量或密钥管理，依赖用锁文件固定版本，环境用容器或虚拟环境复现。

**例子**：例如用 .env 存 API 密钥，用 lockfile 固定 pandas 版本。

**边界**：配置不是小事；硬编码密钥会泄露，依赖漂移会改变结果，环境差异和未固定版本会造成“在我机器上能跑”的问题。
### 数据与制度核对：可复现性

把“可复现性”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“版本控制”时尤其要写明基期和折算方法。

第三是制度边界。数据管理在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：可复现性

学习“可复现性”最容易停在定义。真正要练的是把它和“版本控制”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“数据管理”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，可复现性的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，版本控制的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“可复现性”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“版本控制”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->


### 知识点逐项互查（RES-M12）

本模块登记了 8 个知识点：API、文件、清洗、校验、版本、自动更新、脚本、配置与依赖。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- API（关联主文：RES-008、RES-029）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 文件（关联主文：RES-008、RES-029）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 清洗（关联主文：RES-008、RES-029）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 校验（关联主文：RES-008、RES-029）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 版本（关联主文：RES-008、RES-029）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 自动更新（关联主文：RES-008、RES-029）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 脚本（关联主文：RES-008、RES-029）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 配置与依赖（关联主文：RES-008、RES-029）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：数据血统：修订、缺失与管道审计（RES-043）、FRED vintage 复现：修订如何改变结论（RES-048）、缺失数据、修订与 Point-in-Time 数据：缺失机制与可得性偏差（RES-060）。
在《可复现研究流程》中，先看这几条：
- 必需先修：数据单位与统计口径（RES-001）。
- 相关与推荐阅读：频率与时间对齐（RES-003）、季调与数据修订（RES-004）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">可复现研究流程：机制链</title>
    <desc id="fig-batch-chain-desc">可复现研究流程 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">可复现研究流程：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">可复现的意思是：别人</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">拿到数据版本、代码、…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">可复现的意思是：别</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">人拿到数据版本、代</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">码、环境和说明后，</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">能用一条命令重算出</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">同一张表。代码能跑…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">研究问题</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：一项月度分</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">析有 36 个月度记录…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：一项月度</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">分析有 36</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">个月度记录、其中</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">1 个月的数值缺失；</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">作者删掉缺失月后保…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">数据</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设一个原始文件只读</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">、清洗与分析由脚本完…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设一个原始文件只</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">读、清洗与分析由脚</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">本完成的小型月度项</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">目。</text>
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
  <figcaption>图 2：可复现研究流程的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">可复现研究流程：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">可复现研究流程：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">可复现不等于正确：同一流程可稳定</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">复现有偏样本、错误定义或错误模型</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">。机密数据可能只能由受托人重跑，</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">公开复现受许可限制。软件环境会失…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：数据单位与统计口径（RES</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">-001）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：可复现研究流程的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">可复现研究流程：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">可复现研究流程：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">可复现的意思是：别人拿到</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">数据版本、代码、环境和说…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">可复现不等于正确：同一流</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">程可稳定复现有偏样本、错…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：数据单位与统计口径（RES-00</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">1）。</text>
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
  <figcaption>图 4：可复现研究流程的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. 脚本每次运行都覆盖 `data/raw.csv`，有什么问题？应怎么改？
2. README 至少应记录哪些内容，才能让别人重跑？
3. 重跑的表与论文一致，但用了不同的缺失规则，这算可复现吗？应如何报告？
4. 用 100 字说明《可复现研究流程》里的核心指标，必须写出分母和单位。
5. 把“可复现性”与“版本控制”各写成一个可观察变量，并指出二者的时间差。
6. 给“数据管理”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《可复现研究流程》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《可复现研究流程》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《可复现研究流程》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. 结合《可复现研究流程》：**来源对比。** 比较来源[1]《Quality assurance of code for analysis and research》与来源[2]对同一事件的处理：它们的口径、时间范围或侧重点有何差异？哪一项差异会改变你的判断？
11. **证据分级。** 从《可复现研究流程》中分别找出一个事实陈述、一个教学推演和一个反事实，说明三类判断各自需要什么证据才能成立。
12. **来源复核（高阶）。** 在《可复现研究流程》中，核心来源[1]《Quality assurance of code for analysis and research》（Office for National Statistics (Best Pr…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：必需先修：数据单位与统计口径（RES-001）。请结合《可复现研究流程》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 原始数据应只读，脚本写入 `data/clean/` 等派生目录并保存哈希；覆盖会破坏审计轨迹，也无法判断结果对应哪版数据。

**2.** 来源、访问日期、许可、版本或哈希、依赖版本、运行命令、预期输出、时长和限制。

**3.** 计算上可重复，但方法与文档不一致；应记录实际规则、说明差异，并重算与论文一致的结果。

**12.** 参考答案：来源[1]为 Office for National Statistics (Best Practice and Impact) 的《Quality assurance of code for analysis and research》（https://best-practice-and-impact.github.io/qa-of-code-guidance/intro.html，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：必需先修：数据单位与统计口径（RES-001）。结合本文的核心内容：例子：例如用 REST API 按日期和代码拉取行情，用 token 认证并处理分页。 作答时还应写出边界或反例：例子：例如用 REST API 按日期和代码拉取行情，用 token 认证并处理分页。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[3][4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-008-01"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Office for National Statistics (Best Practice and Impact) | 该指南把版本控制、测试、同行评审、数据管理和自动化作为可复现分析管道的组成部分；版本控制保存变更审计轨迹，测试验证代码按预期工作并可重复执行，同行评审检查分析是否适合用途，自动化在每次合并前运行测试。 |
| [2] National Institute of Standards and Technology | NIST 研究数据框架把可复现性定义为使用相同的工具（如文档化元数据、代码、方法和仪器）复制数据的能力，并强调元数据、数据管理与共享在数据生命周期中的作用。 |
| [3] NIST | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [4] World Bank | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Child employment in manufacturing (% of economically active children ages 7-14)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Automated teller machines (ATMs) (per 100,000 adults)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Female share of employment in senior and middle management (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to basic education, USAID to Tajikistan (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to total education, New Zealand to Timor-Leste (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Office for National Statistics. “Quality assurance of code for analysis and research.” Open Government Licence v3.0. <https://best-practice-and-impact.github.io/qa-of-code-guidance/intro.html>（访问日期：2026-10-30）
2. National Institute of Standards and Technology. “NIST Research Data Framework (RDaF), NIST SP 1500-18r2.” 许可未知. <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/1500-18/NIST.SP.1500-18r2.html>（访问日期：2026-10-30）
3. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/>（访问日期：2026-11-25）
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/>（访问日期：2026-11-25）
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. World Bank. *Child employment in manufacturing (% of economically active children ages 7-14) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/SL.MNF.0714.ZS>（访问日期：2026-12-19）
8. World Bank. *Automated teller machines (ATMs) (per 100,000 adults) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/FB.ATM.TOTL.P5>（访问日期：2026-12-19）
9. World Bank. *Female share of employment in senior and middle management (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SL.EMP.SMGT.FE.ZS>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to basic education, USAID to Tajikistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.7_TJK.BAS.AID.USAID>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to total education, New Zealand to Timor-Leste (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.7_TLS.TOT.AID.NZL>（访问日期：2026-12-19）
