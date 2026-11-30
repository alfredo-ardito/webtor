# Webtor local setup: full project report

**Made by Claude Code**

Date: 27 November 2026

This report covers everything built and changed on the self-hosted Webtor instance: the Discover and Continue Watching improvements, the YTS addon, the Docker setup, the repository reorganisation, the pull request to the official project, and the network fix.

---

## 1. Summary

| Area | Result |
|---|---|
| Starting point | Self-hosted Webtor all-in-one Docker image at `http://localhost:8182` |
| Discover | "Add from list" addon picker, extra catalog filters (sort, language, genre, year), saved filters |
| Continue Watching | Posters reused from Discover, a remove (✕) button, horizontal scroll arrows |
| New addon | `yts-addon`: a Stremio addon for the YTS catalog with sort, language, genre, year and title search |
| Repositories | Three repos on GitHub plus an umbrella repo grouping them |
| Upstream | Pull request #87 opened on `webtor-io/web-ui` |
| Network | DHCP reservation for the LAN IP used by the addon |
| Removed | Prowlarr (added, then removed completely) |

---

## 2. Where things live

All work sits in one project directory:

```
claude/webtor/
├── self-hosted/    fork of webtor-io/self-hosted (docker-compose, build script)
├── web-ui/         fork of webtor-io/web-ui (the UI changes)
├── yts-addon/      own repo, the YTS Stremio addon
├── screenshots/    local only, ignored by git
├── README.md       umbrella repo readme
├── REPORT.md       this report
└── REPORT.pdf      this report as PDF
```

| Repository | URL | Branch | Notes |
|---|---|---|---|
| Umbrella | github.com/alfredo-ardito/webtor | `main` | Submodules pointing at the three repos below |
| self-hosted | github.com/alfredo-ardito/self-hosted | `main` (also `feat/local-setup`) | Fork of `webtor-io/self-hosted` |
| web-ui | github.com/alfredo-ardito/web-ui | `feat/add-addons-from-list`, `pr/addons-from-list` | Fork of `webtor-io/web-ui` |
| yts-addon | github.com/alfredo-ardito/yts-addon | `main` | Own repository |

To clone everything on another machine:

```sh
git clone --recurse-submodules git@github.com:alfredo-ardito/webtor.git
cd webtor/self-hosted
./scripts/build-custom.sh
docker compose up -d
```

---

## 3. How Discover gets its movie list

Discover shows catalogs from Stremio addons. The default addon is Cinemeta. The browser fetches the catalogs directly from each addon's URL, so an addon must be reachable from the browser and from the webtor container.

---

## 4. Docker setup

- Compose project name `webtor`, fixed container names.
- Service `webtor` uses the local image `webtor-self-hosted:custom`, mapped to port `8182`.
- Service `yts-addon` builds from `../yts-addon`, port `7000`, restarts automatically.
- Data is persisted under `persist/` (`data`, `pgdata`, `storage`, `secrets`), which is ignored by git.
- `scripts/build-custom.sh` builds the forked web-ui as `web-ui-custom:addons`, then builds the all-in-one image with that web-ui spliced in place of the upstream one (it rewrites the `FROM ghcr.io/webtor-io/web-ui:… AS web-ui` line).
- `STREMIO_ADDON_ALLOW_PRIVATE_NETWORK=true` is set. Webtor refuses private addresses for addons by default. You approved this because the instance is local only.
- After the upstream Dockerfile digests were updated, the build script was re-run and finished with exit code 0. The containers were recreated on the new image and answered HTTP 200.

---

## 5. Features added to web-ui

### 5.1 Add from list (addon picker)
- An "Add from list" link in the addon wizard.
- Addons that are already installed are marked.
- Newly added addons are placed last in the list.

### 5.2 Extra catalog filters
- Any catalog `extra` with options (besides `genre`) is shown as its own dropdown next to the genre selector.
- Values are sent to the addon as `name=value` in the catalog URL.
- They are kept in the page URL as `f-<name>` parameters.
- The code changes are in `genres.js` (`catalogExtraFilters`, `cleanExtras`), `discoverReducer.js` (`SET_EXTRAS`), `DiscoverApp.jsx`, `Tabs.jsx` (`ExtraSelectors`) and `client.js`.

### 5.3 Saved filters
- The type, catalog and filters are stored in `localStorage` under `discover-prefs`.
- They are restored when Discover opens without a link. A link with parameters overrides them.
- Switching to another catalog clears that catalog's saved filters.
- Filters are saved per browser.

### 5.4 Continue Watching
- Posters seen in Discover are stored (migration 77, `resource_poster`) and reused.
- A ✕ button on each entry removes it (`POST /watch/dismiss`).
- Previous and next arrows scroll the row horizontally, with a smooth scroll.
- The new strings exist in all 12 locales.

### 5.5 Tests
- Discover tests: 174 of 174 pass, including a new test for filter persistence.
- The full JS suite passed earlier (1543 tests).
- Go tests fail locally because of an existing protobuf registration panic that is unrelated to our changes.

---

## 6. The YTS addon

A small Node.js addon with no dependencies, about 190 lines (`server.js`), packaged in a Docker image.

### 6.1 What it offers
One catalog called **YTS** with these controls:

| Control | Options |
|---|---|
| Sort | Newest added, Top rated, Newest release, Most downloaded, A → Z, Oldest added |
| Sort by year | Newest first, Oldest first |
| Language | 24 languages, from English to Hebrew |
| Genre | 19 genres |
| Year | 2027 down to 1920 |
| Search | Any word that is part of a title, listing every match |

Streams come from the YTS torrent hashes, with a tracker list, named for example "YTS 1080p".

### 6.2 Design notes
- Data source: the YTS API at `movies-api.accel.li`. `yts.mx` is blocked at DNS level.
- The API has no language or year filter. The addon scans pages and filters locally.
- It windows the list at exactly the client's `skip` position over a de-duplicated list, so "Load more" works.
- Per-query results are cached for 15 minutes.
- For a year filter it finds where the year starts using a parallel search, then reads and sorts the year locally.
- For title search it keeps an in-memory title index, built by 6 workers and refreshed every 6 hours.
- Records without an IMDB code, title or a valid year are skipped.

### 6.3 Known limits
- After each restart the title index takes about 3 minutes to build. Until then, search matches whole words only.
- Rare languages and year filters can be slow the first time, then fast from the cache.
- "Most downloaded" inside a year group is approximated by seeders, because the API gives no download count per movie.

### 6.4 How it is added in Webtor
The addon URL is `http://192.168.178.17:7000/manifest.json`. `localhost` is refused by Webtor, so the LAN IP is used.

---

## 7. Problems found and how they were fixed

| Problem | Cause | Fix |
|---|---|---|
| "cannot add Webtor's own manifest URL" | Webtor rejects `localhost` | Used the LAN IP |
| "refusing to connect to private address" | Webtor's egress guard blocks private addresses | Set `STREMIO_ADDON_ALLOW_PRIVATE_NETWORK=true` after your approval |
| "Load more" stopped | Duplicate entries made the client skip count drift | Addon windows at exactly `skip` over a de-duplicated list |
| Language scan returned small batches | Early break in the scan | Removed it; scan continues to a full window |
| Year filter took about 35 seconds | Binary search over pages | Parallel k-ary search (4 to 7 seconds) |
| "Oldest first" started with junk records | Records with year 0 | Skip records with no valid year |
| Python got HTTP 403 from the API | API blocks that client | Used curl |
| Two existing tests failed | Restoring saved filters on catalog switch | Restore only at start; clear saved filters on switch |
| Pushing `yts-addon` failed | The GitHub repo did not exist yet | Repo created, then pushed |
| `build-custom.sh` missing on GitHub | It was only on `feat/local-setup` | Merged into `main` and pushed |

An earlier statement of mine that Webtor had no private-address check was wrong. The check exists, and the flag above is the documented way around it for a local setup.

---

## 8. Repository reorganisation

1. Created `claude/webtor` as the project directory.
2. You forked `webtor-io/self-hosted` in the browser. `web-ui` was already a fork.
3. `yts-addon` became its own repo in its own folder.
4. Screenshots and session files were moved out of the repos into `screenshots/`.
5. web-ui was committed in two commits and pushed. self-hosted was committed (`7ae1f70`) and pushed.
6. `feat/local-setup` was merged into `main` on the fork. The first push was rejected because the fork's `main` had newer upstream commits, so those were merged first. The final push was a normal fast-forward (`061278e`).
7. An umbrella repo `webtor` was created with the three repos as submodules and a readme. It is pushed.

---

## 9. Pull request to the official project

- **PR #87** on `webtor-io/web-ui`: "feat(discover): add addons from a list, extra catalog filters, saved filters, Continue Watching posters".
- Branch `pr/addons-from-list`, rebased onto current upstream `main` with no conflicts.
- Size: 2 commits, 34 files, 715 additions, 39 deletions.
- Migration 77 does not clash, because upstream stops at 76.
- Checks run on the rebased branch: Go build, `go vet` on the touched packages, and the 174 Discover tests, all clean.
- Kept as a single PR, as you decided.
- Next step: wait for maintainer review. Comments or failing checks can be fixed on the same branch and the PR updates itself.

---

## 10. Network: keeping the address stable

- The addon URL contains the LAN IP, so a changed IP breaks YTS in Discover.
- A DHCP reservation was set in the router for this machine (network card `enp3s0`, address `192.168.178.17`).
- The machine currently holds two addresses on the same card (`.17` and `.16`). Only `.17` matters.
- The reservation takes effect at the next lease renewal. To confirm, reconnect or reboot and check `ip -4 addr show enp3s0`.

If the IP ever changes:
1. Find the new IP with `ip -4 -o addr show enp3s0`.
2. Check `curl http://<new-ip>:7000/manifest.json`.
3. In the Webtor profile, remove the YTS addon and add it again with the new URL.
4. Reload Discover. Saved filters for that addon are reset, because they are saved per addon URL.

---

## 11. Removed and dropped items

- **Prowlarr:** added, then removed entirely at your request.
- **`persist.bak`:** an older data backup in `self-hosted/`. You can delete it when you are sure it is not needed.

---

## 12. Open items

| Item | Status |
|---|---|
| PR #87 review | Waiting for maintainers |
| Player hang on one movie | Not diagnosed; probably a slow swarm |
| Torznab indexer ordering bug (`models/torznab_indexer.go`) | Not fixed |
| NATS "consumer not found" warnings | Could be fixed by pinning the fork to the same commit as the self-hosted web-ui digest |
| Shared GitHub topic on the repos (for example `webtor-local`) | To be added by hand |
| `web-ui` submodule branch | Needs switching if the PR branch is deleted after a merge |
| Update flow for upstream changes | Merge or rebase upstream into the forks, then rebuild with `build-custom.sh` |

---

## 13. Useful commands

```sh
# start / stop
cd claude/webtor/self-hosted
docker compose up -d
docker compose down

# rebuild after changing web-ui or upstream digests
./scripts/build-custom.sh && docker compose up -d

# check the services
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8182
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:7000/manifest.json

# addon logs
docker logs yts-addon

# web-ui tests (Discover)
cd claude/webtor/web-ui
node --import ./assets/src/js/test/register.mjs --test 'assets/src/js/lib/discover/**/*.test.js'
```
