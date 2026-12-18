# Website Built Rite

A skill that checks a small business website and writes a ranked, plain-English list of what stops visitors from calling, booking, buying or finding it, with every issue marked confirmed or unconfirmed. Use it when someone asks you to audit, check or review a website, or asks why a site isn't getting calls or bookings.

It works in Claude Code, Codex, ChatGPT and any tool that reads `SKILL.md` files.

## What makes it different from "audit this site"

- **It checks before it claims.** Every finding says Confirmed (with the URL and how it was checked) or Unconfirmed (with what would settle it). A page summary can prove something is there, never that it's missing.
- **It follows every path to a customer.** Booking links, forms, phone and email links, dead ends, and a working alternative before calling anything broken.
- **It compares the business's facts everywhere.** Site, Google listing, booking tool, directories and social profiles, side by side.
- **It ranks by cost.** Broken paths to money first, then friction, then mixed signals, then polish, with an order of work.
- **It reads only.** It never submits forms, signs in, books or contacts anyone.

## Example

**Input:**

> /website-built-rite https://paradoxpress.org — the main goal is getting visitors into the free online library and getting sponsors to email.

**Output** (run with a live browser at 1280px and 500px, page fetch and web search, December 18, 2026):

> **Summary:** Nothing on the site is broken, but the library, the place the site most wants visitors to go, is a dead end with no way back, and the sponsor ask sits at the very bottom without saying what a sponsor gets. I found 11 issues: 10 confirmed and 1 unconfirmed.
>
> **1. The library has no way back to the Paradox Press home page.** Once a visitor opens the library, the header and footer only lead around the library itself; "paradoxpress.org" in the footer is plain text, not a link.
> - Status: Confirmed (browser, on the shelves page and inside a book)
> - Fix: Make the footer "paradoxpress.org" a link and add a "Paradox Press home" link to the library header.
>
> **6. The library is built entirely by JavaScript and has no main heading.** A page fetch that doesn't run scripts saw only the title. Search engines and AI tools that don't run scripts may see an empty page.
> - Status: Confirmed (fetch saw title only; browser showed no H1)

<details>
<summary>Full report</summary>

# Website check: paradoxpress.org
2026-12-18

## Summary
Nothing on the site is broken, but the library, the place the site most
wants visitors to go, is a dead end with no way back, and the sponsor ask
sits at the very bottom without saying what a sponsor gets. I found 11
issues: 10 confirmed and 1 unconfirmed.

## What I checked
- Pages: 2 site pages (home and library) plus robots.txt and sitemap.xml
- Outside pages opened: 6 (listed at the end)
- Tools: live browser, page fetch, web search (my search tool, engine not
  named, so nothing here means "not on Google"); widths: 1280px and 500px
- Not checked: phones narrower than 500px; raw page source (structured
  data, share image); the Instagram profile (it blocks automated reading);
  a Google listing

## What's working
- The main button, "Open the Library", is visible without scrolling at
  both widths and appears twice.
- Every outside link I opened loads: GrantsAlot, progj.net,
  perskesproductions.com, anahuasa.com.
- The page is honest about what isn't done yet (non-profit registration,
  national reach) and promises no dates.
- A "Skip to content" link and a labeled menu help keyboard and
  screen-reader users.

## Findings

### Visitors can get stuck or miss the ask
1. **The library has no way back to the Paradox Press home page.** Once a
   visitor opens the library, the header and footer only lead around the
   library itself; "paradoxpress.org" in the footer is plain text, not a
   link.
   - Status: Confirmed (browser, on the shelves page and inside a book)
   - Where: https://paradoxpress.org/library/, https://paradoxpress.org/library/#life
   - Fix: Make the footer "paradoxpress.org" a link and add a "Paradox
     Press home" link to the library header.
2. **"Become a sponsor" appears once, at the bottom, and doesn't say what a
   sponsor gets or when they'll hear back.** A business owner has to read
   past nine sections, then email without knowing what they're signing up
   for.
   - Status: Confirmed (browser)
   - Where: https://paradoxpress.org/#sponsors
   - Fix: Add two lines above the button on what a shelf or hub sponsor
     receives and your reply time, and a "Sponsor a shelf" link near the top.
3. **At 500px wide, the menu runs off the right edge and "Follow" is cut
   off.** Visitors on narrow screens may not realize there are more menu
   items.
   - Status: Confirmed (browser at 500px; narrower phones not tested)
   - Where: https://paradoxpress.org/
   - Fix: Let the menu wrap onto two lines, or shorten it on small screens.

### Search engines have little to go on
4. **There's no sitemap: robots.txt has only comment lines, and
   /sitemap.xml returns an error.** A sitemap is the list of pages you hand
   to search engines; without it they have to find the library on their own.
   - Status: Confirmed (browser)
   - Where: https://paradoxpress.org/robots.txt, https://paradoxpress.org/sitemap.xml
   - Fix: Publish a sitemap with the home page and the library, and add a
     `Sitemap:` line to robots.txt.
5. **The site didn't come up when I searched for it.** Searches for the
   domain, "Paradox Press" Alexandrian Library, and Paradox Press Greenville
   library returned other sites.
   - Status: Confirmed for my search tool only
   - Where: search results
   - Fix: Verify the site in Google Search Console and Bing Webmaster Tools,
     submit the sitemap, and ask the shelf host and sponsors to link to you.
6. **The library is built entirely by JavaScript and has no main heading.**
   A page fetch that doesn't run scripts saw only the title, and in the
   browser the page's top heading is "The Shelves" at level 2, with no
   level-1 heading. Search engines and AI tools that don't run scripts may
   see an empty page.
   - Status: Confirmed (fetch saw title only; browser showed no H1)
   - Where: https://paradoxpress.org/library/
   - Fix: Put a heading, one paragraph about the library and a page
     description in the page's HTML so they're there before scripts run.
7. **No structured data or share image was seen.** Structured data tells
   search engines who you are; a share image makes links look right on
   social media.
   - Status: Unconfirmed (needs the raw page source; search it for
     "ld+json" and "og:image")
   - Where: https://paradoxpress.org/
   - Fix: Add an Organization block with name, email and logo, and use the
     shelf photo as the share image.

### Details that could make a sponsor hesitate
8. **The 2018 and 2025 mission statements call Paradox Press "a unique
   non-profit".** An honest note below them says it isn't registered yet,
   but a skimming sponsor could assume support is tax-deductible.
   - Status: Confirmed (browser)
   - Where: https://paradoxpress.org/#mission
   - Fix: Put the "not registered yet" line above the quotes, not after them.
9. **The footer's Privacy link opens a policy that covers progj.net only.**
   - Status: Confirmed (fetch quoted the policy's scope)
   - Where: https://progj.net/privacy (linked from the paradoxpress.org footer)
   - Fix: Add paradoxpress.org to that policy or give the site its own page.

### Polish
10. **The two image links (library and Studio Box) have no description.**
    A screen-reader user hears an unnamed link.
    - Status: Confirmed (browser)
    - Where: https://paradoxpress.org/#library
    - Fix: Give each image alt text that names where it goes, like "Open the
      Alexandrian Library".
11. **The page mentions music "released on SoundCloud" and a 23-episode
    podcast but links to neither directly.**
    - Status: Confirmed (browser)
    - Where: https://paradoxpress.org/#about
    - Fix: Link "SoundCloud" to the profile and add "Listen in the library"
      next to the podcast mention.

## Order of work
- **Days 1–2, fix what's broken:** nothing is broken.
- **Days 3–5, make starting easy:** 1, 2, 3.
- **After that, keep improving:** 4, 5, 6, 7, 8, 9, 10, 11.

## What I need from you
- What a sponsor receives and how fast you reply, so the page can say it.
- Every email link goes to hello@progj.net. Do you want a paradoxpress.org
  address for the project?
- The site says "no cookies, no analytics". That's a fair choice; the
  trade-off is that you can't count library visits or sponsor clicks. Do you
  want a cookie-free visit counter?
- Is Google Search Console set up for paradoxpress.org?

## What I don't know yet
- Finding 7, structured data and share image: needs the raw source.
- Layout on phones narrower than 500px.
- Whether Studio Box's page works for a visitor: the fetch got only its
  title.
- What the Instagram profile shows and whether it links back.
- Whether a Google listing or Google results exist: needs a Google search.

## Facts compared
| Source | Name | Email | Address |
|---|---|---|---|
| paradoxpress.org home | Paradox Press, a project of ProgJ LLC | hello@progj.net | Shelf: 7 S Laurens St Ste A, Greenville, SC 29601 |
| progj.net | Links to Paradox Press | hello@progj.net | South Carolina |
| Instagram @paradoxpressp | Couldn't read | | |

No mismatches. Phone and hours aren't published anywhere, which fits an
online library with an email-only sponsor ask.

## Pages checked
- https://paradoxpress.org/
- https://paradoxpress.org/library/
- https://paradoxpress.org/robots.txt
- https://paradoxpress.org/sitemap.xml (error)

Outside pages opened: https://grantsalot.com/quick-start?s=ppo,
https://sbox.game/weedalorian/studio_box, https://progj.net/,
https://progj.net/privacy, https://perskesproductions.com/,
https://anahuasa.com/

</details>

The full report is also in [`examples/paradoxpress-org-report.md`](examples/paradoxpress-org-report.md). How the skill was tested, and what each test changed, is in [`tests/test-log.md`](tests/test-log.md).

## Install

The skill is one folder: [`website-built-rite/`](website-built-rite/SKILL.md).

**Claude Code**

```bash
git clone https://github.com/YOUR-USERNAME/website-built-rite.git
mkdir -p ~/.claude/skills
cp -r website-built-rite/website-built-rite ~/.claude/skills/
```

Restart Claude Code if it's your first skill, then type `/website-built-rite` and a URL, or just ask it to check a website.

**Codex**

```bash
git clone https://github.com/YOUR-USERNAME/website-built-rite.git
mkdir -p ~/.agents/skills
cp -r website-built-rite/website-built-rite ~/.agents/skills/
```

For one project only, copy the folder into that repo's `.agents/skills/` instead. Call it with `$website-built-rite`.

**ChatGPT**

Go to Plugins → Skills and add a skill from this repo's `website-built-rite/SKILL.md`, or ask ChatGPT to walk you through it. Call it with `@website-built-rite`.

**Any other tool**

Paste the contents of `SKILL.md` into a new chat, then: "Follow this file exactly to audit <your URL>."

**Best results:** give the tool a live browser. Without one, the skill still runs, but layout and anything built by JavaScript come back as Unconfirmed.

## Improve it

Found a check it misses or a step it gets wrong? Open an issue or a pull request that changes `SKILL.md`, with the site type where it slipped.

## License

MIT. See [LICENSE](LICENSE).

---

Want these fixed for you? [progj.net](https://progj.net)
