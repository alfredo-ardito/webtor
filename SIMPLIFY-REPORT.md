# Webtor simplification: full report

**Made by Claude Code**

Date: 29 November 2026

This report covers the work done to make the self-hosted Webtor instance simpler: what was analysed, what was removed slice by slice, how each step was checked, what went wrong along the way, and what is left. It follows the earlier project report (`REPORT.md`), which covers the Discover changes, the YTS addon and the Docker setup.

---

## 1. Summary

| Item | Result |
|---|---|
| Goal | Make the self-hosted Webtor app much simpler, keeping what is tested and working |
| Method | A safety tag and a `simplify` branch in all four repos, then one slice at a time, each tested, rebuilt, checked and committed only on request |
| `web-ui` | 15 commits, about 630 files changed, about 98,000 lines deleted, about 1,100 added |
| `self-hosted` | 7 commits, 63 files changed, about 9,200 lines deleted |
| Umbrella repo | 16 pointer-bump commits |
| `yts-addon` | Untouched |
| Tests at the end | Go passes. JS: 1,347 tests; the last full run had one failure, an Umami timing test that passes when run alone (see section 6) |
| Pushed to GitHub | Nothing. Everything is local on the `simplify` branch |

---

## 2. How the work was organised

1. **Safety first.** Before any change, the tag `stable-pre-simplify` and the branch `simplify` were created in all four repositories (umbrella, `self-hosted`, `web-ui`, `yts-addon`). The tag restores the version that worked before any cut.
2. **Analysis.** The app was analysed and the cuts were proposed in three tiers: configuration and clutter (Tier 1), unused features (Tier 2) and deeper changes (Tier 3).
3. **Slices.** Each slice followed the same loop: find the code and its dependants, delete it, make the build pass, fix or remove the tests that covered it, rebuild the Docker image, check the pages and logs in the running container, then commit only when asked.
4. **Decisions stayed with you.** Features that might be in use (Stremio, subtitles, ZIP downloads, languages, the API) were asked about before anything was removed.

---

## 3. What was removed, slice by slice

| # | Slice | What went | Commit (`web-ui`) |
|---|---|---|---|
| 1 | Config and clutter (Tier 1) | In `self-hosted`: Vault switched off, upstream tests, CI workflows and Renovate config removed | `72b2785` (`self-hosted`) |
| 2 | Payments and donations | `/donate`, `/trial`, offers and payment services, winback and tier-welcome mails, the Stremio paywall video, the plan box and the player lock card (Go, templates and JS) | `705f934d` |
| 3 | Marketing and SEO | `/about`, `/support`, `/legal`, the sitemap, IndexNow, `llms.txt`, 20 tool landing pages, the abuse-report service, the footer links | `d1ef3403` |
| 4 | AI features | AI recommendations in Discover, the AI enrichment fallback and the shared AI client (AI *subtitle* translation stays) | `e0073277`, fix `d387dc88` |
| 5 | WebDAV, S3 handler, release subscriptions | The user-facing WebDAV and S3 endpoints, release subscriptions with their mails, bell and cron job, and the shared `libfs`/`vfs` code | `8d53db0a` |
| 6 | Profile tier card | The "Free / Unlimited bandwidth / Ad-free" card, which meant nothing on a single-user instance | `59f7eba3` |
| 7 | Dead CSS and locale strings | About 1,300 unused translation strings in each language file and about 50 CSS rules | `9cbdfb85` |
| 8 | Documentation | Docs for removed features deleted, `CLAUDE.md` and README trimmed, a "This fork" note added | `9f303db7` |
| 9 | Torznab indexers and streaming backends | The Torznab client and profile section, Real-Debrid and TorBox, and the per-user backend list; streams now always play through Webtor | `110df333` |
| 10 | Embeds | The `/embed` pages, the Embed Domains list, the embed job, the player's Embed button and the embed-only restart paths | `efc81c71` |
| 11 | Notifications and speed test | The bell and feed, mail sending, SMTP settings, the notification cron job, `/speedtest` and its links | `39696bd6` |
| 12 | Uploaded user subtitles | "My Subtitles" upload, the `/user-subtitle` route and the upload UI in the player | `2ef810c4` |
| 13 | Wording fix | The Discover Only text no longer mentions indexers (English only) | `47584d07` |
| 14 | Vault | The Vault client, `/vault` page, nav link, profile section, pledge button and modal, API routes, onboarding step, export entries; in `self-hosted` the Vault service, its database, bucket, cron jobs and two NATS consumers | `d3454497` (`web-ui`), `17e260c` (`self-hosted`); a leftover test removed in `27f21126` |

---

## 4. What stays

- **Core:** the web player, transfer status, Library, Continue Watching, Discover (with the extra catalog filters and saved filters added earlier), Stremio addon and catalog sources.
- **Subtitles:** subtitles from the torrent, subtitles inside the video, OpenSubtitles lookups and the AI translation track.
- **API:** the JSON API at `/api/v1` with its key on the profile page, kept at your request.
- **Languages:** all 12 interface languages, kept at your request.
- **Metrics and PWA:** kept at your request (Metrics is switched off, PWA is only a manifest).
- **Data:** every database table and migration for a removed feature, and the old `vault` database and storage folder. No data was deleted.
- **YTS addon:** unchanged and still working.

---

## 5. Smaller finds along the way

- **YTS catalog "not working".** The addon itself was fine. Your machine's LAN address had changed from `.17` to `.16`, so the addon URL saved in Webtor pointed at an address that no longer existed. Re-adding it with the new address fixed it. A fixed address for the machine would stop it recurring.
- **The "Free" card.** On your instance every account got a made-up "Free" tier, so the card was removed.
- **Streaming Backends and Torrent indexers.** Explained, then removed at your request.
- **Embed Domains and API.** Explained; Embed Domains was removed and the API kept.

---

## 6. Problems found and how they were handled

| Problem | Cause | Fix |
|---|---|---|
| Discover page failed to parse after the AI removal | An over-wide edit duplicated a block in `DiscoverApp.jsx` | Caught by the tests, fixed in a follow-up commit (`d387dc88`) |
| Profile page broke partway after removing notifications | A template block was left behind | Found in the log during the rebuild check, fixed before committing |
| Some strings were deleted that the code builds at runtime | The unused-string scan could not see keys assembled in code (`discover.type.*`, list-editor messages) | Restored, and those groups are now excluded from later scans |
| Shared test helpers were deleted with the tests that held them | Helpers lived inside removed test files | Restored into small shared files |
| A few tests failed only in the full run | Timing under load (`TestStatusStream_*`, one Umami and one `pollProgress` test) | They pass when run alone; not caused by the changes |

---

## 7. Known leftovers

- The status view code still contains the unreachable "vaulting/vaulted" display states and their debug previews (left on purpose; removing them is a rewrite of the most delicate part of the app).
- The "indexers" word remains in the Discover Only setting in the 11 non-English languages.
- Many large docs under `docs/` still mention removed features in passing; the `CLAUDE.md` "This fork" note says they are historical.
- Comments in some JS files still mention uploads or Vault.
- `self-hosted/persist.bak` (4.7 GB, owned by root) can only be deleted by you: `sudo rm -rf self-hosted/persist.bak`.

---

## 8. State of the repositories

| Repository | Branch | Latest commit |
|---|---|---|
| Umbrella (`webtor`) | `simplify` | `199ce6e` |
| `web-ui` | `simplify` | `27f21126` |
| `self-hosted` | `simplify` | `17e260c` |
| `yts-addon` | `simplify` | `dae5f08` (unchanged) |

- **Run it:** `cd self-hosted && ./scripts/build-custom.sh && docker compose up -d`, then open `http://localhost:8182`.
- **Go back:** each repo has the tag `stable-pre-simplify`.
- **Push later:** nothing has been pushed. If you decide to, the `simplify` branches can be pushed and the umbrella pointers will resolve.

---

## 9. Where to look

- Per-slice history: `git log` on the `simplify` branch of each repo.
- What changed in the docs: `web-ui/CLAUDE.md` ("This fork" section) and the READMEs.
- Earlier work: `REPORT.md` and `REPORT.pdf` in the umbrella repo.
