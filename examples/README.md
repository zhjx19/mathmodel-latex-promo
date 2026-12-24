# 样例演示（脱敏）

![30 秒流程演示](demo.gif)

## 来源与脱敏

- `sample-input.docx`：社区公开美赛 Word 模板（非任何参赛队论文），已替换 `docProps/core.xml` 中的真实修改者姓名；`Team #1111111` 等为原模板自带占位。
- `sample-output/`：完整链路实跑产物，未做美化或结果挑选：
  - `main.pdf`：草稿工程编译出的 13 页 PDF
  - `probe.md`：结构探查报告
  - `ch-4.tex`：生成的 LaTeX 章节示例（表格、题注与 `\label`）
  - `draft_report.md`：草稿 TODO、模板占位、告警与编号对照
  - `draft_reconcile.md`：Word ↔ TeX 句子级对账
  - `check_paper.json`：PDF / 日志体检结果

## 样例实测数据

| 环节 | 结果 |
|---|---|
| 结构探查 | 263 段、5 表、13 条 MathType OLE 公式、TOC 26 条目 |
| 公式转换 | 13/13 转出、0 warnings |
| 全文草稿 | 11 章 + `abstract.tex`，回填标题/关键词/章节接线；TODO 5 条、模板占位 5 处、告警 33 条 |
| 编译 | 13 页 PDF，warnings=1 |
| 源码门禁 | PASS（files=17、labels=9、0 FAIL / 0 WARN） |
| PDF 体检 | 6 PASS / 2 WARN / 1 FAIL（正确报出摘要与附录 A/B 的模板占位） |
| 自动对账 | Word 118 句 ↔ TeX 138 句，102 条差异（ratio=0.8644，FAIL） |

**注意**：`check_paper` 的 FAIL 与对账 FAIL 是刻意保留的真实输出——社区模板的摘要、附录清单/代码和参考文献仍是模板占位，须按原稿替换后才算完成。不承诺一键全自动，所有不确定处都写入 TODO 与对账报告。
