# GHL Freelance Agent Skills

Three free Claude skills for GoHighLevel, CRM and automation freelancers.

| Skill | What it does |
| --- | --- |
| [ghl-lead-hunt](ghl-lead-hunt/SKILL.md) | Finds GHL, CRM and automation leads on job boards, Reddit, LinkedIn and Upwork, scores each one 0 to 10, skips the red flags and logs the good ones in your tracker. |
| [ghl-proposal-writer](ghl-proposal-writer/SKILL.md) | Writes short Upwork proposals, cold emails and DMs that open with the client's problem, add one expert detail, one real result and one easy question. Runs a deny list before it hands the draft back. |
| [ghl-gig-builder](ghl-gig-builder/SKILL.md) | Builds Fiverr gigs (title, 5 tags, description, 3 packages, FAQ, requirements) inside Fiverr's limits, plus a LinkedIn Services version and a Facebook group post. |

I built these for my own GHL freelance work and cleaned them up so anyone can use them.

## How to install

1. Download this repo (Code > Download ZIP) or clone it.
2. Open each `SKILL.md` and fill in the placeholders: `YOUR_NAME`, `YOUR_EMAIL`, `YOUR_TRACKER`, `YOUR_RESULT`, `YOUR_PORTFOLIO_URL` and the others listed under "Fill these in first". Use only real numbers.
3. In Claude, go to Settings > Capabilities > Skills and upload each skill folder (zip the folder if asked). In Claude Code, copy the folders into `~/.claude/skills/`.
4. Ask Claude things like "run the daily lead hunt", "write a proposal for this Upwork post" or "build a Fiverr gig for A2P 10DLC setup".

The skills only draft. You review and send every proposal, email, DM and gig yourself.

## Sample result

[ghl-gig-builder/example-gig.md](ghl-gig-builder/example-gig.md) is a Fiverr gig the gig builder wrote for "GoHighLevel appointment reminders that cut no shows". Checked with fiverr-gig-optimizer:

```
SCORE: 95/100  grade A
  title         18/20
  tags          15/15
  description   15/15
  packages      20/20
  faq           10/10
  requirements  10/10
  images         7/10
```

The result line in that gig is my own: one campaign got **1.71K+ opt-ins, 73 confirmed appointments and a 70%+ confirmation rate in one week**. Swap in your own result.

## Credits

These skills are my own adaptations. They borrow ideas, structure and rules from these MIT-licensed projects. No code or files from them are copied here, so go to the source for the full versions:

- [fahadqaseem/upwork-proposal-writing-skill](https://github.com/fahadqaseem/upwork-proposal-writing-skill): 5-move proposal structure and annotated winning proposals.
- [dimap-stack/upwork-claude-skills](https://github.com/dimap-stack/upwork-claude-skills) (GigRadar): proposal drafter, Upwork account safety and chat scripts.
- [felixleezd/cold-message-writer](https://github.com/felixleezd/cold-message-writer): cold DM and email tactics and follow-up templates.
- [yashasvishailly/job-search-writing-rules](https://github.com/yashasvishailly/job-search-writing-rules): deny list for job messages.
- [growthenginenowoslawski/coldoutboundskills](https://github.com/growthenginenowoslawski/coldoutboundskills): spam-word checks and job-posting hooks for cold email.
- [waseemnasir2k26/fiverr-gig-optimizer](https://github.com/waseemnasir2k26/fiverr-gig-optimizer): Fiverr limits, gig audit and the scoring used above.
- [yiming-AI-lab/upwork-proposal-workflow](https://github.com/yiming-AI-lab/upwork-proposal-workflow): lead screening ideas.
- [speedyapply/JobSpy](https://github.com/speedyapply/JobSpy): optional job-board scraper mentioned in the lead hunt.

## More from me

- [personal-brand-engine-skills](https://github.com/roohkazmi50/personal-brand-engine-skills): 6 Claude skills that turn your real work into posts, video scripts, carousels and a consistent LinkedIn, portfolio and resume.

## About me

I'm Syed Hussain Raza Kazmi (Rooh). I build GoHighLevel systems that turn leads into booked, confirmed appointments.

- Portfolio: [rooh.executions.io](https://rooh.executions.io)
- GitHub: [github.com/roohkazmi50](https://github.com/roohkazmi50)
- LinkedIn: [syed-hussain-raza-kazmi](https://www.linkedin.com/in/syed-hussain-raza-kazmi)

## License

MIT. See [LICENSE](LICENSE).
