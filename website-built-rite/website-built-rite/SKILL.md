---
name: website-built-rite
description: Check a small business website and write a ranked, plain-English list of what stops visitors from calling, booking, buying or finding it on Google, with every issue marked confirmed or unconfirmed and a one-line fix. Use when someone shares a website and asks to audit it, check it, review it, find what's broken, or asks why it isn't getting calls, bookings or sales. Not for code review, keyword research or redesign mockups.
---

# Small business site audit

Check a small business website the way a careful customer and a careful
search engine would, then write a short report the owner can act on, ranked
so the costly problems get fixed first.

Read only. Never change the site, submit a form, sign in, book, buy or
contact the business.

## Inputs

Ask once, in one message, for anything missing:

1. The site URL.
2. The main thing visitors should do: call, book, buy, ask for a quote,
   visit in person, sign up, or something else. If nobody can say, infer it
   from the home page's main button and say you inferred it.
3. Optional: the business name as it appears on Google, and any booking
   tool, shop or social pages the owner knows about.

## Tools

Use the best tool you have for each check and note which one you used.

- **Live browser** (best): needed for JavaScript-built pages, pop-ups,
  embedded forms, booking widgets and narrow screen widths.
- **Page fetch**: fine for text, links, titles and headings. Many fetch
  tools pass the page through a summarizer. A fetch can confirm that
  something **is there** (a link, a quoted sentence, the page title or
  description it reports). It cannot confirm that something is **missing**:
  "not in the fetch" is Unconfirmed until a browser or the raw source shows
  it. A page that fetches as nearly empty is often built by JavaScript;
  open it in a browser before calling it blank.
- **Page source**: needed for structured data, tracking tags and social
  share tags. If no tool shows raw HTML, say so and mark those checks
  Unconfirmed.
- **Web search**: for listings, other profiles and whether the site shows up
  for its own name. Name the search engine if your tool tells you; if not,
  say "my search tool". Don't write "not on Google" unless you searched
  Google.

Only open links you found on a page or were given. Don't guess URLs.
A check you can't run is Unconfirmed. Never fill the gap with a guess. If
you have no browser at all, say "widths: none" and list the layout checks
under "What I don't know yet".

## Steps

### 1. Map the site

- Open the home page. List the navigation, the footer links and every link
  or button that asks the visitor to act (book, call, buy, start, sign up,
  contact).
- If the site has its own domain, open `/robots.txt` and `/sitemap.xml`.
  Check that robots.txt doesn't block the site and points to a sitemap, and
  list sitemap pages that aren't in the navigation. If the site lives under
  someone else's domain (Google Sites, a Linktree, a free subdomain), skip
  this: those files belong to the host. Not having its own domain is itself
  a finding.
- Note the platform if it's obvious (Squarespace, Wix, WordPress, Shopify,
  Google Sites, hand-built).

### 2. Follow every path to a customer

For each action link from step 1:

- Open it and record where it really lands (follow redirect wrappers such
  as `google.com/url?q=` to the true destination) and whether it works.
- Booking links: confirm the tool shows times or a form.
- Forms: walk the steps without submitting. Count screens and required
  fields. Note anything the visitor is told before sending (reply time,
  "call instead").
- Phone and email: check for tap-to-call (`tel:`) and `mailto:` links.
  Reading the address or number carefully counts as checking it; look for
  typos and for different addresses used in different places.
- Every page, including sub-apps such as a shop or library, should have a
  way back to the home page or the main action. Note dead ends.
- When many links share one pattern, test at least one per page and say how
  many you tested out of how many you found.

Before calling something broken, look for a working alternative already on
the site. If one exists, the finding is "this link goes to the wrong place",
not "booking is broken".

### 3. Measure how hard it is to start

- Clicks from the home page to the first real contact.
- Is the main action visible without scrolling, at laptop width and at the
  narrowest width you can test? Record both widths. If you can't test below
  500px, say phone layout is only partly checked.
- Does the home page say what the business is, where, and when it's open,
  or does the visitor have to click to find out?
- On long pages, is the action only at the very end?

### 4. Compare the business's facts everywhere

Collect name, phone, email, address or service area, and hours from every
source you can reach: each page of the site that states them (footer,
contact, about, news posts), structured data, the Google listing, the
booking tool, directories and social profiles (and whether each links back
to the site).

Put them in a table, with a column only for facts the business publishes
somewhere. Every mismatch is a finding.

- Only compare what the business publishes. A project or online-only
  business with no phone or hours isn't missing them unless its goal needs
  them.
- A directory page with empty fields is "no data", not a mismatch.
- News or update posts often change hours. Work out which post is newest;
  dates without a year are easy to misread, so check the order on the page
  and any year mentioned nearby. Say which source you treated as current
  and why.

### 5. Check what search engines and AI assistants see

- Page titles (missing, duplicated, or over about 60 characters) and meta
  descriptions (missing or duplicated) for the home page and main pages.
- One H1 per page that says what the page is about. Count them.
- Structured data: a `LocalBusiness` (or `Organization` for a project) with
  the right name and contact details. Needs page source; see Tools.
- Run at least three searches: the business name, the name plus town or
  topic, and the domain. Does the site show up on the first page? Does a
  dead or old page show up? List the searches in the finding.
- Dead or old pages still in the sitemap.
- Alt text on key images. A file name used as alt text counts as missing.
- A social share image (`og:image`) so links look right when shared.

### 6. Check trust and content

- Placeholder or template text, copy from another business, typos.
- Old pages, prices, hours or offers that conflict with current ones.
- Proof: reviews, quotes, photos of real work, a real person on the About
  page.
- Things the site mentions but doesn't link (a podcast, a music page, a
  shop).
- A privacy page that covers this site, not just a sister site.

### 7. Check follow-up and measurement

- What a visitor is told after sending a request, if visible without
  submitting: a thank-you, a reply time.
- Analytics or ad tracking in the page source (Google Analytics, Tag
  Manager, Meta pixel or a privacy-friendly tool). Missing tracking is a
  finding only if the owner wants to measure results. A site that says "no
  analytics" on purpose has made a choice; mention it as a trade-off, not a
  gap.

### 8. Verify, then rank

Apply "Check before you claim" to every finding, then rank:

1. **Broken paths to money**: links, forms, booking or checkout that fail.
2. **Friction**: it works, but starting takes too much effort, or the
   visitor can't tell when you're open or how to reach you.
3. **Mixed signals**: facts that disagree; search basics.
4. **Polish and measurement**: content, proof, tracking, follow-up.

Within a group, put what affects the most visitors first.

A high-risk issue you couldn't confirm (for example, the main page may not
load on phones) can still be a ranked finding, marked Unconfirmed. Lower-risk
unconfirmed items go only under "What I don't know yet". The order of work
follows the groups: group 1 in days 1–2, group 2 in days 3–5, groups 3 and 4
after that.

## Check before you claim

- Mark every finding **Confirmed** or **Unconfirmed**.
  - Confirmed: you opened the exact URL in this session and saw it. Give the
    URL and how you checked (browser, fetch, source, search).
  - Unconfirmed: you have a reason to suspect it but couldn't see it. Say
    what would settle it.
- Never mark something Confirmed from memory, a cached copy or a search
  snippet, and never confirm that something is missing from a fetch alone
  (see Tools). If you used a cached copy, give its date.
- Count what you claim to have counted.
- If a later check contradicts an earlier finding, fix the finding and say
  what changed. Don't drop it silently.
- Describe what a visitor sees. Don't guess at causes you can't see.

## Report format

Write in plain English for an owner, not a developer. Use the first person
singular ("I checked") or neutral voice ("The booking link fails"). Don't
write "we" unless told a team did the work. Explain any technical term in a
few words. No prices, sales pitch or offer of paid work.

```
# Website check: <domain>
<date>

## Summary
Two or three sentences: the most costly problem, how many issues in total,
how many confirmed.

## What I checked
- Pages: <count> (listed at the end)
- Tools: <browser / fetch / source / search engine>; widths: <e.g. 1280px, 500px>
- Not checked: <what and why>

## What's working
Two to four bullets on things to keep.

## Findings

### <Heading that names the problem, e.g. "Booking links lead nowhere">
1. **<One-sentence finding.>** <What the visitor experiences, in one or two sentences.>
   - Status: Confirmed (<how>) / Unconfirmed (<what would settle it>)
   - Where: <URL(s)>
   - Fix: <one plain sentence>

(Three to five headings. Number findings straight through the report.)

## Order of work
- **Days 1–2, fix what's broken:** <finding numbers, one line>
- **Days 3–5, make starting easy:** <finding numbers>
- **After that, keep improving:** <finding numbers>

## What I need from you
Facts, decisions or access only the owner has.

## What I don't know yet
Each Unconfirmed item and what would settle it. For ranked findings, give
the number only.

## Facts compared
| Source | Name | Phone | Email | Address | Hours |
|---|---|---|---|---|---|

## Pages checked
<URLs>
```

Keep everything above "Facts compared" to about two pages, and shorter for
a small site. Leave out any section with nothing in it. Only the site's own
pages count as pages checked; list outside pages you opened separately.
Missing analytics, when it's a deliberate choice, goes under "What I need
from you" as a question, not under Findings.

## Rules

- Read only, as above.
- Leave out personal details the site happens to show (staff health, family
  news, customer names in reviews), even if the business posted them.
  Report the effect ("hours changed several times") instead.
- If the site isn't the requester's own, write the report the same way but
  don't suggest contacting the business.
