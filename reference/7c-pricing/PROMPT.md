# Beat 7c: "Price bump"

> **Presenter note:** The most relatable moment for any business owner. Change a price, watch it cascade. ~2 minutes.

## Prompt

```
We're raising prices on the Classic and Dark Roast from $34 to $38.
Update the catalog, wholesale terms, landing page, and gift set pricing.
```

## What the agent should update

- `products/catalog.md` — Classic and Dark Roast 12oz prices ($34 → $38), 5lb prices ($120 → $134), gift set prices if affected
- `products/wholesale-terms.md` — recalculate all wholesale prices based on new retail (5lb, 10lb, 25lb tiers + auto-ship examples)
- `marketing/site/index.html` — product card prices for Classic and Dark Roast
- `CLAUDE.md` — if product prices are referenced inline

## What the math should look like

New retail per-lb: $38 ÷ 0.75 = $50.67/lb

| Size | Discount | New wholesale price |
|------|----------|-------------------|
| 5lb | 20% off | $107.20 |
| 10lb | 25% off | $190.00 |
| 25lb | 30% off | $355.00 |

Auto-ship 25lb: $355 - 5% = $337.25

## What to say

"Every small business owner knows this pain. You raise a price by four dollars and suddenly you're updating the website, recalculating the wholesale sheet, fixing the gift set math, emailing your sales guy. It takes an afternoon.

The agent did it in seconds — and it didn't just find-and-replace '$34' with '$38'. It recalculated the wholesale tiers, updated the landing page, adjusted the gift sets. Because the data is structured, the math is right."
