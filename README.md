# learnings-ralphy

> Self-improvement offspring of the [ralph-loop template](https://github.com/qte77/ralph-loop-cc-tdd-wt-vibe-kanban-template): turns learnings from our own repos into tested improvements for the template.

[![License](https://img.shields.io/badge/license-Apache--2.0-58f4c2.svg)](LICENSE)
[![Ralphy Weekly Run](https://github.com/qte77/learnings-ralphy/actions/workflows/ralphy-weekly.yaml/badge.svg)](https://github.com/qte77/learnings-ralphy/actions/workflows/ralphy-weekly.yaml)

## What

> **Status:** not yet running end to end. The workflow is rebuilt and starts by hand only; it waits for the
> [owner setup](docs/configuration.md#owner-setup-before-the-first-run) and its first run.

- Compounds *how we work*: learnings and agent memories from our repos become improvements to the ralph-loop template
- One run: synthesize → PRD → ralph TDD loop → a patch file in a pull request here
- Never pushes to the template; good changes are picked back by the owner
- Sibling of [research-ralphy](https://github.com/qte77/research-ralphy), which does the same for external research

## How

```bash
gh workflow run ralphy-weekly.yaml   # write a PRD from learnings, run the ralph loop, open a PR with the patch
```

Feeds, target and constraints: [docs/UserStory.md](docs/UserStory.md). Owner setup, run settings and
`config/compound.env` variables: [docs/configuration.md](docs/configuration.md). Agent conventions: [AGENTS.md](AGENTS.md).

## Why

Learnings captured in one repo rarely reach the tooling every repo starts from. Turning them into tested template
changes lets improvements compound across every project built on the template. Design:
[template#32](https://github.com/qte77/ralph-loop-cc-tdd-wt-vibe-kanban-template/issues/32).

## Refs

- [docs/UserStory.md](docs/UserStory.md)
- [AGENTS.md](AGENTS.md)
- [ralph-loop template](https://github.com/qte77/ralph-loop-cc-tdd-wt-vibe-kanban-template)
- [template#32 — self-improvement design](https://github.com/qte77/ralph-loop-cc-tdd-wt-vibe-kanban-template/issues/32)
- [research-ralphy](https://github.com/qte77/research-ralphy)
- [ai-agents-research](https://github.com/qte77/ai-agents-research)
- [An Open Agentic Coding Harness](https://qte77.github.io/open-agentic-coding-harness/)

## License

Apache-2.0 - see [LICENSE](LICENSE).
