---
name: learn
description: "Understand a PR before reviewing it, or study the review comments it received: private pages anchored to the code, a glossary and reviewer profiles; a re-run covers only what is new."
argument-hint: "<PR> [area in plain words | comment id or URL | reviewer… [all] | comments [all] | pasted comments]"
disable-model-invocation: true
when: "\"/my:learn\", \"help me understand this PR\", \"what does this reviewer mean\""
reads: [rules/core.md, rules/learning.md, rules/verifying.md, rules/kit-data.md, rules/reviewing.md, skills/pr/learn/learning.md]
---

# /my:learn — understand a PR, or the review it received

Read first: `${CLAUDE_PLUGIN_ROOT}/rules/core.md`, `${CLAUDE_PLUGIN_ROOT}/rules/learning.md`, `${CLAUDE_PLUGIN_ROOT}/rules/verifying.md`, `${CLAUDE_PLUGIN_ROOT}/rules/kit-data.md`, `${CLAUDE_PLUGIN_ROOT}/rules/reviewing.md` and `${CLAUDE_PLUGIN_ROOT}/skills/pr/learn/learning.md`.

**Activity:** follow `${CLAUDE_PLUGIN_ROOT}/rules/kit-data.md` § The activity file.

Input:

- a PR number or URL (by default, the PR of the current branch);
- optionally, a focus:
  - an area, in plain words: the reading below goes deeper there;
  - **review comments:** a comment id or URL, reviewer handles (a word naming one of the PR's reviewers), `comments`, or pasted comment text, each followed by `all` to take comments already studied again. Then follow § Studying review comments instead of the reading.

This mode explains: its hypotheses are open questions for the user, and judging is left to `/my:review`, which reuses this reading.

## Reading the PR

1. **Check for an earlier reading:** `reads/<repo>-pr<n>.md`. Its header records the head commit it was written at.
   - If it exists and the head is unchanged, rewrite only its review comments overview (step 2's comments, in the template's format), then go to `learning.md` § Finish.
   - If the head moved, read only the commits since that SHA (`gh api repos/<o>/<r>/compare/<old>...<new>`). Add a "What changed since <date>" section at the top of the same file, and update the header and the review comments overview, then go to `learning.md` § Finish.
2. **Collect:**
   - the collection of `${CLAUDE_PLUGIN_ROOT}/skills/pr/review/SKILL.md` step 1 (the PR's fields, the diff, linked tickets, and its reviews, comments and threads with their state), complete when that step says; the comments serve the overview at the end, not a study;
   - the project profile (`rules/kit-data.md` § Project profile), for the guides to load; without one, the repository's agent instructions (`CLAUDE.md`, `AGENTS.md`) stand in.

   When the profile names a repository tool that explains PRs, its local output may be a source, used only inside this private reading.

3. **Find the shape of the change.**
   - Find the entry points.
   - Find the data or state that changes, and who owns it.
   - Split the diff into mainline code, tests, generated files and mechanical fallout. Only mainline counts for understanding.

   The shape is found when every changed file sits in one of those four groups and every entry point of the mainline code is named.
4. **Write the reading** from `${CLAUDE_PLUGIN_ROOT}/skills/pr/learn/read-page-template.md`, at `reads/<repo>-pr<n>.md`, filling each section the template holds, within its limits and the budget of `learning.md`. The header records the PR, the head SHA and the date.
5. **Update the glossary.** Readings do not touch reviewer profiles.
6. **Finish:** `learning.md` § Finish.

## Studying review comments

1. **Choose the comments.**
   - Take every human review and inline comment of the PR, on any commit, whose id is not yet in the index's last column (step 7); `all` takes them again.
   - Reviewer handles narrow them to theirs; a comment id or URL takes only that comment and its thread.
   - Include bot comments only when a human cites them.
   - If nothing new is left, say so, then go to `learning.md` § Finish with the existing pages.
2. **Collect** into the scratchpad the collection of `${CLAUDE_PLUGIN_ROOT}/skills/pr/review/SKILL.md` step 1, complete when that step says: its reviews, comments and threads with their state (the page's State column), and in each thread the PR author's replies, because reviewers often answer them without quoting.
3. **Load what the user already knows:**
   - the glossary;
   - `reviewers/<handle>.md`, to reuse that reviewer's known lenses;
   - the reading in `reads/` for this PR, if there is one: its map and terms save work.
4. **Weigh every comment:** blocking, request, suggestion or praise. Pick at most **5** for depth: blocking first, then those that teach a new move. Every other comment becomes one table row.
5. **Anchor each in-depth comment.** Find the file and function, read it, and read who calls it and what happens when it fails.
6. **Write the page** from `${CLAUDE_PLUGIN_ROOT}/skills/pr/learn/study-page-template.md`, at `study/<yyyy-mm-dd>-<repo>-pr<n>-<reviewers>.md` (`<reviewers>`: the handles studied, joined by `-`), filling each section the template holds, within its limits and the budget of `learning.md`.
7. **Update the cumulative files:**
   - the glossary;
   - `reviewers/<handle>.md` for each reviewer studied, following `${CLAUDE_PLUGIN_ROOT}/skills/pr/learn/reviewer-profile-template.md`, where each line cites this page and states only what the comments show;
   - **the index** (`study/README.md`): one row per page, its columns in this order: date, PR, reviewer, file, moves learned, and last the ids of the comments studied. Step 1 reads the ids from the last column, whatever its header says.
8. **Finish:** `learning.md` § Finish.

Reply: as `learning.md` § Finish says.
