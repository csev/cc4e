# CC4E agent notes

## tsugi (nested checkout)

`tsugi/` is checked out as a **subfolder** of this course tree, but it stays in its **own** git repo ([tsugiproject/tsugi](https://github.com/tsugiproject/tsugi.git)). Commits and PRs for Tsugi belong in that repo, not in `cc4e`. It is still quite common to debug Tsugi from within this working tree (paths under `cc4e/tsugi/`); see `tsugi/AGENTS.md` for Tsugi-specific agent guidance.

## media-util (shared media tooling)

Lecture media tooling (whisper, `media.yaml` bootstrap, compare scripts, YouTube helpers) lives in a **separate** git repo, not in this tree:

- **Repo:** [csev/media-util](https://github.com/csev/media-util.git) (`media-util`)
- **Usual checkout:** a **peer folder** next to this course root, e.g. `../media-util` when this repo is `cc4e` under the same parent (`htdocs/cc4e` ↔ `htdocs/media-util`)

Course wiring: `media.env` sets `MEDIA_UTIL` and prepends `$MEDIA_UTIL/bin` to `PATH`. Source `media.env` from the course root before running those tools. Docs and workflow live in `media-util/README.md`. Course-specific bits that stay in this tree are `media.env`, `lessons.json`, and `youtube/`. `media.yaml`, `captions/`, and `whisper/` live in `~/Desktop/teach/cc4e-media` (`MEDIA_YAML`, `CAPTIONS_ROOT`, and `WHISPER_ROOT` in `media.env`). Retired masters go in `~/Desktop/teach/media-archive/cc4e-archive`.

After a title or media-file change, source `media.env` and check drift with `compare-lessons.py`. Copy `media.yaml` titles into `lessons.json` with `update-lessons-from-media-yaml.py` (dry-run first, then `--apply`). Catalog vs disk checks use `tv check` from the collection `media.env`.
