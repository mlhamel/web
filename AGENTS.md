# web (mlhamel.github.io/web)

Personal website of Mathieu Leduc-Hamel: a static site built with
[Zola](https://www.getzola.org/) (theme `radion`), plus Python utility scripts
run with `uv` that execute and test the code blocks embedded in blog posts.

## Commands

- serve: `zola serve` (live reload, long-running)
- build: `zola build` (output in `public/`, git-ignored)
- check: `zola check` (broken links; currently exits 1 on 3 pre-existing
  broken external links in `content/` — LinkedIn (HTTP 999, bot-block) and
  `github.com/civican/lobbycanada` (404))
- test: `uv run --no-project pytest tests/ -vvv` (`make test`)
  - single test: `uv run --no-project pytest tests/test_blog_code.py::NAME -vvv`
- lint: `prek run --all-files` (`make lint`; Python-only lint:
  `uv run --no-project ruff check scripts/ tests/`)
- format: `make format` (ruff format + `--fix`, then `npx prettier --write`)
- new post: `make post SLUG=my-post-slug` → `content/blog/<slug>/index.md`
- `make help` lists everything; `make dev-setup` bootstraps the environment.

## Structure

- `content/` — Markdown pages and blog posts with TOML frontmatter
  (`index.md`)
- `templates/`, `sass/`, `static/` — Zola templating, styling, assets
- `themes/radion/` — vendored Zola theme; menu built from
  `config.toml` `[extra]`
- `scripts/` — Python package (hatchling): `run_md_blocks.py`,
  `sync_md.py`, `install-zola.sh`
- `tests/` — pytest suite; `test_blog_code.py` executes code blocks found in
  posts

## Conventions

- Python 3.9+ managed by `uv`; run it as `uv run --no-project` so deps come
  from the uv-managed `.venv` (never system Python).
- Ruff: py39 target, line-length 88, double quotes, isort `scripts` as
  first-party. Formatter config lives in `pyproject.toml`.
- Pre-commit is `prek` (Rust); hooks include trailing-whitespace,
  end-of-file-fixer, check-yaml, debug-statements, mixed-line-ending, ruff +
  ruff-format, prettier (yaml/md/json), GitHub-workflow schema check.
- Blog posts use TOML frontmatter (`+++` … `+++`) with `title`, `date`,
  `description` and `[taxonomies] tags` — not YAML `---`.
- Code blocks in posts are executed by the pytest suite; a snippet must keep
  passing (`make test`) or the post is broken. Current state: 7/9 pass,
  2 fail, pre-existing — `content/blog/sustainability-and-data/index.md`
  imports `pyiceberg` + `duckdb`, which are not in `pyproject.toml` deps.
- CI: `.github/workflows/test.yml` runs `prek run --all-files` and
  `uv run --no-project pytest tests/`; `deploy.yml` reuses it, then
  `zola build` + GitHub Pages. `make lint` + `make test` mirror it locally.
  With the 2 pre-existing test failures above, `test.yml` is red until
  they are fixed.
- `opencode.json` runs in auto mode: file edits and shell commands execute
  without prompt. Still gated: the never-list denies (sudo, `rm`, pipes to
  bash/sh, `eval`, secret files, force/delete-pushes and pushes to
  `master`/`main`) and `git commit`, which stays on `ask` by design.
