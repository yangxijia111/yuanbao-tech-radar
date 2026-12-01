# 元宝搜索技术雷达 / Yuanbao Tech Radar

[中文](#中文) | [English](#english)

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![Core dependencies](https://img.shields.io/badge/core%20deps-standard%20library-brightgreen)
![License: MIT](https://img.shields.io/badge/license-MIT-green)
![Status](https://img.shields.io/badge/status-playable%20prototype-orange)

## 中文

把「查资料」做成一条可复现、可核验的流水线：面向 Unity / WebGL + Android 跑酷游戏毕设，用腾讯云元宝搜索 `SearchPro` 跑 8 路检索、10 组参数 A/B 与一次噪声过滤对照，产出带来源与发布时间的资料简报。

> **作品阶段：可演示原型。** 流水线已跑通，但尚未挂定时任务、也未用于日常工作。
> **性质：** CSDN「元宝搜索开发者征文大赛」参赛作品。所有指标来自真实接口调用，`evidence/` 保留原始响应，可逐条复算。

### 背景

毕业设计是一款跑酷休闲游戏，要交付 WebGL 与 Android 双平台、帧率不低于 30 FPS，还要有 3 档难度、评分统计与 Top 100 排行榜。真正耗时间的不是写代码，是查资料：引擎版本变更、构建参数、性能优化、玩法判定、排行榜数据结构，散落在官方文档、博客、论文与转载站里。

原来的做法是开十几个标签页、往收藏夹里丢链接，结果是三个问题：**信息散**（同一主题各说一半）、**出处乱**（只剩标题，链接和时间丢了）、**时效混**（两年前的教程还在用已弃用的 API）。这个项目把这件事拆成「按业务维度检索 → 量化参数效果 → 过滤噪声 → 输出可引用清单」四步，每条结果都保留原始链接、站点与发布时间。

### 在线演示

| 入口 | 地址 |
|---|---|
| **演示视频（28.6 秒）** | <https://live.csdn.net/v/555801> |
| **在线体验**（含三份运行证据） | <https://yuanbao-tech-radar-demo.app.workbuddy.host/?sharecode=ZSI3DO5OR7> |
| **实战文章** | <https://blog.csdn.net/2501_91391585/article/details/170859367> |

> 在线体验链接必须带上 `?sharecode=ZSI3DO5OR7`，否则子页面会拒绝访问。

| 首次真实调用 | 10 组参数 A/B |
|---|---|
| ![首次真实调用](articles/images/01-first-call.png) | ![10 组参数 A/B](articles/images/04-ab.png) |

| 带来源与日期的简报 | 噪声过滤前后对照 |
|---|---|
| ![资料简报](articles/images/03-brief.png) | ![噪声过滤对照](articles/images/05-filter.png) |

完整截图（5 张）在 [`articles/images/`](articles/images)，交互式证据页见 [`evidence/phase0_report.html`](evidence/phase0_report.html)、[`phase1`](evidence/phase1_report.html)、[`phase2`](evidence/phase2_report.html)。

### 主要特性

- **零依赖客户端**：仅用 Python 标准库调用 `SearchPro`，支持服务 API KEY（`Bearer`）与腾讯云标准签名（手写 TC3-HMAC-SHA256）两种鉴权。
- **结构化结果处理**：`Pages` 是 JSON 字符串数组，逐条二次解析并对脏数据容错；`date` 兼容多种格式与缺失值；URL 归一化后去重。
- **量纲纠偏**：传 `Industry` 会让 `score` 超出文档标称的 0~1；排序在同一次响应内做 min-max 归一化，避免整组霸榜。
- **8 路检索式**：按四个真实信息需求（引擎版本、双平台性能、玩法实现、评分与排行榜）拆成 8 路，每路写明检索理由并单独配参数。
- **10 组参数 A/B**：固定查询，逐组只改一个参数（`Freshness` / `Industry` / `Cnt` / `Site` / `Mode`），记录条数、日期覆盖、权威源占比、score 与耗时。
- **噪声过滤对照**：5 条可解释规则，对学术域名设例外；保留被过滤条目与「差点误伤」清单，可逐条人工复核。
- **离线自检与重渲染**：`--self-test` 不联网验证解析与签名；`--render-only` 从缓存重建全部报告，0 次接口调用。

### 实测结果

| 指标 | 数值 |
|---|---|
| 真实调用 | 20 次（Phase 0 冒烟 2 次 + Phase 1 的 18 次 + Phase 2 的 0 次） |
| 8 路检索产出 | 80 条原始结果 / 41 个域名 / 去重后仍 80 条 |
| 噪声过滤 | 保留 49/80；Top10 权威源占比 0.0% → **30.0%**（+30.0 pp） |
| `Freshness=d30` | 有日期结果中近 30 天占比 100%，但权威源占比 50% → 0% |
| 量纲异常 | `Industry=acad` 时 `score` 最高 2.7852（文档标称 0~1） |
| 单次耗时 | 288–926 ms |

以上数字均可由 [`evidence/`](evidence) 的原始响应与指标文件复算，不是手工填的。

### 环境要求

- Python 3.9+（核心脚本**不需要任何第三方包**）
- 一个已实名认证的腾讯云账号，并开通[元宝搜索](https://console.cloud.tencent.com/wsapi/index)（个人账号可选极速版或标准版；`Mode` / `Cnt` / `Industry` 需标准版）
- 一把服务 API KEY，或（可选）SecretId / SecretKey
- 可选：活动期内凭渠道邀请码在[活动专区](https://console.cloud.tencent.com/wsapi/activity)核销免费额度，非必需
- **仅出图脚本** `src/make_figures.py` 额外需要 `pip install pillow markdown` 与本机 Chrome

### 安装与配置

```bash
git clone https://github.com/yangxijia111/yuanbao-tech-radar.git
cd yuanbao-tech-radar
cp .env.example .env
```

编辑 `.env`，二选一：

```bash
# 方式一：服务 API KEY（推荐）
WSA_AUTH=apikey
TENCENTCLOUD_WSA_APIKEY=你的服务密钥

# 方式二：腾讯云标准签名
WSA_AUTH=signature
TENCENTCLOUD_SECRET_ID=你的 SecretId
TENCENTCLOUD_SECRET_KEY=你的 SecretKey
```

`.env` 已在 `.gitignore` 中排除。密钥明文只在创建时显示一次；若曾泄露，请到控制台吊销重建。

### 使用

在项目根目录执行：

| 命令 | 作用 | 接口调用 |
|---|---|---|
| `python src/smoke.py --self-test` | 离线自检：解析、字段统计、TC3 签名 | 0 |
| `python src/smoke.py` | Phase 0：首次真实调用并生成证据 | 2 |
| `python src/run_phase1.py --dry-run` | 只打印调用计划 | 0 |
| `python src/run_phase1.py --all` | Phase 1：8 路检索 + 10 组 A/B | 18 |
| `python src/run_phase2.py` | Phase 2：噪声过滤对照 | 0（复用缓存） |
| `python src/run_phase1.py --render-only` | 从缓存重渲染报告 | 0 |

常用参数：

| 参数 | 说明 |
|---|---|
| `--once` | `smoke.py` 只跑 1 次调用 |
| `--query "..."` | 自定义第二条检索词 |
| `--params '{"Cnt":10,"Freshness":"d30"}'` | 追加接口参数 |
| `--auth signature` | 切换到腾讯云标准签名 |

检索式与业务维度集中在 `src/radar_config.py`，换选题不需要改流水线代码。

### 三种体验路径

| 路径 | 前置条件 | 接口调用 | 能验证什么 |
|---|---|---|---|
| A. 只看结果 | 无 | 0 | 打开 `evidence/*.html` 与 `reports/*.md`，查看仓库内留存的真实记录（**预生成数据，不是你自己跑的**） |
| B. 零成本验证 | Python 3.9+ | 0 | `--self-test` 验证解析与签名；`--dry-run` 核对 18 次计划；`run_phase2.py` 验证缓存后处理 |
| C. 完整复现 | 上述 + 腾讯云账号、开通服务、API KEY | **20**（额度内 0 元） | 真实搜索链路端到端：首次调用、8 路检索、10 组 A/B |

> 路径 B 的三条命令**不发起任何网络请求**，只能证明代码逻辑，不能证明搜索服务可用。要验证真实调用必须走路径 C。

### 项目结构

```text
yuanbao-tech-radar/
├── src/
│   ├── wsa_client.py      # 零依赖 SearchPro 客户端：两种鉴权、Pages 解析、错误码提示
│   ├── smoke.py           # Phase 0 冒烟与证据生成
│   ├── radar_config.py    # 8 路检索式、A/B 变体、权威域名白名单
│   ├── radar_metrics.py   # 日期容错、URL 归一化、指标统计、组内归一化排序
│   ├── run_phase1.py      # 8 路检索 + 10 组 A/B + 简报生成
│   ├── noise_filter.py    # 5 条噪声过滤规则与误伤审计
│   ├── run_phase2.py      # 过滤前后对照与证据页
│   └── make_figures.py    # 开发辅助：生成配图与发布预览（需 pillow/markdown/Chrome）
├── evidence/              # 原始响应、量化指标与 HTML 证据页
├── reports/               # 带来源与时间的 Markdown 简报
├── articles/              # 征文原稿、终稿、配图与自包含预览
├── .env.example           # 配置模板（无真实密钥）
├── .gitattributes         # 文档产物不计入语言统计
├── .gitignore             # 排除 .env、缓存与本地文件
├── LICENSE                # MIT
├── README.md
└── requirements.txt       # 说明核心脚本无第三方依赖
```

### 架构说明

1. **调用层** `wsa_client.py`：统一两种鉴权，把 `Pages` 字符串数组解析为对象，错误码翻译成中文提示。
2. **指标层** `radar_metrics.py`：从原始响应复算条数、日期覆盖率、权威源占比、score 均值和耗时；排序在同一次响应内做 min-max 归一化。
3. **实验层** `run_phase1.py` / `run_phase2.py`：Phase 1 固定查询逐组改单参数；Phase 2 完全复用 Phase 1 缓存做过滤对照，不新增调用。
4. **证据层**：每次调用保留完整原始响应与 RequestId，所有报告由脚本生成，不做手工增删。

### 构建、运行与部署

本项目是本地 CLI 工具，没有传统构建步骤，也没有云端部署。按「使用」一节运行即可，产物写入本地 `evidence/` 与 `reports/`。

仅当需要重生成征文配图时：

```bash
pip install pillow markdown
python src/make_figures.py   # 调用本机 Chrome 无头截图，不属于核心流水线
```

### 已知限制

- 接口返回的是摘要而非全文，正式引用前必须点开原文核对。
- 权威度靠公开域名白名单近似；个人账号拿不到旗舰版的 `authority_level`，能排前官方站，但排不掉所有文库站。
- 同域名限流会误伤同站的好文章，规则需要按实际效果持续调整。
- 目前是手动运行的原型，没有定时推送，也没有跨次运行的 diff 去重。
- `Mode` / `Cnt` / `Industry` 需要标准版账号；极速版会自动裁掉这些参数。

### 许可证

[MIT License](LICENSE)。允许自由使用、复制、修改、合并、发布、分发、再许可和/或出售副本，条件是保留版权声明与许可声明。软件按「原样」提供，不作任何保证。

### 贡献

欢迎提交 Issue 指出事实错误、规则误伤案例或复现问题。涉及检索式与噪声规则的改动，请附上可核验的指标对照。**请勿提交 `.env` 或任何密钥。**

### 路线图

- 将 8 路检索挂到定时任务，只推送与前一日 diff 出的新条目
- 把 `passage` 交给大模型做「是否需要调整构建配置」的研判，而不只是堆链接
- `Site` 改为给每个维度配一条锚定官方站的补充查询
- 噪声规则从人工维护改为按「同域名连续 N 次被过滤」自动沉淀

### 致谢

- [腾讯云元宝搜索](https://cloud.tencent.com/product/wsa) 提供检索能力
- [元宝搜索开发者征文大赛](https://builderx.csdn.net/activity-site/yuanbao/index) 提供活动与额度支持
- 官方[接口文档](https://cloud.tencent.com/document/api/1806/121811)与[接入指引](https://cloud.tencent.com/document/product/1806/130615)

---

## English

A reproducible, verifiable pipeline for "looking things up": built for a Unity / WebGL + Android endless-runner graduation project, it runs 8 queries, a 10-group parameter A/B, and one noise-filter ablation through Tencent Cloud Yuanbao Search `SearchPro`, producing a brief where every entry keeps its source URL and publish date.

> **Status: playable prototype.** The pipeline runs end to end, but it is not scheduled and not used in daily work yet.
> **Context:** a submission for the CSDN *Yuanbao Search Developer Writing Contest*. Every metric comes from real API calls; raw responses live in `evidence/` and can be recomputed.

### Background

The project is an endless-runner game shipping on both WebGL and Android at 30+ FPS, with three difficulty tiers, score statistics and a Top 100 leaderboard. The bottleneck was not code but research: engine version changes, build settings, performance tuning, gameplay input handling and leaderboard data structures are scattered across official docs, blogs, papers and reposts.

The old workflow — a dozen tabs and a bookmarks folder — failed in three ways: **scattered** (each source covers half the topic), **untraceable** (only titles survive, links and dates are lost), and **stale** (two-year-old tutorials still use deprecated APIs). This project splits the work into four stages: query by business dimension → quantify parameter effects → filter noise → emit a citable list.

### Demo

| Entry | Link |
|---|---|
| **Demo video (28.6 s)** | <https://live.csdn.net/v/555801> |
| **Live walkthrough** (three evidence pages) | <https://yuanbao-tech-radar-demo.app.workbuddy.host/?sharecode=ZSI3DO5OR7> |
| **Full write-up (Chinese)** | <https://blog.csdn.net/2501_91391585/article/details/170859367> |

> The live link requires the `?sharecode=ZSI3DO5OR7` suffix; sub-pages are signed.

| First real call | Ten parameter A/B groups |
|---|---|
| ![First call](articles/images/01-first-call.png) | ![A/B groups](articles/images/04-ab.png) |

| Brief with sources and dates | Noise-filter comparison |
|---|---|
| ![Brief](articles/images/03-brief.png) | ![Noise filter](articles/images/05-filter.png) |

All five screenshots are in [`articles/images/`](articles/images); interactive evidence pages: [`phase0`](evidence/phase0_report.html), [`phase1`](evidence/phase1_report.html), [`phase2`](evidence/phase2_report.html).

### Features

- **Zero-dependency client**: standard library only, supporting both service API KEY (`Bearer`) and Tencent Cloud standard signing (hand-written TC3-HMAC-SHA256).
- **Structured result handling**: `Pages` is an array of JSON strings, parsed item by item with tolerance for malformed data; `date` accepts multiple formats and missing values; URLs are normalized before deduplication.
- **Scale correction**: `Industry` pushes `score` outside the documented 0–1, so ranking is min-max normalized **within each response** to stop one group from dominating.
- **Eight queries**: four real information needs (engine versions, dual-platform performance, gameplay implementation, scoring and leaderboards), each with a stated reason and its own parameters.
- **Ten parameter A/B groups**: one fixed query, one changed parameter per group (`Freshness` / `Industry` / `Cnt` / `Site` / `Mode`), recording counts, date coverage, trusted-source share, score and latency.
- **Noise-filter ablation**: five explainable rules with an academic-domain exception; filtered items and near-miss cases are kept for human review.
- **Offline self-test and re-render**: `--self-test` checks parsing and signing without network; `--render-only` rebuilds every report from cache with zero API calls.

### Measured results

| Metric | Value |
|---|---|
| Real API calls | 20 (2 smoke + 18 in Phase 1 + 0 in Phase 2) |
| Eight-query output | 80 raw results / 41 domains / still 80 after deduplication |
| Noise filtering | 49 of 80 kept; Top-10 trusted-source share 0.0% → **30.0%** (+30.0 pp) |
| `Freshness=d30` | 100% of dated results within 30 days, but trusted share drops 50% → 0% |
| Score anomaly | `Industry=acad` returns scores up to 2.7852 (docs claim 0–1) |
| Single-call latency | 288–926 ms |

Every number above can be recomputed from the raw responses and metric files in [`evidence/`](evidence); none were typed in by hand.

### Requirements

- Python 3.9+ — core scripts need **no third-party packages**
- A verified Tencent Cloud account with [Yuanbao Search](https://console.cloud.tencent.com/wsapi/index) enabled (personal accounts: Lite or Standard; `Mode` / `Cnt` / `Industry` require Standard)
- A service API KEY, or optionally SecretId / SecretKey
- Optional: an activity invitation code from the [activity page](https://console.cloud.tencent.com/wsapi/activity) for free quota; not required
- **Figure script only** `src/make_figures.py` additionally needs `pip install pillow markdown` and a local Chrome

### Installation and configuration

```bash
git clone https://github.com/yangxijia111/yuanbao-tech-radar.git
cd yuanbao-tech-radar
cp .env.example .env
```

Edit `.env` and choose one option:

```bash
# Option 1: service API KEY (recommended)
WSA_AUTH=apikey
TENCENTCLOUD_WSA_APIKEY=your-api-key

# Option 2: Tencent Cloud standard signing
WSA_AUTH=signature
TENCENTCLOUD_SECRET_ID=your-secret-id
TENCENTCLOUD_SECRET_KEY=your-secret-key
```

`.env` is excluded by `.gitignore`. The secret is shown in plain text only once at creation; rotate it if exposed.

### Usage

Run from the project root:

| Command | Purpose | API calls |
|---|---|---|
| `python src/smoke.py --self-test` | Offline checks: parsing, field stats, TC3 signing | 0 |
| `python src/smoke.py` | Phase 0: first real calls with evidence | 2 |
| `python src/run_phase1.py --dry-run` | Print the call plan only | 0 |
| `python src/run_phase1.py --all` | Phase 1: 8 queries + 10 A/B groups | 18 |
| `python src/run_phase2.py` | Phase 2: noise-filter ablation | 0 (cached) |
| `python src/run_phase1.py --render-only` | Re-render reports from cache | 0 |

Common flags:

| Flag | Meaning |
|---|---|
| `--once` | `smoke.py` runs a single call |
| `--query "..."` | Override the second query |
| `--params '{"Cnt":10,"Freshness":"d30"}'` | Extra API parameters |
| `--auth signature` | Switch to Tencent Cloud standard signing |

Queries and dimensions live in `src/radar_config.py`; changing the topic does not require touching the pipeline.

### Three ways to try it

| Path | Prerequisites | API calls | What it proves |
|---|---|---|---|
| A. Read results only | none | 0 | Open `evidence/*.html` and `reports/*.md` — real records shipped with the repo (**pre-generated, not your own run**) |
| B. Zero-cost validation | Python 3.9+ | 0 | `--self-test` checks parsing and signing; `--dry-run` prints the 18-call plan; `run_phase2.py` checks cached post-processing |
| C. Full reproduction | above + Tencent Cloud account, service enabled, API key | **20** (free within quota) | The real search path end to end: first call, 8 queries, 10 A/B groups |

> Path B issues **no network requests at all** — it proves the code logic, not that the search service works. Use path C for that.

### Project structure

```text
yuanbao-tech-radar/
├── src/
│   ├── wsa_client.py      # zero-dependency SearchPro client: auth, Pages parsing, errors
│   ├── smoke.py           # Phase 0 smoke test and evidence generation
│   ├── radar_config.py    # 8 queries, A/B variants, trusted-domain whitelist
│   ├── radar_metrics.py   # date tolerance, URL normalization, metrics, normalized ranking
│   ├── run_phase1.py      # queries + A/B test + brief generation
│   ├── noise_filter.py    # five filtering rules and false-positive audit
│   ├── run_phase2.py      # before/after comparison and evidence page
│   └── make_figures.py    # dev helper: figures and publish preview (pillow/markdown/Chrome)
├── evidence/              # raw responses, metrics and HTML evidence pages
├── reports/               # Markdown briefs with sources and timestamps
├── articles/              # article draft, final version, figures and self-contained preview
├── .env.example           # configuration template without real secrets
├── .gitattributes         # documentation artifacts excluded from language stats
├── .gitignore             # excludes .env, caches and local files
├── LICENSE                # MIT
├── README.md
└── requirements.txt       # documents that core scripts have no third-party dependencies
```

### How it works

1. **Client** `wsa_client.py` handles both auth modes, parses the JSON-string `Pages` array, and translates error codes.
2. **Metrics** `radar_metrics.py` recomputes counts, date coverage, trusted-source share, average score and latency from raw responses; ranking is min-max normalized within each response.
3. **Experiments** `run_phase1.py` / `run_phase2.py`: Phase 1 changes one parameter at a time with a fixed query; Phase 2 reuses Phase 1's cache entirely, with no additional calls.
4. **Evidence** every call keeps its full raw response and RequestId; all reports are script-generated without manual edits.

### Build, run and deploy

This is a local CLI tool: no conventional build step and no cloud deployment. Run the scripts above; outputs land in local `evidence/` and `reports/`.

To regenerate the article figures:

```bash
pip install pillow markdown
python src/make_figures.py   # uses headless Chrome; not part of the core pipeline
```

### Known limitations

- The API returns passages, not full text — open the original before citing.
- Authority is approximated by a public domain whitelist; personal accounts lack the flagship `authority_level`, so this ranks official sites up but cannot remove every content farm.
- The per-domain cap can drop good articles from the same site; rules need ongoing tuning.
- It is a manually run prototype: no scheduling and no cross-run diff deduplication.
- `Mode` / `Cnt` / `Industry` require a Standard-tier account; Lite accounts have these parameters stripped automatically.

### License

[MIT License](LICENSE). Permission is granted to use, copy, modify, merge, publish, distribute, sublicense and/or sell copies, provided the copyright and permission notices are retained. Provided "as is", without warranty of any kind.

### Contributing

Issues about factual errors, false-positive filter cases or reproduction problems are welcome. Changes to queries or filtering rules should include verifiable metric comparisons. **Never commit `.env` or any key.**

### Roadmap

- Schedule the eight queries as a daily job and push only entries diffed against the previous day
- Feed `passage` to an LLM for "does this require a build-configuration change?" judgments instead of piling up links
- Turn `Site` into one official-site anchor query per dimension
- Evolve noise rules from a hand-maintained list into automatic accumulation based on repeated per-domain filtering

### Acknowledgements

- [Tencent Yuanbao Search](https://cloud.tencent.com/product/wsa) for the search capability
- [Yuanbao Search Developer Writing Contest](https://builderx.csdn.net/activity-site/yuanbao/index) for the event and free quota
- Official [API reference](https://cloud.tencent.com/document/api/1806/121811) and [integration guide](https://cloud.tencent.com/document/product/1806/130615)
