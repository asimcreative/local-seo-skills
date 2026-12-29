# Local SEO Skills: 17 agent skills for local businesses that want to be found on the map, trusted in reviews and chosen nearby

**Local SEO Skills is a free, open-source collection of 17 agent skills for business profiles, local citations, reviews, map rankings and pages for each service area. Each skill is a SKILL.md file that teaches an AI agent one local search job step by step, inside platform rules, and asks the owner before anything is published or sent. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/local-seo-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/local-seo-skills/actions/workflows/ci.yml) [![Skills: 17](https://img.shields.io/badge/skills-17-0c6b4e.svg)](#all-17-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/local-seo-skills/)**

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
| [business-move-or-rebrand](skills/business-move-or-rebrand/SKILL.md) | Plans a change of address, phone number or business name, or a closure, across the map profile, website, structured data, citations and customers, in an order that keeps reviews and rankings and avoids duplicate listings or a suspension. |
| [business-profile-audit](skills/business-profile-audit/SKILL.md) | Audits an existing business profile on the map field by field (categories, services, description, photos, attributes, hours, posts, questions and the website link), scores each gap by impact and writes a ranked fix list. |
| [business-profile-setup](skills/business-profile-setup/SKILL.md) | Creates or claims a business profile on a map and search platform, picks the right business type (storefront, service area or hybrid), chooses the primary category, enters a clean name, address and phone, and gets through verification without tripping suspension rules. |
| [local-business-schema](skills/local-business-schema/SKILL.md) | Writes and checks LocalBusiness structured data in JSON-LD for a business or each branch, with the most specific type, address, geo point, hours, phone, service area and profile links, matching what the page shows, and without self-serving review markup. |
| [local-citation-building](skills/local-citation-building/SKILL.md) | Plans and tracks new local citations (business listings on directories, trade sites and local organisations) by choosing the sources that customers really use in that country and trade, preparing one consistent listing kit, and submitting in a sensible order without paying for junk directories. |
| [local-competitor-analysis](skills/local-competitor-analysis/SKILL.md) | Compares a business with the listings that beat it in the map pack for its key phrases, side by side on category, distance, reviews, profile completeness, website page, citations and links, then separates what can be closed from what cannot, such as a rival being closer to the searcher. |
| [local-keyword-research](skills/local-keyword-research/SKILL.md) | Finds the phrases people use to search for a local service, including explicit town and district modifiers, "near me" searches and implied local intent, then groups them into a service by area matrix that decides the profile categories, the website pages and the rank tracking list. |
| [local-link-building](skills/local-link-building/SKILL.md) | Finds and earns links and mentions from real local sources such as suppliers, trade bodies, sponsorships, community events, local news and partner businesses, with outreach messages that respect consent, and steers away from paid link schemes. |
| [local-rank-tracking](skills/local-rank-tracking/SKILL.md) | Sets up honest map ranking measurement using a grid of points around the business, the right keywords, a fixed schedule and clear metrics such as average rank and share of points in the top three, then explains what the numbers can and cannot show. |
| [local-seo-report](skills/local-seo-report/SKILL.md) | Produces a monthly local search report an owner can read in five minutes, joining map profile performance (calls, direction requests, website clicks, search terms), website visits from the profile, rank grid results and reviews, with changes explained against a log of what was done. |
| [location-pages](skills/location-pages/SKILL.md) | Builds the website side of a multi-location business, with one strong page per real branch, a store locator that search engines can crawl, matching details between each page and its map profile, and a plan for opening, moving or closing branches. |
| [map-spam-reporting](skills/map-spam-reporting/SKILL.md) | Documents and reports map spam through the platform's official channels, including fake reviews on the user's own profile, competitor listings with keyword-stuffed names, fake addresses, lead-generation listings and unwanted public edits, with evidence that reviewers can act on. |
| [nap-consistency-audit](skills/nap-consistency-audit/SKILL.md) | Finds every place online that lists a business's name, address and phone (NAP), records each variation in a sheet, separates harmless format differences from real conflicts, and plans the corrections in the right order. |
| [profile-suspension-recovery](skills/profile-suspension-recovery/SKILL.md) | Works out why a business profile was suspended, disabled or hidden from the map, fixes the cause first, gathers the documents and photos reviewers ask for, and prepares a clear appeal through the platform's official process, without making a new duplicate listing. |
| [review-request-plan](skills/review-request-plan/SKILL.md) | Builds a steady, rule-abiding way to ask every real customer for a review, with the right moment, a short direct link, message templates for text, email, cards and in person, and a weekly count to watch, while avoiding review gating, rewards and fake reviews. |
| [review-response-writing](skills/review-response-writing/SKILL.md) | Drafts public owner replies to customer reviews (glowing, mixed, angry, unfair or about a private matter) that thank, fix what can be fixed, protect customer privacy and read well to future customers, plus a triage order and a reply log. |
| [service-area-pages](skills/service-area-pages/SKILL.md) | Plans and writes website pages for each town or district a business serves, choosing which areas deserve a page, giving each page facts, proof and details unique to that place, and avoiding thin copy-and-swap doorway pages that search engines treat as spam. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| My shop does not show up on the map when people search for my service nearby | [business-profile-audit](skills/business-profile-audit/SKILL.md) |
| A customer left an angry one-star review and I do not know how to reply | [review-response-writing](skills/review-response-writing/SKILL.md) |
| My Google Business Profile was suspended and the phone stopped ringing | [profile-suspension-recovery](skills/profile-suspension-recovery/SKILL.md) |
| I want to show up in the towns around me without making spammy city pages | [service-area-pages](skills/service-area-pages/SKILL.md) |
| I want to know where I really rank on the map, not just from my office | [local-rank-tracking](skills/local-rank-tracking/SKILL.md) |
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

Local SEO is the work of helping a business appear when people nearby search for what it offers, mainly in the map results and the local listings. It covers the business profile, consistent name, address and phone across the web, reviews, local links and website pages for each place the business serves.

### What decides who ranks in the map pack?

Search engines say local results mainly depend on relevance, distance and prominence. Relevance is how well the profile matches the search, distance is how far the business is from the searcher or the place named, and prominence is how well known the business is, shown by reviews, links and mentions.

### Can I use my home address for a service area business?

Usually you can verify a service area business at a home address, but if you do not serve customers there you should hide the address and list the areas you serve instead. Platform rules change, so check the current guidelines for your platform.

### Is it allowed to offer a discount for reviews?

Major review platforms forbid rewards for reviews, and in several countries consumer law treats rewarded or fake reviews as deceptive. Ask every customer the same way, without incentives, and check the current rule in your country.

### Should I make a page for every city I serve?

Only for areas where you can say something specific and useful, such as real jobs, reviews and local details. Pages that only swap the town name are treated as doorway pages and rarely rank, so smaller areas are better listed on one areas-served page.

### Does LocalBusiness schema improve map rankings?

Structured data states your business facts in a form search engines read reliably, but it is not a ranking shortcut and does not by itself put you in the map pack. Keep it accurate and matching the page, and avoid marking up reviews about your own business.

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
