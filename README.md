# Mike 的 AI Skill 收藏库

> 日常 AI 工作中用到的 Skill / 规则集收藏。每条记录：仓库链接、用途、适用场景、安装/使用方式。
> 形式：目录式收藏，不复制源码；需要时按链接取用。
> 维护人：Mike Liu（@factoryforxps）

> 仓库结构：`README.md` 是唯一目录入口，8 大分类的全部条目内嵌其中；`SKILL-上架变现分析.md` 是专题分析（不是技能条目）。本库不存源码，每个技能只指回上游。

> ⭐ **自制主打：[seo-geo-social-Ai-manager](https://github.com/factoryforxps/seo-geo-social-Ai-manager)** — 海外社媒矩阵 + 站外 SEO + GEO 实体一致性：40 个平台清单 · 统一 NAP · `sameAs` 补丁 · 离线 HTML 工作台。
> 一键安装：`npx skills add factoryforxps/seo-geo-social-Ai-manager` · 免费开源自用（CC BY-NC 4.0）· [skills.sh 收录页](https://skills.sh/factoryforxps/seo-geo-social-Ai-manager)

## 目录分类

- [一、自制可交付 Skill](#一自制可交付-skill)
- [二、省 Token / 精简代码](#二省-token--精简代码)
- [三、AI 视频与动画生成（HyperFrames 家族）](#三ai-视频与动画生成hyperframes-家族)
- [四、编程 Agent 工程与协作技能（Matt Pocock 集）](#四编程-agent-工程与协作技能matt-pocock-集)
- [五、浏览器 / 桌面自动化 · 技能发现 · 前端设计 · 社媒自动化](#五浏览器--桌面自动化--技能发现--前端设计--社媒自动化)
- [六、DeepSeek Harness（DSH）插件](#六deepseek-harnessdsh-插件)
- [七、独立站 SEO / GEO 技能（5 件套）](#七独立站-seo--geo-技能5-件套)
- [八、待补充](#八待补充)

## 一、自制可交付 Skill

### 1. seo-geo-social-Ai-manager —— 海外社媒矩阵 + SEO 外链 + GEO 实体闭环（AI 驱动 Ego Lite 浏览器 · 带离线工作台）

- **仓库 / 下载**：https://github.com/factoryforxps/seo-geo-social-Ai-manager （Release v1.2.0 附 zip，zip 顶层就是 `SKILL.md`）
- **安装（skills.sh）**：`npx skills add factoryforxps/seo-geo-social-Ai-manager` · [skills.sh 收录页](https://skills.sh/factoryforxps/seo-geo-social-Ai-manager)
- **定位**：免费开源自用（CC BY-NC 4.0，商用转售需授权）的完整可交付 Skill——`SKILL.md` 规则 + 零依赖 Python 工具脚本（`scripts/`）+ 40 平台清单 + 离线 HTML 工作台；人在环，不自动注册、不绕过验证码。
- **用途**：自备三样东西——① Gmail 账号、② Ego Lite 浏览器、③ 目标客户品牌/公司网站信息；AI 按 40 平台清单做发现与资格评估、分批注册/完善海外社媒与外链 profile，统一 NAP，生成 `sameAs` 补丁建议，沉淀实体闭环，并产出状态追踪表与后续待办清单，提醒客户补齐剩余 GEO/SEO 注册。
- **离线工作台**：`python scripts/build_dashboard.py <项目目录>` 生成单文件 `dashboard.html`，双击打开即可看 40 平台进度、待办与 `sameAs` 预览（离线、无 CDN、无外链）。
- **前置条件**：Ego Lite 可被调用；Gmail 账号已就绪；品牌法定名/品牌名/官网/展示邮箱/WhatsApp/关键词/简介/头像齐备，缺项留空不编造。
- **能力模块**：SEO 外链注册、GEO 实体一致性（NAP + sameAs）、海外社媒矩阵互链、资格评估与人工接管。
- **合规边界**：遵守平台条款，不批量垃圾注册、不刷量；不绕过验证码/验证；社区平台先价值输出再留链；密码/验证码/OTP/Cookie 与私密数据不进共享文件；发布前人工复核。
- **文件**：`SKILL.md`（英文行为规则）、`examples/example-brake-pad-brand.md`（完整示例）、`references/platforms.md`（40 平台清单）、`templates/brand-info-pack.md`、`templates/sameas-jsonld.md`、`templates/profile-tracker.csv`、`README.md`（中英双语）、`LICENSE`。

## 二、省 Token / 精简代码

### 1. Ponytail —— 让 AI 写最少代码，省输出 Token

- **仓库**：https://github.com/DietrichGebert/ponytail
- **用途**：一套规则/插件，让 AI 编程 Agent 像“最懒的资深程序员”——只写能跑通的最少代码，不炫技、不过度设计、不堆多余解释，从而压代码量、降 Token 消耗。官方方向数据：代码量约降 53%、速度快 41%、成本降 26%（非保证值，因项目而异）。
- **适用场景**：Codex / Claude Code / Copilot / Cursor / Gemini / OpenCode 等编程 Agent；回答和代码偏长、爱写冗余实现时使用。
- **工作原理**：Agent 向上尝试方案，在第一个能站住的层级就停手交付；校验和安全逻辑不砍，只压废话和冗余实现。
- **安装（Codex CLI）**：
  ```bash
  codex plugin marketplace add DietrichGebert/ponytail
  codex plugin add ponytail@ponytail
  ```
- **安装（Claude Code）**：
  ```bash
  /plugin marketplace add DietrichGebert/ponytail
  /plugin install ponytail@ponytail
  ```
- **备注**：同名工具只从官方 `DietrichGebert/ponytail` 安装，避免下到山寨包。

### 2. Andrej Karpathy Skills —— 卡帕西 4 条行为准则，少返工少乱改

- **仓库**：https://github.com/multica-ai/andrej-karpathy-skills
- **用途**：单个 CLAUDE.md 指令文件，规则提炼自 Andrej Karpathy 对 LLM 编程常见坑的笔记，用来约束 Agent 行为习惯，减少乱改、过度设计和返工。
- **适用场景**：新项目或现有项目根目录，作为 Agent 的基础行为规范；和 Ponytail 搭配：先靠准则少犯蠢，再靠 Ponytail 压长度。
- **4 条原则**：
  1. **先想再写（Think Before Coding）**：不假设、不藏困惑；不确定就问，有多种解读先摆出来，有更简方案就说。
  2. **简洁优先（Simplicity First）**：用最小代码解决问题；不加没要求的功能、单次使用的抽象、没要的“灵活性”；200 行能压成 50 行就重写。
  3. **外科手术式改动（Surgical Changes）**：只动该动的地方；不顺手“优化”相邻代码/注释/格式，不重构没坏的东西，匹配现有风格；自己改动产生的孤儿引用才清理。
  4. **目标驱动（Goal-Driven Execution）**：给成功标准而不是一步步命令；把任务转成可验证目标（写测试复现问题、跑到通过为止），多步任务先说清计划和验证方式。
- **安装 / 使用**：下载规则文件放到项目根目录（Codex 可命名为 AGENTS.md，标题相应改动）；已有 CLAUDE.md 则追加，不要覆盖原有规则。
  ```bash
  curl -o CLAUDE.md https://raw.githubusercontent.com/multica-ai/andrej-karpathy-skills/main/CLAUDE.md
  ```
- **判断是否生效**：diff 里无关改动变少、因过度设计导致的重写变少、实现前先问澄清问题而不是出错后再改。

## 三、AI 视频与动画生成（HyperFrames 家族）

### 1. HyperFrames —— 开源 AI 视频编辑器：写 HTML 合成动画并渲染 MP4，可被编码 Agent 调用

- **仓库**：https://github.com/heygen-com/hyperframes
- **官网**：https://hyperframes.studio ｜ **文档**：https://hyperframes.heygen.com/introduction
- **官方定位**：HeyGen 出品的开源 AI 视频编辑器（Apache-2.0，TypeScript）。把 HTML / CSS / JavaScript 和可寻动画（GSAP、CSS、Lottie、Three.js、Anime.js、WAAPI 等）渲染成确定性 MP4；渲染器在 headless Chrome 逐帧抓取、FFmpeg 编码，同一输入得到同一输出。提供本地 CLI、编码 Agent 技能、浏览器/桌面 Studio、MCP 接入（beta）四条路径。
- **用途（个人场景）**：配合 AI Agent 把文案拆成分镜、加动画字幕与转场，导出 MP4，支持横屏/竖屏，不用自己手写时间线代码；适合批量做产品讲解、宣传片、无字 explainer、motion graphics、字幕卡点、图表/地图动画。
- **适用场景**：宣传短片、讲解动画、产品演示/发布视频、网站或文档转视频、Remotion 项目迁移；可接 Claude Code、Codex、Cursor、Gemini CLI 等编码 Agent，也可用浏览器/桌面 Studio 或 MCP（beta）。
- **安装（Agent 技能，推荐）**：
  ```bash
  npx skills add heygen-com/hyperframes   # 在选择器里选 Core Skills
  # 或无选择器（脚本/CI）：
  npx hyperframes skills update
  ```
- **安装（CLI 手动）**：
  ```bash
  npx hyperframes init my-video
  cd my-video
  npx hyperframes preview    # 浏览器实时预览
  npx hyperframes render     # 渲染 MP4
  ```
- **环境要求**：Node.js 22.19+、FFmpeg；本地渲染需 FFmpeg，也可 `npx hyperframes cloud render` 或部署 AWS Lambda 做分布式渲染。
- **协议与额度**：Apache-2.0，无按次渲染费或商用门槛；Studio 免费档新账号送 20,000 credits，Pro（$25/月）提供更高阶视频/图片/语音/音乐模型与每月 25,000 credits。
- **配套仓库**：社区技能 https://github.com/heygen-com/hyperframes-community-skills （社区维护，使用前先审）。
- **备注**：官方编码 Agent 接入名单为 Claude Code / Codex / Cursor / Gemini CLI 等；口述中的“WorkBuddy”未出现在官方 README，实际以仓库文档为准。竖屏/横屏由合成里的 `data-width` / `data-height` 设定。

### 2. HyperFrames 内置/相关技能明细

以下技能随 `heygen-com/hyperframes` 安装，路径在仓库 `skills/` 下；用途与触发场景对照如下。

| 技能名 | 上游路径 / 链接 | 用途 |
| --- | --- | --- |
| **hyperframes**（核心） | `skills/hyperframes`：https://github.com/heygen-com/hyperframes/tree/main/skills/hyperframes | 合成结构、data 属性、子合成与确定性渲染契约（core 角色）；进入任何动画任务前先读。 |
| **hyperframes-cli** | `skills/hyperframes-cli`：https://github.com/heygen-com/hyperframes/tree/main/skills/hyperframes-cli | 用 HyperFrames CLI 组装、检查、预览、渲染合成，并以实际输出作为证据；对应 `lint / check / snapshot / preview / render`。 |
| **media-use** | `skills/media-use`：https://github.com/heygen-com/hyperframes/tree/main/skills/media-use | 图片/视频/音频等素材的使用规范与版权边界，决定素材怎么引用、能不能用。 |
| **hyperframes-animation** | 历史快照：https://github.com/heygen-com/hyperframes/blob/207c8a4daf6480d697f203784f1fd422727569e3/skills/hyperframes-animation/SKILL.md ；第三方镜像 https://github.com/eli-ovops/skill-hyperframes-animation | 动画知识包：原子动效规则、多阶段场景蓝图、场景转场与 7 种运行时适配器（GSAP 默认，另含 Lottie、Three.js、Anime.js、CSS keyframes、WAAPI、TypeGPU）。**备注**：当前 main 分支已无此独立目录，系历史 commit 快照；第三方镜像仅供参考，使用前先审。 |

## 四、编程 Agent 工程与协作技能（Matt Pocock 集）

上游 monorepo：https://github.com/mattpocock/skills （Apache-2.0，面向真实工程而非 vibe coding；技能小、可改造、可组合，适配任意模型）。

**统一安装**（任选其一，每个 Agent 只装一次，避免技能重复两份）：

```bash
# Claude Code
claude plugin install mattpocock-skills@claude-plugins-official

# Codex
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock

# 其他 Agent（cursor / opencode / windsurf / amp / pi 等；省略 -a 走选择器）
npx skills@latest add mattpocock/skills -a <agent>
```

装好后，每个仓库首次使用其他工程技能前，先跑一次 `/setup-matt-pocock-skills`（配置 issue tracker、triage 标签、文档目录）。

### 1. grill-me —— 反复访谈，把计划/设计问透

- **上游路径**：`skills/productivity/grill-me`：https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me
- **类型**：User-invoked（手动触发）。
- **用途**：围绕一个计划、方案或设计持续追问，直到设计树的每个分支都被厘清；用于非代码场景的对齐，避免 Agent 做错方向。
- **搭配**：底层复用 `grilling` 访谈原语；需要同时沉淀术语/决策时改用 `grill-with-docs`。

### 2. grill-with-docs —— 拷问 + 领域建模 + 术语表/ADR

- **上游路径**：`skills/engineering/grill-with-docs`：https://github.com/mattpocock/skills/tree/main/skills/engineering/grill-with-docs
- **类型**：User-invoked。
- **用途**：在 grill-me 式访谈之外，同步建立项目领域模型，把难懂的决策写进 ADR，并更新 `GLOSSARY.md` 术语表；用来压 Agent 的啰嗦、统一命名、降低后续思考 Token。

### 3. improve-codebase-architecture —— 扫描可加深模块，输出架构候选报告

- **上游路径**：`skills/engineering/improve-codebase-architecture`：https://github.com/mattpocock/skills/tree/main/skills/engineering/improve-codebase-architecture
- **类型**：User-invoked。
- **用途**： surveyed 代码库，找出“深模块”改造机会，生成可视化 HTML 报告，再就你选中的候选深入拷问。建议每隔几天跑一次；它只做调研候选，不会替你解开老代码的泥团。

### 4. tdd —— 红-绿-重构的测试驱动循环

- **上游路径**：`skills/engineering/tdd`：https://github.com/mattpocock/skills/tree/main/skills/engineering/tdd
- **类型**：Model-invoked（Agent 自动取用）。
- **用途**：按红-绿-重构循环，一次一个纵向切片地写功能或修 bug；给出好/坏测试的判断指引，强化反馈回路。

### 5. setup-matt-pocock-skills —— 工程技能初始化配置

- **上游路径**：`skills/engineering/setup-matt-pocock-skills`：https://github.com/mattpocock/skills/tree/main/skills/engineering/setup-matt-pocock-skills
- **类型**：User-invoked。
- **用途**：在当前仓库配置整套工程技能——选择 issue tracker（GitHub / GitLab / 本地文件等）、约定 triage 标签、指定文档存放位置；跑一次即可。

### 6. handoff —— 会话交接文档，供另一个 Agent 继续

- **上游路径**：`skills/productivity/handoff`：https://github.com/mattpocock/skills/tree/main/skills/productivity/handoff
- **类型**：User-invoked。
- **用途**：把当前会话压缩成一份交接文档（目标、状态、决策、验证、风险、下一步），让后续 Agent 不靠历史聊天记录也能接手。

### 7. triage —— 按角色状态机流转 issue

- **上游路径**：`skills/engineering/triage`：https://github.com/mattpocock/skills/tree/main/skills/engineering/triage
- **类型**：User-invoked。
- **用途**：用一套 triage 角色状态机把 issue 过一遍，配合 `/setup-matt-pocock-skills` 里配置的标签分类处理。

## 五、浏览器 / 桌面自动化 · 技能发现 · 前端设计 · 社媒自动化

### 1. agent-browser —— 给 AI Agent 逐命令驱动的浏览器自动化 CLI

- **仓库**：https://github.com/vercel-labs/agent-browser （Apache-2.0，Rust）
- **用途**：原生 Rust CLI，Agent 一条命令操作一次浏览器；`snapshot` 把页面读成带 `@e1` 这类 ref 的紧凑文本，Agent 按 ref 动作、回读页面校验结果，循环推进；命令之间浏览器保持打开。
- **适用场景**：网页抓取、表单/点击流程、登录态会话、可挂 Browserbase / Browserless 等云浏览器；也提供 `agent-browser mcp` stdio MCP 服务。
- **安装**：
  ```bash
  npm install -g agent-browser
  agent-browser install            # 首次下载 Chrome for Testing
  # 免安装：npx agent-browser open example.com
  ```
- **技能接入**：
  ```bash
  npx skills add vercel-labs/agent-browser
  ```
- **备注**：ref 只对快照当时的页面有效，导航/DOM 变化后需重新 snapshot；隐藏、禁用、出视口或被遮挡元素上的点击会直接失败，先关掉遮挡层再重试。

### 2. find-skills —— 发现并安装开放生态里的 Agent 技能

- **仓库**：https://github.com/su-ron/find-skills
- **用途**：当用户问“怎么做 X / 有没有某类技能”时，先查 skills.sh 榜单看成熟技能，再用 CLI 检索；核验安装量、来源声誉、星标后给出推荐与安装命令。
- **核心命令**：
  ```bash
  npx skills find [query]      # 按关键词检索技能
  npx skills add <owner/repo@skill> -g -y   # 安装（-g 全局，-y 跳过确认）
  npx skills check            # 检查更新
  npx skills update           # 更新全部已装技能
  ```
- **质量判断口径**：优先 1K+ 安装量、官方来源（vercel-labs / anthropics / microsoft 等）；星标 <100 的来源保持怀疑；榜单与 CLI 都找不到时，再用通用能力直接完成，或 `npx skills init` 自建技能。
- **备注**：此为第三方分发快照，核心对接 skills.sh 开放生态；安装他人技能前先审来源与权限。

### 3. frontend-design —— Anthropic 官方前端设计技能

- **仓库**：https://github.com/anthropics/skills （技能目录 `skills/frontend-design`：https://github.com/anthropics/skills/tree/main/skills/frontend-design ，Apache-2.0）
- **用途**：把 AI 编程 Agent 变成专业前端设计，产出有辨识度、生产级的前端界面；覆盖设计语言、版式与可访问性等规范。
- **适用场景**：Claude Code / Claude.ai / Claude API；落地页、产品界面、静态站点等前端设计与改稿。
- **安装（Claude Code 插件）**：
  ```bash
  /plugin marketplace add anthropics/skills
  /plugin install example-skills@anthropic-agent-skills
  ```
- **安装（skills CLI，指定单技能）**：
  ```bash
  npx skills add https://github.com/anthropics/skills --skill frontend-design
  ```
- **备注**：官方仓库同时含 docx / pdf / pptx / xlsx / canvas-design / mcp-builder 等技能；示例与教育用途，关键任务前先在自己环境验证。

### 4. reddit-automation（reddit-skills）—— Reddit 浏览/发帖/互动自动化技能集

- **仓库**：https://github.com/quantumbyte31/reddit-skills （MIT）
- **用途**：在本机已登录的 Chrome 里以普通用户身份操作 Reddit，含五个子技能：`reddit-auth`（登录检查/会话）、`reddit-publish`（文字/链接/图片发帖）、`reddit-explore`（搜索、子版块、帖子与用户资料）、`reddit-interact`（评论/回复/赞/踩/收藏）、`reddit-content-ops`（子版块分析、趋势跟踪、互动运营）；支持自然语言复合指令链式执行。
- **前置条件**：Python ≥ 3.11、`uv` 包管理器、Google Chrome。
- **安装**：
  ```bash
  git clone https://github.com/quantumbyte31/reddit-skills.git
  cd reddit-skills && uv sync
  ```
  再在 Chrome `chrome://extensions/` 开启开发者模式，加载本项目 `extension/` 目录，启用 Reddit Bridge 扩展。
- **CLI 直调**：`python scripts/cli.py check-login / subreddit-feed / search / get-post-detail / submit-text / submit-link / submit-image / post-comment / upvote / downvote / save-post / user-profile`，JSON 输出可脚本化。
- **合规备注**：虽走真实浏览器与账号，仍须控制操作频率、避免短时批量动作；激进自动化可能触发 Reddit 限流或账号限制，不用于刷量与垃圾营销。

### 5. Freefall —— 开源语音 + 屏幕桌面操控智能体，OpenAI Skydive 的 MIT 平替

- **仓库**：https://github.com/walidboulanouar/freefall （MIT，v0.3.0，2026-12-17）
- **官网**：https://freefall.sh
- **定位**：开源 voice + screen agent，按住快捷键说话，读取屏幕并执行操作；双模型架构——快速 decision model 做是非/风险判断，planner model 逐行写命令。桌面端主打 macOS 14+ Apple 芯片，Windows / Linux 为 preview。
- **模型自由（BYOM）**：OpenAI、Anthropic（Claude）、Gemini、OpenRouter、DeepSeek、Ollama、LM Studio、vLLM 及任意 OpenAI 兼容服务；也可经 Codex CLI 直接用已登录的 ChatGPT 套餐；本地模型可离线跑，不绑死单一厂商。
- **四种运行模式**：Dry-run（只预演、不点击）、Background（默认，在目标应用内操作且不移动指针）、Drive（真实鼠标键盘，需在设置里单独授权）、Guide（只讲解/标注/画箭头，从不执行）。
- **安全与隐私**：发送消息/邮件、删除、付款、输密码等不可逆操作前弹窗确认；1 秒内连按 Esc 两次急刹，按住的按键/鼠标松开；触碰鼠标键盘可暂停/接管；密码字段不读取、不发送；无遥测，时序日志留在本机；MCP 仅绑 127.0.0.1 并需 bearer token。
- **MCP 接入**：`freefall mcp`（stdio），供 Claude Code / Codex / Cursor 等调用：观察屏幕、发起任务、下发命令、询问判断、停止任务、切换模式。
- **安装**：
  ```bash
  # 一行脚本（先校验 SHA-256，不要 sudo）
  curl -fsSL https://walidboulanouar.github.io/freefall/install.sh | sh
  # 或源码：需 Python 3.11+ / uv
  git clone https://github.com/walidboulanouar/freefall && cd freefall && make app
  ```
  也可在 Releases 下载 macOS DMG；应用未做 Apple 开发者签名，首次打开需在“隐私与安全性”里点允许。
- **与 Skydive 对照（官方 README 口径，2026-12）**：Freefall = MIT 开源 / 任意模型 / macOS + Win + Linux(preview) / 免费（仅付自己接入模型的用量）；Skydive = 闭源 / 仅 OpenAI 模型 / macOS / 含在 ChatGPT Pro，$100/月起（Free / Go / Plus 档不含）。
- **备注**：开源的是“手和眼睛”（屏幕/语音采集与执行器），速度和效果取决于接入的“大脑”模型；挂小本地模型不如官方丝滑，接强 API 日常多数任务够用。Windows / Linux 仍是 preview，真机测试不足；Intel Mac 不支持。

## 六、DeepSeek Harness（DSH）插件

> DSH = DeepSeek Harness 生态（https://github.com/deepseek-ai/deepseek-harness ，“Everything is a Plugin”）。下列 1–4 为 DSH 宿主专属插件，调 DSH 内部组件/会话接口，不能装进豆包或其他 harness；5–6 为跨平台设计，但接入非 DSH 宿主仍需对应适配。

### 1. dsh-market（DSH Market）—— DSH 内置可视化插件市场

- **仓库**：https://github.com/dsh-market/dsh-market （MIT，TypeScript；npm 包名 `dshmarket`）
- **用途**：浏览 12,000+ 社区插件，一键安装/更新、主题一键切换、收藏分组、备份恢复（文件 / WebDAV / 私有 Gist）、AI 搜索与按已装插件推荐；装前静态扫描文件访问、网络、命令权限，构建脚本默认不跑。
- **安装**：
  - 应用内（桌面 / `dsh web`）：Plugins → Add plugin，搜 `dshmarket`（一词、无连字符），Install 后 Enable。
  - CLI：`dsh plugin --profile web add dshmarket`
  - GitHub 源：`add github:dsh-market/dsh-market`（或用 Release 预构建 tgz）
- **备注**：需 dsh web 0.1.0-rc.6+；DSH 宿主专属。Desktop 版插件由桌面应用自己管理，CLI 装到 `profiles/web` 不会出现在桌面端，桌面端请走应用内插件管理器。

### 2. dsh-our-free-model（OFM）—— 本地网关接免费模型 / 多账号渠道

- **仓库**：https://github.com/Ebony-Vinyl/dsh-our-free-model （MIT，JavaScript，beta；npm scope 包 `@ebony-vinyl/dsh-our-free-model`）
- **用途**：本机网关统一接免费车道（OpenCode 免密网关、Kilo 免费池）、11 个账号渠道、76 家聚合提供商 / 自有 Key；对外提供 OpenAI Chat Completions、Responses、Anthropic Messages 三协议；含 Token 用量看板、路由降级链（`combo:<name>`）、省 Token 压缩。
- **安装**：
  ```bash
  dsh plugin --profile web add @ebony-vinyl/dsh-our-free-model
  ```
  或在 Discover → 插件索引添加 Git 源 `git+https://github.com/Ebony-Vinyl/dsh-our-free-model.git?path=market%2Findex.json` 后搜 Our Free Model。Node 要求 `^22.19.0 || >=24.0.0`。
- **边界与安全**：npm 裸名 `dsh-our-free-model` 是第三方改动打包（`index.js`/`client.js` 被改、多出 `src/channel-visibility.js`），拿不到签名清单校验与应用内升级，**勿装**，只装 scope 包。免费额度由上游单方面提供，可能限流、收费或下线；Kilo 免费池 prompt 可能被上游记录，请勿发送密码、Key、个人身份信息或商业机密；生产/敏感场景用自己的付费 API。DSH 宿主专属。

### 3. DSH-better-sidebar（Better Sidebar）—— 侧边栏 + 底部工作台

- **仓库**：https://github.com/omdsh-dev/DSH-better-sidebar （MIT，TypeScript；npm 包 `dsh-better-sidebar`）
- **用途**：开箱即用的 DSH 开发工作台：文件树与可编辑预览、Git 与只读提交图、Clues Hub（本地/飞书/GitHub 多源线索）、增强时间线、侧边聊天、多级子 Agent 任务拓扑、底部多标签终端；每个标签页可一键回退官方标签页。
- **安装**：
  ```bash
  dsh plugin --profile web add dsh-better-sidebar@latest
  ```
  装完硬刷新浏览器（Cmd/Ctrl+Shift+R）。
- **边界**：**插件版本必须匹配 DSH 宿主版本行**——v0.35.1 要求 DSH `0.3.0-rc.1+`；DSH `0.2.3-alpha.4+` 钉 `0.34.0-alpha.4`，`0.2.2-rc.3+` 钉 `0.33.0`，更早宿主按 README 兼容矩阵钉精确版本，不要用 `latest`（0.x semver caret 不跨 minor）。DSH 专属 UI 层，不可移植到其他 harness。

### 4. dsh-context —— 上下文洞察 + Token / 成本估算（DSH 官方实名推荐）

- **仓库**：https://github.com/bowenliang123/dsh-context （Apache-2.0，TypeScript；npm 包 `dsh-context`）
- **用途**：跨会话上下文生命周期管理——上下文洞察页（7 天 Token/成本 KPI 图表、活动热力图、组成环形图、可跳转会话卡片）、Context 标签页（统计/组成/时间线/事件/文件活动/命令执行）、Fleet 多 Agent 家族页、`/context` 斜杠命令；Token 按系统提示词/工具定义/用户消息/推理/回答等拆分，成本按 models.dev 价格估算。
- **安装**：
  ```bash
  dsh plugin --profile web add dsh-context
  # 更新：
  dsh plugin --profile web update dsh-context@latest
  ```
  也可在应用内 Add plugin 搜 `dsh-context`。
- **备注**：官方定位是**上下文洞察 + 成本/Token 估算**，不是单纯“花费统计”。兼容 DSH `0.2.0-rc.2+`；DSH 宿主专属。

### 5. MemSearch —— 跨 Agent 持久语义记忆（跨平台，非 DSH 专属）

- **仓库**：https://github.com/zilliztech/memsearch （MIT，Python）
- **用途**：跨 Agent 持久记忆：Markdown 为真相源（可读、可编辑、可版本控制），Milvus 为可重建影子索引；三层渐进检索（dense 向量 + BM25 稀疏 + RRF 重排），SHA-256 去重、文件监听实时索引；自动捕获每轮对话、自然语言回忆，并可把重复工作流沉淀为可复用技能。支持 Claude Code / Codex / Antigravity / DSH / OpenClaw / OpenCode / Pi / WorkBuddy。
- **DSH 安装**：
  ```bash
  uv tool install "memsearch[onnx]"
  dsh plugin --profile web add @zilliz/memsearch-dsh
  ```
- **备注**：跨平台设计，但本体是 CLI / Python API，**无官方 MCP server**；要接入豆包这类非 DSH 宿主，需先自包一层 MCP 再挂自定义连接器。默认 ONNX 本地嵌入模型约 558MB（首次从 HuggingFace 下载），可换 OpenAI / Ollama 等嵌入源；Milvus 默认 Lite 单文件，可换 Zilliz Cloud 或自建 Milvus。

### 6. ModLens —— 给纯文本模型外挂视觉（跨平台，非 DSH 专属）

- **仓库**：https://github.com/liustack/modlens （MIT，TypeScript；npm 包 `@liustack/modlens`）
- **用途**：给纯文本模型（DeepSeek、GLM 等）补视觉能力：粘贴图片后返回结构化 JSON 证据（完整转录、阅读顺序版面、实体与关系列表）。6 个内置视觉提供商（`gemini-api` / `openai` / `anthropic` / `antigravity-cli` / `claude-cli` / `kimi-cli`）+ 4 个可复用本地 CLI，组成失败转移链；密钥可逗号分隔轮换。
- **DSH 安装**：
  ```bash
  npx -y @deepseek-ai/dsh plugin --profile web add @liustack/modlens@3.28.1
  ```
  其他 harness（Claude Code / Codex / Pi / OpenCode 等）：
  ```bash
  npx -y skills add liustack/modlens --skill modlens --global
  ```
- **备注**：跨 harness，但豆包等原生多模态模型可直接看图，一般不需要此视觉桥；视觉上游额度与条款由对应提供商负责，ModLens 不托管模型输出。

## 七、独立站 SEO / GEO 技能（5 件套）

> 2026-12-23 核实并实装：5 条上游全为真实仓库，已全部装到本机 `~/.agents/skills/`（共 131 个 skill），并用它们对 www.saitebrake.com 跑完一轮体检（74/100）。星标为当日实测值。

### 1. marketing-skills —— 营销全科：SEO + CRO + 文案 + 分析（67,964 ★）

- **仓库**：https://github.com/coreyhaines31/marketingskills
- **实测数据**：67,964 ★ / 10,184 fork / 2026-01-15 创建 / JavaScript
- **定位**：按 Agent Skills 规范分发的营销技能集，CRO、文案、SEO、分析、growth engineering 全覆盖，宣称适配 50+ agent 宿主。
- **装完多出**：`ai-seo`、`seo-audit`、`cro`、`copywriting`、`content-strategy`、`analytics`、`emails`、`ads`、`aso`、`ab-testing`、`competitors`、`cold-email`、`directory-submissions` 等 40+ 个。
- **用途**：网站体检（排名卡页、流量下跌、加载慢、Google 不收录）+ 转化率 + 文案。
- **安装**：`npx skills add coreyhaines31/marketingskills -g -y`
- **备注**：口播里的“装过超 20 万”无法核实（skills.sh 不公开单仓库安装量），别写进物料；“6 万多星”成立。

### 2. Agentic SEO Skill —— 只诊断不动手：先跑脚本取证再下结论（1,189 ★）

- **仓库**：https://github.com/Bhanunamikaze/Agentic-SEO-Skill
- **实测数据**：1,189 ★ / 172 fork / 2026-03-02 创建 / Python
- **定位**：LLM-first 的 SEO 分析技能——16 个专项子技能、10 个专家 agent、88 个 utility 脚本当“证据采集器”。
- **用途**：先用脚本把站点真实数据跑出来再诊断；适合新站上线前排查、流量暴跌查因。**只管诊断，不写内容、不挖词。**
- **安装**：`npx skills add Bhanunamikaze/Agentic-SEO-Skill -g -y`（装成单个 `seo` 技能）
- **备注**：5 个里星标最少但工程化最高，需 Python 环境；易与 addyosmani/agentic-seo（365 ★）、conversion-agency/agentic-seo-skills（61 ★）混淆，认准 Bhanunamikaze。

### 3. claude-seo —— 只装一个就选它：SEO 全能（36,674 ★）

- **仓库**：https://github.com/AgriciDaniel/claude-seo
- **实测数据**：36,674 ★ / 4,797 fork / 2026-02-07 创建 / Python
- **定位**：30 个子技能 + 20 个子 agent，覆盖技术 SEO、E-E-A-T、schema、GEO/AEO、agent readiness（Lighthouse Agentic Browsing、WebMCP、llms.txt）、外链、本地 SEO、电商、国际 SEO、Google APIs，输出 PDF/HTML/Excel 报告；8 个可选扩展接实时 SEO 数据。
- **装完多出**：`seo-technical`、`seo-schema`、`seo-sitemap`、`seo-geo`、`seo-local`、`seo-programmatic`、`seo-shopify`、`seo-sxo`、`seo-publish` 等 30 个。
- **安装**：`npx skills add AgriciDaniel/claude-seo -g -y`
- **备注**：口播说“2.5 万多星”偏低，实际 3.6 万+。

### 4. claude-blog —— 写 SEO 博客 + 独立评审打分，不满分不放行（3,195 ★）

- **仓库**：https://github.com/AgriciDaniel/claude-blog
- **实测数据**：3,195 ★ / 545 fork / Python；开发主仓 `AI-Marketing-Hub/claude-blog`，公开版在此发
- **定位**：32 技能、30 个 `/blog` 命令、5 个 agent；先检索当前来源，写 answer-first 文章，独立 reviewer 100 分制打分，过 5 道交付关卡才发。
- **装完多出**：`blog-write`、`blog-seo-check`、`blog-geo`、`blog-schema`、`blog-outline`、`blog-brief`、`blog-rewrite`、`blog-audit`、`blog-localize` 等 32 个。
- **安装**：`npx skills add AgriciDaniel/claude-blog -g -y`
- **备注**：星标只有 3.2k，不是大热门，但“写完自评分、不满分继续改”这个机制独有。

### 5. GEO SEO Claude —— 专打 AI 引用率：可引用性 / AI 爬虫 / 品牌权威（12,453 ★）

- **仓库**：https://github.com/zubair-trabzada/geo-seo-claude
- **实测数据**：12,453 ★ / 1,838 fork / 2026-02-18 创建 / Python
- **定位**：GEO-first 的 SEO 技能——citability 打分、AI 爬虫分析、品牌权威、schema 标记、按平台差异化优化，输出 PDF 报告。
- **装完多出**：`geo-audit`、`geo-citability`、`geo-schema`、`geo-technical`、`geo-report`、`geo-report-pdf`、`geo-brand-mentions`、`geo-proposal`、`geo-prospect` 等 20+ 个。
- **安装**：`npx skills add zubair-trabzada/geo-seo-claude -g -y`
- **备注**：citability 口径来自 Princeton / Georgia Tech / IIT Delhi 2024 研究——134–167 词、自包含、事实密集、首句直答的段落最容易被 AI 抽走引用。

**怎么选**：只装一个 → claude-seo；流量暴跌查因 → Agentic SEO Skill；每周铺内容 → claude-blog；要被 AI 引用 → GEO SEO Claude；连 CRO/文案/邮件一起做 → marketing-skills。

## 八、待补充

> 后续发现新的 Skill，按上面条目格式追加：名称、仓库链接、用途、适用场景、安装/使用方式、备注。

### 收录条目格式模板

```markdown
### N. 名称 —— 一句话用途

- **仓库**：链接
- **用途**：这个 Skill 解决什么问题、核心做什么。
- **适用场景**：什么时候用、跑在哪些 Agent/工具上。
- **安装 / 使用**：命令或文件放置方式。
- **备注**：注意事项、搭配建议、来源。
```
