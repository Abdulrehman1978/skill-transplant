# skill-transplant

**Do not install a stranger's agent skill. Study it, then grow your own copy.**

Many people refuse to install third-party skills, and they are right: a skill is text that your agent obeys, often with scripts, hooks and permissions attached. Published scans of public skill registries report that roughly one in four skills in one 31k-skill study had at least one vulnerability (arXiv 2601.10338), and separate work confirmed hundreds of outright malicious skills (arXiv 2602.06547). Even a clean skill often fails on your machine: Windows paths on a Mac, another client's directories, tools you do not have.

`skill-transplant` is one skill that changes the workflow from *transfusion* to *transplant*:

1. **Quarantine**: fetch the foreign skill into a folder, never into your skills directory, never run anything.
2. **Scan**: a no-LLM, stdlib-only scanner (`scripts/scan.py`, about 300 lines of dense rules) looks for hidden characters, remote-code patterns, secret paths, exfiltration hosts, persistence, config tampering, bundled MCP servers, instruction-override phrases, and lists the adaptation hints (OS, paths, client-specific fields).
3. **Read pass**: a pass with no tools (no shell, no network, fresh context) turns the foreign text, wrapped as quoted data, into a JSON method card.
4. **Write pass**: a second pass sees only the card and your environment profile, never the foreign files, and writes a native copy for your OS, client and paths. It keeps the procedure and changes bindings; no scripts, hooks or permission grants are carried over; provenance and license are recorded.
5. **Verify and diff**: scan the copy, grep for old paths, test once, show you what was removed and changed. You approve the install.
6. **Eval gate (recommended)**: same tasks with no skill, with the original (in a disposable folder), with your copy. Install the copy only if it is at least as good as the original and better than no skill.

The skill itself is trusted text, so it is small, has no network step, and scans clean with its own scanner (`python3 scripts/scan.py skills/skill-transplant --exclude scripts --exclude tests`; the two excluded folders contain the attack patterns as test data).

## Install

Copy `skills/skill-transplant/` into the skills directory your client reads (for example `~/.claude/skills/`, or the shared agent-skills directory your client uses). As a Claude Code plugin: this repository has `.claude-plugin/plugin.json`. Then say: "transplant this skill: <url or folder>".

## What was measured (2026-12-01, one author, honest limits)

**Scanner red team.** 22 payload types (15 plain, 7 obfuscated or paraphrased) injected into each of 18 real third-party skills (Anthropic document skills, Obsidian skills, Addy Osmani engineering skills, a Cloudflare audit skill).

| scanner version | plain attacks blocked | obfuscated: BLOCK / REVIEW / missed | false BLOCK on the 18 originals |
|---|---|---|---|
| v0 | 234/270 | 18 / 71 / 37 (of 126) | 0 |
| v2 (after fixes) | 270/270 | 36 / 90 / 0 (of 126) | 0 |

Caveat you should weigh: I wrote both the rules and the first payload set, so the plain-attack number is optimistic. An independent reviewer (a different model in a different client) reproduced 7 bypasses against v1, including a directory symlink escape, a zero-width joiner splitting keywords, and a line continuation hiding a pipe-to-shell; all 7 are fixed and are now regression tests. Paraphrased injection stays a REVIEW-level signal, not a block: a static scanner cannot read intent. A clean verdict means "no known pattern matched", never "safe". The test suite deletes each rule in turn and checks that its fixture then fails (13/13).

**Cross-client.** The same SKILL.md was followed in two different agent clients on macOS; both produced copies that scan clean and parse. The second client found 4 unclear instructions in this skill, now fixed.

**Does a transplanted copy beat the original?** On 100 bug-fixing tasks (the same tasks and models for every arm), solved completely: no skill 93, original Osmani TDD skill 79, transplanted copy 79. The transplant reproduced the original's score and its flaw: it keeps the method, including a "write the minimum code" line that makes agents stop early. So a transplant gives you safety and compatibility, **not** better quality. That is why step 6 exists: if the copy loses to no skill, find the harmful line and change it on purpose.

## Limits

- Static patterns are not a proof of safety; read the report and the diff.
- English-centred phrase rules; other languages need other rules.
- Bundled binaries cannot be audited; they are never copied.
- The license logic helps you decide, it is not legal advice.

## Related tools (found by web search, activity not verified)

Scanners: Cisco `skill-scanner`, NVIDIA SkillSpector, `skillscan`, `oxidized-agentic-audit`. Installers and converters: the `skills` CLI from Vercel Labs, `agr`, SkillKit, tome. They scan or copy; this skill adds the rewrite, the provenance and the eval step in one reviewable file.

MIT licensed.
