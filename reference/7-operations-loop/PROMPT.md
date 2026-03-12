# Beat 7: "Build the loop"

> **Presenter note:** This shows the system can operate on itself — recurring reviews, not one-shot tasks. The business brain monitors itself. ~3 minutes.

## Prompt

```
Run the weekly operations review:
1. Check all contacts for stale accounts (no activity in 30+ days)
2. Check email/drafts/ for unsent emails and flag them
3. Look at the product catalog for items with no recent outreach
4. Write a summary to operations/yyyy-mm-dd-weekly-review.md with recommended actions
```

## What the agent produces

- `skills/weekly-review.md` — A skill defining how to run the weekly review
- `operations/weekly-review.md` — The first actual review, with real findings from the current data

## What the first review should contain

```markdown
# Weekly Operations Review — March 10, 2026

## Stale Accounts (no activity 30+ days)

- Lisa Park, Four Seasons Hualalai — last order Dec 2025 (~2.5 months) — $15,200 LTV
- Mike Thompson, Kohala Bistro — last order Dec 2025 (~3 months) — $8,200 LTV
- [etc.]

## Unsent Email Drafts

- 3 re-engagement emails in email/drafts/ awaiting review and send

## Products with No Recent Outreach

- Honaunau Single-Origin — new product, only shared with market visitors so far
- Peaberry Reserve — no wholesale outreach (retail-only, but could highlight to top accounts)

## Recommended Actions

1. Review and send the 3 re-engagement drafts this week
2. Follow up with James Whitfield (Kohala Suites) — sample deadline was Feb 15
3. Plan Honaunau launch announcement to full wholesale list
4. Consider allocating Peaberry samples for VIP wholesale accounts
```

## What to say

"The system now has a heartbeat. Every Monday, it reviews its own data — contacts going stale, emails sitting unsent, products not being pushed — and tells you what to do about it. It's not waiting for you to ask the right question. It's proactively surfacing what matters.

And next Monday, when it runs again, it'll know about the emails we sent, the new contacts we added, the orders that came in. The brain gets smarter every cycle."
