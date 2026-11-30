---
name: wait-what
description: "Stop. That last message did not land: re-pitch it."
disable-model-invocation: true
when: "\"/my:wait-what\", \"wait, what?\""
reads: [rules/core.md]
---

Read first: `${CLAUDE_PLUGIN_ROOT}/rules/core.md`.

Wait, I don't understand where you've got to here. Re-pitch that: give me a little bit of context, and use the ubiquitous language from `GLOSSARY.md` (follow `GLOSSARY-MAP.md` to the right one if the repo has more than one).

Use also the terms of the glossary that `/my:learn` keeps, `<data root>/study/glossary.md` (the data root is the one the user named, else `$MY_AGENT_KIT_HOME`, else `~/.my-agent-kit/`), when it exists.
