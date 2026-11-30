---
name: improve
description: "Grow the `my` kit from real use: no argument lists open notes; `run [skill|ids]` turns the upstream lesson behind open notes into approved changes and ships them after your yes; `audit [folder]` checks each skill's text against the rule on writing for agents and proposes notes."
argument-hint: "note <what happened> | digest [file] | run [skill|ids] [--propose-only] | audit [folder] | log [skill] | method | (none: list open)"
disable-model-invocation: true
when: "\"/my:improve\", \"improve the kit\", \"what's open on the kit\", \"audit the kit's skills\""
reads: [rules/core.md, rules/learning.md, rules/kit-data.md, skills/writing/unslop/SKILL.md]
---

# /my:improve — the kit's improvement loop

How the kit changes: `${CLAUDE_PLUGIN_ROOT}/rules/learning.md` § The kit's improvement loop.

Read first: `${CLAUDE_PLUGIN_ROOT}/rules/core.md`, `${CLAUDE_PLUGIN_ROOT}/rules/learning.md`, `${CLAUDE_PLUGIN_ROOT}/rules/kit-data.md` and `${CLAUDE_PLUGIN_ROOT}/skills/writing/unslop/SKILL.md`.

## Parse `$ARGUMENTS`

| First word    | Mode                                                   |
| ------------- | ------------------------------------------------------ |
| `note`        | Note: read `${CLAUDE_PLUGIN_ROOT}/skills/improve/note/SKILL.md` and follow it with the rest, the user's description |
| `digest`      | Signals, the old name of `note signals`: read `${CLAUDE_PLUGIN_ROOT}/skills/improve/note/SKILL.md` and follow it with `signals` and the optional signals file that follows |
| `run`         | Run: optional skill name, entry ids, `--propose-only`  |
| `audit`       | Audit: the optional kit folder that follows            |
| `log`         | Log: read `${CLAUDE_PLUGIN_ROOT}/skills/improve/log/SKILL.md` and follow it with the optional skill name that follows |
| `method`      | Method: read `${CLAUDE_PLUGIN_ROOT}/skills/improve/method/SKILL.md` and follow it, to list the decision kinds |
| none, `list`  | List open entries                                      |
| anything else | Treat the whole text as a note: read `${CLAUDE_PLUGIN_ROOT}/skills/improve/note/SKILL.md` and follow it with the whole text, and say so in one line |

## List (no argument)

First run `${CLAUDE_PLUGIN_ROOT}/scripts/append-entry.sh check` on the log and on `<data root>/method.md`: ids held twice are listed in one line before the entries, with the offer to renumber the later ones.

Show the open entries of `<data root>/suite-log.md` in the view of `rules/kit-data.md` § Showing entries, under their names of § Old names, grouped by skill and then by suspected cause. End with the count, and one line saying whether a run looks worthwhile. Three or more notes on the same cause are a strong signal; a single vague note may need more evidence first.

## Audit

Read-only on the kit: it writes nothing under the folder it reads (the one given, else `${CLAUDE_PLUGIN_ROOT}`); approved notes go to the log through step 3. For an audit, also read `${CLAUDE_PLUGIN_ROOT}/rules/models.md` and `${CLAUDE_PLUGIN_ROOT}/rules/writing-for-agents.md`.

1. **One agent per skill.** For each skill of that kit (each `SKILL.md` under its `skills/`), start a read-only agent (model: `rules/models.md`), all at once, with the skill's folder and `${CLAUDE_PLUGIN_ROOT}/rules/writing-for-agents.md`: it applies that rule to the skill's text, except § Router skills to a model-invoked skill (`disable-model-invocation: false`), which opens the skill that fits by design, and returns each finding with the line it quotes, the part of the rule it breaks and the smallest fix.
2. **Check each finding** against the line it quotes; drop what the text does not show.
3. **Propose them as notes,** grouped by skill, one line each: the skill, what is wrong, the fix. Each note is saved only on the user's yes, through `${CLAUDE_PLUGIN_ROOT}/skills/improve/note/SKILL.md` with its text (`rules/core.md` § When the user questions or corrects the kit). A skill with no finding gets one line saying so.

## Run

Read `${CLAUDE_PLUGIN_ROOT}/skills/improve/improve/run.md` (next to this file) and follow it with what follows `run`.

Reply: the output that the mode's last step, or the skill it opened, names.
