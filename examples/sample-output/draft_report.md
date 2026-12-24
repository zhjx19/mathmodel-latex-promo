# draft_report.md — 全文草稿生成报告

- 源文件：`examples/sample-input.docx`
- 目标工程：`<demo-project>`
- 生成：章节 11、段 263；图 1、表 4、公式 5；列表项 21；脚注 0；交叉引用 0/0 已解析
- 待补 TODO 5 条；告警 33 条

## 章节文件

| 文件 | 标题 | 标题数 | 块数 |
| --- | --- | ---: | ---: |
| chapters/ch-1.tex | Introduction | 4 | 10 |
| chapters/ch-2.tex | Assumptions and Justification | 1 | 9 |
| chapters/ch-3.tex | Notations | 1 | 2 |
| chapters/ch-4.tex | Model Ⅰ : …. ( For Problem 1) | 3 | 20 |
| chapters/ch-5.tex | Model Ⅱ: … (For Problem 2) | 2 | 10 |
| chapters/ch-6.tex | Model Ⅲ: … (For Probem 3) | 3 | 14 |
| chapters/ch-7.tex | Model Analysis and Sensitivity Analysis | 4 | 5 |
| chapters/ch-8.tex | Strength and Weakness | 3 | 11 |
| chapters/ch-9.tex | Further Discussion | 1 | 4 |
| chapters/ch-10.tex | References | 1 | 22 |
| chapters/ch-11.tex | Appendix | 3 | 43 |

## main.tex 回填

- 标题：已写入；关键词：已写入；摘要：未写入（已写占位标记，需补写）；章节 \input：已重排

## 模板占位（必须替换/删除）

| 文件 | 占位标记 | 说明 |
| --- | --- | --- |
| chapters/abstract.tex | `（摘要待补` | 摘要未识别，已写占位待补 |
| chapters/appendix.tex | `（按文件名或源码填写说明）` | 附录 A 文件清单说明仍是模板占位（用 support_assets.py list-files） |
| chapters/appendix.tex | `example\_file.xlsx` | 附录 A 仍含模板示例条目（用 support_assets.py list-files） |
| chapters/appendix.tex | `（在此排版支撑材料中的程序源文件。）` | 附录 B 代码仍是模板占位（用 \inputcode 源文件） |
| bibliography/ref.bib | `（作者）` | 参考文献仍是模板占位条目 |

## 草稿文本对账（Word vs chapters/*.tex）

- 结论：**FAIL（超出草稿阈值）**；Word 118 句 / TeX 139 句；差异 102 句，差异率 0.8644（草稿阈值 ≤ 0.1；句级相似度阈值 0.93）
- 局限：未比对公式、表格、图/表题注、代码、参考文献条目；完整报告见 `draft_reconcile.md`
- TEX-ONLY/CHANGED 摘要样：“（摘要待补，见 draft report.md）”；“References”；“Liu Weiguo, Chen Zhaoping, ZhangYin.”
- WORD-ONLY 摘要样：“Summary Sheet”；“Optimal water strategy in China”；“In China, with the increase of the population, the”
## 编号对照说明（Word 原编号 → LaTeX 自动编号）

- 表：Word 原编号 1 → LaTeX 自动编号 2（表 3）
- 表：Word 原编号 11 → LaTeX 自动编号 4（表 5）
- 公式：Word 原编号 (1) → LaTeX 自动编号按顺序（段 78）

## 交叉引用未解析

- 无

## TODO 清单（逐条核对/补录）

- [ ] 摘要：未识别“摘要/Abstract”标题段，chapters/abstract.tex 已写占位标记“（摘要待补）”，需按原稿补写
- [ ] 表 2：表未找到题注段（表 N ...），需补 \caption/\label
- [ ] 表 4：表未找到题注段（表 N ...），需补 \caption/\label
- [ ] chapters/appendix.tex：附录 A 文件清单说明仍是模板占位（用 support_assets.py list-files）
- [ ] bibliography/ref.bib：参考文献仍是模板占位条目

## 告警

- 一级标题前存在表格（摘要区），未纳入草稿，需手工处理
- 表 3 有 8 列，属宽表，需核对是否改用 longtable/小字号
- 表 4 有 8 列，属宽表，需核对是否改用 longtable/小字号
- 表 5 有 6 列，属宽表，需核对是否改用 longtable/小字号
- 段 218：等宽段落转为 verbatim 草稿；附录代码请以支撑材料源文件为准
- 段 219：等宽段落转为 verbatim 草稿；附录代码请以支撑材料源文件为准
- 段 220：等宽段落转为 verbatim 草稿；附录代码请以支撑材料源文件为准
- 段 221：等宽段落转为 verbatim 草稿；附录代码请以支撑材料源文件为准
- 段 222：等宽段落转为 verbatim 草稿；附录代码请以支撑材料源文件为准
- 段 223：等宽段落转为 verbatim 草稿；附录代码请以支撑材料源文件为准
- 段 224：等宽段落转为 verbatim 草稿；附录代码请以支撑材料源文件为准
- 段 225：等宽段落转为 verbatim 草稿；附录代码请以支撑材料源文件为准
- 段 226：等宽段落转为 verbatim 草稿；附录代码请以支撑材料源文件为准
- 段 227：等宽段落转为 verbatim 草稿；附录代码请以支撑材料源文件为准
- 段 228：等宽段落转为 verbatim 草稿；附录代码请以支撑材料源文件为准
- 段 229：等宽段落转为 verbatim 草稿；附录代码请以支撑材料源文件为准
- 段 230：等宽段落转为 verbatim 草稿；附录代码请以支撑材料源文件为准
- 段 231：等宽段落转为 verbatim 草稿；附录代码请以支撑材料源文件为准
- 段 232：等宽段落转为 verbatim 草稿；附录代码请以支撑材料源文件为准
- 段 233：等宽段落转为 verbatim 草稿；附录代码请以支撑材料源文件为准
- 段 234：等宽段落转为 verbatim 草稿；附录代码请以支撑材料源文件为准
- 段 235：等宽段落转为 verbatim 草稿；附录代码请以支撑材料源文件为准
- 段 236：等宽段落转为 verbatim 草稿；附录代码请以支撑材料源文件为准
- 段 238：等宽段落转为 verbatim 草稿；附录代码请以支撑材料源文件为准
- 段 239：等宽段落转为 verbatim 草稿；附录代码请以支撑材料源文件为准
- 段 240：等宽段落转为 verbatim 草稿；附录代码请以支撑材料源文件为准
- 段 241：等宽段落转为 verbatim 草稿；附录代码请以支撑材料源文件为准
- 段 242：等宽段落转为 verbatim 草稿；附录代码请以支撑材料源文件为准
- 模板占位：chapters/appendix.tex → 附录 A 文件清单说明仍是模板占位（用 support_assets.py list-files）
- 模板占位：chapters/appendix.tex → 附录 A 仍含模板示例条目（用 support_assets.py list-files）
- 模板占位：chapters/appendix.tex → 附录 B 代码仍是模板占位（用 \inputcode 源文件）
- 模板占位：bibliography/ref.bib → 参考文献仍是模板占位条目
- 文本对账未过草稿阈值：差异 102/118 句（句子相似度阈值 0.93）→ ratio=0.8644 > 0.1；逐条看 draft_reconcile.md（先查模板占位、未识别摘要/关键词/前置内容、正文缺段）

## 下一步

1. 逐条核对本报告 TODO/告警；表格合并、图题缺失、公式失败必须人工处理。
2. 编译：`build_paper.py <project> --route cumcm --target main --clean`。
3. 源码门禁：`lint_tex.py <project>`；`check_paper.py` 已能检出模板占位；渲染目视 `render_pages.py ...`。
4. 草稿不替代人工撰写：正文措辞、公式核对、表格核对、术语强调（`emphasize_terms.py --candidates`）按流程补做。
