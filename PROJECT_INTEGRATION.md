# 项目集成说明

本 Skill 已作为 A 股投资助手的上游新闻采集层接入。

## 来源信息

- 仓库地址：https://github.com/cclank/news-aggregator-skill
- 本地路径：`.agents/skills/news-aggregator-skill`
- 项目登记文件：`.agents/skill-source.json`

## 在本项目中的推荐用法

先用本 Skill 抓取财经新闻、行业新闻和 AI 算力/光模块产业链信息，再交给 A 股投资助手执行催化剂定级、传导路径映射、反叙事校验和板块优先级排序。

### 广谱财经扫描

```powershell
cd .agents/skills/news-aggregator-skill
python scripts/daily_briefing.py --profile finance
```

### 指定行业扫描

```powershell
cd .agents/skills/news-aggregator-skill
py scripts/fetch_news.py --source ai_optics --keyword "AI,optical,transceiver,800G,1.6T,CPO,silicon photonics,OCS,光模块,硅光,中际旭创,新易盛,Coherent,Lumentum,Fabrinet,NVIDIA,Blackwell" --limit 20 --no-save
```

### AI 算力与光模块早报

```powershell
cd .agents/skills/news-aggregator-skill
py scripts/daily_briefing.py --profile ai_optics
```

## 依赖配置

本项目建议使用 Windows Python 启动器 `py`。裸 `python` 命令可能被 Windows 的“应用执行别名”截获。

如需安装依赖：

```powershell
cd .agents/skills/news-aggregator-skill
py -m pip install -r requirements.txt
```

以下依赖仅在抓取 Hugging Face Papers 和 Ben's Bites 深度内容时需要：

```powershell
py -m pip install playwright
py -m playwright install chromium
```

## 使用边界

不要把本 Skill 生成的新闻摘要直接当作投资结论。它只是信息输入层。最终面向投资的输出仍应遵循 A 股投资助手的研究流水线和风险框架。
