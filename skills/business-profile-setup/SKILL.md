---
name: business-profile-setup
description: Creates or claims a business profile on Google Maps or another map platform, picks the right business type (storefront, service area or hybrid), chooses the primary category, enters a clean name, address and phone, and prepares for verification, including video verification, without breaking the platform rules. Use when someone says "set up my Google Business Profile", "claim my business on Google Maps", "add my business to Google", "my shop is not on the map", "verify my listing", "video verification failed" or "should I show my home address".
license: MIT
---

# Set Up, Claim and Verify a Google Business Profile

A business profile is the listing that shows in the map results and the local panel when someone searches for a business or a service nearby. Getting the first setup right matters more than any later tweak, because wrong choices here (a stuffed name, a fake address, the wrong business type) are the most common reasons listings get suspended. This skill walks the agent through a clean setup. The examples name Google Business Profile because it is the largest, but the same steps apply to other map platforms such as Bing Places and Apple Business Connect.

## Facts to collect before touching anything

Ask the user for each of these. Write them down in one block and reuse that block everywhere later, so the details match exactly.

- The legal or trading name the business actually uses on its signage, invoices and website. Not a name with keywords added.
- Whether customers come to a physical location, the business goes to the customers, or both.
- The full street address, if customers visit. Suite or unit number included.
- A local phone number that rings at this business. Ask if it is a mobile, a landline or a call tracking number.
- The website page for this location (the home page for a single-location business).
- Opening hours, including days closed and any seasonal changes.
- The main service in plain words, plus the other services they offer.
- Who owns the account. The profile should belong to a business-owned login, not a freelancer's or an employee's personal one.
- Whether a listing already exists. Search the name and the phone number on the map first.

## Pick the business type

This is the choice that decides how the profile is built.

| Situation | Type | Address shown? |
|---|---|---|
| Shop, clinic, office or restaurant with staffed hours and signage | Storefront | Yes |
| Plumber, cleaner, mobile mechanic who travels to customers and does not receive them | Service area | No, hide it and list service areas |
| Office customers visit, plus visits to customers | Hybrid | Yes, and add service areas |

Rules that catch people:

- A home address can be used for verification for a service area business, but it must be hidden if customers are not served there.
- Virtual offices, mailbox stores, coworking desks with no staff and PO boxes are generally not accepted as a business location. If the user has only one of these, say plainly that a storefront listing is not an option and a service area listing may be.
- Platform rules change. Before advising on an edge case, tell the agent to read the platform's current guidelines page for representing a business.

## Choose the primary category

The primary category is the strongest signal about what the business is. Pick the most specific category that describes the core of the business, not every service.

1. List the user's main service in their own words.
2. Search the platform's category list for that phrase and close variants. Note the exact category names that exist.
3. Look at the top map results for the main search phrase in the user's town. Note which primary category the leaders use. Free browser tools can reveal this; so can the category line under the business name.
4. Pick the category that matches the bulk of revenue. Add secondary categories only for real lines of business. Adding unrelated categories to show up in more searches can lead to a suspension and dilutes relevance.

Example: a business that mainly fixes boilers and also installs bathrooms might choose a heating category as primary and add a bathroom category as secondary, but not "Electrician" unless they do electrical work.

## Enter the details cleanly

- **Name:** exactly as on the sign. "Bright Smile Dental" is fine. "Bright Smile Dental | Best Dentist Downtown Teeth Whitening" breaks the rules and invites suspension and competitor edits.
- **Address:** use the format the local postal service uses. Put the unit in the second line. Drag the map pin onto the real entrance if it lands in the wrong place.
- **Phone:** a local number is best. If a call tracking number is used, make it the primary number and keep the main business line as an additional number, so the old number still connects to this listing.
- **Website:** link the matching location page. Add a tracking tag (UTM parameters) so visits from the profile show up separately in analytics, for example `?utm_source=gbp&utm_medium=organic&utm_campaign=profile`.
- **Hours:** real staffed hours. Add special hours for holidays ahead of time.

## Verification

The platform decides the method; the user cannot always pick. Methods include a postcard with a code, a phone or text code, email, or a recorded video showing the location. Help the user prepare for the video case, because it is the one people most often get wrong. Read the platform's current video instructions first; what they ask for changes. Typical requests:

- Show the street sign or a nearby landmark, then the outside of the building with the business name on it.
- Show the inside: equipment, stock or workspace that proves the business operates there.
- Show proof of management, such as unlocking the door or opening the till or the office.
- For a service area business, show a branded vehicle or tools and business documents.
- Record in one continuous take, without edits or cuts, as the platform asks.

Do not change the name, address or category during verification. Changes at that stage often restart the review.

## Ask before acting

Creating, claiming or editing a listing acts in the user's name on a public platform. The agent prepares the details and the steps; the user submits them, or gives a clear OK for each submission. If a listing exists and someone else controls it, the agent explains the platform's ownership request process and does not try to work around it.

## Check the result

When the profile is live, search the business name and the main service plus the town from a phone with location on. Confirm the name, category, hours, phone and pin show correctly. Then save the exact details block for the [citation and consistency work](../nap-consistency-audit/SKILL.md) that comes next.
