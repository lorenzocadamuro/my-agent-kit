---
name: add-skill
description: "Add a skill to the kit from a pasted text or a link: look for an existing skill with the same job and for conflicts with the constitution, then adapt it to the kit's template with its source and its smoke case, if any, and ship it after your yes."
argument-hint: "<pasted skill text | link>"
disable-model-invocation: true
when: "\"/my:add-skill\", \"add this skill to the kit\""
reads: [rules/core.md, rules/learning.md, rules/kit-data.md, rules/asking.md, rules/writing-for-agents.md, CONSTITUTION.md, skills/improve/improve/run.md]
---

# /my:add-skill — bring a skill into the kit

Read first: `${CLAUDE_PLUGIN_ROOT}/rules/core.md`, `${CLAUDE_PLUGIN_ROOT}/rules/learning.md`, `${CLAUDE_PLUGIN_ROOT}/rules/kit-data.md`, `${CLAUDE_PLUGIN_ROOT}/rules/asking.md`, `${CLAUDE_PLUGIN_ROOT}/rules/writing-for-agents.md`, `${CLAUDE_PLUGIN_ROOT}/CONSTITUTION.md` and `${CLAUDE_PLUGIN_ROOT}/skills/improve/improve/run.md`.

It works and ships as `/my:improve run` does, by `run.md`: its **Preflight**, its constitution check (**Check it against the constitution first**), and its steps from **For each approved change** (the kit worktree) to **Ship**, with the steps below as the change; its **Activity** line, with mode `improve:add-skill`. Steps 1 to 3 run before that worktree exists, and read the kit where the preflight says (at `origin/main`). `<kit>` below is that worktree.

1. **Read the candidate:** the pasted text, or the link, read-only (a repository file through `gh api` at a commit). Save it in the session scratchpad. Note its source (the link at that commit, or "pasted by the user") and its license. A pasted text that names no other author is the user's own; a text by another author whose license does not allow adapting it stops here: say so, and write nothing.
2. **Check it against the constitution,** as that constitution check says, for each thing the candidate does or tells an agent to do. When one contradicts a clause or a "What the kit must not become" bullet, stop and write nothing: quote the candidate's line, name the clause, and say that only the user can amend the constitution.
3. **Look for the same job.** Run `${CLAUDE_PLUGIN_ROOT}/scripts/skill-overlap.sh --root <kit at origin/main> <candidate file>`, the kit at `origin/main` being an export in the scratchpad (`git -C <kit source> archive origin/main | tar -x -C <folder>`; without git, `${CLAUDE_PLUGIN_ROOT}`), and read the skills it ranks first. A shared word is not the same job: the same job means the same input and the same result for the user. When an existing skill does the candidate's job, write nothing and ask one question (`rules/asking.md`), naming that skill: integrate (its useful parts go into the existing skill, as a `/my:improve run` change), improve (the existing skill stays and takes only what the candidate does better), or add (a separate skill whose `when` says how the two differ). Otherwise say in one line which skill came closest and why its job differs.
4. **Its smoke case first, when a small fixture reaches the skill's main promise,** from `eval-template.md` (next to this file) and `evals/README.md` § A new case, written in `<kit>` and run there before the skill exists: that kit is its mutant. Keep the case only if it fails there; when it passes there, or no small fixture reaches the promise, the skill has no case: say so in one line, and the fresh review checks its wording.
5. **Adapt it** in `<kit>` to `skill-template.md` (next to this file), in the area the user named or the one its job fits, until each check that template lists holds, its source and adaptations written where the template says. Apply `${CLAUDE_PLUGIN_ROOT}/rules/writing-for-agents.md` to the text until each of its sections holds for it.
6. **Make `<kit>/scripts/check.sh` pass,** then go on with `run.md` from **Run the gates** to **Ship**, showing the diff; a new skill is a minor version.
7. **The closing step** (`rules/learning.md`).

Reply: the stop and its clause, the question with the existing skill it names, or the added skill with its folder, its smoke case, if any, the diff and the ship question; then the pending signals.
