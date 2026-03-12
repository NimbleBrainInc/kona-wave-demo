# Beat 7d: "Social posts"

> **Presenter note:** The agent synthesizes brand, products, and voice into visual social content. This is the "content engine" moment — show that structured business data means you never stare at a blank Instagram screen again. ~3 minutes.

## Setup

Photos are already in the junk drawer at `raw/images/` — three Unsplash coffee photos with messy filenames. Part of the story: the agent finds them, uses them in polished branded output.

```
raw/images/clay-banks-_wkd7XBRfU4-unsplash.jpg    # Steaming cup on a lanai, golden light
raw/images/nathan-dumlao-6VhPY27jdps-unsplash.jpg  # Three lattes from above, latte art
raw/images/nathan-dumlao-zUNs99PGDg0-unsplash.jpg  # Latte art cups with plants
```

## Prompt

```
I need social media content for this week. Create 3 posts for Instagram —
one about our new Honaunau coffee, one featuring a customer testimonial,
and one about our story.

Build them as visual post cards I can open in a browser — use our brand colors,
logo, and the photos in raw/images/. Write the captions too.
```

## What the agent produces

- `marketing/social/content-calendar.md` — Week's plan with post timing, platform, and caption
- `marketing/social/posts/honaunau-launch.html` — Visual card: coffee photo + "NEW" badge + tasting notes overlay
- `marketing/social/posts/customer-love.html` — Visual card: testimonial quote + customer name + latte art background
- `marketing/social/posts/our-story.html` — Visual card: steaming cup photo + origin story timeline + tagline

Each HTML file is a self-contained 1080x1080px social media card styled with brand colors (#3C2415 Volcanic Earth, #B5451B Kona Red, #2B5F83 Ocean Blue, #C4956A warm accent), the logo SVG, and photos from the junk drawer. The agent maps the messy Unsplash filenames to the right posts.

## What to show

```bash
open marketing/social/posts/honaunau-launch.html
```

Open each card in the browser. They should look like polished Instagram posts — not web pages.

## What a content calendar entry should feel like

```markdown
### Tuesday — New Drop: Honaunau Single-Origin

**Platform:** Instagram (feed + story)
**Visual:** honaunau-launch.html
**Caption:**

Something special from a new corner of our farm. 🌺

Our first harvest from the Honaunau plot just dropped — lower elevation,
closer to the ocean, completely different character. Think tropical fruit,
honey sweetness, and jasmine on the finish. Lani did the first cupping
and we both just stood there.

200 lbs from the first harvest. Light roast only — anything darker
would hide what makes this coffee extraordinary.

Link in bio to grab a bag before it's gone.

#KonaWaveCoffee #KonaCoffee #SingleOrigin #Honaunau #BigIsland
#FarmToCup #HawaiiCoffee #SmallBatchCoffee #NewRelease
```

## What to say

"Look at what just happened. Those photos were sitting in the junk drawer with gibberish filenames. The agent found them, figured out which photo fits which post, and composed branded social cards — with our colors, our logo, our product details, a real customer quote. These are ready to screenshot and post.

This is the content engine. One prompt, three posts, complete with visuals and captions. The business owner's least favorite task just became the easiest one."
