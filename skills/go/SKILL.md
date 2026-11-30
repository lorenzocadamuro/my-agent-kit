---
name: go
description: "Route a request to the kit skill that fits it, and open that skill: planning or running a code change (\"plan ENG-123\", \"run the plan\"), building a repository's project profile, understanding, reviewing or answering a pull request (\"review this PR\", \"explain these comments\"), merging main into a branch, what a change could break, cutting the AI tells from a text, re-pitching a message that did not land (\"wait, what?\"), or noting and improving the kit itself."
disable-model-invocation: false
when: "any request about a code change, a pull request, a branch behind main, a text to unslop or re-pitch, or the kit itself"
reads: [rules/core.md, skills/go/index.md]
---

# /my:go — one door to the kit

Read first: `${CLAUDE_PLUGIN_ROOT}/rules/core.md` and `${CLAUDE_PLUGIN_ROOT}/skills/go/index.md`.

1. **The running plan's own work goes to the plan.** When a plan in the worktree's `.plans/plan.md` is approved and not done, and the request is part of its work, pick `run`, with that work as its source (`${CLAUDE_PLUGIN_ROOT}/rules/plan-contract.md` § The kit carries the plan it made).
2. **Two independent requests in one message,** each working in its own worktree: read `${CLAUDE_PLUGIN_ROOT}/rules/parallel.md` § Parallel requests and follow it.
3. **Otherwise pick from the index** the skill whose "When" fits the request. A request that names no skill follows the table below.
4. **When two skills fit and lead to different work,** ask the user which one, as `${CLAUDE_PLUGIN_ROOT}/rules/asking.md` says, and wait.
5. **Open the chosen skill,** with the request as its arguments, as `${CLAUDE_PLUGIN_ROOT}/rules/core.md` § Starting another kit skill says.

| Request | Skill |
| --- | --- |
| a plan request that names no skill | `run` when the worktree's plan is approved and not done; otherwise `scope`, said in one line |
| a PR request that names no skill, or pasted comments | `comments` if the text is comments to answer, `learn` with a comment focus if the user wants to learn from them; otherwise ask which skill, as step 4 says |
