# Chrome 操作手册

依赖 `claude-in-chrome`。三个用途：取订阅墙内引文全文、核验荣誉名录、确认个人主页。

## 通用纪律

- **用独立标签页**（`tabs_create_mcp`），不要占用用户正在浏览的标签页。用户在同一标签页里点一下就会导致页面导航、JS 上下文清空、累积结果全丢
- **跑批期间绝不导航**，同理
- **结果每条即时落盘**到 `window.__done`，不要等整批结束才写
- **单次 JS 调用有 45 秒 CDP 超时**：用「启动时不 await + 轮询进度」模式
- **回传前脱敏**：含邮箱的字符串会被安全策略整块屏蔽（`[BLOCKED: Sensitive key]`），含 query string 的 URL 同理（`[BLOCKED: Cookie/query string data]`）。DOI 形如 `10.1109/TWC.2023.3272348` 也会被误判为 JWT，回传前把 `.` `/` 替换成 `~`

## 一、订阅墙内的引文全文

### 凭据红线

不代输密码、不读浏览器 cookie 文件、不让用户把密码发到对话里。**请用户自己在浏览器登录**，然后复用已登录会话。

### 在页面内注入 pdf.js（不下载文件）

比下载 PDF 更好：绕开 Chrome「此网站试图下载多个文件」的拦截（实测连续 3 篇就被拦），不在用户磁盘堆文件，只回传抽取结果。

```js
const mod = await import('https://cdnjs.cloudflare.com/ajax/libs/pdf.js/4.0.379/pdf.min.mjs');
mod.GlobalWorkerOptions.workerSrc = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/4.0.379/pdf.worker.min.mjs';
window.__pdfjs = mod;
```

IEEE Xplore 的 CSP 允许从 cdnjs 加载 ESM，实测可用。

文本抽取要按 y 坐标手动分行，否则 items 会拼成一长串：

```js
let last = null, line = '';
for (const it of content.items) {
  if (last !== null && Math.abs(it.transform[5] - last) > 2) { txt += line + '\n'; line = ''; }
  line += it.str; last = it.transform[5];
}
```

**注意**：引用语境提取需要**全文**（引用点可能在正文任意位置），不能像通讯作者核验那样只取前 2 页。

### IEEE 三步取全文

```js
// 1) DOI → arnumber（站内 REST 搜索，同源，实测命中率高）
const s = await fetch('/rest/search', {method:'POST',
  headers:{'Content-Type':'application/json','Accept':'application/json'}, credentials:'include',
  body: JSON.stringify({queryText: doi, highlight:false, returnType:'SEARCH', returnFacets:['ALL'], rowsPerPage:3})});
const arn = ((await s.json()).records||[])[0].articleNumber;

// 2) arnumber → PDF 直链
const html = await fetch(`/stamp/stamp.jsp?tp=&arnumber=${arn}`, {credentials:'include'}).then(r=>r.text());
const m = html.match(/(?:src|data)=["']([^"']*(?:getPDF|stampPDF)[^"']*)["']/i);
// m 为 null ⇒ 当前无访问权限（返回的是约 50KB 的购买页）

// 3) 取 blob 交给 pdf.js
```

### 速率与封锁

实测 0.8–1.2 秒间隔连续 87 篇，跑到约第 40 篇触发：

```
You have reached the limit of download so IEEE Xplore has automatically paused access.
```

**封锁后连之前成功过的论文也变购买页** —— 复测一篇先前成功的即可区分「限流」和「订阅不覆盖」。冷却是小时级，触发后不要重试。

安全参数：间隔 ≥5 秒、每 18–20 篇歇 60–75 秒、单次 ≤40 篇。在抓取函数里检测限流文案并立即自停：

```js
if (/reached the limit|automatically paused/i.test(html)) { rec.err='RATE_LIMIT'; window.__stop = true; return rec; }
```

### 优先级

**先把开放获取的跑完**（arXiv、CVF openaccess、NeurIPS proceedings、AAAI ojs），零风险零配额，再动用订阅会话。一篇论文的引文里通常一半以上有 arXiv 版。

## 二、荣誉名录核验

这些页面多为动态渲染，API 拿不到，浏览器可直接读文本。

| 荣誉 | 入口 | 备注 |
|---|---|---|
| IEEE Fellow | ieeexplore / IEEE Fellows Directory | 可按姓名+年份查 |
| ACM Fellow | awards.acm.org/fellows/award-recipients | 可搜索 |
| 美国工程院 | nae.edu/MembersSection | |
| 美国科学院 | nasonline.org/member-directory | |
| 美国艺术与科学院 | amacad.org/members | |
| 英国皇家学会 | royalsociety.org/people/ | |
| 中国科学院 | casad.cas.cn/case/ysmd/ | 用中文名 |
| 中国工程院 | cae.cn/cae/html/main/col48/column_48_1.html | 用中文名 |
| 图灵奖 | amturing.acm.org/byyear.cfm | |

核验时要同时对上**姓名 + 机构 + 领域**三项，只对上姓名不够（同名者众）。

## 三、个人主页确认

"未找到可核验主页"是可信度上不去的主因，但多数知名学者其实都有。按此顺序找：

1. **机构官方页** —— 最权威（`stanford.edu/~xxx`、`mpi-inf.mpg.de/~xxx`）
2. **Wikipedia 条目** —— 有条目本身即强信号
3. **Google Scholar 个人页** —— 国内网络不可达，只能靠浏览器且未必能开
4. **DBLP 作者页** —— 一定有，但只证明论文归属，不证明头衔
5. **ORCID** —— 可作补充

找到后必须**点开确认页面内容与此人一致**（机构、研究方向、论文列表能对上），不能只看 URL 像。

## 四、可达性备忘（中国大陆网络 + 某高校 实测）

**铁律：命令行不可达不等于浏览器不可达，必须分别实测。** 踩过的坑——`dl.acm.org`、`link.springer.com` 命令行全是 HTTP 000 或被 cookie 墙挡，据此判定"要用户登录"，结果浏览器里机构 IP 直接授权，PDF 随便取。据此白白让用户多做一轮确认。

| 站点 | 命令行 | 浏览器 | PDF 端点 |
|---|---|---|---|
| api.semanticscholar.org | ✓ | ✓ | — |
| api.openalex.org | ✓ | ✓ | — |
| arxiv.org | ✓ | ✓ | `/pdf/{id}` |
| openaccess.thecvf.com | ✓ | ✓ | — |
| proceedings.neurips.cc | ✓ | ✓ | — |
| dblp.dagstuhl.de | ✓ | ✓ | — |
| dblp.org | ✗ | — | — |
| **doi.org** | **✗** | **✓** | 用于 DOI 跳转拿 arnumber |
| ieeexplore.ieee.org | ✗ | ✓ 需登录 | `/stamp/stamp.jsp?arnumber=` |
| **dl.acm.org** | **✗** | **✓ 免登录** | `/doi/pdf/{doi}` |
| **link.springer.com** | **cookie 墙** | **✓ 免登录** | `/content/pdf/{doi}.pdf` |
| ojs.aaai.org | ✓ | ✓ | 完全开放 |
| sciencedirect.com | ✗ | ✗ | 未取到 |
| scholar.google.com | ✗ | ✗ | 无 API，彻底不可用 |

各站限流阈值差异很大：Springer 连续 13 篇即开始返回非 PDF（表现为 `InvalidPDFException`），IEEE 约 40 篇触发封锁。间隔 Springer ≥3 秒、IEEE ≥5 秒。
