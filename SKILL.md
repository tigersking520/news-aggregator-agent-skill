---
name: news-aggregator-skill
description: "综合新闻聚合助手，可从 Hacker News、GitHub、Hugging Face Papers、AI Newsletters、华尔街见闻、微博、播客等 28+ 个来源抓取、过滤并深度分析实时内容。适用于用户要求“每日扫描”“科技新闻”“财经更新”“AI 早报”“深度分析”，或说“如意如意”打开交互菜单的场景。"
---

# 新闻聚合助手

抓取实时热点新闻，并生成中文深度分析报告。

---

## 通用工作流（三步）

所有新闻请求，无论来源或来源组合如何，都遵循同一套流程。

### 第 1 步：抓取数据

```bash
# 单一来源
python3 scripts/fetch_news.py --source <source_key> --no-save

# 多个来源，使用英文逗号分隔
python3 scripts/fetch_news.py --source hackernews,github,wallstreetcn --no-save

# 全量来源，适合广谱扫描
python3 scripts/fetch_news.py --source all --limit 15 --deep --no-save

# 使用关键词过滤；例如 AI 会自动扩展为 AI,LLM,GPT,Claude,Agent,RAG
python3 scripts/fetch_news.py --source hackernews --keyword "AI,LLM,GPT" --deep --no-save
```

### 第 2 步：生成报告

读取脚本输出的 JSON，并使用下方“统一报告模板”格式化每一条新闻。所有内容都要翻译或整理为简体中文。

### 第 3 步：保存并展示

将报告保存到 `reports/YYYY-MM-DD/<source>_report.md`，然后向用户展示完整内容。

---

## 统一报告模板

所有来源都使用同一个模板。根据数据是否存在，显示或隐藏可选字段。

```markdown
#### N. [标题（中文翻译）](https://original-url.com)
- **来源**：源名 | **时间**：时间 | **热度**：热度值
- **链接**：[Discussion](hn_url) | [GitHub](gh_url)     ← 仅在数据存在时显示
- **摘要**：一句话中文摘要。
- **深度解读**：背景、影响、技术价值或投资观察。
```

### 不同来源的适配规则

以下只列出相对统一模板的差异。

| 来源 | 适配规则 |
|---|---|
| **Hacker News** | 必须包含 `[Discussion](hn_url)` 讨论链接 |
| **GitHub** | 热度使用 `Stars`，补充 `Lang` 字段，并在深度解读中加入 `#Tags` |
| **Hugging Face** | 热度使用 `+N` upvotes；如存在 GitHub 链接则包含 `[GitHub](url)`；必须写“深度解读”，不能只翻译摘要 |
| **Weibo** | 保留原始热度文本，例如 `108万` |

---

## 工具说明

### fetch_news.py

| 参数 | 说明 | 默认值 |
|---|---|---|
| `--source` | 来源 key，多个来源用英文逗号分隔。详见下方表格。 | `all` |
| `--limit` | 每个来源最多返回条数 | `15` |
| `--keyword` | 英文逗号分隔的关键词过滤条件 | 无 |
| `--deep` | 下载文章正文，用于更丰富的分析 | 关闭 |
| `--save` | 强制保存到 reports 目录 | 单一来源时自动保存 |
| `--outdir` | 自定义输出目录 | `reports/YYYY-MM-DD/` |

### 可用信息源

| 类别 | Key | 名称 |
|---|---|---|
| **全球新闻** | `hackernews` | Hacker News |
| | `36kr` | 36氪 |
| | `wallstreetcn` | 华尔街见闻 |
| | `tencent` | 腾讯新闻 |
| | `weibo` | 微博热搜 |
| | `v2ex` | V2EX |
| | `producthunt` | Product Hunt |
| | `github` | GitHub Trending |
| **AI/科技** | `huggingface` | HF Daily Papers |
| | `ai_optics` | AI 算力与光模块垂直源，包括 Google News RSS、TrendForce、Coherent、Lumentum、Fabrinet、NVIDIA IR |
| | `ai_newsletters` | AI Newsletters 聚合源 |
| | `bensbites` | Ben's Bites |
| | `interconnects` | Interconnects（Nathan Lambert） |
| | `oneusefulthing` | One Useful Thing（Ethan Mollick） |
| | `chinai` | ChinAI（Jeffrey Ding） |
| | `memia` | Memia |
| | `aitoroi` | AI to ROI |
| | `kdnuggets` | KDnuggets |
| **播客** | `podcasts` | 播客聚合源 |
| | `lexfridman` | Lex Fridman |
| | `80000hours` | 80,000 Hours |
| | `latentspace` | Latent Space |
| **长文** | `essays` | 长文聚合源 |
| | `paulgraham` | Paul Graham |
| | `waitbutwhy` | Wait But Why |
| | `jamesclear` | James Clear |
| | `farnamstreet` | Farnam Street |
| | `scottyoung` | Scott Young |
| | `dankoe` | Dan Koe |

### daily_briefing.py（早报场景）

内置多来源 profile：

```bash
python3 scripts/daily_briefing.py --profile <profile>
```

| Profile | 来源 | 指令文件 |
|---|---|---|
| `general` | HN、36Kr、GitHub、Weibo、PH、WallStreetCN | `instructions/briefing_general.md` |
| `finance` | WallStreetCN、36Kr、Tencent | `instructions/briefing_finance.md` |
| `tech` | GitHub、HN、Product Hunt | `instructions/briefing_tech.md` |
| `social` | Weibo、V2EX、Tencent | `instructions/briefing_social.md` |
| `ai_daily` | HF Papers、AI Newsletters | `instructions/briefing_ai_daily.md` |
| `ai_optics` | AI 光模块、云厂商 capex、CPO/硅光/OCS、激光器、主要 IR 页面 | 使用本 A 股项目的集成规则 |
| `reading_list` | Essays、Podcasts | 使用统一模板 |

工作流：执行脚本 → 读取对应指令文件 → 同时遵循指令文件和统一模板生成报告。

---

## 严格规则

1. **语言**：所有输出必须使用简体中文。ChatGPT、Python 等通用英文专名可保留英文。
2. **时间**：时间字段必须保留。若 JSON 中缺失时间，标记为 `Unknown Time`。`Real-time`、`Today`、`Hot` 等原始时间标签可保留。
3. **反幻觉**：只使用 JSON 中存在的数据，不得编造新闻条目。使用简单清晰的主谓宾表达，不伪造因果关系。
4. **关键词智能扩展**：当用户说 “AI” 时，自动扩展为 `AI,LLM,GPT,Claude,Agent,RAG,DeepSeek`。其他领域按同类逻辑扩展。
5. **智能补充**：如果某个时间窗口内结果少于 5 条，可从更宽范围补充高价值条目，并在补充条目前标明。
6. **保存**：展示前必须先将报告保存到 `reports/YYYY-MM-DD/`。

---

## 交互菜单

当用户说 **“如意如意”** 或要求 “menu/help” 时：

1. 读取 `templates.md`。
2. 展示菜单。
3. 根据用户选择，按通用工作流执行。

---

## 运行要求

- Python 3.8+，依赖安装命令：`pip install -r requirements.txt`
- Playwright 仅用于 HF Papers 与 Ben's Bites：`playwright install chromium`
