# Changelog

## Unreleased

- **Event tracking** (`newsmon events`). Items that report the same happening are grouped into events, across outlets,
  deterministically and without AI: TF-IDF over headline and feed summary (English words, Korean/Chinese character
  bigrams), incremental per cycle, 48-hour window, tuned for precision. Near-duplicates follow their primary. Each
  event's timeline marks every item 최초 / 반복 / 진전 / 정정 / 철회 / 취소 (first, repeat, development, correction,
  withdrawal, kill). `newsmon events` builds events on an existing database and prints them as Markdown or `--json`;
  `--rebuild` recomputes after `events.threshold` changes. Headlines follow the display licence as in the queue. Events
  are not designed to link the same story across languages yet. No rule forbids it, but a merge needs two shared
  features and gazetteer anchors are off by default, so items in different languages meet only through shared Latin
  words or Han character pairs (a Korean headline quoting `NATO` and `AI`, or Hanja such as 韓美 that Chinese text also
  uses). On a 1,354-article live copy, 69 multi-item events were formed and none linked two languages; about 9 in 10
  were judged correct, and most wrong merges were one source's templated bulletins. A source's own
  follow-up counts as a development unless it is all but a reissue (under 10% new headline features): on the same copy,
  wire updates with far more overlap still carried news, so the label errs toward 진전.
- **An unreachable robots.txt no longer blocks a host for a day, and is no longer reported as a refusal.** When
  robots.txt cannot be read (network error, 5xx, or a body cut off), newsmon still does not fetch the feed (RFC 9309), but
  it now tries robots.txt again after 4 minutes instead of keeping the failure for `robots_cache_hours` (24): in
  `collect --loop` and the web UI, one network error used to stop all of that host's feeds for a day. The poll error
  stays class `robots`, but its detail now reads `robots.txt unreachable (<status>, <class>, <error>); feed not fetched`
  instead of `robots.txt disallows (io)`, which read as the publisher's refusal. Found in a two-day public-feed run from
  GitHub Actions runners: all 85 robots errors were unreachable robots.txt files, none a refusal; six feeds lost 3.5–12%
  of polls that way (each failure cost only one cycle there, because every cycle was a new process), and one host failed
  almost every time.
- **Example profile comment:** 탄도미사일 also mis-tags (a Saudi missile interception was tagged 한반도 in the same run);
  the comment records it. The keyword is kept: it raises the score of North Korea stories (in an earlier run, two
  fell from 보고 to 검토 without it), and a precise fix needs topics that can require two keywords together.
- **HTTP errors name their status.** A 4xx, 429 or 5xx response now carries the detail `HTTP <status>`, so a feed
  incident reads `http_4xx: HTTP 403` instead of a bare `http_4xx:`.
- **Example profile: 한반도 no longer matches a bare 미사일.** Topic keywords match as substrings of title, description
  and body, so 미사일 tagged Russian, US and Indonesian weapons stories 한반도 and lifted them to 보고 (4 of 18 flagged
  items in a 1,285-article public-feed run). It is replaced by 탄도미사일, which in that run occurred only in North Korea
  stories. Re-ranking the run's database: 9 band changes, all non-North-Korea items; no North Korea item changed band.
  A comment in the profile explains the substring pitfall (평양 also matches 태평양).
- **Korean presentation.** A Korean README (`README.ko.md`) and a Korean landing page on the website (`ko/`), written
  for Korean readers rather than translated. The website now gives each page a canonical URL, link-preview tags
  (Open Graph) with a dedicated image, an English/Korean language pair and a `sitemap.xml`, and can carry Naver or
  Google ownership tags set as repository variables. The landing page lists the 0.2.0 features.

## 0.2.0 — 2026-11-27

Editorial workflow, alerts, footage and search for a foreign-news desk.

- **Editorial verdicts.** Each queue row and item page can be marked 보고 (report to desk), 확인 (needs verification) or
  무시 (ignore), with an optional note; `r` / `v` / `x` on the queue act on the selected row. Verdicts are append-only
  and the newest one per item is current. The name recorded is `desk_editor` in `settings.yaml` (there is no login).
- **Shift report** (`/shift-report`, 교대 보고). Items marked 보고 or 확인 in the last N hours, flagged when an item was
  withdrawn or revised after the verdict. It carries headline, source, link, times, ranking reasons and the note only,
  never a summary, body or AI text. Printable and downloadable as one HTML file.
- **In-app alerts.** After each collection: `flash` items, optionally `report`-band items (profile `alerts: report:`),
  and feeds whose last 3 polls failed (and their recovery). A 🔔 badge on every page, an alerts page with acknowledge
  and dismiss, and browser notifications while a tab is open. One alert per item; duplicates and injection-flagged
  items raise none; no e-mail yet.
- The database enforces one alert per item and kind, and one open incident per feed (migration 0003). An `alerts:`
  entry set to `false`, or listing channels without `inapp`, is off.
- **Feed repair.** When a feed fails to parse and contains bare `&` characters (seen live in a news agency feed, in a
  URL attribute), those ampersands are escaped and the feed is parsed once more by the same parser, after the
  entity and encoding guards; CDATA and comments are left untouched and UTF-16/32 documents are never repaired. The
  run is noted "repaired" and a `feed_repaired` event is logged. Anything else malformed stays an error.
- **Footage housekeeping.** "다시 확인" queues a failed or timed-out clip again (never a filed or withdrawn one);
  thumbnails no longer used by a live, unrestricted clip are deleted; the page says when it shows only the newest 200
  clips, and the CSV sheet is complete.
- **Feed health.** An incident on a feed that is switched off is closed with one alert; a feed that crashes before or
  after its poll is recorded counts as exactly one failed poll; closing an incident cannot alert twice.
- **Saved searches** are counted with `count(*)` instead of fetching up to 500 rows each.
- **Tests and CI.** `NEWSMON_TEST_CLOCK_SHIFT_DAYS=N` runs the suite as if the date were N days later; it found the
  synthetic test licences expiring on 2027-12-31 (now 2099-12-31). CI installs ffmpeg on Linux so the footage tests
  run there, and prints skip reasons.
- **Search for footage and saved watch searches.** The search page gains band, time (6 h to 7 days) and footage-only
  filters, shows each result's clip state, names feeds that are currently failing (so an empty result is never read as
  "no news") and says "0건 (검색어 확인)". Searches can be saved under a name; the saved-searches page shows totals and
  "new since last opened", and a saved search can raise an alert for each item first seen after it was saved (a new
  duplicate alerts its primary). Migration 0005.
- **Wire footage check and ingest tracking** (`/media`, 영상). Each video clip delivered to the watched folder is
  inspected with the local ffmpeg/ffprobe: technical facts, black picture and silence with timecodes (frozen picture as
  a note), and a thumbnail strip only where the source's licence stores content and the item has no restriction. Clips
  are classified by the profile's topics, can be marked "ingest done" (reset when a different file is re-delivered),
  and are exported as a CSV ingest sheet. Withdrawn clips are never offered for filing. Large clips are hashed in
  chunks, never read into memory; checks run beside collection in the web server. `newsmon media-check` runs it now.
  No speech-to-text, OCR or AI classification, and no filing into an asset-management system.
- Fix: the source-status page counted each retry as a separate failure, so one failed poll showed as 3.
- Fix: a test hard-coded 2026-11-27 as "tomorrow" and failed from that date.

## 0.1.0 — 2026-11-25

First public release.

- Collection of RSS/Atom feeds and a watched folder of wire files (NewsML-G2, NITF, ninjs, plain text), with
  robots.txt, polite intervals, SSRF protection and size/time limits.
- Normalisation, exact and near-duplicate detection, wire versions, corrections and kills.
- Profile-based ranking with explanations; KO/EN/ZH keyword topics, watch entities, source weights.
- Korean/Chinese-aware full-text search (FTS5 with CJK bigrams).
- Local web queue, search, item detail and source health (loopback only).
- Per-source licence flags controlling storage, display and AI use; restrictions, embargoes and withdrawals enforced.
- Optional, licence-gated AI assessment (off by default, daily cost cap).
- New in the public release: `newsmon export-public` with a separate, deny-by-default public-redistribution gate;
  `newsmon-desktop` and the double-click `Start-Newsmon.cmd` launcher for Windows; the project website with
  synthetic and live dashboards and the research library; CI on Linux and Windows.

Known limitations: no event grouping, alerts, digests, API, authentication, backup or video processing. See
`docs/ROADMAP.md`.
