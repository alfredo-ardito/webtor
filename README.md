# Webtor, local setup

**Made by Claude Code**

Umbrella repo for my self-hosted [Webtor](https://github.com/webtor-io) setup.
It holds no code of its own: it pins the three repos that make up the project, side by side.

| Folder | Repo | What it is |
|---|---|---|
| `self-hosted/` | [alfredo-ardito/self-hosted](https://github.com/alfredo-ardito/self-hosted) | Fork of `webtor-io/self-hosted`: docker-compose, persistence under `persist/`, build script |
| `web-ui/` | [alfredo-ardito/web-ui](https://github.com/alfredo-ardito/web-ui) | Fork of `webtor-io/web-ui`: addon picker, catalog filters, Continue Watching posters/scroll/remove (upstream PR #87) |
| `yts-addon/` | [alfredo-ardito/yts-addon](https://github.com/alfredo-ardito/yts-addon) | Stremio addon for the YTS catalog: sort, language, genre, year, title search |

## Get started

```sh
git clone --recurse-submodules git@github.com:alfredo-ardito/webtor.git
cd webtor/self-hosted
./scripts/build-custom.sh     # builds the forked web-ui and the all-in-one image
docker compose up -d          # webtor on http://localhost:8182, yts-addon on :7000
```

Then in Webtor add the addon with `http://<your-LAN-IP>:7000/manifest.json`
(`localhost` is refused by Webtor; the compose file sets
`STREMIO_ADDON_ALLOW_PRIVATE_NETWORK=true` so a LAN address is allowed).

The folder layout matters: `docker-compose.yml` builds `../yts-addon` and
`build-custom.sh` builds `../web-ui`.

## Updating

Each folder is a normal git repo pinned to a commit. After pushing in a sub-repo:

```sh
git add self-hosted web-ui yts-addon   # whichever moved
git commit -m "Bump submodules" && git push
git submodule update --remote          # pull the latest of every tracked branch
```

## Backup

`self-hosted/scripts/backup.sh [destination-dir]` stops the containers, packs `persist/` into a dated, unencrypted `.tar.gz` (mode 600, default folder `~/webtor-backups`), checks it and starts the containers again. By default it leaves out the downloaded torrent data (`persist/data`, tens of GB, fetched again on demand), so a backup is a few MB: the database, the secrets, the posters. `--full` packs everything. The archive holds secrets and sits on the same machine unless you copy it elsewhere.
