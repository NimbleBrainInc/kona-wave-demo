# Business as Code — Prompt Cheat Sheet

Print this out. One page, all beats, in order.

---

## Beat 0: The Junk Drawer

_No prompt — just show the audience the mess._

Open `kona-wave-coffee/` and run `ls raw/`. Talk through what's here: notes, a CSV, email threads, a napkin scribble, some photos. This is every small business.

---

## Beat 1: Structure (~2 min)

NOTE: RUN THIS FIRST, THEN SHOW THE FILES

```
Look at everything in raw/. This is my coffee business — Kona Wave Coffee.
I need you to understand my business from these files and set up an organized
structure for it. Create a file that acts as the AI instruction manual,
create the folder structure, and organize my brand identity from my notes.

Only focus on the brand identity for now — we'll structure
products, contacts, and everything else in later steps. Don't touch those yet.

Be fast — create the files, skip explanations.
```

---

## Beat 2: Products (~3 min)

```
Now structure my products. Read raw/product-notes.txt and create a proper
product catalog. Clean up the pricing, organize by category, fill in any
gaps you can infer. Read raw/wholesale-email-thread.txt for wholesale terms.

Be fast — create the files, skip explanations.
```

---

## Beat 3: Contacts (~3 min)

```
Organize my contacts. Parse raw/contacts-export.csv into individual files
in crm/contacts/. Use the format from CLAUDE.md. Also check
raw/farmers-market-napkin.txt — there's a lead in there too.

Be fast — create the files, skip explanations.
```

---

## Beat 4: Insights (~3 min)

```
Which wholesale accounts are stale? Cross-reference with our product catalog —
we just launched the Honaunau Single-Origin. Who should I reach out to first?

Be fast — create the files, skip explanations.
```

---

## Beat 5: Emails (~3 min)

```
Draft re-engagement emails for the top 3 stale wholesale accounts.
Lead with the Honaunau Single-Origin. Use our brand voice.
```

---

## Beat 6: Landing Page (~3 min)

```
Create a single-page landing page for Kona Wave Coffee as an HTML file.
Use our brand colors, typography, and voice. Include our product catalog,
the origin story, customer testimonials from the feedback file, and a
wholesale inquiry CTA. Use our logo from assets/. Make it beautiful.
Save to marketing/site/index.html
```

_Open `marketing/site/index.html` in a browser — this is the crowd-pleaser._

---

## Beat 7: Operations Loop (~3 min)

```
Run the weekly operations review:
1. Check all contacts for stale accounts (no activity in 30+ days)
2. Check email/drafts/ for unsent emails and flag them
3. Look at the product catalog for items with no recent outreach
4. Write a summary to operations/yyyy-mm-dd-weekly-review.md with recommended actions
```

---

## Beat 7b: Tagline Change (~2 min)

```
Actually, Lani and I decided — our tagline is "Farm to cup, no shortcuts."
Update it everywhere.
```

---

## Beat 7c: Price Bump (~2 min)

```
We're raising prices on the Classic and Dark Roast from $34 to $38.
Update the catalog, wholesale terms, landing page, and gift set pricing.
```

---

## Beat 7d: Social Posts (~3 min)

```
I need social media content for this week. Create 3 posts for Instagram —
one about our new Honaunau coffee, one featuring a customer testimonial,
and one about our story.

Build them as visual post cards I can open in a browser — use our brand colors,
logo, and the photos in raw/images/. Write the captions too.
```

_Open the HTML cards in a browser._

---

## Beat 8: Experiment (~2 min)

```
I'm thinking about launching a subscription coffee box — a curated monthly
box with a different single-origin each month. Let's explore this without
committing to it. Create a branch and build out what this would look like —
campaign plan, landing page, and outreach emails to our top retail subscribers.
```

---

**Total estimated time:** ~27 minutes (leave buffer for agent permission prompts and audience reactions)

**Reset between runs:**

```bash
cd kona-wave-coffee
git checkout -- .
git clean -fd
```
