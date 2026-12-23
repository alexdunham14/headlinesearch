# Headline Search

Live at https://newsheadlinesearch.com (headlinesearch.alexdunham14.workers.dev also serves it).

Every news headline GDELT has seen since October 2019, searchable by word or by
substring, with a date range and a source-domain filter. About 325 million
rows (September 2026, growing by four million a month) from the GDELT Global
Knowledge Graph (GKG), which has carried page titles since September 2019. For the person who wants to know when a phrase first
turned up in the news, or what a particular outlet headlined that week.
Since 2026-09-15 it also holds the headlines of news feeds and blogs this
project collects itself, which a visitor can include (see "The three together").

## What it does

- A page with one search box, a word/substring toggle, a newest/oldest-first
  toggle, a date range, a source box and a plain list of results: the
  headline as text (so it can be copied), the date, and the source as a
  link to the article, with the matched words marked. A page is a hundred
  distinct stories: copies of a headline (a story on many sites, or on one
  site's many local editions, with or without the site's own label after a
  pipe or a dash) collapse into one line with a count and "+3 more", which
  opens the other sites that carried it, each linked to its own copy. The
  source box suggests sites as you type (from a table of every site with
  its article count), a chosen site becomes a chip with an × to remove it,
  up to ten can be chosen and are searched together, and a source with an
  empty search box lists everything from that site; "Clear all filters"
  puts every filter back. A month in the count can be clicked to narrow
  the search. A sources page lists every site by first letter, with its
  article count and the first and last day it covers, and finds sites by
  part of a name. The page says what is loaded (first and last day, row
  count, number of sources). The URL carries the query so a search can be
  linked to, and with `view=chart` the page opens on the chart alone, first
  under the title, with a link to the full search; a month clicked there
  opens the full search narrowed to it. The compare page has the same
  view. Beside every chart, "Linkable chart" is that link. Since 2026-12-23
  that view is the chart, a line of its numbers and the link to the full page;
  what the numbers count, and the list, are folded under "More information".
- Search covers the whole corpus (English-language GKG files, 2019-10-01 to
  yesterday). Word search matches whole words, ignoring case and accents
  ("el nino" finds "El Niño" and "El Nino"; the corpus spells it both ways
  about equally), and answers
  in a second or two for any word or combination of words over the whole
  range, with or without a source, from an inverted index rather than a
  scan. Substring search matches any run of characters and is usually as
  quick when the pattern contains four or more letters or digits in a row;
  otherwise it scans and can hit the 20-second limit over the whole archive,
  in which case the page says so and offers whole-word search or the last
  twelve months instead. Counting matches by month runs in twelve-month
  windows and draws the chart as they arrive, about a second a window, and
  gives three counts a month: stories (a headline's first appearance
  anywhere in a week), outlets (its first appearance on each site) and
  articles (every page), so that a story copied to a hundred pages of one
  radio group is one story and one outlet, and a wire story on three
  hundred local sites is one story and three hundred outlets. The three
  mean the same whatever the source filter (on one site, stories are the
  headlines that site had first). The chart shows one measure, chosen under
  it: as bars of counts, or as a line of its share of all the headlines
  that month (with sources chosen, of those sources' headlines), drawn as
  the compare page draws its lines, with a percentage axis, the narrowed
  months shaded and a month's numbers on hover or tap; the note and the
  table give all three.
- Compare mode (`/compare`): up to six terms on one chart, month by month.
  Each term is a whole-word search, with OR between alternatives (`congo OR
  drc`) and, optionally, sources (`gaza site:bbc.com`, `gaza
  site:bbc.com,nytimes.com`, or `site:bbc.com` alone for everything from
  it). The lines show stories, outlets or articles, as counts or as a
  share of all the headlines GDELT collected that month (for a term with
  sources, of those sources' headlines), over a date range; a hover gives
  the month's numbers; a table gives the same; the URL carries all of it;
  and the chart can be saved as an image with the URL on it. The same OR
  works in the search box, so a series can be clicked through to its
  headlines. The search page's "Compare to other terms" button carries its
  term, sources, measure, scale and dates across.
- The database is fed by a scheduled ingest that reads GDELT's master file
  list, downloads new GKG files, keeps only date, source, URL and title,
  flags each row as a story, an outlet's copy or a repeat, and inserts
  them. It is idempotent and resumable: re-running never duplicates rows
  and never re-downloads a file it has already processed.
- The extracted rows are also written to R2 as gzipped TSV, one object per GKG
  file. That is the archive. The database can be rebuilt from it with one SQL
  statement, and it is the fallback if GDELT goes away.
- Users cannot run arbitrary SQL. The Worker builds every query from a fixed
  template with bound parameters, the database user is read-only with a query
  timeout and a row cap, and each visitor is rate limited.

Out of scope: the translated (non-English) GKG files, GDELT's themes,
locations, tone and other columns, article bodies, ranking by relevance.
If GDELT stops publishing, the site keeps serving what it has and this
project is finished.

## How it works

Three pieces, in three places.

1. **`scripts/ingest.py`** (stdlib Python) runs on the database server from a
   systemd timer. It fetches `masterfilelist.txt`, works out which GKG files
   the database has not seen, and for each one: downloads the zip, checks the
   MD5 from the master list, pulls the four fields out of the 27-column TSV,
   writes the rows to R2 (`headlines/YYYY/MM/DD/<ts>.tsv.gz`) and inserts them
   into ClickHouse. The `files` table records what has been done.
   `--from-dir` reads zips already on disk instead of downloading.
2. **ClickHouse** on a small VPS (`server/`). One table, `headlines`, ordered by
   time, with a text index (ClickHouse's inverted index) over the lowercased
   titles, a bloom-filter skip index over the source domain, and a projection
   ordered by source (`scripts/schema.sql` explains them); beside it
   `sources`, a row per site with its article count and first and last
   headline, kept by a materialized view on every insert (86,737 sites on
   2026-09-12). A read-only `search` user, reachable only from the Worker,
   with eight queries at once and an hourly quota (20,000 queries, 7,200 s
   of query time; raised on 2026-09-14 from four and 1,800 s after a shared
   compare link on 2026-09-12 brought 1,772 queries in an hour, 390 of them
   refused at the old cap; since 2026-12-13 the Worker asks again for up to
   twelve seconds when the slots are taken, because a burst of 48 ordinary
   searches still had 40 of them refused). `server/setup.sh` turns a fresh Debian box
   into this.
3. **The site** on Cloudflare Workers: `index.html`, `styles.css`, `app.js`
   as static assets, `compare.html` and `compare.js` for compare mode,
   `lines.js` for the line chart (compare mode's, and the search page's
   chart as a share),
   `sources.html` and `sources.js` for the sources page, `robots.txt`
   (since 2026-09-14: crawlers may read the site but not `/?domain=`, the
   sources page's link for each site, which Googlebot was rendering site by
   site, hundreds of uncached queries a day), and `worker.js`
   for `/api/search`, `/api/count`, `/api/totals`, `/api/sources` and
   `/api/stats`, which validate the parameters, build a parameterised
   ClickHouse query, cache the answer at the edge (an hour for searches and
   stats, a day for counts and source lists) and rate-limit by IP (120 a
   minute; a search with its chart is eight requests, and the page retries
   windows that were refused once the minute has turned). The pages are
   in the browser's own font with the least CSS that lays them out for a
   phone first.

Search returns a page of 100 distinct headlines, newest first or oldest
first (`sort=oldest`). The database returns rows, one per article URL, and
the Worker collapses identical titles: it reads a hundred rows and, when
fewer than half of them were distinct (a story copied to a hundred local
radio-station pages, say), up to a thousand, then keeps the first hundred
distinct titles with a count of copies and of sites for each. The collapse
is in the Worker rather than the query because `LIMIT 1 BY title` makes
ClickHouse read the title of every candidate row instead of the final
hundred, five to twenty times slower on a common word (measured
2026-09-11). The next page continues from where this one stopped, given as
`before=20260911183000&skip=7` (oldest-first: `after=`): the timestamp of
the last row used and how many rows at that timestamp were already shown,
since GDELT's timestamps are fifteen-minute batches shared by many rows.
Unlike a row offset, page fifty costs the same as page one, and rows
inserted between two page loads do not shift the pages. Either direction
reads from its end of the table and stops at the limit, so they cost the
same. Stats is the first and last timestamp, the row count and the number of
sources, which the page shows so nobody searches for 2020 while only 2025
is loaded. Sources (`/api/sources?q=bb`, `?letter=b`) is the typeahead and
the sources page: the sites whose name contains the text, those starting
with it first and then the biggest, twelve of them; or every site starting
with a letter in name order (7,200 for the biggest letter), both
milliseconds from the `sources` table.
Count returns matches per month for a date range, with a 20 second budget,
and says so when it ran out. The page asks for twelve-month windows, newest
first, and draws the chart as they arrive, about a second a window since
the text index (a common word over the whole archive took minutes before
it); each window is cached at the edge for a day. Both modes
lower-case the query.

Word mode requires every word to be present as a whole token (split on
anything that is not a letter or digit), compared after folding: lowercased,
accents stripped, ł ø đ ß æ œ and the like mapped to ASCII, as Postgres's
unaccent would. Substring mode requires the exact character sequence, case
aside. Both are answered by a text index: per data part, a dictionary of
every token in the folded titles and, for each token, a
compressed bitmap of the rows that contain it, the same structure as a
Postgres GIN index. A word search intersects the bitmaps of its words and
reads only the rows that survive, so "raleigh charter" (41 matches among 325
million rows, both words common on their own) costs its two posting lists
rather than a scan. Common terms are cheap for the other reason too: reads go
newest-first (or oldest-first) and stop at the limit. A substring search
adds, for each run of four or more letters or digits in the pattern, a lookup
of the dictionary for the tokens containing that run, and the bitmaps of
those tokens narrow the read before the exact pattern is checked.

OR between alternatives (`congo OR drc`, `el nino OR la nina`; upper case,
on its own) makes a word search match headlines with any of them. Single
words become one `hasAnyTokens` over the folded title; phrases become
`hasAllTokens` per alternative joined by OR, which the text index also
answers from its posting lists (measured 2026-09-12 over one year: "el nino
OR la nina" read 1,038 of 5,142 granules, 0.3 s; "congo OR drc" 0.8 s).
Substring mode takes OR literally. At most eight alternatives of eight
words.

**Compare mode** is the month chart for several terms at once, and asks the
database for nothing new: each series is the same `/api/count` in the same
twelve-month windows as the single chart, so the two share the edge cache,
and the denominator for a share is `/api/totals`, the three counts a month
with no term (about a second a window over the whole crawl, 0.04 s for one
source through the projection), cached a day like the counts. The page
fetches three windows at a time, newest first, and draws the lines as they
arrive. The share is of the same measure: stories against all stories that
month, an outlet's articles against that outlet's articles. Its caveat is
on the page: GDELT's set of sources is not constant (15 million rows in
2019, 53 million in 2020, 42 million in 2025), so a share across years is
against a changing base, and a term's share of one source's headlines is
the steadier comparison. The search page's chart has the same share since
2026-09-15: with the scale set to share it asks for `/api/totals` beside
each window's count, one request at a time, and keeps the totals per set of
sources while the page is open, so switching the scale back and forth or
searching another term on the same sources asks for them once. As a share
that chart is a line, not bars, from the same `lines.js` as compare's (a
click with a mouse narrows to a month; a tap shows its numbers). The image is the chart's SVG drawn again on white
with the series, their totals and the page's URL, rasterised in the
browser.

Until 2026-09-11 the same job was done by two bloom-filter skip indexes (one
per granule of 8192 rows, about an hour of news, over the words and one over
the trigrams). Those can only say that an hour certainly lacks a word, and
can only intersect two words at the level of an hour, so a rare combination
of common words ("raleigh charter", "kenny felder") left most of the archive
to scan and timed out. The text index replaced them; the session doc of that
day in the root repo has the measurements.

**Stories, outlets, articles.** A headline reaches the archive many times
over: a wire story on three hundred local sites, a radio group's story on
each of its seven hundred station pages, a newspaper group's story under
each masthead. Every row carries a one-byte `copy` flag, set by the
ingest from the row's story key and the seven days before it: 0 for the
first sighting of the key anywhere (a story), 1 for the first sighting on
that domain of a key seen elsewhere before (an outlet's copy), 2 for a
repeat on the same domain. The key is the title with a known site label
cut off, where a label is what follows the last " | ", " - ", " – " or
" — " when that domain has used the same tail on twenty or more titles
("| Sunny 102.3 FM", "- Jamaica Observer", "| Opinion"); a headline's own
second half does not recur twenty times on one site, so it is left alone,
and `title` itself stays as GDELT recorded it. `story_key()` is a SQL
function in the database (scripts/schema.sql), so the ingest, the
one-off backfill and the Worker's searches agree; `scripts/copyflag.py`
explains the rule, builds the label table and rebuilt the archive on
2026-09-12 (over the whole archive 57% of rows are stories, 32% outlets'
copies and 11% same-site repeats: 184.7M, 103.4M and 37.3M of 325.4M; in
August 2026 iHeart's 218,853 rows were 7,972 stories).
The counts are then `countIf(copy = 0)`, `countIf(copy <= 1)` and
`count()`, all answered from the text index plus the flag column (a month
of "trump" in 0.14 s), and the same three with a source filter, so the
definitions on the page hold everywhere: on bbc.com "stories" are the
headlines bbc.com had before anyone else and "outlets" its own first
sightings of any headline (until 2026-09-12 a sourced count used the
latter for both and hid outlets). Two limits: outlets rewrite wire headlines, so
"stories" overcounts by the rewrites, a consistent overcount a trend can
live with; and the week is a choice, so a title that comes back after a
quiet week is a story again.

What no title index can do is prune on a source, so a source filter is
served by a projection instead: a second copy of the rows ordered by
(domain, ts), which ClickHouse picks whenever the query names a domain (or
several: `domain IN` over a bound array picks it too), so "hurricane" on
irishtimes.com reads that site's rows and nothing else. Its price is the
disk, about as much again as the table. A search with a source and no
term at all is the cheapest kind, the tail of that site's rows (measured
2026-09-12 as the search user: bbc.com newest-first 0.14 s, iheart.com
with its 15 million rows 0.9 s, three sites together 0.35 s, the three
biggest 1.6 s; a no-term count of three sites over the whole archive
0.33 s). A term over several sources costs a pass over each site's rows,
about two seconds a site over the whole archive ("hurricane" on three
sites 5.8 s), which is why the Worker takes at most ten. The Worker turns
projections on only for a query with a source: left to itself ClickHouse
also picked the projection for every whole-archive search, since in its lazy
skip-index mode the table looks like a full scan and the projection has
slightly fewer marks, and then it could not read newest-first and scanned
until the limit.

Still slow: a substring pattern with no run of four letters or digits, or
whose runs occur inside more than fifty distinct tokens while the pattern
itself is rare, scans until it finds a hundred and can hit the 20-second
limit over the whole archive; the page then offers the last twelve months,
or whole words.

Measured 2026-09-11 with the text index, after a merge of the table to one
part per month (84 parts), live through the Worker on the same box (2 vCPU,
4 GB): "raleigh charter" (41 matches, both words common) 0.6 s oldest-first
over the whole archive, 0.9 s with the server's caches dropped and 0.2 s
warm; a word with no matches 0.5 s cold; "cricket" newest-first 0.6 s cold;
"nenagh" 0.8 to 1.2 s; page 50 of "cricket" 1.3 to 1.8 s; a six-month count
window 0.2 to 0.6 s ("election" in 2024, 233k matches, 0.6 s); "hurricane"
on irishtimes.com 2.7 to 3.9 s, and any source filter about 2 s at least,
which is the projection's floor of one read per part plus folding that
site's titles; substring "nenagh" 1.0 s (1.8 cold), substring "raleigh
charter" 2.8 s (3.6 cold), "zelensk", "qatar" and "ovid" 0.2 to 0.4 s; "el
nino" and "el niño" the same hundred rows in 0.3 s. On disk the table is
27 GB, the projection 28 GB and the text index 7.6 GB, with 14 GB of the
80 GB free. The merge took an hour and the index rebuild twenty minutes,
with the site slow throughout; the per-partition merge needed the retention
of replaced parts shortened (`old_parts_lifetime`) and a pause under 6 GB
free, since replaced parts are only cleaned up every five minutes.

Measured 2026-09-11 before the text index, with the full corpus, 325M rows
and 27 GB, on the same box: a common word over the whole range 0.4 to 1.5 s from cold; a rare word
("nenagh", 1,883 matches) 6 s cold and 3 warm; a word with no matches
anywhere 12 to 15 s, or 4 when the token index happens to be in memory,
which on this box it rarely is; a six-month count window 2 to 9 s; page 50
of a common word 13 to 15 s. Every source-filtered search over the whole
archive timed out before the projection and takes 2 to 5 s with it, cold or
warm, most of that a floor of one granule per part (575 parts) rather than
the site's rows; a count with a source 0.2 s. The three skip indexes come
to 2.9 GB on disk, more than the box can keep in memory next to the data,
which is the cold-versus-warm gap. The projection took 17 minutes to build
and made the site slow for that long: the build saturated the disk.

Measured 2026-09-10 on the Lightsail box (2 vCPU, 4 GB) with 63M rows loaded
and the backfill inserting: a full scan of the titles ran at 4.5M rows a
second, so a full-corpus scan is about 100 seconds, which is why nothing on
the page depends on one. The token index cut a rare word ("nenagh", 88
matches) from a full scan to 1.3% of granules. Earlier, on 30 days: 54 bytes
a row on disk including the trigram index, so about 26 GB of data for the
corpus; the token index adds about 8 bytes a row.

## The collector (a second dataset, not yet on the site)

GDELT has lost the outlets that put up bot walls: the New York Times
newsroom, the Washington Post, Reuters, AP, the Wall Street Journal, and
some five hundred more between 2022 and 2026 (the root repo's
`sessions/2026-09-12-gdelt-source-coverage.md` has the list and the dates).
Their article pages are walled; their RSS feeds and Google News sitemaps
often are not, since those exist for crawlers. `scripts/collect.py` reads
them every hour from the database server (`server/collect.timer`) and keeps
every headline it has not seen, in a database of its own (`collect`, tables
in `scripts/collect_schema.sql`, a ClickHouse user that can reach nothing
else). Nothing on the site reads it yet. It never fetches an article page.

- **What it reads.** `scripts/feeds.json`: one entry per feed URL, with the
  site as GDELT names it, the kind (`rss`, which includes Atom, or `sitemap`)
  and a section label; entries with `enabled: false` are kept for the
  record with the reason (the Post's feed host answers 503 to everyone; AP
  is behind a Cloudflare challenge). An entry marked `robots: ignore` is
  fetched without the robots.txt check, on Alex's decision for that outlet:
  Reuters and the Journal publish open news sitemaps but their robots.txt
  turns unnamed bots away from everything, with a notice that automated
  collection needs written consent, and Alex chose on 2026-09-13 to collect
  them. Reuters is off since 2026-12-14: from 2026-10-26 it answered 401 to
  every request, so its headlines here run from 2026-09-13 to that day. Four sites GDELT still has (the Guardian,
  the BBC, CNN, Fox) are in the list as controls, so what a sitemap yields
  can be measured against what GDELT saw of the same site.
  `scripts/discover.py` finds candidates for a list of sites: robots.txt's
  `Sitemap:` lines, the home page's advertised feeds, and the usual paths,
  each fetched once and classified.
- **Manners.** A truthful User-Agent naming the site; robots.txt fetched
  with it and obeyed (except as above), and per RFC 9309 a robots.txt that answers 5xx or not
  at all means no fetch that run; conditional requests, so an unchanged
  feed costs a 304; one request in flight per host, and a pause between
  them where a host has asked for fewer (`HOST_GAP`: TownNews's platform,
  and rss.politico.com, which from 2026-11-30 refused most of its fifteen
  feeds asked for back to back); nothing that gets round
  a wall, so a challenge page, a 401 or a 403 is logged and the feed is
  tried again next hour.
- **Headline edits.** A feed and a sitemap both show a URL's current title
  in place; neither is a changelog. The collector stores (site, URL, kind,
  title): the first title seen for a URL under a kind is version 1, and a
  later run that finds the same URL with a different title stores it as
  version 2 with the time. Version 1 rows are the headline as first
  published, the nearest thing to what GDELT would have crawled; the rest
  are the edits. The RSS title and the sitemap's `news:title` of one story
  are often different strings (the sitemap's is nearer the page's `<title>`,
  which is what GDELT keeps), so versions are counted per kind and both
  are kept.
- **Checking on it.** `collect.fetches` has a row per feed per run with the
  label (`ok`, `304`, `blocked`, `robots`, `html`, `error`, `parse`,
  `no-titles`, `http NNN`), the item count and the number of new rows.
  `journalctl -u collect` has each run's one-line summary and its list of
  feeds that did not answer `ok` or `304`. Sites on the BLOX platform
  (TownNews: most Lee Enterprises and CNHI dailies, 72 of them, marked
  `"platform": "blox"` in `feeds.json`) are fetched one at a time, eight
  seconds apart (four until 2026-09-17; `BLOX_GAP` in `collect.py`), since
  the platform rate-limits an address across all its papers, and their news
  sitemap (`/tncms/sitemap/news.xml`) is read directly rather than through
  the sitemap index. The platform's 429 is a 67-byte answer from its edge;
  a missed hour comes back in the next good fetch, since each news sitemap
  holds about two days.
- **The lost years, from the Wayback Machine.** `scripts/backfill.py` walks
  the CDX index for a feed's captures (at most one an hour; the NYT World
  feed has about 750 a year for 2022 to 2024), fetches each as archived
  (`id_`, no rewriting) and runs it through the same parser and insert with
  `seen` set to the capture time, so the section's headlines for those
  years land in `collect.headlines` with the same meaning of version and
  edit. `collect.backfill` records each capture done, so a run can be
  stopped and resumed; one request a second to web.archive.org. Run by
  hand under nohup on the box, feed by feed.
- **A weekly alert on outlets going quiet in GDELT.** `scripts/quiet.py`,
  run by `.github/workflows/quiet.yml` on Monday mornings, snapshots the
  public `/api/sources` (every site with 5,000 rows or more: its row count
  and last day; about 7,600 sites, one TSV a week under `data/quiet/`),
  compares with the previous weeks, and flags a site as dark (nothing for
  two weeks, from a hundred rows a week or more) or thinning (the last two
  weeks under a fifth of its rate). It commits the snapshot and the report
  and, when a site is newly flagged, opens a GitHub issue with the list
  and any same-day stops grouped, which is what GitHub mails about. No
  secrets anywhere: the API is public and the issue uses the workflow's
  own token. The history was seeded from the database on 2026-09-13 with
  twelve synthetic weekly snapshots so the first real week had a
  baseline.
- **And on our own collectors going quiet,** since 2026-12-13, in the same
  workflow: `scripts/quiet.py collectors` asks the same public API when each
  blog platform and each news feed last gave anything, and opens an issue
  when one has newly stopped. Before that nothing did: Substack refused every
  request for 38 days (below), and Reuters' sitemap had been answering 401
  since 2026-10-26. `collect.py` and `blogs.py` also exit 1 when nearly
  everything they ask for is refused, so systemd shows it.
- **Common Crawl, looked at and set aside** (`scripts/ccsample.py` streams a
  few of CC-NEWS's WARC files and keeps URL, time and title). The news crawl
  is about 330,000 pages a day from 12,000 sites, most of them not
  English-language news; of the 300 lost outlets, 58 appear in a sample of
  six files and the majors do not, because every one of them names CCBot in
  robots.txt or disallows all bots. It is not a route to the lost outlets.

## The blog collector (a third dataset, not on the site)

Much of the deep work people publish is on blogs, and for two platforms no
writer list has to be kept because the platform publishes one.
`scripts/blogs.py` reads those lists every hour from the database server
(`server/blogs.timer`) and keeps every post title it has not seen, in a
database of its own (`blogs`, tables in `scripts/blogs_schema.sql`; the
same ClickHouse user as the news collector, which can reach `collect` and
`blogs` and nothing else). Nothing on the site reads it. Every row carries
the platform, the platform's own name for the publication, the endpoint it
came from and when it was first seen, so the rows can always be told from
GDELT's and from the news collector's. The root repo's
`ideas/creator-agenda.md` has the survey behind it.

- **Substack.** `substack.com/sitemap.xml` (listed in its robots.txt)
  indexes every publication on a substack.com subdomain, about 240,000,
  each with the time of its last post: some 500 post in any hour, 15,000
  in a day. The hourly run reads the four index files (a 304 when nothing
  changed) and, for each publication whose time moved, its public archive
  API (`/api/v1/archive?sort=new`, the JSON its own archive page uses, not
  disallowed by robots.txt): title, subtitle, time, type (newsletter or
  podcast), audience (free or paid), language, author, word count,
  reactions, comments, restacks and tags, at most 25 posts a page, each page
  giving the cursor for the next. (On 2026-11-05 the API went over to
  cursors and that limit without notice, and answered 400 to the offset and
  the 50 we sent. Nothing was stored from Substack until 2026-12-13, while
  every run ended normally after some 5,000 refusals. A batch of 200 nearly
  all refused now ends the run as a failure.) Publications on their own domain, which are the biggest
  (Slow Boring, Astral Codex Ten, The Bulwark, The Free Press), are not in
  the index and their subdomain merely redirects; the category
  leaderboards (`/api/v1/category/public/ID/all`, 33 categories of about
  22 pages) list them with their domain, so a weekly sweep adds them and
  they are polled through the archive API with the ETag stored last time,
  so an unchanged publication costs a 304. Each is polled twice as often
  as it posts (half its average gap over its last ten posts, counting the
  time since the newest, kept between 3 and 24 hours and spread a fifth
  either way; `custom_poll`): about 3,400 requests a day for some 1,200 new
  posts, where polling all 2,500 every three hours (until 2026-09-16) took
  20,000. The price is lateness, an estimated 6.5 hours on average against
  1.5. The
  first run reads only publications that posted in the last day
  (`first_run_days`); the rest are recorded for the history walk.
- **Medium.** `medium.com/sitemap/sitemap.xml` indexes one file per day of
  every post, back to 2012, about 10,000 a day; the file for a day appears
  the next morning and is touched again for a day or two, so the last
  week's files are re-read when the index says they changed (every six
  hours; the index answers 304). The only title in a file is the URL slug,
  lower case with the punctuation gone and non-Latin scripts
  percent-encoded, so Medium titles are stored degraded, marked
  `kind = slug`, and the post's time is the day. A `lang` guess (`en` or
  empty) comes from the title's function words; Substack states its own.
- **WordPress.com**, off pending Alex. The public REST API needs no key and
  `read/tags/TAG/posts` gives a tag's stream 40 a page, paged back by date:
  slices, not a firehose, and much of the politics stream is auto-reposting
  blogs. Automattic's API terms invite apps, but `robots.txt` on the API
  host turns every bot away from everything, so the collector's robots
  check refuses it until `scripts/blogs.json` says `robots: ignore` for it.
- **Manners.** As the news collector: a truthful User-Agent naming the
  site; robots.txt read with it and obeyed (the platform serves one file
  for every Substack subdomain, so it is read once a run from substack.com
  and applied to all of them; a custom domain's own file is read and its
  answer kept for a day); conditional requests wherever the platform
  answers 304; half a request a second to Substack across every thread
  (at one a second sustained it answers 429 to about one in twenty-five,
  at two a second to one in eight), one a second to Medium; a 429 halves the pace (several within ten seconds
  count once, since four workers can meet the same limit together; the
  floor is a request every eight seconds), which comes back a step for
  every five minutes without another, and twenty of them within one
  batch of 200 publications end the run, the rest waiting for next hour;
  the journal shows each change; no retries inside a run; nothing that
  gets round
  a wall (an invitation-only publication answers 403 and is marked
  `blocked`). Never a post page.
- **Terms, as read on 2026-09-13.** Substack's API terms
  (`substack.com/api-tos`) allow discovery and analytics over public
  publications and forbid reselling the data as a dataset; its general
  terms have a clause against crawling or scraping any part of Substack,
  which sits oddly beside a robots.txt that invites crawlers, and is
  Alex's to weigh. Medium's terms have no clause on automated reading;
  the licence file its robots.txt points to could not be read (blocked).
- **Edits.** The archive API and the sitemap show a post's current title in
  place, so the unit stored is (platform, site, URL, kind, title) with a
  version, exactly as in `collect.headlines`: version 1 is the title as
  first seen, the rest are the edits, timed by `seen`.
- **History.** `scripts/blogs.py history substack` walks publications'
  archives back to a date, most recently active first, 25 posts a request,
  resumable through `blogs.history`; about 190,000 publications posted in
  the last year, so a full walk is days at two requests a second, and it
  has not been started. `scripts/blogs.py history medium --from
  2019-01-01` reads the daily files, about 2,800 for 2019 on at one a
  second, some 27 million rows, resumable through `blogs.files`; not
  started either. Both are for Alex to start, by hand under nohup on the
  box, once the terms and the disk (13 GB free on 2026-09-13) are settled.
  The one walk that has run is a catch-up to a start date (2026-09-15, for
  the blogs to be complete from 2026-09-01): `history medium --from
  2026-09-01 --to 2026-09-05`, the five daily files before the collector's
  first, and `history substack --since 2026-09-01 --from 2026-09-01
  --unfetched --rate 0.3`, the publications that posted after that day but
  were never fetched (about 41,000, since the hourly run reads a
  publication only once its last post moves), each read back to that day
  and not marked done, so a deeper walk later carries on from there.
- **After a stretch of failing.** The hourly run reads a publication back to
  when it was last read, so a gap fills as publications post again.
  `scripts/blogs.py catchup substack --since DAY` reads the ones that have
  not, DAY being when the trouble began: no bookmark, since a publication it
  has read is no longer behind, so it can be stopped and started. The one
  for 2026-11-05 (130,655 publications, about five days at 0.3 a second) was
  started on 2026-12-13 as the transient unit `blogs-catchup`; `journalctl
  -u blogs-catchup` shows where it is, and a reboot ends it.
- **Checking on it.** `blogs.fetches` has a row per request with the label;
  `blogs.sites` the state of every publication; `journalctl -u blogs` each
  run's one-line summary per platform, with a progress line every 200
  publications on a long run. Rows, fetch log and site state are written
  every 200 publications, so a run that dies loses at most that many.
  `scripts/blogs.py site SUBDOMAIN` prints one publication's newest posts.

## The three together

Since 2026-09-15 (built as a proof of concept on a branch and a preview
version that day, then merged and deployed): a visitor can choose which
collections a search, a chart or a compare line counts, with the Include
boxes (`src=gdelt,feeds,blogs` in the URL; none is GDELT alone, exactly as
before). The design and the reasons are in the root repo's
`sessions/2026-09-15-unifying-the-sources.md`.

- **The table.** `unified.headlines` (`scripts/unified_schema.sql`), its own
  database, holds every GDELT row from 2026-09-01, the news feeds from
  2026-09-12 and the blogs from 2026-09-01: hard start dates, before which a
  collection contributes nothing. `scripts/unify.py` builds it from
  `default.headlines`, `collect.headlines` and `blogs.posts`, changing none
  of them, hourly at :35 (`server/unify.timer`, installed by
  `server/setup.sh` step 9). A full build is 1.4 minutes (15
  days, 1.7 million rows); an hourly run rebuilds the days that changed in the
  last week and the last three, and about once a day a run looks at every day,
  so a post dated more than a week back can arrive up to a day late.
  `DROP DATABASE unified` undoes it.
- **What goes in.** Feeds: one row per URL, the news sitemap's title before
  the feed's, dated by the item but never after it was first seen, and left
  out when first seen more than three days after its date; English only (BBC
  URLs in the sections GDELT records, and titles whose letters are mostly
  A to Z). Blogs: one row per URL, `lang = 'en'` (Substack's own field,
  Medium's guess). Medium titles are URL slugs and dated to the day.
- **Exact counts.** Two copy flags a row: `copy`, within the row's own
  collection (GDELT's is carried over from `default.headlines`), and
  `copy_news`, within GDELT and the feeds together, with 255 on a feed row
  whose URL GDELT also has. A blog post never counts as a copy of a news
  story. So every choice counts stories, outlets and articles as if its
  rows had come through one ingest. `scripts/unify.py check` tests it: on
  2026-09-15 GDELT's `copy_news` equalled its `copy` on all 1,114,286 rows
  before the feeds began, and every flag recomputed in one query over the
  table (913,318 rows) equalled the stored one.
- **The Worker.** Any choice but GDELT alone cuts the date range at
  2026-09-01: GDELT's rows before it from `headlines` (if GDELT is chosen),
  the chosen collections' rows from it on from `unified.headlines`, with
  `copy_news` when GDELT and the feeds are both chosen. A page reads the
  newer part first and the older only for what is left of the limit; tested
  across the seam newest-first and oldest-first, every row once and in
  order. The default answers were compared with production's for six
  requests and are identical. `/api/stats` gains each collection's first
  and last day; `/api/sources` takes `src` too.
- **The pages.** The boxes on the search and compare pages (unlabelled under
  the search box or the terms since 2026-12-23, with every other filter, the
  help and the collections' start dates folded under "Additional filters",
  whose label names the ones that are set); a headline from the feeds or a blog says so after
  the site ("news feed", "Substack", "Medium (title from the address)"); the
  chart and the totals follow the choice, and without GDELT the chart
  starts at the first chosen collection's month. On the compare page a term
  can name its own collections (`kirk in:blogs` beside `kirk in:gdelt,feeds`).
  The source typeahead suggests sites from the collections chosen, with the
  collections a site is in, and "All sources" carries the choice to the
  sources page, which has Include boxes of its own (all three when the URL
  names none), an In column (GDELT, news feed, Substack, Medium), links
  that open a site on the collections it is in, and a next page for a letter
  past 10,000 sites (T, with the blogs: `/api/sources?letter=t&after=`).
  Blog sites are named without a leading www., as GDELT names sites and as
  the source box cleans a name (www.slowboring.com is slowboring.com).
- **The front page** lists the latest headlines of the collections included
  (GDELT's by default; ticking a box changes the list, with `src` in the
  address), under the examples, with a bare address until something is
  changed; an empty box with no source does the same after a search. The
  Worker takes a search with no term and no source (newest-first 20 to
  70 ms). GDELT stamps a whole fifteen-minute file with one time and the
  table sorts by site within a time, so GDELT's latest batch lists from
  the end of the alphabet; ordering by a hash of the URL instead was
  measured and rejected (newest-first 0.06 s, but oldest-first over the
  whole table 281 s). Paging through a batch was checked: 30 pages, 3,257
  rows, no repeats, every row of the batches reached.
- **Known limits.** The mixed search lags GDELT by up to an hour (the table is
  built hourly; GDELT alone is live). Every Medium post is medium.com, so a
  Medium writer cannot be chosen as a source. The Substack catch-up to
  2026-09-01 was still running when this was written, so the blogs' early
  September fills in over about two days. The coverage notes on the page
  (GDELT's June 2025 gap, the feeds' 12 September start) are for Alex to
  write.

## Running it locally

```
scripts/dev-db &                  # ClickHouse in ~/.local/share/headlinesearch (downloads the binary once)
. ~/.local/share/headlinesearch/env
scripts/ingest.py --no-r2 --max-files 50          # or --from-dir DIR for zips already on disk
printf 'CH_URL=http://127.0.0.1:8123\nCH_PASSWORD=%s\n' "$CH_SEARCH_PASSWORD" > .dev.vars
wrangler dev --persist-to ~/.local/share/headlinesearch/wrangler-state
```

`--persist-to` keeps wrangler's state out of the repo; with the assets
directory being the repo root, wrangler would otherwise reload on its own
writes. `scripts/tunnel` points the deployed Worker at the local database
through a Cloudflare quick tunnel, for demos before there is a server.

## Costs

- VPS: whatever runs ClickHouse comfortably. 4 GB of RAM works for a single
  user; 8 GB is comfortable. Around 70 GB of disk: the table, its projection
  (as much again), the text index (about a gigabyte per year of rows) and
  room for merges.
- R2: about 24 GB of extracts, under $1 a month. No egress charges, so the
  server can be rebuilt from R2 for free.
- Cloudflare Workers: free tier.

## Hosting

Cloudflare Workers static assets plus a fetch handler (`wrangler.jsonc`).
Deploy by hand with `wrangler deploy` from a checkout. The GitHub Actions deploy was removed on 2026-09-06 because the `CLOUDFLARE_API_TOKEN` secret is not set and every push failed; put it back (cloudflare/wrangler-action with the token and `CLOUDFLARE_ACCOUNT_ID`) once the token exists.
The Worker needs two secrets of its
own: `CH_URL` (the ClickHouse HTTP endpoint) and `CH_PASSWORD` (the `search`
user's password), set with `wrangler secret put`. `CH_URL` must use a
hostname, not a bare IP address: a Worker's `fetch()` to an IP literal is
refused at Cloudflare's edge (error 1003) and never reaches the server. Any
port works.
`db.newsheadlinesearch.com` is a Cloudflare Tunnel (since 2026-09-12):
`cloudflared` on the database box holds an outbound connection to
Cloudflare, the record is a CNAME to the tunnel, the Worker fetches
`https://db.newsheadlinesearch.com`, and the box has no open port but ssh.
`server/tunnel.sh` creates the tunnel and the record through the API (it
needs a token with Tunnel edit, zone read and DNS edit) and prints the
tunnel token that `server/setup.sh` installs. A `wrangler versions upload`
preview on workers.dev reaches the database the same way, so a version can
be tried before it is deployed. (Until the tunnel, the record was a proxied
A record pointing at the box and the Worker fetched port 8123 directly,
which a preview could not; that is the mode `setup.sh` falls back to
without a tunnel token.) Anything on the internet can reach the tunnel's
hostname; the `search` user's password, its read-only grants and its
quota are the gate, as they were with the open port.

The database runs on an AWS Lightsail instance (`headlinesearch-db-8gb` since 2026-10-31, the `ssh headlinesearch-db` alias unchanged; 2 vCPU,
8 GB, 160 GB, Debian 12, us-east-1); `ssh headlinesearch-db` reaches it, as
`admin` with a key, and the cloud firewall admits ssh from one address.

## Setting up the server

On a fresh Debian or Ubuntu box, as root:

```
git clone https://github.com/alexdunham14/headlinesearch /opt/headlinesearch
cd /opt/headlinesearch
CH_SEARCH_PASSWORD=... CH_INGEST_PASSWORD=... R2_ACCOUNT_ID=... R2_ACCESS_KEY_ID=... R2_SECRET_ACCESS_KEY=... CF_TUNNEL_TOKEN=... ./server/setup.sh
```

That installs ClickHouse, the config in `server/`, sshd without root login,
a firewall that admits ssh only, and a systemd timer that runs the ingest
every six hours. With `CF_TUNNEL_TOKEN` (from `server/tunnel.sh`, run once
with an API token) it also installs `cloudflared` as a service, and
ClickHouse listens on localhost only; without it, ClickHouse listens on
every interface and the firewall admits port 8123 from Cloudflare's
published IP ranges, with the Worker's traffic then plain HTTP with a
password, from Cloudflare's edge to the box. To start from the R2 archive
rather than re-downloading GDELT, run `server/rebuild.sql` (with the account
id and keys filled in) through `clickhouse-client` first.

### Backups

GDELT's side can be rebuilt from R2 (above); the collectors' cannot, since
feeds and news sitemaps keep only a day or two. Since 2026-09-15
`scripts/backup.py` (daily, `server/backup.timer`, 04:40 UTC) writes a
ClickHouse BACKUP of the tables in `collect` and `blogs` that hold data to
the same R2 bucket: `backups/daily/YYYY-MM-DD`, deleted after 35 days by a
lifecycle rule on the bucket, and `backups/monthly/YYYY-MM`, kept. The
first one was 1,919 files and 125 MB in 32 seconds. The script's docstring
has the RESTORE statement; a restore into a scratch database
(`RESTORE TABLE collect.headlines AS scratch.headlines ...`) is how to check
one without touching the real tables.
