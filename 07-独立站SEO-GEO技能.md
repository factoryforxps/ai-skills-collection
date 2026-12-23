# 七、独立站 SEO / GEO 技能（5 件套 · 已实测）

> 2026-12-23 实测：5 条上游全部核实、全部装到本机 `~/.agents/skills/`（共 131 个 skill），并已用它们对 saitebrake.com 跑完一轮体检。
> 星标为查询当日真实值；与网络流传数字不一致的，以这里为准。

## 快速安装（5 行）

```bash
npx skills add coreyhaines31/marketingskills -g -y
npx skills add Bhanunamikaze/Agentic-SEO-Skill -g -y
npx skills add AgriciDaniel/claude-seo -g -y
npx skills add AgriciDaniel/claude-blog -g -y
npx skills add zubair-trabzada/geo-seo-claude -g -y
```

装完在 `~/.agents/skills/` 下会多出 130+ 个 skill 目录，每个都是独立可触发的技能。

---

## 1. marketing-skills —— 营销全科：SEO + CRO + 文案 + 分析（67,964 ★）

- **仓库**：https://github.com/coreyhaines31/marketingskills
- **实测数据**：67,964 ★ / 10,184 fork / 78 open issues / 2026-01-15 创建 / JavaScript
- **定位**：按 Agent Skills 规范分发的营销技能集，覆盖 CRO、文案、SEO、分析、growth engineering；宣称适配 Claude Code / Codex / Cursor 等 50+ agent 宿主。
- **装完实际多出**：`ai-seo`、`seo-audit`、`cro`、`copywriting`、`content-strategy`、`analytics`、`emails`、`ads`、`aso`、`ab-testing`、`competitors`、`cold-email`、`directory-submissions` 等 40+ 个子技能。
- **用途**：给网站做体检——排名卡页、流量下跌、加载慢、Google 不收录；顺带做转化率与文案。
- **适用场景**：任何支持 Agent Skills 的客户端；做独立站全站体检的首选入口。
- **备注**：口播里“装过超 20 万”无法核实（skills.sh 未公开单仓库安装量），**不要把这句写进物料**；“6 万多星”成立。

## 2. Agentic SEO Skill —— 只诊断不动手：先跑脚本取数据再下结论（1,189 ★）

- **仓库**：https://github.com/Bhanunamikaze/Agentic-SEO-Skill
- **实测数据**：1,189 ★ / 172 fork / 13 open issues / 2026-03-02 创建 / Python
- **定位**：LLM-first 的 SEO 分析技能——16 个专项子技能、10 个专家 agent、88 个可选 utility 脚本（作为“证据采集器”）。
- **用途**：先用脚本把站点真实数据跑出来，再据此诊断；适合新站上线前排查、流量暴跌查因。**只管诊断，不写内容、不挖词。**
- **安装**：`npx skills add Bhanunamikaze/Agentic-SEO-Skill -g -y`（装成单个 `seo` 技能）
- **备注**：5 个里星标最少，但工程化程度最高；脚本需 Python 环境；名字易与 addyosmani/agentic-seo（365 ★）、conversion-agency/agentic-seo-skills（61 ★）混淆，认准 Bhanunamikaze。

## 3. claude-seo —— 只装一个就选它：SEO 全能（36,674 ★）

- **仓库**：https://github.com/AgriciDaniel/claude-seo
- **实测数据**：36,674 ★ / 4,797 fork / 57 open issues / 2026-02-07 创建 / Python
- **定位**：通用 SEO 技能集——30 个子技能 + 20 个子 agent，覆盖技术 SEO、E-E-A-T、schema、GEO/AEO、agent readiness（Lighthouse Agentic Browsing、WebMCP、llms.txt）、外链、本地 SEO、电商、国际 SEO、Google APIs，以及 PDF/HTML/Excel 报告；另有 8 个可选扩展接实时 SEO 数据。
- **装完实际多出**：`seo-technical`、`seo-schema`、`seo-sitemap`、`seo-geo`、`seo-local`、`seo-programmatic`、`seo-shopify`、`seo-sxo`、`seo-publish` 等 30 个。
- **适用场景**：技术审计、schema 改造、GSC/GA4 数据对接、国际多语言站审计。
- **备注**：口播说“2.5 万多星”偏低，实际 3.6 万+；博主首推的那个就是它。

## 4. claude-blog —— 写博客 + 独立评审打分，不满 100 不放行（3,195 ★）

- **仓库**：https://github.com/AgriciDaniel/claude-blog
- **实测数据**：3,195 ★ / 545 fork / 2026-02-17 创建 / Python；开发主仓 `AI-Marketing-Hub/claude-blog`，公开版本在此发。
- **定位**：32 个技能、30 个 `/blog` 命令、5 个 agent。先检索当前来源，再写 answer-first 的文章（同时面向 Google 与 AI 答案），由独立 reviewer 给每篇打 100 分制评分，过 5 道交付关卡才发布。
- **装完实际多出**：`blog-write`、`blog-seo-check`、`blog-geo`、`blog-schema`、`blog-outline`、`blog-brief`、`blog-rewrite`、`blog-audit`、`blog-localize` 等 32 个。
- **适用场景**：独立站内容栏目的持续产出与自评；把旧文按新口径重写。
- **备注**：星标只有 3.2k，不是大热门项目，但“写完自评分、不满分继续改”这个机制是它独有的。

## 5. GEO SEO Claude —— 专打 AI 引用率：可引用性 / AI 爬虫 / 品牌权威（12,453 ★）

- **仓库**：https://github.com/zubair-trabzada/geo-seo-claude
- **实测数据**：12,453 ★ / 1,838 fork / 36 open issues / 2026-02-18 创建 / Python
- **定位**：GEO-first 的 SEO 技能——citability 打分、AI 爬虫分析、品牌权威、schema 标记、按平台差异化优化，输出 PDF 报告。
- **装完实际多出**：`geo-audit`、`geo-citability`、`geo-schema`、`geo-technical`、`geo-report`、`geo-report-pdf`、`geo-brand-mentions`、`geo-proposal`、`geo-prospect` 等 20+ 个。
- **适用场景**：查“内容是否容易被 AI 抓取引用”，重点看结论句、数据支撑、段落结构；竞品对比与客户提案。
- **备注**：citability 口径来自 Princeton / Georgia Tech / IIT Delhi 2024 研究——**134–167 词、自包含、事实密集、首句直答**的段落最容易被 AI 抽走引用。

---

## 怎么选（省时间版）

| 你的情况 | 用哪个 |
| --- | --- |
| 只想装一个 | claude-seo（30 子技能覆盖最广） |
| 站已经上线、流量突然掉了 | Agentic SEO Skill（脚本取证查因） |
| 要铺内容、每周更新博客 | claude-blog（自带 100 分评审关卡） |
| 要被 ChatGPT / Perplexity / AI Overview 引用 | GEO SEO Claude（citability 打分） |
| 要连 CRO、文案、邮件一起做 | marketing-skills（全科） |

## 实测案例

2026-12-23 用这套对 `www.saitebrake.com` 跑了一轮：综合 74/100，抓取索引 92、国际化 90、结构化数据 82、可引用性 80、性能 62、实体一致性 58。主要问题集中在 sameAs 死链、WebSite.url 与 canonical 不一致、HTML 未进边缘缓存、首页缺 FAQPage。
