# 题解与 STD 索引

> 全库统一索引。计数口径：2026-12-23 经仓库目录树实测，只统计 `luogu-data/` 子目录内文件。
> 本文件由整理时直接写入，不依赖取回流程生成；流程留给后续深度维护。

## 一、板块与体量

| 板块 | 位置 | 实测数量 |
|---|---|---|
| 题解正文（逐字取回 JSON） | `site/data/ingested/` | 86 篇 |
| 题解/文章页（HTML） | `site/articles/` | 87 篇 |
| 题面证据（含原文链接、sha256、证据等级） | `site/data/problems/` | 567 份 |
| 复现源码（题解源码补最小外壳） | `04_复现代码/` | 150 个文件（149 个 .cpp） |
| 对拍原始数据（results.json / verify.log） | `05_对拍原始数据/` | 51 个文件 |
| 发布包（专栏文章 / 主题讲解 / 题单 / std 队列） | `06_小号发布包/` | 303 个文件 |
| 逐批 hack 清单 | `01_批次清单/` | 16 份 |
| 编号索引与台账 | `02_文章编号索引/` | 16 个文件 |
| 口径、统计、声明与工单 | `00_总览/` | 14 个文件 |

> 全量题解 ↔ 题号 ↔ 复现源码对照见 [题解STD对照表.md](题解STD对照表.md)。

## 二、STD 相关位置

- `00_总览/std工单与迁入流程.md`：题面闸门、状态机与代审流程的口径文件；`site/reports/` 有同名报告页。
- `tools/std/`（在 `luogu` 代码仓，共 315 项）：`brute/` 朴素算法、`cases.py` 用例、`verify_std.py` 回归检查点等，与 `04_复现代码/`、`05_对拍原始数据/` 配套。
- 硬闸门：`tools/std/problem_gate.py`（范围逐字、样例实测、用例 `in_range()` 全过才允许做 STD）。

## 三、题解正文编号清单（86 个）

```
03xk59dp  05bplzw1  0dhpwlt6  0hps6y5z  0z8yhoc0  1ndosdfs  2edysvbn  2yru0rav
3aph5o1d  3hvn4ibz  4fj37pww  59x93a43  6t0wrb4o  79f7f3bn  7p4p6gdm  88laurj5
88t0yv7r  9jadrxl0  a1sc0wom  a8f6uiq9  aceg4kbr  apqvl7bn  arorhglg  azdjstpm
b7py0ojt  beuv9jew  biep97vd  bv44vwt6  d8583wuv  dk5mkxij  dmza5ifn  dxk2a7a8
ehkpairy  f8ckkhfz  g17kwzzm  g8gclrnk  gw5uvykg  h4cn628r  h7y41tog  h8ic4o0m
hu58r34f  ictzayja  ipduooli  iv10492z  j4zpxmp6  jm3biw0r  ju6tr560  kckry124
kfg4ugka  l6u32sp7  l9bmtvor  lgmnaw1h  m16r8nbd  n5d7jq0b  ngy7hblx  nobyk23w
nxvqnwg8  nzmytiez  ove5v8ck  pmio8se0  qajlal91  qle49r7h  qsh0tcmu  rjjud4hi
rlz2fzsx  sfifnfaa  smtoxvvs  tehqdnw3  tneoku44  uezud59i  up402yw6  utz61eus
v3wxayi3  v5aspqez  v6gwt3bu  vckbob2z  vgwp3k30  vt4bqm6v  wiofo14v  xgwn9tfg
xmumv7ok  yk90rg78  z3dolqp8  zaohomhi  zcxe384l  zcy00qo9
```

## 四、题面证据编号清单（567 个，节选；全量见 题解STD对照表.md）

```
P1001  P1002  P1003  P1022  P1023  P1024  P1025  P1026
P1027  P1028  P1029  P1030  P1031  P1032  P1033  P1034
P1035  P1036  P1037  P1038  P1039  P1040  P1041  P1042
P1043  P1044  P1045  P1046  P1047  P1048  P1049  P1050
P1051  P1052  P1053  P1054  P1055  P1056  P1057  P1058
P1059  P1060  P1061  P1062  P1063  P1064  P1065  P1066
P1067  P1068  P1069  P1070  P1071  P1072  P1073  P1074
P1075  P1076  P1077  P1078  P1079  P1080  P1081  P1082
P1083  P1084  P1085  P1086  P1087  P1088  P1089  P1090
P1091  P1092  P1093  P1094  P1095  P1096  P1097  P1098  …（其余见 site/data/problems/）
```

## 五、继续增添的落点

- 新增一篇题解正文 → `site/data/ingested/<8位编号>.json`，并更新 `02_文章编号索引/article_index.csv` 与取回日志；生成器会自动合并进文章页。
- 新增题面证据 → `site/data/problems/<PID>.json`，须带原文链接、sha256、取回端点、时间与证据等级。
- 新增 STD / 复现代码 → `04_复现代码/` 与代码仓 `tools/std/` 对应位置，对拍原始结果放 `05_对拍原始数据/`。
- 增添后同步更新 [题解STD对照表.md](题解STD对照表.md) 与本索引的体量表。
- 低频取回、题面优先、全量爬取、代提交四个流程在 `public-archive` 根目录 `.github/workflows/`，产物直接写本子目录，供用户后续自行深度维护。

> 归档内容版权归原作者及洛谷所有，仅作个人学习与学术研究的离线校对留痕，详见 `00_总览/归档与版权声明.md`。
