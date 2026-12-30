---
name: nap-consistency-audit
description: Finds every place online that lists a business's name, address and phone (NAP), records each variation in an audit sheet, separates harmless format differences from real conflicts such as old phone numbers and duplicate listings, and plans the corrections in the right order. Use when someone asks to "check my NAP", "NAP consistency", "fix inconsistent business listings", "my old address still shows on Google", "wrong phone number on directories", or "clean up citations after a move".
license: MIT
---

# NAP Consistency Audit: Fix Wrong Name, Address and Phone Listings

Name, address and phone (NAP) appear on the business profile, the website, directories, social profiles, review sites and data providers. When they disagree, customers call dead numbers or drive to an old shop, and search engines are less sure which details are right. This skill finds the listings, sorts the problems by harm, and plans the fixes. It does not chase cosmetic differences that do not matter.

## Set the source of truth

Before searching, agree one canonical record with the user and write it down exactly:

```text
Name:     Northside Bike Repair
Address:  Unit 4, 22 Mill Lane, Riverton, RT4 9QX
Phone:    01234 567890
Website:  https://example.com/riverton/
Hours:    Mon-Sat 09:00-18:00, Sun closed
```

Ask for every old version too: previous addresses, old phone numbers, former names, and any tracking numbers used in past ads. These are the strings you will search for.

## Find the listings

Search in this order and log every hit in a sheet.

1. The main map profile and the other map platforms (search engine maps, phone maker maps, navigation apps).
2. The website: header, footer, contact page, location pages and any structured data.
3. Social profiles the business controls.
4. Search each old phone number in quotes, then each old address, then the name with the town. Old data shows itself this way.
5. The large general directories and review sites in the user's country.
6. Industry directories for the trade (legal, medical, trades, hospitality).
7. The local chamber, trade bodies, supplier "where to buy" pages and sponsorship pages.

Some countries have data aggregators that feed many smaller directories. Ask the user's country, then check which ones operate there; do not assume the names that apply in another country.

## The audit sheet

```text
| Site            | URL         | Name match | Address match | Phone match | Who controls | Login known | Action         |
|-----------------|-------------|------------|---------------|-------------|--------------|-------------|----------------|
| Main map        | ...         | yes        | yes           | yes         | owner        | yes         | none           |
| Directory A     | ...         | yes        | old address   | old phone   | unclaimed    | no          | claim and fix  |
| Trade body      | ...         | "Ltd" added| yes           | yes         | trade body   | n/a         | ignore         |
| Review site B   | ...         | old name   | yes           | yes         | owner        | lost        | recover, fix   |
```

## Real conflicts versus noise

Fix these, in this order:

1. **Wrong phone.** Customers cannot reach the business. Highest priority.
2. **Wrong address or an old location still live.** People go to the wrong place, and a duplicate map listing can split reviews and signals.
3. **Duplicate listings** for the same location. These should be merged or removed through each site's process, not just ignored.
4. **Wrong or old business name** after a rebrand.
5. **Wrong website or hours.**

Usually leave these alone: "Street" versus "St", "Suite 4" versus "#4", a phone written with or without spaces, a legal suffix such as "Ltd" on a formal register. Search engines generally match these as the same details. Spending hours on them is a classic waste in citation work; fix them only when you are already editing that listing for a real reason.

## Plan the fixes

- Start with the sites the user controls: profile, website, social. Then the sites with the most visitors. Then the aggregators that feed others, if the country has them. Then small directories.
- For each site, find the official route: claim the listing, edit in the dashboard, or contact support. Note what proof they ask for.
- Keep the login for every claimed listing in a business-owned password manager, not in one person's inbox.
- Some sites charge to edit or push paid plans. Tell the user the price shown and let them decide. Many corrections can be made for free with more steps.
- Record the date of each change request and recheck after a few weeks. Some directories copy data from others and can revert a fix.

## Ask before acting

Claiming a listing, sending a correction request or paying for a plan acts for the business. Prepare the list and the exact text, and get the user's OK before each submission or payment. Never claim a listing for a business the user does not own or represent.

## Check the result

Rerun the old phone and old address searches. The count of live hits with old data should fall over the following weeks. Report what was fixed, what is pending and what could not be changed, with the reason, so the user knows where stale data still lives.
