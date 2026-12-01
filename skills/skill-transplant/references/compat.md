# Compatibility map for adapting a skill (checked against the scan.py INFO hints)

| Foreign thing | Adapt to |
|---|---|
| `C:\Users\x\...`, `%USERPROFILE%`, backslashes | the user's home from the environment profile, forward slashes, no hardcoded user name |
| `powershell`, `.ps1`, `.exe`, `winget` | the shell and package manager listed under `tools` in the profile (`brew`, `apt-get`, or ask) |
| `osascript`, `open -a`, `pbcopy`, `brew` on Linux or Windows | `xdg-open`, `xclip`, or plain instructions the agent does itself |
| `python script.py` | `python3` if `python` is absent in the profile |
| `~/.claude/skills`, `.codex/`, `.cursor/`, `${CLAUDE_PLUGIN_ROOT}` | the skills directory of the client in use; relative paths inside the skill folder |
| `allowed-tools`, `disable-model-invocation`, `hooks`, `context`, `agent`, `model` | drop unless the target client documents the field; never widen permissions |
| tool names (`AskUserQuestion`, `TodoWrite`, `WebFetch`) | say the action in words ("ask the user", "keep a checklist"); name a tool only if the client has it |
| bundled scripts and binaries | reimplement as instructions; or rewrite a short script and list it in the report |
