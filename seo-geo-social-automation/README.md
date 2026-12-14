# SEO · GEO · Social Matrix Automation

Drive the **Ego Lite browser** to register and complete overseas social media and backlink profiles for SEO off-page, GEO entity consistency (NAP + `sameAs`), and a cross-linked social matrix.

## What you need before running

1. **Ego Lite browser** installed and reachable by the AI.
2. **One Gmail account** used to sign up across platforms (credentials stay in the browser/manager, never written to files).
3. **Brand info pack** (fill `templates/brand-info-pack.md`): name, official website, public email, WhatsApp number, core keywords, short bio, avatar/logo. Missing fields stay blank — nothing is invented.

## What the Skill does

- Registers profiles by value tier across 40 platforms (see `references/platforms.md`).
- Keeps NAP (name / address / phone / website) identical on every profile.
- Captures public profile URLs and generates a `sameAs` JSON-LD snippet for the official site.
- Builds a tracker and a follow-up / risk list.

## Folder layout

```
seo-geo-social-automation/
├── SKILL.md                      # Agent behavior rules
├── README.md                     # This file
├── references/
│   └── platforms.md               # 40-platform checklist by tier
└── templates/
    ├── brand-info-pack.md         # Brand NAP, keywords, assets, account checklist
    ├── sameas-jsonld.md          # Organization JSON-LD with sameAs array
    └── profile-tracker.csv       # Result tracker skeleton
```

## Run order

1. Confirm the brand pack and browser readiness.
2. Register Tier 1 (Facebook, Instagram, YouTube, LinkedIn) and complete profiles fully.
3. Continue Tier 2 → 3 → 4 from the checklist.
4. Collect profile URLs, fill the tracker, produce the `sameAs` snippet.

## Compliance

- Follow each platform's terms; no bulk spam sign-ups, no fake engagement.
- Q&A/community: value first, link only when relevant.
- Do not bypass CAPTCHA or verification; mark blocked/skipped with a reason.
- No passwords, recovery codes, or private data in any shared file.
- Human review before publishing any profile or content.

## License

This Skill is provided for the buyer's own use. Commercial resale, repackaging, or redistribution of the Skill files is prohibited without written authorization. See `LICENSE`.
