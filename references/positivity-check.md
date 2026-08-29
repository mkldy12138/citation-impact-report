# 引用性质判定：只保留真正正面的证据

报奖材料里的每一条引用都是给评审看的。**引一条实际在批评自己的句子，比少引一条严重得多**——评审顺着链接翻到原文，看到的是「这类方法忽视了……」，材料的可信度当场归零。

本文档给出实测校准过的判定流程。这是本 skill 相对商业平台报告的核心优势：平台能给荣誉字段，但**正面性必须自己回原文核**。

## 判定分两步：先定位，再定性

### 第一步：点名还是成组

| 类型 | 特征 | 证明力 |
|---|---|---|
| **点名** | 原文直接写出方法名：`we use the official 目标论文A implementation` | 最强 |
| **成组** | 本文与他文共用一处编号：`most approaches [8,15]`、`Siamese networks [33,34,51,63,76,87]` | 较弱，须注明是「归入某类方法」 |
| **无法定位** | 原文段落里既无方法名，编号也对不上 | **不可用** |

成组引用**本身不分正负**，取决于那句话在说什么。但它有个固有弱点：评审无法确认那句话主要在说你，还是在说同组的其他论文。所以：

- 成组 + 正面 → 可用，但正文必须写成「某某将本文**归入**……一类方法」，不能写成「某某评价本文……」
- 成组 + 有实际技术采用 → 强度接近点名。例如 `we adopt the ltrb representation [22,55,62,67]`，虽是成组，但对方确实复用了这项技术
- 成组 + 负面 → 剔除
- 成组 + 中性罗列 → 无评价内容，不计入

### 第二步：正面、负面还是中性

**只在包含引用标记的那一句里判定**，不要看整段。窗口放宽会把邻句的褒贬算进来（实测：取 ±420 字符导致 36 条「正面评价」里大半是误判，收紧到单句后只剩 4 条为真）。

```python
POS = re.compile(r"(?i)\b(outperform\w*|superior|impressive|remarkable|excellent|"
                 r"state[- ]of[- ]the[- ]art|significantly (?:better|faster|improv\w+)|"
                 r"strong (?:baseline|performance|results?)|high[- ]quality|"
                 r"we (?:adopt|follow|use|employ|utilize|leverage|build upon)|"
                 r"pioneer\w*|seminal|widely used|has enabled|demonstrat\w+ .{0,20}capabilit)")

NEG = re.compile(r"(?i)\b(however|nevertheless|but |do(?:es)? not address|neglect\w*|"
                 r"fail\w*|limitation|lack\w*|struggl\w*|cannot|restricted to|"
                 r"suffer\w*|insufficient|drawback|bottleneck|"
                 r"early approach\w*|more recent(?:ly)?|previous(?:ly)? work)")
```

**判定规则：命中 NEG 一律出局，不管同句有没有 POS。**

## 五种必须剔除的负面模式（均为实测遇到）

### ① 转折否定：`However ... neglecting`

> `However, most current approaches either treat an entire 3D scene as a single-scale entity **[8,15]** or represent a scene using a series of object instances, thereby **neglecting** the intricate multi-scale relationships`

本文在 `[8,15]` 里，整句在批评这类方法的缺陷。**这是拿本文当反面靶子**，是全部模式里最危险的一种，因为前半句 `most current approaches` 听起来像在承认主流地位。

### ② 背景否定：`While these methods ... they do not address`

> `While these methods show the power of VLMs to reason about objects, **they do not address our problem** of representing 2D patterns`

引用只是为了引出"但它们解决不了我的问题"。平台报告常把这类标为 background 引用，不要当成正面评价。

### ③ 时序贬低：`Early approaches ... More recently`

> `**Early approaches** treated tracking as a per-frame target-matching problem, with Siamese networks [33,34,51,63,76,87] being a notable example. **More recently**, transformer-based methods have gained popularity`

表面在说"是个显著的例子"，实际结构是「早期是这样 → 现在有更好的了」，隐含技术路线已被取代。**`notable example` 这类词会骗过纯正面词匹配，必须靠 NEG 里的 `early approach` / `more recent` 拦下。**

### ④ 技术类别不符（引用归属存疑）

> 原文：`several variants of ViT have been proposed that **incorporate convolution operations** [14]-[16]. These variants improve local feature extraction...`
> 本文实为「稀疏化+量化的压缩方法」，与「引入卷积操作的 ViT 变体」根本不是一类

平台报告记录了引用关系，但那段正文说的不是你。**核对方法：把原文描述的技术特征与本文的实际贡献比对，对不上就弃用。**

### ⑤ 原文截断，编号归属无法确认

> `another N:M sparsity **[104]** arises recently available on NVIDIA's A-series GPUs. Several Vision Transformers pruning works` ——到此截断

`[104]` 极可能指 N:M 稀疏的原始论文而非本文。**证据链不完整就不能用**，宁可少一条。

## 交付前的自查清单

每条进入报告的证据，逐项确认：

1. 参考文献表里该编号对应的**确实是目标论文**（比对标题与作者）。成组引用尤其要查：一句话里常有两组编号，形如

   > `X from an image [43,49,93,96,98] has advanced rapidly, thanks to ... and powerful generative pipelines [16,25,48,50] combining ...`

   目标论文落在哪一组，直接决定这条证据说的是什么。**只有平台给的英文片段是不够的**——片段不含参考文献表，判不了编号归属，必须把引文原文下载下来查（按标题走 arXiv API 检索，几秒钟的事）。实测有一条证据正因如此把目标论文归错了组，写成了它并不属于的那一类
2. 该编号**确实出现在所引句子中**
3. 句子**不含 NEG 模式**
4. 原文描述的技术特征与本文实际贡献**吻合**
5. 若为成组引用，正文表述已写成「归入某类」而非「单独评价」
6. 若采信了平台报告的中文解读，**已回英文原文逐句核对**

任一项存疑就撤下。在报告的「检索范围与限制」里如实记录剔除了哪些、为什么——这既是诚信要求，也能在评审追问「某某院士明明引用了你们为什么没写」时直接作答。

## 预期产出规模

实测：五篇论文合计被引 2373 次，122 篇候选引文取得全文 72 篇，定位到引用语境 58 篇，最终**通过正面性核验的只有 16 条**，其中真正点名且正面的约 6 条。

**这是正常的。** 高被引论文的引用绝大多数是相关工作罗列（实测 111 条列举式、56 条一般提及）。报告的价值在于那几条经得起核查的硬证据，不在数量。**宁可交 6 条真的，不要交 30 条掺水的。**
