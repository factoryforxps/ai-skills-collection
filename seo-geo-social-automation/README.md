# SEO · GEO · Social Matrix Automation

> An open-source skill skeleton that drives the **Ego Lite browser** to register and complete overseas social media and backlink profiles for off-page SEO, GEO entity consistency (NAP + `sameAs`), and a cross-linked social matrix.
>
> This repo is the **free, open引流 (lead-generation) version**: rule skeleton + one worked example + full bilingual docs. It is free to use, but **commercial resale, repackaging, and redistribution are prohibited** without written authorization.

---

## English README

### What you need before running

The user supplies three things:

1. **A Google / Gmail account** — used to sign up across platforms (credentials stay in the browser/password manager, never written to files).
2. **The Ego Lite browser** — installed and reachable by the AI.
3. **Target brand / company website info** — fill `templates/brand-info-pack.md`: name, website, public email, WhatsApp, keywords, bio, avatar. Missing fields stay blank; nothing is invented.

### What the Skill does

- Registers profiles by value tier across 40 platforms (`references/platforms.md`).
- Keeps NAP (name / address / phone / website) identical on every profile.
- Captures public profile URLs and produces a `sameAs` JSON-LD snippet for the official site.
- Builds a tracker and a follow-up checklist reminding the customer to finish the rest of the GEO/SEO registration.

### Folder layout

```
seo-geo-social-automation/
├── SKILL.md                        # Agent behavior rules (English)
├── README.md                       # This file (EN + 中文)
├── LICENSE                         # Usage terms: no commercial resale / redistribution
├── examples/
│   └── example-brake-pad-brand.md  # One worked end-to-end example
├── references/
│   └── platforms.md                # 40-platform checklist by tier
└── templates/
    ├── brand-info-pack.md          # Brand NAP, keywords, assets, account checklist
    ├── sameas-jsonld.md            # Organization JSON-LD with sameAs array
    └── profile-tracker.csv         # Result tracker skeleton
```

### Run order

1. Confirm the brand pack and browser readiness.
2. Register Tier 1 (Facebook, Instagram, YouTube, LinkedIn) and complete profiles fully.
3. Continue Tier 2 → 3 → 4 from the checklist.
4. Collect profile URLs, fill the tracker, produce the `sameAs` snippet and follow-up checklist.

### Compliance

- Follow each platform's terms; no bulk spam sign-ups, no fake engagement.
- Q&A/community: value first, link only when relevant.
- Do not bypass CAPTCHA or verification; mark blocked/skipped with a reason.
- No passwords, recovery codes, or private data in any shared file.
- Human review before publishing any profile or content.

### License

Free for your own business use. Commercial resale, repackaging, redistribution, and removal of the copyright notice are prohibited without written authorization. See `LICENSE`.

---

## 中文使用说明

### 运行前自备三样东西

1. **一个 Google / Gmail 账号**：用于各平台注册；密码留在浏览器或密码管理器，不写入任何文件。
2. **Ego Lite 浏览器**：已安装且能被 AI 调用。
3. **目标客户品牌 / 公司网站信息**：填 `templates/brand-info-pack.md`（名称、官网、展示邮箱、WhatsApp、关键词、简介、头像）。缺项留空，不编造。

### Skill 做什么

- 按价值梯队在 40 个平台注册/完善 profile（清单见 `references/platforms.md`）。
- 统一所有平台的 NAP（名称 / 地址 / 电话 / 网站）。
- 收集公开主页 URL，生成官网用的 `sameAs` JSON-LD 片段。
- 产出注册追踪表和后续待办清单，提醒客户补齐剩余 GEO/SEO 注册与内容。

### 执行顺序

1. 确认品牌信息包与浏览器就绪。
2. 先做第一梯队（FB / IG / YouTube / LinkedIn），资料填全。
3. 按清单继续第二 → 三 → 四梯队。
4. 收集主页链接，填追踪表，产出 `sameAs` 片段和待办清单。

### 合规提醒

- 遵守各平台条款，不批量垃圾注册、不刷量。
- 社区/问答平台先提供价值，再视情况留链接。
- 不绕过验证码或验证；被拦截/跳过要写明原因。
- 密码、验证码、客户机密不进任何共享文件。
- AI 生成的简介和内容上线前需人工复核。

### 授权说明

本 Skill 免费供自身业务使用；未经书面授权，禁止商用转售、二次打包、再分发，禁止删除版权声明。详见 `LICENSE`。
