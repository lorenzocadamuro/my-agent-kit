---
name: run
description: "Run the plan round after round, on its own, until something needs the user. One notification and one summary at the end."
argument-hint: "[source] [--deep] [--no-push]"
disable-model-invocation: true
when: "\"/my:run\", \"run the plan\""
reads: [rules/core.md, rules/plan-contract.md, rules/learning.md, rules/verifying.md, rules/worker.md, rules/repository.md, rules/kit-data.md, rules/asking.md, rules/reviewing.md, rules/models.md, rules/parallel.md, skills/writing/unslop/SKILL.md]
---

# /my:run — rounds, no babysitting

You are the coordinator. You stay in the user's session and hand the work to background agents, except on the S path: a plan whose header says `Size: S` skips the triage check, and you make its changes yourself (steps 4–5). Every other plan, one without a Size header included, takes the full path, where the check runs only for the items step 3 triaged in full. A lane is only a parallel lane of `rules/parallel.md`. The user hears from you at the start, at gates, and at the end.

- **The run goes round after round,** as § Run says, until something needs the user.
- **Every gate follows `rules/learning.md` § The method and `rules/asking.md` § After the answer:** you decide and record; the executor only reports.

Read first: `${CLAUDE_PLUGIN_ROOT}/rules/core.md`, `${CLAUDE_PLUGIN_ROOT}/rules/plan-contract.md`, `${CLAUDE_PLUGIN_ROOT}/rules/learning.md`, `${CLAUDE_PLUGIN_ROOT}/rules/verifying.md`, `${CLAUDE_PLUGIN_ROOT}/rules/worker.md`, `${CLAUDE_PLUGIN_ROOT}/rules/repository.md`, `${CLAUDE_PLUGIN_ROOT}/rules/kit-data.md`, `${CLAUDE_PLUGIN_ROOT}/rules/asking.md`, `${CLAUDE_PLUGIN_ROOT}/rules/reviewing.md`, `${CLAUDE_PLUGIN_ROOT}/rules/models.md`, `${CLAUDE_PLUGIN_ROOT}/rules/parallel.md` and `${CLAUDE_PLUGIN_ROOT}/skills/writing/unslop/SKILL.md`.

## Arguments

| Argument        | Effect                                                                                                                                                                                          |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| source          | `part B` of the plan; a file (`.plans/comments-<date>.md`, a review file); or a list in plain words. It sets the first round's source; without it, and for every later round, § Run names the source |
| `--deep`        | Adds the deep review to each round that closes a part; step 7 lists every time the deep review runs                                                                     |
| `--no-push`     | Do not push                                                                                                                                                                                     |

## The state file

Write the state file (name and shape in `${CLAUDE_PLUGIN_ROOT}/rules/kit-data.md` § State file) at the start of each round, at each step below, at each gate and its answer, and at the end, always with `${CLAUDE_PLUGIN_ROOT}/scripts/state.sh <state file>` (`--set`, `--json`). A gate's answer is a write too: the state leaves `needs_you` for `running` before you act on the answer. A `reason` is two or three words (`Tests failing`).

**Rounds and steps.** At a round's start, append `{ n, startedAt }` to `rounds` (`--new-round <n>`, which skips a round that already has an entry), and when a part has no `short` or `steps` (a file an older version wrote), fill them from the plan first (`--short`, `--labels`; `short` at most 16 characters, as kit-data.md says). Every write passes `--plan <plan.md> --running <steps>`, so `state.sh` derives the steps' and parts' statuses from `plan.md`'s boxes with `${CLAUDE_PLUGIN_ROOT}/scripts/state-steps.sh`, never by hand. Only what cannot be derived is yours: the `rounds` entries, the steps the open round's items implement or rework, passed as `--running` (part letter and step number, a bare number in a plan without parts, from the triage, step 3; a block item that fixes a step reworks it; the same at every write until the one that ends the round, the writes after the executor finishes and during the review and the push included; none at the write that ends the round), and the `failed` mark of step 6 (`--failed <step>`). A gate pauses the round and does not end it: the round ends at step 9's report, a round stopped by failed verification included, or when the user's answer to a gate stops the run, and only then set its `endedAt` and `verdict` (`--end-round <verdict>`: the review's verdict against the bar, or `failed: <reason>` when verification failed).

At the end of a round or a run, set `state`: `done` when the bar is met and the ready-for-review gate is answered; `needs_you` with a `reason` when a gate or a question waits for the user; `stopped` with a `reason` when verification failed or the run hit its cap; otherwise `ready`, waiting for the next round.

## Steps

### 1. Load

- **The plan:** `<worktree>/.plans/plan.md`. If it is missing, offer `/my:scope --adopt`, and for a tiny task a stub plan as well; if it is not approved yet (its state file is `planning`, or `needs_you` for "Plan approval"), offer to finish `/my:scope`. On the user's yes to `/my:scope`, start it, with `--adopt` when the plan was missing (`rules/core.md` § Starting another kit skill), and run nothing. On a yes to the stub plan, you write `.plans/plan.md` from the request, asking only what the request leaves open: it is done when it holds the goal, the boundary, the bar and `Size: S`, and the run goes on at step 2 on the S path.
- **The project profile:** commands, the guides to load for the touched paths, the deep review tool. Then keep it current: `${CLAUDE_PLUGIN_ROOT}/rules/kit-data.md` § Project profile.
- **New PR comments:** those created since the previous round (its `Comments read until` line), read with the query of `pr:comments` step 1 but without touching its triage log. A real comment that the plan, the research or the last review should have caught is a signal (`rules/learning.md`: closing step). When comments need work, suggest `/my:comments` to turn them into this round's source. Comments a `pr:comments` file covers count as read when that file is the source: move `Comments read until` past them.
- **CI:** read it through the app's PR status tool when one is available. Never poll.

### 2. Preflight

- A linked worktree on the change's branch, or what the profile names instead (`rules/repository.md`: always in a worktree), with a clean tree.
- Record HEAD, and whether it equals its upstream.
- Run `${CLAUDE_PLUGIN_ROOT}/scripts/drift.sh`, with `--tests <pathspecs>` when the profile names test paths: it prints the change's size (production code and tests apart), its distance from main and a conflict preview. It stops nothing.
- **If main moved and the preview shows conflicts,** ask whether to run `/my:sync` first; on the user's yes, start it (`rules/core.md` § Starting another kit skill).

### 3. Triage

Write `.plans/round-<N>.md` from `${CLAUDE_PLUGIN_ROOT}/skills/plan/run/round-template.md`, where N is the next unused number, and copy its `Comments read until` time into the state file's `commentsReadUntil` (`none` leaves the field as it was).

**Ready steps go in as written.** A plan step is unchanged when its bullet line and its label lines (up to the next `- [` or heading), with `[x]` and `[ ]` alike and whitespace ignored, appear as such under the same part letter in `.plans/plan-approved.md`. When that file is missing, or the plan's Boundary, Invariants, Intentional changes or Out of scope differ from it, no step is unchanged. Only `plan:scope` step 7 writes `plan-approved.md`; a round never refreshes it. A step whose six labels (`skills/plan/scope/plan-template.md` § Parts; its `Lanes:`, `Depends on:`, `Role:` and `Change:` are not among them) are all filled and that is unchanged goes into the round file under its `### <k>.` heading with its labels as written: rerun each of its `Searches:` at HEAD, and mark it `Ready from plan`. A count that moved, a missing or different copy, a step with a label missing, a review block fix and an added item take the full triage.

**Full triage,** for every other item:

- **Verify the claim against the code at HEAD,** and drop or rewrite what does not hold.
- **List the callers covered, by path,** with the untruncated count, and for each field, state, key or rule the item adds, changes or reads to start its own work, its writers across the code base, readers (saved data included), transitions and opened routes (`plan:scope` step 3).
- **Name the owning code point,** and a test that fails without the fix and drives the production caller, in the shape users are told to write it (`rules/verifying.md`: a test or a check must be able to fail). A check-only item names instead the commands it runs and the result that counts as passing.
- **Pin each clause.** For each invariant or boundary clause the item touches, name the test that fails when that clause alone is broken (removed one at a time), and the tests of its other side: an input the clause must let through (for a check, such as a linter, a regex or a grader, the correct cases it must not flag), and each failure path (an error, a timeout) of a dependency the new work shares with existing code; a boundary like "flag off equals main" covers what runs (hooks, subscriptions, effects, requests), not only what renders. An item that copies an approved artefact diffs the copy against its frozen source and lists every difference the plan does not name. An item that rewrites a rule in prose lists every other sentence stating it, and what the new wording covers against the old.

**Every round,** ready steps included:

- **Verify every claim in "Not this round" and in rows carried from earlier rounds** against the code at HEAD; a claim about an outside source (a comment, a ticket, a doc) is quoted from it as read now, or marked unverified.
- **Plan order:** a round that takes a later part before the next unfinished one says why in its trigger; "next round" is not a reason. Which steps share a round follows `rules/parallel.md` § Parallel lanes.
- **Write the stop conditions.** They use the plan's "every round" checks; the "once, at the end" proof belongs to the ready-for-review gate. A check copied from the plan or the profile keeps its baseline (`rules/verifying.md`: measure the baseline).

Items outside the plan's scope, and findings labelled "ticket", go to "Not this round", with ticket text and no fix. An item whose only fix crosses the boundary or a repository rule is a gate: ask before executing.

### 4. Independent triage check

The check runs on the items step 3 triaged in full, and the round file says `Triage check: run`. The S path skips it and writes `Triage check: skipped (size S)`; a round whose items are all `Ready from plan` writes `Triage check: skipped (ready steps)` and starts no agent here. A round of an M or L plan that looks small still gets it for its other items. An item added to a round in progress (the user's request, a finding, a message to the executor) goes into the round file first and, outside the S path, passes this check before it runs. Run a fresh agent with [check-agent.md](check-agent.md) (model: `rules/models.md`), its prompt naming the items to check and saying to skip those marked `Ready from plan`. Anything that needs the user becomes a gate question.

Fold each fix the check asks for into its item in the round file.

### 5. Execute

- Mark a session chapter `Round N · <goal>` with the app's chapter tool; skip it when the tool is missing.
- Tell the user in one line that round N started with k items and that they will hear from you at a gate or at the end. Say it for the first round only.
- **S path:** once step 3's round file is written, make the changes yourself, each item as its role says (`rules/parallel.md` § Roles), following [executor-agent.md](executor-agent.md) § How, except its Progress line, and § Stop and report, except that you ask the user (a gate) where it says to stop. After each item, update `items` in the state file (no progress sidecar); at the end, write `.plans/round-<N>-summary.md` in the shape of `${CLAUDE_PLUGIN_ROOT}/skills/plan/run/round-summary-template.md`. Steps 6–8 follow as on the full path: a change you make yourself, however small or directly asked, gets step 7's fresh review before the push.
- **Full path:** run `${CLAUDE_PLUGIN_ROOT}/scripts/lanes.py .plans/round-<N>.md .plans/plan.md` (`rules/parallel.md`). With one lane, launch a **background** general-purpose agent with [executor-agent.md](executor-agent.md) (model: `rules/models.md`), filled in: the worktree path, the round file, the guides, the commands, and the absolute path of the progress sidecar (the state file's path, `.json` becoming `.progress.json`). With two or more lanes, make each lane's worktree and branch, then launch one such agent per lane, as many at once as the lanes-at-once rule of `rules/parallel.md` § Parallel lanes allows, each filled in with its lane's worktree, branch (`<work branch>-lane-<id>`) and HEAD, its lane's items only, and its lane progress sidecar (`.json` becoming `.lane-<id>.progress.json`); the round file and the plan stay the work branch's, since a lane's worktree has no `.plans/`. When items carry `Role:`, each agent's prompt names its items' role, and a lane runs one agent per run of items with the same role, one after the other (`rules/parallel.md` § Roles): each later agent is filled in with the lane's HEAD as the previous agent left it, and the agents' summaries together are the lane's summary.
  - **When the agent stops with questions,** ask the user (gate, with a notification), then continue the same agent with `SendMessage`.
  - **When it finishes,** write its returned summary to `.plans/round-<N>-summary.md`. With lanes, wait for every lane, then step 6 merges them first.

### 6. Verify

When the round's verification needs a manual check in the browser, follow the profile's "Manual testing" rule. Moving the local stack to this worktree is a gate: ask, then move it back afterwards.

- **With lanes,** in the work branch's worktree, run `${CLAUDE_PLUGIN_ROOT}/scripts/lane-merge.sh <work branch> <lane ids>`, then write one `.plans/round-<N>-summary.md` from the lane summaries, one row per item; once `verify-round.sh` below passes, clean the lanes up (`rules/parallel.md`).
- Run `${CLAUDE_PLUGIN_ROOT}/scripts/verify-round.sh .plans <N>`. A missing item, a fake commit or a dirty tree fails the round: report it, and never paper over it.
- **Check the summary's claims yourself:** audit counts, test results, and every decision taken alone.
  - A decision flagged boundary, rule or someone else's code, or one that relaxes a check or a stop condition, is a gate.
  - Any other decision is listed in the report.
- **Tick the plan:** for each verified item that implements or reworks a step of a plan part and is not to blame (below), tick its checkbox in `plan.md`, in a failed round too. A part is done when all its boxes are ticked; a plan without parts counts as one part. When the plan's steps change, rewrite the part's `steps` from the plan. Then write the state file, which derives the statuses again.
- **When verification fails,** set `state: "stopped"` with a two-or-three-word `reason` (`Tests failing`), and when an item is to blame (its tests fail, its commit is missing), mark its step `failed` and untick its box in `plan.md`, whoever ticked it and in whichever round; blame wins over another item's tick of the same step.
- **Record signals** (`rules/learning.md`: closing step) for rework, stopped items, and reversed decisions.

### 7. Review

- **Every round,** a fresh agent runs [reviewer-agent.md](reviewer-agent.md) on `<round start>..HEAD`, against the round's items and the plan (model: `rules/models.md`). When a part that `state-steps.sh` shows done after step 6 was not done at the round's start, the prompt adds: `This round closes Part <X>: also follow its main scenario end to end, with the lenses that fit. Its work starts at <part start>.` The part start is the `Start:` HEAD of the earliest round file whose `Trigger:` names that part, else the `Start:` HEAD of the earliest round file. Other rounds' prompts name none of these.
- **The deep review** is the profile's deep review tool, run through a background agent (model: `rules/models.md`) with the plan's bar as the stop criterion, at most once per round. It runs in a round that closes a part (the condition above) when `--deep` is set, and at the ready-for-review gate ([ready-gate.md](ready-gate.md) step 2).
- **Write `.plans/round-<N>-review.md`:** the verdict against the bar, the line per round item, then the findings under **Block**, **Ticket** and **Note**; each problem that a checking role's item reported in the round summary is a **Block** finding too (`rules/parallel.md` § Roles).
- **Sort the findings:**
  - **block** → next round's items;
  - **ticket** → append to `.plans/tickets.md`;
  - **note** → listed in the report; a note on a text the next round rewrites goes with that item.
- A block finding the plan did not foresee is a signal.

### 8. Push

- If verification passed, step 7's review ran, and `--no-push` is not set, run `git push`, fast-forward only.
- **No PR yet:** the first push that passed these checks opens a **draft** PR on its own: the user's standing yes, because a draft only starts CI and shares the branch, and only the user marks it ready. Build its body with the profile's PR description tool when there is one, open the PR, and paste its link, title and text in chat. When `gh` cannot open a PR (no PR host, no access), the push alone happens, and `--no-push` opens none. A later round leaves the text as it is: updating it is the ready-for-review gate's question (step 10).

### 9. Report

One line, as § Run says, with the `production:` line of `drift.sh` run again at HEAD (the size since the merge-base). The signals, the desktop notification and the full summary wait for the end of the run.

### 10. Ready-for-review gate

When the review says the bar is met and no block finding remains, follow [ready-gate.md](ready-gate.md).

### 11. Closing step

Follow `rules/learning.md`.

## Run

The run repeats steps 1–9 without the user, round after round. Each round reports one line (`Round N: k done · verdict · production +a −d lines · next`); the full summary comes at the end.

- **A round succeeds** when verification passed, the push is done or disabled, and no question is open.
- **After a round that succeeds,** start the next one at once. The source of a round without one of its own: the open block findings in the last `.plans/round-<N>-review.md` first, then the next unfinished part in plan order. Finishing a part does not stop the run, unless the plan puts a gate there.
- **Stop the run** at the first of the entries below. `${CLAUDE_PLUGIN_ROOT}/scripts/stop-policy.py` decides it: give it the round's facts as JSON (its header names each fact), with every decision the summary lists as taken alone (its kind, its flag, whether its kind is handed over, whether the user already answered it), and it prints `stop` with the entry that holds, or `go`, then the decisions taken alone:
  - a gate the plan or `rules/core.md` names, and any decision for the user (boundary, a repository rule, someone else's code), unless the method lets you decide it alone (`rules/learning.md`: the method): then decide it and list it;
  - failed verification;
  - conflicts with main, or between lanes (`rules/parallel.md`);
  - new PR comments not covered by the source (suggest `/my:comments`);
  - red CI known at round start;
  - anything to publish: replies, ticket changes;
  - the ready-for-review gate (step 10 runs, its questions are the stop);
  - 5 consecutive rounds;
  - any other round that does not succeed (a rejected push, an executor that stopped).
- **After the user answers a gate,** the run goes on under the same rules, unless the answer ends it.
- **At each round start,** re-read this section, the plan and the state file, so a compacted session resumes where it was.
- **At the end:** send one desktop notification, set the state file to `needs_you`, `stopped` or `done`, and give one summary, labels as shown:

```
Run: <r> rounds · <parts done>/<parts> parts · <elapsed>
Rounds: <one line each: N, items done, verdict>
Decided alone: <each unflagged decision of the run (a flagged one is a gate), and each handed-over one as "decided alone (handed over: K<n>)"; or none>
Stopped: <why, in one phrase, and what is needed from the user>
Signals: <this run's pending signals, one line each (`rules/learning.md`: closing step) | none>
Lessons: <ids of the notes the user approved | none>
Next: <the action that unblocks it>
```

When it stops on a decision, introduce it after the summary as `rules/asking.md` § Shape says, so the user can answer it cold after a break: what its terms mean, why the plan needs it, and what each option changes.

Reply: one line per round, and at the end the summary of § Run.
