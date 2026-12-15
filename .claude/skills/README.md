# Expo's skills (copied)

These are Expo's official Claude Code skills, copied from
[expo/skills](https://github.com/expo/skills) — `plugins/expo/skills` at
commit `6ec5639` (plugin 1.17.11). MIT, see `LICENSE`. They are copied rather
than installed as the `expo@claude-plugins-official` plugin on purpose: the
plugin also registers the Expo MCP server and a usage-telemetry hook, and this
project uses neither.

## Refresh them on every template release

Copies don't update themselves. Each time this template is released, pull the
latest from expo/skills and re-apply the same edits:

1. Clone `https://github.com/expo/skills` (shallow is fine) and replace every
   folder here with `plugins/expo/skills/<name>`. Keep `LICENSE` current.
2. Leave out `expo-skill-feedback` (feedback + telemetry) and `eas-simulator`
   (drives remote simulators over an MCP server).
3. Strip the trailing `## Submitting Feedback` section from every `SKILL.md`,
   and delete the `expo-skill-feedback` and `eas-simulator` lines from
   `expo-overview/SKILL.md`'s list.
4. Keep Expo's agent CLI out: `expo-overview`'s shared setup rules route every
   Expo command through `npx --yes @expo/agent-cli@latest` (experimental, fetched
   at `@latest` on each run, and the channel the feedback footers report
   through). Delete that bullet, including its trailing paragraph, and put the
   standard commands back in the bullets that mention it: `npx create-expo-app@latest`
   to start an app, read the `expo` version in `package.json` for the SDK,
   version-pinned docs URLs, and `npx expo install <pkg>`. Take the wording from
   the previous copy of `expo-overview/SKILL.md` in git. Since plugin 1.17 the
   other skills and their references use the agent CLI too: turn `install`,
   `start`, `prebuild`, `config`, `customize`, `export` and `run:*` back into
   `npx expo …`, `doctor` into `npx expo-doctor`, `new` into
   `npx create-expo-app@latest`, drop it from `allowed-tools`, and keep the
   previous copy's passage where the command has no plain equivalent (`dev`,
   `status`, `navigate`, `runtime:eval`).
5. Check nothing points back: `grep -rnE --exclude=README.md 'submit-expo-feedback|expo-skill-feedback|eas-simulator|mcp\.expo|agent-cli' .claude/skills`
   prints nothing.
6. Update the commit and plugin version above and in `CLAUDE.md`, and note any
   skills Expo added or removed in the release commit.
