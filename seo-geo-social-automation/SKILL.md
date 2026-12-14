---
name: seo-geo-social-automation
description: Drive Ego Lite browser to register and complete overseas social media & backlink profiles for SEO off-page, GEO entity consistency (NAP + sameAs), and a social media matrix. Use when the user asks to build backlinks, register social accounts, set up an entity/sameAs footprint, or run an overseas social matrix for a brand. Requires a Gmail account, Ego Lite browser, and a brand info pack. Does not post spam, does not fabricate missing fields, and does not bypass CAPTCHA or platform terms.
---

# SEO · GEO · Social Matrix Automation

## 1. Purpose

This Skill automates, through the **Ego Lite browser**, the setup of an overseas brand footprint across social media and backlink platforms:

- **SEO off-page**: register/complete profiles and link back to the official website (backlink + profile signal).
- **GEO / entity consistency**: keep NAP (Name / Address / Phone) identical everywhere, then emit a `sameAs` JSON-LD block for the official site so the brand entity closes the loop.
- **Social matrix**: set up the four main accounts (Facebook, Instagram, YouTube, LinkedIn) and cross-link the matrix; community platforms get value-first content before any link.

It produces a tracker of registered profiles, a `sameAs` structured-data snippet, and a follow-up / risk note list.

## 2. Prerequisites (verify before any action)

Stop and ask the user for anything missing. Do **not** guess or invent fields.

| Required | What it is | Notes |
|---|---|---|
| Ego Lite browser | Browser the AI can drive | Must be installed and reachable; confirm it can open pages before starting. |
| Gmail account | One Google/Gmail account used to register platforms | Credentials stay in the browser/manager; never write the password into files, logs, or messages. |
| Brand info pack | Name, website, public email, WhatsApp phone, core keywords, bio, avatar/logo | Empty fields stay empty in the output; mark them "to fill later". Fill `templates/brand-info-pack.md`. |
| Platform list | The 40-platform checklist in `references/platforms.md` | Execute by tier, highest value first. |

If a field (website, phone, etc.) is not provided, leave it blank in the profile and in the tracker — do not fill a placeholder.

## 3. Brand consistency rules (NAP + sameAs)

1. **Name**: exact same brand spelling on every platform.
2. **Website**: same official domain; profile links point to the matching product/home page, not a generic redirect.
3. **Public email**: the agreed public inbox only; do not expose internal/private mail.
4. **WhatsApp phone**: the agreed number, formatted consistently (+country code).
5. **Bio**: naturally include the core keyword; write for humans, avoid keyword stuffing.
6. **Avatar/cover**: same logo/avatar across platforms for recognition.

After registration, collect every public profile URL into the tracker and feed them into the `sameAs` array in `templates/sameas-jsonld.md`.

## 4. Execution workflow

### Step 0 — Collect the brand pack
Fill `templates/brand-info-pack.md`: brand name, website, public email, WhatsApp, keywords, short bio, avatar file. Write them into a local working note (not a public repo).

### Step 1 — Browser readiness
Launch Ego Lite, confirm it loads and can reach a site. Keep one browser session per run; do not open duplicate sign-up tabs.

### Step 2 — Register by tier
Follow `references/platforms.md` tier order:
- **Tier 1**: Facebook, Instagram, YouTube, LinkedIn (main accounts, complete profile fully).
- **Tier 2**: B2B / high-value directories and local listings.
- **Tier 3**: content / video / image platforms.
- **Tier 4**: Q&A / community / directory.

For each platform:
1. Open the official registration URL from the checklist.
2. Sign up with the Gmail account; save/confirm any recovery detail as instructed by the user.
3. Complete profile: name, website, email, WhatsApp, bio, avatar, category/location where asked.
4. Copy the resulting public profile URL into the tracker.
5. Record status: `registered` / `completed` / `needs-recovery` / `blocked` / `skipped`.

### Step 3 — Matrix cross-linking
- Link the four Tier 1 accounts to each other where the platform allows (FB ↔ IG, YouTube channel, LinkedIn company page).
- Put the website link in every main profile.

### Step 4 — Produce the deliverables
1. Tracker CSV/table: platform, public URL, account, tier, status, date, notes.
2. `sameAs` JSON-LD: fill the profile URLs into the Organization snippet in `templates/sameas-jsonld.md` for the official site.
3. Follow-up list: profiles still needing content/avatar, platforms pending recovery, any blocked/skipped reason.

## 5. Quality over quantity

- Empty-shell profiles are low value. Prioritize finishing Tier 1–2 with real avatar, bio, and a first post/asset before chasing long-tail directories.
- Anchor text in bios should use the core keyword naturally, linking to the relevant product page.
- Re-check quarterly: links alive, `rel` attribute changed, profile still active.

## 6. Compliance and safety (hard limits)

- Follow each platform's terms; do not batch spam registrations, do not buy/boost fake engagement.
- Q&A/community (Reddit, Quora, Stack Exchange): contribute value first; add a link only when relevant, never a bare promo drop.
- Do **not** bypass CAPTCHA, phone verification, or anti-bot checks. If a platform blocks sign-up, mark it `blocked` and report the reason.
- Never store passwords, recovery codes, or private customer data in files pushed to any repo.
- AI-generated profile text and any later content must be reviewed by a human before going live.

## 7. Output contract

- Report only real URLs returned from the browser; never invent a profile link.
- Keep the user's brand fields exactly as supplied; preserve formatting of phone/email/website.
- Distinguish facts (registered, URL captured) from suggestions (next post, pending verification).

## 8. Files

- `references/platforms.md` — 40-platform checklist by tier with entry URL, value, priority.
- `templates/brand-info-pack.md` — brand NAP, keywords, assets, and account checklist to fill before running.
- `templates/sameas-jsonld.md` — Organization JSON-LD with `sameAs` array to fill.
- `templates/profile-tracker.csv` — tracker skeleton for results.
