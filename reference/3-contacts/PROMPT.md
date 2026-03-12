# Beat 3: "Organize my contacts"

> **Presenter note:** This is the high-volume transformation. 48 messy CSV rows become structured contact files. Plus a napkin becomes a real lead. ~3 minutes.

## Prompt

```
Organize my contacts. Parse raw/contacts-export.csv into individual files
in crm/contacts/. Use the format from CLAUDE.md. Also check
raw/farmers-market-napkin.txt — there's a lead in there too.
```

## What the agent produces

- 48+ individual contact files in `crm/contacts/` — each with clean YAML frontmatter (name, company, type, email, phone, status, last_order, lifetime_value, tags) and a notes section
- The farmers market napkin converted into a proper lead contact file (`james-whitfield.md`)
- Internal/joke entries filtered out

## What to show

```bash
ls crm/contacts/ | head -20        # look at all those files
cat crm/contacts/mike-thompson.md  # show a clean wholesale contact
cat crm/contacts/james-whitfield.md # "remember the napkin? now it's a real lead"
git log --oneline                   # show the growing commit history
```

## What to say

"Forty-eight contacts from a messy CSV, each one now a structured file with clean metadata. And remember the napkin from the farmers market? That warm lead — James Whitfield at Kohala Suites, 340 rooms, wants to go fully local — that's now a real contact in the system. It's not sitting in someone's pocket anymore.

This is the moment the business went from 'we should follow up on that' to 'the system knows about it.'"
