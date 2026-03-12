# Beat 2: "Structure my products"

> **Presenter note:** Now the agent uses the structure it just created. It reads messy product notes and email threads and produces clean business data. ~3 minutes.

## Prompt

```
Now structure my products. Read raw/product-notes.txt and create a proper
product catalog. Clean up the pricing, organize by category, fill in any
gaps you can infer. Read raw/wholesale-email-thread.txt for wholesale terms.
```

## What the agent produces

- `knowledge/product-catalog.md` — Clean, structured product catalog with consistent formatting, all prices, SKUs, tasting notes, and availability
- `knowledge/wholesale-terms.md` — Wholesale pricing tiers, minimums, shipping, payment terms — extracted from a casual email conversation

## What to say

"Look at the difference. The product notes were a mess — inconsistent prices, missing SKUs, random notes about bag orders mixed in with product descriptions. Now it's a clean catalog. And the wholesale terms? Those were buried in a three-email thread between Kai and his sales guy. The agent extracted the actual business rules from a conversation.

This is knowledge extraction. The information was always there — it was just trapped in the wrong format."
