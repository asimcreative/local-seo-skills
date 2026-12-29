---
name: local-business-schema
description: Writes and checks LocalBusiness structured data in JSON-LD for a business or each branch, with the most specific type, address, geo point, hours, phone, service area and profile links, matching what the page shows, and without self-serving review markup. Use when someone asks for "local business schema", "LocalBusiness JSON-LD", "structured data for my shop", "schema for multiple locations", or "why is my schema not showing".
license: MIT
---

# Local Business Schema

Structured data tells search engines, in a fixed vocabulary, the facts a page already states: this is a dental clinic, here is its address, these are its hours. It does not make a business rank by itself, and search engines decide whether to show any rich display. It does remove doubt about the facts. This skill writes clean JSON-LD that matches the page and passes the validators.

## Gather the facts

Use the business's canonical details (the same block used for citations). For each location:

- Name exactly as on the sign.
- The most specific type from the schema.org vocabulary. Browse the LocalBusiness subtypes (for example `Dentist`, `Plumber`, `Restaurant`, `AutoRepair`). If none fits, use `LocalBusiness`.
- Street address, town, region, postcode, country code.
- Latitude and longitude of the entrance, to at least five decimal places.
- Phone in international format.
- The page URL for this location, and a logo and photo URL.
- Opening hours by day, plus special hours if published.
- Profile and social links that belong to the business, for `sameAs`.
- For a service area business: the areas served, and whether the address is public. If the address is hidden on the map profile, do not publish a street address in the markup either; give the town, region and country only, as in the second example below.

## Example: one storefront

All details are made up.

```json
{
  "@context": "https://schema.org",
  "@type": "Dentist",
  "@id": "https://example.com/locations/riverton/#business",
  "name": "Bright Smile Dental",
  "url": "https://example.com/locations/riverton/",
  "telephone": "+44 1234 567890",
  "image": "https://example.com/images/riverton-front.jpg",
  "logo": "https://example.com/images/logo.png",
  "priceRange": "$$",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "Unit 4, 22 Mill Lane",
    "addressLocality": "Riverton",
    "addressRegion": "Riverton County",
    "postalCode": "RT4 9QX",
    "addressCountry": "GB"
  },
  "geo": { "@type": "GeoCoordinates", "latitude": 51.50072, "longitude": -0.12462 },
  "openingHoursSpecification": [
    { "@type": "OpeningHoursSpecification", "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"], "opens": "09:00", "closes": "17:30" },
    { "@type": "OpeningHoursSpecification", "dayOfWeek": "Saturday", "opens": "09:00", "closes": "13:00" }
  ],
  "sameAs": ["https://www.facebook.com/example", "https://www.instagram.com/example"]
}
```

Place it in a `<script type="application/ld+json">` tag on the matching location page only.

## Example: service area business

```json
{
  "@context": "https://schema.org",
  "@type": "Plumber",
  "@id": "https://example.com/#business",
  "name": "Northside Plumbing",
  "url": "https://example.com/",
  "telephone": "+44 1234 999000",
  "address": { "@type": "PostalAddress", "addressLocality": "Riverton", "addressRegion": "Riverton County", "addressCountry": "GB" },
  "areaServed": [
    { "@type": "City", "name": "Riverton" },
    { "@type": "City", "name": "Oakfield" }
  ]
}
```

## Several branches

- Put each branch's markup on that branch's page, with its own `@id`.
- On the home page, describe the brand as an `Organization` with its own `@id`. Each branch can point to it with `"parentOrganization": { "@id": "https://example.com/#org" }`.
- Do not list every branch's full markup on the home page.

## Mistakes to avoid

- **Markup that disagrees with the page.** Hours in the code that differ from hours in the text are a quality problem. The visible page and the markup must match.
- **Self-serving review stars.** Major search engines do not show review rich results for reviews a business collects about itself and marks up on its own site, for LocalBusiness and Organization types. Adding an `aggregateRating` for that purpose wastes effort and can count as misleading markup. Check the current search engine documentation before adding any review markup.
- **Fake or keyword names.** The `name` is the real name, not "Best Dentist Riverton".
- **Hidden address leaked.** A service area business that hides its address on the map should not expose it in code.
- **Wrong hours format.** Use 24-hour `HH:MM`. Days left out read as closed. For overnight hours, holidays and one-off closures, follow the search engine's current guidance on hours.
- **One block site-wide.** A branch's markup copied to every page of the site points every page at one place.

## Validate

1. Run the page through the search engine's rich results test and through the schema.org markup validator. Fix every error; read every warning.
2. Paste the JSON into a JSON parser to catch commas and quotes.
3. Check that coordinates point to the entrance on a map.
4. After deployment, use the search console's enhancement reports, if available, to watch for new errors.

## Ask before acting

Adding code to a live site changes it. Hand the user the finished blocks with the page each belongs on, and deploy only with their OK or through their normal release process.
