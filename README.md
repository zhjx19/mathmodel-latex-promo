# mathmodel-latex · WorkBuddy 付费 Skill

> 一个安装在 **WorkBuddy** 中的技能：把 `.docx` 数学建模论文转成**可编译、可逐条对账**的竞赛 LaTeX 工程（内置国赛 CUMCM、美赛 MCM/ICM、研究生数学建模 GMCM、统计建模 NSMC、MathorCup 五套模板）。公式不丢变量，占位不靠猜。
>
> 不是独立软件、不是网页服务，也不是公开源码仓库——购买后在 WorkBuddy 里用自然语言触发；本仓库仅作展示与示例。

![30 秒流程演示](examples/demo.gif)

## 适合谁

- 论文已在 Word 排完，需要迁移到 `cumcmthesis-latex`（国赛）、`mcmthesis`（美赛）、`gmcmthesis`（研究生）、`nsmc`（统计建模）或 `MMCStyle`（MathorCup）模板交 LaTeX 与 PDF。
- 论文含 MathType OLE / Word 原生公式、并排图、自动编号表、交叉引用；普通直转丢变量或出双编号。
- 不愿一次性交整篇 Word，而是分次给内容、按指定章节逐步落位并复验。
- 需要统一术语强调，并要求保留逐条复核证据。

**不适合**：代写论文、一键全自动成稿、任意第三方 LaTeX 模板自动适配。

## 交付什么

- **可编译的 LaTeX 源文件包**：`main.tex`、`chapters/*.tex`、`figures/`、`bibliography/`，以及探查、草稿、对账、体检报告。
- **同时交付 PDF 需本机搭建 LaTeX 环境**：本技能不含 TeX 发行版、不在云端代编译。
- 不确定处显式写入 TODO 与对账清单，不擅自改写论文内容。

## 逐片段落入 LaTeX（增量排版）

不必一次交整篇 Word。可以分次给内容、指定章节位置，逐步落进已有 LaTeX 工程：

- **四种输入**：Word 片段（`.docx`）、纯文本、Markdown，或直接在对话里粘贴内容。
- **位置由你指定**：如「插到第 3.2 节末尾」「补进问题二的模型假设」，支持新建小节或追加到既有段落。
- **只动目标位置**：公式、图、表、题注按与全文转换一致的规则处理，不覆盖工程其他章节；可反复追加并复验。

与「整篇 Word 一次转换」互补，适合边写边排、按章节分次打磨的参赛流程。

## 实跑示例（脱敏）

样例为社区公开美赛 Word 模板（非参赛队论文）：263 段、5 表、13 条 MathType OLE 公式、TOC 26 条目。

| 产物 | 说明 |
|---|---|
| [demo.gif](examples/demo.gif) | 30 秒完整流程演示 |
| [sample-input.docx](examples/sample-input.docx) | 脱敏输入 Word |
| [main.pdf](examples/sample-output/main.pdf) | 草稿工程编译出的 13 页 PDF |
| [probe.md](examples/sample-output/probe.md) | 结构探查报告 |
| [ch-4.tex](examples/sample-output/ch-4.tex) | 生成的章节示例（表格、题注与 `\label`） |
| [draft_report.md](examples/sample-output/draft_report.md) | TODO、模板占位、告警、编号对照 |
| [draft_reconcile.md](examples/sample-output/draft_reconcile.md) | Word ↔ TeX 句子级对账 |
| [check_paper.json](examples/sample-output/check_paper.json) | PDF / 日志体检 |

样例中 `check_paper` 的 FAIL 与对账 FAIL 是**刻意保留的真实输出**：社区模板的摘要、附录清单/代码仍是占位，须按原稿替换。本技能不承诺一键全自动。详见 [examples/README.md](examples/README.md)。

## 定价与获取

- **¥10 一次性买断 WorkBuddy 付费 Skill**，无订阅、无按次计费。
- 渠道：**WorkBuddy 开放平台**（购买后在技能面板添加「mathmodel-latex」，或使用后台生成的资产分享链接）。
  - <!-- 上架后替换为实际分享链接：https://www.workbuddy.cn/share/asset?shareCode=...&sig=... -->
- 购买的是 Skill 使用权，不是源码所有权；核心实现不公开，本仓库不含可安装的 skill 文件。

## 本机 LaTeX 环境（仅当你要自己编译 PDF）

推荐 **TinyTeX + RStudio**。把下面提示词直接发给 WorkBuddy 即可自动搭建并验证：

> 请在我的电脑上搭建可编译数学建模 LaTeX 工程的环境：安装 R 与 RStudio；在 R 中运行 `install.packages("tinytex")` 与 `tinytex::install_tinytex()` 安装 TinyTeX（默认自动加入 PATH）；确认 `latexmk`、`xelatex`、`pdflatex`、`bibtex` 可用，且 TinyTeX 自带 `tlperl/bin/perl.exe` 可用；最后用 `latexmk --version`、`xelatex --version` 验证，并告诉我后续缺宏包时如何补装。不要改动我现有的论文文件。

手动安装（R / RStudio 控制台）：

```r
install.packages("tinytex")
tinytex::install_tinytex()
tinytex::tlmgr_version()
```

中文图文教程：[再次搭建Latex环境：TinyTex+RStudio](https://zhuanlan.zhihu.com/p/328585804)。国内网络推荐先下载 <https://yihui.org/tinytex/TinyTeX.zip> 再从本地离线安装：

```r
install.packages("tinytex")
tinytex:::install_prebuilt(pkg = "D:/TinyTeX.zip")   # pkg 指向下载的 zip
tinytex::tlmgr_repo(url = "https://mirrors.tuna.tsinghua.edu.cn/CTAN/")
```

编译缺包时按日志提示用 `tlmgr install <包名>` 或 `tinytex::tlmgr_install("<包名>")` 补装；官方站 <https://yihui.org/tinytex/>。

## 触发方式（在 WorkBuddy 里这样说）

- 「把这篇 Word 数学建模论文按国赛/美赛/研究生/统计建模/MathorCup LaTeX 模板排版」
- 「数学建模论文转 LaTeX」「用 cumcmthesis-latex、mcmthesis、gmcmthesis、nsmc 或 MMCStyle 排版」
- 「把摘要单独排一页」「把 AI 使用详情转成 LaTeX」「把支撑材料清单/附录代码排进论文」
- 「只给我第 3.2 节补这一段」「给少量术语统一加粗」

## 许可

本页文档采用 MIT 许可；`examples/` 内示例素材来自社区公开美赛模板，按原作者许可使用（含模板类文件 LPPL v1.3c+）。核心程序与模板资产不在此仓库分发，购买后通过 WorkBuddy 使用。
