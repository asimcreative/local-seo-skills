# Local SEO Skills: 17 agent skills for local SEO: setting up a Google Business Profile, ranking in the map pack, getting reviews and writing city pages

**Local SEO Skills is a free, open-source collection of 17 agent skills for local SEO: setting up and optimizing a Google Business Profile, ranking in the Google Maps local pack, building citations, getting more reviews and replying to them, and writing location and service area pages. Each skill is a SKILL.md file that teaches an AI agent one local search job step by step, inside platform rules, and asks the owner before anything is published or sent. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/local-seo-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/local-seo-skills/actions/workflows/ci.yml) [![Skills: 17](https://img.shields.io/badge/skills-17-0c6b4e.svg)](#all-17-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/local-seo-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/local-seo-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/local-seo-skills --skill business-profile-audit
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/local-seo-skills
/plugin install local-seo-skills@local-seo-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 17 skills

| Skill | What it does |
| --- | --- |
| [business-move-or-rebrand](skills/business-move-or-rebrand/SKILL.md) | Plans a change of address, phone number or business name, a sale or a closure across the Google Business Profile and other map listings, the website, schema, citations and customers, in an order that keeps reviews and rankings and avoids duplicate listings or a suspension. |
| [business-profile-audit](skills/business-profile-audit/SKILL.md) | Audits an existing Google Business Profile or other map listing field by field (primary and secondary categories, name, services, description, photos, attributes, hours, posts and the website link), rates each gap by impact and effort and writes a ranked fix list for the owner to approve. |
| [business-profile-setup](skills/business-profile-setup/SKILL.md) | Creates or claims a business profile on Google Maps or another map platform, picks the right business type (storefront, service area or hybrid), chooses the primary category, enters a clean name, address and phone, and prepares for verification, including video verification, without breaking the platform rules. |
| [local-business-schema](skills/local-business-schema/SKILL.md) | Writes and checks LocalBusiness structured data in JSON-LD for a business or each branch, with the most specific schema.org type, address, geo coordinates, opening hours, phone, service area and sameAs profile links, all matching what the page shows, and without self-serving review stars. |
| [local-citation-building](skills/local-citation-building/SKILL.md) | Plans and tracks new local citations (business listings on directories, review sites, trade bodies and local organisations) by choosing the sources customers really use in that country and trade, preparing one consistent listing kit, and submitting in a sensible order without paying for junk directories. |
| [local-competitor-analysis](skills/local-competitor-analysis/SKILL.md) | Compares a business with the listings that beat it in the Google map pack for its key phrases, side by side on category, distance, reviews, profile completeness, website page, citations and links, then separates the gaps that can be closed from those that cannot, such as a rival being closer to the searcher. |
| [local-keyword-research](skills/local-keyword-research/SKILL.md) | Finds the phrases people use to search for a local service, including town and district names, "near me" searches and implied local intent, then groups them into a service by area matrix that decides the profile categories, the website pages and the rank tracking list. |
| [local-link-building](skills/local-link-building/SKILL.md) | Finds and earns backlinks and mentions from real local sources such as suppliers, trade bodies, sponsorships, community events, local news and partner businesses, with short outreach emails that respect consent and anti-spam law, and steers away from paid link schemes. |
| [local-rank-tracking](skills/local-rank-tracking/SKILL.md) | Sets up honest map ranking measurement with a geo grid of points around the business, the right keywords, a fixed schedule and clear metrics such as average rank and share of grid points in the top three, includes a small script that lists grid coordinates, and explains what the numbers can and cannot show. |
| [local-seo-report](skills/local-seo-report/SKILL.md) | Produces a one-page monthly local SEO report an owner can read in five minutes, joining Google Business Profile performance (calls, direction requests, website clicks, search terms), website visits from the profile, rank grid results and reviews, with every change checked against a log of the work done. |
| [location-pages](skills/location-pages/SKILL.md) | Builds the website side of a multi-location business, with one strong page per real branch, a store locator that search engines can crawl, details that match each branch page and its map profile, and a plan for opening, moving or closing branches. |
| [map-spam-reporting](skills/map-spam-reporting/SKILL.md) | Documents and reports map spam through the platform's official channels, including fake reviews on the user's own profile, competitor listings with keyword-stuffed names, fake addresses, lead-generation listings and unwanted public edits, with evidence reviewers can act on and no false reports. |
| [nap-consistency-audit](skills/nap-consistency-audit/SKILL.md) | Finds every place online that lists a business's name, address and phone (NAP), records each variation in an audit sheet, separates harmless format differences from real conflicts such as old phone numbers and duplicate listings, and plans the corrections in the right order. |
| [profile-suspension-recovery](skills/profile-suspension-recovery/SKILL.md) | Works out why a business profile was suspended, disabled or hidden from the map, fixes the cause first, gathers the documents and photos reviewers ask for, and prepares one clear appeal through the platform's official process, without making a new duplicate listing. |
| [review-request-plan](skills/review-request-plan/SKILL.md) | Builds a steady, rule-abiding way to ask every real customer for a review, with the right moment, a direct review link and QR code, message templates for text, email, cards and in person, and a weekly count to watch, while avoiding review gating, rewards for reviews and fake reviews. |
| [review-response-writing](skills/review-response-writing/SKILL.md) | Drafts public owner replies to customer reviews (glowing, mixed, angry, unfair, possibly fake or about a private matter) that thank, fix what can be fixed, protect customer privacy and read well to future customers, plus a triage order and a reply log. |
| [service-area-pages](skills/service-area-pages/SKILL.md) | Plans and writes website pages for each town or district a service area business covers, choosing which areas deserve a page, giving each page facts, proof and details unique to that place, and avoiding thin copy-and-swap doorway pages that search engines treat as spam. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| My business does not show up on Google Maps when people nearby search for what I do | [business-profile-audit](skills/business-profile-audit/SKILL.md) |
| Our competitor has hundreds of Google reviews and we have twelve | [review-request-plan](skills/review-request-plan/SKILL.md) |
| A customer left an angry one-star review and I do not know how to reply | [review-response-writing](skills/review-response-writing/SKILL.md) |
| My Google Business Profile was suspended and the phone stopped ringing | [profile-suspension-recovery](skills/profile-suspension-recovery/SKILL.md) |
| I want to show up in the towns around me without making spammy city pages | [service-area-pages](skills/service-area-pages/SKILL.md) |
| We are moving to a new address and I do not want to lose our reviews | [business-move-or-rebrand](skills/business-move-or-rebrand/SKILL.md) |

## Who it is for

For owners of shops, clinics, restaurants and trade businesses, and for the freelancers and agencies who look after their local search. You get clear steps for setting up and auditing a business profile, keeping name, address and phone consistent, building citations and local links, asking for and replying to reviews, reporting map spam, recovering a suspended listing, writing area and branch pages, adding local business schema, tracking map rankings on a grid and reporting results honestly.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the business-profile-audit skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### What is local SEO?

Local SEO is the work of helping a business appear when people nearby search for what it offers, mainly in the map results and the local pack. It covers the business profile, consistent name, address and phone across the web, reviews, local links and website pages for each place the business serves.

### How do I get my business to show up on Google Maps?

Create or claim a Google Business Profile, verify it, choose the most specific primary category, and fill in real hours, services and photos. After that, consistent listings, steady reviews and a matching page on your website help, but people far from your location will still see closer businesses first.

### What decides who ranks in the Google map pack?

Google says local results mainly depend on relevance, distance and prominence. Relevance is how well the profile matches the search, distance is how far the business is from the searcher or the place named, and prominence is how well known the business is, shown by reviews, links and mentions.

### How do I get more Google reviews?

Ask every customer, at the moment the job is done, with a direct review link sent to their own phone or email. Do not offer discounts or gifts for reviews or ask only happy customers: platforms forbid it, and in several countries consumer law treats rewarded or fake reviews as deceptive.

### Can I use my home address for a Google Business Profile?

A service area business can usually verify at a home address, but if customers are not served there the address should be hidden and the areas served listed instead. Platform rules change, so check the current guidelines before you set it up.

### Why was my Google Business Profile suspended?

Common causes are keywords added to the business name, an address that is a virtual office or mailbox, a hidden-address rule broken, or many edits at once. Fix the cause first, gather proof that the business is real, and submit one appeal through the official form instead of creating a new listing.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/local-seo-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
