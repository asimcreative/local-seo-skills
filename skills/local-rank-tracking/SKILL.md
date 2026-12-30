---
name: local-rank-tracking
description: Sets up honest map ranking measurement with a geo grid of points around the business, the right keywords, a fixed schedule and clear metrics such as average rank and share of grid points in the top three, includes a small script that lists grid coordinates, and explains what the numbers can and cannot show. Use when someone asks "where do I rank on Google Maps", "local rank tracking", "geo grid rank tracker", "map pack ranking report", "why do I rank in one street but not the next" or "my rank changes every time I search".
license: MIT
---

# Local Rank Tracking With a Google Maps Geo Grid

There is no single map ranking. The list a person sees depends heavily on where they stand when they search. A business can be first at its own door and absent two kilometres away. Searching once from the office and reporting "we are number one" misleads the owner. This skill measures rank across an area in a way that can be repeated and compared month to month.

## Why one search lies

Platforms say local results depend on relevance, distance and prominence. Distance is measured from the searcher, or from the place named in the search. So:

- Searching from the business itself shows the best case.
- Logged-in history, device and recent searches can change results a little.
- "plumber" and "plumber in Riverton" can give different lists, because the second names a place.
- Results also shift day to day as the platform tests and updates.

The fix is to search from many fixed points, on a fixed schedule, without personal history.

## Decide what to track

Ask the user for:

- The location to centre on (usually the business address or pin) and the area they really want customers from.
- Five to fifteen phrases customers use, from the [local keyword research](../local-keyword-research/SKILL.md) skill. Mix the main service, important secondary services, and one or two "near me" style phrases.
- The two to five competitors they care about. A grid tool can record their positions at the same points.

## Build the grid

A grid is a square of points at an even spacing. Pick spacing by how far customers travel:

| Business | Typical spacing | Grid |
|---|---|---|
| Dense city shop or cafe | 0.3 to 0.5 km | 7 x 7 |
| Town service business | 1 to 2 km | 7 x 7 or 9 x 9 |
| Rural or wide service area | 3 to 5 km | 9 x 9 |

These are starting points; adjust so the grid covers the area the user really serves. Keep the same centre and spacing every time, or results cannot be compared.

This small script lists grid point coordinates for any centre, spacing and size:

```js
// grid.mjs: node grid.mjs 51.5007 -0.1246 1 7   (lat lng spacingKm size)
// Prints row,col,lat,lng. Row 0 is the north edge, col 0 the west edge.
const [lat, lng, km, size] = process.argv.slice(2).map(Number);
if (![lat, lng, km, size].every(Number.isFinite) || km <= 0 || size < 1 || size % 2 === 0) {
  console.error('Usage: node grid.mjs lat lng spacingKm size (size must be odd, e.g. 7)');
  process.exit(1);
}
const half = (size - 1) / 2;
const kmPerDegLat = 111.13; // close enough at any latitude for a rank grid
const kmPerDegLng = 111.32 * Math.cos((lat * Math.PI) / 180);
for (let row = 0; row < size; row++) {
  for (let col = 0; col < size; col++) {
    const pLat = lat + ((half - row) * km) / kmPerDegLat;
    const pLng = lng + ((col - half) * km) / kmPerDegLng;
    console.log(`${row},${col},${pLat.toFixed(6)},${pLng.toFixed(6)}`);
  }
}
```

## Collect the ranks

- Rank tracking tools that support grids do this at scale; the agent can compare their features and prices for the user, who picks one.
- Manual checks are possible for a few points: set the device location to each point, use a private window, and record the position in the map list. This is slow but fine for a spot check.
- Do not run automated scraping of search results against the platform's terms. Use a tool that has its own access method, or check by hand.
- Run at the same time of day and the same day of the week each time. Monthly is enough for most small businesses; weekly during a big change.

## The metrics to report

- **Average rank across the grid**, counting "not found in the top 20" as 21, so missing points make the average worse instead of vanishing from it. Say which cap the tool uses, since tools differ.
- **Share of points in the top 3.** This is close to "how much of the area sees us in the map pack".
- **Share of points found at all.**
- **A heat map** of the grid, green to red, so the owner sees where they are strong.
- The same metrics for each tracked competitor.

Example with hypothetical numbers: a 7 x 7 grid has 49 points. The business is in the top 3 at 12 of them and found at 40. Top 3 share = 12 / 49 = 24%. Found share = 40 / 49 = 82%. Report it like that, not as "we rank number one".

## Read the results carefully

- A strong centre that fades outward is normal. It is distance at work.
- Weakness on one side of the grid often lines up with a competitor sitting there, a river or motorway, or a town boundary.
- A drop everywhere at once points to the profile itself: a category change, a suspension, a name edit, a lost review batch, or a platform update. Check the [audit](../business-profile-audit/SKILL.md) change log for that date.
- Do not promise to rank first across the whole grid. For a single location in a competitive area, that is rarely possible. Agree on a realistic goal, such as more top 3 points in the area the business wants to grow.

## Before spending

Grid tools price in different ways: per scan, per keyword, per grid point or by monthly plan. Read the current price page, estimate the monthly use (phrases times grid points times runs per month; 10 phrases on a 7 x 7 grid run weekly is 10 x 49 x 4 = 1,960 point checks) and show the cost to the user. Sign up or pay for nothing without their OK.
