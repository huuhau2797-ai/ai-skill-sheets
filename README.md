# Your agent isn't dumb. It's untrained.

**6 trap-loaded tasks. With skill sheets, the frontier model caught
47 of 48 checks.**

Unaided, it deleted the unconfirmed draft. With sheets, it listed
candidates and changed nothing.

And on the first task set, a free model plus skill sheets matched the
frontier model: **46/48 both** on machine checks.

[Đọc bản tiếng Việt](README.vi.md)

## The cheat code

Skill sheets: one sheet per skill — when to use it, when not to, the
principles that govern it, and the checkpoints that catch failure
before it ships. Every principle here was written after a real task
went wrong in a working personal AI system, and kept only if it
changed later decisions. Battle-tested, not brainstormed.

- [The method](docs/method.md) — what a skill sheet is and how the
  system loads.
- [The skill map](docs/skill-map.md) — every skill, grouped, with the
  boundaries between skills that are easy to confuse.
- [Selection signals](docs/selection-signals.md) — the triggers that
  pick the right sheet before work begins.
- [Lessons to principles](docs/lessons-to-principles.md) — how a
  failure becomes a rule that sticks.
- The sheets themselves: [always-on](docs/sheets/always-on.md),
  [verification](docs/sheets/verification.md),
  [search](docs/sheets/search.md),
  [presentation](docs/sheets/presentation.md),
  [reasoning](docs/sheets/reasoning.md),
  [root cause](docs/sheets/root-cause.md),
  [data cleaning](docs/sheets/data-cleaning.md),
  [planning](docs/sheets/planning.md),
  [routing](docs/sheets/routing.md).
- [Blank template](templates/skill-sheet-template.md) and
  [review checklist](templates/review-checklist.md) — start your own.

## Proof, not promises

Five measurement runs, raw data included:
[docs/measurement.md](docs/measurement.md), data in
[data/](data/run5-hard-24.jsonl). Trap-loaded tasks built from real
failures: silent file moves, ambiguous deletions, citations that
don't support the claim, totals that dropped rows, negative
conclusions from a search that never finished.

## License

MIT. See [LICENSE](LICENSE).

*Distilled from published research and open-source projects, rewritten
and battle-tested in a working AI system. The ideas belong to their
original authors; the wording, selection and measurement are ours.*

Stop re-teaching your agent the same lesson every session. Give it
the manual.
