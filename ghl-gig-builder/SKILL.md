---
name: "ghl-gig-builder"
description: "Write weekly gigs (Fiverr, LinkedIn Services, Facebook posts) for GoHighLevel, CRM and automation services, with title, description, 3 packages, pricing, FAQ, tags. Use on Mondays or when asked for a gig."
---

# GHL gig builder

Write 2 to 3 gigs a week for YOUR_NAME. Uses the limits and checks from waseemnasir2k26/fiverr-gig-optimizer (MIT): install it yourself from https://github.com/waseemnasir2k26/fiverr-gig-optimizer. A worked example that scores 95/100 is in example-gig.md next to this file.

## Fill these in first

- YOUR_NAME, YOUR_RESULT (one real result with its timeframe), YOUR_PORTFOLIO_URL, YOUR_GITHUB_URL.
- YOUR_GIGS_FOLDER: where finished gigs are saved, so the skill can avoid repeats.
- YOUR_MIN_RATE: the net hourly rate you won't go under.

## Pick the gig

Choose a narrow service a buyer searches for, not "I do everything". Good ones: GHL sub-account setup, GHL workflow automation, A2P 10DLC registration help, GHL calendar and appointment reminders, GHL funnel or website, CRM migration to GHL, Make/Zapier/n8n automation, AI voice or chat agent in GHL. Don't repeat a gig written in the last 4 weeks (check YOUR_GIGS_FOLDER).

## Fiverr limits (re-check fiverr.com help if unsure)

- Title starts "I will", max 80 characters, keep the key phrase in the first 50.
- Up to 5 search tags, each max 20 characters. Tags should echo words in the title or description.
- Description max 1,200 characters: the buyer's problem, what they get (bullets), process, why you (one matching result), call to action.
- 3 packages (Basic, Standard, Premium). A rough ladder is Standard about 2.5x Basic and Premium about 5x. Fiverr keeps 20%, so price so the net stays at or above YOUR_MIN_RATE of real work.
- At least 3 FAQs and at least 1 buyer requirement, phrased as "Please provide ..." (GHL collaborator access via Fiverr, sales steps, brand assets).
- Gallery image 1280 x 769; a short gig video helps.
- Never put email, phone, WhatsApp, links or "contact me outside Fiverr" in a gig or Fiverr message; Fiverr flags these.

## Output for each gig

1. Fiverr: title, category, 5 tags, description, 3 packages (name, what's included, delivery days, revisions, price), FAQ (3 to 5), requirements, gallery image idea.
2. LinkedIn Services: service title, a 2 to 3 sentence description, and a short post announcing it (links allowed: YOUR_PORTFOLIO_URL, YOUR_GITHUB_URL).
3. Facebook group post: friendly 60 to 100 words, one result, ends with "comment or DM me". You post it.

Use YOUR_RESULT with its timeframe. Never invent a number.

## Check it

If Python is available, save the Fiverr gig as markdown (same layout as example-gig.md) and run:

```
pip install git+https://github.com/waseemnasir2k26/fiverr-gig-optimizer
fiverr-gig audit gig.md
fiverr-gig lint --text "<any buyer message>"
fiverr-gig price --net 200 --hours 4
```

Fix anything under 85/100. Save the gigs to YOUR_GIGS_FOLDER/YYYY-MM-DD/ and hand them to YOUR_NAME to publish.
