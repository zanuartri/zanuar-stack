# AGENTS.md

## What this repo is

zanuar-stack is a public, MIT-licensed skill pack that runs coding agents as a small team: one orchestrator, a manager per repo, and a worker and reviewer per ticket. Skills are Markdown procedures plus a few Python standard-library scripts, installed into Claude Code, Codex, omp, OpenCode and Command Code. Users are developers running several agents at once; maintainers keep the procedures, install routes and ticket database consistent across harnesses. There is no application code, package manager or build step.

## Layout

- `skills/<name>/SKILL.md` — one skill: YAML frontmatter (`name`, `description`) plus the procedure. The folder name must equal `name`.
- `skills/orchestrator`, `skills/manager`, `skills/worker`, `skills/reviewer` — the four role skills.
- `skills/setup-zanuar-stack/` — `init_db.py`, `schema.sql` and `tq.py` for the shared SQLite ticket db.
- `skills/watch-pr/pr_watch.py` — local PR watcher; supports `--self-test`.
- `skills/make-verify/references/feature-map.md` — reference used by `make-verify`.
- `db/README.md` — ticket tables, schema and query recipes.
- `adapters/orca/README.md`, `adapters/orca/bots.md` — how roles map to Orca commands and bot mail.
- `scripts/check.sh` — the full check suite; also the CI entry point.
- `scripts/check-ticket-migration.py` — status upgrade test on a legacy db.
- `.github/workflows/portability.yml` — Portability CI.
- `.claude-plugin/plugin.json` — version and plugin manifest for Claude Code and Codex.
- `.claude-plugin/marketplace.json` — marketplace entry.
- `README.md` — user-facing install, lanes and skill tables.
- `CONTRIBUTING.md`, `CHANGELOG.md` — contribution rules and release history.

## Setup in a fresh worktree

No install step and no generated files: a new worktree already contains everything.

```sh
git worktree add ../zanuar-stack-work -b <branch> origin/main
cd ../zanuar-stack-work
python3 --version    # Python 3, standard library only; 3.11 tested
bash --version       # Git Bash on Windows
bash scripts/check.sh
```

Needs Git, Bash and Python 3 on `PATH`. The first run takes roughly 5–30 seconds on a warm machine; it creates no files in the worktree and uses a temporary `HOME` and ticket db. `gh` is needed only by the live PR watcher, not by these checks.

## Verify

- Full suite: `bash scripts/check.sh`
- Focused watcher test: `python3 skills/watch-pr/pr_watch.py --self-test`
- Focused migration test: `python3 scripts/check-ticket-migration.py`
- Frontmatter check (must print nothing):

```sh
for f in skills/*/SKILL.md; do
  n=$(sed -n '2s/^name: //p' "$f" | tr -d '\r')
  [ "$n" = "$(basename "$(dirname "$f")")" ] || echo "$f: bad name '$n'"
  sed -n '3p' "$f" | grep -q '^description:' || echo "$f: missing description"
done
```

- Manifest JSON: `python3 -m json.tool .claude-plugin/plugin.json >/dev/null`

CI runs only `bash scripts/check.sh` (`.github/workflows/portability.yml`) on Ubuntu and macOS for every PR and on pushes to `main`. There is no lint or typecheck step and no Windows CI job.

Reviewers: read the full diff and the worker's evidence (commands, results, SHA), then run `bash scripts/check.sh` plus any focused check for the changed area; trust the worker's other results unless the diff contradicts them. `scripts/check.sh` is cheap, so run it rather than asking for proof. For a skill change, also inspect the frontmatter and the README skill table.

## Known environment failures and traps

Run the same command in a clean worktree at `origin/main` before calling a failure a regression.

- Windows: if `python3` resolves to a `.bat` wrapper (pyenv-win shims do this), `check.sh` fails at `tq.py --file - 1 < file` with `sqlite3.ProgrammingError: Incorrect number of bindings supplied. The current statement uses 0, and there are 1 supplied.` The wrapper drops stdin, so the SQL is empty. Prove it is the environment, not the diff: put the real interpreter directory first on `PATH` (`PATH=/path/to/python:$PATH bash scripts/check.sh`); it passes. CI has no Windows job.
- `init_db.py` and `tq.py` default to the real user db at `~/.orca/tickets/tickets.db`. For experiments set `ZANUAR_DB` to a temporary path (or a temporary `HOME`, as `check.sh` does); never edit a user's ticket db as part of a change.
- A missing `gh` login only matters when the db already has watched PRs; `check.sh` uses a temporary HOME and empty db, so it does not need GitHub access.

## Conventions

- One folder per skill: `skills/<name>/SKILL.md`, frontmatter `name` equal to the folder and a one-sentence `description` that says when to use it.
- Add every new skill to the README skill tables; credit adapted source material in README Credits.
- Any change to `skills/` or other shipped content bumps `version` in `.claude-plugin/plugin.json` (patch for fixes/docs, minor for new behavior or skills) and adds a `CHANGELOG.md` entry in Keep a Changelog format.
- Python scripts use only the standard library and must work on Linux, macOS and Windows. Add assertions to `scripts/check.sh` or `scripts/check-ticket-migration.py` rather than introducing a test framework.
- Keep Markdown short and concrete. Prose files are UTF-8; keep `*.sh` at LF (`.gitattributes` enforces it).
- Branch from `main`, open a small PR, never push to `main` directly.

### Skill install links

A `SKILL.md` change reaches users only through an install route; the repo does not vendor installed copies.

- Claude Code and Codex read the `.claude-plugin/` manifests and load `skills/`; users add the marketplace and plugin (README Install).
- OpenCode and Command Code install through skills.sh (`npx skills@latest add zanuartri/zanuar-stack -g -a opencode|command-code`).
- omp has no skills.sh target; users copy `skills/*` into `~/.omp/agent/skills`.

Validate frontmatter and manifests, run `check.sh`, bump the version, and state the install route in the PR.

## Deploy

There is no deploy or release pipeline. A release is a `version` bump in `.claude-plugin/plugin.json` plus a `CHANGELOG.md` entry; users pick it up through their install route (README Install, CONTRIBUTING.md Versioning). Never push to `main`, and never run a deploy from a ticket.

## Lessons

<!-- managers append one line per FIX round: what went wrong and the rule that prevents it -->
-
