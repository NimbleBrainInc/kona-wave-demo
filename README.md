# Business as Code — Demo Repository

Demo materials for the "Business as Code" presentation at AI Summit Hawaii.

## What this demonstrates

A business owner starts with a junk drawer of messy notes, a CSV export, and some email threads. Over 9 beats, they use natural language prompts to transform that chaos into a structured business system — brand identity, product catalog, CRM, personalized emails, a landing page, and recurring operations reviews.

The fictional business is **Kona Wave Coffee**, a small-batch roastery in Holualoa on the Big Island.

## Structure

```
kona-wave-demo/
├── README.md
├── kona-wave-coffee/      # The demo repo — start here
│   ├── raw/               # Messy business files (the junk drawer)
│   └── assets/            # Logo
└── reference/             # Pre-built outputs + prompts for each beat
    ├── 0-junk-drawer/     # Starting state + presenter notes
    ├── 1-structure/       # CLAUDE.md, brand identity, skills
    ├── 2-products/        # Product catalog, wholesale terms
    ├── 3-contacts/        # 45 structured contact files
    ├── 4-insights/        # Stale account analysis
    ├── 5-emails/          # Re-engagement email drafts
    ├── 6-landing-page/    # Branded HTML landing page
    ├── 7-operations-loop/ # Weekly review + operations skill
    └── 8-experiment/      # Subscription box campaign (branch experiment)
```

## How to run the demo

1. Open Claude Code in `kona-wave-coffee/`
2. Open `reference/0-junk-drawer/PROMPT.md` for the opening patter
3. For each beat (1–8), open the corresponding `reference/N-*/PROMPT.md`, copy the prompt, paste it into Claude Code
4. Watch the agent build the business system in real time

Each `PROMPT.md` contains the exact prompt, expected output, and presenter talking points.

## The beats

| Beat | Prompt (gist) | What gets built |
|------|---------------|-----------------|
| 0 | — | Show the mess |
| 1 | "Understand my business and set up structure" | CLAUDE.md, brand voice/colors/story, skills |
| 2 | "Structure my products" | Product catalog, wholesale terms |
| 3 | "Organize my contacts" | 45+ CRM contact files from CSV + a napkin note |
| 4 | "Which accounts are stale?" | Cross-domain analysis, priority ranking |
| 5 | "Write re-engagement emails" | 3 personalized drafts in brand voice |
| 6 | "Build me a landing page" | Production-quality branded HTML |
| 7 | "Set up a weekly review" | Operations loop + first review |
| 8 | "Explore a subscription box" | Campaign plan, landing page, emails (on a branch) |

## Reference outputs as fallback

If a live beat goes sideways on stage, the `reference/` folder has the pre-built output for every step. You can show the reference and keep moving.

## Image Credits

Photos in `kona-wave-coffee/raw/images/` are used for demo purposes only and are not part of the fictional business. Credit to the original photographers:

- Photo by [Clay Banks](https://unsplash.com/@claybanks) on [Unsplash](https://unsplash.com/photos/person-holding-white-ceramic-cup-with-hot-coffee-_wkd7XBRfU4)
- Photo by [Nathan Dumlao](https://unsplash.com/@nate_dumlao) on [Unsplash](https://unsplash.com/photos/shallow-focus-photography-of-coffee-late-in-mug-on-table-zUNs99PGDg0)
- Photo by [Nathan Dumlao](https://unsplash.com/@nate_dumlao) on [Unsplash](https://unsplash.com/photos/three-person-holding-beverage-cups-6VhPY27jdps)
