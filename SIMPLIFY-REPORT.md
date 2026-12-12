# Webtor simplification: full report

**Made by Claude Code**

Date: 12 December 2026 (first version 29 November 2026)

This report covers the work done to make the self-hosted Webtor instance simpler and to improve its home page: what was analysed, what was removed slice by slice, what was changed on the home page, how each step was checked, what went wrong along the way, and what is left. It follows the earlier project report (`REPORT.md`), which covers the Discover changes, the YTS addon and the Docker setup.

---

## 1. Summary

| Item | Result |
|---|---|
| Goal | Make the self-hosted Webtor app much simpler, keeping what is tested and working, and then improve the home page |
| Method | A safety tag and a `simplify` branch in all four repos, then one slice at a time, each tested, rebuilt, checked and committed only on request |
| `web-ui` | 54 commits, 783 files changed, about 107,000 lines deleted, about 3,700 added |
| `self-hosted` | 7 commits, 63 files changed, about 9,200 lines deleted (unchanged since the first report) |
| `yts-addon` | 1 commit: the Top rated and Exclude documentaries switches |
| Umbrella repo | 47 commits on `simplify`, mostly pointer bumps |
| Tests at the end | Go: all 55 packages pass (last full run before the player work; the packages touched since pass). JS: 1,359 tests at the last full run; the new modules' tests pass. A few JS tests fail now and then under load and pass when run alone (see section 8) |
| Pushed to GitHub | The `simplify` branches and tags are pushed to `origin` (the user's own repositories), as a copy in case the PC is lost. Later commits are pushed only when asked |

---

## 2. How the work was organised

1. **Safety first.** Before any change, the tag `stable-pre-simplify` and the branch `simplify` were created in all four repositories. The tag restores the version that worked before any cut.
2. **Analysis.** The app was analysed and the cuts were proposed in three tiers: configuration and clutter (Tier 1), unused features (Tier 2) and deeper changes (Tier 3).
3. **Slices.** Each slice followed the same loop: find the code and its dependants, delete or change it, make the build pass, fix or remove the tests that covered it, rebuild the Docker image, check the pages and logs in the running container, then commit only when asked.
4. **One branch per job.** From the home page work on, each job had its own short branch (`ui-home`, `ui-home-2`, `cleanup-status`, `cleanup-dead`, `cleanup-docs` and others), merged into `simplify` as a fast-forward once it was tested and approved.
5. **Decisions stayed with you.** Features that might be in use (Stremio, subtitles, ZIP downloads, languages, the API) were asked about before anything was removed.

---

## 3. What was removed, slice by slice

| # | Slice | What went | Commit (`web-ui`) |
|---|---|---|---|
| 1 | Config and clutter (Tier 1) | In `self-hosted`: Vault switched off, upstream tests, CI workflows and Renovate config removed | `72b2785` (`self-hosted`) |
| 2 | Payments and donations | `/donate`, `/trial`, offers and payment services, winback and tier-welcome mails, the Stremio paywall video, the plan box and the player lock card | `705f934d` |
| 3 | Marketing and SEO | `/about`, `/support`, `/legal`, the sitemap, IndexNow, `llms.txt`, 20 tool landing pages, the abuse-report service, the footer links | `d1ef3403` |
| 4 | AI features | AI recommendations in Discover, the AI enrichment fallback and the shared AI client (AI *subtitle* translation stays) | `e0073277`, fix `d387dc88` |
| 5 | WebDAV, S3 handler, release subscriptions | The user-facing WebDAV and S3 endpoints, release subscriptions with their mails, bell and cron job | `8d53db0a` |
| 6 | Profile tier card | The "Free / Unlimited bandwidth / Ad-free" card | `59f7eba3` |
| 7 | Dead CSS and locale strings | About 1,300 unused translation strings in each language file and about 50 CSS rules | `9cbdfb85` |
| 8 | Documentation | Docs for removed features deleted, `CLAUDE.md` and README trimmed, a "This fork" note added | `9f303db7` |
| 9 | Torznab indexers and streaming backends | The Torznab client and profile section, Real-Debrid and TorBox; streams now always play through Webtor | `110df333` |
| 10 | Embeds | The `/embed` pages, the Embed Domains list, the embed job, the player's Embed button | `efc81c71` |
| 11 | Notifications and speed test | The bell and feed, mail sending, SMTP settings, the notification cron job, `/speedtest` | `39696bd6` |
| 12 | Uploaded user subtitles | "My Subtitles" upload, the `/user-subtitle` route and the upload UI in the player | `2ef810c4` |
| 13 | Wording fix | The Discover Only text no longer mentions indexers (English only) | `47584d07` |
| 14 | Vault | The Vault client, `/vault` page, nav link, profile section, pledge button and modal, API routes, onboarding step; in `self-hosted` the Vault service, its database, bucket, cron jobs and two NATS consumers | `d3454497` (`web-ui`), `17e260c` (`self-hosted`) |
| 15 | Vaulting/vaulted status states | The nine states of Vault's transfer in the transfer status (chain node, badge, bar, hint), their icons, colours and strings in all 12 languages, the design pages' Vault rows and the tests and fixtures | `ab4ef34a` |
| 16 | Dead-code scan, groups A to J | See section 5 | nine commits, `39778f90` to `b4ac2247` |
| 17 | Delete account | The profile's "Delete account" button, the `/profile/delete` route and handler, `DeleteUser` and its test, the two locale strings in 12 languages, and `DeletePrivateTrackers`, the client call that cleared private tracker records before a deletion. The app has a single `admin` user, so deleting it served no purpose. "Log out" now shows only once an administrator password is set | `4edb530a`, `e4283c2a` |
| 18 | Stremio addon description | The last sentence, "Playing through Webtor's servers needs a paid Webtor plan.", was upstream wording and is gone; the manifest version went from 0.1.0 to 0.1.1 so Stremio refetches it | `7e3ae646` |
| 19 | Small leftovers | The "indexers" word is gone from the Discover Only setting in the 11 non-English languages, and 11 player comments no longer list user uploads as a source of subtitle tracks | `fcf94c6a` |

---

## 4. Home page and Discover work

After the removals, the home page and the Discover app were reworked. Each item was checked in a headless browser against the rebuilt container.

| Change | What it does | Commit (`web-ui`) |
|---|---|---|
| Continue Watching holds 64 titles | The ribbon used to drop old titles after 10; it now keeps 64 | `bfed8660` |
| Discover moved onto the home page | The whole Discover app sits under Continue Watching; the `/discover` page is gone and redirects to `/` with its query and language kept, so old links and the `?id=…&type=…` deep links still work. The nav entries and sign-in card for Discover were removed | `1d74e5e1` |
| Watchlist shows titles without a poster | New releases with no poster yet were counted in the badge but never listed; they are now looked up again when the list loads | `883a0468` |
| Watchlist files titles under their real type | A series listed as a movie by a catalog (for example "The Body") went under the wrong tab; OMDB is now asked for the real type when saving | `068c7727` |
| Discover remembers the catalog per type | Going from Series back to Movie reopened Cinemeta's Popular instead of YTS; each type now remembers its own catalog | `289262ee` |
| Collapsed magnet and upload block | The search box, drop zone and demo link sit in an accordion, closed on load and opened by a failed submit | `6f052b8a` |
| Back to the list | A button at the top and bottom of the player page, and the navbar logo, take you back to the home page with the same type, catalog, filters, loaded pages and scroll position | `2b97bf73` |
| Filters kept per catalog and Language from the profile | Genre, Sort, Language and Year keep their values for each catalog; a Language filter nobody chose a value for is filled with the profile's preferred language | `6d6ef2e7` |
| YTS switches | "Sort by year" became a "Top rated" checkbox (active only for the Newest sorts) and a new "Exclude documentaries" checkbox was added; a single-option filter is now a checkbox and a manifest can say when it applies | `aa4b4f87` (`web-ui`), `3553d25` (`yts-addon`) |
| Home description inside the accordion | The "Paste a magnet link or upload…" text moved into the collapsed block to save space | `ee1a66e0` |
| Stretch to window width | A player button makes the picture as wide as the window (kept per browser); the film is held to what fits under the navbar so the controls stay on screen | `ce80257f` |
| Smaller home header | The logo, badge and "Stream & download torrents in your browser" heading are smaller, so the magnet box and Continue Watching sit higher | `0a20dd0d` |
| Back-to-top button | A round button at the bottom right, shown after scrolling about 400 px (hidden on the player page, where the controls sit in that corner) | `0a20dd0d` |
| Dim the page while watching | While a film plays and the control bar has faded away, the page around the player goes dark; it comes back with the bar. The navbar stays bright. Off while paused, for audio, in fullscreen | `0a20dd0d`, `4c1c0815` |
| Picture-in-picture with subtitles | The browser's own picture-in-picture loses the subtitles. A new button moves the whole player into a Document Picture-in-Picture window (Chromium only; other browsers keep their own) | `b3edfb59` |
| Subtitle position | A per-browser setting, 0–40 % of the picture's height: a slider in the player's ⋮ menu and a card in the profile's Preferences, kept in sync. Chromium only | `b3edfb59` |
| Stretch kept, unless picture-in-picture | The stretch choice was already kept per browser and read at start. Opening picture-in-picture now saves it as off, so a player last used in picture-in-picture starts at the normal width, not stretched and not in a picture-in-picture window | `66bcb295` |
| Show password | A "Show password" checkbox on the profile's password form and on the password login page, in all 12 languages, so a typed password can be checked before saving | `c58a0896` |
| Leaving a search keeps the catalog | Clearing a search (the X button, Escape or an empty box) used to land on the first catalog, Cinemeta's; it now returns to the type, catalog and genre or year filter the search was started from, and falls back to the first only if that catalog is gone. Covered by a reducer test and a page test with the X button | `cf176e3f` (merge `7a68748f`) |
| Viewed tab | A third button next to Catalog and Watchlist lists the films you finished or marked as watched, as posters that open for rewatching; each card carries the Watched badge. Endpoint `GET /discover/viewed`, URL `?viewed=1`, text in all 12 languages, with reducer and page tests | `ade1f322` (merge `8f003935`) |
| Status in the navbar | The sticky status bar under the navbar is gone. A chip in the navbar shows speed, seeders and cache while something moves (icon and dot on a phone; amber when the swarm holds the transfer back, pink at the plan's cap); a press opens the full status block in a panel. `lib/stickyStatus.js` became `lib/reveal.js`; string `nav.status` in all 12 languages; new chip tests | `7e58ec59` (merge `d756edba`) |
| "Buffer full" instead of "paused" | The swarm→cache link said "paused" while the film played, because the seeder's pacing rests the download once enough is cached ahead. It now says "buffer full" (own string `resource.status.chain.cacheFull`, 12 languages); the player's own pause keeps its word | `7e58ec59` |
| Navbar status survives page swaps | Every page swap redraws the navbar, which orphaned the chip and its panel: a film opened from Continue Watching showed no status until a reload. The chip is now looked up per update and the panel's copy is rebuilt in the new navbar. The chip's speed is the link that moves, else the one that rests ("buffer full"); a bare dash is left out | `navbar-status-fix` (merge `5db61265`) |
| Dead posters fall back | A stored poster link can die (IMDB's image host answers 404 for some titles, for example Matchbox). A card whose poster fails now asks the server's own poster service once before showing the placeholder. Matchbox itself has no poster anywhere online, so its image was put into the poster cache by hand (`persist/storage/posters/movie/tt28498219/`) | `poster-fallback` (merge `e753844a`; box always shown since `b7105068`) |
| Viewed search box | When the Viewed list holds any films, a box above the grid filters it by title as you type (case and accents ignored; shown or original title); 12 languages | `poster-fallback` (merge `e753844a`; box always shown since `b7105068`) |
| Cards per row | The profile has a new card, "Cards per row" (4, 5 or 6), for the Discover grids (Catalog, Watchlist, Viewed, search). Kept per browser, applied at once to open grids; phones and small windows keep their own columns, and 5 and 6 apply from the `lg` breakpoint; 12 languages | `grid-columns` (merge `b9e3cc6e`) |
| Player centred in wide view | In wide view the player now opens vertically centred between the navbar and the bottom of the window (when shorter than the room; taller players still align under the navbar). Normal view and fullscreen are untouched | `player-center` (merge `2cbc16e4`) |
| Trailers | A Trailer button in the film's window and a play button at the bottom left of each catalog poster that has a trailer (Cinemeta lists them on the item; other cards ask once they scroll into view, 4 at a time). The trailer plays in a YouTube privacy-enhanced embed that is only loaded when the button is pressed, in a window that dims the whole page; closing it does not open the film behind it. Catalog cards now know the selected type, which also fixed the poster fallback for series; 12 languages, new tests | `trailer` (merge `7bf5bcc3`) |

---

## 5. Dead-code scan

A scan with `deadcode`, `staticcheck`, an import-graph script and plain searches found what the removals had left behind. Everything was approved and done in nine commits:

| Group | What | Commit |
|---|---|---|
| A | 17 Go functions and fields nobody called | `39778f90` |
| B | The unused `models/ai_enrich` package | `20a64822` |
| D | Unused test helpers | `9683c472` |
| G | Two JS files nothing referenced | `f1b5f336` |
| H | 21 unused locale strings and 10 orphaned translator notes, in all 12 languages | `21865047` |
| C | Code only tests reached (the Stremio season filter, the status stream's "final message", wrappers, `PaidTier`) | `5df3e5f2` |
| E | The locked/PRO state of the onboarding checklist; the dev preview is now `?onboarding=1` | `9b490df8` |
| F | Vault-page leftovers: the status stream's badge-only mode, an unused template, CSS, fixtures | `23a0941f` |
| I | The API docs: the swagger spec still listed `/vault` endpoints and models that no longer exist | `f99715be` |
| J | Comments and docs about removed features, plus leftovers found on the way | `ece048e5`, `b4ac2247` |

The summary is in `DEAD-CODE-SCAN.md`.

---

## 6. What stays

- **Core:** the web player, transfer status, Library, Continue Watching, Discover (now on the home page, with per-catalog filters), Stremio addon and catalog sources.
- **Subtitles:** subtitles from the torrent, subtitles inside the video, OpenSubtitles lookups and the AI translation track.
- **API:** the JSON API at `/api/v1` with its key on the profile page, kept at your request. Its published docs now match the code.
- **Languages:** all 12 interface languages, kept at your request.
- **Metrics and PWA:** kept at your request (Metrics is switched off, PWA is only a manifest).
- **Data:** every database table and migration for a removed feature, and the old `vault` database and storage folder. No data was deleted. Those tables' rows are no longer in the profile data export (noted in `docs/data_export.md`).
- **YTS addon:** working, with the new switches.

---

## 7. Smaller finds along the way

- **YTS catalog "not working".** The addon itself was fine. Your machine's LAN address had changed, so the addon URL saved in Webtor pointed at an address that no longer existed. Re-adding it fixed it. A fixed address for the machine would stop it recurring.
- **Watchlist showing 5 but listing 2.** Three bookmarked titles were new releases with no poster yet; the lookup treated "no poster" as "not found", so they were counted but not shown.
- **"The Body" under Movies.** The YTS catalog listed a series as a movie; Webtor saved whatever the catalog said.
- **The logo went home instead of back.** The navbar is redrawn on every page swap, so the first logo handler was lost while a movie played; it now listens on the whole page.
- **Stale API docs.** The published spec promised `/vault` endpoints that return 404, and a test that checked for them kept passing because the spec was stale.
- **A mechanism dead since Vault.** The status stream's "final message" was only ever sent for a vaulted torrent, so it did nothing after the Vault removal.
- **The open instance.** The app warns that anyone who knows the address has full access; an administrator password has since been set.

---

## 8. Problems found and how they were handled

| Problem | Cause | Fix |
|---|---|---|
| Discover page failed to parse after the AI removal | An over-wide edit duplicated a block in `DiscoverApp.jsx` | Caught by the tests, fixed in a follow-up commit (`d387dc88`) |
| Profile page broke partway after removing notifications | A template block was left behind | Found in the log during the rebuild check, fixed before committing |
| Some strings were deleted that the code builds at runtime | The unused-string scan could not see keys assembled in code | Restored, and those groups are now excluded from later scans |
| Shared test helpers were deleted with the tests that held them | Helpers lived inside removed test files | Restored into small shared files |
| The home page template failed to render a badge label | Inside the view, `.Lang` is not the context | Caught by the new render test, fixed with `$.Lang` |
| The back button would have broken after Discover moved | The popstate filter matched every path | Changed to an exact match on the home path |
| Two existing Discover tests asserted the old reset of filters | They expected a catalog to open unfiltered | Updated to the new behaviour |
| A removed function took its explanatory comment with it | The comment was attached to a wrapper | Restored onto the real function |
| A few tests fail only in the full run | Timing under load (`TestStatusStream_*`, one Umami and one `pollProgress` test and similar) | They pass when run alone; not caused by the changes |
| Films stopped after 3–12 minutes with "buffering" and rewound, despite many seeders | The container's autocleaner (defaults: start below 25% free, clean up to 35%) always ran on a disk with ~23% free, every 5 minutes, and deleted the live transcoder folder and torrent data; ffmpeg died and the player lost its segments. Pacing and proxy timeouts were tested and ruled out | `CLEANER_KEEP_FREE: "10%"` and `CLEANER_FREE: "15%"` in `self-hosted/docker-compose.yml`; four films then played to the end without a stall |

---

## 9. Known leftovers

- Long passages in `docs/player.md` and `docs/subtitle_translate.md` about removed features (both carry a note saying they are history), mock-ups in `docs/uikit.html`, the dated plans in `docs/superpowers/`, and the longer comments in `track-picker.js`, `track-dialog.js` and `subtitle-track-reload.js` that still describe uploads (the code they sit beside, such as `dropDeletedTracks`, is still there and probably never runs now).
- Picture-in-picture and the subtitle position work only in Chromium browsers; Firefox and Safari have no API for them. The picture-in-picture window was checked in headless Chromium (the video moved, kept playing, kept its controls) but not seen with subtitles on screen.
- `Player.wiring.test.js` hangs after 91 passing tests, with or without the latest work.

---

## 10. State of the repositories

| Repository | Branch | Latest commit |
|---|---|---|
| Umbrella (`webtor`) | `simplify` | see `git log` (pointer bumps) |
| `web-ui` | `simplify` | `b9e3cc6e` |
| `self-hosted` | `simplify` | `df18a97` |
| `yts-addon` | `simplify` | `3553d25` |

- **Run it:** `cd self-hosted && ./scripts/build-custom.sh && docker compose up -d`, then open `http://localhost:8182`.
- **Go back:** each repo has the tag `stable-pre-simplify`. The tag `simplify-done` marks the end of the first simplification, before the home page work.
- **Pushed:** the `simplify` branches and tags are on `origin`. The search-exit fix is pushed too.
- **Backup:** `self-hosted/scripts/backup.sh [folder]` stops the containers, packs `persist/` into a dated, unencrypted `.tar.gz` (mode 600, default folder `~/webtor-backups`), leaves out the downloaded torrent data by default (`--full` packs it too, so a backup is a few MB instead of 15 GB), reads it through Docker so the database folder is readable, checks the archive and starts the containers again. The archive holds secrets and sits on the same machine unless copied elsewhere.

---

## 11. Where to look

- Per-slice history: `git log` on the `simplify` branch of each repo.
- What changed in the docs: `web-ui/CLAUDE.md` ("This fork" section), `docs/discover.md` and the READMEs.
- Dead-code scan summary: `DEAD-CODE-SCAN.md`.
- Earlier work: `REPORT.md` and `REPORT.pdf` in the umbrella repo.
