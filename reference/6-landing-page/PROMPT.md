# Beat 6: "Build me a landing page"

> **Presenter note:** THE WOW MOMENT. The agent reads brand, products, story, testimonials — everything it's built so far — and produces a real, beautiful landing page. ~3 minutes.

## Prompt

```
Create a single-page landing page for Kona Wave Coffee as an HTML file.
Use our brand colors, typography, and voice. Include our product catalog,
the origin story, customer testimonials from the feedback file, and a
wholesale inquiry CTA. Use our logo from assets/. Make it beautiful.
Save to marketing/site/index.html
```

## What the agent produces

- `marketing/site/index.html` — A complete, responsive, production-quality landing page
- Uses the exact hex codes from `brand/colors.md`
- Written in the voice from `brand/voice.md`
- Origin story from `brand/story.md`
- Products from `knowledge/product-catalog.md`
- Real testimonials from `raw/customer-feedback.txt`
- Wholesale CTA with the terms from `knowledge/wholesale-terms.md`
- Embedded logo from `assets/logo.svg`

## What to show

```bash
open marketing/site/index.html   # open in browser — let the audience see it
```

## What to say

"One prompt. The agent read the brand colors we derived from 'vibes about volcanic earth.' It read the voice guide we extracted from scattered notes. It pulled products from the catalog we built from a messy Google Doc. It grabbed real customer testimonials. And it produced this.

This didn't exist twenty minutes ago. Neither did the brand guide. Neither did the product catalog. Neither did any of the structure underneath it. The landing page is impressive, but the real magic is everything beneath it — the structured knowledge that made it possible.

That's the difference between asking an AI to 'make me a website' and having an AI that *knows your business*."
