---
name: seo-geo-social-automation
description: Drive the Ego Lite browser to register and complete overseas social media and backlink profiles for off-page SEO, GEO entity consistency (NAP + sameAs), and a cross-linked social matrix. Triggers on requests to build backlinks, register social accounts, build an entity/sameAs footprint, or run an overseas social matrix for a brand. The user supplies three things: a Google/Gmail account, the Ego Lite browser, and the target brand/company website info. The Skill produces a registration tracker, a sameAs JSON-LD block, and a follow-up checklist. It does not post spam, does not fabricate missing fields, and does not bypass CAPTCHA or platform terms.
---

# SEO · GEO · Social Matrix Automation

## 1. What this Skill does

Through the **Ego Lite browser**, this Skill helps set up an overseas brand footprint across social media and backlink platforms:

- **Off-page SEO**: register/complete profiles and link back to the official website (profile link + backlink signal).
- **GEO / entity consistency**: keep NAP (Name / Address / Phone) identical on every platform, then produce a `sameAs` JSON-LD block for the official site so the brand entity closes the loop.
- **Social matrix**: set up the four main accounts (Facebook, Instagram, YouTube, LinkedIn) and cross-link them; community platforms get value-first content before any link.

Deliverables: a profile tracker, a `sameAs` structured-data snippet, and a follow-up checklist that reminds the customer to finish the rest of the GEO/SEO registration.

## 2. What the user must provide (three things)

Stop and ask for anything missing. Do **not** guess or invent fields.

| # | Requirement | Details |
|---|---|---|
| 1 | Google / Gmail account | One Google/Gmail account used to sign up across platforms. Credentials stay in the browser/manager; never write the password into files, logs, or messages. |
| 2 | Ego Lite browser | Installed and reachable by the AI. Confirm it can open a page before starting. |
| 3 | Target brand / company website info | Fill `templates/brand-info-pack.md`: name, website, public email, WhatsApp number, core keywords, bio, avatar/logo. Missing fields stay blank (mark `TBD`); do not fill placeholders. |

## 3. Brand consistency rules (NAP + sameAs)

1. **Name**: exact same brand spelling on every platform.
2. **Website**: same official domain; profile links point to the matching product/home page, not a generic redirect.
3. **Public email**: the agreed public inbox only; never expose internal/private mail.
4. **WhatsApp phone**: the agreed number, formatted consistently (+country code).
5. **Bio**: naturally include the core keyword; write for humans, avoid keyword stuffing.
6. **Avatar/cover**: same logo/avatar across platforms for recognition.

After registration, collect every public profile URL into the tracker and feed them into the `sameAs` array in `templates/sameas-jsonld.md`.

## 4. Execution workflow

### Step 0 — Collect the brand pack
Fill `templates/brand-info-pack.md`. If a field (website, phone, etc.) is missing, leave it blank and list it in the follow-up checklist instead of inventing it.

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
2. Sign up with the Gmail account; save/confirm recovery detail only as instructed by the user.
3. Complete profile: name, website, email, WhatsApp, bio, avatar, category/location where asked.
4. Copy the public profile URL into the tracker.
5. Record status: `registered` / `completed` / `needs-recovery` / `blocked` / `skipped`.

### Step 3 — Matrix cross-linking
- Link the four Tier 1 accounts where the platform allows (FB ↔ IG, YouTube channel, LinkedIn company page).
- Put the website link in every main profile.

### Step 4 — Produce deliverables and reminders
1. Tracker CSV/table: platform, public URL, account, tier, status, date, notes.
2. `sameAs` JSON-LD: fill the profile URLs into the Organization snippet in `templates/sameas-jsonld.md`.
3. Follow-up checklist: which profiles still need content/avatar, which platforms need recovery, and the remaining SEO/GEO tasks the customer should finish (on-page schema, local listing verification, first posts, quarterly re-check).

## 5. Quality over quantity

- Empty-shell profiles are low value. Finish Tier 1–2 with a real avatar, bio, and a first post/asset before chasing long-tail directories.
- Bio anchor text uses the core keyword naturally, linking to the relevant product page.
- Re-check quarterly: links alive, `rel` attribute changed, profile still active.

## 6. Compliance and safety (hard limits)

- Follow each platform's terms; no bulk spam registrations, no bought/boosted fake engagement.
- Q&A/community (Reddit, Quora, Stack Exchange): contribute value first; add a link only when relevant, never a bare promo drop.
- Do **not** bypass CAPTCHA, phone verification, or anti-bot checks. If a platform blocks sign-up, mark it `blocked` and report the reason.
- Never store passwords, recovery codes, or private customer data in files pushed to any repo.
- AI-generated profile text and later content must be reviewed by a human before going live.

## 7. Output contract

- Report only real URLs returned from the browser; never invent a profile link.
- Keep brand fields exactly as supplied; preserve phone/email/website formatting.
- Distinguish facts (registered, URL captured) from suggestions (next post, pending verification).

## 8. Files

- `examples/example-brake-pad-brand.md` — one worked example: brand pack, profile plan, tracker rows, sameAs output, follow-up checklist.
- `references/platforms.md` — 40-platform checklist by tier with entry URL, value, priority.
- `templates/brand-info-pack.md` — brand NAP, keywords, assets, and account checklist to fill before running.
- `templates/sameas-jsonld.md` — Organization JSON-LD with `sameAs` array to fill.
- `templates/profile-tracker.csv` — tracker skeleton for results.
