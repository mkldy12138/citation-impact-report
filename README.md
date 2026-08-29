# citation-impact-report

一个 [Claude Code](https://claude.com/claude-code) Skill：对一篇论文做被引调研，产出**能进评审材料的高价值引用报告**——谁引用了它、这些人是什么身份、正文里具体怎么说的。

配套 [scholar-profiling](https://github.com/mkldy12138/scholar-profiling)（调研人），本 skill 调研论文。

## 它和「被引 XXX 次」的区别

评审看的不是数字，而是这种可核查的具体评价：

> 某皇家学会会士团队在《…》中，**直接采用本文的官方实现**完成三维问答与密集描述两项任务的实验。
> —— 出处：该文第 7 页 5. Experiments 节；参考文献条目 [9] 经比对确为本文

所以三件事决定报告成败，按重要性排序：

1. **正文引用语境** —— 没有它，报告就只是一份加了头衔的参考文献表
2. **证据的正面性** —— 引一条实际在批评自己的句子，比少引一条严重得多
3. **身份可核验** —— 说是院士就必须有权威页面能点开核对

## 最容易犯的错：把负面引用当成正面评价

这是本 skill 最核心的部分。实测在一批看似正面的证据里，**8 条有 3 条实为负面**：

| 模式 | 原文长这样 | 实际含义 |
|---|---|---|
| 转折否定 | `However, most current approaches... thereby **neglecting** the intricate multi-scale relationships` | 本文被归入受批评的一类，是反面靶子 |
| 背景否定 | `While these methods show the power of... **they do not address our problem**` | 引用只为引出"但它们解决不了我的问题" |
| 时序贬低 | `**Early approaches**... **More recently**, transformer-based methods have gained popularity` | 表面说"是个显著的例子"，实为技术路线已被取代 |
| 技术类别不符 | 原文描述的技术特征与本文实际贡献对不上 | 那段正文说的不是你 |
| 原文截断 | 引用编号归属无法确认 | 证据链不完整 |

判定铁律：**只在含引用标记的那一句内判定**（窗口放宽到 ±420 字符会让 36 条"正面评价"里大半是误判，收紧到单句后只剩 4 条为真）；**命中负面词一律出局**，不管同句有没有正面词。

完整方法见 [`references/positivity-check.md`](references/positivity-check.md)。

## 安装

```bash
git clone https://github.com/<your-name>/citation-impact-report.git ~/.claude/skills/citation-impact-report
```

Windows 放到 `%USERPROFILE%\.claude\skills\citation-impact-report\`。

```
citation-impact-report/
├── SKILL.md                          五阶段流程与质量红线
└── references/
    ├── positivity-check.md           引用性质判定（核心）
    ├── context-extraction.md         正文引用语境的定位算法
    ├── browser-playbook.md           订阅墙全文获取 + 荣誉名录核验
    └── aminer-parsing.md             商业报告的交叉验证与解析坑
```

## 使用

```
/citation-impact-report
```

或自然语言触发：「查一下这篇论文被谁引用了」「做个被引影响报告」「第三方评价材料」。

### 五个阶段

```
1. 拉引文全集      Semantic Scholar citations API，分页拿全（非抽样）
2. 高价值候选识别   按 h 指数、机构、引用频次筛选，不逐个查画像
3. 身份核验        DBLP 消歧 + 多源荣誉核验
4. 正文语境提取     下载引文全文 → 定位引用点 → 判定性质 → 只留正面
5. 生成报告        PDF 报告 + Excel 底稿
```

### 输出

一份中文 PDF 报告，每条证据包含：

- 学者姓名、h 指数、机构、**已核验荣誉**、可核验主页
- 引用了哪篇代表作、引用类型（方法采用 / 正面评价 / 对比基线）
- 引文题名、发表载体
- **引用出处：第 N 页 · X. 章节名**
- 参考文献条目原文（供比对确认确为本文）
- 正文英文原句

附 Excel 底稿，含全部字段与本地证据 PDF 路径。

## 关于商业平台报告

若用户有 AMiner 之类的被引详情报告，**可作交叉验证，但不能直接采信其结论**。实测发现这类报告的中文解读会与英文原文相悖：

- 一条标注为「method 引用」并配正面中文说明，原文却是 `most current approaches... thereby neglecting...`
- 另一条的中文说明写了具体正面评价，回到原文只有一句六篇成组罗列

**平台能提供荣誉字段，但正面性必须自己回原文核。** 解析要点见 [`references/aminer-parsing.md`](references/aminer-parsing.md)。

## 预期产出规模

实测五篇论文合计被引 2373 次：

```
2373 篇引文  →  122 篇候选  →  72 篇取得全文  →  58 篇定位到语境  →  16 条通过正面性核验
```

**这是正常的。** 高被引论文的引用绝大多数是相关工作罗列（实测 111 条列举式、56 条一般提及）。报告的价值在于那几条经得起核查的硬证据，不在数量。宁可交 6 条真的，不要交 30 条掺水的。

## 已知限制

- **荣誉识别不完整**：Wikipedia 覆盖率约 10%（多数活跃学者没有条目），IEEE Fellows Directory 常年无法访问，只能靠 ACM 官方名录 + 引文 PDF 署名 + 机构主页多源拼接
- **低被引论文证据稀薄**：被引低于 100 次的论文，高价值引用者本就稀少，需降低阈值并全量扫描引文
- **订阅墙**：ScienceDirect 需真人验证；无机构订阅时部分引文无法取得全文
- **仅覆盖计算机领域**：作者消歧依赖 DBLP

## 贡献

欢迎补充新的负面引用模式、各出版商的全文获取方式、以及荣誉核验源。这类知识只能靠实测积累。

## License

MIT
