# Mike 的 AI Skill 收藏库

> 日常 AI 工作中用到的 Skill / 规则集收藏。每条记录：仓库链接、用途、适用场景、安装/使用方式。
> 形式：目录式收藏，不复制源码；需要时按链接取用。
> 维护人：Mike Liu（@factoryforxps）

## 目录分类

- [一、省 Token / 精简代码](#一省-token--精简代码)
- [二、待补充](#二待补充)

## 一、省 Token / 精简代码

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

## 二、待补充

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
