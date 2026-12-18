# Test log

Runs 1, 2 and 4 followed the skill step by step in a working session.
Run 3 was a separate session that saw only SKILL.md and the URL. After each
run, the fix went into SKILL.md itself, not just that run's output.

## Run 1: paradoxpress.org (v1, live browser + fetch + search)

| Slip | Fix in SKILL.md |
|---|---|
| Couldn't see the page source, so structured data and share tags were guesses | Tools: say when no tool shows raw HTML and mark those checks Unconfirmed |
| robots.txt had only comment lines; the skill didn't say what to look for | Step 1: check robots.txt doesn't block the site and points to a sitemap |
| Search tool doesn't say which engine it uses; easy to write "not on Google" | Tools: name the engine or say "my search tool" |
| Facts table assumed a storefront with phone and hours | Step 4: only compare what the business publishes |
| Couldn't test below 500px wide | Step 3: record widths; say phone layout is only partly checked |
| The library sub-app has no link back home; no step covered dead ends | Step 2: every page needs a way back to home or the main action |
| Privacy link pointed to a sister site's policy | Step 6: privacy page must cover this site |
| Site mentions SoundCloud and a podcast with no direct links | Step 6: things mentioned but not linked |
| Missing analytics would have been flagged although the site says "no analytics" on purpose | Step 7: a stated choice is a trade-off, not a gap |

## Run 2: a small café's site on Google Sites (v1)

A messy real site: no custom domain, an updates page with dozens of posts,
and three different email addresses. The café isn't named here and its
report isn't published, because it isn't my site.

| Slip | Fix in SKILL.md |
|---|---|
| Step 1 said to fetch /robots.txt, but the site lives under the host's domain | Step 1: skip robots/sitemap on hosted sites; no own domain is itself a finding |
| Update posts had dates without years; I nearly took a year-old hours post as current | Step 4: work out which post is newest and say which source was treated as current |
| The business posted family health news; the skill didn't say to leave that out | Rules: leave out personal details, report the effect instead |
| Email wasn't in the facts table, so three different addresses (one with a typo) had nowhere to go | Step 4 and table: add email |
| Links were wrapped in google.com/url redirects | Step 2: follow redirect wrappers to the true destination |
| A directory listing had empty fields; easy to call that a mismatch | Step 4: empty directory fields are "no data" |
| Home page had only buttons, no address or hours | Step 3: does the home page say what, where and when |

## Run 3: paradoxpress.org (v2, fresh context, fetch + search only, no browser)

A separate session with only SKILL.md and the URL. It listed 15 places
where the instructions were unclear. The main ones:

| Slip | Fix in SKILL.md |
|---|---|
| Every fetch is a summary, so strictly nothing could be Confirmed; it marked "the library is empty" as Confirmed, but the library works in a browser | Tools: a fetch can confirm something is there, never that it's missing; open near-empty pages in a browser |
| Unclear whether a fetch tool's title and description count as source | Tools: a fetch can confirm the title or description it reports |
| "One-page report" clashed with the full layout for a two-page site | Report: shorter for small sites, leave out empty sections |
| Unclear where an untestable but high-risk issue goes | Step 8: it can be a ranked Unconfirmed finding; others go under "What I don't know yet" |
| Order of work put non-broken items in "Days 1–2" | Step 8: order of work follows the ranking groups |
| No guidance for a run with no browser at all | Tools: say "widths: none" and list layout checks as unknown |
| How many searches before saying "doesn't show up" was a guess | Step 5: at least three named searches |
| Facts table forced Phone and Hours columns for an email-only project | Step 4: columns only for facts the business publishes |
| Unsure whether to guess sub-page URLs | Tools: only open links found on a page |
| Mailto links can't be "opened" | Step 2: reading the address counts as checking it |
| Where deliberate "no analytics" goes | Report: under "What I need from you" as a question |

## Run 4: paradoxpress.org (v3, browser + fetch + search)

The README example. Reviewed against the live site at 1280px and 500px.
