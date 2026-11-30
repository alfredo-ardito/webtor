# Dead-code scan of `web-ui` (30 November 2026)

**Made by Claude Code.** The scan found code, tests, strings, docs and assets left behind by the features this fork removed. Everything below is done and merged into `simplify` in `web-ui`. Database tables and migrations were not touched.

Tools: `deadcode` and `staticcheck` for Go, an import-graph script for JS, and plain scans for templates, locale keys, CSS and docs.

## What was removed

| Group | What | Result |
|---|---|---|
| A | Go functions and fields nobody called (watched/rated filters, library lookups, URL alias resolver, language helpers, others) | 17 removed |
| B | The `models/ai_enrich` package | removed |
| C | Code only tests reached: the Stremio season filter, the status stream's "final message", three thin wrappers in `hls.go`, `PaidTier`, `Meter.Rate` | removed, tests repointed or deleted |
| D | Unused test helpers, constants and types | removed |
| E | The locked/PRO state of the onboarding checklist (everyone counts as paid here); dev preview is now `?onboarding=1` | removed, `docs/onboarding.md` rewritten |
| F | Vault-page leftovers: the status stream's badge-only mode, unused templates and CSS, dashboard fixtures | removed |
| G | `deleteFromList.js` and `themeSelector.js` | removed |
| H | 21 unused locale strings and 10 orphaned translator notes, in all 12 languages | removed |
| I | The API docs: `/vault` endpoints and models were still in the swagger spec | regenerated, `docs/api.md` fixed |
| J | Comments and docs about removed features; leftovers found on the way (pledge/Vault error keys, the `'ai'` watchlist source, the unused `EIURL` field, unused promo and notification CSS, three unused Sintel files in `pub/`) | reworded or removed |

## Left on purpose

- Test constructors and `models/pgtest`, `metricstest` (test infrastructure), and `EpisodeKey.String` (called implicitly).
- Long passages in `docs/player.md` and `docs/subtitle_translate.md` about the removed upload and offer features; both have a note saying they are history.
- Mock-ups of removed cards in `docs/uikit.html`, the dated plans in `docs/superpowers/`, and about 20 comment lines in `lib/player/*.js` that still say "upload".
- The Stremio manifest text still says playing through Webtor "needs a paid Webtor plan" (user-facing copy, your call).
- Tables of removed features stay in the database; their rows are no longer in the profile data export (noted in `docs/data_export.md`).
