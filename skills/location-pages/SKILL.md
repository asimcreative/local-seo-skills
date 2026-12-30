---
name: location-pages
description: Builds the website side of a multi-location business, with one strong page per real branch, a store locator that search engines can crawl, details that match each branch page and its map profile, and a plan for opening, moving or closing branches. Use when someone asks for "location pages", "store locator SEO", "pages for each branch", "multi-location SEO", "local landing pages for each store" or "which page should each Google profile link to".
license: MIT
---

# Location Pages and Store Locator SEO for Multi-Location Businesses

A business with several branches needs one page for each real place customers visit, and each map profile should link to its own page. When every profile links to the home page, the search engine has weaker signals for each branch, and customers land somewhere generic. This skill sets up the location pages, the locator that holds them, and the habits that keep them correct as branches change.

## Inventory the branches

Build one master table before any page work. It becomes the single source for pages, profiles and citations.

```text
| ID  | Branch name         | Address                 | Phone        | Hours           | Manager | Profile URL | Page URL                 | Status |
|-----|---------------------|-------------------------|--------------|-----------------|---------|-------------|--------------------------|--------|
| 001 | Riverton High St    | 22 High St, Riverton    | 01234 111111 | Mon-Sat 9-18    | A. Khan | ...         | /locations/riverton/     | open   |
| 002 | Oakfield Retail Pk  | Unit 3, Oakfield RP     | 01234 222222 | Mon-Sun 10-20   | B. Lee  | ...         | /locations/oakfield/     | open   |
```

Ask who keeps this table up to date, and how branch managers report changes such as new hours. Stale branch data (old hours, a moved manager's number, a closed branch still live) is where multi-location setups usually go wrong.

## URL and site structure

- One folder for locations, one page per branch: `/locations/riverton/`. For many branches across regions, a level for the region can help people browse: `/locations/north/riverton/`.
- A locations index page that links to every branch page with plain links. A locator that only loads results after a search box or a script may hide the branch pages from crawlers; keep a plain list or region pages as well.
- Keep URLs stable. A branch moving down the road keeps its URL with the address updated.

## What each branch page holds

- The branch name, full address, phone and hours, exactly as in the master table and on the map profile.
- A map and directions: parking, public transport, entrances, accessibility details.
- Branch-specific content: services offered here (not every branch offers everything), the team or manager, photos of this branch, events, local partners.
- Reviews for this branch.
- Holiday hours, updated before each holiday.
- LocalBusiness structured data for this branch; see the [local business schema](../local-business-schema/SKILL.md) skill.
- A clear call to action: call this branch, book at this branch.

Branch pages share a template, which is fine for layout. The words, photos and details still need to differ; if two branch pages read the same apart from the address, add the branch facts that make them distinct.

## Connect pages and profiles

- Each map profile's website field links to its own branch page, with a tracking tag so the traffic can be counted per branch.
- Each branch page links to its own map profile (a "view on map" or "read our reviews" link).
- The phone on the page and on the profile is the same number.
- Bulk tools offered by map platforms let a business manage many profiles from one place, often with a spreadsheet upload. Check the platform's current rules for bulk verification; requirements vary by number of locations.

## Opening, moving and closing a branch

**Opening:** create the page, then the profile, then citations. Do not publish the profile until the branch can take customers on the listed hours; pre-opening options exist on some platforms with an opening date.

**Moving:** update the existing profile's address rather than making a new one, so reviews stay. Update the page, the structured data, and the master table on the same day. Then the [move and rebrand](../business-move-or-rebrand/SKILL.md) steps for citations.

**Closing:** mark the profile as permanently closed, not deleted, unless the platform advises otherwise. Keep the page live for a while with a notice and links to the nearest branches, then redirect it to the nearest branch or the locations index. Do not delete it with no redirect.

## Checks

- Run a crawl of the locations folder: every branch reachable by plain links, no branch page blocked, no duplicate pages for one branch.
- Spot check five profiles against their pages for name, address, phone and hours.
- Make sure each page's title names the brand and the place, and is unique.

## Ask before acting

Changes to the live site and to public map profiles act for the business. The agent prepares the master table, page drafts and change list; the user or the branch owner approves each batch before it is published or uploaded.
