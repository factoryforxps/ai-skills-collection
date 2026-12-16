# Mike 的 AI Skill 收藏库

> 日常 AI 工作中用到的 Skill / 规则集收藏。每条记录：仓库链接、用途、适用场景、安装/使用方式。
> 形式：目录式收藏，不复制源码；需要时按链接取用。
> 维护人：Mike Liu（@factoryforxps）

## 目录分类

- [一、自制可交付 Skill](#一自制可交付-skill)
- [二、省 Token / 精简代码](#二省-token--精简代码)
- [三、AI 视频与动画生成](#三ai-视频与动画生成)
- [四、待补充](#四待补充)

## 一、自制可交付 Skill

### 1. seo-geo-social-Ai-manager —— 海外社媒 GEO SEO AI 管理：AI 驱动浏览器做社媒矩阵 + SEO 外链 + GEO 实体闭环（源码可见引流版）

- **公开仓库**：https://github.com/factoryforxps/seo-geo-social-Ai-manager
- **本地目录**：`seo-geo-social-Ai-manager/`
- **定位**：源码可见（source-available）引流版——规则骨架 + 1 个完整示例 + 中英双语文档；禁止商用转售/二次打包/再分发，用于攒 Star、被搜到、导流。
- **用途**：自备三样东西——① Gmail 账号、② Ego Lite 浏览器、③ 目标客户品牌/公司网站信息；AI 按 40 平台清单做发现与资格评估、分批注册/完善海外社媒与外链 profile，统一 NAP，生成 `sameAs` 补丁建议，沉淀实体闭环，并产出状态追踪表与后续待办清单，提醒客户补齐剩余 GEO/SEO 注册。
- **前置条件**：Ego Lite 可被调用；Gmail 账号已就绪；品牌法定名/品牌名/官网/展示邮箱/WhatsApp/关键词/简介/头像齐备，缺项留空不编造。
- **能力模块**：SEO 外链注册、GEO 实体一致性（NAP + sameAs）、海外社媒矩阵互链、资格评估与人工接管。
- **合规边界**：遵守平台条款，不批量垃圾注册、不刷量；不绕过验证码/验证；社区平台先价值输出再留链；密码/验证码/OTP/Cookie 与私密数据不进共享文件；发布前人工复核。
- **文件**：`SKILL.md`（英文行为规则）、`examples/example-brake-pad-brand.md`（完整示例）、`references/platforms.md`（40 平台清单）、`templates/brand-info-pack.md`、`templates/sameas-jsonld.md`、`templates/profile-tracker.csv`、`README.md`（中英双语）、`LICENSE`。

## 二、省 Token / 精简代码

### 1. Ponytail —— 让 AI 写最少代码，省输出 Token

- **仓库**：https://github.com/DietrichGebert/ponytail
- **用途**：一套规则/插件，让 AI 编程 Agent 像"最懒的资深程序员"——只写能跑通的最少代码，不炫技、不过度设计、不堆多余解释，从而压代码量、降 Token 消耗。官方方向数据：代码量约降 53%、速度快 41%、成本降 26%（非保证值，因项目而异）。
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
  2. **简洁优先（Simplicity First）**：用最小代码解决问题；不加没要求的功能、单次使用的抽象、没要的"灵活性"；200 行能压成 50 行就重写。
  3. **外科手术式改动（Surgical Changes）**：只动该动的地方；不顺手"优化"相邻代码/注释/格式，不重构没坏的东西，匹配现有风格；自己改动产生的孤儿引用才清理。
  4. **目标驱动（Goal-Driven Execution）**：给成功标准而不是一步步命令；把任务转成可验证目标（写测试复现问题、跑到通过为止），多步任务先说清计划和验证方式。
- **安装 / 使用**：下载规则文件放到项目根目录（Codex 可命名为 AGENTS.md，标题相应改动）；已有 CLAUDE.md 则追加，不要覆盖原有规则。
  ```bash
  curl -o CLAUDE.md https://raw.githubusercontent.com/multica-ai/andrej-karpathy-skills/main/CLAUDE.md
  ```
- **判断是否生效**：diff 里无关改动变少、因过度设计导致的重写变少、实现前先问澄清问题而不是出错后再改。

## 三、AI 视频与动画生成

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
- **备注**：官方编码 Agent 接入名单为 Claude Code / Codex / Cursor / Gemini CLI 等；口述中的"WorkBuddy"未出现在官方 README，实际以仓库文档为准。竖屏/横屏由合成里的 `data-width` / `data-height` 设定；核心技能为 `/hyperframes`、`/hyperframes-cli`、`/hyperframes-registry`、`/media-use`、`/reverse-any-video`、`/style-sampling`，`/figma`、`/slideshow`、`/remotion-to-hyperframes`、`/agent-wrapped` 按需安装。

## 四、待补充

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
