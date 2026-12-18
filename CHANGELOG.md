<!-- markdownlint-disable MD024 no-duplicate-heading -->

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

**Types of changes**: `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`

## [Unreleased]

### Fixed

- `ralphy-weekly.yaml` configures a `github-actions[bot]` git identity before the submodule commit
  (every run failed with `empty ident name`), pins the Claude Code install to `2.1.310`, records the
  template commit in the job summary, and caps the PRD-generation step at `--max-budget-usd 5` with
  `--permission-mode bypassPermissions`, logging `total_cost_usd` to the job summary; the local
  `make ralphy_generate_prd` gets the same flags (#22)
- `ralph_run` and `ralph_init_loop` now run inside the `ralph/` submodule (`make -C ralph`), since
  the included `ralph/Makefile`'s recipes use paths relative to the template's own root, and that
  root is one level deeper here (`ralph/ralph/scripts/...`) than at the superrepo root; same fix in
  `config/prd-generation-prompt.md`, which now points `generate_prd_json.py` at the double-nested
  script with `../docs/PRD.md` so it reads this repo's PRD, not the submodule's own (#22)
- `.scaffolds/contrib.sh`'s `adapter_validate` no longer ends in `|| true`: it now fails when the
  target repo's `make validate`/`make test` fails, and errors clearly when neither target exists,
  instead of silently passing. Added `.scaffolds/contrib.test.sh` (RED-GREEN, no CI wiring yet).
  The template's own `make validate` always exiting 0
  ([template#90](https://github.com/qte77/ralph-loop-cc-tdd-wt-vibe-kanban-template/issues/90)) is a
  separate upstream issue, not fixed here (#22)
- `config/prd-generation-prompt.md`'s Selection step named a stale target (`cc-utils-plugin`
  skills) instead of the ralph-loop template, which `docs/UserStory.md` and
  [template#32](https://github.com/qte77/ralph-loop-cc-tdd-wt-vibe-kanban-template/issues/32) name
  as the only target (#22)

### Added

- `docs/configuration.md`: the two jobs of the workflow, the owner setup before the first run and the
  run settings (Refs #19)
- `config/loop-instruction.md`: the paths and commands that the loop may use when it works on the template
- `.github/dependabot.yml` entries for the `ralph` submodule (monthly) and for the CLI lockfile (weekly)
- `CHANGELOG.md` in Keep a Changelog format (#23)

### Changed

- The `ralph` submodule moves from `0155bd05` to `0352bf66` (three commits). The scripts that the weekly
  workflow calls are unchanged. New in the template: the hosted dry run and its record, and `AGENTS.md`
  as the only agent instruction file there.
- `AGENTS.md` is the only agent instruction file: the `CLAUDE.md` link to it is removed. Claude Code
  loads `AGENTS.md` by itself from 2.1.277 on, and from 2.1.281 on in sessions with telemetry off
- A run opens a PR with one file, `upstream/<run id>.patch`, which nothing in this repo applies
- `config/prd-generation-prompt.md` uses only files that the workflow checks out, names the allowed paths and
  states the PRD format. The two cc-meta skills are gone, because a runner has no session data for them
- `ralphy-weekly.yaml`: the weekly `schedule` trigger is commented out until the workflow secrets exist; `workflow_dispatch` stays (Refs #22 and #19).
- Claude Code `.claude/settings.json` sets `BASH_MAX_OUTPUT_LENGTH` to `15000` and
  `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` to `50` ([docs](https://code.claude.com/docs/en/env-vars))
- `AGENTS.md` asks for a CHANGELOG entry on non-trivial changes (#23)
- README, `AGENTS.md` and `docs/UserStory.md` retarget the repo to the ralph-loop template as its
  self-improvement offspring and state current status (#21)
- README follows the estate doc-structure canon; `AGENTS.md` marketplace reference fixed (#20)
- Agent config standardized: `AGENTS.md` as single source with `CLAUDE.md` symlink, shared rules,
  plugin marketplace, Dependabot (#16)
- `actions/checkout` bumped from v4 to v7 (#17)
- `.github/dependabot.yml` groups `github-actions` updates into
  `actions-security-updates` and `actions-version-updates` (monthly, major versions included)

### Removed

- `make ralphy_generate_prd` and `make ralphy_evolve`, which ran `claude` with `bypassPermissions`.
  `gh workflow run ralphy-weekly.yaml` replaces them

### Security

- `ralphy-weekly.yaml` is split into two jobs. The job that runs agent-written code holds the API key, in the
  `claude-loop` environment, and has no write access. The job with the write token judges the agent's patch
  with the template's scripts and runs nothing that the agent made. `bypassPermissions`, the piped install
  script and `git submodule update --remote` are gone; the Claude Code CLI and bats come from a lockfile
  (Refs #22)
- `actions/checkout` in `ralphy-weekly.yaml` pinned to its full commit SHA; tag refs now fail at
  workflow startup under the repo's Actions allow-list policy
