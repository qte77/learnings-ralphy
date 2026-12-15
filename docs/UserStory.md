# Self-Evolving Learnings Implementer

## Problem

Operational patterns and agent learnings accumulate across repos but are not
systematically implemented as improvements. Knowledge compounds in LEARNINGS.md
and AGENT_LEARNINGS.md files but decays without action.

## Users

- ralph-loop template (the target: every project started from it benefits)

## Value

Automatically distill recurring patterns into tested improvements to the
ralph-loop template, so it compounds *how we work*. Design:
[template#32](https://github.com/qte77/ralph-loop-cc-tdd-wt-vibe-kanban-template/issues/32).

## Feeds

- ai-agents-research `docs/learnings/`: the cross-repo digest and the learnings
  collected from our public repos
- ai-agents-research `AGENT_LEARNINGS.md`

The weekly workflow reads only these public files. Local Claude Code session
memory and plans never reach a runner (#19).

## Stories

- Read the collected learnings, extract recurring, actionable patterns
- Generate PRD with stories for highest-impact template improvements
- Implement via strict TDD (Red-Green-Refactor)

## Constraints

- Must not break existing functionality
- Uni-directional: changes land via pull request in this repo, never pushed to
  the template; the owner picks good changes back (mechanism open in #32)
- Cost and iteration limits per run: see [configuration.md](configuration.md)
