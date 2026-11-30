---
name: comments
description: "Triage PR comments from bots or colleagues against the code: for each, a class, a weight, a proportional action and a reply draft (short for a bot, one explaining reply for a colleague's review); posts only after your yes."
argument-hint: "[PR number or URL] [comment URL | new | all]"
disable-model-invocation: true
when: "\"/my:comments\", \"explain these bot comments\", \"is this Bugbot finding real\", \"help me answer this review\", \"new comments on my PR\""
reads: [rules/core.md, rules/plan-contract.md, rules/learning.md, rules/verifying.md, rules/repository.md, rules/kit-data.md, rules/asking.md, rules/reviewing.md, skills/writing/unslop/SKILL.md]
---

# /my:comments — what each comment means, and what to do about it

Read first: `${CLAUDE_PLUGIN_ROOT}/rules/core.md`, `${CLAUDE_PLUGIN_ROOT}/rules/plan-contract.md`, `${CLAUDE_PLUGIN_ROOT}/rules/learning.md`, `${CLAUDE_PLUGIN_ROOT}/rules/verifying.md`, `${CLAUDE_PLUGIN_ROOT}/rules/repository.md`, `${CLAUDE_PLUGIN_ROOT}/rules/kit-data.md`, `${CLAUDE_PLUGIN_ROOT}/rules/asking.md`, `${CLAUDE_PLUGIN_ROOT}/rules/reviewing.md` and `${CLAUDE_PLUGIN_ROOT}/skills/writing/unslop/SKILL.md`.

**Activity:** follow `${CLAUDE_PLUGIN_ROOT}/rules/kit-data.md` § The activity file.

## Arguments

| Argument        | What it selects                                                                                          |
| --------------- | -------------------------------------------------------------------------------------------------------- |
| PR              | A number or URL, or else the PR of the current branch                                                    |
| `new` (default) | Unresolved threads, plus review bodies and general comments created since the last run (the triage log, step 1) |
| `all`           | Every unresolved thread, plus review bodies and general comments                                          |
| A comment URL   | Just that comment                                                                                        |

**Pasted comments,** when `gh` is unavailable: start at step 2 with the pasted text and without the triage log, and end at step 6's output and drafts, posting nothing; then the closing step (step 9).

## Steps

1. **Collect** with the collection of `${CLAUDE_PLUGIN_ROOT}/skills/pr/review/SKILL.md` step 1 (its `gh pr view` field `reviews` and its paged thread query), complete when that step says, and the issue comments through `gh api --paginate repos/<owner>/<repo>/issues/<n>/comments`, whose numeric ids the triage log already holds. Then read **the triage log**, `<worktree>/.plans/comments-state.json` (outside a worktree, in the scratchpad): the last run's time, and the ids already triaged, each with its group.
2. **Group duplicates.** Several bots, or a bot and a human, often flag one root cause. Group by root cause, not by text, and keep one entry per group that lists every comment URL.
3. **Check each group against the code at HEAD:**
   - Is the issue still present? Has a later commit already fixed it? Compare the comment's commit with HEAD.
   - Read the code the comment points to, plus its callers and tests.
   - Classify the group as **real** (a claimed bug, above all one a bot marks uncertain, only once reproduced through the production caller: `rules/verifying.md`, verify), **not verified** (with the command that would decide it: a check-only item, and no reply until it is decided), **duplicate** (of a group triaged in an earlier run: name it, from the triage log), **not a bug** (with evidence), **already fixed** (with the commit), or **out of scope** (outside the PR's plan or diff).
   - Read the plan (`.plans/plan.md`, or the one the user names) to judge which real groups are signals (`rules/learning.md`: closing step).
4. **Weigh and act.** Weight each group by `rules/reviewing.md` § Grading a finding, and pick a proportional action (`rules/core.md` § Proportional, not strict): fix, document, ticket, or reply only.
5. **Draft the replies,** as working texts (`rules/core.md` § Language).
   - **A person's review** (a colleague, not a bot): one reply for the whole review, as a PR comment that names the points it answers, never one per point; a point already fixed takes its "Addressed in `<sha>`" line inside it. Each other point is written as `rules/core.md` § Language says of text addressed to a colleague. As long as the points need.
   - **A bot:** at most 3 sentences, factual.
     - Fixed: "Addressed in `<sha>`: <how>."
     - Not a bug: the evidence, with `file:line`.
     - Ticket: "Out of scope for this PR; tracked in <ticket>."
6. **Output.**
   - **Chat:** for each group, its comment(s), explanation (2 lines), class, weight and action.
   - **File:** `<worktree>/.plans/comments-<date>.md` (or the scratchpad), holding a table with one row per group and those columns, the evidence and the reply drafts. Items marked "fix" are written as `### <k>. <claim>` entries, so `/my:run` can take the file as its input.
   - **Triage log:** write this run's time, and add the ids it triaged, each with its group.
7. **Gate.** Paste the reply drafts in chat, and ask which to post (all, a selection, or none) and which answered threads to resolve. Offer to resolve only threads whose fix is already pushed, or that need no fix; the threads of a person's review answered with an explanation stay with that person, who resolves them. Then, only for what the user approved:
   - post with `gh api repos/<o>/<r>/pulls/<n>/comments -X POST -f body=… -F in_reply_to=<id>` (a person's review: `gh api repos/<o>/<r>/issues/<n>/comments -X POST -f body=…`);
   - resolve with the GraphQL `resolveReviewThread` mutation, given the thread's `id` from step 1.
8. **Suggest the next step:**
   - `/my:run <comments file>` when fixes are pending (on the user's yes, read `${CLAUDE_PLUGIN_ROOT}/skills/plan/run/SKILL.md` and follow it with `<comments file>`);
   - the repository's own comment resolver, when the project profile names one, as an alternative.
9. **Closing step** from `rules/learning.md`.

Reply: step 6's chat output; then step 7's drafts and question; and the pending signals (`rules/learning.md` § Closing step of every skill).
