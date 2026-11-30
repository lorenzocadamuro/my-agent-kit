---
name: log
description: "Show the history of kit notes and the versions that fixed them"
argument-hint: "[skill]"
disable-model-invocation: true
when: "\"/my:log\""
reads: [rules/core.md, rules/verifying.md, rules/kit-data.md]
---

# Log

Read first: `${CLAUDE_PLUGIN_ROOT}/rules/core.md`, `${CLAUDE_PLUGIN_ROOT}/rules/verifying.md` and `${CLAUDE_PLUGIN_ROOT}/rules/kit-data.md`.

Read `<data root>/suite-log.md` and show every entry, or one skill's (a filter on a skill matches every mode of it), in the view of `rules/kit-data.md` § Showing entries, under their names of § Old names: newest first within the open and within the closed ones, each closed one with the version that fixed it. End with the totals by state.

Reply: that view and the totals.
