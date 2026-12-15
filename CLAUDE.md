# GVWG newsletter search: project context for Claude Code

## Goal
Full-text search across the Greater Vancouver Woodturners Guild newsletter archive
(about 248 issues, October 1999 onward). The PDFs are public, stored in the
ClubExpress (CE) Documents library and linked from the public Newsletters page:
https://gvwg.ca/content.aspx?page_id=22&club_id=182740&module_id=717502

## Architecture (decided)
1. `scripts/harvest.py`: parses the Newsletters page into `data/catalog.json`.
   The CE page is the source of truth. Links without a year in the title
   (e.g. site-menu items like "Gallery Tags") are skipped.
2. `scripts/extract.py`: downloads each new PDF from `https://gvwg.ca/docs.ashx?id=N`,
   extracts per-page text with PyMuPDF, OCRs pages with no text layer (Tesseract
   via PyMuPDF), writes `data/issues/<docid>.json`. Incremental; the committed JSON
   is the cache so OCR runs once per issue.
3. Next stage, not yet built: build a Pagefind index (Node API, custom records, one
   record per PDF page, URL `https://gvwg.ca/docs.ashx?id=N#page=P`, year filter)
   into `dist/`, plus a search page. Deploy to Cloudflare Workers static assets
   (not Cloudflare Pages; Cloudflare recommends Workers for new projects) via
   Cloudflare's wrangler GitHub Action, custom domain `search.gvwg.ca`. The gvwg.ca
   DNS is on Cloudflare; no CAA records. `site/_headers` should set
   `Content-Security-Policy: frame-ancestors https://gvwg.ca https://www.gvwg.ca`.
4. The search page is iframed into a CE custom page. Result links open PDFs in a
   new tab using the absolute `https://gvwg.ca/docs.ashx?id=N` form (CE's form for
   links from other websites).

## Key constraint discovered
CE's AWS load balancer (`Server: awselb/2.0`) returns HTTP 403 (bare "403 Forbidden"
page) for `docs.ashx` requests whose User-Agent does not look like a browser. The
Newsletters page accepts any client. Tested 2026-09-25 from the maintainer's home IP:
- `GVWG-newsletter-search/1.0 (+github URL)` alone: 403, same as on GitHub runners.
- The same identifier appended to a Chrome User-Agent string: 302 to a short-lived
  presigned S3 URL, then 200 PDF.

Decision (maintainer, 2026-09-25): send that hybrid User-Agent (see `common.py`)
for the club's own public documents, keeping our identifier on the end. CE support
was judged unlikely to help.
- GitHub runners also pass with the hybrid User-Agent (run 3, 2026-09-25), so the
  earlier runner 403 was the User-Agent rule, not an IP rule. Extraction runs in
  GitHub Actions (`extract.yml`, manual dispatch), which commits `data/` itself.
  The local environment below is kept as a fallback.
- Do not escalate further (proxies, browser automation, other header spoofing).
  If the hybrid User-Agent starts getting 403, stop and ask the maintainer.
  This rule is about getting past CE's download block. It does not cover the
  `publish-newsletter` skill, where Don, a CE admin, logs in himself and
  supervises Claude doing admin work in his own browser.
- Keep downloads throttled (REQUEST_DELAY_SECONDS = 2.0).
- Never store or link the S3 URLs; they expire within hours. Always use `docs.ashx`.

## Local environment (Windows 11, fallback)
- Git for Windows, Python 3.12, Tesseract (UB Mannheim build), VS Code.
- `TESSDATA_PREFIX=C:\Program Files\Tesseract-OCR\tessdata` (PyMuPDF needs the
  language data; OCR silently yields 0 OCR pages if this is wrong).
- Virtual environment at `.venv`. Run scripts with `.venv\Scripts\python` explicitly
  rather than activating, to avoid PowerShell execution-policy changes.
- Self-test (no network), from `scripts/`:
  `..\.venv\Scripts\python extract.py --pdf ..\tests\sample.pdf --id 999`
  expects `{'pages': 2, 'ocr_pages': 1}`; then delete `data\issues\999.json`.

## Status
- Repo created under the GVWG GitHub organization; harvest works (248 issues).
- Full extraction done (runs 4-5, 2026-09-25): all 248 issues, about 4,300 pages,
  7.4 MB of text. Even the 1999-2012 issues have text layers; only 50 pages in
  34 issues needed OCR (pasted-in images: letters, ads; quality varies).
- `extract.yml` runs an OCR self-test (`tests/sample.pdf`) before extracting;
  it passes on ubuntu-24.04 with apt Tesseract and no `TESSDATA_PREFIX`.
- `extract.py` syncs existing issue files with the catalog each run (relabels
  moved IDs, prunes unlinked IDs, max 10). Needed after Don corrected three
  2014 links that were off by one doc ID.
- `check.py` (runs after extraction, warnings only) flags likely wrong links:
  duplicate text, IDF-weighted match of the CE page's contents list, year on
  pages 1-2, month in the page-1 header. Tested 2026-09-25: no false positives
  on the archive beyond 3 hand-checked header misprints in `KNOWN_OK`; catches
  100/100 random wrong links and 217/237 simulated off-by-one links (misses are
  issues with no dated header and generic contents). Open finding: May 2022
  (1517877) links to a copy of the April 2021 PDF; Don to fix in CE.
- Search site built and tested locally (2026-09-25): `npm run build` indexes
  4,476 pages into `dist/` (about 4,600 files, 19 MB, none over 1 MB);
  `npm run serve` previews it at http://localhost:8765. `site/index.html` is a
  custom page on the Pagefind JS API (not the default UI), because the default
  UI ANDs selected filter values and each page has one year; the page sends a
  From/To year range as `{ year: { any: [...] } }` (Don's choice). Pagefind
  excerpts are not HTML-escaped, so the page rebuilds them keeping only text
  and `<mark>`.
- Letter-spaced headers ("T H E C I R C U L A R") left as is: collapsing them
  would make every recent page match "circular".
- Known viewer quirk: Edge and Chrome ignore `#page=N` for some PDFs (e.g.
  February 2023, 1517884: always lands partway down page 2). Tested with local
  variants: caused by the combination of pages 1 and 2 of that file; not page
  labels, tags, linearization, links, CE/S3 or new-tab. Not fixable on our side
  (the PDFs are CE's); the search page tells readers to use the page number shown.
- Local Node is 24 LTS (installed over an old Node 10 in
  `C:\Program Files (x86)\nodejs`). Python's http.server on this PC serves .js
  as text/plain (registry), which breaks Pagefind; use `npm run serve`.

- Deploy: `.github/workflows/deploy.yml` builds and runs `wrangler deploy`
  (`wrangler.jsonc`: assets-only Worker, custom domain `search.gvwg.ca`). It
  runs after every extraction run (`workflow_run`, because commits pushed with
  `GITHUB_TOKEN` do not trigger `push` workflows), on pushes to site code, or
  by hand. The deploy step is skipped with a warning until the
  `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` secrets exist.
- Live since 2026-09-25 (deploy run 36123916982): https://search.gvwg.ca serves
  4,612 assets; JS as text/javascript; `_headers` applied (frame-ancestors
  gvwg.ca and www.gvwg.ca, nosniff); scripted search against the live site
  matches local counts. The .pagefind WASM file has no Content-Type; harmless
  (fetched as data). Not yet tested: the page inside the CE iframe.
- Deploy token: account-owned ("Account API tokens"), named
  `github-deploy-newsletter-search`, "Edit Cloudflare Workers" template, zone
  policy narrowed to gvwg.ca, no expiry, no IP filter. It was enough for the
  custom domain (no DNS permission needed). Its account policy is broader than
  needed (KV, R2, Pages, Containers, etc.); trim later, one permission at a
  time with a test deploy after each.
- The Cloudflare account is still named "Dongamble.ca@gmail.com's Account";
  renaming it to GVWG is cosmetic but helps a successor.
- `extract.yml` runs daily (11:17 UTC). The repo is public, so GitHub pauses the
  schedule after 60 days without repository activity; re-enable in Actions.
- Cloudflare ownership (decided 2026-09-25): the account currently uses Don's
  personal email. Chosen fix (option 2): a second GVWG officer is added as a
  Super Administrator with their own login and 2FA; no shared login (a shared
  M365 mailbox login was tried; shared 2FA was the obstacle). No second
  officer yet: Don is the only admin until he trains someone.
  Open question: who is the registrant contact for gvwg.ca at the registrar.

- Decided 2026-09-25: link to https://search.gvwg.ca from gvwg.ca rather than
  iframe it (simpler, no dependence on CE's editor allowing iframes, better on
  phones). The search page carries a GVWG header (logo copied into `site/`,
  colours/font from gvwg.ca) and a link back to the Newsletters page. The
  `frame-ancestors` header stays, so an iframe on gvwg.ca remains possible.
- Search banner for the CE Newsletters page: `ce/search-banner.html` (paste
  into a CE HTML widget). CE wraps every page in one ASP.NET `<form>`, so the
  banner uses inline handlers to go to `search.gvwg.ca/?q=...`, not a nested
  form. The search page reads `?q=&from=&to=`, keeps the URL in step, and has
  a "Back to gvwg.ca Newsletters" link. Tested 2026-09-25 in a mock
  CE form via headless Edge (real Enter key and click; CE form not posted).
  The banner is live, and the served Newsletters page still contains its
  `onkeydown`/`onclick` handlers (checked 2026-09-25), so CE's editor keeps
  them. Enter on the live page not yet tried.

- Publish rehearsal (2026-09-25). A dummy December 2026 issue (doc 1821788,
  `tests/make_dummy_issue.py`) was taken through the whole `publish-newsletter`
  skill to live and then undone: Newsletters page version 47 published and
  reverted to 46, News article created and deleted, uploaded cover graphic
  deleted from Web Graphics. `--verify` passed while it was live and the
  cover link returned a 200 PDF. The skill's "CE screen notes" now record the
  real click paths. Three gaps it exposed, all fixed in `publish_prep.py`:
  CE requires a Summary (club convention is just the issue name);
  `news-body.html` was missing CE's `contenteditable` attributes and the
  leading/trailing `<br>`; and the home-page feed card's thumbnail comes from
  the article's separate **Share Image** field, not the body image. Two things
  the skill cannot do unaided: the image upload's Browse control sits in an
  iframe (the maintainer picks the file), and the News article record must be
  saved before its body editor exists, so it is briefly live and empty.
  Open question: the feed crops to landscape, so a portrait page-1 render is
  centre-cropped; real issues use a photo from inside the issue instead.

- Publishing help (2026-09-25, not yet used for a real issue). Goal: the
  editor only uploads the PDF to CE; Don does the rest with Claude Code in
  Chrome (`claude --chrome`) via the `publish-newsletter` skill
  (`.claude/skills/`), approving each Publish. `scripts/publish_prep.py --id N`
  reads the PDF's CONTENTS box (page 2, titles paired with page numbers by
  position) and the month from the running headers (page 1 carries hidden
  leftover text from an older issue), and writes the Newsletters page entry,
  the News article body and a page-1 cover JPG to `out/publish/N/` (ignored by
  git). `--verify` re-reads the live Newsletters page with harvest.py's parser.
  The skill passes the CE document title (read in the admin screens; the
  public `docs.ashx` only reveals the uploaded filename) as `--title`, so the
  editor's title becomes the link text and headline; the script rejects a
  title with no month and year, and warns if its month differs from the PDF.
  Tested on the 12 newest issues: April, June and September 2026 match the
  typed lists; May 2026 has one fuller title from the PDF; issues before April
  2026 use older layouts and are rejected with a message. CE facts from Don:
  the Newsletters page is edited as a new page version, then published; the
  cover image is uploaded while creating the image link to the PDF; the
  article's author line does not matter. Cowork was considered (2026-09-25):
  its sandbox has no internet, and the docs list no Windows support or Pro
  side panel yet; revisit by moving `publish_prep.py` into a GitHub Action.

- Link-check alerts (2026-09-25): `check.py --github` (in `extract.yml`) calls
  `alerts.py`, which opens one GitHub issue per flagged doc ID (label
  `link-check`, hidden marker `<!-- link-check-id: N -->`). Never repeats: any
  existing issue for the ID, open or closed, suppresses a new one. Closes open
  issues whose ID is no longer flagged (skipped if under 90% of the catalog was
  checked). Duplicate twins fold into the partner's issue. Tested with a fake
  gh for all rules; `--dry-run` previews.
- Pricing checked 2026-09-25 against vendor docs: GitHub Actions is free for
  public repos on standard runners (private: 2,000 min/month on the org Free
  plan). Cloudflare Workers static-asset requests are "free and unlimited" with
  no storage charge; limits 20,000 files and 25 MiB per file (we use about
  4,600 files, none over 1 MB). A Workers Custom Domain generates an "Advanced
  Certificate"; Cloudflare's docs do not state its price. Evidence suggests no
  charge, but confirm in Cloudflare Billing (no subscriptions, $0).
- GitHub org `gvwg` has one member and owner (flyfisher604): same single-person
  risk as Cloudflare; add the second officer as an org owner too.

## Planned redesign: newsletters.gvwg.ca (decided 2026-09-25, not built)
Why: publishing via Claude in Chrome (the `publish-newsletter` skill) works
but is too slow. New goal: the editor only uploads the PDF to the CE
Newsletters folder; the newsletter list and search update themselves. The
News post stays manual.

Decided by Don:
- Domain `newsletters.gvwg.ca`. Landing page = the search box at the top
  (like the CE Newsletters page banner) with the chronological issue list
  below (link + contents bullets, newest first). Searching goes to
  `newsletters.gvwg.ca/search` and works as search.gvwg.ca does today.
- The list is auto-built and hosted on Cloudflare with search (same build
  and deploy). Bootstrapped once from the current CE Newsletters page
  (`data/catalog.json` titles and contents).
- New uploads to the CE Newsletters folder update the list and search.

Facts established 2026-09-25 (anonymous, same User-Agent, no extra headers):
- Public Document Library: https://gvwg.ca/content.aspx?page_id=86&club_id=182740.
  Newsletters folder id `216109`. Its document list comes from
  `/handlers/documenthandler.ashx?cat_id=216109`, which returns 200 only
  with the session cookie set by first loading page_id=86 (404 without).
  Markup per document: `loadDetails(this,"<docid>")'>Title</div>`,
  newest first.
- Folder = 251 docs: all 248 on the CE page, plus 1685423 "January 2026 GVWG
  Newsletter" (missing from the CE page; looks like an oversight), 1518566
  "2020.04.April.pdf", and 1821788 (Dummy). 235 folder titles are bare
  filenames, so known issues keep their catalog titles.
- 1518566 is an earlier 26-page version of March/April 2020 (1517855, 30
  pages): same contents list minus "Demo Day with Nick Agar", 88% text
  similarity. Recommend excluding it.

Planned build (to refine with Don, see open questions):
1. `harvest.py` reads the folder instead of the CE page; `catalog.json`
   becomes the committed record. New IDs: title from CE, contents from the
   PDF via `publish_prep.py`'s reader (template since April 2026); if that
   fails, open a GitHub issue and take the list from an override file.
2. An exclusion list in the repo for folder documents not to publish.
3. `build.mjs` generates the landing page; search moves to `/search`.
4. Worker custom domain `newsletters.gvwg.ca`; `_headers` frame-ancestors
   unchanged.
5. `extract.yml` runs more often so an upload appears the same day.
6. CE Newsletters page becomes the banner plus a link; banner searches go to
   `newsletters.gvwg.ca/search?q=`. `ce/search-banner.html` updated.
7. `publish-newsletter` skill cut back to the News post (step 4), or
   replaced by a copy-and-paste kit from `publish_prep.py`.

Answered by Don (2026-09-25):
- search.gvwg.ca is retired, not redirected (it had been public only a few
  hours). Cut over in this order so nothing points at a dead address: deploy
  newsletters.gvwg.ca, update the CE banner (live now, pointing at
  search.gvwg.ca) and README, then remove the search.gvwg.ca custom domain
  from the Worker.
- Landing list grouped by year, with year jump links at the top and recent
  years expanded.
- Title rule: the CE title wins only if it has a month and year and is not
  a bare filename; otherwise keep the catalog title. (Changes 3 today, e.g.
  "October 2025 GVWG Newsletter" becomes CE's "October 2025".)
- CE Newsletters menu item points straight at newsletters.gvwg.ca, if CE
  menus allow external links (not yet checked). Fallback: keep the CE page
  as the banner plus a link.
- Publish January 2026 (1685423). Exclude 1518566 (earlier version of
  March/April 2020). The Dummy issue (1821788) stays in the Newsletters
  folder for now, so it goes on the exclusion list until Don moves it.
- `extract.yml` runs every 3 hours.
- A document removed from the folder is removed from the site, keeping the
  existing prune guard (more than 10 removals in one run: stop and warn).

- Subdomain (2026-09-26): a general `info.gvwg.ca` with `/newsletters/`
  paths was considered, for a possible later site search or knowledge base.
  Rejected: keep the scope to newsletters; any later service gets its own
  subdomain (a cross-origin search of our index would need a CORS header).

All design questions answered; ready to build.

- Step 1 (branch `newsletters-domain`, 2026-09-26): search moved to
  `newsletters.gvwg.ca/search` before the rest of the redesign, so the CE
  Newsletters page keeps working unchanged. `site/index.html` is now
  `site/search.html` (Workers serves it at `/search`); `build.mjs` also copies
  it to `/` until the issue list exists. The Worker serves both domains;
  `ce/search-banner.html` points at `newsletters.gvwg.ca/search?q=`. Tested
  locally in headless Edge via CDP (no virtual time, so Pagefind works):
  `/search?q=hollowing` 729 pages, with 2020-2022 range 86, `/?q=` same.
  Deployed 2026-09-26 (run 36266489211): Wrangler created the
  newsletters.gvwg.ca custom domain; live `/search` and `/` 200,
  `/search.html` 307 to `/search`, `_headers` applied, live searches match
  the local counts; search.gvwg.ca still serves.
- Banner repasted in CE (2026-09-26): the live Newsletters page carries
  `onkeydown`/`onclick` handlers pointing at `newsletters.gvwg.ca/search`
  and no search.gvwg.ca references. `search.gvwg.ca` removed from
  `wrangler.jsonc` and README. Don tested Enter and the Search button
  on the live page: both open newsletters.gvwg.ca/search with results.
  Deploy run 36267061778: Wrangler removed the search.gvwg.ca custom domain
  and its DNS record (NXDOMAIN at 1.1.1.1); newsletters.gvwg.ca / and
  /search still 200.

- Step 2 (branch `newsletters-list`, 2026-09-26, not yet merged): the folder
  is the source of truth. `harvest.py` reads it (raw listing in
  `data/folder.json`), merges into `catalog.json` (title rule, prune guard of
  10) and keeps the 248 CE-page contents lists (`contents_source: ce`;
  `--bootstrap` re-copies from the live page and copied 0: page and catalog
  agreed). `data/overrides.json`: exclude (1518566, 1821788), titles,
  contents. New issues get contents from the PDF via `scripts/toc.py`
  (layout reader for the April 2026 CONTENTS box, then a layout-independent
  text reader; >= 3 entries, ascending pages). `toc.py --score` vs the CE
  lists: 0.74 of entries found overall, 0.74-0.98 per year 2011-2025, weak
  before 2009 (text reader only; hand-edited CE lists cap it below 1.0).
  January 2026 (1685423) extracted locally: 13 entries, exact match with
  page 2. `alerts.py` generalised: labels `link-check`, `contents` (extracted
  issue with no list), `untitled` (folder document with no year), same
  once-only rules; tested with a fake gh. `extract.yml` every 3 hours and
  calls `deploy.yml` (now `workflow_call`, no `workflow_run`) only when it
  committed. Not yet tested: the workflows on GitHub (YAML parses locally).

- Step 3 (same branch, 2026-09-26): issue list at `/`. `site/index.html` is a
  template; `build.mjs` fills its `build:` markers. Don's choices: one card
  per issue (page-1 thumbnail left, contents right, long lists in two
  columns on wide screens), years as fold-out sections (two newest open,
  Expand/Collapse all), year jump links, and one From/To year range in the
  search panel that filters the list and is passed to `/search`. Not
  chosen: sort toggle, filter-as-you-type box, page counts. Shared CSS in
  `site/site.css`; search page's back link now goes to `/`. Thumbnails:
  `extract.py` writes `data/thumbs/<id>.jpg` (240 px, JPEG q70, about 14 KB,
  about 3.5 MB for the archive) and backfills missing ones by downloading
  the PDF again. Checked in headless Edge at 1200 px and, via CDP device
  emulation, at 390 px (no horizontal scroll).
  Backfill done locally: 249 thumbnails, 3.9 MB. Search result cards show
  the issue cover too (Pagefind meta.image). Back-to-top button on both
  pages (site/site.js), tested at 390 px via CDP.

- Back link (site.js): history.back() when the referrer is gvwg.ca or this
  site ("‹ Back to GVWG" / "‹ Back"), else a plain link ("‹ Back to GVWG
  home" on the list, "‹ All newsletters" on search). CE sends
  `Referrer-Policy: no-referrer` plus `<meta name="referrer" content="always">`;
  the meta wins (tested from the Contact Us page). A CE menu item opening
  in a new tab would leave no history (falls back to GVWG home).
- Merged `newsletters-list` into main and deployed 2026-09-27 (deploy run
  36284335402): live `/` serves the list (249 cards), thumbnails, site.css,
  site.js; headers intact. Manual extraction run 36284391599 on GitHub:
  folder harvest 249 from 251, nothing new, no commit, deploy job skipped
  as designed, no new alert issues.
- End-to-end test 2026-09-27: the dummy December 2026 issue (1821788) was
  taken off the exclude list (no catalog entry, issue file or thumbnail
  existed) and extraction run 36284664496 (manual, blank limit: the same
  steps as the schedule) harvested it, read 7 contents entries from the PDF
  (layout reader), made its thumbnail, committed (run 13), and its deploy
  job (deploy.yml via workflow_call) published 250 issues. Live list shows
  it first in 2026 with cover and contents; live search finds it. The
  Removal test: Don hid the dummy in the Document Library; run 36285118668
  dropped it from folder.json and catalog.json, deleted its issue file and
  thumbnail, committed (run 14) and redeployed. Live: not in the list (2026
  back to 7), /thumbs/1821788.jpg 404, search finds none of its text.
- A file replaced in CE under the same doc ID is NOT picked up
  (extracted IDs are skipped). docs.ashx 302s to an S3 object named
  <uploaded filename>_<random digits>.pdf; a replacement probably gets a new
  name (inference, untested). The CE details page shows only Date Created
  and a size rounded to 0.1 MB. Decided (Don, 2026-09-27): manual only.
  Upload a correction as a new document and hide the old one (automatic),
  or replace the file and run Extract newsletters with "Re-extract doc ID"
  (workflow input `force`, = extract.py --force). A forced run also
  refreshes a contents list whose source is pdf (ce/override kept).
- Fixed: the search page's More results button showed even with every
  result on screen (`#more` display:block overrode `hidden`).
- deploy.yml uses cloudflare/wrangler-action@v4 (Node 24) since 2026-12-15;
  v3 targeted the deprecated Node 20. Wrangler itself stays pinned.

- `publish-newsletter` skill deprecated 2026-09-27 (Don: too painful via
  Claude in Chrome); moved to `archive/publish-newsletter-skill/` so Claude
  Code no longer offers it. The News post stays manual; `publish_prep.py`
  still prepares its body and cover. Revisit only with a way that does not
  need Claude in Chrome.

- Cut over (checked 2026-09-27): the gvwg.ca menu item Resources >
  Newsletters links to `https://newsletters.gvwg.ca/` (same window, no
  `target`). The old CE Newsletters page (page_id=22, module_id=717502) is in
  no menu but still exists, so bookmarks can reach it; an anonymous request
  redirects to the CE login page. Don is fine with this for now.
- Width (2026-09-27, measured in headless Edge at 390-2560 px): gvwg.ca's
  light blue column (`#content_column`, #4298cc) is capped at 100rem and
  centred, body `#02385a` either side; header and footer full width. The
  club's own `clubs/182740/css/custom.css` (Don's) also caps it at 900px
  for windows up to 1024px, so between about 915 and 1024px navy sidebars
  appear, then at 1025 the column jumps to full width. Content fills the
  column. `site.css` copies all of this (boxes match to the pixel from 900 to
  2560), plus header rows (80 + 70px, 40px menu items) and the current menu
  item in #113d57 (`aria-current`). Readability in the wide column: three
  contents columns from 90rem, excerpts and intro capped at 80ch. Not copied:
  CE's light blue bottom bar (Home | Contact Us | Copyright | Terms |
  Privacy | Powered By ClubExpress) and the Member Login link.
- CE mobile layout (found 2026-09-27; explains CE pages, e.g. forums, that
  look different on phones but cannot be recreated by narrowing a PC
  window): CE picks the layout on the server from the User-Agent. For a
  phone UA (iPhone and Android tested) the HTML sets `isMobileDevice = True`,
  wraps the page in `#mobile_layout_wrapper` instead of `#layout_wrapper`,
  and adds `/css/mobile.css`, a viewport meta tag, mobile page tools and a
  bottom toolbar. Then plain CSS in `css/layout/99/layout.css`
  (`@media (max-width: 768px) #mobile_layout_wrapper ...`) shows the
  three-bar `.menutoggle` and hides the menu; opened, the items stack full
  width. Separately, on desktop HTML a jQuery `resize` handler in
  `script/layouts/99/layout.js` collapses the menu after the window is
  resized to <= 768 (not on load). To reproduce on a PC: probably browser
  dev tools device mode with a phone preset, which sends a phone UA, then
  reload (inference, not tried). In
  headless Edge via CDP, `Network.setUserAgentOverride` needs
  `Network.enable` first, or the page is fetched with the desktop UA.
- Ours: same three-bar menu at 768px and below, by width only (a static
  site cannot see the UA). Button is in the HTML; a head script sets
  `html.js` so it starts closed without a flash; `site.js` toggles it.
  Without JavaScript the menu stays visible.
- Year jump links: at 768px and below the list page swaps them (186-218px
  tall on phones) for a "Go to year" dropdown built by the page script;
  without JavaScript the links stay. It follows the From/To range.
- Deployed 2026-09-27 (commit 9f01ebc, deploy run 36335921787): live checks
  in headless Edge matched local (phone menu at 390/768, none at 769/1200,
  no-JS fallback, "hollowing" 734 pages, 1600px column at 1920). Not yet
  checked on a real phone after deploy.
- Local build glitch (2026-09-27, once): `npm run build` left several
  `dist/pagefind/` files at zero bytes (search then fails with "Failed to
  load Pagefind metadata"); an immediate rebuild was clean. Cause not
  confirmed; the repo is in OneDrive, so sync is a suspect. If local search
  breaks, check `find dist -type f -size 0` and rebuild. CI builds run
  outside OneDrive, so probably unaffected (inference, not checked).

- Contents and hyphen fix (branch `fix-contents-hyphens`, 2026-11-27):
  November 2026 (1857364) got three letter-spaced running headers as its
  contents. Causes: the layout reader gave up because one entry's page
  number shared a block with its title ("5\nTitle") and a caption sat
  below the box; the text reader then read "...2 0 2 6" as title + page 6.
  Fixed in `toc.py` (split number blocks, end the box at trailing text,
  reject letter-spaced/over-long titles and all-one-page lists, so junk
  now raises the `contents` alert). Also: soft hyphens (U+00AD + newline)
  were deleted before the hyphen re-join, leaving "Wood\nturning" in the
  indexed text; 970 words in 16 issues (2010, 2011, 2026) re-joined by a
  local `--all` re-extract (OCR pages kept from CI's Tesseract output, as
  local Tesseract differs). `extract.py` now visits the Document Library
  (page_id=86) instead of the retired Newsletters page (404 since the
  cut-over), and prints UTF-8 (a U+2044 title crashed a redirected local run).
  Tested: layout reader matches all 6 April-November 2026 lists exactly;
  `toc.py --score` unchanged except 2 junk 2026 reads gone; check.py only the
  known May 2022 finding; live vs local search counts equal or higher.

- Folder read retry (2026-12-15): a scheduled run failed because CE answered
  the folder request with HTTP 200 but no documents; a rerun was fine (cause
  unknown, the response was not logged). `harvest.py` now reads the folder up
  to 3 times (30 s, then 60 s apart, new session each time), also on HTTP
  errors such as 404, never on 403/429, and logs what CE sent.
- GitHub does not keep the 3-hour schedule: over 100 scheduled runs to
  2026-12-15 the median gap was 9 hours, the longest 26. Run Extract
  newsletters by hand after an upload if it matters.

## Next steps
1. Don: check the search site on desktop and phone (headless Edge could not
   verify: its fast-forwarded time trips Pagefind's worker timeout).
2. Don: train and add a second Cloudflare Super Administrator.
3. Later: trim the deploy token's account permissions; rename the Cloudflare
   account; check the gvwg.ca registrant contact.

## Working with the maintainer (Don)
- Retired IT Director, 40+ years in development, architecture and infrastructure.
  Engage as a peer. Concise by default.
- Challenge assumptions that drift from best practice; do not simply agree.
- Always distinguish documented facts from inference, and never guess.
- Test before claiming something works; say plainly what was not tested.
- Communications written for others: plain professional prose, no em dashes.
- Volunteer maintainability matters: prefer simple, documented, low-maintenance
  choices, owned by GVWG accounts rather than personal ones.
