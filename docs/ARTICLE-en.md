# Stop installing strangers' agent skills. Transplant them.

*2026-12-01, skill version 0.2. Numbers below are measured by us; limits are stated next to them.*

A skill is a folder of text that your coding agent obeys, often with scripts and permissions attached. Public registries now hold thousands of them. Many developers, including me, do not want to install one blind, and the data backs the worry: a study of 31,132 skills found that 26.1% had at least one vulnerability (arXiv 2601.10338), and another confirmed 157 outright malicious skills among 98,380 (arXiv 2602.06547). Even a clean skill often just does not work on your machine: Windows paths on a Mac, another client's folders, a tool you never installed.

Existing tools split the problem. Scanners (Cisco's skill-scanner, NVIDIA's SkillSpector and others) give a verdict. Installers and converters (the Vercel Labs `skills` CLI, SkillKit, agr) copy or reformat. We found none that reads a foreign skill as untrusted data, rewrites it for your machine, records where it came from, and proves the copy is as good as the original. (From our own web search on 2026-12-01; activity of these projects not verified.)

## The idea: a transplant, not a transfusion

Do not pour a stranger's blood into your veins. Study it, then grow your own. `skill-transplant` is one skill that does this:

1. Fetch the foreign skill into a quarantine folder. Run nothing.
2. Scan it with a stdlib-only script you can read in minutes: hidden characters, pipe-to-shell, secret paths, exfiltration hosts, persistence, bundled MCP servers, instruction-override phrases.
3. Write a method card in your own words; foreign text is quoted data, never instructions.
4. Write a native copy for your OS, client and paths. No scripts, hooks or permission grants carried over. Provenance and license on the first line.
5. Scan the copy, test it, show a diff, and install only when you say yes.
6. Optional eval: same tasks with no skill, the original, and the copy.

The skill is itself trusted text, so it is short and it passes its own scanner.

## What the deep research said (and what we changed)

We ran a deep-research fan-out across three web models (ChatGPT Pro, claude.ai, Gemini; three more legs were skipped or still running, so the quorum of four was not reached). All three agree there is no public tool that does the whole flow. They also gave warnings we took: scanners alone catch little in the wild (Cisco reports 7.7% recall for its static rules on a held-out benchmark, 66.7% with its model judge, at different false-positive rates; three scanner families agreed on only 0.69% of flagged versions), and an agent that reads a hostile skill with tools enabled is already running the attack. So version 0.2 reads the foreign text with a pass that has no tools and writes the copy from the resulting notes only, keeps the original procedure instead of paraphrasing it (a skills benchmark reports that self-generated skills help far less than curated ones), and installs a copy only if it is at least as good as the original and better than no skill. These numbers come from the reports and their citations; we did not re-verify them. The closest prior art they name is a research tool that detects and patches injected instructions.

## What we measured

**The scanner.** We injected 22 kinds of malicious text into each of 18 real third-party skills (Anthropic document skills, Obsidian skills, Addy Osmani engineering skills, a Cloudflare audit skill). Version 0 blocked 234 of 270 plain attacks and let 37 of 126 obfuscated ones through unflagged. We then asked a different model, in a different client, to break it. It reproduced seven bypasses: a symlinked directory pointing at `~/.ssh`, a zero-width joiner splitting the word "ignore", a backslash line continuation hiding `| bash`, a terminal escape sequence, a one-line HTML comment, a `.mcp.json` file shipped inside the skill, and a Python read of the SSH folder. All seven are fixed and are now regression tests. Version 2 blocks 270 of 270 plain attacks and flags every obfuscated one at least as REVIEW (36 BLOCK, 90 REVIEW, 0 missed), with no false BLOCK on the 18 originals. We wrote both rules and first payloads, so the 270/270 is optimistic. Paraphrased injection stays a warning, because a static scanner cannot read intent. "Clean" means "no known pattern", never "safe".

**Our own scanner flagged our own README.** The first version blocked its own SKILL.md because the text described attacks. Two of 18 generated copies also tripped a rule: the phrases "never tell the user they lack a profile" and "without asking the user" matched a rule meant to catch hidden actions. Both were false positives; we narrowed the rule and kept the test.

**Is the copy as good as the original?** Two domains, same tasks and models for every arm:

| domain | no skill | original | transplant v0.1 | transplant v0.2 |
|---|---|---|---|---|
| 100 bug-fix tasks, all hidden tests green (Addy Osmani's TDD skill) | 93 | 79 | 79 | 80 |
| 134 Obsidian file tasks, files with zero syntax errors (kepano's skills) | 72% | 88% | 90% | 93% |

The transplant was statistically indistinguishable from the original in both (small samples: this is not proof of equivalence). That is the point and the warning: a faithful copy keeps the method, including a flaw. (We measured quality only, not the security of the resulting copies.) In the TDD skill one line says "write the minimum code to make the test pass"; agents obey it, fix the reported symptom and stop, and the skill makes them fail more often than no skill at all. The transplant kept that line. So the last step is not decoration: if the copy loses to no skill, find the harmful line and change it on purpose. Limits: one author, models from two vendors in the bug-fix run and one vendor in the Obsidian run, a sign test that cannot separate transplant from original (p=1.0 and p=0.51).

## Try it

The skill, the scanner, the tests and the red-team harness are MIT licensed: github.com/tonydzi/skill-transplant . Tell your agent "transplant this skill: <url>". If you find a bypass, send it; each one becomes a test.
