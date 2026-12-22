# 内容目录与发布合同

本目录是正式内容的唯一来源。每个知识 ID 对应一个目录，目录内保存共享元数据与中英文正文。样稿页面、登记文件和构建检查都从这里读取，不从 JavaScript 模板字符串复制正文。

## 2026-12-19 当前执行状态（本地，未部署）

- 主文 **401 个知识 ID / 401 published / 0 drafts / 401 双语对（802 语言页）**；本轮新增 36 篇（每站 4 案例 + 2 进阶专题，ECO-075—080、FIN-062—067、MKT-072—077、INV-055—060、HIS-056—061、RES-051—056；每篇 ≥4,100 字 / ≥2,559 词、8—10 来源且 ≥5 主机、6 图、12 练习、1 张照片），均写入 `docs/basic-coverage-register.json`。
- **深度与质量**：正文 1,598,500 字（最短 3,005），`under3000=0`；英文 <1,800 词 0（最短 1,802）；107/107 模块知识点精读 ≥2,000 字；79 张统一敏感性模板图已全部替换为文章专属关键数字核对图；51 篇“一页工作纸”已全部改写为文章专属决策核对单；`check:content` 0 errors / 0 warnings、`check:registers` 0 errors、`audit:editorial` 0 findings、`audit:figures` 401/401、`check:captions` 0 findings。
- **照片**：`docs/photo-register.json`（500 张）、`docs/data-evidence/photos/*.json`（500 份许可证据）、`public/photos/`（640/1024 两档 WebP），355 篇主文含“资料照片与档案图像 / Archival and documentary photographs”节，12 个主题页复用 106 处；文章内 536 处 + 主题 106 处 = 642 处；使用 `<div data-photo="PH-..."></div>` 占位，由 `src/lib/content.ts` 渲染为 `<figure class="photo-figure">`。照片独立编号，不计入解释图地板；许可、作者、来源页与证据见 `docs/63-photo-ledger-and-policy-2026-12-18.md`；`audit:photos` 0 findings。
- **广度**：`docs/topic-register.json` 12 个双语主题聚合页；`docs/course-register.json` 课程 10 条；`docs/term-register.json` 术语 100 条。
- **复核与边界**：`audit:ai-review` 401 篇中 pass 146 / review 255 / fail 0；255 条 review 提示、6 条受限来源、原创许可、OpenStax 291 条、Q5 视觉/Lighthouse、照片逐张人工目检/Tier A ≥60%/1600 档、8 站部署仍未完成，按 `docs/64-quality-plan-execution-2026-12-18.md` 记账。两遍 AI 复核记录与 digest 已刷新，不冒称外部签字。
- 最近校验：`build:sites` 通过、929 HTML；`verify-sites` 0 errors / 0 warnings；`verify-production-allowlist` 0 errors；全量链接 929 页 broken 0；**8 站尚未部署，线上仍为 P8 版本**。历史口径见 `docs/58` 与 `docs/50` 5.7。

## 2026-11-27 历史状态

- 当前 **365 个知识 ID**、365 篇 `published`、0 篇草稿、365 个双语对（730 个语言页）；首发 144 篇 + 基础覆盖/补篇/广度 221 篇。
- P8 已完成 124 篇通用四栏工作纸替换、79 篇第 5 张敏感性示意、35→7 组重复段、6 篇 `roleShort`→0、4 篇中英数字差集→0、依赖漏洞 2→0；另修 173 篇练习块错位。全站图 1,641（中英各一套，合计 3,282 个图注）、数值图 999/语言、来源 2,180、练习 3,647。
- 当前正文 1,195,290 字、最短 2,606；英文最短 1,614；`under2600=0`、`under1600English=0`、`under8Exercises=0`、`articlesUnder2NumericFigures=0`。
- `review.*` 与 `humanSignoff` 仍全部 `pending`；AI 两遍复核是编辑执行层，不冒充外部签字。P8 的自动 `audit:ai-review` 仍有 274 条 review prompt，是后续编辑队列，不是 274 篇事实复核失败。
- 2026-11-26 两批内容扩展仍是历史记录：当时 351 个 ID，第一批 12 篇、第二批 52 篇各新增“边界算例”；现在 365 篇已覆盖后续 P4—P8。完整记录见 `docs/58-content-debt-phase8-2026-11-26.md` 与 `docs/50-release-record-2026-11-26.md` 5.7。

## 目录结构

```text
content/
  templates/                 六类正文模板
  articles/
    eco-003-opportunity-cost/
      meta.json              共享元数据，一个知识 ID 一份
      zh.md                  中文正文与语言元数据
      en.md                  英文正文与语言元数据
```

目录名使用 `知识ID小写` 加英文 slug，例如 `eco-003-opportunity-cost`。目录名不承载内容状态；状态只以 `meta.json` 为准。

## 共享元数据

`meta.json` 至少包含：

| 字段 | 说明 |
| --- | --- |
| `id` | 首发主文登记中的稳定 ID |
| `owner` | 唯一主归属分站 |
| `moduleId` | 主要知识模块 ID |
| `type` | `concept`、`product`、`method`、`history`、`case`、`research` 之一 |
| `level` | `foundation`、`systematic`、`advanced` 之一 |
| `slug` | 中英文共用的文章地址段，小写连字符 |
| `learningObjectives` | 按 `zh-CN`、`en` 保存的学习目标 |
| `requiredPrerequisites` | 必需先修的知识 ID；必须是已登记主文 |
| `recommendedReading` | 建议阅读的知识 ID，不进入先修图 |
| `topics` | 按语言保存的主题名称 |
| `sources` | 可核查来源，见下文 |
| `version` | 文章版本号 |
| `status` | 编辑状态，见下文 |
| `review` | 历史签字字段；四类保持 `pending`，不参与发布门槛，不得填 AI 名称 |
| `machineReview` | 第一遍 AI 辅助复核层，见下节；不能单独作为发布依据 |
| `aiReview` | 第二遍独立 AI 编辑复核层，见下节；本项目发布门槛读取此层 |
| `authors`、`maintainer` | 作者与维护职责；没有真实人员时保持空值或 `null` |
| `created`、`updated` | ISO 日期 |

正文文件只保存 `lang`、`title`、`slug`、`summary` 和 Markdown 正文。中英文的 `slug` 必须相同；标题和摘要分别撰写，不把机器翻译冒充英文复核。

## 状态与发布门槛

状态依次为：

`planned` → `writing` → `fact-review` → `english-review` → `ready` → `published` → `needs-update` → `archived`

- `published` 必须同时满足：中英正文存在；四项 `machineReview` 与四项独立 `aiReview` 均为 `passed`，且 notes 写明实际查了什么；必需先修已存在且可读；来源、学习目标、主题、版本齐全；正文不含待核实占位符。`review` 是历史签字字段，不参与发布门槛，四类保持 `pending`。
- `ready` 表示内容已完成 AI 编辑复核，但仍未进入公开目录；只有构建脚本确认门槛后才可转为 `published`。
- 草稿可以包含待补字段，但不得被站点目录、搜索索引或站点地图收录。
- 不能通过修改状态字符串让草稿上线；`npm run check:content` 会重新核对正文、来源和复核证据。

## AI 复核层

2026-11-21 起，AI 复核分两遍执行：

1. `machineReview`：第一遍结构、事实、学科、英文、页面复核，`reviewer` 固定 `ai-assisted`；
2. `aiReview`：第二遍换方法、换顺序的独立编辑复核，`mode` 为 `ai-only`，`reviewer` 明确写 AI，四类 notes 写证据，发布门槛读取 `verdict`。

```json
"machineReview": {
  "reviewer": "ai-assisted",
  "checkedAt": "2026-11-01",
  "kinds": {
    "factual": { "state": "passed", "notes": ["复算了表 2 的三项比率，与正文一致"] },
    "subject": { "state": "passed", "notes": ["把“必然导致”改成“通常伴随”，并保留反例"] },
    "english": { "state": "passed", "notes": ["术语与 en.md 全文一致，无直译痕迹"] },
    "page": { "state": "passed", "notes": ["公式、SVG、内部链接与来源 URL 均存在"] }
  },
  "humanSignoff": "pending"
}
```

```json
"aiReview": {
  "mode": "ai-only",
  "reviewer": "Doubao (AI), independent editorial pass",
  "protocol": "docs/11-ai-only-review.md",
  "reviewedAt": "2026-11-21",
  "methods": ["rule-consistency", "source-first", "claim-first-adversarial", "bilingual-parity", "page-render"],
  "kinds": {
    "factual": { "state": "passed", "notes": ["来源原句、复算与边界条件"] },
    "subject": { "state": "passed", "notes": ["范围、深度、学习目标与非投资建议"] },
    "english": { "state": "passed", "notes": ["逐段对应、数字、引用与术语"] },
    "page": { "state": "passed", "notes": ["构建、移动端、图表与链接"] }
  },
  "verdict": "passed",
  "residualRisks": ["仍然存在的不确定性"]
}
```

- `state` 只能是 `passed`、`issues` 或 `not-run`；`passed` 必须至少写一条实质 notes，禁止空壳记录。
- `machineReview.reviewer` 固定 `ai-assisted`；`review.<kind>.reviewer` 里出现 AI/bot/model 等字样会被 `check:content` 判为错误，因为那是人类签字层。
- `humanSignoff` 是历史字段，保持 `pending`，不得写成 `passed`。
- `aiReview.verdict` 为 `passed` 前，四类 AI 复核必须全部 `passed`，并列出 `residualRisks`。
- `machineReview` 或 `aiReview` 不改变 `status`：文章仍 `writing`、`noindex`、不进公开目录；`check:release` 分别报告两层覆盖率。

## 来源记录

每条来源至少包含：

```json
{
  "id": "openstax-budget-constraint",
  "author": "OpenStax",
  "title": "Principles of Economics 3e, 2.1 ...",
  "publisher": "OpenStax",
  "url": "https://openstax.org/...",
  "accessed": "2026-10-30",
  "license": "CC BY-NC-SA 4.0",
  "reuse": "cite-only",
  "supports": {
    "zh-CN": "该来源支持的具体论点",
    "en": "the specific claim supported"
  }
}
```

`reuse` 说明本站对该来源做了什么，`check:content` 强制该字段：

- `cite-only`：只转述、短句引用并给出链接（默认，也是当前全部 882 条来源的状态）。许可仍为 `unknown` 时给出警告但不阻断；
- `reproduced`：把来源的数据表、成段文字或图表搬进正文。此时 `license` 不得为 `unknown`，且必须写 `licenseNote` 记录证据（条款 URL 加关键原句），否则 `check:content` 判错，发布门槛也会挡住。

`licenseNote` 记录可复核的许可证据，格式为"逐字关键句 + 证据 URL + 核对日期"；只写"应该可以免费用"不算证据。美国联邦政府作品按 17 U.S.C. §105 记录时，需在 `licenseNote` 说明这是法定依据、站点级声明是否逐页核对，以及页面内嵌的第三方图片或标志不在该记录范围内。

AI 输出、搜索摘要和二手转述不能作为关键事实的唯一来源。许可未知时写 `unknown`，不要写成“已获准”。正文引用的来源必须在 `sources` 中存在。

## 配图合同（2026-11-23，取代 2026-11-02 的“最少一张”底线）

2026-11-23 起，配图不是“有就行”，而是每篇正文的解释层。每篇主文至少 **3 张解释图**，常规文 4–5 张，长文/进阶文 5–7 张；每篇至少 **3 种图角色**（机制、算例/数据、比较、边界、时间线、证据、决策树中的三类）。方向图/知识地图最多 1 张，且不计入 3 张解释图。只把章节标题抄进四个框的“操作顺序图”视为模板图，不计入下限。

每张图制作前写一句图 brief（角色、回答的问题、读者能读出的差异/数字/条件、数据是真实还是教学示意、删除测试）；模板见 `content/templates/figure-brief.md`，图元库与图形规范见 `docs/16-figure-system.md`。图注必须“图 N：”起头，并写单位、样本/期间/假设或“示意/模拟”；数据图必须给出来源、口径和可读数据表。SVG 必须有 `<title>` 与 `<desc>`，同一篇内 id 唯一；新增图必须跑 `npm run audit:figures`，页面检查覆盖 320/390/768/1440px 与明暗主题。

`npm run audit:figures` 是配图层的独立门槛：它检查图数、角色、图注编号、单位/样本、SVG 无障碍、双语图数、模板图指纹、未闭合标签和 viewBox 越界，并输出 `.preview/figure-audit.json`。`check:content` 仍保留“concept 至少 1 图、research 结果节至少 1 图”的旧硬门槛，但通过它不等于达到本篇合同。

### 历史规则（2026-11-02 编辑裁定，保留审计追溯）

模板只给出小节的写法，未统一"必须有图"，多篇复核因此把"模板要求的图缺失"错记为待办。以下裁定适用于全站，复核与 `check:content` 按此判定：

1. **concept 类型**：必须有至少一个符合底线规则的 `<figure>`，放在它所解释的公式或算例旁边；不强制单独成节。同一条早先写的"必须有 `## 图表` 小节"于同日被本文裁定取代，理由是把图从它解释的文字旁移走会降低可读性（ECO-005 的供需图、FIN-017 的平衡图原本就紧邻正文）。图旁必须能读到文字摘要或数据表，`<figcaption>` 以"图 1："起头并写明单位、样本或假设来源。
2. **research 类型**：模板"结果"一节要求"效应方向、量级、不确定性和图形"，因此结果小节需至少一个 `<figure>`；若该篇的量级与不确定性已由表格完整承载，可用"文字摘要 + 可读数据表"替代，但须在 `machineReview` 中记录替代理由。
3. **method / history / product / case 类型**：模板未要求图形，不新增强制要求；此前按"缺图"记为待办的条目属误记，应撤销该条而不是补图。
4. **小节次序**：concept 模板中"例子与计算"与"适用条件"的先后允许互换（两节都存在即可），与 FIN-020 等已成文篇目一致；`图表` 小节位置固定在各类型模板所列位置。
5. **通用底线**：任何图不得把合成或教学曲线标成真实数据；跨主题比较图使用线色＋线型双重编码以适配明暗模式与语言配色；图下须有可复制的文字摘要或数据表。

缺图与规则冲突的处理顺序：先按类型判断是否必需，再决定补图或记录理由；不允许通过修改状态字符串绕过 `npm run check:content`。

## 学习目标规则（2026-11-02）

`meta.learningObjectives` 必须是本篇特有的、可观察的目标：写出读者要复算的公式、要判别的条款或要区分的口径，而不是"理解 X 的核心概念与机制""能在一个简单例子中应用 X"这类可在任一主题上替换标题的句子。

- 每种语言的目标数量必须一致（`check:content` 强制）。
- 模板填充句会被 `check:content` 判为错误（同时匹配中英文两代模板措辞），因此不能靠改写措辞绕开，只能写出真正可检验的目标。
- 目标应能与正文对应：读者完成本篇后，能否按目标做一遍并自查。若目标只能"知道/了解"，视为不合格。

## 就近归属规则（2026-11-02）

每条登记来源都必须在正文中被就近指向，而不是只在文末"来源/Sources"列出。可接受的形式：

1. 句末的 `[1]` 式编号引用（与 `meta.sources` 顺序一致）；或
2. 在主张旁写出机构/作者名（如"OpenStax 的《经济学原理》""美国 SEC 的初学者指南"）。

`check:content` 按 `citationGaps` 统计两种语言各自缺归属的来源数，目前只出警告。判定除编号与 `publisher`/`author`/域名外，还接受来源记录里的可选 `citeAs` 数组——用于正文用中文简称、而登记字段是英文全称的情形。**`citeAs` 必须逐条核对**：只有当正文确实在该主张旁写出了该简称时才允许填写，不得用它来消掉警告。填写前先读该篇正文里出现这个简称的那句话，确认它指的就是这条来源（例如时间表"可用证据"列里的版次、或"据 X 官方页面"之类表述）；若那句话只是把同名机构当成事件主体（如正文写"美联储把利率降到零"而这条来源是美联储历史页），不算归属，不得填。批量写入必须逐条断言：简称在正文原样检索不到就抛错回滚；这类一次性脚本不保留在仓库中。

补写归属句时还要防**重复插入**：同一脚本连跑两次会在小节末尾留下相邻的重复段落，而 `check:content` 不检查这一项——引用标记已经存在，`citationGaps` 不会变大，看起来一切正常。2026-11-02 第十八轮就因在一条命令里跑了两遍插入脚本产生 22 处重复段落，扫描清理后才提交。要求：一条命令只调用一次写入脚本；批量写入后跑邻接重复段落扫描并确认计数为 0。按段落扫描，按行扫描时兼容 CRLF 且中文短句阈值取 40 字符；一次性清理脚本不保留在仓库中。

## 来源条款限制外链

有些来源的条款不允许深链：LSEG（FTSE Russell 页面现跳转至 LSEG）条款原文为 "You may not frame, link or deep link this Website to any other website without our prior written consent"，Fidelity 要求外部链接必须解析到其域名首页。这类记录在来源里加 `publicLink`（`consent-required` 或 `homepage-only`），并遵守：

- 正文与来源清单**不写该 URL**，也不要用 `<https://…>` 自动链接或裸 URL——`check:content` 对此是硬错误。URL 只保留在 `meta.json` 里作为可核对的证据。
- `src/views/ArticlePage.astro` 看到 `publicLink` 就输出标题纯文本加一句说明，不输出 `<a>`。
- 未受限来源相反：正文必须逐条给出 URL（发布门槛检查）。
- 取证时页脚一行 "© … All rights reserved." 不算许可；站点级声明要写明它不是页级依据；读不到就保持 `license: "unknown"` 并写具体失败方式。

## 写作与检查

1. 先读 `docs/04-editorial-quality.md` 和对应分站计划，确认主归属与先修。
2. 从 `content/templates/` 选择模板，复制到新目录，不要直接改模板充当文章。
3. 中文与英文各自成文；数字、公式、条件、风险说明必须一致。
4. 运行 `npm run check:content`，再运行 `npm run build:site` 检查页面。
5. AI 复核记录由实际执行的 AI 填写；没有完成独立 `aiReview` 时保持缺失，文章保持草稿，不得把 `machineReview` 单独写成发布依据。

现有 **351 篇**双语样张：144 篇首发加 207 篇基础覆盖与补篇（含内容二期 41 篇第三主文与 8 篇短文补强，边界见 `docs/42-content-phase2-plan-2026-11-25.md`）。截至 2026-11-26，351 篇全部完成第一遍 AI 机器复核并写入 `machineReview`（351 篇四类全通过、0 篇未结项），**351 篇也已完成第二遍独立 `aiReview`，0 篇待做**。当前 **351 篇全部 `published`、0 篇草稿**；全站 1,452 张图、2,093 条来源、3,506 条练习，351/351 通过 `audit:figures`，0 篇少于 3 图、0 篇角色不足、图注与无障碍警告已清零；发布门 `check:release` 为 351 published、0 drafts、12 published charts、0 errors、0 warnings。**351 篇当前版本与两批内容扩展已于 2026-11-26 推送并部署到 8 个 GitHub Pages 站，`check:domain` 0 errors / 0 warnings、线上 770 个 sitemap 与抽查 URL 全部 200，第二批 52 篇中英 104 页全部含新增节**；`audit:content` 仍有 102 篇数字/单位提示与 6 条受限公开链接，内容季度批次与未关闭项见 `docs/42`、`docs/53` 与 `HANDOFF-NEXT-AI.md`。

## 知识点精读节

107 篇模块主文各有一处 `## 知识点精读`，英文对应 `## Knowledge-point review`，位置在 `## 练习` / `## 来源` / `## 关联` 之前。每个 register 知识点一个同名 h3，中英各四段：定义、机制、例子、边界。635 个点已全部 `verified`，不要新增第二节、不要改点名或删段；改动后重算 digest，并跑 `npm run check:knowledge:strict` 与 `npm run check:knowledge:sections`。结构与边界见 `docs/29-knowledge-depth-plan-2026-11-24.md` 与 `docs/41-knowledge-depth-635-2026-11-24.md`。
