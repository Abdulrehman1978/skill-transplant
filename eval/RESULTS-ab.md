# Transplant vs original vs no skill (2026-12-01, MacStudioM4, Claude S65292)
Machine: MacStudioM4 · Agent: Claude Code (Sonnet 5.5) · Operator: Anton

| domain | tasks (paired) | none | original | transplant v0.1 (one pass) | transplant v0.2 (reader without tools + writer) | v0.2 vs original |
|---|---|---|---|---|---|---|
| bug fixing, Osmani TDD skill (hidden unit tests, all green) | 100 | 93 | 79 | 79 | 80 | 8 better, 7 worse, p=1.0 |
| Obsidian syntax, kepano skills (syntax score / clean file) | 134 (Claude configs only) | 96.8% / 72% | 98.3% / 88% | 98.8% / 90% | 99.2% / 93% | clean-file 8 better, 2 worse, p=0.11 |

Reading: in two domains the transplant was statistically indistinguishable from the original, good (Obsidian: helps over none) or bad (TDD: hurts vs none). Non-significance is not proof of equivalence; n is small. Safety and compatibility are what the transplant adds; quality needs the eval gate.
Caveats: one author, Claude-family models only in the Obsidian run, TDD run used 6 configs incl. Codex; originals' scores come from earlier runs of the same harness (same tasks, same configs per task); transplant copies were written by a Sonnet 5.5 headless agent following SKILL.md.
Files: eval/abc-results.jsonl, eval/abc-obsidian-results.jsonl, eval/abc_analyze.py, eval/abc_obsidian.py.
