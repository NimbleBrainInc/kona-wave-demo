# Kona Wave Coffee — Business System of Record

## About This Business

Kona Wave Coffee is a small-batch coffee roastery in Holualoa on the Kona Coast of Hawaii's Big Island. Founded in 2019 by Kai and Lani Nakamura on land that belonged to Lani's grandfather (Tutu kane), who grew coffee there since the 1960s.

**What we do:** Grow, roast, and sell single-origin 100% Kona coffee.
**Channels:** DTC (website + Ali'i Drive farmers market), wholesale (Big Island + Oahu restaurants, hotels, cafes), corporate gifting.
**Team:** 8 people — Kai (ops/roasting/wholesale), Lani (farm/QC/brand), Marcus (head roaster), Jake & Malia (farm), Keoni (packing/shipping), Sarah (CS/social), Tom (sales).
**Revenue:** ~$600K/year, growing ~20% YoY.
**Location:** Holualoa, Kona Coast, Big Island, Hawaii (farm at ~1,500 ft elevation on Hualalai).
**New development:** Honaunau Single-Origin — first harvest from newly acquired lower-elevation plot. Limited supply, exceptional quality.

## Directory Structure

```
kona-wave-coffee/
├── CLAUDE.md                    # This file — the system instruction manual
├── raw/                         # Original unstructured business files (preserved)
├── assets/                      # Logo, images, brand assets
├── brand/                       # Structured brand identity
│   ├── voice.md                 # Brand voice and tone guidelines
│   ├── colors.md                # Color palette with hex codes
│   └── story.md                 # Origin story (structured from notes)
├── knowledge/                   # Structured business knowledge
│   ├── product-catalog.md       # Complete product catalog
│   └── wholesale-terms.md       # Wholesale pricing and terms
├── crm/
│   └── contacts/                # Individual contact files (YAML frontmatter + notes)
├── email/
│   └── drafts/                  # Email drafts ready for review
├── marketing/
│   └── site/                    # Marketing website files
├── operations/                  # Operations reviews and reports
└── skills/                      # Agent skills for recurring tasks
```

## Contact File Format

Each contact in `crm/contacts/` uses this format:

```markdown
---
name: Full Name
company: Company Name
role: Title/Role
type: wholesale | retail | corporate | lead | partner | press | trade
email: email@example.com
phone: (808) 555-0000
status: active | stale | lead | inactive
last_order: YYYY-MM-DD
lifetime_value: $0
tags: [tag1, tag2]
---

## Notes

Free-form notes about this contact, interaction history, preferences.
```

## Brand Voice (Quick Reference)

**Tagline:** "Rooted in Kona."
**We are:** Neighbors, farmers, storytellers. Warm, genuine, proud but humble.
**We are not:** Corporate, salesy, pretentious, or "mainland brand playing Hawaiian."
**Tone:** Talk like you're chatting on the lanai. Use Hawaiian words naturally.
**Key phrases:** 'aina (love of land), 'ohana (family/community), aloha spirit.

## Key Business Rules

- Wholesale pricing: 5lb = 20% off retail, 10lb = 25% off, 25lb = 30% off
- Monthly auto-ship: additional 5% off
- Minimum wholesale order: 5lbs per product
- Free shipping on wholesale orders over $200
- New accounts: prepay for first 3 orders, then net 30
- Honaunau allocation: 70% retail / 30% wholesale (limited supply)
- Samples: 2 free per prospect, then $8/4oz bag

## Skills

Skills in `skills/` define how the agent handles recurring tasks. Always read the relevant skill before executing a task type.
