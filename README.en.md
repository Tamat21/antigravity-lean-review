[Русский](./README.md) | **English**

# antigravity-lean-review

[![Google Antigravity](https://img.shields.io/badge/Google%20Antigravity-On--Demand%20Skill-4285F4?style=flat-square)](https://github.com/Tamat21/antigravity-lean-review)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](./LICENSE)
[![CI](https://github.com/Tamat21/antigravity-lean-review/actions/workflows/ci.yml/badge.svg)](https://github.com/Tamat21/antigravity-lean-review/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Tamat21/antigravity-lean-review?style=flat-square)](https://github.com/Tamat21/antigravity-lean-review/releases/latest)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-blue?style=flat-square)](./plugin.json)
[![Impact](https://img.shields.io/badge/Bugs%20outside%20diff-100%25%20vs%2078%25%20%7C%200%20AGENTS.md%20cost-1A7F37?style=flat-square)](#impact--footprint)

**`antigravity-lean-review` is a strictly on-demand code review, whole-repo audit, and `shortcut:` debt ledger skill for Google Antigravity.** It ships with zero always-on `rules/AGENTS.md` overhead (`~60` tokens for a single skill description) and catches regressions in connected callers outside the diff.

## Impact & Footprint

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/savings-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/savings-light.svg">
  <img alt="antigravity-lean-review impact chart for Google Antigravity" src="./assets/savings-dark.svg" width="100%">
</picture>

| Metric | Value | Source |
| :--- | :--- | :--- |
| Planted issues detected | `100%` (vs `87%` no skill) | Ponytail 5 review benchmark |
| Breakages outside the diff | `100%` (vs `78%` no skill) | Ponytail 5 review benchmark |
| Background prompt cost | `~60` tokens/turn (`+0.17M` cache/week, `0` always-on rules) | 7-day log baseline (`2,780` turns) |
| Review time & verbosity saved | `~5–15 min/wk`, `~0.5–1.5M` cache, `~50–120k` output | 9 real review sessions / 7 days |

## Three Modes in One Read-Only Skill

1. **Diff / PR / Commit Review (default)**: reads connected callers, callees, tests, and config before reporting. Ranks findings in strict priority (`Bug -> Risk -> Scale -> Missing test -> Speed -> Lean`), drops any finding without a concrete failing input, and numbers items continuously so you can reply `"fix 2 and 5"`.
2. **Whole-Repo / Folder Audit** (progressive-disclosure `references/audit-and-debt.md`): maps entry points and exports first (pairs cleanly with `ast-grep outline`), traces high-consequence data flows, and caps output at the top 20 verified issues.
3. **Shortcut Debt Ledger**: scans `shortcut: <limit>, <when to upgrade>` (and legacy `ponytail:`) comments via `git grep`, grouping deferred trade-offs and flagging `[no-trigger]` markers that risk silently rotting.

## Installation

### Option 1: Global Plugin

**Windows (PowerShell):**

```powershell
$pluginsDir = Join-Path $HOME ".gemini\config\plugins"
New-Item -ItemType Directory -Force -Path $pluginsDir | Out-Null
git clone https://github.com/Tamat21/antigravity-lean-review.git (Join-Path $pluginsDir "lean-review")
```

**macOS / Linux:**

```bash
mkdir -p ~/.gemini/config/plugins
git clone https://github.com/Tamat21/antigravity-lean-review.git ~/.gemini/config/plugins/lean-review
```

### Option 2: Skill Only

Copy `skills/lean-review` to `~/.gemini/config/skills/lean-review` (global) or `.agents/skills/lean-review` (workspace).

## Google Antigravity Token-Saving Suite

| Repository | Focus | Verified Impact |
| :--- | :--- | :--- |
| [antigravity-codemode](https://github.com/Tamat21/antigravity-codemode) | QuickJS WASM REPL + lazy MCP gateway | `−24.9%` turns, `−12.6%` quota, `~2.7–4.1h` saved / 10 days |
| [antigravity-lean-coding](https://github.com/Tamat21/antigravity-lean-coding) | Minimal complete diffs + zero re-reads | `−18.6%` cost, `−20.5%` time, `−32.7%` code/test volume |
| [antigravity-read-guard-lite](https://github.com/Tamat21/antigravity-read-guard-lite) | Silent `PreToolUse` `read_file` cap + context rules | `−5–8%` quota & `~1–1.5h` auto (`−10–15%` with `/compact`) |
| [antigravity-ast-grep](https://github.com/Tamat21/antigravity-ast-grep) | Tree-sitter `outline`, AST search & batch codemods (no MCP) | `−35–60` turns, `~8–15M` cache & `~16–30m` / 7 days |
| [antigravity-lean-review](https://github.com/Tamat21/antigravity-lean-review) | On-demand diff review, repo audit (bugs outside diff) & `shortcut:` ledger | `100%` bugs outside diff (vs `78%`), `~5–15m/wk`, zero always-on rule cost |
| [antigravity-cache-shield](https://github.com/Tamat21/antigravity-cache-shield) | Prompt Cache shield (Plan Mode, images `>=150K`, TTL) | `−5.4–7.6%` quota auto (up to `−10.1%` w/ TTL notices) |
| [antigravity-token-audit](https://github.com/Tamat21/antigravity-token-audit) | On-demand session profiler, MCP diet & before/after CLI | Read-only 2s audit, `0` always-on rules, `0` hooks |

## Attribution & License

Adapted from `ponytail-review`, `ponytail-audit`, and `ponytail-debt` in [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) (MIT © Dietrich Gebert), unified into a single on-demand skill for Google Antigravity.

[MIT](./LICENSE)
