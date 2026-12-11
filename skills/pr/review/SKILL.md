---
name: review
description: "Review a PR as a senior colleague would, a colleague's or yours before human review: the code review, a feature test when the PR needs one, the analysis and the drafts on their own, then one question: which outcome to post. Nothing reaches GitHub before your yes."
argument-hint: "<PR number or URL> [instructions in plain words]"
disable-model-invocation: true
when: "\"/my:review\", \"review this PR\", \"review my PR before human review\", \"review it again after the author's new commits\""
reads: [rules/core.md, rules/learning.md, rules/verifying.md, rules/repository.md, rules/kit-data.md, rules/reviewing.md, rules/asking.md, skills/writing/unslop/SKILL.md]
---

# /my:review — the judgement first, the drafts after

Read first: `${CLAUDE_PLUGIN_ROOT}/rules/core.md`, `${CLAUDE_PLUGIN_ROOT}/rules/learning.md`, `${CLAUDE_PLUGIN_ROOT}/rules/verifying.md`, `${CLAUDE_PLUGIN_ROOT}/rules/repository.md`, `${CLAUDE_PLUGIN_ROOT}/rules/kit-data.md`, `${CLAUDE_PLUGIN_ROOT}/rules/reviewing.md`, `${CLAUDE_PLUGIN_ROOT}/rules/asking.md` and `${CLAUDE_PLUGIN_ROOT}/skills/writing/unslop/SKILL.md`.

**Activity:** follow `${CLAUDE_PLUGIN_ROOT}/rules/kit-data.md` § The activity file.

## Arguments and output mode

- **PR:** a number or URL, or else the PR of the current branch.
- **Instructions:** free text. Read them for:
  - **output mode:**
    - `submit` (default on a colleague's PR): a GitHub review with inline comments, submitted with the event chosen at the gate (step 8);
    - `pending`: the inline comments only, left pending on GitHub; the summary comes in chat, for the user to paste when they submit the review there and choose its event;
    - `summary`: one review comment with no inline comments, submitted like `submit`;
    - `local`: nothing touches GitHub, and drafts come back in chat and in a file;
  - **focus areas;**
  - **tone.**
- **Own PR** (the author is the authenticated `gh` user): the default mode is `local`. Findings feed `/my:run`.

## Steps

1. **Collect:**
   - `gh pr view <n> --json title,body,author,files,headRefOid,headRefName,baseRefName,url,reviewRequests,reviews,comments`: its `headRefOid` is the reviewed head, `reviews` holds the review bodies and `comments` the general comments;
   - `gh pr diff <n>`;
   - linked tickets;
   - the review threads, each with its resolved state, its commit and its comments, in one paged query (`--paginate` follows `endCursor` until `hasNextPage` is false):

     ```bash
     gh api graphql --paginate -F owner=<owner> -F repo=<repo> -F n=<n> -f query='query($owner:String!,$repo:String!,$n:Int!,$endCursor:String){repository(owner:$owner,name:$repo){pullRequest(number:$n){reviewThreads(first:100,after:$endCursor){totalCount pageInfo{hasNextPage endCursor} nodes{id isResolved path line comments(first:50){totalCount nodes{databaseId author{login} body path line originalCommit{oid} createdAt url}}}}}}}'
     ```

   The collection is complete when the last page says `hasNextPage: false`: report the number of threads read against `totalCount`, and name any thread whose comments' `totalCount` is over 50.

   On the user's own PR, also find the plan: `git worktree list`, the branch's worktree, then `.plans/plan.md`. With a plan, its promise, boundary, invariants, out-of-scope list and bar are the yardstick (`${CLAUDE_PLUGIN_ROOT}/rules/plan-contract.md`). Without one, the PR description is.

   When `gh` is unavailable and the user pasted the diff and description, work from those.

2. **Load the context:**
   - the project profile (`<data root>/projects/<owner>-<repo>.md`), the guides it maps to the changed paths, and the repository rules that apply to what the change does (`rules/repository.md`: repository rules are inputs). Then keep it current: `${CLAUDE_PLUGIN_ROOT}/rules/kit-data.md` § Project profile.
   - reviewer profiles in `<data root>/reviewers/`, for the requested reviewers when the PR is the user's (to anticipate them), or as extra lenses on a colleague's PR;
   - an earlier analysis of this PR in `<data root>/reviews/`, with the head it was written at, for step 7's "Since the last review";
   - the reading from `/my:learn`, if one exists (`<data root>/reads/<repo>-pr<n>.md`, written at the current head). Use its promise and its before → after map as the yardstick, and its "questions to keep in mind" as your starting hypotheses. If the reading is for an older head, use it only for what the newer commits did not change.
3. **Review by `rules/reviewing.md`,** starting from the promise.
   - **Up to about 800 changed lines, on a colleague's PR:** review it yourself.
   - **Larger, or the user's own PR at any size:** split by area across up to 3 fresh read-only agents (one for a small PR; model: `${CLAUDE_PLUGIN_ROOT}/rules/models.md`). Give each the lenses, the rules (`${CLAUDE_PLUGIN_ROOT}/rules/worker.md` with them), the promise, its paths and, when the PR was reviewed before, the earlier analysis and the open threads. Each returns findings with `file:line` evidence. On the user's own PR they also verify and grade them (steps 4–5); you write the analysis from their findings and drop none.
4. **Verify every finding** against the code at the head commit before keeping it: read the lines, the callers, and the tests. Before calling a shape wrong or proposing a refactor, find why the code is shaped this way (a comment, a commit, a contract); a deliberate design is not a finding. Drop what does not hold, or turn it into a question when it is plausible but unproven.
5. **Grade each finding** as **block**, **ticket** or **note**, by `rules/reviewing.md` § Grading a finding.
6. **Test the feature.** Judge whether the PR needs a functional test: it changes what users see or use, or a behaviour that reading the code cannot settle. Most PRs do, so run the test unless your judgement is no, and write the judgement in the analysis (step 7). A PR with no user-facing change (a refactor behind the same interface, docs, tests, tooling) usually needs none, and the analysis says why. The user's instructions can skip the test.
   - **Find the skills.** Read the names and descriptions of the skills the session lists, and take the ones that sign in to the app, create a preview of a PR, or test a PR in a browser. Use one only when its description fits this repository: it names it, or names none. Run them in that order, giving each the PR number, the head and the changed paths. They run without a question, and each one's own gates apply.
   - **Record what you saw:** each check as passed, failed or unreachable, with where you saw it (a screenshot, a page text, a console line). A failure is a finding, graded like the others (step 5), with the steps to reproduce it.
   - **No skill fits, or there is no preview:** say so. A claim about what users see is then checked against the PR's screenshots or the design (`rules/reviewing.md`, the Evidence lens), or the verdict says it covers code only.
7. **The analysis, first:** private, in chat. No text for GitHub yet.
   - **What the PR does,** on a colleague's PR when no reading of it exists at the current head (step 2): about five lines, what it changes and why, before → after, so the verdict lands on a PR the user already understands. With a reading, a link to it instead. In both cases, for a PR in a stack (its base is another PR's branch, or `gh pr list --base <headRefName>` finds PRs built on it), name the PRs below and above it and what each owns (files and screen areas); the manual test steps and the findings follow that split, each finding on the PR that owns its code.
   - **The verdict:** ready to merge or not, and why, in two lines, judged on the PR as it is at its head: facts about its base (another open PR, the merge order, a rebase) are information for the author, not conditions, unless they break the PR's promise.
   - **Since the last review,** when the PR was already reviewed (an earlier analysis, or reviews and threads by others), before anything new: each point raised then, and whether the head fixes it (with the commit or line), leaves it open, or the author answered it. This bullet holds every earlier point. An earlier point is listed here with its thread and its author, plus only what is new about it; the verdict counts the new findings apart from these and names them first; in the drafts (step 8) an open one gets at most a reply in its thread with something new, which the user posts there (a review payload cannot carry a thread reply), and one the head fixed gets no draft.
   - **The main scenario,** followed end to end: where it holds, and where it breaks.
   - **The feature test** (step 6): tested, with how and the result, or not tested, with why.
   - **One section per question that matters,** each with its answer and its nature (architecture or design, lines to fix, a nit); each finding with its label, `file:line` and evidence.
   - **"Nothing worth adding" is a valid outcome.** There is no quota of questions or findings: a PR with only nits says so, and that it is ready.

   Save it to `<data root>/reviews/<owner-name>-pr<n>-<date>.md` (or the file the user names), with the head commit in its header, present the file (`rules/kit-data.md`: where files go). A correction from the user continues the conversation, and is a signal (`rules/learning.md`: closing step). The drafts follow at once, without a question: the only question of the review is step 8's gate.
8. **The drafts,** right after the analysis. First the head check (below).
   - **A clean PR** (not the user's own: GitHub does not let the author approve): when the verdict is ready to merge and no question or block remains, the only draft is an `APPROVE` with the body "LGTM" and no inline comments; the notes stay in the private analysis. This is the outcome "approve" of the gate below.
   - **Otherwise:**
     - the questions to ask the author, only those worth asking, the most important first;
     - an inline comment of at most 4 sentences per kept finding, phrased as a question when uncertain, with a concrete suggestion when there is one;
     - a review summary of at most 6 lines that names no event: the gate chooses it.

     They state the PR's current state at its head, facts and requests, and leave the decisions to the author (`rules/core.md`: text addressed to a colleague): no thanks for fixes, no courtesy praise.

   The drafts describe the PR as it is at its head, in facts and requests, as `rules/core.md` § Language says of text addressed to a colleague.

   Add them to the file and paste them in chat, in every mode (`rules/kit-data.md`: present a file). In `local` mode they are for the user only, with no gate. Otherwise the gate, the only question of the review (a free answer stays possible, `pending` and "edit the drafts first" included). It names the four outcomes, with the one the verdict recommends first and why:
   - **Approve** (`APPROVE`): the PR is ready and no question remains; the body is "LGTM", with no inline comments.
   - **Approve with a NIT comment** (`APPROVE`): only notes remain, or blocks small enough that another round trip costs more than they do; the body names them as follow-ups in at most 3 lines.
   - **Comment** (`COMMENT`): the default when questions or findings remain; the drafts as written.
   - **Request changes** (`REQUEST_CHANGES`): only for a serious problem, such as a broken promise, lost data or a security hole.

   **Visual findings:** the gate names the `pending` path, so the user can add screenshots on GitHub: the inline comments left pending, the summary in chat to paste, and the event chosen there.

   **On a colleague's PR,** the gate also says that a submitted comment or request for changes starts the watch of step 11, which resolves the threads the head fixes and submits `APPROVE` on its own once every block is fixed. The user's yes to the outcome is the yes to that watch, so nothing asks again.

   **The head check** (here and in step 9): `gh pr view <n> --json headRefOid`. When the head moved since the reviewed head, read the new commits and any new review, update the analysis and the drafts, say what changed, and take the new head as the reviewed head.

9. **Publish only after a yes.**
   - **Right before posting,** the head check: when the head moved, post nothing and ask again with what changed.
   - **`submit`:** `gh api repos/<o>/<r>/pulls/<n>/reviews -X POST --input <payload.json>`, with `commit_id` set to the reviewed head, `event` set to the chosen event, `body` set to the summary, and `comments` as a list of `{path, line, side: "RIGHT", body}`. Check first that every line is inside the diff; move any comment that is not into the body. Give the user the link.
   - **`pending`:** the same call with neither `event` nor `body`, so only the inline comments go, left pending; a comment outside the diff joins the summary. Give the user the link and paste the summary in chat, for them to submit on GitHub with the event they choose.
   - **`summary`:** the `submit` call with no `comments`.
   - **`local`:** nothing to publish.
10. **Closing step** from `rules/learning.md`, before any watch starts.
11. **Watch,** on a colleague's PR after a submitted comment or request for changes: follow [watch.md](watch.md). It starts without a question.

Reply: step 7's analysis and its file, then step 8's drafts and gate question; at the end, the pending signals (`rules/learning.md` § Closing step of every skill).
