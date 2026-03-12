# Beat 5: "Write my re-engagement emails"

> **Presenter note:** The agent now produces real output — emails that use brand voice, contact history, and product knowledge. ~3 minutes.

## Prompt

```
Draft re-engagement emails for the top 3 stale wholesale accounts.
Lead with the Honaunau Single-Origin. Use our brand voice.
```

## What the agent produces

- 3 personalized email drafts in `email/drafts/`
- Each email references the specific contact's history, their business, and the Honaunau launch
- Written in brand voice (warm, neighbor-like, not salesy)
- Includes offer of free samples

## What to show

```bash
cat email/drafts/mike-thompson-kohala-bistro.md
```

## What a draft should feel like

```
Subject: Something new from the farm — thought of you, Mike

Hey Mike,

It's been a minute — hope things are going well at Kohala Bistro.
We've been busy up on the farm. Actually, that's why I'm writing.

We just harvested our first crop from a new plot down in Honaunau,
and honestly, it's unlike anything we've produced. Tropical fruit,
honey sweetness, jasmine florals — Lani did the first cupping and
literally gasped. We're calling it the Honaunau Single-Origin.

I remember you guys were running our Classic as your house coffee
and your customers loved it. I think this new one would be incredible
as a featured special — the story alone (new plot, first harvest,
limited supply) is the kind of thing your diners would eat up.

I'd love to send you a sample. No strings — just want you to try it.

How's next week look?

Kai
Kona Wave Coffee
```

## What to say

"Look at that email. It's not a template with [FIRST_NAME] filled in. The agent read Mike's contact file, saw that Kohala Bistro was running the Classic as house coffee, saw the $8,200 lifetime value, saw the gap since June, and wrote a personal email that leads with genuine news. It used the brand voice — sounds like Kai, not a marketing automation tool.

Three emails, three different businesses, each one personalized to the relationship. This is output from structure."
