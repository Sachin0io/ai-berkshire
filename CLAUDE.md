# AI Berkshire — 项目指令

## 项目概述

基于 Claude Code 的价值投资研究 Skill 合集。四大师框架：巴菲特、芒格、段永平、李录。
核心模式：每个 Skill 内部用多个 Agent 并行研究（各自独立搜索、独立判断、互相挑战），由 Team Lead 综合输出结论。
上游仓库：xbtlin/ai-berkshire（README/Skill 设计以此为准）。

## 项目结构

```
skills/          — 投研 Skill 定义（.md），复制到 ~/.claude/commands/ 使用
tools/           — 辅助工具（精确计算、数据抓取、回测、报告抽检）
reports/         — 投资研究报告输出（核心产出目录）
data/            — 结构化数据缓存（watchlist、fundamentals、相关性矩阵等）
docs/            — 项目文档（ROADMAP.md 等）
assets/          — 图片、架构图等静态资源
logs/            — command-log hook 自动生成的指令日志（command-log.jsonl）
实盘记录/         — 实盘操作与"镜子测试"记录
筛选公司/         — 去劣筛选/晨星筛选的全市场结果池（含 A股/科创板召回池子目录）
README.md / README_EN.md — 项目介绍（中/英），含完整 Skill 列表和快速开始
```

## Skills 一览（18个）

Skill 文件本身即 Prompt 定义，复制到 `~/.claude/commands/` 后以 `/skill-name 参数` 调用。新增/修改 Skill 后应同步更新 `README.md` 的 Skill 表格（README 当前记录 16 个，落后于 `skills/` 目录下实际的 18 个文件，含 `bottleneck-hunter`、`wechat-article` 尚未补充进 README）。

### 🔬 深度研究类
| Skill | 用途 |
|------|------|
| `/investment-research` | 四大师综合深度分析（七模块顺序执行） |
| `/investment-team` | 多 Agent 并行投研团队（4 角色并行：商业模式/财务估值/行业竞争/风险管理层） |
| `/management-deep-dive` | 管理层纵深研究——"买股票就是买人" |
| `/private-company-research` | 未上市公司深度研究（蚂蚁、SpaceX 等信息稀缺公司） |
| `/deep-company-series` | 8 篇长文系列拆一家公司，约 12 万字，公众号/视频号发布 |
| `/bottleneck-hunter` | 供应链瓶颈猎手——从超级趋势反推第二/三层供应链瓶颈套利机会 |

### 📊 财报分析类
| Skill | 用途 |
|------|------|
| `/earnings-review` | 财报精读（只读一手资料：年报/季报/电话会纪要） |
| `/earnings-team` | 财报精读团队：四大师并行解读 → Team Lead 综合 → 编辑润色 → 读者评审 → 可发布文章 |

### 🏭 行业筛选类
| Skill | 用途 |
|------|------|
| `/industry-research` | 产业链全景扫描，按环节切片做个股分析 |
| `/industry-funnel` | 行业漏斗筛选：全市场 → 粗筛 → 终选 3 家深度分析 |
| `/quality-screen` | 去劣筛选：7 条硬指标快速排除非一流公司，支持个股/行业/指数/主题批量 |
| `/investment-checklist` | 巴菲特买入前 Checklist，支持多公司批量 |

### 📈 持仓管理类
| Skill | 用途 |
|------|------|
| `/portfolio-review` | 组合管理与优化（仓位、集中度、再平衡） |
| `/thesis-tracker` | 投资论文追踪——买入后的纪律系统，检测论文是否被证伪 |
| `/news-pulse` | 股价异动快速归因（4 Agent 并行，10 分钟出结论） |

### 🧠 思维工具与规范类
| Skill | 用途 |
|------|------|
| `/dyp-ask` | 段永平问答——以他的思维方式回答任意问题 |
| `/wechat-article` | 微信公众号文章：作者-编辑-读者三 Agent 协作产出可发布初稿 |
| `/financial-data` | 财务数据获取与交叉验证规范（非独立产出 Skill，被其他 Skill 引用的数据规范） |

## 报告目录结构

所有报告按**公司名**建文件夹，公司相关的所有报告放在对应文件夹内：

```
reports/
├── AI产业研究/              — AI产业链全景研究（置顶）
├── 腾讯/                    — 腾讯所有研究报告
│   ├── 腾讯-research-20260408.md
│   ├── 腾讯-earnings-2025Q4.md
│   ├── 腾讯-management-20260409.md
│   └── 腾讯-thesis.md
├── 拼多多/                  — 拼多多所有研究报告
├── 蚂蚁数科-team-20260417/   — /investment-team 或 /private-company-research 的多Agent产出目录
├── bottleneck-map/          — /bottleneck-hunter 的瓶颈扫描产出（按日期/趋势分组）
├── 核电-industry-20260409.md — 行业报告放根目录
├── AI算力-funnel-20260509.md  — 漏斗筛选报告放根目录
├── AI-轮动判断-20260509.md    — 主题级综合判断报告放根目录
├── portfolio-latest.md       — 组合报告放根目录（持续更新，不归档历史版本）
└── 多公司对比-checklist-20260408.md — 多公司报告放根目录
```

全市场筛选结果（非单一公司）放在 `筛选公司/`；实盘操作与持仓校验记录放在 `实盘记录/`，不归入 `reports/`。

## 报告命名规范

| Skill | 文件命名格式 | 示例 |
|------|---------|------|
| `/investment-team` | `{公司名}/` 目录内含4个视角+最终报告 | `reports/拼多多/最终报告.md` |
| `/investment-research` | `{公司名}-research-{YYYYMMDD}.md` | `reports/腾讯/腾讯-research-20260408.md` |
| `/investment-checklist` | `{公司名}-checklist-{YYYYMMDD}.md` | `reports/腾讯/腾讯-checklist-20260408.md` |
| `/industry-research` | `{行业名}-industry-{YYYYMMDD}.md`（根目录） | `reports/核电-industry-20260409.md` |
| `/industry-funnel` | `{行业名}-funnel-{YYYYMMDD}.md`（根目录） | `reports/AI算力-funnel-20260509.md` |
| `/private-company-research` | `{公司名}-private-{YYYYMMDD}.md` | `reports/字节跳动/字节跳动-private-20260408.md` |
| `/earnings-review` | `{公司名}-earnings-{期间}.md` | `reports/腾讯/腾讯-earnings-2025Q4.md` |
| `/earnings-team` | `{公司名}/` 目录内含4个大师视角+研究底稿+公众号文章+读者评审 | `reports/腾讯/腾讯-earnings-2025Q4.md`（公众号定稿） |
| `/thesis-tracker` | `{公司名}-thesis.md`（长期维护） | `reports/腾讯/腾讯-thesis.md` |
| `/portfolio-review` | `portfolio-latest.md`（根目录，持续更新） | `reports/portfolio-latest.md` |
| `/management-deep-dive` | `{公司名}-management-{YYYYMMDD}.md` | `reports/腾讯/腾讯-management-20260409.md` |
| `/deep-company-series` | `{公司名}/《看懂{公司名}》/` 目录内 8 篇系列文章 | `reports/腾讯/《看懂腾讯》/` |
| `/bottleneck-hunter` | `bottleneck-map/{趋势名}-{YYYYMMDD}.md` | `reports/bottleneck-map/...` |
| `/quality-screen` | 单个公司纳入对应公司目录；批量（行业/指数/主题）放 `筛选公司/` | `筛选公司/好公司-去劣指标全通过-20260517.md` |
| `/news-pulse` | `{公司名}/{公司名}-news-{YYYYMMDD}.md` | 归档到对应公司目录 |

## /investment-team 文件结构

```
reports/{公司名}/
├── README.md                         — 研究框架概览+核心结论
├── 01-商业模式分析-段永平视角.md
├── 02-财务估值分析-巴菲特视角.md
├── 03-行业竞争分析-芒格视角.md
├── 04-风险管理层评估-李录视角.md
└── 最终报告.md                       — Team Lead 综合报告
```

`/private-company-research` 与 `/earnings-team` 采用同样的"多 Agent 子文件 + Team Lead 综合报告"目录模式（如 `reports/思格新能-team-20260409/`、`reports/长光辰芯-team-20260409/`）。

## 工具层（tools/）

| 工具 | 用途 |
|------|------|
| `financial_rigor.py` | 精确财务计算（Decimal 引擎）：市值校验、估值指标、多源交叉验证、Benford 异常检测。Skill 在关键校验节点自动调用 |
| `report_audit.py` | 报告数据抽检：从报告中随机抽取 15% 数据点，与可靠信源比对，输出准出/打回判决 |
| `ashare_data.py` | A股数据（腾讯行情 + 东方财富），零外部依赖，`python3.11 tools/ashare_data.py quote/financials/valuation/search` |
| `morningstar_fair_value.py` | 抓取 Morningstar 筛选器公允价值数据，计算潜在涨幅 Top 100 |
| `stock_screener.py` | 动量发现 + 价值验证选股筛（60日新高+放量 → 待选池） |
| `momentum_backtest.py` / `momentum_backtest_v2.py` | 动量+价值框架历史回测（NVDA/AMD/MU 等案例） |
| `xueqiu_scraper.py` | 雪球时间线爬虫（Playwright，登录态持久化，用于抓取特定用户原发言） |
| `log-command.sh` | `user_prompt_submit` hook 脚本，记录用户指令到 `logs/command-log.jsonl` |

所有工具优先零外部依赖（仅 stdlib），涉及精确数值计算（市值、PE、ROE等）必须用 `financial_rigor.py`，不要用浮点数手算。

## 投研分析核心原则（最高优先级）

- **客观、客观、客观**——所有投研分析必须基于事实和数据，严禁主观臆断
- 严格区分"事实"与"观点"：事实用数据支撑，观点必须明确标注为"观点"或"推测"
- **不预设立场**：不预设看多或看空，先摆数据、再推逻辑、最后得结论。结论必须从数据中自然推出
- 禁止使用"我认为"、"我觉得"、"显然"等主观表述，改用"数据显示"、"证据表明"、"根据XX来源"
- **呈现正反两面**：每个核心判断都必须附带反面论据（"但另一方面..."），让读者自己权衡
- 对不确定的事情诚实说"不确定"或"数据不足"，不要用推测填充确定性
- 所有 Skill（investment-team、investment-research、earnings-review 等）在执行时都必须遵守以上原则

## 报告语言与风格

- 所有报告使用**中文**
- 风格：直接、犀利、不说废话
- 数据必须标注来源，关键数据至少2个来源交叉验证（参见 `skills/financial-data.md` 数据源优先级规范）
- 估计值必须注明"估计"
- 评分使用★符号（★1-5），不含半星
- 穿插巴菲特/芒格/段永平/李录的语录点评

## GitHub 操作

- 本地克隆路径：`~/ai-berkshire/`
- 上游仓库：`https://github.com/xbtlin/ai-berkshire.git`
- 推送前先 `git pull --rebase origin main`（远程经常有新提交）
- commit message 用中文，描述清楚改了什么
- 不要推送中间过程文件（如 data_collection.md），只推最终报告
- 不要提交 `logs/command-log.jsonl`、雪球爬虫登录态缓存（`/tmp/xueqiu_state.json`）等本地状态文件（已在 `.gitignore` 中排除）

## 常用命令

```bash
# 推送报告到GitHub
cd ~/ai-berkshire
git add reports/xxx.md
git commit -m "添加xxx报告"
git pull --rebase origin main
git push origin main

# 精确财务计算
python3 tools/financial_rigor.py verify-market-cap --price 510 --shares 9.11e9 --reported 4.65e12 --currency HKD
python3 tools/financial_rigor.py cross-validate --field revenue --values '{"年报": 7518, "Yahoo": 7500}' --unit 亿

# 报告数据抽检
python3 tools/report_audit.py extract --report reports/xxx.md --dry-run

# A股数据
python3.11 tools/ashare_data.py quote 600519
```

## 注意事项

- 市值必须手算校验：股价 × 总股本，与报告市值对比
- 货币单位要明确（港币/人民币/美元），防止混淆
- PE/ROE等指标用 `tools/financial_rigor.py` 精确计算
- 新增 Skill 时同步更新 `README.md`（Skills 一览表格 + 快速开始命令示例）和本文件
- 报告写完后主动询问是否推送到GitHub
