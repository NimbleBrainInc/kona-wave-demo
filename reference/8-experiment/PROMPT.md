# Beat 8: "Experiment safely"

> **Presenter note:** Show that the system supports safe experimentation. Branch, explore, decide later. ~2 minutes.

## Prompt

```
I'm thinking about launching a subscription coffee box — a curated monthly
box with a different single-origin each month. Let's explore this without
committing to it. Create a branch and build out what this would look like —
campaign plan, landing page, and outreach emails to our top retail subscribers.
```

## What the agent produces (on branch `experiment/subscription-box`)

- `marketing/campaigns/subscription-box.md` — Full campaign plan (pricing, logistics, positioning, launch timeline)
- `marketing/site/subscription.html` — Branded landing page for the subscription box
- `email/drafts/subscription-launch-*.md` — Outreach emails to top retail subscribers
- All on a feature branch, not main

## What to show

```bash
git branch                        # show the experiment branch
git log --oneline main..HEAD      # show work done on branch
ls marketing/campaigns/
open marketing/site/subscription.html  # show the landing page
```

Then:
```bash
git checkout main                 # back to main — experiment preserved but not committed
```

## What to say

"Git branch. The business brain can explore ideas without risk. Everything we just built — the campaign plan, the landing page, the outreach emails — it's all on a branch. If Kai and Lani love it, they merge it in. If not, it sits there, no harm done.

This is how you think with a system. You don't have to commit to an idea to explore it fully."
