# probe.md — Word 结构探查

源文件：`examples\sample-input.docx`

## 概览

- 段落数：263；表格数：5；节数：4
- 图片：1（inline 1 / anchor 0）
- 公式：display 6 / inline 7（其中表内 1 条；OMML 0 / OLE 13）
- 域：{'TOC': 1, 'PAGEREF': 26}
- 列表段：21；脚注：0；交叉引用：0
- 等宽字体段：24
- 字体集合：Courier New, Times New Roman, 宋体, 黑体

## 标题

| 段 | 层级 | 编号 | 文本 | 告警 |
|---:|---:|---|---|---|
| 20 | 1 | 1 | 1 Introduction |  |
| 21 | 2 | 1.1 | 1.1 Background |  |
| 28 | 2 | 1.2 | 1.2 Problem Restatement |  |
| 30 | 2 | 1.3 | 1.3 Model Preparation |  |
| 33 | 1 | 2 | 2 Assumptions and Justification |  |
| 42 | 1 | 3 | 3 Notations |  |
| 45 | 1 | 4 | 4 Model Ⅰ : …. ( For Problem 1) |  |
| 46 | 2 | 4.1 | 4.1 Population forecast |  |
| 48 | 3 | 4.1.1 | 4.1.1 …… |  |
| 67 | 1 | 5 | 5 Model Ⅱ: … (For Problem 2) |  |
| 68 | 2 | 5.1 | 5.1 South-to-north water diversion strategy |  |
| 80 | 1 | 6 | 6 Model Ⅲ: … (For Probem 3) |  |
| 81 | 2 | 6.1 | 6.1 … |  |
| 82 | 3 | 6.1.1 | 6.1.1 … |  |
| 94 | 1 | 7 | 7 Model Analysis and Sensitivity Analysis |  |
| 95 | 2 | 7.1 | 7.1 … |  |
| 98 | 3 | 7.1.1 | 7.1.1 … |  |
| 100 | 2 | 7.2 | 7.2 … |  |
| 102 | 1 | 8 | 8 Strength and Weakness |  |
| 103 | 2 | 8.1 | 8.1 Strength |  |
| 108 | 2 | 8.2 | 8.2 Weakness |  |
| 114 | 1 | 9 | 9 Further Discussion |  |
| 119 | 1 |  | References |  |
| 215 | 1 |  | Appendix |  |
| 216 | 2 |  | Appendix 1 … |  |
| 243 | 2 |  | Appendix 2: … |  |

## 图

| 段 | 张数 | 并排 | 媒体 | 题注 | 子图题注 |
|---:|---:|---|---|---|---|
| 63 | 1 | 否 | word/media/image11.emf | Fig.1 1990-2025 Population growth model block | — |

## 表

| 序号 | 行 | 列 | 合并格 | 宽表风险 | 含图 | 含公式 | 题注 | 首行预览 |
|---:|---:|---:|---:|---|---|---|---|---|
| 1 | 1 | 3 | 0 | 否 | 否 | 否 | （未识别） | Problem ChosenA / 2026MCM/ICMSummary Sheet / Team Control Number1111111 |
| 2 | 7 | 2 | 0 | 否 | 否 | 否 | （未识别） | Symbols / Definitions |
| 3 | 6 | 8 | 0 | 是 | 否 | 否 | Table 1 The region population statistics data | Year / 1990 / 1991 / 1992 / 1993 / 1994 / 1995 / 1996 |
| 4 | 7 | 8 | 0 | 是 | 否 | 否 | （未识别） | Year / 1990 / 1991 / 1992 / 1993 / 1994 / 1995 /  |
| 5 | 8 | 6 | 0 | 是 | 否 | 否 | Table 11 Manpower cost | Human commitment / wage / Management fee / Unkeep / Repair charge / Total |

## 公式

- display 公式 6 条；编号：[1, 2]；缺号区间：无

| 位置 | 编号 | 源 | LaTeX（OMML/OLE→LaTeX） |
|---:|---:|---|---|
| 段53 | 1 | OLE | `r(x)=r_0\left(1-\frac{x}{x_m}\right)` |
| 段56 | 2 | OLE | `\left\{ \begin{array}{c} \frac{dx}{dt}=r_{0}\left(1-\frac{x}{x_{m}}\right)x \\ x(2000)=12.6743 \end{array} \right\}` |
| 段58 |  | OLE | `x(t)=\frac{x_{m}}{1+\left(\frac{10000x_{m}}{126743}-1\right)e^{-r(t-2000)}}` |
| 段78 | 1 | OLE | `\left\{ \begin{array}{c} y_{21}=\sum_{j=1}^{7} x_{4ij}=6.2944 \\ y_{22}=y_{21}=6.2944 \end{array} \right\}` |
| 段89 |  | OLE | `y_{31}=\sum_{k=1}^{3} x_{5ij}=27+28+24=79` |
| 表2 |  | OLE | `x_{m}` |

## 列表（自动编号）

| 段 | numId | ilvl | 格式 | 标签 | 文本 |
|---:|---:|---:|---|---|---|
| 段120 | 23 | 0 | decimal | [1] | Liu Weiguo, Chen Zhaoping, ZhangYin. Matlab program design and application[M]. Beijing: Higher educa |
| 段121 | 23 | 0 | decimal | [2] | Barman R, Jain A K, Liang M. Climate-driven uncertainties in modeling terrestrial energy and water f |
| 段122 | 23 | 0 | decimal | [3] | Jiang Qiyuan, Xie Jinxing, Ye Jun. Mathematical modeling(3rd ed)[M]. Beijing: Higher education press |
| 段123 | 23 | 0 | decimal | [4] | Hu Shouxin, Li Bainian. Based on the MATLAB mathematical experiment[M], Beijing: Science press, 2004 |
| 段124 | 23 | 0 | decimal | [5] | Zhang Ruifeng. Proficient in MATLB6.5[M], Beijing: China water conservancy and hydropower press, 200 |
| 段125 | 23 | 0 | decimal | [6] | Dong Wenyong. Optimization technology and mathematical modeling[M]. Beijing: Tsinghua university pre |
| 段126 | 23 | 0 | decimal | [7] | Chen Dongyan. Mathematical modeling[M], Beijing: Science press, 2007. |
| 段127 | 23 | 0 | decimal | [8] | Hu Shouxin, Li Bainian. Based on the MATLAB mathematical experiment[M], Beijing: Science press, 2004 |
| 段128 | 23 | 0 | decimal | [9] | Yuan Jiazu. Implementation of the west to solve the water problem of international thinking[J]. Lin  |
| 段129 | 23 | 0 | decimal | [10] | Liu Dingxiang, Fan Junhua. Statistical basis[M]. The capital normal university press 2009. |
| 段130 | 23 | 0 | decimal | [11] | Li Xiaochao. China statistical yearbook[M]. China statistical publishing house, 2008. |
| 段131 | 23 | 0 | decimal | [12] | He Qiang, Jing Wenyong. Introduction to environmental science[M]. Beijing: Tsinghua university press |
| 段132 | 23 | 0 | decimal | [13] | TIAN Xu-dong, WANG Quan. Study of pollution loading and water environmental capacity of Qiantang Riv |
| 段133 | 23 | 0 | decimal | [14] | Wang Lu. Statistical software SPSS experimental instruction[M], Chengdu: Southwest jiao tong univers |
| 段134 | 23 | 0 | decimal | [15] | Lu Wendai. SPSS for Windows Statistical analysis[M]. Beijing: Publishing house of electronics indust |
| 段135 | 23 | 0 | decimal | [16] | Xie Jinxing, Optimization modeling and LINDO/LINGO[M]. Beijing: Tsinghua university press, 2006. |
| 段136 | 23 | 0 | decimal | [17] | Hu Shouxin, Li Bainian. Based on the MATLAB mathematical experiment[M], Beijing: Science press, 2004 |
| 段247 | 24 | 0 | decimal | 1. | OpenAI ChatGPT (Nov 5, 2023 version, ChatGPT-4,) |
| 段250 | 24 | 0 | decimal | 2. | OpenAI Ernie (Nov 5, 2023 version, Ernie 4.0) |
| 段253 | 24 | 0 | decimal | 3. | Github CoPilot (Feb 3, 2024 version) |
| 段256 | 24 | 0 | decimal | 4. | Google Bard (Feb 2, 2024 version) |

## 脚注

未检测到脚注。

## 交叉引用（域）

- 目录域：`TOC \o "1-3" \h \z \u`（26 条目录项，26 个 PAGEREF）→ LaTeX 用 `\tableofcontents` 重建

## 题注清单

| 类型 | 编号 | 标题 | 段 |
|---|---:|---|---:|
| table | 1 | The region population statistics data | 50 |
| figure | 1 | 1990-2025 Population growth model block | 64 |
| figure | 3 | South-to-north water transfer project roadmap | 71 |
| table | 11 | Manpower cost | 75 |

## 代码与附录

- 等宽字体段：24
- 提示：存在等宽段；仍建议附录代码取支撑材料源文件，避免 pandoc 压平。

## 风险标记

- 表 2 未找到题注候选（表前居中段），需核对是否有表号
- 表 3 有 8 列，属宽表，需 longtable/小字号防溢出
- 表 4 有 8 列，属宽表，需 longtable/小字号防溢出
- 表 4 未找到题注候选（表前居中段），需核对是否有表号
- 表 5 有 6 列，属宽表，需 longtable/小字号防溢出
- 图题注（段 71）未找到对应图片：Fig. 3 South-to-north water transfer project roadmap（核对是否漏图/图题编号错位）
- 表内公式 1 条（display 1）：已计入清单，需逐表核对，不要只对正文公式
- 检测到 Word 目录域 TOC（26 条目录项、26 个 PAGEREF，位于 w:sdt 内）：LaTeX 用 \tableofcontents 重建目录，不照抄目录文本与页码
- 检测到 MathType/公式编辑器 OLE 公式 13 条（MTEF v3=10 / v5=3）：latex 由 MTEF 结构转出并计入公式清单，仍须对照 Word 原式核对
- OLE 数据与呈现图字符量差异大（可能嵌入数据与显示不一致），务必以 Word 画面为准核对：oleObject5.bin（LaTeX≈x_{2}｜WMF≈x(2000)=12.6743）
- 检测到 Word 自动编号/项目列表 21 段（有序，最大层级 ilvl=0）：LaTeX 用 itemize/enumerate 自动编号，不照抄 Word 列表编号
- pandoc 数学输出可能丢变量；公式以 probe.json 的 equations[].latex（OMML/OLE→LaTeX）为底稿，仍须逐条对照原式/渲染核对
- 图内标题条若与题注重复，可用 prep_figures.py 裁剪并记录
