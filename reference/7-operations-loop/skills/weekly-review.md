# Skill: Weekly Review

Run a comprehensive weekly operations review every Monday.

## Process

1. **Scan all contacts** in `crm/contacts/` for stale accounts:
   - Wholesale: stale if no order in 30+ days
   - Retail: stale if no order in 60+ days
   - Leads: flag if no follow-up action recorded
2. **Check email/drafts/** for unsent emails — flag anything older than 7 days
3. **Review product catalog** for products with no recent outreach or marketing activity
4. **Check operations/** for overdue action items from previous reviews
5. **Write summary** to `operations/weekly-review.md` with:
   - Stale accounts table (sorted by LTV descending)
   - Unsent drafts
   - Overdue follow-ups
   - Products needing attention
   - Active leads requiring action
   - Recommended actions for the week (numbered, prioritized)
6. **Commit** with message: "Weekly review — [date]"

## Priority Framework

1. Revenue at risk (stale high-LTV accounts)
2. Overdue follow-ups (warm leads going cold)
3. Unsent communications (drafted but not delivered)
4. Growth opportunities (new products, untapped segments)
5. Operational maintenance (inventory, logistics, partnerships)
