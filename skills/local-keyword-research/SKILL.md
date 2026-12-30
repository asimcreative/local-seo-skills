---
name: local-keyword-research
description: Finds the phrases people use to search for a local service, including town and district names, "near me" searches and implied local intent, then groups them into a service by area matrix that decides the profile categories, the website pages and the rank tracking list. Use when someone asks for "local keyword research", "what do people search for my service in my city", "near me keywords", "keywords for my plumbing business", "local SEO keywords" or "which towns should I target".
license: MIT
---

# Local Keyword Research for "Near Me" and City Searches

Local search phrases are short and few, and small-area volume numbers from keyword tools are rough at best. The goal is not a list of hundreds of phrases. It is to learn the handful of ways customers name the service, which places they attach to it, and what each phrase expects to see. That shapes the profile categories, the services list, the pages and the rank tracking.

## Start with the business, not a tool

Ask the user:

- What do customers say on the phone when they first call? Their exact words matter more than trade terms. A customer says "boiler not working"; an engineer says "heating fault".
- Which three services make most of the money, and which ones they want more of?
- Which towns, districts or postcodes they serve, and where most jobs come from now.
- Are there urgent versions of the service (emergency, same day, open now)?
- What local words or other languages do customers use? In many places customers search in more than one language or mix them.

## Gather candidate phrases

1. **Seed list.** For each service: the customer phrase, the trade phrase, common misspellings, singular and plural, and the problem phrasing ("leaking roof", not only "roofer").
2. **Search suggestions.** Type each seed into the search box and the map search box with and without a town name, and note the suggestions.
3. **The results themselves.** Look at "people also ask", related searches, and the categories the top map listings use.
4. **Owned data.** If the business has a map profile, its performance report lists the search terms that showed it. The website's search console shows queries with impressions. These are real phrases from the area.
5. **Keyword tools.** Use them for relative size, not exact counts. For a small town, a tool's zero often means "too small to measure", not "nobody searches".

## Three kinds of local intent

| Kind | Example | What it needs |
|---|---|---|
| Explicit place | "dentist oakfield" | A page or profile tied to that place |
| Near me or open now | "dentist near me", "dentist open now" | Proximity, correct hours; the profile does most of the work |
| Implied | "emergency dentist" typed in Oakfield | The search engine adds location itself; same as near me |

Phrases with "near me" rarely need the words "near me" on the page. They are answered by the searcher's location, the profile's category and hours, and the business's prominence. Stuffing "near me" into titles is a common waste.

## Build the matrix

Group phrases by service (rows) and place (columns). Each cell gets a decision.

```text
|                       | Riverton (base)        | Oakfield             | Hillside        |
|-----------------------|------------------------|----------------------|-----------------|
| Boiler repair         | Service page + profile | Area page            | Areas list only |
| Boiler installation   | Service page           | Mention on area page | -               |
| Emergency plumber     | Profile hours + page   | Area page            | -               |
| Blocked drain         | Service page           | -                    | -               |
```

From the matrix:

- **Rows** become services on the profile and service pages on the site.
- **The primary service** confirms the primary category.
- **Cells marked "Area page"** feed the [service area pages](../service-area-pages/SKILL.md) skill.
- **One or two phrases per row** go into the [rank tracking](../local-rank-tracking/SKILL.md) list.

## Check intent before you commit

For each important phrase, look at the results from inside the area (device location set there):

- Is there a map pack? If not, the searcher may want information, not a business.
- Are the results directories and comparison sites? Then a listing on those sites may matter as much as the business's own page.
- Are the map results all a different kind of business? Then the phrase means something else locally.

## Traps

- Chasing a big city's phrases when the business is outside it. Distance usually decides those, and a page will not overcome it.
- Treating tool volume for a small town as precise. Write "low", "medium", "high" instead of exact numbers in the report, and say where the numbers came from.
- Ignoring the second language or local slang customers really use.
- Making one page per phrase variant. "Boiler repair" and "boiler repairs" belong on one page.

## Deliver

Return the matrix, the top phrases per service with their source (calls, profile report, search console, tool), the intent notes, and the short list for rank tracking. Ask the user to confirm the services and areas before any pages are written.
