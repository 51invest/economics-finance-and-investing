# 数据证据缓存目录

这里保存 2026-11-22 工作区清理时，从 `.scratch/pages/` 迁出的源页面缓存。只保留当前文章元数据或数据核验文档仍引用到的文件，共 55 个；不是完整网页档案，也不是新的授权依据。引用时仍以来源记录的原始 URL 和访问日期为准。

## 路径映射

- 旧路径：`.scratch/pages/<文件名>`
- 现路径：`docs/data-evidence/<文件名>`

少数已通过 `aiReview` 的文章，其 `meta.sources` 里保留了旧路径原文，以维持 `contentDigest` 的复核签名不变；这些旧路径按文件名映射到本目录，不代表旧目录仍然存在。不要为了改路径而重签复核，除非重新执行完整复核。

## 目录内文件

- `hicp-prc-hicp-esms-htm-.html`：Eurostat HICP 参考元数据，CHART-010/011 与数据集登记引用。
- `eia-copyrights_reuse.php.html`：EIA 版权与再利用页，数据集许可登记引用。
- `pink-oct2026.txt`：世界银行 Pink Sheet 2026-10 文本，多个商品月度序列定义引用。
- 其余文件按文章 ID 或来源缩写命名，供对应 `meta.json`、`chart-register.json`、`dataset-candidates.json` 的来源注记核对。

这些缓存可能含第三方页面全文，仅用于站内事实核对与许可留证；不要再分发为独立内容产品。
