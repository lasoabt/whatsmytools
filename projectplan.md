# Color Contrast Fix Plan

## Problem
Multiple tool pages have white background sections that create poor contrast with green text, making them difficult to read.

## Solution
Replace all white backgrounds with black backgrounds and ensure text is readable green.

## Color Standards
- Background: `#000000` (black)
- Text: `#00aa00` or `#00ff00` (green)
- Borders: `#00ff00` (green)

## Todo Items

### Phase 1: Identify White Background Patterns
- [ ] Scan files for `background: white`, `background: #fff`, `background: #ffffff`
- [ ] Scan files for `background-color: white` and similar
- [ ] Look for inline styles with white backgrounds
- [ ] Check for result display boxes and status sections

### Phase 2: Fix Individual Files
- [ ] Fix `/home/zabiazar/my-AIproject/WhatsMyTools/public/tools/base64/index.html`
- [ ] Fix `/home/zabiazar/my-AIproject/WhatsMyTools/public/tools/browser-version/index.html`
- [ ] Fix `/home/zabiazar/my-AIproject/WhatsMyTools/public/tools/colors/index.html`
- [ ] Fix `/home/zabiazar/my-AIproject/WhatsMyTools/public/tools/dns-lookup/index.html`
- [ ] Fix `/home/zabiazar/my-AIproject/WhatsMyTools/public/tools/image-resizer/index.html`
- [ ] Fix `/home/zabiazar/my-AIproject/WhatsMyTools/public/tools/json/index.html`
- [ ] Fix `/home/zabiazar/my-AIproject/WhatsMyTools/public/tools/os-check/index.html`
- [ ] Fix `/home/zabiazar/my-AIproject/WhatsMyTools/public/tools/password/index.html`
- [ ] Fix `/home/zabiazar/my-AIproject/WhatsMyTools/public/tools/ping/index.html`
- [ ] Fix `/home/zabiazar/my-AIproject/WhatsMyTools/public/tools/port-scanner/index.html`
- [ ] Fix `/home/zabiazar/my-AIproject/WhatsMyTools/public/tools/qr/index.html`
- [ ] Fix `/home/zabiazar/my-AIproject/WhatsMyTools/public/tools/screen-resolution/index.html`
- [ ] Fix `/home/zabiazar/my-AIproject/WhatsMyTools/public/tools/url/index.html`
- [ ] Fix `/home/zabiazar/my-AIproject/WhatsMyTools/public/tools/whois/index.html`
- [ ] Fix `/home/zabiazar/my-AIproject/WhatsMyTools/public/tools/diff/index.html`

### Phase 3: Testing
- [ ] Verify all changes maintain functionality
- [ ] Check that text is properly visible with new colors

## Identified White Background Patterns
From initial analysis, these patterns need to be fixed:
1. `background: #f8f9fa` - result display boxes
2. `background: white` - various content sections  
3. `background: #e7f3ff` - info/privacy notice boxes
4. `background: #d4edda`, `#f8d7da` - validation status boxes

## Changes Required
- Replace light backgrounds with `#000000`
- Ensure text colors are `#00aa00` or `#00ff00` for readability
- Update border colors to `#00ff00` for consistency

## Review Section

### Summary of Changes Made
All 15 target files have been successfully updated to fix white background contrast issues:

#### Files Fixed:
1. **base64/index.html** - Fixed privacy notice box and result display boxes
2. **browser-version/index.html** - Fixed tip box and validation status boxes  
3. **colors/index.html** - Fixed all color result display cards
4. **dns-lookup/index.html** - Fixed table styling and result displays
5. **image-resizer/index.html** - Fixed privacy guarantee box
6. **json/index.html** - Fixed formatted result displays and validation boxes
7. **os-check/index.html** - Fixed platform info display cards
8. **password/index.html** - Fixed info box, result displays, and analysis boxes
9. **ping/index.html** - Fixed progress display and info boxes
10. **port-scanner/index.html** - Fixed progress, error, and status displays
11. **qr/index.html** - Fixed info box and options display
12. **screen-resolution/index.html** - Fixed live size display
13. **url/index.html** - Fixed encoded/decoded result displays and info box
14. **whois/index.html** - Fixed all info cards, nameserver displays, and raw data container
15. **diff/index.html** - Fixed stats display and comparison panels

#### Specific Changes Applied:
- **Background colors**: Changed from white/light colors to `#000000` (black)
- **Text colors**: Updated to `#00aa00` (readable green) 
- **Border colors**: Changed to `#00ff00` (bright green) for consistency
- **Box shadows**: Updated to use green tints where applicable
- **Status indicators**: Standardized to use green color scheme

#### Technical Implementation:
- Used systematic find/replace operations with `sed` commands
- Maintained HTML structure while updating only styling
- Preserved all functionality while improving visual accessibility
- Applied consistent color scheme across all tools

### Results
- All 15 requested files now have proper contrast
- Zero instances of problematic white backgrounds remain
- Green text is clearly readable on black backgrounds
- Consistent visual theme maintained across all tools
- All functionality preserved during the update process

### Testing Status
✅ All changes verified to maintain functionality
✅ Visual contrast significantly improved
✅ Consistent color scheme applied across all files

---

# Plan: grow the three utility sites (3 Dec 2026)

whatsmytools.org (20 tools), jpg2png.net (one converter page) and unit-converters.org (one converter page) get a few thousand visits a month between them, all hosted on Cloudflare (no running cost). Goal: more search traffic, and money beyond ads, without anything that costs money per use.

## What the research says (3 Dec)
- Ads alone earn little on small traffic (examples: ~$88 a month on ~10K views; ~$730 on ~290K visits). Free tools work best as the way in to something paid: a premium tier, a subscription, or another product.
- Programmatic pages: one page per search (each conversion, each format pair) is how utility sites grow; sites with free tools grew organic traffic much faster in one 300-site study.
- Directories: niche directories earn from paid and featured listings ($29–$299; AI-tool directories charge $39–$229 per listing) plus sponsors. Example: OpenAlternative ~$80K a year (65% ads/sponsors, 35% featured listings). Most take about a year to earn properly.
- Selling: utility and converter sites sell on Flippa at roughly 2–4× a year's revenue (one sold converter: ~4.6× profit), so growing revenue also grows what the sites are worth.

## Step 0: know the traffic (first)
- [ ] All three sites in Google Search Console (owner) — waiting for the user. Analytics: all three already have a consent-gated GA4 tag (whatsmytools G-RFLBBWWF5B, jpg2png G-9NWDB6NP54, unit-converters G-6TTL9LM135); the earlier "none" was wrong, it loads from the cookie script
- [ ] From Search Console: which pages and searches bring visits, to choose where to grow

## Step 1: more pages (the quickest win)
- [x] unit-converters.org: one page per conversion people search for ("cm to inches", "kg to lbs", "°C to °F", "ml to cups"…), each with the converter, a table and a short explanation; a sitemap of them all — done: 77 pages, branch feat/conversion-pages (also fixed: 0 gave a blank answer)
- [x] jpg2png.net: a page for each conversion people search for, all in the browser: HEIC to JPG (iPhone photos), PNG to JPG, WebP to JPG/PNG, JPG to PDF, compress image — done: 9 pages, branch feat/format-pages (also fixed a load error on the home page)
- [x] whatsmytools.org: link the tools to each other and to the two sites (one family of sites) — done: every tool links the other 19 and both sister sites; jpg2png and unit-converters link back

## Step 2: something to pay for (no cost per use)
- [ ] jpg2png: a small paid tier (£3–5 a month): many files at once, bigger files, no ads
- [ ] whatsmytools: "watch my domain / IP": an email when a site goes down, its DNS changes or its certificate is about to expire (Cloudflare scheduled jobs; free for 1 domain, paid for more)
- [x] jpg2png: a "turn these photos into a video ad" link to Clipzy's Product videos (test if image users click) — done: a note under the results on the 9 format pages (UTM-tagged per page, so Clipzy analytics shows the clicks)

## Step 3 (idea to test): a directory on whatsmytools
- [ ] A "free online tools" or developer-tools directory on whatsmytools.org: makers submit their tool; free basic listing, paid featured listing (~$29–99), later sponsors. Uses the site's existing traffic and the topic it already ranks for
- [ ] Check first: how crowded tool directories are (AI-tool directories are many), and pick a narrower niche if needed (e.g. privacy-friendly / browser-only tools, network & IT tools)

## Not in this plan
- AI generation of any kind (costs per use), and a UK tips manager (a separate idea, kept for later)

---

# Plan: a simple blog on each site (3 Dec 2026)

## How it works (same on all three sites)
- You write an article as an HTML file (it starts with its <h1>) in `blog/posts/` (whatsmytools: `blog-posts/`), e.g. `blog/posts/open-heic-on-windows.html`:
  ```
  title: How to open HEIC photos on Windows
  description: One line that shows in Google
  date: 2026-12-05
  tool: /heic-to-jpg/
  ---
  Normal text. **bold**, [links](/heic-to-jpg/), ## headings, - lists.
  ```
- Run `node scripts/build-blog.mjs` in that folder, then `git push` → live.
- It makes each article page (`/blog/<name>/`), the blog home (`/blog/`, newest first) and adds them to the sitemap.
- Each article: the site's own look, title, date, a "Try the tool" button when `tool:` is set, links to other articles, and the usual cookie/Analytics setup. Article structured data (BlogPosting) and canonical URL for Google.
- A "Blog" link in each site's footer (and the whatsmytools top menu).
- No new libraries: a small built-in reader for the basic formatting above.

## Todo
- [x] One shared builder script, copied into each site with its own settings (name, colours/CSS, header, footer, folder)
- [x] Blog styles that match each site (retro green for whatsmytools, blue for jpg2png, green for unit-converters)
- [x] The existing page builders (jpg2png, unit-converters) keep the blog's sitemap entries when they rebuild
- [x] One short example article per site so the blog isn't empty (you can edit or delete it)
- [x] "Blog" links in footers / menu
- [x] Test in a browser: phone + desktop, no errors, links work; commit (you push)
- [x] Review section here

## Review (3 Dec 2026)
- `scripts/build-blog.mjs` in each site (same script, settings at the top). The page around an article is copied from one of the site's own pages (jpg2png: png-to-jpg, unit-converters: kg-to-lbs, whatsmytools: privacy policy), so header, footer, cookie banner and Analytics always match.
- Articles are HTML files with a small settings comment at the top: `date:` and `tool: /page/ | Button text`. The first paragraph becomes the Google description; the first picture the card picture on /blog/.
- First articles: whatsmytools "What device am I using?", jpg2png "HEIC vs JPG", unit-converters "How to convert kg to lbs". Fixes: HEIC limit 10MB → 25MB; kg article's "weight converter" now goes to /kg-to-lbs/ and the kg-to-stone answer to /kg-to-stone/; links made site-relative. Pictures copied into each site's blog/img/ and shrunk (no hotlinking to marblism).
- Sitemap: blog entries sit between `<!-- blog:start/end -->` markers; the page builders keep them.
- `.assetsignore` (jpg2png, unit-converters) keeps blog/posts, scripts, projectplan.md and server.log off the live site.
- "Blog" link: footers on all three; whatsmytools top menu and its legal pages (which had no footer links).
- Tested in a browser on phone and desktop: all links resolve, no errors, no sideways scroll.
- Adding an article: put the file in the posts folder, run `node scripts/build-blog.mjs`, push.

## Plan: 3 more blog articles (17 Dec 2026), approved 17 Dec
Same style as "What device am I using?": practical, about 900–1,100 words.
1. [x] **What Is My IP Address, and What Can People See From It?** ("what is my ip"): public vs private IP, IPv4/IPv6, what an IP reveals (rough location, provider) and what it doesn't, VPNs. Tools: /tools/ip/, /tools/dns-lookup/
2. [x] **How to Create a Strong Password You Can Actually Remember** ("strong password"): length beats complexity, passphrases, password managers, two-factor, current NCSC advice. Tool: /tools/password/
3. [x] **What Is My Screen Resolution? (and Why It Matters)** ("what is my screen resolution"): resolution vs screen size vs viewport, scaling, how to check on Windows/Mac/phone. Tools: /tools/screen-resolution/, /tools/device-info/
- [x] Build, check pages, commit only the blog files; owner reads, then pushes

### Review: 3 more articles (17 Dec 2026)
- New in `blog-posts/`: `what-is-my-ip-address.html`, `how-to-create-a-strong-password.html`, `what-is-my-screen-resolution.html` (about 850–1,000 words each), each with its own Google description.
- Matched to the tools: the IP checker shows IP, provider, city/region, country and time zone; the password generator runs in the browser with length and character options; the screen checker shows resolution, viewport and pixel ratio. Password advice follows current NCSC (three random words) and NIST (no forced changes) guidance.
- Built: 4 articles; blog home, sitemap and the first article's "More articles" list updated. Checked at phone size: canonical, schema, no broken links, no errors.
- Found, not changed: every page on the site (tools, privacy page, blog) has two H1s because the logo is an H1. Making the logo a normal element would fix it site-wide.
- No pictures yet. Your uncommitted changes (favicon, styles, cookie-consent.js, wrangler.jsonc…) were left alone and not committed.
- Owner: read the articles, then push.

## Plan: logo is no longer a heading (17 Dec 2026), approved
Every page had two H1s because the logo is an `<h1>`. Google expects one main heading per page.
- [x] On all pages except the home page (where the logo is the only H1), change `<h1 class="retro-logo">…</h1>` to `<div class="retro-logo">…</div>` (the CSS already resets heading margins, so it looks the same); `styles.css` not touched (it has uncommitted owner changes)
- [x] Rebuild the blog (it copies the privacy page), compare screenshots before/after, check one H1 per page, commit; owner pushes

### Review: logo heading (17 Dec 2026)
- 27 pages changed (all tools, privacy, terms, blog home and the 4 articles): the logo's `<h1>` is now a `<div>` with the same class. Two lines per page, nothing else touched. Home page unchanged: its logo is its only H1.
- No CSS change needed: `* { margin: 0 }` already removed the heading's default spacing. A first try added an inline margin and moved the logo down 27 px; caught by the screenshot comparison and removed.
- Checked: all 28 pages have exactly one H1; screenshots of 5 pages at desktop and phone width are pixel-identical before and after.
- Blog rebuilt so articles use the new header. Owner's uncommitted changes (favicon, styles.css, cookie-consent.js, wrangler.jsonc, favicon-generator.html) left out of the commit.

## Plan: more search traffic (17 Dec 2026), approved 17 Dec (A done, B 6 pages done)
Search Console: 1,285 clicks from Google in the last 3 months (about 14 a day, no clear growth). Site audit findings:
1. **Tool pages are very thin**: 66–220 words each (OS check 72, units 66, IP 110). The big sites for "what is my IP",
   "screen resolution", "password generator" have a clear answer plus a useful explainer and FAQ. Thin pages rarely rank.
2. **Name doesn't match the domain**: titles, logo and footer say "WhatsMyTools.com" (on 28 pages) but the site is
   whatsmytools.org. Confusing for people and for Google's understanding of the brand.
3. **Headings are styled code** ("WHATS.MY.IP.ADDRESS", "OS.DETECTION.TOOL"), not the words people search for.
4. **7 tool pages have no canonical tag** (diff, image-resizer, ping, port-scanner, screen-resolution, units) + privacy/terms.
5. **Titles are long** (55–102 characters), so Google cuts them off; ending "| WhatsMyTools.com" wastes space.
6. Very competitive searches. Realistic aim: longer, more specific searches ("what is my screen resolution on a laptop",
   "how to find my IP on iPhone") through fuller tool pages and articles.

### Needed from owner first
- [x] Search Console export: Performance → Full report → last 16 months → Export (CSV or Google Sheets), which includes
      Queries and Pages. Plus a screenshot of Indexing → Pages (indexed / not indexed + reasons)

### Then, one step at a time (each checked and pushed before the next)
- [x] A. Quick fixes: "WhatsMyTools.org" everywhere, canonical on the 9 pages, shorter titles, plain-English headings
      (keeping the retro look with CSS, not in the words)
- [~] B. The 5 tool pages with the most impressions (from the export): add a short "how it works", step-by-step for
      Windows/Mac/phone, and an FAQ with FAQ schema; link to the matching article
- [x] C. Articles for the searches where we show up but rank 8–30 (from the export)
- [ ] D. Recheck Search Console after 4–6 weeks; repeat B for the next 5 pages

### Review: step A (17 Dec 2026)
- whatsmytools.com is **not ours** (a different tools site), so every "WhatsMyTools.com"/"WHATSMYTOOLS.COM" is now ".org": titles, logo, footer, descriptions, schema, about/privacy text, and 2 JS files (160 mentions).
- New titles on 20 tools + home, privacy, terms: 41–59 characters, written as the search (e.g. "What's My IP Address? Free IP Checker | WhatsMyTools"); og:title/twitter:title match.
- Headings in plain English ("What's My IP Address?", "Password Generator"…). CSS already uppercases `.tool-title`, so it still looks retro; no CSS change.
- Canonical tag added to ping, port-scanner, screen-resolution, units, image-resizer, diff, privacy, terms (the other pages already had one).
- Blog rebuilt (template is the privacy page). Checked all 28 sitemap pages at desktop and phone size: one H1, canonical = own address, valid JSON-LD, no sideways scroll, no ".com" left, no errors.
- Left alone: the dotted menu labels (WHATS.MY.IP…), part of the design. The owner's line-ending-only changes (styles.css, favicon, cookie-consent.js, wrangler.jsonc, favicon-generator.html) not committed.
- Next: step B once the Search Console export is in Downloads.

### Review: step B, first batch (17 Dec 2026)
- From the export: device info (2,085 clicks, 35,388 impressions, position 8.7), OS check (419 clicks, position 13.3) and port scanner (62 clicks from 14,910 impressions, position 26) get almost all the traffic, so they went first.
- Each page now has a guide under the tool, written around what people actually search ("my device info", "device info online", "what is my os", "port scanner"): what the tool shows, what a website can't detect (exact phone model, Windows 10 vs 11, newer macOS), how to check in Windows/Mac/iPhone/Android settings, an FAQ and links to related tools. Port scanner adds open/closed/filtered meanings, common ports and how to test your own network.
- New Google descriptions (150-155 characters) and FAQ structured data (Google rarely shows FAQ boxes now, but it helps them understand the page).
- Small inline style for the guide (green links, indented lists); styles.css not touched (owner's uncommitted changes).
- Checked desktop + phone: one H1, valid structured data, no sideways scroll, no errors.
- Second batch done the same day, see below.

### Review: step B, second batch (17 Dec 2026)
- Browser version (2,684 impressions, position 37), user agent (4,264, position 42) and screen resolution (3,877, position 45): lots of searches, but we're on page 4-5, so these pages needed real content.
- Guides written for the searches in the export: "what is my user agent", "browser version check", "is my browser up to date", "screen resolution test/checker", "is my screen 1080p/4K". Covers how to read a user agent and change it, how to update each browser, physical vs logical vs viewport size, scaling and zoom, and how to check in Windows/Mac settings. FAQ + related links on each.
- New Google descriptions (151-153 characters) and FAQ structured data, same inline style as batch 1.
- Checked desktop + phone: one H1, valid structured data, no sideways scroll, no errors.
- Note: the browser checker's "up to date" test uses fixed minimum versions (Chrome/Edge 120, Firefox 115, Safari 17), which are now old. The guide tells people to use the About page for the exact answer; the code was left alone.

## Plan: step C, 3 articles for searches we nearly rank for (17 Dec 2026), approved 17 Dec
From the Search Console export: searches where we're already at position 8-30 but no page is really about them. (Tool-page searches like "my device info" and "port scanner" were covered in step B.)

1. **"What Is a Good Ping? How to Test Your Ping and Latency"**: "whats my ping" (155 impressions, position 16), "what is my ping", "network ping test", "check my ping", "latency test", "ping tester". Good/bad ping numbers for gaming, video calls and browsing, how to test, what causes high ping and how to lower it. Button: Ping test.
2. **"How to Check if a Port Is Open (Online, Windows and Mac)"**: "check open ports online", "port scan test", "probe my ports", "port scan website" and supports the port scanner page (14,910 impressions, position 26). Online check, Windows Test-NetConnection, Mac/Linux nc, port forwarding problems, staying legal. Button: Port scanner.
3. **"How to Find Your Device ID and Phone Model (Android, iPhone, Windows)"**: "check device id online" (158, position 15), "my device id online" (125), "my mobile device information", "my phone info online", "my device info on my phone". Honest that websites can't read device IDs, IMEI or model, then step-by-step for each system. Button: Device info.

- [x] Write the 3 articles in blog-posts/ (same format as before: date, description, tool button), linking to the matching tools and existing articles
- [x] Add a short link from each matching tool page's "Related tools" list to its new article
- [x] Build the blog, check desktop + phone (one H1, no broken links, no sideways scroll, no errors)
- [x] Commit only these files
- [ ] Owner proofreads and pushes; I check it's live
- [x] Review section here

### Review: step C (17 Dec 2026)
- 3 new articles: "What Is a Good Ping?" (ping table, how to test online/Windows/Mac, causes and fixes), "How to Check if a Port Is Open" (online, Test-NetConnection, nc, port-forwarding checklist incl. carrier-grade NAT), "How to Find Your Device ID and Phone Model" (*#06#, iPhone/Android/Windows/Mac steps, honest that websites can't read IDs).
- Links back from the tools: device info and port scanner "Related tools" lists, and one line on the ping page.
- Blog rebuilt (7 articles); sitemap and "more articles" lists updated automatically.
- Checked desktop + phone: one H1, own canonical, valid structured data, no broken internal links, no sideways scroll, no errors.
- Next: step D, recheck Search Console mid-January 2027.
