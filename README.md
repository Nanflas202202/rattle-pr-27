# rattle-pr-27

> A backup for this legendary PR.

[anthropics/rattle PR #27「No Thanks」](https://github.com/anthropics/rattle/pull/27) 的完整数据备份 —— 用三种形态保存这场 GitHub 上的「吃瓜现场」：**原始 API 数据**、**Markdown 原文整理版**、**Markdown 多语言翻译版**。

这个 PR 由 `bond15` 在 2026-12-18 提出，内容是删除整个仓库（59,151 个文件、−13,271,239 行、+0 行）。它被管理员于 2026-12-22 关闭、未合并，却成了大家玩梗、宣泄与讨论的出口，收获了 3,000 多条审查、1,877 条评论与近 2 万个 reactions。原 PR 页面因为体量太大常常 504，所以有了这份便于阅读的备份～

**数据快照抓取时间：2026-12-27 12:25 (UTC+8) / 2026-12-27T04:25:01Z** · 来源：GitHub REST API（已认证只读）

## 📊 一眼看懂

| 项目 | 数据 |
| --- | --- |
| 仓库 / PR | `anthropics/rattle` · [#27](https://github.com/anthropics/rattle/pull/27) |
| 标题 | **No Thanks** |
| 作者 | [bond15](https://github.com/bond15) |
| 状态 | **Closed · 未合并**（2026-12-22 21:48 UTC 关闭） |
| 合并方向 | `bond15:version2` → `anthropics:main` |
| 改动规模 | +0 / −13,271,239 行 · 59,151 个文件 · 1 个提交（`7caae6a`，message：`fixed`） |
| 讨论 | **1,877** 条评论 · 1,725 位发言人（其中 1,140 条提到 LGTM） |
| 审查 | **3,040** 条：`APPROVED` 2,846 · `COMMENTED` 171 · `CHANGES_REQUESTED` 23（2,724 位审查者） |
| 行内批注 | **67** 条 |
| Reactions | **19,549** 个：👍 11,720 · 👎 441 · 😄 2,324 · 🎉 1,580 · 😕 285 · ❤️ 1,421 · 🚀 1,125 · 👀 653 |

## 🗂 三个版本

| # | 版本 | 位置 | 内容 |
| --- | --- | --- | --- |
| **01** | **API 返回数据**（Raw） | [`01-api/`](01-api/README.md) | GitHub REST API 的原始 JSON 回包，一字不改：`pull-request.json`、`issue.json`、`issue-comments.json`（1,877）、`reviews.json`（3,040）、`review-comments.json`（67）、`commits.json`（1）、`fetch-meta.json`。约 8.3 MB。 |
| **02** | **MD 原文整理版**（Original language） | [`02-markdown-original/`](02-markdown-original/README.md) | 15 个 Markdown 文件：PR 概况与作者原文；全部 1,877 条评论（分 8 部分）；全部 3,040 条审查（分 4 部分的表格）；67 条行内批注（含被批注的代码片段）。**正文保持作者原文**（以英文为主，含少量中文、俄语、阿拉伯语等），只做结构化排版、加序号 / 时间 / 链接。约 1.1 MB。 |
| **03** | **MD 多语言翻译版**（Multilingual） | [`03-markdown-multilingual/`](03-markdown-multilingual/README.md) | 与原文版同样的结构，翻译成 **8 种语言**：[简体中文](03-markdown-multilingual/zh-Hans/README.md) · [繁體中文](03-markdown-multilingual/zh-Hant/README.md) · [日本語](03-markdown-multilingual/ja/README.md) · [한국어](03-markdown-multilingual/ko/README.md) · [Русский](03-markdown-multilingual/ru/README.md) · [Español](03-markdown-multilingual/es/README.md) · [Français](03-markdown-multilingual/fr/README.md) · [Deutsch](03-markdown-multilingual/de/README.md)。约 9.1 MB。 |

### 🖼 原文图片保留说明

- **评论区的图片**：88 条带图评论（共 89 处真实图片）在原文版与 8 种翻译版里全部保留原始嵌入——78 个 HTML `<img>` 标签与 11 个 Markdown 图片按原图地址显示，不转存、不替换。另外 3 个是原作者上传失败留下的 `![Uploading …]()` 占位（没有 URL，本身不是可显示的图片）。
- **带图的审查留言**：20 条审查留言里带图片（其中 17 个是 HTML `<img>`、3 个是 Markdown 图片 / GIF）。它们在表格的「留言」列标为 `🖼️ ↓`，并在每部分表格下方的「🖼️ 带图的审查留言 / Image-bearing reviews」专属区块里完整展示，原文版与 8 种翻译版都让图片直接渲染。
- 图片仍指向 GitHub / 原作者提供的外部图床地址（如 `github.com/user-attachments/...`、`media.tenor.com`、`media3.giphy.com`、`lgtm.lol`），本备份不镜像图片二进制；若原图被删除或网络不通，可能无法显示。

### 01 · API 原始数据

原汁原味，适合做二次分析或重新排版。详见 [`01-api/README.md`](01-api/README.md)（含每个文件对应的端点、分页数、条数，以及两个容易疑惑的小口径：PR 对象的 `review_comments` 计数为 68 而接口实际返回 67 条；`issue.reactions` 是汇总而非逐人列表）。

### 02 · MD 原文整理版

- 打开 [`02-markdown-original/README.md`](02-markdown-original/README.md) 即可按索引阅读。
- 每条评论 / 审查 / 批注都保留了 GitHub 原文链接（`#issuecomment-…`、`#pullrequestreview-…`、`#discussion_r…`）。
- 原文里的 Markdown、HTML 标签、图片、链接、@提及均原样保留；评论正文里的 HTML 注释（如 `claude-approvals` 的隐藏 reasoning 标记）也保留在文件中。
- 时间统一显示为 **UTC+8（北京时间）**。

### 03 · MD 多语言翻译版

- ⚠️ **翻译正文由机器翻译生成（Microsoft Translator），仅供参考**，可能有错误或生硬之处；以原文整理版 / GitHub 原文为准。
- 翻译前做了 Markdown 结构保护：围栏代码块、行内代码、图片、链接 URL、HTML 标签、@提及、`:emoji:` 短代码都原样保留；Markdown 链接的文字会另外翻译后放回。
- 相同的文本（比如成百上千条 LGTM）只翻译一次，再把同一译文放回各自位置。
- 8 种语言 × 15 个文件；各语言 `README.md` 有本地化的小目录与统计表。
- 完整度：7 种语言为 1,387 / 1,388 个可翻译单元成功；德语 1,386 / 1,388。一条「链接套图片」的 LGTM 迷因在所有语言里回退为原文（图片嵌入原样保留）；德语另有一条长评论因占位符校验失败保留英文原文。详见 [`03-markdown-multilingual/README.md`](03-markdown-multilingual/README.md)。

## 📁 目录结构

```text
rattle-pr-27/
├─ README.md
├─ 01-api/                         # API 原始回包（JSON，未改动）
│  ├─ README.md
│  ├─ fetch-meta.json
│  ├─ pull-request.json
│  ├─ issue.json
│  ├─ issue-comments.json         # 1,877 条
│  ├─ reviews.json                # 3,040 条
│  ├─ review-comments.json        # 67 条
│  └─ commits.json                # 1 条
├─ 02-markdown-original/           # MD 原文整理版（15 个文件）
│  ├─ README.md
│  ├─ 01-pr.md
│  ├─ 02-comments-part-01.md … 02-comments-part-08.md
│  ├─ 03-reviews-part-01.md … 03-reviews-part-04.md
│  └─ 04-review-comments.md
└─ 03-markdown-multilingual/       # MD 多语言翻译版
   ├─ README.md                    # 语言索引 + 翻译说明
   └─ zh-Hans/ · zh-Hant/ · ja/ · ko/ · ru/ · es/ · fr/ · de/
      ├─ README.md
      ├─ 01-pr.md
      ├─ 02-comments-part-01.md … 02-comments-part-08.md
      ├─ 03-reviews-part-01.md … 03-reviews-part-04.md
      └─ 04-review-comments.md
```

## 📝 说明

- 所有时间均以 **UTC+8（北京时间）** 呈现；原始 ISO 时间与字段在 `01-api/` 的 JSON 里。
- 评论 / 审查 / 批注的文字、图片与链接版权归各原作者所有；本仓库只是公开讨论的只读备份，与 GitHub、Anthropic 无隶属关系，也不代表整理者的立场。
- 数据是 **2026-12-27 12:25 (UTC+8)** 的快照；之后新增的内容不会自动出现。要刷新，可参考 [`01-api/README.md`](01-api/README.md) 的「再抓一次」。
- 配套的交互式吃瓜页面（带登录、同步、评论与 reaction）在另一个仓库的 `pages/rattle/` 里；本仓库专注于「把数据好好存下来」。
