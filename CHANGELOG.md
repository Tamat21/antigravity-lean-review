# Changelog

## [1.0.0] - 2026-12-02

### Added
- Strictly on-demand Antigravity `lean-review` skill & plugin (`plugin.json`, `skills/lean-review/SKILL.md`, `skills/lean-review/references/audit-and-debt.md`) with zero always-on `rules/AGENTS.md` overhead.
- Unifies diff/PR review (checking connected callers outside the diff), whole-repo quality audit (capped at top 20 verified findings), and `shortcut:` / `ponytail:` debt ledger collection into a single ~80-line skill.
- Strict verification gate (concrete failing input required, zero style nitpicks) and numbered 4-part output (`Must fix` / `Should fix` / `Nice to have`).
- Dual-theme dark/light SVG charts (`assets/savings-dark.svg`, `assets/savings-light.svg`), bilingual RU/EN docs, and CI validation.
