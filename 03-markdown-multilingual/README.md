# 🤖 多语言翻译版 · Multilingual Edition

这里是 [anthropics/rattle PR #27](https://github.com/anthropics/rattle/pull/27) 原文的机器翻译版，方便不同语言的读者了解这场「No Thanks」吃瓜现场～♪

> ⚠️ **机器翻译提示**：翻译正文由 Microsoft Translator 生成，爱莉做了 Markdown 结构保护（链接、代码块、图片、@提及、emoji 短代码都原样保留），但机器翻译仍可能有误或生硬之处。**请以 [原文整理版](../02-markdown-original/README.md) 与 GitHub 原文为准。**

## 已收录语言

| 语言 | 目录 |
| --- | --- |
| 简体中文 | [zh-Hans/](zh-Hans/README.md) |
| 繁體中文 | [zh-Hant/](zh-Hant/README.md) |
| 日本語 | [ja/](ja/README.md) |
| 한국어 | [ko/](ko/README.md) |
| Русский | [ru/](ru/README.md) |
| Español | [es/](es/README.md) |
| Français | [fr/](fr/README.md) |
| Deutsch | [de/](de/README.md) |

每种语言都包含：PR 概况与作者原文的翻译、1,877 条讨论的翻译、3,040 条审查留言的翻译、67 条行内批注的翻译。

## 技术小秘密

- 翻译前先去重：相同的评论（比如成百上千条 LGTM）只翻一次，再把同一份译文放回它们的原位置。
- 结构保护：先把围栏代码块、行内代码、Markdown 图片 / 链接（链接文字会另外翻译）、HTML 标签、裸链接、@提及与 `:emoji:` 短代码请进 `{{RPLn}}` 占位口袋，只送自然语言去翻译，翻完再还原并校验占位符是否齐全。
- 翻译引擎：微软 Edge 翻译的新端点 `edge.microsoft.com/translate/translatetext`（无需令牌；仅用于本备份，请勿滥用）。
- 完整度：简体中文、繁體中文、日本語、한국어、Русский、Español、Français 均为 1,387 / 1,388 个可翻译单元成功；Deutsch 为 1,386 / 1,388。唯一在所有语言里都回退为原文的是一条「链接套图片」的 LGTM 迷因（原始嵌入保留）；德语另有一条长评论因占位符校验失败而保留英文原文。其余正文均为机器翻译。
- 原文图片：所有评论与审查里的图片在每种语言里都保留原图地址与原始嵌入（`![]()` / `<img>`），只翻译图片周围的文字；20 条带图审查留言同样在表格中标记 `🖼️ ↓`，并在每部分表格下方的「Image-bearing reviews」区块中完整显示。图片托管在原作者的 GitHub 附件或外部图床，若原图失效则可能无法显示。
- 语言：简体中文 (`zh-Hans`)、繁體中文 (`zh-Hant`)、日本語 (`ja`)、한국어 (`ko`)、Русский (`ru`)、Español (`es`)、Français (`fr`)、Deutsch (`de`)；原文（以英文为主）见 [原文整理版](../02-markdown-original/README.md)。
