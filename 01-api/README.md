# 01 · API 原始数据 · Raw GitHub API Responses

这里是 [anthropics/rattle PR #27「No Thanks」](https://github.com/anthropics/rattle/pull/27) 的 **GitHub REST API 原始回包备份**。每个 JSON 都是 GitHub 返回的内容原样保存；列表文件按页抓取后按顺序拼成一个数组，**没有增删或改写任何字段**。

> 抓取时间：**2026-12-27T04:22:42Z**（北京时间 2026-12-27 12:22:42，UTC+8）
> 认证方式：GitHub OAuth access token（只读抓取；浏览器端的登录令牌与它无关，也不会出现在这里）
> API 版本：REST `2022-11-28`（请求头 `X-GitHub-Api-Version: 2022-11-28`）

## 文件一览

| 文件 | 来源端点 | 顶层形状 | 条数 | 大小（约） |
| --- | --- | --- | ---: | ---: |
| [`pull-request.json`](pull-request.json) | `GET /repos/anthropics/rattle/pulls/27` | 单个对象 | 1 | 19 KB |
| [`issue.json`](issue.json) | `GET /repos/anthropics/rattle/issues/27` | 单个对象 | 1 | 7 KB |
| [`issue-comments.json`](issue-comments.json) | `GET /repos/anthropics/rattle/issues/27/comments?per_page=100&page=1..19` | 数组 | 1,877 | 3.15 MB |
| [`reviews.json`](reviews.json) | `GET /repos/anthropics/rattle/pulls/27/reviews?per_page=100&page=1..31` | 数组 | 3,040 | 4.94 MB |
| [`review-comments.json`](review-comments.json) | `GET /repos/anthropics/rattle/pulls/27/comments?per_page=100&page=1` | 数组 | 67 | 183 KB |
| [`commits.json`](commits.json) | `GET /repos/anthropics/rattle/pulls/27/commits?per_page=100&page=1` | 数组 | 1 | 3 KB |
| [`fetch-meta.json`](fetch-meta.json) | 抓取记录（非 GitHub 返回，由整理者生成） | 对象 | — | 2 KB |

`fetch-meta.json` 记下了抓取时间、每个文件的端点、分页数、条数与快照计数，方便校验。

## 这一份数据里有什么

- **PR**：`title` = `No Thanks`；`state` = `closed`；`merged` = `false`；作者 `bond15`；创建于 `2026-12-18T17:58:10Z`，于 `2026-12-22T21:48:59Z` 被关闭（未合并）；`updated_at` = `2026-12-27T04:15:35Z`。
- **改动规模**：`changed_files` = 59,151；`additions` = 0；`deletions` = 13,271,239；`commits` = 1（`7caae6aff48f3a6f19cfbbc8a2e556cfd074f8ca`，message `fixed`）。
- **讨论**：`issue-comments.json` 共 **1,877** 条（**1,725** 位不同作者；其中 1,140 条提到 LGTM）。
- **审查**：`reviews.json` 共 **3,040** 条，`APPROVED` 2,846 · `COMMENTED` 171 · `CHANGES_REQUESTED` 23（2,724 位审查者）。
- **行内批注**：`review-comments.json` 共 **67** 条，每条的 `diff_hunk` 原始代码片段也在其中。
- **Reactions**：`issue.json` 的 `reactions` 汇总：总数 **19,549**（`+1` 11,720 · `-1` 441 · `laugh` 2,324 · `hooray` 1,580 · `confused` 285 · `heart` 1,421 · `rocket` 1,125 · `eyes` 653）。

## 小提示（读到差异时别惊讶）

- PR 对象里的 `review_comments` 字段写着 `68`，而 `/pulls/27/comments` 实际返回的是 **67** 条可读取记录（GitHub 的计数可能包含已删除留言或口径差异）。本备份以实际接口返回的 67 条为准，两个数字都原样保留在数据里。
- `issue.json` 的 `reactions` 是 **汇总计数**，不是逐人列表。本文档没有抓取逐条 reactions 的参与用户列表（那会多出约两万条记录）。
- 列表用 `per_page=100` 分页抓取：`issue-comments.json` 19 页（最后 77 条），`reviews.json` 31 页（最后一页 40 条），其余 1 页。
- GitHub API 对每个对象都会返回大量 `*_url` 模板字段、头像 `user.avatar_url`、`node_id` 等；全部原样保留。评论正文里的原 HTML 注释（如 `claude-approvals` 的 reasoning 标记）也保留。

## 如何对照阅读

- 想读原文排好版的 → [`../02-markdown-original/README.md`](../02-markdown-original/README.md)
- 想看中文 / 日本語 / 한국어 / Русский / Español / Français / Deutsch / 繁體中文 的机器翻译 → [`../03-markdown-multilingual/README.md`](../03-markdown-multilingual/README.md)

## 再抓一次

在 GitHub REST API 里重新请求上面表格中的端点即可刷新。未认证请求每小时只有 60 次（且共用出口 IP 容易 429），这个 PR 的分页请求合计约 54 次，建议使用带 `public_repo` 权限（或 fine-grained Issues/Contents 读权限）的已认证会话，并加上 `Accept: application/vnd.github+json` 与 `X-GitHub-Api-Version: 2022-11-28`。

---

本目录只是公开数据的只读备份；PR 正文、评论、审查与表情内容的版权归原作者们所有，不代表本备份仓库整理者的立场。GitHub 与本备份无隶属关系。
